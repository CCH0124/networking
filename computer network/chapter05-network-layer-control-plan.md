# The Network Layer: Control Plan

## Introduction

* 控制平面（Control Plane）的核心任務：負責計算、維護並安裝轉發表（Forwarding Table）與流表（Flow Table），進而主導資料平面（Data Plane）的封包轉發與處理行為
* 兩種控制平面實作方式
    * 逐路由器控制（Per-router Control，傳統分散式）
        * 每一台路由器內部同時具備轉發（資料平面）與路由演算法組件（控制平面）
        * 各路由器的路由組件透過通訊協定（如 OSPF、BGP）彼此直接通訊交換資訊，各自獨立計算並填入本地的轉發表
    * 邏輯集中式控制（Logically Centralized Control，SDN 架構）
        * 由一個*邏輯集中式控制器（Remote Controller）*統籌計算全網的轉發表/流表，並統一下發至各個路由器
        * 路由器內部僅需運行極簡的控制代理（Control Agent, CA），負責與控制器通訊並執行指示，CA 之間不互相通訊，也不參與轉發表的計算

* 邏輯集中的實務架構：從使用與管理角度看是一個單一中心服務點，但實務底層通常由多台伺服器組成叢集來實現，以滿足容錯（Fault-tolerance）與高擴展性（Scalability）需求


![Per-router control: Individual routing algorithm components interact in the control plane](images/5.1.png)

* 控制平面（上方）：每台路由器頂端都有一個獨立運行的 Routing Algorithm（路由演算法） 組件，各組件之間以多條水平箭頭相互連接交換訊息。
* 資料平面（下方）：路由演算法將計算出的路徑寫入本地的 Forwarding Table 中，供底層硬體依此轉發封包。

![Logically centralized control（邏輯集中式控制 / SDN）](images/5.2.png)

* 控制平面（上方）：由單一的 Logically centralized routing controller 作為中央大腦統籌所有路由計算。
* 控制代理（CA）與下發：各路由器內部僅保留輕量級的 Control Agent (CA)。控制器透過垂直控制通道與每個 CA 互動，將計算好的流表直接寫入底層設備，CA 之間並無橫向通訊。

## Routing Algorithms

* 系統建模與圖論抽象化：
    * 在網路控制平面的系統設計中，我們將整個網路拓撲抽象化為一個無向圖 $G = (N, E)$，其中 $N$ 代表節點（即執行轉發決策的實體路由器），$E$ 代表邊（即連接路由器的物理鏈路）。
    * 每一條鏈路都有其對應的核心度量值——鏈路成本 $c(x, y)$。這個數值在架構設計上可代表鏈路的物理長度、傳輸速率（鏈路頻寬）或維運資金成本。
    * 最優路徑決策（Least-Cost Path）： 路由演算法的終極任務，就是在一組給定的節點與鏈路成本中，找出端到端累積路徑成本（各段邊成本之和）最低的傳輸路徑。
* 三大演算法分類維度：
    * 全網全局型（Centralized / Link-State） vs. 局部邊緣分散型（Decentralized / Distance-Vector）：
        * Link-State (LS) 演算法：要求每個節點在運算前，都必須透過鏈路狀態廣播（Link-State Broadcast）獲取完整的全網拓撲與鏈路成本資訊。經典代表為 Dijkstra 演算法。
        * Distance-Vector (DV) 演算法：採迭代、分散式且非同步的運算架構。節點僅需知道與其直連鄰居的鏈路成本，並透過鄰居間反覆交換「距離向量（Distance Vector）」來收斂出全網最優路徑。經典代表為基於 Bellman-Ford 方程式的運算。
    * 靜態（Static） vs. 動態（Dynamic）：
        * 靜態路由改變極慢，通常需仰賴管理員手動調整鏈路成本。
        * 動態路由能對網路流量負載或拓撲變更做出即時自適應調整，但代價是容易引發路由迴圈（Routing loops）與路由震盪（Route oscillation）。
    * 負載敏感型（Load-Sensitive） vs. 負載無感型（Load-Insensitive）：
        * 負載敏感型演算法中，鏈路成本會動態反映當前的壅塞或延遲程度。早期的 ARPAnet 曾採用此設計，但實務上因易引發嚴重的系統不穩定而棄用。
        * 當今網際網路主流協定（如 OSPF、RIP、BGP）皆為負載無感型，鏈路成本不隨即時壅塞情況改變。

### The Link-State (LS) Routing Algorithm


1. LS 演算法的核心機制與全網視角 (Global View)
    * **全局資訊輸入：** LS 演算法的核心特徵是*在運算前，必須已知全網的拓撲結構與所有鏈路的成本*。
    * **鏈路狀態廣播 (Link-State Broadcast)：** 在實務部署中，全網視角是透過各個路由器節點向全網廣播*鏈路狀態封包*來達成的。每個封包詳細記載該節點與其直連鄰居的識別資訊及鏈路成本。
    * **一致的拓撲地圖：** 廣播漫延的結果使網域內的**每一台路   由器都擁有一份完全相同且完整的網路地圖**。各點隨後在本地端運行 LS 演算法，即可計算出一致的最少成本路徑。

2. 戴克斯特拉 (Dijkstra) 演算法與狀態變數
    * **單源最短路徑計算：** 網路界最著名的 LS 演算法為 **Dijkstra 演算法**，用於計算單一源節點 $u$ 到網路中所有其他節點的最少成本路徑。
    * **迭代收斂特性：** 此演算法採迭代方式運行。在第 $k$ 次迭代後，系統能精確確定到 $k$ 個目的地節點的最少成本路徑；且這 $k$ 條路徑，必然是所有端到端路徑中累積成本最小的前 $k$ 個。
    * **核心狀態變數定義**：
        * **$D(v)$**：在當前演算法迭代步驟中，從源節點 $u$ 到目的地 $v$ 的最少成本路徑估算值。
        * **$p(v)$**：源節點到 $v$ 的當前最少成本路徑上，緊鄰 $v$ 的前一個節點（即前驅鄰居節點）。
        * **$N'$**：節點的子集合。若節點 $v$ 已被納入 $N'$，代表從源節點到 $v$ 的確切最少成本路徑已 definitive 確定。
3. 演算法步驟與邏輯拆解 (Dijkstra's Algorithm Process)
    * 演算法包含一個「初始化步驟」與「循環步驟」，循環次數等於網路中的節點總數：
        * **初始化階段 (Initialization)：**
            * 將已確定集合 $N'$ 初始化為僅包含源節點自己：$N' = \{u\}$。
            * 對於所有其他節點 $v$：若 $v$ 是 $u$ 的直連鄰居，則將 $D(v)$ 設為其直接鏈路成本 $c(u,v)$；若非直連鄰居，則初始化為 $\infty$。
        * **循環運算階段 (Loop)：**
            * 在所有不在 $N'$ 中的節點裡，找出目前估算成本 $D(w)$ 最小的節點 $w$。
            * 將該節點 $w$ 加入確定集合 $N'$。
            * **更新鄰居成本：** 針對 $w$ 的所有不在 $N'$ 中的直連鄰居 $v$，更新其路徑估算值：
                $D(v) = \min(D(v), D(w) + c(w,v))$
        這行數學式的邏輯是：到達 $v$ 的新最少成本，要嘛是維持原先已知的成本 $D(v)$，要嘛是經由剛確定的 $w$ 再跨越一跳到 $v$ 的累積成本 ($D(w) + c(w,v)$)，兩者取其小。
    * 重複上述循環，直到所有節點皆被納入 $N'$ 為止（即 $N' = N$）。

4. 計算複雜度與系統效能數據證明 (Computational Complexity)
    * **【計算數據證明一： worst-case 時間複雜度】**
        * 假設網路中共有 $n$ 個節點（不含源節點）。
        * 在第 1 次迭代中，必須搜尋全部 $n$ 個節點以找出 $D(w)$ 最小者。
        * 在第 2 次迭代中，需搜尋剩下的 $n-1$ 個節點；第 3 次需搜尋 $n-2$ 個，依此類推。
        * 總檢索節點的次數為等差級數：$n + (n-1) + (n-2) + \dots + 1 = \frac{n(n+1)}{2}$
        * 因此，此標準實作在最壞情況下的時間複雜度為 $O(n^2)$。
    * **優化效能證明：Heap 堆積優化**
        * 在系統實作上，若改用 **堆積 (Heap)** 這種進階資料結構來儲存未定節點，能使「尋找最小值 (Line 9)」的步驟由線性時間（Linear time）巨幅縮減為對數時間（Logarithmic time），從而大幅優化整體系統複雜度。


![Abstract graph model of a computer network](images/5.3.png)

上圖，繪製了一個由 $(u, v, w, x, y, z)$ 六個節點（路由器）構成的無向網格拓撲。每條鏈路旁皆用數字標明了雙向對稱的物理鏈路成本（例如 $c(u,x)=1, c(x,y)=1, c(y,z)=2$，而非鄰居節點如 $u$ 到 $z$ 則無直連線路，初始成本視為 $\infty$）。

![Running the link-state algorithm on the network in Figure 5.3](images/table.5.1.png)

狀態轉移表，展示了以 $u$ 為源節點運行 Dijkstra 演算法時，從 Step 0（初始化）到 Step 5 的狀態收斂軌跡。
    * 例如：在 Step 1 時，演算法選擇了目前成本最低（1）的節點 $x$ 加入 $N'$，並立刻將目的地 $w$ 的前驅節點更新為 $x$，使 $D(w)$ 的估計值由原本一跳的 5 降低為經由 $x$ 的 4（$D(w)=4, p(w)=x$），展示了系統如何透過迭代逐步逼近全局最優解。

![Least cost path and forwarding table for node u](images/5.4.png)

 * **左側最短路徑樹**：以視覺化粗線繪製出從 $(u)$ 到達所有其他節點的端到端最少成本路徑（例如到 $(z)$ 的最短路徑為 $(u \to x \to y \to z)$，總成本為 4）。
 * **右側本地轉發表 (Forwarding Table)**：展示了如何將運算結果直接轉譯為控制平面的轉發表。轉發表僅需保留「目的地」到「下一跳輸出介面」的映射關係：
     * 目的地 $(v) \rightarrow$ 輸出介面 $((u,v))$
     * 目的地 $(w) \rightarrow$ 輸出介面 $((u,x))$ （經由最少成本路徑）
     * 目的地 $(x) \rightarrow$ 輸出介面 $((u,x))$
     * 目的地 $(y) \rightarrow$ 輸出介面 $((u,x))$
     * 目的地 $(z) \rightarrow$ 輸出介面 $((u,x))$
     * 目的地 $(z) \rightarrow$ 輸出介面 $((u,x))$

![Oscillations with congestion-sensitive routing](images/5.5.png)

上圖，繪製了一個環狀拓撲，展示當鏈路的成本指標與其即時流量負載（或延遲）掛鉤時，系統會產生的病態震盪現象。
    * 上圖包含 (a)、(b)、(c)、(d) 四個連續時間狀態。一開始流量全走逆時針；當 LS 偵測到逆時針擁塞（成本高）而順時針空閒（成本低）時，在下一輪運行中，所有路由器會「自同步」地將流量全部切換至順時針，導致順時針瞬間暴堵；隨後又在下一輪同時切回逆時針，流量在順時針與逆時針之間像鐘擺一樣無休止地同步交替震盪，嚴重破壞網路頻寬穩定性。

### The Distance-Vector (DV) Routing Algorithm
在控制平面的系統設計中，距離向量 (Distance-Vector, DV) 路由演算法是一種經典的**去中心化**分散式運算架構
。與需要全局地圖的 LS 演算法不同，DV 演算法的核心在於**「局部資訊交換、鄰居間相互回饋、自我迭代收斂」**。

1. 演算法的核心三大特性 (System Characteristics)
    DV 演算法在設計上具備以下三個關鍵維度:
    * 分散式 (Distributed)：每個節點無需知道全網的完整拓撲與鏈路成本。節點初始時僅知道與其直接相連（第一跳）的鄰居鏈路成本，隨後透過與鄰居持續交換資訊來逐步拼湊出到達目的地的最省路徑。
    * 非同步式 (Asynchronous)：不要求網域內所有路由器步調一致地「同步」運算。每台路由器可依據本地事件（如鏈路成本變更或接收到鄰居的新宣告）獨立、非同步地啟動計算。
    * 疊代式與自我終止 (Iterative & Self-Terminating)：節點間會不斷互傳距離向量，重算並再次發送，此過程持續循環，直到沒有任何鄰居之間有新的資訊需要交換時，演算法會自然進入靜止狀態 (Quiescent state)，無須任何中央指令來宣告終止。

2. 數學基石：貝爾曼-福特方程式 (Bellman-Ford Equation)
    DV 演算法的控制邏輯與動態規劃 (Dynamic Programming) 計算完全奠基於 Bellman-Ford 方程式
    $$d_x(y) = \min_v \{ c(x,v) + d_v(y) \}$$
    其中：
        * $d_x(y)$：從源節點 $x$ 到目的地 $y$ 的實際最少路徑成本
        * $\min_v$：對節點 $x$ 的所有直連鄰居 $v$ 進行取極小值運算
        * $c(x,v)$：從節點 $x$ 跨越第一跳到鄰居 $v$ 的直接鏈路成本
        * $d_v(y)$：鄰居 $v$ 到目的地 $y$ 的最少累積路徑成本
    * 轉發表 (Forwarding Table) 的轉譯
        * 這個方程式在控制平面具有極高實用價值。若某個鄰居 $v^*$ 能夠讓該方程式取得最小值，則 $v^*$ 即被路由器判定為到達目的地 $y$ 的下一跳 (Next-hop) 轉發目的地，系統會隨之更新轉發表

3. 路由器內部的路由資訊維護
    在分散式運作中，每台路由器 $x$ 必須在記憶體中維護並儲存三個核心資料結構
    * 直連鏈路成本：到所有直連鄰居 $v$ 的直接實體成本 $c(x,v)$
    * 自身距離向量：節點 $x$ 自身估算到全網所有目的地 $y$ 的距離向量 $D_x = [D_x(y): y \in N]$。
    * 鄰居距離向量：所有直連鄰居 $v$ 傳送過來的距離向量副本 $D_v = [D_v(y): y \in N]$

    當發生以下兩個觸發事件時，路由器會強行重新運行 Bellman-Ford 疊代計算
        * 事件 A：本地偵測到與某個直連鄰居的實體鏈路成本發生改變。
        * 事件 B：接收到來自任何一個直連鄰居傳送過來的新距離向量更新。
        * 宣告機制：計算完畢後，若且唯若 $x$ 自身的距離向量中的某個最少成本值發生改變時，節點 $x$ 才會向所有直連鄰居廣播其最新的距離向量；若重算後無變更，則保持沉默。

![Distancevector (DV) algorithm in operation](images/5.6.png)

圖上方呈現一個極簡的三節點三角形網路，節點為 $x, y, z$。鏈路成本分別為 $c(x,y)=2, c(y,z)=1, c(x,z)=7$。圖的中繪製了三行（分別代表 $x, y, z$ 三個節點的本地路由表）與三列（代表時間軸上的收斂步驟：Step 0 初始化、Step 1 第一輪向量交換、Step 2 第二輪向量交換）。每張路由表包含多個列向量，記錄自身與鄰居宣告的距離。收斂計算證明:

1. **Step 0 (初始化)**：各點只知道直連鄰居。$x$ 路由表中的自身向量為 $D_x =[0,2,7]$。由於尚未收到鄰居的宣告，其餘鄰居列向量皆初始化為 $\infty$。初始化完畢後，各點向鄰居發送初始向量。

2. **Step 1 (第一輪交換)**：$x$ 收到 $y$ 的與 $z$ 的。$x$ 利用 Bellman-Ford 重算到 $z$ 的距離
    $$D_x(z) = \min \{ c(x,y) + D_y(z), c(x,z) + D_z(z) \} = \min \{ 2+1, 7+0 \} = \mathbf{3}$$
    由於最少成本從 7 降為 3，其距離向量更新為 $[0,2,3]$，並決定下一跳為 $y$。因為向量發生了改變，$x$ 強制向 $y$ 與 $z$ 發送新向量。

3. Step 2 (最終收斂)：各點接收到 Step 1 的新向量再次重算。經計算後，發現各點的最少成本無任何變更，因此不再發送任何宣告，系統完美收斂至靜止狀態

![Changes in link cost](images/5.7.png)

在距離向量網路中，鏈路狀態變更會呈現兩種截然不同的收斂行為：

1. 好消息傳播極快
    * $y$ 與 $x$ 之間的實體成本從 4 降低為 1
    * 收斂時序：在 $t_0$ 時刻 $y$ 偵測到降價，將 $D_y(x)$ 更新為 1 並通告給 $z$；$t_1$ 時刻 $z$ 收到後將 $D_z(x)$ 從 5 降為 2 並通告給 $y$；$t_2$ 時刻 $y$ 收到更新但其成本未變，不再發送訊息，系統僅花費 2 次交換便迅速收斂穩定
2. 壞消息傳播極慢與無窮計數問題
    * 實體線性拓撲為 $x - y - z$，實體成本原為 $c(y,z)=1, c(z,x)=50$，而 $y$ 到 $x$ 的直接成本 $c(y,x)$ 突然從 4 暴增至 60
    * 系統陷入路由環路 (Routing Loop) 的過程證明：
        * 在 $t_0$ 時刻，$y$ 偵測到直接成本變為 60
        * 然而，此時 $y$ 記憶體中仍存著鄰居 $z$ 上一輪傳來的距離向量（$z$ 宣稱 $D_z(x)=5$）。由於 $y$ 缺乏全局視野，它盲目相信 $z$ 真的有另一條成本為 5 的替代路徑（實際上 $z$ 那條路徑正是經過 $y$ 本身)。
        * 因此，$y$ 重新計算其到 $x$ 的最少成本：
            $$D_y(x) = c(y,z) + D_z(x) = 1 + 5 = \mathbf{6}$$
            並將其到 $x$ 的下一跳指向 $z$。此時，$y \to z \to y$ 的雙向路由環路（黑洞）正式形成。
        * $y$ 向 $z$ 宣告其新成本為 6；$z$ 收到後發現鄰居 $y$ 到 $x$ 的成本變高，重算 $D_z(x) = c(z,y) + D_y(x) = 1 + 6 = \mathbf{7}$，並再通告給 $y$。
        * 兩者開始互相欺騙，數值以 1 為步長（6, 7, 8, 9...）緩慢向上攀升
    * 計算收斂數據證明：這種遞增會無休止地進行，直到第 44 次訊息交換後，$z$ 計算出的成本終於大於 50，此時 $z$ 才會放棄經由 $y$，改選擇其直連鏈路 $c(z,x)=50$，系統才終於終止無窮計數並重回穩定

### Intra-AS Routing in the Internet: OSPF

在網際網路的控制平面中，自治系統內部路由（Intra-AS Routing，亦稱為 IGP 內部網關協定）負責管理單一管理網域（如單一企業或 ISP）內部的封包路徑運算。OSPF 及其緊密相關的 IS-IS 協定是當今網際網路骨幹最主流的 IGP 技術。

#### 核心設計與基本運作機制 (OSPF Fundamentals):

1. 開放標準與鏈路狀態 (Link-State, LS) 本質
    * 它是一種純粹的鏈路狀態 (Link-State) 協定，利用廣播漫延 (Flooding) 將本地端鏈路狀態資訊通告全網，並在本地運行 Dijkstra 最短路徑演算法。
2. 全網一致的拓撲地圖 (LSDB)
    * 每個節點都會建構一份完整的鏈路狀態資料庫 (Link-State Database, LSDB)，也就是全網的無向圖。
    * 每台路由器皆以自己為根節點 (Root)，計算出一棵到達所有子網路、無迴圈的最短路徑樹 (Shortest Path Tree, SPT)
3. 鏈路成本 (Link Cost) 的度量配置
    * 鏈路權重（或稱 Metric）由網路架構師手動配置。常見做法是設為 1（實現最少跳數路由 Minimum-hop），或與鏈路頻寬成反比（避免流量走低速鏈路）
    * OSPF 的介面成本計算公式為
        $$\text{Interface Cost} = \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}}$$
4. 高可靠的訊息封裝與維護機制
    * IP 直接封裝：OSPF 訊息直接封裝於 IP 協定 (Protocol Number 89) 中，不經過 TCP 或 UDP，因此協定本身必須自行實作可靠傳輸（Reliable message transfer）與確認機制。
    * 故障偵測 (Keepalive)：路由器透過每 10 秒（預設 Hello_Interval）向鄰居發送 OSPF HELLO 訊息（IPv4 使用多播位址 224.0.0.5，IPv6 使用 FF02::5）來確保鄰居存活。若在 40 秒（Dead_Interval，預設為 Hello INTERVAL 的 4 倍）內未收到回應，則判定鄰居失效，立刻觸發全網重新收斂。
    * 定期更新與健壯性 (Robustness)：當鏈路狀態改變時，路由器會立刻觸發 LSA 更新；即使沒有變化，也會每 30 分鐘（1800 秒）定期重發 LSA，此設計可確保 LSDB 的健壯性與資料一致性。
#### 區域階層化設計 (Support for Hierarchy: OSPF Areas)

在大規模網路中，如果整張網圖都運行在同一個單一區域中，會面臨 LSDB 龐大、SPF 計算時間過長且 CPU 負載過重，以及鏈路閃爍（Link flap）引發全網動盪的擴展性災難。

1. 區域 (Area) 的邏輯切分：
    * OSPF 允許將一個單一的自治系統 (AS) 劃分為多個邏輯區域。廣播漫延 (LSA Flooding) 會被嚴格限制在區域邊界內，單一區域內部的拓撲改變不會引發其他區域重新運行完整的 Dijkstra 計算。

2. 雙層區域結構設計
    * 骨幹區域 (Backbone Area / Area 0 / 0.0.0.0)：整個 AS 中必須有且僅能有一個骨幹區域。骨幹區域的唯一系統任務是「負責在所有非骨幹區域之間轉發流量」。非骨幹區域之間的通訊在物理上或邏輯上必須直連骨幹區域，此放射狀設計是 OSPF 避免區域間路由環路 (Inter-area loop) 的核心機制。
    * 非骨幹區域 (Non-backbone Area)：用於連接終端主機或局域網段，區域內部路由僅需感知本地區域地圖。

3. 關鍵路由器角色定位
    * 區域邊界路由器 (ABR, Area Border Router)：跨接兩個或多個區域（其中一個必須是 Area 0）。ABR 內部會為每一個所連接的區域維護獨立且隔離的 LSDB。ABR 的職責是將某個區域內部（Type 1/2 LSAs）計算出的路由摘要成 Type 3 網路摘要 LSA (Summary LSA) 並注入到其他區域中。
    * 自治系統邊界路由器 (ASBR, Autonomous System Border Router)：作為 OSPF 網域與其他外部網路（如 BGP、靜態路由、其他 AS）的介面設備。ASBR 負責將外部路由重新分配（Redistribute）引入 OSPF 中，並生成 Type 5 外部 LSA (External LSA)。

## Routing Among the ISPs: BGP

### 背景與核心問題（Background & Objective）

* **核心情境與定位**：前節討論的 OSPF 等 intra-AS 路由協定僅決定**單一自治系統（AS）內部**的封包路徑；當封包必須跨越數個 AS（例如自非洲廷巴克圖的手機送往矽谷資料中心）時，則需要由所有 AS 共同遵循的 inter-AS 路由協定。**BGP（Border Gateway Protocol，[RFC 4271]）**即為網際網路上將數千家 ISP 彼此黏合在一起的事實標準協定，屬於類似距離向量（distance-vector）思維的**分散式、非同步**協定。
* **核心問題與兩大職責**：若沒有跨 AS 路由，各子網路將成為彼此未知且無法連線的「孤島」。BGP 以 **CIDR 化前綴（CIDRized prefix）** 而非單一 IP 位址作為路由單位（例如前綴 `138.16.68/22` 代表 1,024 個 IP 位址；原文排版省略斜線），將路由器轉送表項目抽象為 $(x, I)$（$x$ 為前綴、$I$ 為輸出介面編號），並提供每台路由器兩項核心能力：
    1. **自相鄰 AS 取得前綴可達性資訊**：讓各子網路向整個網際網路宣告自身存在。
    2. **判定通往各前綴的「最佳」路由**：當路由器得知通往同一前綴的多條路徑時，於本地端同時依據**政策（policy）**與**可達性資訊**執行選路程序。


### 通告架構與路由選路機制（Methodology / Architecture）

本節屬協定架構與演算法設計（未含受控實驗樣本）。BGP 透過連線分層、路徑屬性與階段式淘汰規則完成跨 AS 路由計算。

#### eBGP／iBGP 通告架構

* **路由器角色與連線類型**：AS 內的路由器分為**閘道路由器（gateway router）**（位於 AS 邊緣，直接連接其他 AS 的路由器，如 `1c`、`2a`、`2c`、`3a`）與**內部路由器（internal router）**（僅連接同 AS 內的設備，如 `1a`、`1b`、`1d`）。BGP 路由器之間透過 **TCP Port 179** 建立半永久性的 TCP 連線（即 BGP connection）：
    * **eBGP（External BGP）**：跨越兩個不同 AS 的連線，通常在相鄰閘道路由器之間的每條直連鏈路上建立一條。
    * **iBGP（Internal BGP）**：同一 AS 內路由器之間的邏輯連線，常見配置為全網狀（full mesh）TCP 連線，且**不一定對應實體直連鏈路**。


* **雙層擴散流程**：當 `AS3` 欲向 `AS2` 與 `AS1` 宣告子網路前綴 `x` 時，依序經由「`3a` → `2c`（eBGP 傳送 `AS3 x`）→ `AS2` 內包含 `2a` 在內的所有路由器（iBGP 傳送 `AS3 x`）→ `1c`（eBGP 傳送 `AS2 AS3 x`）→ `AS1` 內所有路由器（iBGP 傳送 `AS2 AS3 x`）」。

---

下圖對應教材 Figure 5.8／5.9 的三 AS 拓撲概念，觀察重點為**紅色長虛線箭頭**代表的跨 AS eBGP 通告與 `AS2` 內部的路由傳遞方向，以及**藍色短虛線**構成的 iBGP 全網狀邏輯連線（圖中前綴以大寫 `X` 標示，且省略 `AS1` 內部進一步擴散的紅色箭頭及 Figure 5.10 的 `1d–3d` 額外對等鏈路）：

    
    ![Network with three autonomous systems. AS3 includes a subnet with prefix x](images/5-8.png) Figure 5.8

    ![eBGP and iBGP connections](images/5-9.png) Figure 5.9

    ![eBGP 與 iBGP 跨 AS 路由擴散示意](images/5-10.1.png)

圖中可清楚對照：跨 AS 交界（`3a → 2c` 與 `2a → 1c`）時，發送方 AS 才會將自身識別加入路徑序列（由 `AS3,X` 變為 `AS2,AS3,X`）；而在 `AS2` 內部以 iBGP 傳遞時，該路徑資訊原樣分送給所有內部與邊緣路由器。

---

#### 關鍵路徑屬性與選路演算法

在 BGP 術語中，「**前綴＋BGP 屬性(BGP attributes)**」稱為一條**路由（route）**。跨 AS 與 AS 內部協作的兩個核心屬性如下：

* **`AS-PATH`**：記錄通告所歷經的 AS 編號（ASN）清單（每進入一個 AS 即加入該 AS 的 ASN）。除供衡量 AS 跳數外，亦用於**迴圈偵測與預防**——若路由器在清單中發現自身 AS，便直接拒絕該筆通告。
    * 下圖，從 AS1 到子網路 `x` 有兩條路由：一條使用 AS-PATH「`AS2 AS3`」；另一條則使用 AS-PATH「`A3`」
* **`NEXT-HOP`**：銜接 inter-AS 與 intra-AS 路由的關鍵欄位，指向**開啟該 `AS-PATH` 之鄰近(起點) AS 邊界路由器介面 IP 位址**（該介面不屬於本地 AS，但其所屬子網路與本地 AS 直接相連）。例如在下圖加入 `1d–3d` 鏈路後，`AS1` 內各路由器會學到兩條路由：
    * `2a 最左側介面 IP; AS2 AS3; x` (從 AS1 經由 AS2 到達 x 的路由「AS2 AS3 x」，其 `NEXT-HOP` 屬性即為路由器 2a 左側介面的 IP 位址)
    * `3d 最左側介面 IP; AS3; x` (從 AS1 繞過 AS2 到達 x 的路由「AS3 x」，其 `NEXT-HOP` 屬性則是路由器 3d 最左側介面的 IP 位址)

    > 每條 BGP 路由都寫成一個包含三個元件的清單：NEXT-HOP；AS-PATH；目的地前綴（destination prefix）

![Network augmented with peering link between AS1 and AS3](images/5-10.png) Figure 5.10

* **熱馬鈴薯路由（Hot Potato Routing）**：路由器會查詢自身的 intra-AS 路由資訊（如 OSPF），選出前往 `NEXT-HOP` 成本最低的那條路由，以求**最快將封包丟出自家 AS**（不在乎 AS 外部剩餘成本）。以 Figure 5.10 的 `1b` 為例，若以經過鏈路數計費，`1b → 2a` 成本為 **2**、`1b → 3d` 成本為 **3**（註：原文此處將 `3d` 誤植為 `2d`），因此熱馬鈴薯路由會讓 `1b` 選擇經 `AS2`（`2a`）離開，而 `1d` 則可能直接選擇 `AS3`，導致**同一 AS 內不同路由器對同一前綴選出不同的 AS 路徑**。總結：將外部前綴寫入轉送表 $(x, I)$ 必須**同時仰賴 BGP 與 intra-AS 協定**。
* **BGP 路由選擇演算法（Route-Selection Algorithm）**：當路由器對同一前綴學到兩條以上可接受路由時，依序執行下列淘汰規則直至僅剩一條：
    1. **最高 `local preference`（本地偏好值）**：完全由該 AS 管理員依政策設定（本地設定或由同 AS 其他路由器學得）。
    2. **最短 `AS-PATH`**：若只看本條規則，BGP 等同於以 AS 跳數（而非路由器跳數）為距離的 DV 演算法。
    3. **最近 `NEXT-HOP`（熱馬鈴薯路由）**：在偏好值與 AS 路徑長度皆相同時，以 intra-AS 成本最低者勝出。
    4. **BGP 識別碼（BGP identifiers）**：前敘規則仍平手時的最終決勝依據（詳見 `[Stewart 1999]`）。



> **關鍵反轉範例**：回到 Figure 5.10 的路由器 `1b`，若單用熱馬鈴薯路由，`1b` 會選成本較低的 `2a`（路徑 `AS2 AS3`）；但在完整 BGP 選路演算法中，**規則 2 優先於規則 3**，故 `1b` 會改選跳數較短的 `AS3`（經 `3d`），使整體端對端延遲較有機會降低。

### 核心發現、體系對照與實務應用（Key Findings & System Hierarchy）

#### 實務規模與 inter-AS／intra-AS 分工對照

* **真實世界路由表規模**：依據教材引述之 `routeviews.org` 與 `[Huston 2019b]` 觀察，Tier-1 ISP 路由器的 BGP 路由表通常包含**超過 50 萬條路由**（前綴與對應屬性）。
* **為何必須區分兩套路由協定？（*Principles in Practice* 專欄）**：

| 比較維度 | Inter-AS 路由（BGP） | Intra-AS 路由（如 OSPF／IS-IS） |
| --- | --- | --- |
| **政策（Policy）** | **主導地位**：須控管流量是否經由特定 AS，以及決定替哪些鄰居轉送中繼流量（transit traffic）；藉路徑屬性與通告過濾落實 | 名義上屬單一管理域，政策考量比重極低 |
| **擴展性（Scale）** | **關鍵課題**：演算法與資料結構必須應付大量互連網路與數十萬級別前綴 | 影響較小；ISP 過大時可切分為多個 AS，或在 OSPF 內部劃分階層式 areas |
| **效能（Performance）** | **次要考量**：通常優先滿足政策條件，寧可採用較長或較貴的路徑；AS 間甚至缺乏統一成本定義（僅有 AS 跳數） | 較能專注於最佳化路徑效能與鏈路權重成本 |

#### 商業政策落實機制（Routing Policy）

在真實路由決策中，**政策（`local preference`）可凌駕最短 `AS-PATH` 與熱馬鈴薯路由**。教材 Figure 5.13 以六個 AS（骨幹供應商 `A`、`B`、`C` 與存取 ISP `W`、`X`、`Y`，其中 `X` 為連接 `B` 與 `C` 的**多宿網路 multi-homed access ISP**）說明如何透過選擇性路由通告（selective route advertisement）實現商業關係：

    ![A simple BGP policy scenario](images/5-13.png)

    * **防止客戶變中繼（Stub 行為）**：即使 `X` 得知經由 `C` 可達 `Y`（路徑 `XCY`），`X` **不會**將 `XCY` 通告給另一家供應商 `B`；`B` 不知情，自然不會將前往 `Y` 或 `C` 的流量轉丟給 `X`。
    * **避免同業搭便車（No free ride）**：骨幹 ISP `B` 向 `A` 學到路徑 `AW` 後，會將 `BAW` 通告給**客戶 `X`**，但**不會**通告給**對等骨幹 `C`**，以避免自行負擔 `A` 與 `C` 之間的中繼成本。
    * **商業經驗法則（Rule of Thumb）**：目前並無統一的全球官方標準規範骨幹 ISP 互通（對等協議通常由雙方私下簽訂且多屬機密），但商業 ISP 普遍遵循的原則是：**流經 ISP 骨幹網路的流量，其來源或目的地（或兩者）原則上應位於該 ISP 的客戶網路內**。

#### 延伸應用：IP-Anycast

除了跨 AS 互連，BGP 亦常被用來實現 **IP-anycast**（`RFC 1546`、`RFC 7094`）：將分散於全球不同地理位置的伺服器指派**相同的 IP 位址**，並透過標準 BGP 各自宣告；全球 BGP 路由器會將多筆通告視為通往同一地點的不同路徑，進而各自選取 AS 跳數「最近」的目標。

下圖以概念示意（`IP 8.8.8.8`）說明 BGP 如何透過 `AS-PATH` 長度完成 Anycast 導流，請觀察**用戶端所在 `AS XX1` 面對兩處相同 `IP 8.8.8.8` 伺服器時的選路結果**（右下角列出四條候選 `AS path`，最終選定較短的 `xx1 xx2`）：

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQww4hQorZlvDV2y_6yPJd-kqvZt0pNrRcJvLR-RG9j9iocmrPOexcusp0G&s=10) 資料來源：黑暗執行緒


圖中雖然左側與右側伺服器位於不同 AS（`AS XX2` 與 `AS XX4`）之後，但因宣告相同位址，`AS XX1` 上的路由器只需執行標準選路規則，便自然將封包導向距離僅兩跳的左側實例。


* **實務落地差異（CDN vs. DNS）**：
    * **CDN 通常不採用 IP-anycast**：因為 BGP 動態路由變化可能導致**同一條 TCP 連線**的不同封包被導向不同伺服器實例，破壞連線狀態。
    * **DNS 根伺服器廣泛採用**：第 2.4 節與本節指出，全球根 DNS 伺服器僅使用 **13 組 IP 位址**（由 12 個組織管理、共近 2,000 個執行個體，部分位址對應超過 100 台全球實例）；當查詢發往這 13 組位址之一時，便透過 IP-anycast 自動導向最近的根伺服器。



#### 跨協定整合實例：企業取得網際網路存取

教材以新創公司 **Xanadu Inc.**（`xanadu.com`）為例，串聯 IP 定址、DNS 與 BGP 四個關鍵步驟：

1. **連線與取得位址區段**：與當地 ISP 簽約建立實體連線（如專線或 DSL），取得一段 IP 位址（例如含 **256** 個位址的 `/24`），分別指派給 Web、mail、DNS 伺服器與閘道路由器（若 ISP 採用 NAT，架構會更複雜）。
2. **網域註冊與 TLD 記錄**：向網域註冊商取得 `xanadu.com`，並提供自家權威 DNS 伺服器 IP，由註冊商寫入 `.com` TLD 伺服器。
3. **設定權威 DNS 紀錄**：在公司 DNS 伺服器內建立 `[www.xanadu.com](https://www.xanadu.com)` 與 mail 伺服器等主機名稱對 IP 的映射（參考第 2.4 節的 `Type A`、`Type MX` 等紀錄）。
4. **BGP 全網宣告（關鍵最後一哩）**：當地 ISP 透過 BGP 將該 `/24` 前綴（或彙總前綴）通告給上游與相鄰 ISP，經層層擴散至全球路由器轉送表，外部使用者（如 Alice）的 TCP SYN 封包才能順利抵達目標伺服器。

---

### 結論、實務意涵與文本邊界（Implications & Limitations）

* **核心工程啟發**：
    * **全域連通與自治政策的平衡**：BGP 結合 CIDR 彙總前綴、`AS-PATH` 防環、`NEXT-HOP` 內外橋接，以及 `local preference` 政策優先層級，證明網際網路的可擴展性建立在「**將商業政策置於純粹最短路徑之上**」的務實妥協。
    * **多層協作的必要性**：對外封包轉送無法單靠 BGP 完成（仍須靠 OSPF 等 intra-AS 協定算出前往 `NEXT-HOP` 的內部輸出介面），而企業對外開放服務亦須同時仰賴 ISP 連線、DNS 解析與 BGP 前綴廣播三者到位。

* **邊界限制與權衡取捨（Trade-offs）**：
    * **效能與穩定度取捨**：因政策優先且缺乏全域一致的鏈路成本度量，BGP 選出之跨 AS 路徑通常未必是全域延遲最低者；而熱馬鈴薯路由更會衍生 AS 內部「各自提早拋出封包」的自私效應。在 IP-anycast 應用中，路由收斂變動對有狀態 TCP 連線造成的風險，也限制了其在 CDN 的普遍採用（無狀態 DNS 查詢則非常適合）。
    * **教材範圍邊界**：本節刻意聚焦於 BGP 的高層次職責、選路規則與政策框架，未展開封包層級訊息格式（如 TCP 承載的具體訊息欄位）或完整的 RFC 4271 多重 tie-breaker 細則，建議延伸查閱書末引述的 `[Stewart 1999]`、`[Huston 2019a]` 與 `[NSRC 2025]` 等參考文獻。

## 5.5 The SDN Control Plane

> **章節脈絡與先備知識**：本節延伸第 4.4 節的廣義轉送（generalized forwarding）與第 5.1 節的控制平面架構。因轉送決策可跨 L2／L3／L4 多層標頭欄位，SDN 文獻統一將轉送設備稱為**封包交換器（packet switches，簡稱 switches）**；此外，本節亦為後續 5G 行動網路控制平面（採類 SDN 設計）的基礎。


### 背景與範式轉移目的（Background & Objective）

* **傳統垂直整合架構的痛點**：過去的路由器／交換器屬單體式、垂直整合（monolithic, vertically integrated）設備，由單一廠商綁定硬體轉送與內嵌控制平面軟體（如各設備各自執行 OSPF／BGP），導致管理複雜且創新受限。
* **欲解決之核心問題**：SDN（Software-Defined Networking）控制平面旨在回答三個關鍵問題：
    1. 各交換器的流表（flow table）應由何處、如何計算？
    2. 當底層設備發生狀態變化（例如鏈路中斷／恢復）時，流表如何即時更新？
    3. 如何協調多台交換器的流表項目，以達成一致的**全網端對端行為**（如端對端路徑、分散式防火牆、負載平衡）？


* **核心設計哲學——「解耦（Unbundling）」**：教材將 SDN 的解耦比喻為電腦產業從大型主機（Mainframe）**走向**個人電腦（PC）的演進——將「硬體交換器」、「控制器（網路作業系統）」與「網路控制應用程式」拆分成獨立層級，分別由不同廠商或組織開發，建立開放的創新生態。

#### SDN 架構四大核心特徵

1. **基於流量的轉送（Flow-based forwarding）**：可依據傳輸層（L4）、網路層（L3）、鏈路層（L2）的任意多組標頭欄位進行轉送（例如 OpenFlow 1.0 支援 **11 個標頭欄位＋1 個輸入埠 ID**，共 12 項；較新版本已擴展至 **41 項** `[Bosshart 2014]`），有別於傳統僅看目的 IP 位址的轉送。
2. **資料平面與控制平面分離（Separation of data plane and control plane）**：資料平面是單純且高速的交換器，執行流表的「比對加動作（match-plus-action）」規則；控制平面則是計算並管理流表的伺服器與軟體。
3. **控制功能外移至交換器之外（Network control functions external to switches）**：控制軟體執行於與交換器分離的遠端伺服器，包含 **SDN 控制器**（即網路作業系統 `[Gude 2008]`）與**網路控制應用程式**。對外呈現**邏輯集中（logically centralized）**，實務上通常部署於多台伺服器以兼顧擴展性與高可用性（HA）。
4. **可程式化的控制平面（Programmable network control plane）**：上層網路控制應用程式等同於控制平面的「大腦」，透過控制器 API 實作路由（如 Dijkstra 演算法）、存取控制（防火牆）或伺服器負載平衡等功能。

---

### 控制器三層架構、OpenFlow 與互動流程（Methodology / Architecture）

本節屬協定與系統架構設計（無受控實驗樣本）。以下依教材結構拆解 SDN 控制器的抽象三層（5.5.1）、南向通訊協定 OpenFlow（5.5.2）與端對端事件處理流程（5.5.3）。

#### SDN 控制器三層架構（對應 Figure 5.15／NOX 原型）

由下而上（Bottom-up）劃分為三個層級：

| 層級（由下而上） | 介面名稱 | 核心職責與實作重點 |
| --- | --- | --- |
| **1. 通訊層（Communication Layer）** | **南向介面（Southbound Interface）** | 負責控制器與受控設備之間的訊息傳輸，並回報本地觀測事件（鏈路 up/down、設備加入、心跳 heartbeat）。**OpenFlow** 是最早期且幾乎所有控制器皆支援的南向協定。 |
| **2. 全網狀態管理層（Network-wide State-Management Layer）** | — | 維護最新全網狀態，包含主機、鏈路、交換器資訊、流表計數器（counters）以及各交換器流表的副本，供上層應用決策使用。 |
| **3. 網路控制應用層介面（Interface to Network-control Applications）** | **北向介面（Northbound Interface）** | 提供 API 讓應用程式讀寫狀態與流表，並**註冊狀態變更事件通知（register for notifications）**。許多熱門控制器採用 **REST** 請求／回應介面（`[Fielding 2000]`）。 |

* **邏輯集中 vs. 實體分散的工程挑戰**：當底層以多台伺服器分散實作控制器與狀態資料庫（以提供容錯、高可用性與效能）時，內部必須處理事件邏輯時間排序（logical time ordering）、一致性（consistency）與共識（consensus）等分散式系統議題（教材引述 `[Lamport 1989; Lampson 1996; Panda 2013; Ferguson 2021]`）。

---

下圖對應教材 Figure 5.14／5.15 的 SDN 分層視圖，整理了應用、控制與基礎設備三層如何銜接。觀察重點在於**控制層（Controllers）之間具備橫向同步雙向箭頭**，體現「邏輯集中、實體分散」的實務部署模式；向下透過 **Southbound（OpenFlow / Other API）** 同時納管實體交換器（`Physical Switches`）與虛擬交換器（`Virtual Switches`），向上透過 **Northbound** 支撐 `Services` 與 `Automation` 等應用生態（如負載平衡、資安、監控與效能管理）。

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTdEEg6fMmJw0wvcA63aE5uSWoYHJEFTAVsxbvTpWDHaqa0033Qq3TCSbg&s=10) 資料來源：iT 邦幫忙::一起幫忙解決難題，拯救IT 人的一天

與教材最簡化單一伺服器圖（Figure 5.14）相比，圖中特別呈現出多台控制器彼此協作的結構，以及南向介面可並存 OpenFlow 與其他控制協定的彈性。

![Components of the SDN architecture: SDN-controlled switches, the SDN controller, network-control applications](images/5-14.png) Figure 5.14  

![Components of an SDN controller](images/5-15.png)

---

#### OpenFlow 南向協定訊息分類

* **傳輸層規格**：OpenFlow 運作於 **TCP** 之上，預設連接埠號為 **6653**。
* **核心訊息速查表（考試高頻考點）**：

| 傳輸方向 | 訊息名稱 | 核心用途 |
| --- | --- | --- |
| **Controller → Switch** | **`Configuration`** | 查詢或設定交換器的組態參數 |
| **Controller → Switch** | **`Modify-State`** | 新增、刪除或修改交換器流表項目，以及設定交換器連接埠屬性 |
| **Controller → Switch** | **`Read-State`** | 蒐集交換器流表與連接埠的統計資料及計數器數值 |
| **Controller → Switch** | **`Send-Packet`** | 命令交換器將 payload 中夾帶的特定封包自指定連接埠送出 |
| **Switch → Controller** | **`Flow-Removed`** | 通知控制器某筆流表項目已被移除（例如逾時 timeout 或受 `Modify-State` 影響） |
| **Switch → Controller** | **`Port-status`** | 通知控制器某連接埠狀態發生變化（如鏈路中斷／恢復） |
| **Switch → Controller** | **`Packet-in`** | 將**未比對到任何流表項目**的封包（或規則指定轉送給控制器的封包）送交控制器處理 |

---

#### 資料平面與控制平面互動實例：鏈路斷線重算

本例以 **Dijkstra 演算法**執行最短路徑路由，並與傳統 per-router 控制（5.2.1／5.3 節）做出兩點關鍵區隔：

* **演算法外移**：Dijkstra 演算法作為獨立應用程式執行於交換器**之外**。
* **更新收斂對象不同**：交換器僅將鏈路狀態更新送給 **SDN 控制器**，而非泛洪（flooding）給彼此。

當交換器 **`s1` 與 `s2` 之間的鏈路中斷**時，六步驟互動流程如下：

![SDN controller scenario: Link-state change](images/5-16.png)

1. **事件上報**：`s1` 偵測與 `s2` 的鏈路失效，透過 OpenFlow **`port-status`** 訊息通知 SDN 控制器。
2. **更新資料庫**：控制器接收訊息並交由 **`link-state manager`** 更新 **link-state database**。
3. **觸發通知**：事先向控制器註冊變更通知的 **Dijkstra 鏈路狀態路由應用** 收到事件通知。
4. **重新算路**：該應用向 `link-state manager`（及可能的其他狀態管理元件）讀取最新狀態，計算新的最小成本路徑。
5. **計算流表變更**：該應用與 **`flow table manager`** 互動，決定哪些交換器的流表需要更新。
6. **下發流表規則**：`flow table manager` 透過 OpenFlow 協議更新受影響交換器的流表項目。

> **⚠️ 讀書筆記提醒（教材原文前後不一致處）**：在 5.5.3 節前導敘述中，作者設定 `s1`–`s2` 斷線後影響 **`s1`、`s3`、`s4`** 的規則而 `s2` 不變；但在步驟 6 卻寫成更新 **`s1`**（改經 `s4` 往 `s2`）、**`s2`**（改自 `s4` 接收來自 `s1` 的封包）與 **`s4`**（轉送 `s1` 往 `s2` 的封包）。做筆記或解題時，建議直接依步驟 6 的「`s1` 經 `s4` 轉至 `s2`」邏輯理解，並留意此處圖文編號差異。

---

### 架構對比、產業案例與演進脈絡（Key Findings & Case Studies）

#### 傳統 Per-Router 控制 vs. SDN 控制對照表

| 比較維度 | 傳統控制平面（OSPF／BGP） | SDN 控制平面（如 OpenFlow 架構） |
| --- | --- | --- |
| **轉送規則依據** | 以目的 IP 位址為主（Forwarding Table） | 跨 L2／L3／L4 多欄位比對加動作（Flow Table） |
| **控制邏輯位置** | 內嵌於每台路由器中，硬體軟體垂直整合 | 抽離至遠端軟體伺服器（控制器＋應用程式） |
| **鏈路事件傳遞** | 路由器間彼此泛洪（LS）或交換距離向量（DV） | 交換器透過南向協定回報給 SDN 控制器 |
| **架構彈性** | 單一廠商綁定，新增網路功能須改動設備韌體 | 透過北向 API 撰寫／抽換應用程式即可擴充功能 |


#### 3.2 實務控制器案例對照：ONOS 與 Google Orion（重點專欄）

在早期，SDN 僅有單一協定（OpenFlow）與單一控制器（**NOX**）；現代控制器則聚焦於將「邏輯集中」落實於高可用性的分散式平台：

| 比較面向 | ONOS®（Figure 5.17） | Google Orion（Figure 5.18，`[Ferguson 2021]`） |
| --- | --- | --- |
| **定位與場域** | 開源控制器，由 Open Networking Foundation（ONF）支援維護 | Google **第二代** SDN 平台，控制 **Jupiter** 資料中心與內部 **B4** 全球廣域網路 |
| **核心儲存與協調** | **Distributed Core**：多台伺服器執行相同 ONOS 副本，提供複製與協調，增加伺服器可線性擴充容量 | **NIB（Network Information Base）**：邏輯集中資料儲存＋資料驅動 **pub/sub** 機制，支援全域事件排序（利於除錯），可處理約 **每秒 100 萬筆**讀寫事件 |
| **分域容錯設計** | 叢集內副本複製與協調 | 依網路切分 **domain**，每個 domain 由一個 Orion 實例負責，限制故障影響半徑與負載 |
| **核心微服務／分層** | 北向抽象、Distributed Core、南向抽象（遮蔽底層設備與協定異質性，使核心具備 device／protocol-agnostic 特性） | **Topology Manager**（拓撲與埠統計）、**Config Manager**（參數設定與正確性驗證）、**Flow Manager**（執行流表狀態調和 *flow state reconciliation*） |
| **北向與應用特色** | **Intent framework**：讓應用提出高階需求（如允許／阻擋主機 A 與 B 互通）而無須指定執行細節；支援同步查詢（query）與非同步回呼（listener callbacks） | 實作 **Intent-based networking（意圖導向網路）**：上層指定目標狀態（**what**）而非修改步驟（**how**）；上層應用透過 NIB 互動，含 **Routing Engine**（域內路由）、**Raven**（域間路由）、**IBR-C**（資料中心 spline 路由）、**TE**（流量工程）、**Path Exporter**（匯出資料平面狀態） |

> **註**：教材內文在介紹 Orion 專欄時，有兩處小筆誤——將 `Figure 5.18` 誤印為 `Figure 7.18`，並將 `Orion NIB` 誤印為 `Orion MIB`，整理筆記時應統一採用 `Figure 5.18` 與 `NIB`。此外，章末複習題 **R18** 仍提及開源控制器 **OpenDaylight** 的服務抽象層（Service Abstraction Layer, SAL），顯示舊版概念偶見於題庫中。

---

下圖取自 Google Orion 原始論文 `[Ferguson 2021]`，精確對應教材專欄的核心元件配置。觀察重點由上而下分為三區：控制平面（Control Plane）**由上層 `Orion App`／`Routing Engine` 經 `Northbound Interface` 存取 `Orion Core` 內的 `Network Information Base (NIB)`；`NIB` 下方三個核心元件分別為 `Flow Manager`、`Topology Manager`、`Config Manager`，再經 **`Openflow Front End (OFE)`** 與**資料平面（Data Plane）的 `SDN Switch`（內建 **`OpenFlow Agent (OFA)`**）透過 `OpenFlow` 溝通；右側 **`Management Plane`** 則橫跨三層負責 SLA 合約、政策監控與設備佈建。

![Google Orion 控制平面與 NIB 核心架構.](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQtZEAeuMfwf-DTuV5mch8LP26faaDN8BHnUItzOFQXk9ruo8WsmSIAQqM&s=10) 資料來源：Semantic Scholar

這張論文原圖特別補充了教材正文未細談的 **OFE／OFA** 邊界銜接角色，有助於理解 `NIB` 的邏輯意圖如何向下轉換並調和至實體資料平面交換器。

#### SDN 歷史演進脈絡

| 時期 | 代表系統／里程碑 | 關鍵技術特徵 |
| --- | --- | --- |
| **1970 年代初** | **TYMNET I**（`[Tymes 1981]`） | 虛擬電路資料網路，具實體分離的**樹狀控制網路**連往根控制器，資料平面可為任意網狀拓撲 |
| **1970 年代初** | **AT&T Spider**（`[Fraser 1993]`） | 明確分離資料／控制平面，以專屬虛擬電路承載控制訊息 |
| **1990–2000 年代** | ATM 多控制器框架與分離倡議（`[van der Merwe 1998]`、`[Feamster 2004]`、`[Lakshman 2004]`、`[RFC 3746]`） | 再次推動資料與控制平面分離；另有 AT&T 的 **RCP**（Routing Control Platform）以單台商用電腦替骨幹網路計算路由 |
| **2007 年起** | **Ethane**（`[Casado 2007]`）→ **OpenFlow** | 以簡易流量導向乙太網路交換器＋match-plus-action 流表＋集中式控制器為基礎，**2007 年已部署超過 300 台交換器**，隨即演進為 OpenFlow 專案 |

### 4. 結論、未來挑戰與筆記速查（Implications & Limitations）

* **產業與技術意涵**：
    * **白牌化與 NFV 延伸**：SDN 以「商用一般化交換硬體（commodity hardware）＋軟體控制平面」顛覆專有單體式設備。其延伸概念 **NFV（Network Functions Virtualization，第 4.5 節）** 進一步嘗試以一般伺服器、交換器與儲存設備取代專用硬體中間盒（middleboxes，如專用快取設備）。
    * **意圖導向維運（Intent-based Networking）**：在 Google Orion 中，意圖由上而下（top-down）**傳遞且在較長時間尺度保持穩定；底層網路狀態與調和修復則由**下而上（bottom-up）高速變動，大幅降低大規模私網維運者的認知負荷。

* **現有侷限與未來挑戰**：
    * **控制器強健性與快速復原**：如何在伺服器／路由器當機或連線中斷時維持控制平面韌性並快速恢復（`[Ferguson 2021; Krentsel 2024]`）。
    * **更豐富的資料平面可程式化**：單靠 match-plus-action 表達能力有限，因而催生支援變數、算術／布林運算與條件判斷且可線速處理的程式語言 **P4**（*Programming Protocol-independent Packet Processors*）。
    * **多應用組合與分散式更新一致性**：不同開發者撰寫的 SDN 應用程式（例如負載平衡與路由）必須能安全疊加於**同一批流量**上，並提供高層抽象讓管理員推理「更新分散式交換器期間，飛行中封包（packets in flight）的行為」。

## ICMP: The Internet Control Message Protocol

### 背景與協定定位（Background & Objective）

* **核心定位與標準**：**ICMP（Internet Control Message Protocol）** 定義於 **`RFC 792`**，供**主機（hosts）與路由器（routers）**之間彼此傳遞**網路層資訊（network-layer information）**。
* **最典型的需求情境——錯誤回報（Error Reporting）**：在日常連線（例如瀏覽 HTTP 網頁）時，若收到類似 `"Destination network unreachable"` 的錯誤訊息，其源頭便是 ICMP。當路徑上的某台 IP 路由器找不到通往目標主機的路徑時，便會產生並回送一則 ICMP 訊息通知來源主機。
* **非僅限於錯誤訊號**：原文特別強調，ICMP 的用途**不只有回報錯誤條件**，同時也支撐網路可達性檢測與路徑探測（如 `ping` 與 `Traceroute`）等資訊查詢功能。

---

### 封裝架構與探測機制（Methodology / Architecture）

本節屬協定格式與運作流程設計（無實證實驗樣本）。以下依原文脈絡拆解 ICMP 的分層封裝位置、錯誤訊息欄位，以及 `ping`、`Traceroute` 兩項代表應用的實作邏輯。

#### 分層位置與封包封裝結構

* **「看似屬於 IP、架構位於 IP 之上」**：ICMP 常被視為 IP 的一部分，但就協定架構而言，它其實**緊鄰在 IP 之上（just above IP）**——ICMP 訊息是直接封裝於 **IP 資料報的 payload** 中傳送（與 TCP、UDP segment 相同）。
* **解多工（Demultiplexing）編號**：當主機收到一個 IPv4 資料報，若其標頭的上層協定欄位（`Protocol`）值為 **`1`**，接收端便將內容解多工交給 ICMP 處理（對照第 4.3.1 節：TCP 為 `6`、UDP 為 `17`）。
* **錯誤訊息必備內容**：每則 ICMP 訊息都包含 **`type`** 與 **`code`** 欄位，並且**夾帶觸發該 ICMP 訊息之原始 IP 資料報的標頭（header）及前 8 個位元組（first 8 bytes）**，讓來源端得以辨識究竟是哪一個送出的資料報引發錯誤。


下圖以乙太網路常見的 `1500 bytes` IP MTU（`20 + 8 + 1472 = 1500`）為例，視覺化 ICMP 在封包堆疊中的巢狀封裝位置。觀察重點為由外而內的四層欄位寬度：`MAC header (14 bytes)` → `IP header (20 bytes)` → `ICMP header (8 bytes)` → `ICMP Payload (1472 bytes)`，印證原文「ICMP 訊息承載於 IP 資料報 payload 中」的架構定位。

![ICMP 封裝於 IP 資料報示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS9RhqOZzhawsg64Ju8E_7fJ1m1JxcAaSGHZqruVAkFO9EU1g9L20ju5CU&s=10) 資料來源：Arista Community Central

需特別留意：**圖中展示的 `1472 bytes` 屬於一般最大長度 payload（如大封包 Echo 測試）**；若是 ICMP **錯誤回報訊息**，其 payload 依原文規範則是「**觸發錯誤之原始 IP 標頭＋前 8 bytes**」（例如可涵蓋 TCP／UDP 來源與目的埠號，方便來源端對應到特定連線或程式）。


#### `ping` 運作機制（Echo Request / Reply）

* **封包類型**：`ping` 程式向目標主機發送 **`type 8, code 0`**（echo request）的 ICMP 訊息；目標主機收到後，回傳 **`type 0, code 0`**（echo reply）。
* **作業系統層級實作（重要考點）**：多數 TCP/IP 實作將 `ping` 的**伺服端（server）直接內建在作業系統核心中**，並**不是**獨立的使用者行程（process）；而 `ping` **用戶端（client）** 則必須具備要求作業系統產生 ICMP `type 8, code 0` 訊息的能力（原文引述 `[Stevens 1990]` 第 11 章提供 C 語言範例；章末第 384–385 頁的 Python 實作作業 `Socket Programming Assignment 5` 則為了簡化，改以 UDP 模擬並統計 RTT 的最小、平均、最大、標準差與掉包率，未完全遵循 `RFC 1739`）。

---

下圖對照 `ping` 往返兩端封包的標頭欄位變化。觀察重點為左側 `Echo Request` 與右側 `Echo Reply` 的三處同步變動：`IP Header` 的 `Source IP`（`192.168.1.10`）與 `Destination IP`（`8.8.8.8`）對調、兩者 `Protocol` 欄位皆固定為 **`1 (ICMP)`**，以及 `ICMP Header` 中由 **`Type: 8, Code: 0`** 變為 **`Type: 0, Code: 0`**，其餘 `Checksum`（依新內容重算）、`Identifier`、`Sequence number` 與 `Data` 欄位則供來源端配對往返封包與計算 RTT。

![Ping Echo Request 與 Reply 對照](https://encrypted-tbn1.gstatic.com/licensed-image?q=tbn:ANd9GcREixRGxaQU2QK9gcxdi_ZUjN-GqZ0t407O9svbMF65Wfvqg5KVlSfTE5xKZZO6Tw8-MOAg74NhVsddNYw) 資料來源：Made with Google AI

透過上述配對欄位與系統內建回應機制，`ping` 無需在目標主機架設額外應用層服務，即可快速驗證網路層連通性與往返延遲。

---

#### `Traceroute` 運作機制（TTL 遞增與停止條件）

`Traceroute`（詳見第 1 章與 `RFC 1393`）利用 **IP TTL 過期機制**搭配 **ICMP 訊息**重建沿途路由器清單與各跳往返延遲（RTT）：

1. **發送探測封包**：來源主機發送一連串一般 IP 資料報至目標主機，每個資料報內裝載一個**目的埠號極不可能被使用（unlikely UDP port number）的 UDP segment**。第一筆設 `TTL = 1`、第二筆 `TTL = 2`、第三筆 `TTL = 3`，依此遞增，並同時啟動計時器。
* 實務上，標準 `Traceroute` 對每個 TTL 值會**連續發送一組 3 個封包**，因此輸出結果每一列會顯示 3 組 RTT（若發生封包遺失，則如第 1 章範例以星號 `*` 標示）。


2. **中繼路由器回報（`type 11, code 0`）**：當第 $n$ 個資料報抵達第 $n$ 台路由器時，其 TTL 剛好遞減為 `0`。依 IP 協定規範，路由器**必須丟棄**該資料報，並通常會向來源端發送一則 ICMP 警告訊息（**`type 11, code 0`**，TTL expired），內含該路由器的名稱與 IP 位址；來源端收到後即可記錄該跳路由器的身分與 RTT。
3. **終點停止條件（`type 3, code 3`）**：由於 TTL 持續遞增，最終會有探測資料報順利抵達目的主機。因為該資料報攜帶一個不存在對應監聽程式的 UDP 埠號，目的主機會回送一則 ICMP **`port unreachable`** 訊息（**`type 3, code 3`**）。來源端一收到此訊息，便得知已抵達終點並停止繼續送出探測封包。
4. **作業系統權限需求**：`Traceroute` 用戶端程式必須能指示作業系統**產生指定 TTL 值的 UDP 資料報**，且能**在 ICMP 訊息抵達時接收作業系統通知**。

---

下圖呈現 `Traceroute` 隨 TTL 遞增逐跳探測的幾何過程。觀察重點為右側紅色叉號 `×`（代表 TTL 歸零並丟棄封包）與折返 `Client` 的線段位置：`Time To Live (TTL) = 1` 止於第 1 台 `Router`、`TTL = 2` 止於第 2 台、`TTL = 3` 止於第 3 台（實務上這三跳通常皆回傳 ICMP `type 11, code 0`）；直到 `TTL = 4` 封包抵達 `Destination Host` 並觸發 `type 3, code 3`（port unreachable）回應後，探測流程即告終止。

![Traceroute 隨 TTL 遞增探測流程](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTYDtJbBgax4fayMkXAawiVArCBut-9jet_c6F9eclTkZNNSOk4-nfT8rBS&s=10) 料來源：团子云技术- Steins;Lab

此處圖中僅示意單輪探測（每個 TTL 一條路徑）；如前所述，標準 `Traceroute` 實作會對每個 TTL 送出 3 個探測封包以取樣 RTT 波動。

### ICMP 訊息分類階層與跨協定對照（Key Findings & Message Hierarchy）

#### ICMP 訊息類型對照表

下表依據 **Kurose & Ross 官方第 5 章講義** 整理的常見 ICMP `Type`／`Code` 訊息清單：

| Type | Code | Description（描述） | 用途與原文重點關聯 |
| --- | --- | --- | --- |
| **`0`** | **`0`** | `echo reply (ping)` | 資訊回應：目標主機回應 `ping` 查詢（原文正文提及） |
| **`3`** | **`0`** | `dest. network unreachable` | 錯誤回報：目的網路無法到達（原文開頭範例提及） |
| **`3`** | **`1`** | `dest. host unreachable` | 錯誤回報：目的主機無法到達 |
| **`3`** | **`2`** | `dest. protocol unreachable` | 錯誤回報：目的上層協定無法到達 |
| **`3`** | **`3`** | `dest. port unreachable` | 錯誤回報：目的連接埠無法到達（**`Traceroute` 停止條件**，原文提及） |
| **`3`** | **`6`** | `dest. network unknown` | 錯誤回報：目的網路未知 |
| **`3`** | **`7`** | `dest. host unknown` | 錯誤回報：目的主機未知 |
| **`4`** | **`0`** | `source quench`（congestion control - not used） | 擁塞控制提示（現已棄用／不再使用，對應 RFC 6633 廢止） |
| **`8`** | **`0`** | `echo request (ping)` | 資訊查詢：`ping` 主動發出的探測請求（原文正文提及） |
| **`9`** | **`0`** | `route advertisement`（部分版本作 router advertisement） | 資訊公告：路由器通告 |
| **`10`** | **`0`** | `router discovery`（router solicitation） | 資訊查詢：路由器探索請求 |
| **`11`** | **`0`** | `TTL expired` | 錯誤／警告回報：TTL 歸零逾時（**`Traceroute` 識別沿途路由器依據**，原文提及） |
| **`12`** | **`0`** | `bad IP header` | 錯誤回報：IP 標頭參數錯誤（Parameter Problem） |

> **註**：上表中 **`0/0`、`3/0`、`3/3`、`8/0`、`11/0`** 均直接明載於第 5.6 節正文中；其餘條目（`3/1`、`3/2`、`3/6`、`3/7`、`4/0`、`9/0`、`10/0`、`12/0`）係對應 Kurose & Ross 官方第 5 章投影片同一張表格還原。

#### 跨章節對照：收到「無對應 Socket」封包時的行為差異

整理第 3 章（傳輸層）與此內容，有助於區分 TCP 與 UDP 在目的連接埠不存在時的處理機制：

| 抵達封包類型 | 接收端反應協定與訊息 | 說明 |
| --- | --- | --- |
| **TCP segment**（無匹配 socket，如對未開 Web 服務的 Port 80 送 SYN） | **TCP `RST` flag = 1**（reset segment） | 通知來源端「無此 socket，請勿重送」 |
| **UDP datagram**（目的 port 無對應監聽 socket） | **ICMP `type 3, code 3`**（port unreachable） | 亦即 `Traceroute` 判定已到達目標主機的依據 |

---

### IPv6 演進、維運與資安實務意涵（Implications & Limitations）

* **ICMPv6 演進（`RFC 4443`）**：針對 IPv6 制定了新版本的 ICMP（**ICMPv6**），除了重新組織原有的 `type` 與 `code` 定義之外，亦配合 IPv6 新特性增訂了專屬訊息類型與代碼，原文舉出兩項代表範例：
1. **`"Packet Too Big"`** 類型（因應 IPv6 路由器不再中途執行封包分片，須通知來源端縮小封包或調整 MTU）。
2. **`"unrecognized IPv6 options"`** 錯誤代碼。


* **維運監控整合**：下節提及，**`RFC 4293`** 定義了管理 IP 及其相伴 ICMP 的 MIB 模組（例如唯讀計數器 `ipSystemStatsInDelivers` 即涵蓋成功交付給包括 ICMP 在內之上層協定的 IP 資料報總數）。
* **邊界限制、資安考量與權衡取捨（Trade-offs）**：
    * **可能被濫用與阻擋（防火牆脈絡）**：ICMP 既提供診斷便利，也常成攻擊或偵察管道。例如防火牆常會「**丟棄指向廣播位址的 ICMP ping**」以防範 **Smurf DoS 攻擊**，或是「**丟棄往外送出的 ICMP TTL expired**」以防止外部網路對內部拓撲執行 `Traceroute`。因此實務上路由器與主機**不一定總是回傳** ICMP 錯誤／逾時訊息。
    * **教材範圍邊界**：本節著重核心概念與診斷工具原理，未展開 ICMP 標頭的位元層級格式（如 Checksum 計算、Identifier／Sequence number 詳細欄位）；如需觀察真實封包細節，教材建議配合第 385 頁的 **`Wireshark Lab: ICMP`** 進行抓包分析。

## Network Management and SNMP, NETCONF/YANG

### 背景與網路管理定義（Background & Objective）

* **核心挑戰與情境**：當單一組織將數百至數千台路由器、交換器、主機與軟硬體協定整合為一張網路時，如何維持網路穩定「正常運作（up and running）」是一大工程挑戰。雖然第 5.5 節介紹的 SDN 控制器有助於集中控管，但網路管理的需求早在 SDN 出現前即已存在。
* **網路管理的經典定義（`[Saydam 1996]`）**：
> 網路管理涵蓋硬體、軟體與人員元素的部署、整合與協調，用以**監控（monitor）、測試（test）、輪詢（poll）、組態設定（configure）、分析（analyze）、評估（evaluate）與控制（control）**網路及設備資源，以便以**合理成本**滿足即時性、運作效能與服務品質（QoS）需求。


* **本節範圍邊界**：教材刻意將焦點限縮於管理所需的**架構、協定與資料**，而不展開管理者的決策分析流程（例如故障定位、異常偵測，或為滿足 SLA 而進行的網路設計／工程）。

### 網路管理框架與協定架構（Methodology / Architecture）

本節屬管理框架與協定規格設計（無受控實驗樣本）。

#### 2.1 網路管理五大元件與資料分類

| 元件名稱 | 角色定位與核心職責 | 原文範例／關鍵細節 |
| --- | --- | --- |
| **Managing server**（管理伺服器） | 運作於 **NOC**（網路營運中心）集中式管理站上的應用程式（通常有**人類管理者**參與決策），主導資料收集、處理、分析與指令派發；實務上可有多台 | 自身亦保存各設備資料副本與**全網性資料**（如網路拓撲） |
| **Managed device**（被管理設備） | 位於受管網路中的軟硬體設備，具備可管理元件與組態參數 | 主機、路由器、交換器、中間盒、數據機、溫度計等 |
| **Data**（資料／狀態 *state*） | 設備所屬的狀態資訊，細分為下列三類 | 詳見下方「三種資料類型」 |
| **Network management agent**（管理代理程式） | 執行於**被管理設備內部**的軟體行程，受管理伺服器指揮並執行本地端動作 | 概念上類似第 5.2 節（`Figure 5.2`）的路由代理程式 |
| **Network management protocol**（管理協定） | 運作於管理伺服器與被管理設備間，讓伺服器透過代理查詢／操作設備，並讓代理回報異常事件 | **細微但關鍵的區辨**：管理協定本身「**並不管理**」網路，而是提供管理者執行管理動作的通訊管道 |

* **三種設備資料（Data / State）**：
    1. **組態資料（Configuration data）**：由管理者明確設定的參數（如介面 IP 位址、介面速率）。
    2. **運作資料（Operational data）**：設備運行期間自行獲得的資訊（如 OSPF 鄰近路由器清單）。
    3. **設備統計資料（Device statistics）**：隨設備運作動態更新的狀態指標與計數（如介面丟包數、散熱風扇轉速）。



下圖對應管理階層架構（非課本 `Figure 5.20` 掃描原圖）。觀察重點為最上層 **`SNMP MANAGER (NMS)`**（內含 `TRAP / INFORM LISTENER` 與 `MANAGEMENT DEFINITIONS`），經由中間層 **`MANAGED DEVICE`**（含 `Server`、`Router`、`Switch`、`Desktop`），對應到最下層每台設備內建的 **`SNMP AGENT`**（含 `Management Definitions` 與 `Management Database`）。

![管理站、受管設備與代理架構示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQX9D41eBqSAr5kiTtU3vm54t-aLsm46PkB-63pOglH8wgJ5l-gE1T4UQLl&s=10) 資料來源：Medium

#### 實務三大管理途徑演進

| 管理途徑 | 運作方式與適用範圍 | 優勢與限制 |
| --- | --- | --- |
| **CLI**（命令列介面） | 透過主控台或 Telnet／SSH 直接輸入指令（可搭配腳本）；家用設備則常透過 HTTP 選單設定 | 高度依賴廠商與設備語法、晦澀且**容易人為出錯**，難以自動化並擴展至大型網路 |
| **SNMP / MIB**（1980 年代末起） | 以 SNMP 查詢／設定設備 **MIB** 物件；部分 MIB 為跨廠商抽象標準（如丟包數），部分為廠商專屬 | 適合**監控運作狀態與統計資料**；但 2002 年 IAB 研討會（**`RFC 3535`**）指出其在**大規模設備組態設定**上存在明顯不足，實務常淪為「SNMP 監控＋CLI 設定」 |
| **NETCONF / YANG**（現代標準） | **YANG**（`RFC 6020`）定義資料模型；**NETCONF**（`RFC 6241`）負責傳輸對應操作與資料 | 採更抽象的**全網整體視角**，強調組態正確性驗證與**跨多台設備的原子性交易（atomic operations）** |


#### SNMPv3 與 MIB／SMI 架構

* **協定定位與雙通訊模式**：**SNMPv3**（**`RFC 3410`**）屬於**應用層協定**，運作模式有二：
    1. **請求—回應模式（Request-Response）**：管理伺服器主動發送請求，查詢（retrieve）或修改（set）設備的 MIB 物件值，代理程式執行後回傳結果。
    2. **非同步陷阱通知（Trap）**：代理程式在未收到請求的情況下，主動發送 `trap` 訊息通知管理伺服器發生異常狀況（例如介面啟閉）。


* **MIB（Management Information Base）與 SMI（Structure of Management Information）**：
    * **SMI**（`RFC 2578`、`RFC 2579`、`RFC 2580`）：用來正式描述 MIB 物件的資料定義語言，確保語法與語意無歧義（教材幽默註記其名稱完全看不出功能）。
    * **MIB 模組數量與標準**：相關物件彙整為 MIB 模組；截至 2024 年底，已有**超過 400 份 MIB 相關 RFC** 及更多廠商私有 MIB。代表性標準模組包括 **`RFC 4293`**（IP 與 ICMP）、**`RFC 4022`**（TCP）及 **`RFC 4113`**（UDP）。
    * **原文 MIB 物件定義範例**（取自 `RFC 4293`，32 位元唯讀計數器，記錄成功交付上層協定［含 ICMP］的 IP 資料報總數）：



```text
ipSystemStatsInDelivers OBJECT-TYPE
  SYNTAX      Counter32
  MAX-ACCESS  read-only
  STATUS      current
  DESCRIPTION
    "The total number of datagrams successfully delivered
     to IP user-protocols (including ICMP)."

```

* **傳輸層選擇與可靠性（`RFC 3417`）**：雖然 SNMP PDU 可承載於多種傳輸協定，但 `RFC 3417` 明確將不可靠的 **UDP** 列為首選傳輸映射（preferred transport mapping）。因此請求與回應**不保證送達**；標準僅要求管理伺服器在重傳頻率與持續時間上須「負責任地行事（*act responsibly*）」。
* **版本演進與安全教訓**：SNMPv3 被設計者形容為「**加上安全性與管理能力的 SNMPv2**」。由於早期版本缺乏足夠安全防護，實務上 SNMP 多半只用於**監控**而極少用於**控制**（例如 SNMPv1 中 `SetRequest` 鮮少使用）——再次印證「安全機制事後才補掛」的歷史痛點。

---

#### 2.4 NETCONF／YANG 架構與會話流程

* **三大核心能力**：(i) 擷取、設定與修改組態資料；(ii) 查詢運作資料與統計資訊；(iii) 訂閱受管設備產生的事件通知。
* **編碼與安全傳輸**：組態內容與遠端程序呼叫（**RPC**）訊息皆採用結構化 **XML** 編碼，並透過**安全且連線導向的會話**（如 **TLS over TCP**）傳送。
* **⚠️ 重要術語反轉提醒**：在 NETCONF 的官方語彙中，因為是由**管理伺服器**主動發起連線，因此管理伺服器反被稱為 **`client`**，而**被管理設備**則被稱為 **`server`**（課本為與 `Figure 5.20` 保持一致，正文仍沿用 *managing server / managed device*）。


下圖取自 [RFC 6241](https://www.rfc-editor.org/info/rfc6241/) 的 `Figure 1: NETCONF Protocol Layers`**，清楚呈現 NETCONF 四層協定堆疊。觀察重點為由下而上的垂直分層與右側並行的非同步路徑：第 `(1)` 層 **`Secure Transport`**（`SSH`、`TLS`、`BEEP/TLS`、`SOAP/HTTP/TLS` 等）承載第 `(2)` 層 **`Messages`**（左支為雙向 `<rpc>, <rpc-reply>`、右支為事件 `<notification>`）；第 `(3)` 層 **`Operations`**（如 `<edit-config>`）；最上層第 `(4)` 層 **`Content`** 則對應 `Configuration data` 與 `Notification data`。