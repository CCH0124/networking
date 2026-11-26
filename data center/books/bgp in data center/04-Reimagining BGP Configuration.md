# Reimagining BGP Configuration

### 1. 核心主旨（Core Thesis）
本章徹底解決了傳統 BGP 即使隱藏了鄰居 IP，實體介面底層仍需配置大量無實質轉發用途的 IP 位址，且設定檔仍深度綁定對端專屬 ASN 的維運瓶頸。透過結合 **IPv6 路由器通告（Router Advertisement）自動探索鏈路本地位址（Link-Local Address）** 與 **RFC 5549（以 IPv6 次一跳承載 IPv4 路由）**，創造出完全免配介面 IP 的 **BGP Unnumbered** 技術。在控制平面上，進一步以抽象的 **`remote-as external`** 取代具體 ASN 宣告，使全網交換器實現除本機 ASN 與 Router-ID 外完全一致的「餅乾模具（Cookie-cutter）」高度同質化配置，大幅降低資料中心的自動化門檻。

---

### 2. 關鍵術語與定義（Key Terminology）
*   **Numbered Interfaces（編號介面）**：傳統 Layer 3 網路設計中，必須為每個實體或邏輯介面端點配置獨立且同子網 IP 位址的介面模式。
*   **Unnumbered Interfaces（無編號介面）**：介面自身不配置獨立 IP 位址，而是向本機永遠不會失效的虛擬介面（通常為 Loopback 介面）借用（Borrow）IP 位址的運作機制。
*   **BGP Unnumbered**：一種無需在實體互聯鏈路上配置任何 IPv4 位址即可建立 BGP 對等會話並交換 IPv4/IPv6 路由的架構機制。
*   **IPv6 LLA / Link-Local Address（IPv6 鏈路本地位址）**：IPv6 協定在啟用介面時，依據 MAC 位址自動生成的專屬位址（如 `fe80::/10` 區段），其可達性嚴格受限於直連鏈路本身。
*   **IPv6 Router Advertisement / RA（IPv6 路由器通告）**：IPv6 鏈路層協議中由路由器週期性廣播的控制訊息，用以宣告本機的存在，並攜帶自身介面的 IPv6 LLA 與對應的硬體 MAC 位址。
*   **RFC 5549**：定義「在純 IPv6 網路中傳輸與路由 IPv4 封包」的擴展標準，核心規範為允許 BGP 在通告 IPv4 路由時，將次一跳（NEXTHOP）屬性直接填入 IPv6 位址（Extended Next-Hop）。
*   **Extended Nexthop Capability（擴展次一跳能力）**：RFC 5549 所規範的 BGP 能力協商欄位；BGP 雙方在建立會話時，必須在 OPEN 訊息中通告彼此支援以 IPv6 作為 IPv4 次一跳，方可啟用此轉發機制。
*   **169.254.0.1**：FRRouting（FRR）內部保留的特殊 IPv4 鏈路本地位址；用於在核心轉發表中充當指向對端 MAC 的偽次一跳（Dummy Next-Hop），配合靜態 ARP 表項驅動硬體晶片完成純 IPv4 轉發。
*   **`remote-as external`**：FRRouting 擴展的 BGP 設定關鍵字；宣告該對等連線屬於 eBGP 性質，使設定檔擺脫手動輸入具體對端 ASN 數值的限制。
*   **`remote-as internal`**：FRRouting 擴展的 BGP 設定關鍵字；宣告該對等連線屬於 iBGP 性質。

---

### 3. 各子章節核心架構與運作機制（Mechanisms & Workflows by Subsections）

```
         ┌──────────────────────────────────────────────────────────────────┐
         │            BGP Unnumbered 與 Cookie-Cutter 設定架構演進           │
         └────────────────────────────────┬─────────────────────────────────┘
                                          │
            ┌─────────────────────────────┴─────────────────────────────┐
            ▼                                                           ▼
┌─────────────────────────────────┐                       ┌─────────────────────────────────┐
│ 4.1-4.3 介面 IP 的數量代價與困境│                         │ 4.4 BGP Unnumbered 運作機制     │
│ • 4 Spines/32 Leaves = 256 個 IP│                        │ • 自動化：IPv6 RA 交換 LLA 與 MAC│
│ • 16 Spines/96 Leaves= 3072個 IP│────── 根除介面 IP ──▶  │ • RFC 5549: IPv4 路由掛載 IPv6 LLA│
│ • 僅為 BGP 建連，不具轉發意義   │                         │ • RIB/Zebra 注入 169.254.0.1+ARP│
│ • 借用 Loopback 發展 Unnumbered │                        │ • 硬體直接改寫對端 MAC 線速轉發 │
└─────────────────────────────────┘                       └────────────────┬────────────────┘
                                                                           │
                                                                           ▼
                                  ┌─────────────────────────────────────────────────────────┐
                                  │ 4.5 A remote-as By Any Other Name                       │
                                  │ • SP 跨行政網域才需驗證 ASN 防範巨額災難                │
                                  │ • 資料中心同屬單一維運單位，ASN 僅用於區分 eBGP/iBGP    │
                                  │ • 引入 remote-as external：免查對端 ASN、防範 Typo 錯建│
                                  └────────────────────────┬────────────────────────────────┘
                                                           │
                                                           ▼
                                  ┌─────────────────────────────────────────────────────────┐
                                  │ 4.6 終極同質化配置範本 (Summary)                        │
                                  │ • Leaf 與 Spine 設定全同，僅本機 ASN 與 Router-ID 不同  │
                                  │ • 零對端資訊依賴 (Zero Peer-Specific Info)，自動化極簡  │
                                  └─────────────────────────────────────────────────────────┘
```

#### 4.1 The Need for Interface IP Addresses and remote-as（介面 IP 位址與 remote-as 的傳統依賴）
*   **傳統 TCP/IP 限制**：BGP 構建於 TCP/IP 之上，建立會話前必須取得對端 IP 位址；在無介面位址且未額外通告的情況下，路由器無法主動感知對等體位置。
*   **雙重人為瓶頸**：
    1.  網路營運者必須在每條鏈路兩端配置具體的 IPv4 位址（如 `/31` 網段），這些位址除了建立 BGP 會話外從不對外傳播，純屬電信營運商時代的歷史遺留包袱（Meaningless holdover）。
    2.  BGP 設定檔強制依賴對端的 `remote-as`，使得每台設備必須預先獲知鄰居的拓撲屬性，破壞了範本的通用性。

#### 4.2 The Numbers on Numbered Interfaces（編號介面的位址代價與哲學探討）
*   **位址數量膨脹模型**：
    *   一個 4 台 Spine、32 台 Leaf 的基礎兩層 Clos 網路：需耗費 $4 \times 32 \times 2 = 256$ 個互聯 IP 位址。
    *   擴展至 4 台 Spine、96 台 Leaf：需耗費 $4 \times 96 \times 2 = 768$ 個 IP 位址。
    *   大型架構 16 台 Spine、96 台 Leaf：需耗費 $16 \times 96 \times 2 = \mathbf{3,072}$ 個介面 IP 位址。
    *   **維運痛點**：自動化程式必須維護複雜的陣列變數並動態派發給各連接埠，極度容易因人工輸入或演算法對齊疏失而報錯中斷。
*   **IP 歸屬的哲學歧異（Node vs. Interface）**：
    *   *傳統硬體路由器觀點*：IP 嚴格屬於「介面（Interface）」。若某介面收到 ARP 請求，即使目標 IP 屬於本機其他介面，路由器預設堅決不回應（除非手動開啟 `proxy-arp`）。
    *   *Linux 核心觀點*：IP 屬於「節點（Node）」。為了最大化通訊可行性，只要主機擁有該 IP，無論自哪個介面收到 ARP 請求皆會主動回應。
*   **ICMP 與 Traceroute 迷思**：傳統觀念認為介面必須具備獨立 IP，ICMP 回應時才能標識故障入站介面以供 Traceroute 除錯。但在 Clos 拓撲中，兩節點間多為單一實體鏈路，因此利用節點 IP 即可直接推導出進出介面，**Traceroute 在無編號環境下依然能精確運作**。

#### 4.3 Unnumbered Interfaces（無編號介面的歷史與實作）
*   **借用機制（Borrowing IP）**：無編號介面並非完全沒有 IP，而是借用節點上永遠保持 UP 狀態的 **Loopback 介面 IP** 作為自身的識別。
*   **協定相容性**：
    *   **IS-IS**：原生不基於 IP 運行，天然支援無編號介面。
    *   **OSPF**：早期 RFC 即規範了透過借用位址運作的 Unnumbered 模式，在開源 FRRouting 及部分生產環境中已被廣泛驗證。
    *   **BGP**：長年缺乏類似的自動發現機制，直至 IPv6 與 RFC 5549 的引入才取得重大突破。

#### 4.4 BGP Unnumbered（BGP 無編號運作技術剖析）

* 如果必須靠路由協定來通告路徑可達性，那路由協定本身最初又是如何知道該怎麼連上它的對等鄰居（peer）？IGP 協定（如 OSPF）靠鏈路本地多點傳送（link-specific multicast）解決，但運行在 TCP 之上的 BGP 必須使用單點傳送（unicast），因此傳統做法仰賴介面上的共享直連子網路（shared subnet）。

* 傳統無編號方案（僅配 `/32` Loopback IP）在 BGP 上的困境：若每個節點只配置一個 `/32` IP 位址而不在介面上配共享子網路，BGP 鄰居之間就無法透過直連路由互通；管理員必須在每台交換器上手動為對端的 `/32` 位址設定靜態路由（static map），並精確對應每個實體連接埠，這會造成沉重且不切實際的維運負擔。

* 突破口：IPv6 與鮮為人知的標準 RFC 5549：既然連 BGP 的動態鄰居（dynamic neighbors）功能都無法真正有意義地簡化配置，要做到「完全無需人工設定介面位址就能自動發現鄰居 IP」，最終答案就是引入 IPv6（鏈路本地位址自動發現）以及冷門卻關鍵的標準 RFC 5549。

##### 4.4.1 IPv6 Router Advertisement（IPv6 路由器通告的自動化探索）
1.  **零配置特性**：IPv6 介面啟用時會依據硬體 MAC 自動生成唯一的 Link-Local Address（LLA）。
2.  **RA（Router Advertisement, RA）封包探索**：FRRouting 原生實作了 IPv6 RA 協定；當無 IPv4 的介面啟用 BGP 時，交換器會自動透過 RA 向對端宣告自身的 **IPv6 LLA 與對應的實體 MAC 位址**。
3.  **無須掌握 IPv6**：此過程完全無需營運者規劃 IPv6 全域網段，亦**不涉及任何 IPv4-in-IPv6 封裝或通道技術（No tunneling of any sort）**，僅單純利用 LLA 建立 TCP 連線。

##### 4.4.2 RFC 5549 轉發機制與軟硬體流程
1.  **協定傳輸與次一跳宣告**：BGP 本身具備 Multiprotocol 能力，可在 IPv6 的 TCP 連線上交換 IPv4 UPDATE 封包。依據 RFC 5549 規範，通告 IPv4 路由（如 `10.1.1.0/24`）時，其 NEXTHOP 屬性直接填入對端的 **IPv6 LLA**。
2.  **RIB / Zebra 轉發轉換流程**：
    *   BGP 選定該路徑為 Best Path 後，將帶有 IPv6 LLA 次一跳的 IPv4 路由下發給 Routing Information Base（RIB / Zebra 進程）。
    *   **靜態 ARP 注入**：RIB 進程在轉發表中建立一筆指向特殊保留位址 **`169.254.0.1`** 的靜態 ARP 表項，並綁定自 RA 學得的對端實體 MAC 位址：
        ```text
        ARP: 169.254.0.1 dev swp1 lladdr 00:00:01:02:03:04 PERMANENT
        ```
    *   **核心路由注入**：RIB 進程將核心路由條目的次一跳改寫為 `169.254.0.1`，出介面設為對等鏈路（如 `swp1`）：
        ```text
        ROUTE: 10.1.1.0/24 via 169.254.0.1 dev swp1
        ```
3.  **封包硬體線速轉發**：當伺服器 IPv4 封包抵達交換器時，ASIC 晶片查詢轉發表命中該路由，依據靜態 ARP 將封包二層目的 MAC 直接置換為對端的 MAC 位址（`00:00:01:02:03:04`），隨即透過 `swp1` 送出，**整個資料平面維持 100% 原生純 IPv4 封包轉發**。
4.  **失效感知與拆卸**：當實體線路中斷或對端停止發送 RA 時，本機 RA 進程通知 RIB 移除該 LLA 與 MAC，RIB 立即拆除靜態 ARP 並宣告次一跳不可達，BGP 隨即撤回對應路由，具備與實體鏈路同等的收斂靈敏度。

##### 4.4.3 BGP Capability 協商與互通性（Capability & Interoperability）
*   **Extended Nexthop 協商**：雙方在 BGP OPEN 階段透過宣告 **`Extended nexthop`** 能力達成共識。FRR 在偵測到基於未配 IPv4 介面的 BGP Peering 時會自動啟用此協商。
*   **跨架構互通性（Interoperability）**：
    *   若路由器 B 支援 RFC 5549，而鄰居 A（傳統 IPv4 介面）與鄰居 D（Unnumbered 介面）混合並存。
    *   **出站改寫規則**：BGP 遵循 eBGP 原生規範，在轉發路由時自動將 NEXTHOP 改寫為自身相應介面的 IP；向 D 通告時填入自身 IPv6 LLA，向 A 通告時填入自身 IPv4 介面位址，實現與傳統網路的無縫混編。

    ![alt text](images/4-2.png)

    混合環境下的雙向下一跳自動轉換上圖運作解析：
        * 由傳統設備通告至 RFC 5549 設備：路由器 B 與 D 支援 RFC 5549，而 A 與 C 不支援（因此 B-A 與 B-C 鏈路上配有 IPv4 介面位址）。當 A 向 B 宣告 10.1.1.0/24 時，帶入的是 A 的 IPv4 位址；B 轉發給支援 RFC 5549 的 D 時，會自動將 NEXTHOP 換成 B 的 IPv6 LLA，而轉發給不支援的 C 時則使用 B 的 IPv4 介面位址。
        * 反向由 RFC 5549 設備通告至傳統設備：當 D 宣告路由給 B 時，使用的是 D 的 IPv6 LLA；而 B 收到後再轉發給不支援 RFC 5549 的 A 與 C 時，會自動將 NEXTHOP 改寫為 B 對應介面的 IPv4 位址，讓傳統路由器完全無需感知底層的 IPv6 鏈路。   

#### 4.5 A remote-as By Any Other Name（以語義關鍵字取代具體 ASN）
*   **傳統需手動輸入 ASN 的兩大主因**：
    1.  *跨行政網域安全性*：在 Internet 上誤連外部 AS 會導致重大的財務損失與全網路由污染，必須強制驗證對端 ASN。
    2.  *運作規則區分*：識別該 Session 應遵守 iBGP 還是 eBGP 規則。
*   **資料中心場景的重構**：資料中心內部為單一管理實體，無跨域污染風險。FRRouting 擴展了語法關鍵字：
    *   **`neighbor <NAME> remote-as external`**：自動比對 BGP OPEN 訊息中的 ASN；只要其與本地 ASN 不同，即按 eBGP 規則建連。
    *   **為何不能完全省略語法**：保留此命令能**防止打字錯誤（Typo prevention）**；避免在設定計時器時不慎輸入錯誤的介面名稱或 IP，導致 BGP 系統在記憶體中意外衍生出非預期的殭屍對等體（Spurious peer data structures）。

#### 4.6 終極同質化配置範本（Summary）

在結合了 Prefix-list、Route-map、BGP Unnumbered 與 `remote-as external` 後，全資料中心 Leaf 與 Spine 的設定檔縮減至極致：
*   **全網共用邏輯**：過濾策略（`ACCEPT_DC_LOCAL`）、對等群組（`ISL`）、`remote-as external` 完全一致。
*   **唯一相異參數**：僅剩本機的 **`router bgp <ASN>`** 與 **`bgp router-id <Loopback IP>`**（以及 Spine 具備較多的下聯介面數量），達成 100% 消除對端相依性的無狀態設定樣板。

---

### 5. 技術權衡、限制與比較（Trade-offs & Comparisons）

#### 5.1 介面定址模式比較：傳統編號介面 vs. BGP Unnumbered

| 比較維度 | 傳統編號介面（Numbered Interfaces） | BGP Unnumbered（RFC 5549） |
| :--- | :--- | :--- |
| **IP 位址消耗** | 隨 Spine/Leaf 規模劇烈攀升（數百至數千個 `/31` 位址）。 | **完全為 0**；僅需指派本機 Loopback IP。 |
| **自動化邏輯負擔** | 極重；需在 Ansible/Chef 中維護龐大的介面 IP 變數對照表。 | **極輕**；直接引用交換器標準實體連接埠名稱（`swpX`）。 |
| **接線容錯與除錯** | 可藉由兩端是否位於同子網判定佈線正確性。 | 需結合 LLDP、PTM 或自動探索工具輔助校驗實體接線。 |
| **Traceroute 支援** | 可精準反饋接收封包的特定實體入站介面 IP。 | **完全可用**；但顯示的是路由器節點 IP（Loopback）而非介面 IP。 |
| **資料平面轉發機制** | 原生純 IPv4 封包轉發。 | **原生純 IPv4 封包轉發**（透過靜態 ARP 達成，無封裝/無通道開銷）。 |
| **維護成本** | 介面 IP 變更需重構底層與 BGP 對應配置。 | 即插即用；更換故障線路或交換器時無需重算任何互聯網段。 |

#### 5.2 對等體 ASN 宣告方式比較：具體 ASN vs. `remote-as external`

| 比較維度 | 指定具體 ASN（Traditional `remote-as <ASN>`） | 指定抽象語意（FRR `remote-as external`） |
| :--- | :--- | :--- |
| **樣板通用度 (Portability)**| **低**；每個交換器群組必須依照對端設備填入不同 ASN。 | **極高**；同一份設定檔可通套於所有 Leaf 與 Spine。 |
| **適用場景** | 跨企業/電信商之公網邊界互聯（防止意外互聯）。 | 單一企業自主掌控之資料中心內部 Clos Fabric。 |
| **配置防呆機制** | 雙向鎖定 ASN，嚴格阻絕連線至非預期 AS 號碼。 | 透過保留命令宣告，防範介面名稱拼寫錯誤產生游離對等體結構。 |

---

### 6. 關鍵實務規範與重點數據（Key Takeaways & Metrics）

1.  **介面位址膨脹規模計算**：在標準兩層 Clos 網路中，4 台 Spine 與 32 台 Leaf 需耗用 **256 個 IP**；4 台 Spine 與 96 台 Leaf 需耗用 **768 個 IP**；16 台 Spine 與 96 台 Leaf 則需耗用高達 **3,072 個介面 IP 位址**。
2.  **封裝與通道開銷**：BGP Unnumbered 採用純粹的二層 MAC 改寫機制，**完全不使用任何 IPv4-in-IPv6 通道封裝（No tunneling of any sort）**，不會增加 MTU 負擔或產生額外的封包標頭。
3.  **FRR 保留虛擬閘道 IP**：在 FRRouting 實作中，**`169.254.0.1`** 為系統底層**寫死且無法藉由設定更動（Cannot be changed through a configuration option）**的內部保留 IPv4 鏈路本地位址，專門用於靜態 ARP 映射。
4.  **BGP Extended Nexthop 協商要求**：RFC 5549 的運作前提是雙方路由器必須在 BGP OPEN 訊息中同時成功通告 **`Extended nexthop`** 能力，否則無法建立此模式之 Peering。
5.  **線路中斷感知反應**：當實體線路中斷或遠端停止廣播 RA 時，本地 RA 模組會主動自 RIB/Zebra 抹除該 LLA 與 MAC，並**同步銷毀靜態 ARP 表項**，促使 BGP 立即將指向該介面的所有路由完全撤銷。
6.  **FRRouting 生產環境終極簡化設定清單（Golden Configuration Checklist）**：
    *   全域路由策略過濾：`ip prefix-list` 與 `route-map ACCEPT_DC_LOCAL`。
    *   宣告直連路由重分發：`redistribute connected route-map ACCEPT_DC_LOCAL`。
    *   定義對等體群組：`neighbor peer-group ISL`。
    *   抽象對端屬性：`neighbor ISL remote-as external`。
    *   實體介面無號宣告：`neighbor <swpX> interface peer-group ISL`。
    *   全網設備**僅需替換 2 處節點參數**：`router bgp <ASN>` 與 `bgp router-id <Loopback IP>`。
