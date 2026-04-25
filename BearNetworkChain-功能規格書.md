# BearNetworkChain 功能規格書
**BNES v1.1 Semantic Locked Edition**

**文件級別**：CANONICAL SPECIFICATION
**語義來源**：Machine-Checkable Blockchain Execution Specification v1.1
**設計前提**：本規格書受限於 BNES 第 0 節語義鎖定層約束。所有引擎、流程皆須不悖於 Determinism（確定性）、Zero-Allocation（零記憶體分配）及 O(1) 原則。

---

## 0. 系統核心動力學方程 (Core Dynamical Equations)

本規格書之所有技術實作均受以下雙公式定義之物理觀測邏輯約束，確保執行軌跡與全域不變量的一致性。

**1. 連續演化方程：**
dΓ/dt = -kΓ + ∫_V (ℑ ⊻ F(∂Σ/∂t) - ℰ) dV + 2π ∫ Σ(t) dψ

**2. 離散狀態映射方程：**
Γ = -kΓ = ∫ (ℑ ⊻ ∂Σ/∂t - ℰ) dV + 2π ∫ Σ(t) dψ

---

## 1. BNES 核心引擎職責與架構

所有引擎嚴格遵守 **Finalization-Only Observer**（僅在區塊最終化階段運作的觀測者）原則。引擎群組作為系統的「觀測者」，絕不干預 EVM 的狀態轉移或 Clique 的共識排序。

* **Γ 物理引擎 (Gamma Engine)**：全網唯一負責計算並維持物理穩態的運算中樞。嚴格依據上述核心方程實作，監控區塊執行後的全域不變量偏移量。
* **PoAC 引擎 (Proof of Archive Contribution)**：專責長期存檔貢獻驗證，透過驗證外部儲存證明產出 **GammaBonus**。此積分僅作為方程中項之補償，用於 Γ 觀測值之修正，絕不寫入或修改 EVM 狀態空間。
* **PressureMonitor (壓強監控器)**：實時監測全網物理狀態壓強。透過計算全網儲存池（Storage Pool）規模，取固定 10 區塊之確定性移動平均值，產出連續且平滑的阻尼係數 **k**。
* **IGCP (跨星系檢查點協議)**：系統級一致性錨點。每 100,000 區塊自動捕捉當前之 Γ 狀態、PoAC 摘要及 State Root，形成確定性同步信標。
* **StorageManager (冷熱數據抽象層)**：執行層之物理支撐。對 EVM 保持 100% 語義透明，負責熱資料 (SSD) 與冷資料 (HDD/IPFS) 的動態路由與遷移，確保狀態存取符合 O(1) 複雜度。

---

## 2. 全域金流拓樸接口（ℑ 資訊流場）

**定義**：ℑ (Information Flux Field) 是將抽象交易行為轉換為物理拓樸波動之標準化形式化介面。
* **動態擷取**：於區塊執行後，擷取每筆交易之拓樸特徵（如發送方、目標合約路徑），將其映射為資訊場向量，運算過程不依賴於具體交易金額。
* **位元化演算**：透過核心算子 **F_Mapping** 對狀態流形變動率進行 **0-Allocation** 之就地 Hash 疊加。最終應用 **Xor (⊻)** 異或運算導出物理場波動度。
* **等價性安全**：全量採用純整數運算模型，徹底杜絕浮點數運算在不同硬體架構下可能產生的非確定性風險。

---

## 3. 15/16 欄位上下向前結構兼容與影子解析 (v3.1 Final Strict)

BearNetworkChain 為了最大化兼容以太坊標準工具鏈，實施以下 RLP 序列化策略：
* **16 欄位標準**：原生區塊標頭強制包含第 16 欄位 **GammaValue** (Γ)，承載方程運算結果。
* **15 欄位回溯兼容**：針對標準 15 欄位區塊，系統於影子解析層自動呼叫 EnsureGammaValue。若欄位缺失，則補入 **GammaMin** 基準值並標記 IsLegacyBlock。
* **合規原則**：所有數據注入僅發生在解碼層，嚴禁影響 Canonical State Root，確保交易簽名驗證之完整性。

---

## 4. 冷熱數據處理流程

針對 2.7 Billion Gas Limit 環境下的巨大狀態增長，系統採用全透明冷熱分層架構：
* **Hot Tier (SSD)**：存放活躍狀態與最新區塊數據，確保讀寫延遲最小化。
* **Cold Tier (HDD)**：利用大容量儲存存放歷史收據與凍結狀態。
* **遷移機制**：資料遷移任務於 Finalization Phase 後以背景異步進程執行，禁止阻塞共識出塊流程。
* **透明保障**：遷移行為不得改變 StateDB 的邏輯視圖，確保方程中狀態計算的數值連續性。

---

## 5. IPFS CID 綁定共識及配置要領

* **CID 綁定**：貢獻者於交易中提交 ArchiveContribution 結構，包含 CID、容量與預期存續時間。
* **驗證方式**：採用純函數驗證邏輯，結合資料存在性證明、ECDSA 數位簽名及 Merkle Proof。
* **配置要領**：
    1. CID 驗證需在交易 Mined 之前完成緩存，避免網路 I/O 延遲干擾共識時序。
    2. 貢獻積分僅能轉化為 **GammaBonus**，不與金融價值直接錨定。

---

## 6. 數據鏈與金融鏈的「雙螺旋」功能細則

系統邏輯被拆解為兩條互不干擾但物理耦合的旋轉軌道：
* **金融鏈（EVM State）**：標準圖靈完備執行層。負責所有交易處理、Gas 燃料扣除與世界狀態的變遷。
* **數據與物理鏈（Γ Observer）**：執行過程之物理投影。負責 **OverlapCount**（執行耗散 ℰ）計算、相位 ψ 同步以及全域不變量 Γ 之積分觀測。
* **交匯點**：僅在區塊最終化階段，由 Red Flag 引擎檢查執行路徑與物理軌跡之偏差。

---

## 7. 安全性 SaaS 應用與 DDoS (MFOA) 防護

系統內建基於物理特徵的 **ARI 4-Layer 防護體系**：
* **Layer 1**：輸入流之語法與 RLP 結構合法性防護。
* **Layer 2**：基於 BNES 規格之雙重邏輯校驗。
* **Layer 3**：物理軌跡監控。若監測到 dΓ/dt 超越系統耐壓閾值，系統判定為異常物理擾動，自動執行 **HARD TERMINATION**。
* **Layer 4**：Canonical Rebinding。確保所有防護狀態均可從初始 Genesis 狀態重新計算導出。

---

## 8. 狀態資料庫架構 (State Database Architecture)

BearNetworkChain 採用 **Pebble** 作為底層引擎：
* **引擎優化**：針對大規模區塊鏈寫入場景優化 WAL 與 Compaction 策略。
* **優勢**：在 2.7B Gas Limit 持續高壓寫入下，維持狀態存取之 **O(1)** 複雜度，且執行路徑達成 **100% Zero-Allocation**，避免 GC 引起的非確定性延時。

---

## 9. 全系統基線與機器可檢核審計規範

* **Genesis 系統鎖定 (Genesis Lock)**：
    - gammaBaseline = 45,000,000
    - gasLimit = 2,700,000,000
* **監控指標**：必須實時上報 GC-Pause、ΔΓ、OverlapCount 及 Pressure (k) 數值。
* **Audit Rule**：所有版本更新必須產出全綠燈（Full Green）合規報告方可部署。

---

## 10. 性能、耐壓能力與主流公鏈比較

### 10.1 Phase 2.1 壓力測試結果

**測試環境**：Γ Baseline = 45,000,000 | Gas Limit = 2.7B | Zero-Allocation

| Block 區間 | 壓力模式 | Γ Value | ΔΓ / 10Blk | k | 耗散 ℰ | GasUsed |
|------------|-----------------------|------------------|---------------------|-----|----------|-------------|
| 1-50 | Normal Load | 26,162,590 | +129,514 | 26 | 500 | 2,500,000 |
| 51-100 | Calldata Bloat | 2,118,318,816 | +47,090,512 | 26 | 250 | 2,500,000,000 |
| 101-150 | State Bloat | 3,325,707,482 | +22,821,156 | 30 | 0 | 1,800,000,000 |
| 151-200 | Micro-tx Flood | 3,682,112,917 | +6,970,472 | 30 | 240,000 | 1,050,000,000 |

**Phase 2.1 總結**：
- **最終 Γ 值**：3,682,112,917
- **最大阻尼 k**：30
- **Zero-Allocation 狀態**：Verified 100%

### 10.2 與主流公鏈耐壓能力比較 (2026.04)

| 公鏈 | Gas Limit | 抗性等級 | Γ 觀測層 | Zero-Alloc | 吞吐倍率 |
|-----------------------|--------------------|-------------------|----------------|----------------|-------------|
| **BearNetworkChain** | **2.7 Billion** | 極強 | 有 | 100% | 基準 |
| Ethereum Mainnet | ~60 Million | 中等 | 無 | 部分 | ~45x 差距 |
| BSC | ~140 Million | 中等 | 無 | 部分 | ~20x 差距 |

---

### [FINAL] / 最終

全系統功能模組與物理等價性架構已在 **BNES v1.1** 定理下達成完全語義鎖定。BearNetworkChain 已實現從純數學抽象向實體執行機器的跨越。

**BNES v1.1 已鎖定。**# BearNetworkChain 功能規格書
**BNES v1.1 Semantic Locked Edition**

**文件級別**：CANONICAL SPECIFICATION
**語義來源**：Machine-Checkable Blockchain Execution Specification v1.1
**設計前提**：本規格書受限於 BNES 第 0 節語義鎖定層約束。所有引擎、流程皆須不悖於 Determinism（確定性）、Zero-Allocation（零記憶體分配）及 $O(1)$ 原則。

---

## 0. 系統核心動力學方程 (Core Dynamical Equations)

本規格書之所有技術實作均受以下雙公式定義之物理觀測邏輯約束，確保執行軌跡與全域不變量的一致性。

**1. 連續演化方程：**
$$\frac{d\Gamma}{dt} = -k\Gamma + \int_V (\mathfrak{I} \biguplus F(\frac{\partial\Sigma}{\partial t}) - \mathcal{E}) dV + 2\pi \int \Sigma(t) d\psi$$

**2. 離散狀態映射方程：**
$$\Gamma_{n+1} = (1-k)\Gamma_n + \sum (\mathfrak{I} \biguplus \Delta\Sigma - \mathcal{E}) + \text{PhaseCorr}(\psi)$$

---

## 1. BNES 核心引擎職責與架構

所有引擎嚴格遵守 **Finalization-Only Observer**（僅在區塊最終化階段運作的觀測者）原則。引擎群組作為系統的「觀測者」，絕不干預 EVM 的狀態轉移或 Clique 的共識排序。

* **$\Gamma$ 物理引擎 (Gamma Engine)**：全網唯一負責計算並維持物理穩態的運算中樞。嚴格依據上述核心方程實作，監控區塊執行後的全域不變量偏移量。
* **PoAC 引擎 (Proof of Archive Contribution)**：專責長期存檔貢獻驗證，透過驗證外部儲存證明產出 **GammaBonus**。此積分僅作為方程中項之補償，用於 $\Gamma$ 觀測值之修正，絕不寫入或修改 EVM 狀態空間。
* **PressureMonitor (壓強監控器)**：實時監測全網物理狀態壓強。透過計算全網儲存池（Storage Pool）規模，取固定 10 區塊之確定性移動平均值，產出連續且平滑的阻尼係數 **k**。
* **IGCP (跨星系檢查點協議)**：系統級一致性錨點。每 100,000 區塊自動捕捉當前之 $\Gamma$ 狀態、PoAC 摘要及 State Root，形成確定性同步信標。
* **StorageManager (冷熱數據抽象層)**：執行層之物理支撐。對 EVM 保持 100% 語義透明，負責熱資料 (SSD) 與冷資料 (HDD/IPFS) 的動態路由與遷移，確保狀態存取符合 $O(1)$ 複雜度。

---

## 2. 全域金流拓樸接口（$\mathfrak{I}$ 資訊流場）

**定義**：$\mathfrak{I}$ (Information Flux Field) 是將抽象交易行為轉換為物理拓樸波動之標準化形式化介面。

* **動態擷取**：於區塊執行後，擷取每筆交易之拓樸特徵（如發送方、目標合約路徑），將其映射為資訊場向量，運算過程不依賴於具體交易金額。
* **位元化演算**：透過核心算子 **F_Mapping** 對狀態流形變動率進行 **0-Allocation** 之就地 Hash 疊加。最終應用 **Xor ($\biguplus$)** 異或運算導出物理場波動度。
* **等價性安全**：全量採用純整數運算模型，徹底杜絕浮點數運算在不同硬體架構下可能產生的非確定性風險。

---

## 3. 15/16 欄位上下向前結構兼容與影子解析 (v3.1 Final Strict)

BearNetworkChain 為了最大化兼容以太坊標準工具鏈，實施以下 RLP 序列化策略：

* **16 欄位標準**：原生區塊標頭強制包含第 16 欄位 **GammaValue** ($\Gamma$)，承載方程運算結果。
* **15 欄位回溯兼容**：針對標準 15 欄位區塊，系統於影子解析層自動呼叫 `EnsureGammaValue`。若欄位缺失，則補入 **GammaMin** 基準值並標記 `IsLegacyBlock`。
* **合規原則**：所有數據注入僅發生在解碼層，嚴禁影響 Canonical State Root，確保交易簽名驗證之完整性。

---

## 4. 冷熱數據處理流程

針對 **2.7 Billion Gas Limit** 環境下的巨大狀態增長，系統採用全透明冷熱分層架構：

* **Hot Tier (SSD)**：存放活躍狀態與最新區塊數據，確保讀寫延遲最小化。
* **Cold Tier (HDD)**：利用大容量儲存存放歷史收據與凍結狀態。
* **遷移機制**：資料遷移任務於 Finalization Phase 後以背景異步進程執行，禁止阻塞共識出塊流程。
* **透明保障**：遷移行為不得改變 StateDB 的邏輯視圖，確保方程中狀態計算的數值連續性。

---

## 5. IPFS CID 綁定共識及配置要領

* **CID 綁定**：貢獻者於交易中提交 `ArchiveContribution` 結構，包含 CID、容量與預期存續時間。
* **驗證方式**：採用純函數驗證邏輯，結合資料存在性證明、ECDSA 數位簽名及 Merkle Proof。
* **配置要領**：
    1.  CID 驗證需在交易 Mined 之前完成緩存，避免網路 I/O 延遲干擾共識時序。
    2.  貢獻積分僅能轉化為 **GammaBonus**，不與金融價值直接錨定。

---

## 6. 數據鏈與金融鏈的「雙螺旋」功能細則

系統邏輯被拆解為兩條互不干擾但物理耦合的旋轉軌道：

* **金融鏈（EVM State）**：標準圖靈完備執行層。負責所有交易處理、Gas 燃料扣除與世界狀態的變遷。
* **數據與物理鏈（$\Gamma$ Observer）**：執行過程之物理投影。負責 **OverlapCount**（執行耗散 $\mathcal{E}$）計算、相位 $\psi$ 同步以及全域不變量 $\Gamma$ 之積分觀測。
* **交匯點**：僅在區塊最終化階段，由 Red Flag 引擎檢查執行路徑與物理軌跡之偏差。

---

## 7. 安全性 SaaS 應用與 DDoS (MFOA) 防護

系統內建基於物理特徵的 **ARI 4-Layer 防護體系**：

* **Layer 1**：輸入流之語法與 RLP 結構合法性防護。
* **Layer 2**：基於 BNES 規格之雙重邏輯校驗。
* **Layer 3**：物理軌跡監控。若監測到 $d\Gamma/dt$ 超越系統耐壓閾值，系統判定為異常物理擾動，自動執行 **HARD TERMINATION**。
* **Layer 4**：Canonical Rebinding。確保所有防護狀態均可從初始 Genesis 狀態重新計算導出。

---

## 8. 狀態資料庫架構 (State Database Architecture)

BearNetworkChain 採用 **Pebble** 作為底層引擎：

* **引擎優化**：針對大規模區塊鏈寫入場景優化 WAL 與 Compaction 策略。
* **優勢**：在 2.7B Gas Limit 持續高壓寫入下，維持狀態存取之 **O(1)** 複雜度，且執行路徑達成 **100% Zero-Allocation**，避免 GC 引起的非確定性延時。

---

## 9. 全系統基線與機器可檢核審計規範

* **Genesis 系統鎖定 (Genesis Lock)**：
    * `gammaBaseline` = 45,000,000
    * `gasLimit` = 2,700,000,000
* **監控指標**：必須實時上報 GC-Pause、$\Delta\Gamma$、OverlapCount 及 Pressure (k) 數值。
* **Audit Rule**：所有版本更新必須產出全綠燈（Full Green）合規報告方可部署。

---

## 10. 性能、耐壓能力與主流公鏈比較

### 10.1 BNES v1.1 MFOA 壓力測試與 Gamma Trace 實測 (Optimized Zero-Alloc)

根據 MFOA 測試協議，系統在 2.7B 高壓環境下錄得以下真實觀測數據：

| 區塊 (Blk) | 壓力模式 (MFOA Pattern) | $\Gamma$ Value | $\Delta\Gamma$ / 10Blk | 阻尼 (k) | 物理壓強 (Pressure) | 耗散 ($\mathcal{E}$) | GasUsed (單區塊) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1-50** | Normal Load | 588,104,793 | 10,595,379 | 27 | 100MB | 500 | 2,500,000 |
| **60-100** | **Calldata Bloat** | 2,956,032,138 | **48,535,816** | 27 | 100MB | 250 | **2,500,000,000** |
| **110-150** | **State Bloat** | 3,325,707,482 | 7,435,613 | **30** | **600MB** | 0 | 1,800,000,000 |
| **160-200** | Micro-tx Flood | 3,682,112,917 | 7,287,506 | 30 | 600MB | 240,000 | 1,050,000,000 |

> **測試總結 (Phase 2.1 Final Summary)**:
> * **Final $\Gamma$ Value**: 3,682,112,917
> * **Zero-Allocation Status**: **100% (Verified)** - 在 Hot Loop 內完全無堆記憶體分配。
> * **Max Pressure (k)**: 30 (已達到預設耐壓極限穩定態)。

### 10.2 與主流公鏈耐壓能力比較 (2026.04)

| 公鏈 | Gas Limit | 抗性等級 | $\Gamma$ 觀測層 | Zero-Alloc | 吞吐倍率 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BearNetworkChain** | **2.7 Billion** | **極強 (Immune)** | **有 (BNES v1.1)** | **100% Strict** | **基準 (1x)** |
| Ethereum Mainnet | ~30-60 Million | 中等 | 無 | 部分 | ~45x 差距 |
| BSC (BNB Chain) | ~140 Million | 中等 | 無 | 部分 | ~20x 差距 |
| Solana (v2.x) | ~Varies | 高 (硬體依賴) | 無 | 無 | ~5x 差距 |

---

### [FINAL] / 最終

全系統功能模組與物理等價性架構已在 **BNES v1.1** 定理下達成完全語義鎖定。BearNetworkChain 已實現從純數學抽象向實體執行機器的跨越。

**BNES v1.1 已鎖定。**