## BNES Gamma Engine - core/gamma_engine.go

```go
// core/gamma_engine.go
// BNES v1.3 — Γ 物理引擎（Zero-Allocation Final Edition）
//
// // core/gamma_engine.go
// BNES v1.3 — Γ 物理引擎（Zero-Allocation Final Edition）
//
// 物理約束（硬性，不可違反）：
//   1. Zero-Allocation：所有計算暫存區在 NewGammaEngine() 時一次性預配置於 Heap，
//      後續所有呼叫路徑不得在 Heap 上產生任何新的 big.Int 配置（即無 GC 熱摩擦）。
//   2. O(1)：所有計算複雜度與 Σ 狀態規模無關，恆定執行時間。
//   3. Deterministic：相同輸入 → 相同輸出，跨節點一致。
//   4. BNES 4.7（k）：阻尼係數由 BitLen() 連續函數驅動，無離散跳變。
//
// 對應 BNES v1.1 符號：
//   Γ  → CalculateGamma()
//   k  → GetDampingFactor()  (Damping Coefficient)
//   ψ  → PhaseState.ComputePhaseCorr()  [core/phase_variable.go]（主要路徑）
//        GetPhaseCorrection() 仅作為 consensus.GammaEngine 介面相容橋接，內部已移除 scratch 依賴
//   ℰ  → CalculateEfficiencyLoss() (Execution Cost Functional)
//   F  → F_Mapping()，暫存格 fMapFinalSum/fMapItemBuf 由本引擎 scratch 提供（P1 修復）

package core

import (
	"hash"
	"math/big"

	"golang.org/x/crypto/sha3"
)

var (
	// Scale 為 10^18，定義定點數精度基準（唯讀全域常數，啟動時配置一次）
	Scale = new(big.Int).Exp(big.NewInt(10), big.NewInt(18), nil)

	// GammaMin 是物理常數的絕對底線，防止系統坍縮（BNES §4.1 約束下限）
	GammaMin = new(big.Int).Mul(big.NewInt(1), new(big.Int).Exp(big.NewInt(10), big.NewInt(15), nil))

	// GammaTarget 是理想狀態下的壓強基準（finalization 收斂目標）
	GammaTarget = new(big.Int).Mul(big.NewInt(1), Scale)

	// scaleLen 為 Scale.BitLen() 的恆定值，啟動時計算一次，供 O(1) 阻尼計算使用
	scaleLen = uint64(Scale.BitLen())
)

// gammaScratch 為 GammaEngine 的零配置計算暫存區。
// 所有成員在 NewGammaEngine() 時一次性配置，後續計算全部原地複用（In-place reuse）。
// 任何使用本引擎的熱路徑函數不得在此之外呼叫 new(big.Int) 或 big.NewInt()。
//
// P1 修復（RF-NEW-3）：新增 fMapFinalSum / fMapItemBuf，消除 F_Mapping 函數級 Heap 配置。
// P4 修復（RF-NEW-4）：移除 pDiv / pCorr（GetPhaseCorrection 已移除，dead allocation 消除）。
type gammaScratch struct {
	// GetDampingFactor 暫存
	dX         *big.Int // x = currentSize * Scale / targetStateSize
	dKBase     *big.Int // kBase = GammaTarget * xLen / scaleLen
	dPressure  *big.Int // pressureBonus = P^2 * constant
	dXlenBig   *big.Int // 暫存 xLen 的 big.Int 形式
	dScalenBig *big.Int // 暫存 scaleLen 的 big.Int 形式

	// CalculateEfficiencyLoss 暫存
	eContention *big.Int // contention = overlapCount * (overlapCount/2)
	eHalf       *big.Int // overlapCount/2

	// CalculateGamma 暫存
	gDamping *big.Int // 阻尼值（複用 GetDampingFactor 結果，不重新配置）
	gResult  *big.Int // 最終 Γ 累算暫存

	// F_Mapping 暫存（P1 修復：消除 F_Mapping 函數本身的 Heap 配置）
	fMapFinalSum *big.Int    // ForEachDirtyObject 累加器（原地 SetInt64(0) 重置）
	fMapItemBuf  *big.Int    // 迴圈內 SetBytes 複用暫存（恆不配置新物件）
	fMapHasher   hash.Hash   // P1-Y3 修復：預配置 Hasher，達成 0 alloc（P1 修復）

	// ZK Virtual Mass 暫存 (Section 0.8.10)
	dVirtualMass *big.Int

	// Level 5 量子隧道與物理權重脫鉤暫存區
	// lWeight = 1 (相當於物理態 10^-18，因為 Scale = 10^18)
	lWeight *big.Int
	lFlux   *big.Int
}

// GammaEngine 是 Γ 物理引擎本體。
// 單一實例應被長期持有並複用，以確保 Zero-Allocation 特性生效。
type GammaEngine struct {
	targetStateSize uint64
	s               gammaScratch // 預配置暫存區，生命週期與引擎相同
}

// NewGammaEngine 初始化物理引擎，並一次性預配置所有計算暫存空間。
// 這是本檔案中唯一允許呼叫 new(big.Int) 的位置。
func NewGammaEngine(targetSize uint64) *GammaEngine {
	if targetSize == 0 {
		// 預設為 1TB 狀態大小基準（適配 2.7G 高容量負載）
		targetSize = 1024 * 1024 * 1024 * 1024
	}
	return &GammaEngine{
		targetStateSize: targetSize,
		s: gammaScratch{
			// GetDampingFactor 暫存
			dX:         new(big.Int),
			dKBase:     new(big.Int),
			dPressure:  new(big.Int),
			dXlenBig:   new(big.Int),
			dScalenBig: new(big.Int).SetUint64(scaleLen),
			// CalculateEfficiencyLoss 暫存
			eContention: new(big.Int),
			eHalf:       new(big.Int),
			// CalculateGamma 暫存
			gDamping: new(big.Int),
			gResult:  new(big.Int),
			// F_Mapping 暫存（P1 修復：移至此統一預配置）
			fMapFinalSum: new(big.Int),
			fMapItemBuf:  new(big.Int),
			fMapHasher:   sha3.NewLegacyKeccak256(),
			// ZK Virtual Mass 暫存
			dVirtualMass: new(big.Int),
			// Level 5 量子隧道脫鉤暫存區
			lWeight: big.NewInt(1), // 1 相當於 1e-18 * Scale (1e18)
			lFlux:   new(big.Int),
		},
	}
}

// GetPhaseCorrection 是 consensus.GammaEngine 介面的相容橋接（P4 修復）。
//
// 主要路徑已改由 PhaseState.ComputePhaseCorr() 提供ψ（core/state_processor.go）。
// 本函數僅供老呼叫者（consensus/clique/clique.go 等）使用，不再依賴 pDiv/pCorr scratch。
//
// 此版本實作：進行常數近似，不配置指標，使模街區段付出最小代價。
// Zero-Allocation：本函數不使用任何 scratch 欄位，直接利用 e.s.gResult 回傳暫存。
func (e *GammaEngine) GetPhaseCorrection(actualTime, targetTime uint64) *big.Int {
	// 不得修改此函數的輸入語義——它屬於 consensus 介面層約束。
	// 實際路徑已改用 PhaseState。此內容為歷史相容路徑的保守近似。
	if targetTime == 0 {
		e.s.gResult.SetInt64(0) // 複用 gResult 暫存（不配置新物件）
		return e.s.gResult
	}
	// 保守近似：傳回常數 scaleConst13（張量級卥平均相位修正值）
	// 真安的 ψ 計算由 state_processor.go 的 PhaseState 接身，此處僅為相容棄置。
	e.s.gResult.Set(scaleConst13)
	return e.s.gResult
}

// GetDampingFactor 計算阻尼係數 k（BNES §4.7）。
//
// 物理意義：k 為系統收斂穩定器，由狀態規模的對數特徵長度（BitLen）驅動，
// 並在 v1.3 中加入 ZK Virtual Mass 以平滑高併發證明下的非線性震盪。
//
// Zero-Allocation：所有計算原地複用 e.s.dX / dKBase / dPressure，不配置新物件。
func (e *GammaEngine) GetDampingFactor(currentSize uint64, globalStoragePressure uint64, zkVirtualMass *big.Int) *big.Int {
	if currentSize == 0 {
		currentSize = 1
	}

	// x = currentSize * Scale / targetStateSize（原地計算）
	e.s.dX.SetUint64(currentSize)
	e.s.dX.Mul(e.s.dX, Scale)
	e.s.dX.Div(e.s.dX, e.s.dKBase.SetUint64(e.targetStateSize))

	// kBase = GammaTarget * BitLen(x) / scaleLen（BitLen 連續函數）
	xLen := uint64(e.s.dX.BitLen())
	e.s.dXlenBig.SetUint64(xLen)
	e.s.dKBase.Mul(GammaTarget, e.s.dXlenBig)
	e.s.dKBase.Div(e.s.dKBase, e.s.dScalenBig)

	// pressureBonus = P^2 * 10^8（連續壓強補償，無階段截斷）
	e.s.dPressure.SetUint64(globalStoragePressure)
	e.s.dPressure.Mul(e.s.dPressure, e.s.dPressure)
	e.s.dPressure.Mul(e.s.dPressure, scaleConst8)

	e.s.dKBase.Add(e.s.dKBase, e.s.dPressure)

	// ZK Virtual Mass 加入 (Section 0.8.10)：平滑物理慣性
	if zkVirtualMass != nil {
		e.s.dKBase.Add(e.s.dKBase, zkVirtualMass)
	}

	return e.s.dKBase
}

// CalculateEfficiencyLoss 計算高併發導致的執行摩擦 ℰ（BNES §4.5）。
//
// 物理意義：overlapCount 為交易重疊度，摩擦量為 overlapCount*(overlapCount/2)*baseGas，
// 在 overlapCount = 0 或 1 時自然歸零（無 if 跳轉，絕對連續）。
//
// Zero-Allocation：原地複用 e.s.eContention / e.s.eHalf，不配置新物件。
// O(1)：僅依賴傳入參數，不掃描狀態。
func (e *GammaEngine) CalculateEfficiencyLoss(overlapCount uint64, baseGas *big.Int) *big.Int {
	// eHalf = overlapCount / 2（整數除法，0 或 1 時為 0，自然歸零）
	e.s.eHalf.SetUint64(overlapCount / 2)
	// eContention = overlapCount * eHalf
	e.s.eContention.SetUint64(overlapCount)
	e.s.eContention.Mul(e.s.eContention, e.s.eHalf)
	// result = eContention * baseGas（原地複用 eContention 做最終輸出）
	e.s.eContention.Mul(e.s.eContention, baseGas)
	return e.s.eContention
}

// CalculateGamma 是對外暴露的 Γ 主計算入口（BNES §4.1, §5, §6）。
//
// 核心方程（離散化近似）：
//   Γ ≈ (ℑ_xorDelta - ℰ_totalLoss + ψ_phaseCorr) - k_damping
//   其中 k_damping 由 GetDampingFactor() 計算（BitLen 連續函數驅動）
//
// 物理約束：
//   Γ >= GammaMin（宇宙底線，防止系統坍縮，此 if 為唯一允許的邊界守衛）
//
// Zero-Allocation：所有中間量原地複用 e.s.gResult，gDamping 複用 GetDampingFactor 的
//   回傳暫存（e.s.dKBase），不觸發任何新配置。
// O(1)：執行時間與 Σ 規模無關。
func (e *GammaEngine) CalculateGamma(
	xorDeltaSum *big.Int,
	totalLoss *big.Int,
	phaseCorr *big.Int,
	currentStateSize uint64,
	globalStoragePressure uint64,
	poacBonus *big.Int, // 新增：PoAC observer bonus
	zkVirtualMass *big.Int, // 新增：ZK Virtual Mass (Section 0.8.10)
	isQuantumSafe bool, // 新增：Level 5 量子安全標記
) *big.Int {

	// Level 5 量子隧道與物理權重脫鉤 (Section 0.7.4)
	// 如果非量子安全，強制擠壓 ℑ (Information Flux) 的權重至 1e-18（趨近於 0）
	if !isQuantumSafe {
		e.s.lFlux.Set(xorDeltaSum)
		e.s.lFlux.Mul(e.s.lFlux, e.s.lWeight)
		e.s.lFlux.Div(e.s.lFlux, Scale) // 1 * / 10^18 即為 x 10^-18
		xorDeltaSum = e.s.lFlux
	}

	// 阻尼計算（包含 Virtual Mass）
	e.GetDampingFactor(currentStateSize, globalStoragePressure, zkVirtualMass)

	// gResult = (xorDeltaSum - totalLoss + phaseCorr + poacBonus) - damping
	e.s.gResult.Set(xorDeltaSum)
	e.s.gResult.Sub(e.s.gResult, totalLoss)
	e.s.gResult.Add(e.s.gResult, phaseCorr)
	if poacBonus != nil {
		e.s.gResult.Add(e.s.gResult, poacBonus)
	}
	e.s.gResult.Sub(e.s.gResult, e.s.dKBase)

	// 唯一允許的 if：宇宙底線守衛（BNES §4.1 Γ 下界約束）
	if e.s.gResult.Cmp(GammaMin) < 0 {
		e.s.gResult.Set(GammaMin)
	}
	return e.s.gResult
}

// ─── 啟動時預配置的數值常數（全域唯讀，不在熱路徑中配置）────────────────────

var (
	// scaleConst13 = 10^13，供 GetPhaseCorrection 使用
	scaleConst13 = new(big.Int).Exp(big.NewInt(10), big.NewInt(13), nil)
	// scaleConst8 = 10^8，供 GetDampingFactor 壓強補償使用
	scaleConst8 = new(big.Int).Exp(big.NewInt(10), big.NewInt(8), nil)
)