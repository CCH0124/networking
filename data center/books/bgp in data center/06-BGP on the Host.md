# BGP on the Host

### 1. 核心主旨（Core Thesis）
隨著現代資料中心微服務與虛擬化服務（如虛擬防火牆、負載平衡器）的普及，傳統部屬在二/三層邊界（L2–L3 Gateway）的專用硬體設備已無法適應動態擴展需求，促使路由邊界直接延伸至伺服器主機端（Host）。透過在主機上運行 BGP，端點可直接宣告 **Anycast VIP** 達成跨機架的水平擴展與 ECMP 等價負載平衡；同時，網路營運者可藉由 **Dynamic Neighbors** 或 **BGP Unnumbered** 建立會話，並搭配嚴格的路由策略（Routing Policy）防止伺服器誤宣告或淪為中繼節點，徹底消除伺服器接入層對傳統二層橋接（Bridging）與私有跨節點 LACP（MLAG）的依賴。

---

### 2. 關鍵術語與定義（Key Terminology）
*   **Virtual Services（虛擬化服務）**：不再依賴大型專用硬體設備（Scale-in appliances），而是以虛擬機器（VM）或非虛擬化主機形式在端點上動態建立或銷毀的服務（如負載平衡器、防火牆）。
*   **Anycast IP Address（任播 IP 位址）**：一種單播（Unicast）位址，由分布於資料中心不同機架的多個伺服器或 VM 同時對外宣告；網路依據路由協定（ECMP）將封包導向距離發起端最近的可用服務節點。
*   **BGP Speaker（BGP 發言者）**：僅需具備與對等體建立會話並宣告/撤回路由前綴能力的輕量級軟體角色，不一定需要執行完整的最佳路徑計算（Best-path computation）或將路由寫入主機核心轉發表。
*   **BGP Dynamic Neighbors（BGP 動態鄰居）**：BGP 的一項擴展功能；交換器端維持被動監聽（Passive listening），僅需定義允許連入的 IP 子網範圍與套用的 Peer-Group，即可自動與該網段內發起連線的伺服器建立 BGP 會話。
*   **`bgp listen range`**：FRRouting（FRR）中用於啟動動態鄰居監聽的設定指令；指定監聽的 IPv4 子網區段（如 `/26`）及綁定的 Peer-Group 樣板。
*   **`bgp listen limit`**：限制動態鄰居可同時建立的最大會話數量之保護性指令，用以防範連線資源耗盡。
*   **Transit Node（中繼節點）**：具備在多個網路節點之間轉發通過性流量的路由器角色；在主機端運行 BGP 時必須嚴格防範伺服器被誤當作中繼節點。
*   **PXE / Preboot Execution Environment（預先啟動執行環境）**：伺服器於開機階段透過網路載入作業系統映像檔的標準協定；由於開機初期缺乏路由堆疊，對純三層主機路由環境構成相容性挑戰。

---

### 3. 各子章節核心架構與運作機制（Mechanisms & Workflows by Subsections）

```
         ┌──────────────────────────────────────────────────────────────────┐
         │                  BGP 延伸至主機端 (BGP on the Host) 架構          │
         └────────────────────────────────┬─────────────────────────────────┘
                                          │
            ┌─────────────────────────────┴─────────────────────────────┐
            ▼                                                           ▼
┌─────────────────────────────────┐                       ┌─────────────────────────────────┐
│ 6.1 The Rise of Virtual Services│                       │ 6.2 BGP Models for Peering      │
│ • 破除 L2-L3 Gateway 專用硬體邊界│                       │ • ASN 指派三大模型              │
│ • 微服務/虛擬機動態彈性增減       │────── 驅動路由落地 ──▶│ • 防護策略 (Route Exchange)     │
│ • Anycast VIP 跨機架發布         │                       │ • 兩大對接模式：                │
│ • 依賴 ECMP 達成水平分流與高可用  │                       │   Dynamic Neighbors vs.         │
└─────────────────────────────────┘                       │   BGP Unnumbered                │
                                                          └────────────────┬────────────────┘
                                                                           │
                                                                           ▼
                                  ┌─────────────────────────────────────────────────────────┐
                                  │ 6.3 Routing Software for Hosts                          │
                                  │ • 主機本質僅需擔任 BGP Speaker (無須完整 Best-path 計算)│
                                  │ • 軟體演進：輕量 ExaBGP ➜ 全功能 FRRouting / BIRD      │
                                  └─────────────────────────────────────────────────────────┘
```

#### 4.1 The Rise of Virtual Services（虛擬化服務的興起與 Anycast 機制）
*   **傳統邊界架構的瓦解**：
    1.  傳統網路在二/三層邊界（L2–L3 Gateway）部署專用防火牆與負載平衡器硬體，並藉由購買更大型設備（Scale-in）來因應流量增長。
    2.  Clos 網路消除了這種天然邊界，且大規模資料中心無法承受 Scale-in 設備的成本與單點爆炸半徑；服務轉由端點虛擬機器（VM）或實體主機以 Scale-out 模式動態提供。
*   **Anycast 位址發布機制（Anycast Mechanism）**：
    1.  提供相同虛擬服務的多台伺服器可分散於資料中心的不同機架中。
    2.  所有服務節點向各自連接的 ToR/Leaf 交換器宣告完全相同的單播 IP（Anycast VIP）。
    3.  交換矩陣依據路由協定的 ECMP 機制，自動將請求流量均勻負載均衡至各服務節點；若單一伺服器故障離線，BGP 立即撤銷該節點通告，流量自動平滑切換至其餘節點。

#### 4.2 BGP Models for Peering with Servers（主機對接模型與安全防護機制）

伺服器與交換器建立 BGP 對等連線的兩種模式：
* BGP 無編號（BGP unnumbered） 模式
* 動態鄰居（dynamic neighbors）模式

##### 4.2.1 ASN Assignment（伺服器 ASN 指派策略）
書中歸納出三種 ASN 指派方案：
1.  **全網伺服器共用單一專屬 ASN（Dedicated ASN for all servers - 業界最常見）**：
    *   *機制*：全資料中心所有伺服器皆使用同一個 ASN（如 65530）。
    *   *優點*：配置與自動化極為簡便，交換器端過濾規則容易撰寫。
    *   *缺點*：若伺服器需接收預設路由以外的前綴，設定複雜度會升高；且因 ASN 相同，難以直接由 AS_PATH 追蹤特定路由究竟由哪台伺服器宣告。
2.  **每機架伺服器共用專屬 ASN（Dedicated server ASN per rack）**：
    *   *機制*：掛載於同一 ToR 的伺服器共用相同 ASN，不同機架採用不同 ASN。
    *   *優點*：使伺服器層結構看起來宛如 Clos 拓撲的另一個自然層級，可將路由來源鎖定至特定機架。
3.  **每台伺服器獨立指派專屬 ASN（Separate ASN per server）**：
    *   *機制*：將每台主機視為獨立路由器節點，各自指派獨立 ASN；實務上必須全面採用 4-byte ASN。
    *   *評價*：完全吻合 Clos 拓撲模型且精確可溯源，但對大部分架構而言顯得過度複雜（Overkill）。

##### 4.2.2 Route Exchange Model & Security Policy（路由交換與安全防護機制）
將 BGP 延伸至主機時，伺服器成為第一級路由器，若未妥善防護將對全網造成嚴重破壞。交換器端必須落實三大安全防禦機制：
1.  **防範未授權路由污染（Inbound Filtering）**：主機可能因配置錯誤或惡意行為宣告不屬於它的前綴（如預設路由或全域子網）；交換器必須透過 Inbound Route-Map 限制**僅接收特定白名單內的 Anycast VIP（/32 前綴）**。
2.  **嚴禁主機成為中繼節點（Prevent Transit Routing）**：嚴格阻止交換器將外部通過性流量借道主機轉發（主機網卡與 CPU 無法承受數百 Gbps 的 Fabric 轉發負載）。
3.  **下行路由精簡（Outbound Filtering）**：交換器向主機宣告時，**僅發布 0.0.0.0/0 預設路由（Default-originate）**；避免將資料中心成千上萬條路由灌入主機，耗盡主機記憶體並造成伺服器 CPU 在每次拓撲變動時疲於計算 Best Path。
*   **FRR 策略防禦配置範例**：
    ```text
    ip prefix-list ANYCAST_VIP seq 5 permit 10.1.1.1/32
    ip prefix-list ANYCAST_VIP seq 10 permit 20.5.10.110/32
    ip prefix-list DEFONLY seq 5 permit 0.0.0.0/0
    route-map ACCEPT_ONLY_ANYCAST permit 10
       match ip address prefix-list ANYCAST_VIP
    route-map ADVERTISE_DEFONLY permit 10
       match ip address prefix-list DEFONLY
    neighbor server route-map ACCEPT_ONLY_ANYCAST in
    neighbor server route-map ADVERTISE_DEFONLY out
    neighbor server default-originate
    ```

##### 4.2.3 Dynamic Neighbors Model（動態鄰居對接流程）
1.  **共用子網環境**：同機架內的伺服器（通常約 40 台）與 ToR 位於同一個共用子網（例如 `10.1.0.0/26`）。
2.  **交換器被動監聽**：ToR 端設定 `bgp listen range 10.1.0.0/26 peer-group servers`，在 TCP Port 179 保持被動監聽，不主動發起連線。
    ```bash
    neighbor servers peer-group
    neighbor servers remote-as 65530
    bgp listen range 10.1.0.0/26 peer-group servers
    ```
3.  **主機主動發起建連**：主機端配置 ToR 的閘道 IP（如 `10.1.0.1`）作為鄰居並主動發起 TCP SYN；交換器驗證連入 IP 屬於 `10.1.0.0/26` 且對端 ASN 相符後，接受連線並建立 BGP 會話。

    ```bash
    # 伺服器上的 BGP 設定可以寫成如下
    neighbor ISL peer-group
    neighbor ISL remote-as external
    neighbor 10.1.0.1 peer-group ISL
    ```
4.  **連線上限防護**：交換器端可透過 `bgp listen limit <number>` 限制該子網最大可建立之動態鄰居數量（如限制 20 台）。


![BGP Dynamic neighbor over a shared subnet](images/6-1.png)

##### 4.2.4 BGP Unnumbered Model（BGP 無編號主機對接流程）
1. **消除共用子網**：伺服器與交換器互聯鏈路完全不配置 IPv4 位址；伺服器 IP 獨立於實體網卡，直接配置於 Loopback 介面（每台伺服器可獨立指派 `/32`）。
2. **IPv6 LLA 自探索建連**：利用實體鏈路上自動產生的 IPv6 Link-Local Address（LLA）與 IPv6 路由器通告（RA）探索對等端並建立 BGP 會話。
3. **RFC 5549 純路由轉發**：透過 Extended Nexthop 交換 IPv4 路由與 Anycast VIP，核心轉發表透過靜態 ARP（`169.254.0.1` 映射對端 MAC）達成線速純 IPv4 轉發。
4. **天然支援雙上聯（Dual-Attach）**：伺服器雙網卡可分別與兩台獨立 ToR 建立 BGP Unnumbered 連線，無須在交換器間運行跨機箱私有 MLAG 協定。

![BGP unnumbered model of peering with hosts](images/6-2.png)

交換器端的設定看起來大致如下（交換器分別透過 swp1 與 swp40 連接至兩台伺服器的 eth0）：

```bash
neighbor peer-group servers
neighbor servers remote-as external
neighbor swp1 peer-group servers
neighbor swp40 peer-group servers
...
```

極簡且一體適用的介面導向設定：交換器端只需在各實體連接埠（如 swp1、swp40）指派鄰居群組並設定 `remote-as external`，伺服器端也只需針對網卡介面（如 eth0）設定 `remote-as external` 即可運作。


> 然而 Dual-Attach，這種做法的主要缺點在於，系統很難支援採用 DHCPv4 或 PXE 網路開機（PXE-booted）的伺服器——因為在 PXE 開機階段主機上尚未運行路由堆疊（routing stack），導致交換器不知道該如何將封包轉發給特定的伺服器。

#### 4.3 Routing Software for Hosts（主機端路由軟體演進）
*   **BGP Speaker vs. Full Routing Suite**：
    *   在網路設計本質上，伺服器不需要執行完整的 Best Path 計算或向主機核心轉發表寫入複雜路由，僅需充當向網路宣告自身服務位址的 **BGP Speaker**。
*   **軟體架構實踐**：
    *   **ExaBGP**：Web-scale 先鋒業者長期採用，設計上專職作為輕量級 BGP Speaker，僅負責路由宣告與互動。
    *   **現代完整路由套件（FRRouting / BIRD）**：現代 Linux 與 BSD 主機已普遍採用功能完整且成熟的開源路由套件。其中 **FRRouting 原生同時支援 Dynamic Neighbors 與 BGP Unnumbered**，成為主機端路由部署的主流實作。

---

### 5. 技術權衡、限制與比較（Trade-offs & Comparisons）

#### 5.1 主機 BGP 對接模式評估：Dynamic Neighbors vs. BGP Unnumbered

| 比較維度 | BGP Dynamic Neighbors（動態鄰居） | BGP Unnumbered（RFC 5549） |
| :--- | :--- | :--- |
| **底層定址架構** | **依賴共用子網**（如單機架 40 台伺服器共用 `/26` 網段）。 | **完全零子網配置**；主機僅需 Loopback `/32` IP。 |
| **二層橋接依賴** | 機架內部伺服器與 ToR 間仍需維持二層廣播網環境。 | **徹底淘汰二層橋接**，全網達成端到端純三層路由。 |
| **介面名稱相容性** | **不支援**；無法直接在 VLAN 或 `/26` 介面上以介面名稱建連。 | **原生支援**；交換器與主機皆直接綁定實體介面名稱（如 `swpX` / `eth0`）。 |
| **雙上聯容錯 (Dual-Attach)**| 實作複雜；多數需配合伺服器 Bond 或二層 Multi-Chassis LACP（MLAG）。 | **天然完美支援**；雙網卡各自與 ToR 建立獨立 BGP 會話，免去私有 MLAG。 |
| **PXE Boot / DHCPv4 相容性**| **相容性良好**；單網卡主機開機階段可無縫相容傳統 PXE 網路載入。 | **支援困難**；伺服器於 PXE 開機階段缺乏路由堆疊，交換器難以直接定位主機。 |
| **連線負載管理** | 支援 `bgp listen limit` 限制最大並發連線數。 | 依賴實體連接埠感知與 RA 狀態自動觸發/銷毀會話。 |

#### 5.2 伺服器 ASN 指派架構比較

| 方案 | 優點 | 缺點 / 限制 | 適用場景 |
| :--- | :--- | :--- | :--- |
| **全網伺服器共用單一 ASN** | 配置極度簡化、自動化門檻最低，過濾規則容易撰寫。 | 伺服器端若需接收預設路由以外的路由會變複雜；無法藉由 AS_PATH 溯源主機。 | **絕大多數現代資料中心的標準首選實踐**。 |
| **每機架伺服器獨立 ASN** | 路由來源可精準鎖定至特定機架，符合階層化 Clos 模型。 | ASN 消耗量大，仍需處理同機架主機間的辨識限制。 | 需按機架層級實施精確流量工程的中大型網路。 |
| **每台伺服器指派專屬 ASN** | 完美吻合 Clos 節點模型，具備最極致的路由發布溯源能力。 | 過度複雜（Overkill）；必須全量部署 4-byte ASN。 | 規模極大且具備高度自動化能力的少數特殊客製環境。 |

#### 5.3 主機端路由軟體架構比較

| 軟體套件 | 軟體角色定位 | 優點與特徵 | 限制與注意事項 |
| :--- | :--- | :--- | :--- |
| **ExaBGP** | 純 **BGP Speaker** | 極致輕量；專注於路由通告與外部腳本整合，不介入主機核心轉發。 | 不執行最佳路徑演算法，無法作為全功能路由器運行。 |
| **FRRouting (FRR)** | **全功能路由套件 (Full Routing Suite)** | 功能完整；**同時原生支援 Dynamic Neighbors 與 BGP Unnumbered**，語法跨平台通用。 | 資源佔用與進程架構相較於專職 Speaker 略大 [來源未提及]。 |
| **BIRD** | **全功能路由套件 (Full Routing Suite)** | 效能優異，具備強大的專用路由過濾語言（DSL）。 | BGP Unnumbered 特殊配置語法與生態依賴特定實作 [來源未提及]。 |

---

### 6. 關鍵實務規範與重點數據（Key Takeaways & Metrics）

1.  **單機架伺服器子網規劃**：在機架容納 40 台伺服器的標準物理限制下，ToR 交換器通常為伺服器接入層規劃配置 **`/26` 子網**（提供 62 個可用 IP，滿足 40 台主機及閘道需求）。
2.  **動態鄰居標準配置語法（FRRouting）**：
    ```text
    neighbor servers peer-group
    neighbor servers remote-as 65530
    bgp listen range 10.1.0.0/26 peer-group servers
    bgp listen limit 20
    ```
    *(交換器在 TCP 179 埠被動監聽，並將並發動態對等體限制為 20 個)*
3.  **主機對接三大安全過濾規範（Security Policy Checklist）**：
    *   **Inbound 規則**：必須透過 `route-map ... in` 嚴格限制**僅接收特定 Anycast VIP（精確匹配 `/32` 前綴）**，阻絕伺服器宣告非授權網段。
    *   **Outbound 規則**：必須透過 `route-map ... out` 與 `default-originate` **僅向下通告 `0.0.0.0/0` 預設路由**，保護伺服器不被全網路由灌爆。
    *   **防中繼原則**：嚴格禁止 ToR 交換器將主機視為中繼轉發節點（Transit Node）。
4.  **BGP Unnumbered 主機端設定**：在無編號架構下，主機與交換器介面完全無需配置 IPv4，主機端僅需一行宣告即可完成對等建連：
    ```text
    neighbor eth0 remote-as external
    ```
    *(利用本機 Loopback `/32` 作為識別，藉由 IPv6 LLA 自動探索建立連線)*。
5.  **PXE 開機相容性限制**：若採用 BGP Unnumbered 模式，伺服器於 PXE 開機階段因缺乏執行中的路由堆疊，交換器無法進行底層轉發，**在此場景下 Dynamic Neighbors 為目前更相容之替代方案**。
6.  **共用介面無號限制**：在單一實體/邏輯共用鏈路（Shared Interface）連接多台伺服器的情境下，BGP Unnumbered 理論上可行，但書中指出**目前在實作上尚未被支援（Currently unimplemented）**。