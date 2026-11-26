# Building an Automatable BGP Configuration

### 1. 核心主旨（Core Thesis）
本章聚焦於解決傳統 **BGP 設定檔充斥節點專屬 IP、對等體 ASN 與個別 `network` 宣告，導致自動化部署難度極高且維運極易出錯** 的問題。作者提出以「**消除重複性（Avoid duplication）**」與「**尋找強健樣板（Detect robust patterns）**」為核心原則，利用 **`redistribute connected` 結合安全 `route-map` / `prefix-list` 路由策略** 取代冗長的靜態宣告，並運用 **/30 與 /31 點對點子網特性，直接以「實體介面名稱（Interface Names）」替代鄰居 IP 位址**。藉此大幅消除路由器之間的配置差異，打造高度同質、低變數、可跨 Pod 複製的自動化 BGP 設定基礎。

---

### 2. 關鍵術語與定義（Key Terminology）
*   **Peer-Group（對等體群組）**：在 BGP（如 FRR）中用來定義共用設定樣板（Configuration Template）的機制；將相同參數綁定至群組名稱，再由個別鄰居套用，大幅簡化設定行數。
*   **Dynamic Update Groups（動態更新群組）**：路由軟體底層將具備相同傳出路由策略（Outgoing Route Policy）與能力的鄰居動態歸納為同一群組，每個前綴僅需執行一次策略運算即批次套用至全體成員，支援數百至數千鄰居的高效擴展技術。
*   **`redistribute connected`（重分發直連路由）**：BGP 直接向本機核心轉發表讀取所有已配置於介面（如 Loopback、VLAN、主機子網）之直連路由並自動宣告的指令，藉此完全淘汰手動 `network` 宣告。
*   **Route-Map（路由對映表 / 路由策略表）**：業界標準的結構化路由策略語言，由具備序號（Sequence Number）的 `match`（比對分類器）與 `set`（執行動作）語句組成，提供如程式語言般之 `if-then-else` 判斷邏輯。
*   **Prefix-List（前綴列表）**：用於精確比對 IP 位址與子網遮罩長度範圍（如搭配 `le` 限制小於等於特定前綴長度）的高效能過濾規則清單。
*   **BGP Interface Neighbors（基於介面名稱的鄰居機制）**：FRRouting 提供的一項機制；當鄰居設定直接指定介面名稱（如 `neighbor swp51 interface peer-group ISL`）時，系統會自動檢查該介面上的 IPv4 /30 或 /31 位址，反算出對端 IP 並自動發起連線。
*   **Switchport / `swpX`（交換器連接埠命名）**：Cumulus Linux 等開放網路作業系統所採用的實體連接埠標準命名（例如 `swp1` 代表 Switch Port 1），在書中被廣泛作為標準介面名稱代號。

---

### 3. 各子章節核心架構與運作機制（Mechanisms & Workflows by Subsections）

```
         ┌──────────────────────────────────────────────────────────────────┐
         │              建構可自動化 BGP 設定的演進歷程 (FRRouting 範本)       │
         └────────────────────────────────┬─────────────────────────────────┘
                                          │
            ┌─────────────────────────────┴─────────────────────────────┐
            ▼                                                           ▼
┌─────────────────────────────────┐                       ┌─────────────────────────────────┐
│ 3.1-3.2 自動化基礎與範例拓撲    │                       │ 3.3 傳統 BGP 的自動化困境       │
│ • 原則：尋找 Pattern、消除重複  │                       │ • 人工維護每個鄰居 IP 與對端 ASN│
│ • Clos 兩層拓撲 (Leaf / Spine)  │────── 遭遇瓶頸 ─────▶│ • 介面 IP 與 BGP 配置雙重重複   │
│ • Cumulus Linux 命名 (swpX)     │                       │ • 大量 network 語句難以維護     │
└─────────────────────────────────┘                       └────────────────┬────────────────┘
                                                                           │
                                                                           ▼
                                  ┌─────────────────────────────────────────────────────────┐
                                  │ 3.4-3.5 路由重分發與安全路由策略 (Routing Policy)       │
                                  │ • 以 redistribute connected 取代個別 network 宣告       │
                                  │ • 潛在風險：若無防護會誤通告 8.8.8.8 或介面互聯網段     │
                                  │ • 解法：嚴格 Prefix-list + Route-map 阻絕未授權前綴     │
                                  │ • 安全原則：預設全部拒絕，僅放行本地 Loopback 與主機網段│
                                  └────────────────────────┬────────────────────────────────┘
                                                           │
                                                           ▼
                                  ┌─────────────────────────────────────────────────────────┐
                                  │ 3.6 介面名稱替代鄰居 IP (Interface Names as Neighbors)  │
                                  │ • 利用 /30、/31 點對點網段數學特性，自動反算對端 IP     │
                                  │ • neighbor <interface> peer-group ISL                   │
                                  │ • 終極效益：BGP 設定檔完全消除對等體 IP，達成樣板同質化 │
                                  └─────────────────────────────────────────────────────────┘
```

#### 3.1 The Basics of Automating Configuration（自動化設定的基礎）
*   **模式與重複性原則**：網路自動化的先決條件是**存在結構化模式（Patterns）**。如果找不到固定規律，自動化將無法推展。
*   **雙重目標**：
    1.  建立足夠強健（Robust）的模式，確保日後網路拓撲擴充或更動時不具危險性。
    2.  **全面消除資料重複（Avoid duplication）**：避免同一個 IP 位址或參數在系統多處被重複定義。

#### 3.2 Sample Data Center Network（資料中心範例網路）
*   **實體拓撲定義**：使用典型的兩層 Clos 網路拓撲（如下圖）：
    *   **Leaf 交換器**：`leaf01` 至 `leaf04`（接入伺服器與上聯 Spine）。
    *   **Spine 交換器**：`spine01` 至 `spine02`（全互聯所有 Leaf）。
    *   **Exit Leaves（邊界節點）**：`exit01` 至 `exit02`（負責連接外網與 Edge 節點）。
    *   **伺服器端點**：`server01` 至 `server04`。
*   **介面命名規範**：採用 Cumulus Linux 的 **`swpX`（Switchport）** 標記方式（例如 `leaf01` 的 `swp1` 直連 `server01` 的 `eth1`；`leaf01` 的 `swp51` 直連 `spine01` 的 `swp1`）。除伺服器外，所有節點皆為執行 BGP 的路由器。

![Sample data center network](images/3-1.png)

#### 3.3 The Difficulties in Automating Traditional BGP（傳統 BGP 在自動化上的困境）
*   **傳統設定範例關鍵語句剖析（FRR 語法）**：
    1.  `router bgp <ASN>`：宣告本機 ASN 並啟動 BGP 設定區塊。
    2.  `bgp router-id <IP>`：定義唯一識別碼，實務上強制設為本機 **Loopback IP**，避免與其他節點衝突引發 Peering 異常。
    3.  `neighbor peer-group <NAME>`：建立範本群組以批次套用共通設定。
    4.  `neighbor ISL remote-as <ASN>`：這指的是對「遠端（remote end）自治系統編號（ASN）」的明確指定。傳統的 BGP 配置都要求必須設定這一項。
    5.  `neighbor <IP> peer-group <NAME>`：指明向特定 IP 發起 TCP 連線並套用群組樣板。
    6.  `address-family ipv4 unicast` / `neighbor <NAME> activate`：針對特定通訊協定位址族啟用路由通告能力。
    7. `network <IP>`：這行設定指示 BGP 對外通告通往 `<IP>` 這個網段前綴（prefix）的可達性。然而，這個前綴必須事先已經存在於路由表（routing table）之中，BGP 才能夠對外通告它。
    8. `maximum-paths 64`：指示 BGP，只要條件允許（if available），它就必須使用多條路徑來抵達某個網段前綴（prefix）。
*   **阻礙自動化的痛點機制**：
    1.  **資料雙重定義（Duplication）**：介面 IP 已在系統網卡設定過一次，BGP 鄰居配置又需手動輸入對端 IP。若底層介面 IP 修改而 BGP 未同步更新，會話立即中斷。
    2.  **`network` 宣告的擴展瓶頸**：若每台 Leaf 下存在多個 VLAN 或伺服器子網，傳統 BGP 必須逐條撰寫 `network` 語句；當子網數量膨脹時，設定檔將過度冗長且難以維護。
    3.  **Spine 端配置破碎**：以 `spine01` 為例，傳統寫法必須針對底下所有 Leaf（如 `leaf01`～`leaf04`）各自宣告具體的 `remote-as` 與對等體 IP，使得每台 Spine 擁有大量相異的個別配置，無法建立通用模板。

#### 3.4 Redistribute Routes（重分發路由）
*   **運作原理**：利用 **`redistribute connected`** 指令，命令 BGP 自動讀取本機所有處於 UP 狀態之直連介面（包括各 VLAN 子網與 Loopback IP），省去逐一撰寫 `network` 語句的繁瑣。
*   **嚴重風險（Unadorned Redistribute Flaw）**：若僅執行無防護的 `redistribute connected`，BGP 會將交換器間互聯（Inter-switch link）的私有介面 IP 一併宣告出去，更危險的是會放大配置錯誤——例如維運人員若不慎在某一介面誤配公網 DNS 位址 `8.8.8.8/32`，BGP 將立刻向全資料中心宣告該位址的可達性，導致全網發往該 DNS 的流量全數被吸入該錯誤節點。

BGP 路由重分發的通用指令格式：`redistribute <protocol> route-map <route-map-name>`，允許工程師選擇路由來源協定，並透過路由映射表（route-map）精準過濾或修改要引入 BGP 的路由。

六大常見路由來源參數（protocol）：
* `static` 與 `connected`：分別用於通告*手動設定的靜態路由*與*實體／邏輯介面上設定的 IP 網段*（後者要求介面鏈路必須處於正常運作狀態，一旦斷線便會立即撤銷）。
* `kernel`（Linux 專用）：針對 Linux 作業系統的特殊來源，涵蓋直接透過 `iproute2`（ip 指令集）或 netlink 介面寫入 Linux 核心路由表、而非透過路由套件本身建立的路由。
* `ospf`、`bgp`、`rip`：分別將透過 OSPF、其他 BGP 實例或 RIP 協定學習到的路由重分發至當前 BGP 程序中。

#### 3.5 Routing Policy（路由策略的設計與防護機制）
*   **防護原則：永遠拒絕非明確允許的項目（Always reject anything not explicitly permitted）**。
*   **過濾機制設計邏輯**：
    1. 僅允許宣告本資料中心內部的合法伺服器子網（如 `10.1.0.0/16` 且遮罩長度 $\le 26$）。
    2. 僅允許宣告路由器專屬的 Loopback /32 位址（如 `10.0.254.0/24` 且遮罩長度為 `/32`），防止誤宣告 `/26` 造成匯聚混亂。
    3. 嚴格阻絕交換器互聯網段（如 `169.254.0.0/16`）及任何外部誤設 IP。
*   **FRR 策略語法結構（Prefix-List + Route-Map）**：
    ```text
    ip prefix-list DC_LOCAL_SUBNET seq 5 permit 10.1.0.0/16 le 26
    ip prefix-list DC_LOCAL_SUBNET seq 10 permit 10.0.254.0/24 le 32
    route-map ACCEPT_DC_LOCAL permit 10
      match ip-address DC_LOCAL_SUBNET
    redistribute connected route-map ACCEPT_DC_LOCAL
    ```
    *   **序列號間隔機制（Sequence Gaps）**：序號通常設定為 5 或 10 的倍數（如 `seq 5`、`seq 10`），以便日後能在現有規則中間動態插入新的比對條目。

在 BGP 處理流程中，Route-Map 可被掛載於四個主要位置:

1.  **鄰居傳入接收時（Inbound Filtering）**：
    `neighbor <IP/Name> route-map <NAME> in`（決定從鄰居學來的哪些路由可被收錄進 BGP 表）。
2.  **鄰居傳出宣告時（Outbound Filtering）**：
    `neighbor <IP/Name> route-map <NAME> out`（在執行完最佳路徑演算法後，決定通告給鄰居哪些路由，或對其 AS_PATH/Metric 進行改寫）。
3.  **協定重分發時（Redistribution）**：
    `redistribute connected route-map <NAME>`（控制哪些本地介面路由允許注入 BGP）。
4.  **預設路由通告控制（Default Origination）**：
    `neighbor <IP/Name> default-originate route-map <NAME>`（條件式向特定鄰居通告 0.0.0.0/0 預設路由）。

> **Route-Map（路由對映表 / 路由策略表）**：業界普遍採用的一種結構化策略語言（支援 Cisco IOS/NX-OS、FRRouting、Arista 等），本質為由 `match`（比對分類器）與 `set`（執行動作）構成的循序 `if-then-else` 語句。

#### 3.6 Using Interface Names as Neighbors（使用實體介面名稱作為鄰居）
*   **核心運算原理（/30 與 /31 數學推導）**：
    *   交換器之間的點對點互聯介面通常配置 `/31`（RFC 3021）或 `/30` 遮罩。
    *   在 `/31` 網段中，僅存在兩個可用 IP 位址（例：`169.254.1.0/31` 與 `169.254.1.1/31`）。
    *   當本地介面取得自身的 IP 後，透過二進位數學計算即可**完全確定對端設備的 IP 位址**。
*   **FRR 實作機制與指令替換**：
    *   將傳統的具體 IP 宣告：
        ```text
        neighbor 169.254.1.0 peer-group ISL
        neighbor 169.254.1.64 peer-group ISL
        ```
    *   改寫為直接綁定實體介面：
        ```text
        neighbor swp51 interface peer-group ISL
        neighbor swp52 interface peer-group ISL
        ```
    *   **容錯防呆邏輯**：FRR 程式讀取到 `neighbor <interface>` 時，會自動檢查該介面是否配置 `/30` 或 `/31` 的 IPv4；若吻合則自動推算對端 IP 發起 TCP 連線；若發現該介面並非 `/30` 或 `/31`，則立即輸出警告訊息並中止連線，防止非預期建連。
*   **自動化架構優勢**：
    1.  **消除抽象變數**：自動化工具（如 Ansible/Puppet）無須為每台設備的 BGP 設定檔注入大量的個別 IP 變數，降低維運人員編寫 Playbook 的邏輯複雜度。
    2.  **避免佈線隱性錯誤**：規範化的對稱接線使所有 Leaf 交換器的上聯連接埠完全一致（均為 `swp51`、`swp52`），使設定檔成為完全可重複利用的靜態樣板。

---

### 4. 技術權衡、限制與比較（Trade-offs & Comparisons）

| 子章節比較主題 | 傳統 BGP 配置方式 | 本章推薦之現代化配置方式 | 核心權衡與效益分析 |
| :--- | :--- | :--- | :--- |
| **路由宣告機制** | **靜態 `network` 宣告** | **`redistribute connected` 搭配 `route-map`** | 傳統方式需手動條列每個 VLAN/子網，設定檔臃腫；重分發機制一行搞定，但**必須配合嚴格的 Route-map 過濾**，否則極易釀成全網路由污染。 |
| **鄰居宣告方式** | **指定對端 IP 位址**（`neighbor 169.254.1.X`） | **指定實體介面名稱**（`neighbor swpX interface`） | 傳統指定 IP 造成系統介面與 BGP 兩處重複定義，改動時極易脫節；指定介面可由軟體自動反算對端 IP，徹底達成設定檔解耦。 |
| **自動化邏輯維護** | **大量注入客製化主機變數**（Host Variables） | **高度同質化的共用設定樣板**（Golden Templates） | 依賴變數容易掩蓋實體佈線不一致的缺陷；透過介面命名與統一接線，可大幅簡化自動化 Playbook，達成不同 Pod 與資料中心間的配置直移。 |

---

### 5. 關鍵實務規範與重點數據（Key Takeaways & Metrics）

1.  **自動化兩大鐵律**：
    *   必須存在結構化且強健的模式（Detect patterns）。
    *   必須徹底消除設定檔間的重複定義（Avoid duplication）。
2.  **安全性原則**：撰寫 `route-map` 策略時，必須奉行「**預設全部拒絕，僅放行明確允許之子網**」的原則。
3.  **前綴長度匹配限制**：在 FRR 的 `prefix-list` 中，針對 Router Loopback 位址比對時應指定 `le 32`（例如 `10.0.254.0/24 le 32`），在 IPv4 語義下此指令等同於**僅精確匹配 `/32` 主機路由**。
4.  **規則排序最佳實踐**：在定義 `prefix-list` 規則時，序號（Sequence Number）應保留間隙（如以 5 或 10 遞增：`seq 5`, `seq 10`），以便後續維運時無須打亂既有架構即可插隊插入特定條件。
5.  **介面自動鄰居支援規格**：FRR 的 `neighbor <interface>` 自動對端偵測功能**嚴格僅支援 IPv4 `/30` 與 `/31` 點對點子網**；若介面為其他子網規格（如 `/24` 或 `/26`），系統將拒絕建立連線並記錄 Warning。
6.  **本章推進成果與殘餘依賴**：
    *   *本章已消除*：個別 `network` 宣告與 BGP 區塊內的鄰居 IP 位址。
    *   *本章仍殘留*：
        1. 實體介面上仍然必須預先配置點對點的 IP 位址。
        2. Spine 節點的設定中，仍必須明確指定每台 Leaf 鄰居的具體 `remote-as`（如 `neighbor swp1 remote-as 65000`）。
    *   上述兩項殘留依賴，將在 **Chapter 4** 透過 **BGP Unnumbered（基於 IPv6 Link-Local 的無號介面技術）** 與 **`remote-as external`** 完全根除。
