# How BGP Has Been Adapted to the Data Center

### 1. 核心主旨（Core Thesis）
主要解決傳統 **BGP** 原生為電信服務提供者（Service Provider）設計時，偏重「跨邊界穩定性」而非「快速收斂」與「密集多路徑負載均衡」，因而不適用於資料中心內部環境的問題。依據 **RFC 7938** 的規範，現代資料中心將 **eBGP** 作為唯一的內部路由協定，並透過重新規劃 **ASN 分配模型**消除 **Path Hunting**、啟用 **`bestpath as-path multipath-relax`** 實現多路徑等分轉發，以及將計時器激進調優（如 Keepalive/Hold 設為 3s/9s、Advertisement Interval 設為 0），使 BGP 在兼具穩健性與原生多協定支援的同時，達到匹敵傳統內部閘道協定（IGP）的極速收斂效能。

---

### 2. 關鍵術語與定義（Key Terminology）
*   **eBGP（外部邊界閘道協定 / External BGP）**：建立在不同自治系統（ASN）之間的 BGP 連線模式；在資料中心內被選為核心協定，具備直覺的轉發邏輯與成熟的生態支援。
*   **iBGP（內部邊界閘道協定 / Internal BGP）**：在同一自治系統內部運行的 BGP 模式；因最佳路徑演算規則繁瑣、屬性處理複雜且多節點通告相同路徑時的多路徑支援受到限制，因而不作為資料中心首選。
*   **Path Hunting（路徑尋找 / 路徑探尋）**：路徑向量（Path-vector）協定在節點斷線時，因缺乏全網實體鏈路狀態感知，而反覆嘗試遍歷所有備用 AS 路徑直到收斂的現象，本質為距離向量協定「計數到無限大（Count-to-infinity）」的變形。
*   **Private ASN（私有自治系統號碼）**：未在網際網路公開註冊、專供企業內部使用的 ASN 區段；分為 2-byte（64512～65534，約 1,023 個）與 4-byte（4200000000～4294967294，約 9,500 萬個）兩種規格。
*   **`bestpath as-path multipath-relax`**：一項修改 BGP 最佳路徑演算法的關鍵設定參數；允許路由器在比較多條路徑時，只要 **AS_PATH 長度相同**即可視為等價路徑，跳過對具體 ASN 序列內容必須完全一致的嚴格檢查。
*   **Advertisement Interval（通告間隔時間 / 最小路由通告間隔）**：BGP 向特定對等體發送路由更新時的最小等待區間；在該時間窗內的異動事件會被整批打包送出。
*   **Keepalive Timer / Hold Timer（保活計時器 / 保持計時器）**：用於檢測對等端節點或 BGP 進程是否存活的心跳機制；節點定期發送 Keepalive 封包，若超過 Hold Time 未收到任何 Keepalive，則宣告會話中斷並重置狀態機。
*   **Connect Timer（連線重試計時器）**：當 BGP 與對等端建立 TCP 連線失敗時，等待下一次重新發起連線嘗試的冷卻時間。
*   **Bidirectional Forwarding Detection / BFD（雙向轉發偵測）**：用於在單跳或雙向實體線路異常（如光纖斷線或接線錯誤形成單向鏈路）時，實現亞秒級（Subsecond）故障感知的輕量級硬體/軟體連線檢測協定。

---

### 3. 各子章節核心架構與運作機制（Mechanisms & Workflows by Subsections）

```
               ┌──────────────────────────────────────────────────────────────┐
               │           BGP 在資料中心（Clos Fabric）的適配與改造            │
               └──────────────────────────────┬───────────────────────────────┘
                                              │
                 ┌────────────────────────────┴────────────────────────────┐
                 ▼                                                         ▼
┌─────────────────────────────────┐                       ┌─────────────────────────────────┐
│ 2.1 How Many Routing Protocols? │                       │ 2.2 Internal BGP or External BGP│
│ • 摒棄 SP 傳統疊加架構 (IGP+BGP)│                       │ • 捨棄 iBGP (配置旋鈕多、多路徑受限)│
│ • BGP 即為單一內部協定 (No IGP) │                       │ • 全網採 eBGP (跨廠商成熟、邏輯直觀) │
└────────────────┬────────────────┘                       └────────────────┬────────────────┘
                 │                                                         │
                 └────────────────────────────┬────────────────────────────┘
                                              │
                                              ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│ 2.3 ASN Numbering & Path Hunting 消除機制                                                 │
│ • 問題根源：若所有交換器採獨立 ASN，節點離線引發大規模 Path Hunting 訊息風暴與流量遺失   │
│ • 分配模型：                                                                              │
│   - ToR：各自獨立 ASN                                                                     │
│   - Leaves：同 Pod 內共享相同 ASN，跨 Pod 採不同 ASN                                      │
│   - Interpod Spines：全網共享相同 ASN (如 65534)                                          │
│ • 抑制原理：利用 AS_PATH 環路偵測 (Loop-detection) 主動丟棄含自身 ASN 的更新，直接撤回路由│
│ • 伴隨代價：無法進行路由彙總 (Route Summarization)，否則單一鏈路中斷將引發封包黑洞        │
└─────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                              │
                 ┌────────────────────────────┴────────────────────────────┐
                 ▼                                                         ▼
┌─────────────────────────────────┐                       ┌─────────────────────────────────┐
│ 2.4-2.5 Best Path & Multipath   │                       │ 2.6 Slow Convergence Timers     │
│ • 8 大決策標準 (W-L-L-A-O-M-E-N)│                       │ • 傳統 SP 預設值極端緩慢 (30s/180s) │
│ • DC 核心僅看 AS_PATH           │                       │ • Advertisement Interval: 30s ➜0s│
│ • 啟用 multipath-relax 消除 ASN │                       │ • Keepalive/Hold: 60s/180s ➜3s/9s│
│   序列差異，實現雙網卡/Anycast ECMP│                    │ • Connect Timer: 60s (冷卻重試) │
└────────────────┬────────────────┘                       └────────────────┬────────────────┘
                 │                                                         │
                 └────────────────────────────┬────────────────────────────┘
                                              │
                                              ▼
               ┌──────────────────────────────────────────────────────────────┐
               │ 2.7 Default Configuration for the Data Center (FRRouting)    │
               │ • Multipath 預設啟用 (eBGP/iBGP) • Advertisement Interval = 0│
               │ • Timers: 3s 9s                  • 啟用鄰居狀態變化日誌記錄  │
               └──────────────────────────────────────────────────────────────┘
```

#### 2.1 How Many Routing Protocols?（需要運行幾種路由協定？）
*   **傳統模型運作機制**：在服務提供者或傳統企業網中，BGP 依賴底層 IGP（如 OSPF、IS-IS 或 EIGRP）來學習前綴並建立連線。
*   **資料中心純化機制**：在資料中心內部，**BGP 就是唯一的內部路由協定（BGP *is the* internal routing protocol）**，底層無須運行任何其他路由協定。

#### 2.2 Internal BGP or External BGP（選擇內部 BGP 還是外部 BGP？）
*   **eBGP 獲選因果邏輯（Why eBGP）**：
    1.  雖然整個資料中心屬於單一管理網域（Single Administrative Domain），但 **eBGP 成為主流部署標準**。
    2.  iBGP 的最佳路徑選徑演算法極其繁瑣，路由轉發與前綴屬性處理規則複雜，且需要調整大量難以理解的設定旋鈕（Knobs）。
    3.  當同一條路徑由兩個不同節點通告時，iBGP 的多路徑支援存在嚴苛限制，排除困難。
    4.  歷史與生態考量：eBGP 擁有更全面、成熟且穩健的多廠商與開源軟體實作（如 2012 年前許多 iBGP 實作存在較多軟體缺陷），避免了供應商鎖定。

#### 2.3 ASN Numbering（自治系統編號與分配模型）
*   **私有 ASN 的選用原則**：
    1.  2-byte 私有區段僅提供 1,023 個可用 ASN（64512～65534），在大規模資料中心中需依賴 `allowas-in` 等繁瑣機制。
    2.  **4-byte ASN** 提供高達近 9,500 萬個私有 ASN（4200000000～4294967294），所有主流路由軟體皆原生支援，為超大規模資料中心最佳解。
*   **Path Hunting 問題的成因流程**：
    1.  當每個節點皆分配獨立 ASN 時，若終端節點（如 R4 及其前綴 10.1.1.1）故障離線。
    2.  上游節點 R2 失去最佳路徑，因無法感知 R4 實體狀態，會改選來自鄰居 R1 的備用路徑（帶有 AS_PATH `[R1, R3, R4]`）並發送給 R1。
    3.  此時 R3 的撤回訊息尚未同步抵達 R1，導致各節點持續尋找（Hunt）不存在的路徑，在稠密 Clos 網路中引發巨量 BGP 訊息風暴並延長封包丟失時間。

    ```text
    # A sample topology to explain path hunting
                         R2
                    +----------+
                    | : : : :  |
                    | : : : :  |
                    +----------+
                     /        \
                    /          \
                   /            \
        +----------+            +----------+
    R1  | : : : :  |            | : : : :  |  R4
        | : : : :  |            | : : : :  |  10.1.1.1
        +----------+            +----------+
                   \            /
                    \          /
                     \        /
                    +----------+
                    | : : : :  |
                    | : : : :  |
                    +----------+
                         R3

    ```
*   **標準 Clos ASN 分配模型（RFC 7938 規範）**：
    1.  **ToR 交換器**：每台 ToR 擁有專屬獨立的 ASN。
    2.  **Leaf 交換器**：同一個 Pod 內的所有 Leaf 共享相同的 ASN；跨 Pod 的 Leaf 則分配不同的 ASN。
    3.  **Spine 交換器**：所有 Interpod Spines **共享同一個 ASN**（例如 65534）。
    *   **抑制 Path Hunting 的運作機制**：利用 BGP 原生的 **AS_PATH 環路偵測（Loop Detection）**。當 Leaf 或 Spine 收到包含自身 ASN 的路徑通告時，會在選徑計算前直接判定為環路並予以丟棄，迫使節點僅發送單純的 Route Withdrawal，立即將失效前綴從轉發表中清除。

    ![Sample ASN numbering in a Clos topology](images/2-2.png)


*   **伴隨限制：禁止路由彙總（No Route Summarization）**：
    *   若共享 ASN 的兩台交換器（如 R2、R3）對外通告彙總網段（如 10.1.1.0/24），當 R2 與其直連子網 10.1.1.1 斷線時，因 AS_PATH 環路防護無法借道 R3，而上游節點仍會將 10.1.1.1 的封包負載均衡送往 R2，造成隨機黑洞棄包。因此，**此 ASN 架構下必須精確通告明細路由，不可彙總**。

> ASN 的用途包括識別路由迴圈（routing loops）、決定通往某個網段前綴（prefix）的最佳路徑，以及將路由策略（routing policies）與特定網路關聯起來

#### 2.4 Best Path Algorithm（最佳路徑演算法）
*   **8 大決策標準記憶法**：書中引用口訣 **“Wise Lip Lovers Apply Oral Medication Every Night”**：
    1.  **W** - Weight
    2.  **L** - LOCAL_PREFERENCE
    3.  **L** - Locally Originated
    4.  **A** - **AS_PATH**（資料中心內唯一關鍵標準）
    5.  **O** - ORIGIN
    6.  **M** - MED
    7.  **E** - eBGP over iBGP
    8.  **N** - NextHop IGP Cost
*   在純 eBGP Clos 拓撲中，前三項通常相等或未設定，系統直接透過第 4 項 **AS_PATH 長度**裁定最佳路徑。

#### 2.5 Multipath Selection（多路徑選擇與放寬機制）
*   **原生多路徑失效場景**：BGP 原生 ECMP 規範極嚴，要求候選路徑除了 8 項標準相等外，**AS_PATH 內的所有 ASN 序列必須逐字完全吻合**。此限制會在以下場景破壞負載均衡：
    1.  **Dual-attached 伺服器**：伺服器雙上聯至同機架內不同 ASN 的 ToR（如 AS 64600 與 AS 64601），Spine 收到的路由其 AS_PATH 長度皆為 1，但具體 ASN 不同，導致 Spine 僅能二選一無法多路徑分流。
    2.  **虛擬服務（Virtual Services / Anycast VIP）**：跨機架伺服器通告相同的 Service VIP，Spine 收到來自不同 ASN 的等長路由，同樣因 ASN 不同而無法多路徑轉發。
*   **解決方案**：全網交換器配置 **`bgp bestpath as-path multipath-relax`**。
    *   **運作原理**：最佳路徑演算法只要比對 AS_PATH 長度相同，即跳過具體 ASN 比對，直接允許進入多路徑轉發表。

![Dual-attached server](images/2-4.png)

#### 2.6 Slow Convergence Due to Default Timers（預設計時器導致收斂緩慢）
*   **Advertisement Interval（通告間隔）**：
    *   *預設值*：eBGP 為 30 秒（iBGP 為 0 秒）。
    *   *機制與調整*：電信環境用以抑制震盪，但資料中心內延遲 30 秒更新將造成嚴重災難；**強制設定為 0 秒**，使更新即時發送，收斂速度可比擬 OSPF。
*   **Keepalive 與 Hold Timers（保活與保持時間）**：
    *   *預設值*：Keepalive 60 秒，Hold Time 180 秒（3 分鐘）。
    *   *機制與調整*：單跳 eBGP 實體斷線會立即觸發介面 Reset，但為捕捉單向線路故障（One-way cabling）或 **BGP 軟體進程當死（Process hanging）**，**必須將 Keepalive/Hold 調緊為 3 秒與 9 秒**。
*   **Connect Timer（連線重試時間）**：
    *   *預設值*：60 秒。
    *   *機制與調整*：連線建立失敗時等待 1 分鐘才重試；在鏈路復原或節點重開機時會拖慢會話重建，建議縮短（如 FRR 範本調為 5 秒）。

#### 2.7 Default Configuration for the Data Center（資料中心的標準預設範本）
*   跨管理網域時需嚴格手動配置所有參數，但在單一資料中心內，繁瑣的旋鈕（Knobs）極易引發人為配置疏失。
*   Modern 資料中心開源軟體套件（如 **FRRouting / FRR**）採用針對資料中心最佳實踐（Best Practice）的預設值，大幅縮減設定檔長度以利自動化。

---

### 4. 技術權衡、限制與比較（Trade-offs & Comparisons）

#### 4.1 BGP 模式評估：eBGP vs. iBGP

| 比較維度 | 外部 BGP（eBGP - 資料中心標準） | 內部 BGP（iBGP） |
| :--- | :--- | :--- |
| **管理網域歸屬** | 邏輯上將各級交換器切分為獨立 AS，打破單一 AS 概念。 | 嚴格符合單一企業管理網域的傳統定義。 |
| **多路徑支援 (ECMP)** | 搭配 `multipath-relax` 可無縫跨 ASN 實現全路徑等分轉發。 | 在兩節點通告相同路由時，多路徑實作存在限制且處理解法極其繁瑣。 |
| **選徑與屬性複雜度** | 直觀單純，依賴 AS_PATH 長度與防環機制。 | 包含額外 Match 條件、轉發規則嚴苛、屬性繁瑣且容易困擾維運人員。 |
| **軟體實作穩定性** | 歷史悠久、各廠商實作功能完整且健壯，無 Vendor Lock-in。 | 歷史實作 Bug 較多（尤其 2012 年前），功能完整度受限。 |

#### 4.2 ASN 空間規格比較：2-Byte ASN vs. 4-Byte ASN

| 比較維度 | 2-Byte 私有 ASN | 4-Byte 私有 ASN（RFC 7938 推薦） |
| :--- | :--- | :--- |
| **可用私有數量** | **1,023 個**（64512～65534）。 | **接近 9,500 萬個**（4200000000～4294967294）。 |
| **大規模擴展性** | 不足。交換器超過 1,023 台時需開啟 `allowas-in` 旋鈕重複利用 ASN。 | 極高。可輕易滿足全球最大規模超大型資料中心對所有節點的定址需求。 |
| **相容性支援** | 所有傳統舊設備皆支援。 | 現代所有商業及開源路由軟體（如 FRR）皆全面支援。 |

#### 4.3 計時器設定策略：電信服務提供者模式 (SP) vs. 資料中心模式 (DC)

| 計時器參數 | 電信提供者預設值 (SP Defaults) | 資料中心調優值 (DC Best Practice) | 調優因果邏輯（Why） |
| :--- | :--- | :--- | :--- |
| **Advertisement Interval** | 30 秒（eBGP） | **0 秒** | 消除人為發布延遲，使網路拓撲變更立即可見，達到 IGP 級別的收斂速度。 |
| **Keepalive / Hold** | 60 秒 / 180 秒 | **3 秒 / 9 秒** | 180 秒在資料中心過於漫長；縮短至 9 秒可快速剔除進程當死或單向線路故障節點。 |
| **Connect Timer** | 60 秒 | **5 秒**（常見於 FRR 設定） | 縮短 TCP 建連失敗時的冷卻等待，加速鏈路修復或重開機後的會話重組。 |

---

### 5. 關鍵實務規範與重點數據（Key Takeaways & Metrics）

1.  **RFC 規範標準**：BGP 適配資料中心的完整架構與修改規範由 **RFC 7938** 定義（由微軟 Azure 團隊等工程師主導推動）。
2.  **2-Byte 私有 ASN 範圍與數量**：**64512～65534**，共計僅約 **1,023 個**可用 ASN。
3.  **4-Byte 私有 ASN 範圍與數量**：**4200000000～4294967294**，共計約 **9,496 萬個（近 95 million）**可用 ASN。
4.  **Clos ASN 配置原則**：
    *   ToR：各自獨立唯一 ASN。
    *   Leaves：同 Pod 內共享相同 ASN，跨 Pod 採不同 ASN。
    *   Interpod Spines：全網共享相同 ASN（範例中常設為 65534 或 65500）。
5.  **嚴格路由通告限制**：在此 ASN 模型下，**嚴禁進行路由彙總（Route Summarization is not possible）**，否則會因 AS_PATH 環路抑制導致隨機流量黑洞；必須全數通告明細前綴。
6.  **多路徑放寬必備指令**：全網必須配置 **`bgp bestpath as-path multipath-relax`**，否則 dual-attached 主機與 Anycast 虛擬服務將喪失 ECMP 負載均衡能力。
7.  **FRRouting 生產環境四大預設規範（Best Practices Checklist）**：
    *   `Multipath enabled for eBGP and iBGP`（預設啟用多路徑）
    *   `Advertisement interval set to 0`（通告間隔設為 0 秒）
    *   `Keepalive and Hold timers set to 3s and 9s`（心跳與保持計時器設為 3 秒與 9 秒）
    *   `Logging adjacency changes enabled`（`bgp log-neighbor-changes`，啟用鄰居狀態變更日誌）
8.  **故障檢測輔助協定**：單跳 eBGP 依賴介面狀態立即感知斷線，單向線路檢測可結合 **BFD（Bidirectional Forwarding Detection）** 提供亞秒級（Subsecond）偵測，而 BGP 進程死鎖則仰賴 3s/9s 計時器防護。
