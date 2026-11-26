# 標準章節知識卡：Chapter 1. Introduction to Data Center Networks（子章節結構化整理）

---

### 1. 核心主旨（Core Thesis）
現代資料中心面臨第三波應用架構（如分散式搜尋、雲端運算與微服務）對**龐大伺服器間東西向流量（East-West traffic）**與**高容錯韌性（Resilience）**的要求。為徹底解決傳統二層橋接與單體機箱交換器帶來的擴展極限與巨大故障半徑，業界全面改採基於固定規格交換器（Fixed-form factor switches）的 **Clos 網路拓撲（Clos Network Topology）**。在控制平面上，以**三層純路由架構（Routing）全面取代二層橋接（Bridging/STP）**，並選用具備原生多協定支援（Multiprotocol）與低交談性（Less chatty）特質的 **BGP** 作為全資料中心唯一的底層內部路由協定。

---

### 2. 關鍵術語與定義（Key Terminology）
*   **East-West Traffic（東西向流量）**：資料中心內部伺服器到伺服器之間（Server-to-Server）的橫向通訊流量。
*   **North-South Traffic（南北向流量）**：資料中心本地網路與外部網路（如 Internet）之間進出的縱向通訊流量。
*   **Scale-in（縱向擴展）**：透過採購體積更大、性能更高、雙重備援但軟硬體架構極度複雜的單體機箱式交換器（Chassis switches / "god-boxes"）來支撐更多設備的傳統擴展模型。
*   **Scale-out（橫向擴展）**：將功能推向網路邊緣，透過大量同質、低成本的小型固定規格交換器（Fixed-form factor switches）組成高密度互連網狀架構的擴展模型。
*   **Blast Radius（故障爆炸半徑）**：單一設備、軟體模組或網路鏈路發生故障時，所波及影響的伺服器或網路頻寬範圍大小。
*   **Clos Network Topology（Clos 網路拓撲）**：由電話工程師 Charles Clos 於 1950 年代提出，藉由對稱多級交換矩陣消除內部阻塞的網路架構，在資料中心具象化為 Spine-Leaf 結構。
*   **Spine Nodes（脊節點交換器）**：Clos 拓撲的上層交換設備，不直連伺服器，僅作為連接所有 Leaf 節點的高速連接器（Connectors）。
*   **Leaf Nodes（葉節點交換器）**：Clos 拓撲中連接伺服器端點的第一跳接入交換設備，承載網路邏輯。
*   **Top-of-Rack / ToR（機架頂部交換器）**：安裝於伺服器機架頂端並直接與伺服器直連的實體接入交換器；在三層 Clos 拓撲中為最底層 Tier。
*   **Pod / Cluster（模組/叢集）**：由一組 Leaf 交換器與 ToR 交換器組成的兩層 Clos 子網路單元。
*   **Interpod Spine / Intercluster Spine（跨模組脊節點層）**：在三層 Clos 拓撲中負責將所有 Pod 互聯起來的最高層級交換矩陣。
*   **Port Breakout（連接埠拆分）**：將單一高頻寬實體連接埠（如 40G 或 100G）透過分接線纜拆分為多個較低頻寬連接埠（如 10G 或 25G）的技術。
*   **Prescriptive Topology Manager / PTM（規範性拓撲管理器）**：用於大規模固定規格交換器環境中自動化校驗實體纜線佈線正確性的開源拓撲驗證工具。
*   **Anycast Gateway（任播閘道）**：純三層路由網路中，由多台交換器共同通告相同 IP 作為端點伺服器的預設閘道，無須依賴額外的閘道備援協定。
*   **Border ToR / Border Pod（邊界交換器/邊界模組）**：專門用於資料中心內部與外部網際網路之間進行邊界互聯與路由隔離的獨立交換器或獨立模組。
*   **Overlay Tunnels / VXLAN（覆蓋網路通道 / 虛擬可擴展區域網路）**：將租戶封包封裝於外層通道標頭的技術，使底層實體網路（Underlay）無需感知 VM 或容器的頻繁建立與銷毀。

---

### 3. 各核心架構與運作機制（Mechanisms & Workflows by Subsections）

```
                     ┌─────────────────────────────────────────────────────────┐
                     │                 現代資料中心網路架構演進脈絡               │
                     └────────────────────────────┬────────────────────────────┘
                                                  │
                 ┌────────────────────────────────┴────────────────────────────────┐
                 ▼                                                                 ▼
┌─────────────────────────────────┐                               ┌─────────────────────────────────┐
│ 1.1 Requirements of a DC Network│                               │ 1.2 Clos Network Topology       │
│ • 東西向流量大增 (Microservices)│                               │ • 兩層 Clos (Leaf-Spine 3 Hops) │
│ • 規模激增 (達十萬台伺服器)     │────── 捨棄 Scale-in 大型機箱 ──▶│ • 三層 Clos (Pod + Interpod)    │
│ • 容錯假設：限縮 Blast Radius   │       改採 Scale-out 架構       │ • 算式：n²/2 與 n³/4            │
└─────────────────────────────────┘                               └────────────────┬────────────────┘
                                                                                   │
                 ┌─────────────────────────────────────────────────────────────────┴────────────────┐
                 ▼                                                                                  ▼
┌─────────────────────────────────┐                                                ┌─────────────────────────────────┐
│ 1.3 Architecture of Clos Network│                                                │ 1.4-1.6 Server, Edge & Cloud    │
│ • 二層 STP 剪枝成單樹 (低效)    │                                                │ • Single-attach vs Dual-attach  │
│ • 三層 Routing 滿載 ECMP 多路徑 │                                                │ • Border Pods 隔離外網路由      │
│ • 控制平面極簡 (僅 BGP + Anycast)│                                               │ • VXLAN / IP-in-IP 支撐多租戶   │
└────────────────┬────────────────┘                                                └────────────────┬────────────────┘
                 │                                                                                  │
                 └────────────────────────────────┬─────────────────────────────────────────────────┘
                                                  │
                                                  ▼
                     ┌─────────────────────────────────────────────────────────┐
                     │ 1.7-1.8 Operational Consequences & Protocol Choice      │
                     │ • 維運原則：Automate or Die (PTM 佈線自動化)            │
                     │ • 淘汰 OSPF (無雙棧多協定) 與 IS-IS (實作少、氾濫計算)  │
                     │ • 選定 BGP：成熟穩定、Less chatty、原生 Multiprotocol   │
                     └─────────────────────────────────────────────────────────┘
```

#### 1.1 Requirements of a Data Center Network（資料中心網路的需求）
*   **第三波應用特徵（Third-Wave Applications）**：相較於單機應用（第一波）與傳統 Client-Server 架構（第二波），現代搜尋（如 Hadoop/MapReduce）、分散式儲存與微服務使**伺服器間東西向流量（East-West Traffic）**大幅爆發。
*   **規模與容錯哲學的典範轉移**：
    1.  伺服器規模由數百台暴增至數千乃至十萬台以上。
    2.  應用架構將故障視為常態，網路的核心任務是**極小化故障爆炸半徑（Blast Radius）**。
    3.  傳統「Scale-in」仰賴大型機箱交換器（"god-boxes"）具備極高的單點爆炸半徑；為降低故障率而不斷堆疊內部軟體複雜度，反而引發更多難以預期的軟硬體故障，促使業界轉向「Scale-out」模式。

#### 1.2 Clos Network Topology（Clos 網路拓撲）
*   **兩層 Clos 運作原則（Two-Tier Clos）**：
    1.  所有伺服器接入 Leaf，所有 Leaf 均勻上聯至每一個 Spine；Leaf 之間、Spine 之間互不相連。
    2.  任意伺服器間跨 Leaf 通訊具備嚴格且均勻的 **3 跳（3 Hops）**固定延遲路徑。
    3.  Spine 僅承擔純粹的連接矩陣，業務與轉發邏輯全面推向邊緣 Leaf。

*   **無阻塞伺服器容量算力（Nonblocking Math）**：
    *   **兩層 Clos 公式**：全網無阻塞下最大伺服器容量為 $\mathbf{\frac{n^2}{2}}$（若 Leaf 埠數為 $n$、Spine 埠數為 $m$，則為 $\frac{n \times m}{2}$）。

        ![A simple two-tier Clos network](images/1-1.png)

    *   **三層 Clos 拓撲（Three-Tier Clos）**：由多個兩層 Clos 組成「Pod（或 Cluster）」，最上層透過「Interpod Spine」互聯。在相同交換器規格 $n$ 下，無阻塞容量高達 $\mathbf{\frac{n^3}{4}}$。

        ![Three-tier Clos network](images/1-2.png)

    *   **碎形擴展（Fractal Design）與 Port Breakout**：藉由高頻寬纜線拆分（如 40G 拆為 96x10G、100G 拆為 128x25G），並透過 4-tier 甚至 6-tier 的碎形結構橫向擴充，打破商用晶片（Merchant Silicon）的實體埠數限制。
*   **Clos 帶來的維運效益（Crucial Side Effects）**：
    1.  網路節點高度同質化，庫存管理（Inventory Management）標準化，可直接整機置換。
    2.  軟體複雜度低、故障模式單純。
    3.  多路徑富連線矩陣使容錯成為整體架構的湧現特性（Emergent property），而非單一設備的特異功能。

#### 1.3 Network Architecture of Clos Networks（Clos 網路的架構抉擇：路由 vs 橋接）
*   **二層橋接的致命缺陷**：
    1.  STP（Spanning Tree Protocol）強制將富互聯網狀鏈路剪枝為無迴圈的單一樹狀結構，多條路徑僅能啟動 1 條，頻寬利用率低落。
    2.  鏈路故障時，STP 重新計算容易形成跨機架的鋸齒狀（Zigzag）轉發路徑，造成流量延遲劇增與瓶頸。
*   **三層純路由的優勢機制**：
    1.  完全釋放所有物理鏈路，藉由 ECMP（Equal-Cost Multi-Path）達成 100% 頻寬負載均衡。
    2.  大幅簡化控制平面：拋棄 STP、UDLD、VLAN 分發協定、FHRP（HSRP/VRRP）等複雜協定堆疊，**全網僅需單一路由協定（BGP）搭配單向鏈路偵測**，端點伺服器以 **Anycast Gateway** 提供閘道備援。

#### 1.4 Server Attach Models（伺服器接入模型）
*   **Single-Attach（單網卡接入）**：每台伺服器僅連接單一 Leaf/ToR。Web-scale 企業普遍採用，依賴應用層容錯承受整架伺服器因 ToR 損壞而離線的狀況。
*   **Dual-Attach（雙網卡接入）**：每台伺服器分別連至同機架內的兩台 ToR（S1/S2），以避免單點故障；通常搭配 Port-Channel 運作。常見於無法承受整個機架離線的中大型傳統企業。

```text
# Dual-Attach
S1                        S2
  +----------+              +----------+
  | : : : :  |======()======| : : : :  |
  | : : : :  |              | : : : :  |
  +----------+              +----------+
        \                        /
         \                      /
      ----(====================)----
            \                /
             \              /
              +------------+
             /            /|
            +------------+ |
            | :::::::::: |/
            +------------+
                  H1
```

#### 1.5 Connectivity to the External World（外部網路連線機制）
*   **Border Pod 模式（中大型架構標準）**：
    1. 外部 Internet 流量嚴格經由專用的 Border ToRs / Border Pod 進出。
    2. 資料中心內部路由協定完全不直接接觸外部網路，達成控制平面實體與邏輯上的雙重隔離。

    ![Connecting a Clos network to the external world via a border pod](images/1-6.png)

*   **Spine 直連模式（小型架構限制）**：若無專用邊界設備，則由 Spine 直連外部。**實務規範：必須對稱連接至所有 Spine 交換器**，不可僅連接部分 Spine，以避免流量嚴重傾斜或單點中斷導致對外連線全數癱瘓。

    ![Connecting a Clos network to the external world via spines](images/1-7.png)

#### 1.6 Support for Multitenancy / Cloud（多租戶與雲端支援機制）
*   雲端網路具備三大訴求：**敏捷度（Agility）、隔離性（Isolation）與超大規模（Scale）**。
*   傳統 VLAN 或服務提供者 VPN 因無法感知虛擬機器（VM）或容器在秒級內的頻繁建立與銷毀，已無法勝任。
*   **Underlay 與 Overlay 解耦**：透過 **VXLAN 或 IP-in-IP 通道**進行封裝，實體 Clos 網路（Underlay）僅需依據外層 IP 標頭進行純路由轉發，使底層網路完全解耦於租戶多變的虛擬拓撲。

> 敏捷度（Agility）: 鑑於雲端環境的典型使用方式——客戶會快速地建立（spin up）並撤除（tear down）網路——底層網路必須能夠支援這種運作模式，這一點至關重要。
> 隔離性（Isolation）：一位客戶的流量不得被另一位客戶看見。
> 超大規模（Scale）：必須支援大量的客戶或租戶。

#### 1.7 Operational Consequences of Modern Data Center Design（維運層面的連帶影響）
*   **自動化不可或缺（Automate or Die）**：面對龐大節點規模，傳統人工設定必然崩潰，必須建立標準化設計樣板（Design patterns）以實現全自動化部署。
*   **佈線驗證機制**：固定規格交換器帶來數以萬計的實體線纜，大型網路必須導入如 **PTM (Prescriptive Topology Manager)** 等自動化檢測工具來校驗實體佈線合規性。

#### 1.8 Choice of Routing Protocol（路由協定的技術抉擇）
*   **OSPF 遭淘汰之因**：缺乏原生多協定支援（Lack of multiprotocol support），必須維護兩套獨立運行的協定實例來分別處理 IPv4 與 IPv6。
*   **IS-IS 未成主流之因**：雖支援 IPv4/IPv6 雙棧，但業界開源與商用成熟實作過少；更重要的是其 Link-State 特性在大規模全互聯 Clos 網路中會將拓撲變更氾濫（Flood）至無關節點，造成嚴重的無效計算負荷。
*   **BGP 勝出之因**：
    1.  網路業界最成熟穩健的標準協定。
    2.  原生支援 Multiprotocol（IPv4、IPv6、MPLS、VPN 等）。
    3.  相較於 Link-State 協定更加**低交談性（Less chatty）**。
    4.  由微軟 Azure 團隊率先推動改進，並經由 **RFC 7938** 完成標準化，確立 BGP 作為現代資料中心內部唯一的通用內部路由協定。

---

### 4. 技術權衡、限制與比較（Trade-offs & Comparisons）

| 子章節比較主題 | 方案 A | 方案 B | 核心權衡與結論 |
| :--- | :--- | :--- | :--- |
| **擴展模型** | **Scale-in**（大型機箱式交換器） | **Scale-out**（固定規格 Clos 拓撲） | Scale-in 存在物理擴展極限且軟體過度複雜導致故障半徑極大；Scale-out 透過簡單設備橫向擴充，故障半徑最小且成本低。 |
| **轉發機制** | **Bridging with STP**（二層橋接） | **Pure Routing**（三層純路由） | STP 強制阻斷鏈路且故障時收斂路徑低效（Zigzag）；三層路由能透過 ECMP 滿載所有路徑並大幅簡化控制平面協定。 |
| **主機接入** | **Single-Attach**（單網卡單接入） | **Dual-Attach**（雙網卡跨 ToR 接入） | Single-Attach 佈線精簡、埠利用率高，適用依賴應用高可用的超大規模雲端；Dual-Attach 具備機架本機容錯，但線路與設備成本倍增。 |
| **外網互聯** | **Border Pods**（專用邊界模組） | **Spines Direct Connect**（脊節點直連） | Border Pod 能完整隔離內部 BGP 與外網，架構最穩定；Spine 直連節省設備但必須嚴格均勻連接所有 Spine，否則易釀壅塞與單點故障。 |
| **虛擬化隔離** | **VLAN / Traditional VPN** | **VXLAN / IP-in-IP Overlay** | VLAN 無法支撐大規模租戶且交換器難以追蹤容器/VM 秒級漂移；Overlay 通道使 Underlay 實體網路解耦，完全不感知租戶變更。 |
| **內部協定** | **IGP (OSPF / IS-IS)** | **BGP (RFC 7938)** | OSPF 缺雙棧多協定；IS-IS 實作少且 Link-State 氾濫嚴重；BGP 具備成熟生態、低交談性與原生多協定支援，成為資料中心唯一協定。 |

---

### 5. 關鍵實務規範與重點數據（Key Takeaways & Metrics）

1.  **無阻塞兩層 Clos 算式**：全網交換器規格一致下，伺服器總容量上限為 **$\mathbf{\frac{n^2}{2}}$**；若使用 64 埠交換器可接 **2,048** 台主機，128 埠交換器可接 **8,192** 台主機。
2.  **單機架實體限制**：受限於供電與散熱物理條件（Power restrictions），現代資料中心每個機架容納之實體伺服器數量通常不超過 **40 台**。
3.  **商用晶片限制下的兩層容量**：常見的高速交換器具備 **32 個連接埠**（40G/100G），在單機架 40 台伺服器限制下，兩層 Clos 實務上限為 $40 \times 32 = \mathbf{1,280}$ 台伺服器。
4.  **三層 Clos 算式與規模**：全網 $n$ 埠無阻塞理論上限為 **$\mathbf{\frac{n^3}{4}}$**（64 埠交換器為 **65,536** 台）；在結合 40 台/架限制下為 $40 \times 16 \times 16 = \mathbf{10,240}$ 台伺服器。
5.  **連接埠拆分（Port Breakout）擴展能力**：
    *   32 埠 40 Gbps 拆為 96 埠 10 Gbps：三層 Clos 伺服器容量擴充至 $40 \times 48 \times 96 = \mathbf{184,320}$ 台。
    *   32 埠 100 Gbps 拆為 128 埠 25 Gbps：三層 Clos 伺服器容量擴充至 $40 \times 64 \times 128 = \mathbf{327,680}$ 台（此時每個 ToR 接 64 個 Leaves，每個 Leaf 接 64 個 Spines）。
6.  **Spine 節點設計規範**：中大型資料中心最普遍部署 **4 台 Spine**；此配置可確保在單一 Spine 離線維護時，整個 Fabric 仍保有 **75%** 線速頻寬（遠優於傳統雙節點架構損失 50% 頻寬）。超大型資料中心進一步採用 16 或 32 台 Spine，將單點維護損失降至 **$\frac{1}{16}$ 或 $\frac{1}{32}$**。
7.  **線路標準規格**：現代資料中心主流標準為伺服器至 Leaf 採用 **10 Gbps 或 25 Gbps**，交換器間互聯（Fabric）採用 **40 Gbps 或 100 Gbps**。
8.  **佈線維運標準**：實體纜線極度龐雜，必須導入開源專案 **Prescriptive Topology Manager (PTM)** 進行自動化實體接線驗證。
9.  **標準化架構規範**：BGP 適應資料中心內部路由的標準規範收錄於 **RFC 7938**。
