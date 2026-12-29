# The Link Layer and LANs

## Introduction to the Link Layer

### 背景與核心定義（Background & Objective）

* **章節承接與核心提問**：前兩章（第 4、5 章）說明了網路層如何在任意兩台主機之間提供端對端通訊；沿著協定堆疊再往下一層進入鏈路層（link layer，Layer 2）後，核心問題轉變為：「**資料報（datagram）究竟如何跨過端對端路徑上的每一條『個別鏈路』？**」包括訊框如何封裝、同一路徑是否會使用不同鏈路層協定、廣播鏈路衝突如何解決，以及鏈路層如何實作。
* **必背三大基礎術語**：
    * **節點（node）**：任何執行鏈路層（Layer 2）協定的設備，包括**主機（hosts）、路由器（routers）、交換器（switches）與 WiFi 存取點（WiFi access points）**。
    * **鏈路（link）**：通訊路徑上連接相鄰節點的通訊通道（可為有線或無線）。
    * **訊框（frame）**：鏈路層的封包單位；傳送端節點在把資料報送上某條鏈路之前，會將網路層資料報封裝進一個鏈路層訊框中。


* **基本任務與差異化特性**：任何鏈路層的基本任務都是「透過**單一通訊鏈路**，將資料報自一個節點搬移至相鄰的下一個節點」。同一筆資料報在端對端傳輸過程中，**不同的鏈路路段可能由不同的鏈路層協定處理**（例如某一段走 WiFi、下一段走 Ethernet），因此網路層從各鏈路層協定獲得的服務品質與功能也可能各不相同。

### 鏈路層運作模型與實作架構（Methodology / Implementation Architecture）

#### 六段鏈路跳點與交通類比

在企業網路中，一筆資料報由無線主機送往伺服器，必須依序跨過 **6 條鏈路**（6 link-layer hops）：

    1. 無線主機 ↔ WiFi 存取點（**WiFi** 鏈路）
    2. WiFi 存取點 ↔ 鏈路層交換器（**Ethernet** 鏈路）
    3. 鏈路層交換器 ↔ 路由器（鏈路）
    4. 路由器 ↔ 路由器（跨路由器鏈路）
    5. 路由器 ↔ 鏈路層交換器（**Ethernet** 鏈路）
    6. 鏈路層交換器 ↔ 伺服器（**Ethernet** 鏈路）

下圖為 Kurose & Ross 原文圖。觀察重點位於**最下方大型企業網路雲朵內的 6 段藍色雙向箭頭**，由中間偏下的無線筆電出發，先斜向左上進入 WiFi 存取點（第 1 跳），再向左連至左側交換器（第 2 跳）、右上連至左側路由器（第 3 跳）、水平右行穿過兩台路由器之間（第 4 跳）、右下連至右側交換器（第 5 跳），最後抵達最右側伺服器（第 6 跳）；上半部則展示該企業網路與住家、行動網路及多層 ISP 構成的整體網際網路拓撲。

![Six linklayer hops between wireless host and server](images/6-1.png)

透過這 6 段獨立的藍色箭頭可以直觀看出：**資料報每前進一跳，都會由當前節點的鏈路層重新封裝、傳送至相鄰節點後再解封裝往上交給網路層**（交換器與 AP 僅處理到鏈路層，路由器則須交由網路層決定下一跳）。

* **經典「交通類比」（Transportation Analogy，6.1.1）**：想像一位旅行社專員替旅客規劃從紐澤西普林斯頓（Princeton, NJ）**前往**瑞士洛桑（Lausanne, Switzerland）的行程，依序搭乘三段不同交通工具（由不同公司營運，各自負責兩相鄰地點之間的直達移動）：
    * **普林斯頓 → JFK 機場**：禮車（limousine）
    * **JFK 機場 → 日內瓦機場**：飛機（plane）
    * **日內瓦機場 → 洛桑火車站**：火車（train）


| 交通類比概念 | 電腦網路對應概念 |
| --- | --- |
| **旅客（tourist）** | **資料報（datagram）** |
| **單一交通路段（transportation segment）** | **鏈路（link）** |
| **交通模式（limousine / plane / train）** | **鏈路層協定（link-layer protocol）** |
| **旅行社專員（travel agent）** | **路由協定（routing protocol）** |


#### 鏈路層實作位置：硬體與軟體的交會點

本小節回答「鏈路層到底實作在硬體還是軟體？」——答案是**兩者皆有，正是協定堆疊中「軟體與硬體交會的地方（where software meets hardware）」**。

* **硬體實作主體——網路介面卡／控制器（Network Adapter / NIC）**：
    * 乙太網路功能通常整合於主機板晶片組，或透過低成本獨立晶片實作。
    * 絕大多數鏈路層服務（包含 **framing、link access、error detection** 等）由稱作 **network adapter（亦稱 NIC, network interface controller）** 的晶片內控制器（controller）以硬體實作。
    * 原文第 9 版舉例：**Intel 800 系列介面卡**（`[Intel 2025]`，參考書目列為 `E810-2CQDA2`）實作 Ethernet 協定（註：原文正文誤指為 `Section 6.5`，對照目錄應為 **`6.4.2 Ethernet`**）；**Atheros Fastconnect 6800 子系統**（`[Qualcomm 2025]`）實作第 7 章介紹的 `802.11` 無線協定。

* **軟體實作部分——執行於主機 CPU**：
    * 負責較高層的鏈路層功能，例如**組裝鏈路層定址資訊**、**啟動控制器硬體**；在接收端則負責**回應控制器中斷（interrupts，如收到一或多個訊框）**、**處理錯誤條件**，並將資料報向上交付給網路層。


* **收發兩端資料流流程**：
    * **傳送端**：`controller` 自 `host memory` 取得由上層建立並存放的資料報 → 封裝進鏈路層訊框（填入各欄位與錯誤偵測位元）→ 依鏈路存取協定送出至實體通訊鏈路。
    * **接收端**：`controller` 收下完整訊框 → 若有錯誤偵測機制則由接收端控制器執行檢查 → 萃取出網路層資料報並觸發中斷通知 CPU 上的鏈路層軟體往上交付。



下圖為 Kurose & Ross 原文 **`Figure 6.2`**。觀察重點為右側 **`Host`** 方框內部與左側協定堆疊的對應投影：**上方軟體堆疊（`Application`、`Transport`、`Network`、`Link`）投影至 `CPU`**，而**下方硬體堆疊（`Link`、`Physical`）投影至 `Network adapter`**（包含 **`Controller`** 與 **`Physical transmission`**）；中間透過 **`Host bus (e.g., PCI)`** 串接 `CPU`、`Memory` 與網卡，而**藍色雙向箭頭**標示出資料報與控制訊號橫跨軟硬體邊界的完整通路。

![Network adapter: Its relationship to other host components and to protocol stack functionality](images/6-2.png)

特別留意圖中 **`Link` 層同時出現在上方（CPU 軟體）與下方（Network adapter 硬體）兩組投影之中**，這正是原文核心結論「鏈路層橫跨硬體與軟體交界」最精準的視覺詮釋。


### 核心服務體系與跨層對照（Key Findings & Service Hierarchy）

#### 鏈路層可提供的四大服務

不同鏈路層協定提供之服務差異甚大，原文列出以下四項主要可能服務：

| 服務項目 | 核心機制與功能 | 適用情境與實務差異 |
| --- | --- | --- |
| **1. 訊框化（Framing）** | 將每個網路層資料報封裝進包含 **data 欄位**與多個 **header 欄位**的訊框（frame）中 | 幾乎所有鏈路層協定皆提供；各協定有不同訊框格式 |
| **2. 鏈路存取（Link access）** | 由 **MAC（Medium Access Control）協定**規範訊框送上鏈路的規則 | **點對點鏈路**：規則極簡甚至無需協調（閒置即可送出）；**廣播鏈路**：須解決多節點共用的**多重存取問題（multiple access problem）** |
| **3. 可靠交付（Reliable delivery）** | 透過 **ACK 與重傳（retransmission）** 保證資料報無誤跨過**單一鏈路** | **高錯誤率鏈路**（如無線網路）常用，以便在本地端就地修正，避免耗費端對端重傳；**低錯誤率有線鏈路**（光纖、同軸、雙絞線銅線）常視為多餘開銷而不提供（如 Ethernet） |
| **4. 錯誤偵測與修正（Error detection & correction）** | 傳送端附加錯誤偵測位元，接收端以**硬體**檢查訊號衰減／電磁雜訊引起的位元翻轉（0↔1）；**修正**進一步定位錯誤位置並當場復原 | 比傳輸／網路層的 Internet checksum 更精密（如 CRC）；錯誤修正（即 6.2 節的 FEC）可免等待重傳 RTT |

#### 兩種基本鏈路通道類型

教材在鏈路層開頭與章末總結皆強調通道結構會直接決定協定複雜度：

* **廣播通道（Broadcast channels）**：多台主機共用同一條通訊通道，常見於**無線區域網路（WiFi）、衛星網路、混合光纖同軸電纜（HFC）存取網路**（如 DOCSIS）；必須仰賴 MAC 協定協調傳輸（可採集中控制器或節點自行協調）。
* **點對點鏈路（Point-to-point links）**：單一傳送端與單一接收端直連，常見於**兩台路由器間的長距離鏈路**或**辦公室電腦與鄰近乙太網路交換器之間**；協調簡單（例如用於撥接電話線至高速光纖點對點傳輸的 **PPP** 協定，完整說明收錄於教材網站補充資料）。

#### 跨層對照：鏈路層 vs. 網路層（IP）vs. 傳輸層（TCP）

| 服務維度 | 鏈路層（Layer 2） | 網路層（IP，Layer 3） | 傳輸層（TCP，Layer 4） |
| --- | --- | --- | --- |
| **作用範圍** | **單一跳點（adjacent node to adjacent node）** | 主機對主機（host-to-host） | 行程對行程／端對端（end-to-end） |
| **封裝（Framing）** | **有**（將 datagram 裝入 frame） | 有（將 segment 裝入 datagram） | 有（將 app message 切為／裝入 segment） |
| **鏈路存取（MAC）** | **視通道而定**（廣播通道必備） | 無對應機制 | 無對應機制 |
| **可靠交付（Reliable delivery）** | **選配**（WiFi 等高誤碼鏈路常用；Ethernet 無） | 無（best-effort 不可靠） | **有**（端對端 ACK 與重傳） |
| **錯誤偵測／修正** | **常見**（多為硬體實作，較精密；部分支援修正） | 僅 IPv4 header checksum（IPv6 已移除） | 有（TCP checksum，偵測而非修正） |

### 實務意涵、架構權衡與考前筆記速查（Implications & Study Notes）

* **工程設計權衡（Trade-offs）**：
    * **本地重傳 vs. 端對端重傳**：無線鏈路誤碼率高，若不在鏈路層就地重傳，單跳錯誤將迫使遠端 TCP 甚至應用層觸發漫長的端對端重傳；相反地，光纖／雙絞線有線鏈路位元錯誤率極低，強加鏈路層可靠交付只會徒增複雜度與延遲（例如 Ethernet 採無連線且不可靠設計，CRC 錯誤直接丟棄，換取簡單與低成本）。
    * **硬體速度 vs. 軟體彈性**：將 Framing、MAC 與錯誤檢查下沉至 NIC 控制器硬體執行，確保線速處理效率；將定址組裝、中斷處理與例外管理保留在 CPU 軟體中，兼顧協定堆疊整合彈性。
    * **廣義「鏈路」的延伸（章末預告）**：在 **VXLAN** 或 **MPLS** 等現代網路技術中，連接兩個節點的單一條邏輯「鏈路」，底層本身甚至可能是一個完整的複雜網路（如同傳統電話撥接鏈路背後是整個電信網路）。

## Error-Detection and Correction Techniques

### 背景、核心情境與偵測本質（Background & Objective）

* **章節承接與動機**：在前節中，相鄰節點間的鏈路層訊框在傳輸過程中，可能因訊號衰減（signal attenuation）與電磁雜訊（electromagnetic noise）而發生位元翻轉（`0 ↔ 1`）。雖然傳輸層（如 UDP／TCP）也有基礎檢查，但鏈路層通常在網卡硬體實作更精密的**位元層級錯誤偵測（error detection）**，部分機制更支援**錯誤修正（error correction）**，避免將損毀的資料報繼續往後轉送。
* **核心問題架構（Figure 6.3）**：

    * **傳送端**：將待保護資料 **$D$**（通常包含網路層資料報，以及鏈路層位址、序號與其他訊框標頭欄位）附加**錯誤偵測與修正位元（error-detection and -correction bits, $EDC$）**，一併封裝成訊框送入容易發生位元錯誤的鏈路。
    * **接收端**：收到可能已遭途中翻轉的 **$D'$** 與 **$EDC'$**，任務是在**僅持有 $D'$ 與 $EDC'$** 的情況下，判斷是否偵測出錯誤。

下圖為 Kurose & Ross 原文 **`Figure 6.3`**（取自早期版本線上原圖）。觀察重點為左側由 `datagram` 向下加上 `EDC`（資料段標記為 `d data bits`）並經由底部 **`bit-error prone link`** 傳輸後，於右側收到 `D'` 與 `EDC'`，再透過菱形判斷節點決定向上交付 `datagram`（`Y`）或標記 **`detected error`**（`N`）。

![Error-detection and -correction scenario](images/6-3.png) Figure 6.3

### 三大核心技術與演算機制（Methodology / Core Techniques）

依序介紹三類技術：用來建立核心直覺的**同位元檢查（Parity Checks）**、較常用於傳輸層的**檢查和（Checksumming Methods）**，以及廣泛應用於鏈路層網卡硬體的**循環冗餘檢查（CRC）**。

#### 同位元檢查與前向錯誤修正

* **一維單一位元同位元（Single-bit Parity）**：
    * 設待傳資料 $D$ 共有 $d$ 位元。在偶同位（even parity）機制中，傳送端附加 1 個同位元，使其值讓總共 $d+1$ 位元中 **`1` 的個數為偶數**（**奇同位 odd parity** 則使其為奇數）。
    * 接收端只需數算 $d+1$ 位元中 `1` 的個數；在偶同位下若為奇數，即可確定發生了**奇數個**位元錯誤。若發生**偶數個**位元錯誤，則會形成未偵測錯誤。


下圖展示將 `d data bits` 與獨立欄位 `parity bit` 並排存放的單一位元偶同位結構。

![One-bit even parity](images/6-4.png)

* **二維偶同位（Two-dimensional Parity）**：
    * 將 $D$ 的 $d$ 個位元排成 $i$ 列（rows）× $j$ 行（columns），分別對每一列與每一行計算偶同位（含右下角對同位位元本身計算的檢查位元），共產生 **$i + j + 1$** 個同位位元作為 $EDC$。
    * **偵測＋修正能力**：若資料（甚至同位位元本身）發生**單一位元錯誤**，該位元所屬的**列同位與行同位會同時出錯**，接收端可藉行列交叉座標精準定位並**反轉修正**；此外，也能偵測（但無法修正）封包中任意兩個位元的錯誤組合。


下圖觀察重點分為上下兩區：上方矩陣展示 `i` 列 × `j` 行資料 `d_{1,1}` 至 `d_{i,j}`，右側 **`Row parity`** 為 `d_{1,j+1}` 至 `d_{i,j+1}`、下方 **`Column parity`** 為 `d_{i+1,1}` 至 `d_{i+1,j}`，右下角為 `d_{i+1,j+1}`；下方左右對照展示無誤範例（`No errors`）與第 2 列第 2 行由 `1` 翻轉為 `0` 的**可修正單位元錯誤（`Correctable single-bit error`）**，兩條藍色 **`Parity error`** 箭頭交會處即精準鎖定損毀位元。

![Two dimensional even parity](images/6-5.png)

* **前向錯誤修正（FEC, Forward Error Correction）**：像二維同位這種「接收端同時具備**偵測與就地修正**能力」的技術統稱為 **FEC**（常見於音訊 CD，也可單獨使用或搭配第 3 章的鏈路層 ARQ）。核心價值在於減少重傳次數，且**免除等待 NAK 回報與重傳封包的往返傳播延遲（RTT）**，對**即時網路應用**（`[Rubenstein 1998]`）或**長傳播延遲鏈路**（如深空通訊）特別重要。

#### 檢查和法（Checksumming Methods）

* **基本原理與 Internet Checksum（`RFC 1071`）**：
    * 將資料 $D$ 的 $d$ 位元視為一連串 $k$-bit 整數並相加作為錯誤偵測位元。
    * **Internet checksum** 採用 **$k = 16$**：將資料視為 16-bit 整數序列相加（若發生溢位則回繞進位 wrap-around，詳見第 3.3.2 節），最後取該總和的一補數（1s complement）填入標頭。
    * **接收端驗證**：將收到的所有資料（**含 checksum 本身**）進行 1s complement 加總，檢查結果是否**全部為 `1`**（即 `1111111111111111`）。若有任何一個位元為 **`0`**，即判定發生錯誤。

* **各協定涵蓋範圍差異**：
    * **TCP 與 UDP**：對**全部欄位**（標頭＋資料）計算 Internet checksum。
    * **IP（IPv4）**：**僅對 IP 標頭**計算（因內層 TCP／UDP 已有各自 checksum）。
    * **其他協定（如 XTP，`[Strayer 1992]`）**：標頭計算一個 checksum，整個封包另外計算第二個 checksum。



#### 循環冗餘檢查 CRC／多項式碼

CRC（Cyclic Redundancy Check，又稱 **polynomial codes 多項式碼**）將位元串視為係數僅含 `0`、`1` 的多項式，是現代電腦網路（尤其是網卡硬體）最廣泛採用的錯誤偵測技術。

* **模二算術（Modulo-2 Arithmetic）規則**：
    * 加法**無進位**、減法**無借位**，因此**加法與減法完全等價，皆等於位元互斥或（bitwise `XOR`）**。
    * 原文範例：`1011 XOR 0101 = 1110`、`1001 XOR 1101 = 0100`；`1011 - 0101 = 1110`、`1001 - 1101 = 0100`。
    * 乘以 $2^k$ 即將位元串**左移 $k$ 位**（右補 $k$ 個 `0`）。


* **核心設計與公式推導**：

    ![CRC](images/6-6.png)

    1. 收發雙方事先約定一個 **$r+1$ 位元的生成元（generator）$G$**，且規定 $G$ 的**最高有效位元（最左邊位元）必須為 `1`**。
    2. 針對 $d$ 位元的資料 $D$，傳送端須選出 $r$ 個附加位元 **$R$** 接在 $D$ 之後，構成共 **$d+r$ 位元**的傳輸串列（代數表示為 $D \cdot 2^r \text{ XOR } R$），使其以模二除法除以 $G$ 時**剛好整除（餘數為 0）**。
    3. 推導求 $R$ 的公式：

        $$D \cdot 2^r \text{ XOR } R = nG \implies D \cdot 2^r = nG \text{ XOR } R \implies R = \text{remainder}\left[\frac{D \cdot 2^r}{G}\right]$$

    4. **接收端檢驗**：將收到的 $d+r$ 位元除以 $G$。**餘數非 0** 則確定發生錯誤；**餘數為 0** 則接受為正確。


下圖觀察重點為上下兩層對應：上方 **`bit pattern`** 顯示左側 `d bits` 的 **`D: data bits to be sent`** 與右側 `r bits` 的 **`R: CRC bits`** 串接；下方 **`mathematical formula`** 則以 **`D * 2^r XOR R`** 概括這組 $d+r$ 位元的代數表達式。

    ![CRC](images/6-6.png)

接下來透過課文實際數值範例，即可完整驗算 $R$ 如何藉由模二長除法求得。


* **教材數值演算範例**：
    
    ![A sample CRC calculation](images/6-7.png)

    * 給定 $D = \text{101110}$（$d=6$）、$G = \text{1001}$（$r=3$，即 $r+1=4$ 位元）。
    * 將 $D$ 左移 $r=3$ 位得 $D \cdot 2^3 = \text{101110000}$，除以 $G = \text{1001}$ 求餘數：
        * 商（quotient）$= \text{101011}$
        * 餘數（remainder）$R = \text{011}$
    * 最終送出的 **$d+r = 9$ 位元**為 **`101 110 011`**；驗證確實滿足 $D \cdot 2^r \text{ XOR } R = \text{101011} \cdot G$（無餘數）。

下圖觀察重點在於右側長除法的每一步皆使用**無借位 `XOR` 運算**：最左側除數 `G = 1001`、被除數為右補三個 `0` 後的 `101110000`（標示 `D`），頂端求得商 `101011`，最底部保留 3 位元餘數 **`R = 011`**；左側紅框則重申核心公式 $R = \text{remainder}\left[\frac{D \cdot 2^r}{G}\right]$。

![CRC 模二長除法範例](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRSaqPQh2iNAY-XetWF1x-XDlgNVlY4WkAHQbUlBx35avZx0XvZqyL6PmTA&s=10) 資料來源：www.cs.umd.edu

提醒：做長除法時若當前首位為 `0`（例如第二步 `101` 與第四步 `110`），商數寫 `0` 並與 `000`（實務上即 `0000` 忽略前導零）做 XOR 後再拉下下一位元。


### 偵錯效能、國際標準與三大技術對照（Key Findings & Comparison）

#### 突發錯誤偵測力與 CRC 國際標準

* **單一位元同位元的致命弱點**：實測顯示傳輸錯誤並非彼此獨立，而是常成群出現，稱為**突發錯誤（burst errors）**。在突發錯誤條件下，單一位元同位檢查的**未偵測錯誤機率可逼近 50%**（`[Spragins 1991]`），因此無法單獨用於實務鏈路。
* **CRC 國際標準與偵錯保證**：
    * 國際已定義 **8-、12-、16- 與 32-bit** 生成元 $G$。
    * 廣泛用於多項 **IEEE 鏈路層協定**（如 6.4.2 節 Ethernet 訊框的 4-byte CRC 欄位）的 **CRC-32**（$r = 32$，共 33 位元）生成元為：

        $$G_{\text{CRC-32}} = \text{100000100110000010001110110110111}$$

    * 每套標準 CRC 皆具備下列偵測能力：
        1. **可偵測所有長度少於 $r+1$ 位元的突發錯誤**（意即長度為 **$r$ 位元以內**的連續位元錯誤皆保證可偵測）。
        2. 在適當假設下，對**長度大於 $r+1$ 位元**的突發錯誤，偵測機率為 **$1 - 0.5^r$**。
        3. 可偵測**任意奇數個**位元錯誤。

#### 三大錯誤偵測／修正技術比較總表

| 技術類型 | 冗餘開銷（$EDC$） | 演算與實作定位 | 錯誤偵測能力 | 錯誤修正能力 | 典型應用層級 |
| --- | --- | --- | --- | --- | --- |
| **一維偶同位／奇同位** | **1 位元** | 計算 `1` 的個數（概念教學用） | 奇數個錯誤；偶數個漏偵；突發錯誤漏偵率可逼近 **50%** | 無 | 基礎概念說明 |
| **二維偶同位** | **$i + j + 1$ 位元**（$i \times j$ 矩陣） | 行列同位檢查（具 FEC 精神） | 所有**單位元**與**雙位元**錯誤（含同位位元自身單錯） | 可修正任意**單位元**錯誤 | 概念展示 FEC |
| **Checksumming（Internet Checksum）** | 固定 **16 位元**（$k=16$） | 1s complement 加總（`RFC 1071`）；軟體實作較快 | 簡易偵錯；不具密碼學防偽能力 | 無 | **傳輸／網路層**（TCP、UDP、IPv4 標頭） |
| **CRC（多項式碼）** | **$r$ 位元**（如 CRC-32 為 32 位元） | 模二除法／`XOR`；多以**網卡硬體**實作 | 少於 $r+1$ 位元突發錯必偵；大於 $r+1$ 位元偵測率 $1 - 0.5^r$；任意奇數錯必偵 | 無（僅偵測，錯誤時丟棄或觸發 ARQ） | **鏈路層**（Ethernet、WiFi 等 IEEE 協定） |


### 實務意涵、設計權衡與考前筆記速查（Implications & Study Notes）

* **開銷與可靠度的權衡取捨（Trade-offs）**：
    * 越精密、未偵測錯誤機率越低的機制（如 CRC-32 或 FEC 編碼），所需**運算量與傳輸附加位元（overhead）越大**。
    * 實務上之所以採「**鏈路層用硬體 CRC、傳輸層用軟體 Checksum**」的分工，是因為傳輸層多以軟體運作在主機 CPU 上，16-bit 加法（`RFC 1071`）實作簡單且輕量；而鏈路層位於 NIC 硬體控制器，適合高速計算抗突發錯誤能力極強的 CRC。


* **跨章節資安邊界**：
    * 檢查和（Checksum）與 CRC 的目標是抵抗**隨機雜訊／硬體干擾**，**並不具備密碼學防竄改能力**（原文第 8 章舉例指出兩段不同訊息 `"IOU100.99BOB"` 與 `"IOU900.19BOB"` 可算出完全相同的簡易 4-byte checksum）。資訊安全情境必須改採密碼學雜湊函數或 MAC。


* **教材範圍邊界**：
    * 本節著重直覺理解與代表演算（未深入展開多項式抽象代數與更高階的 FEC 編碼理論，延伸閱讀參考書目列有 `[Williams 1993]` 與 `[Schwartz 1980]`）。

## Multiple Access Links and Protocols

### 背景與多重存取核心問題（Background & Objective）

* **兩種鏈路類型**：
    1. **點對點鏈路（Point-to-point links）**：單一傳送端與單一接收端直連（代表協定如 **PPP**、**HDLC**），存取協調簡單。
    2. **廣播鏈路（Broadcast links）**：多個傳送與接收節點**共用同一條廣播通道**（如無線區域網路 WiFi、有線區域網路 Ethernet、衛星網路、HFC 有線電視網路；區域網路 LAN 通常集中於單棟建築或校園內）。任一節點送出訊框時，其他節點都會收到副本。


* **核心問題與人類類比**：不同於傳統電視的「單向廣播」，網路節點皆可**收發**，因此如同**雞尾酒派對（cocktail party）**或**教室**，必須靠多重存取協定（Multiple Access Protocol）決定「誰可以講話、何時講話」，避免多節點同時發送造成訊號碰撞（collision）。若無任何存取控制且碰撞後立刻重送，通道效率將趨近於 **0**。

    ![Various multiple access channels](images/6-8.png)

* **理想多重存取協定之四大目標（設廣播通道速率為 $R\ \text{bps}$）**：
    1. **單一節點運作**：僅有 1 個節點有資料要送時，吞吐量可達全速 **$R\ \text{bps}$**。
    2. **多節點公平共享**：有 $M$ 個節點同時有資料要送時，每個節點平均吞吐量可達 **$R/M\ \text{bps}$**。
    3. **分散式（Decentralized）**：沒有會成為單點故障（single point of failure）的中央控制節點。
    4. **簡單（Simple）**：實作成本低廉。


### 三大類多重存取協定架構與運作機制（Methodology / Protocol Taxonomy）

內容將過去 50 餘年發表的數十種多重存取協定歸納為三大類：**通道分割（Channel Partitioning）**、**隨機存取（Random Access）**與**輪流存取（Taking-Turns）**。

#### 通道分割協定

> **術語提醒**：為避免混淆 TDM 的「時間訊框（time frame）」與鏈路層的「訊框（frame）」，本小節中暫以 **packet** 稱呼鏈路層傳輸單元。

* **TDM（Time-Division Multiplexing，分時多工）**：將時間切為固定長度的 time frame，再細分為 $N$ 個 **time slots**，依序固定分配給 $N$ 個節點（每個 slot 通常足以送出一個封包）。
* *優點*：完全消除碰撞、絕對公平（每節點享有專屬速率 $R/N\ \text{bps}$）。
* *缺點*：即使**只有 1 個節點**有資料，其平均速率仍被鎖死在 **$R/N\ \text{bps}$**，且每次必須等到自己的 slot 才能傳送（其餘未使用的 slot 全部閒置）。

![A four-node TDM and FDM example](images/6-9.png)

下圖為 Kurose & Ross 官方講義 **`Channel partitioning MAC protocols: TDMA`** 原圖（對照上圖 的 4 節點範例，此處以 **6 站點 LAN** 展示相同原理）。觀察重點為連續兩組 `6-slot frame` 中，**只有站點 `1`、`3`、`4` 有封包**（依序佔用藍、紅、綠時槽），而 **`2`、`5`、`6` 三個時槽完全空置浪費**。

![TDMA 分時多工與時槽閒置示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTA98IAGq-UydwaIOB3BhGvB8dNO4P5S-1yDPS03Nzgz1q3oSHI4lMN1BC_&s=10) 資料來源：Slideshare

這張圖直觀點出 TDM 在「流量突發且只有少數節點活躍」的環境下，頻寬利用率會大幅下降。

* **FDM（Frequency-Division Multiplexing，分頻多工）**：將總速率 $R\ \text{bps}$ 的通道切分為 $N$ 個頻帶（各佔 $R/N$ 頻寬），固定指派給各節點。優缺點與 TDM 完全相同（無碰撞且公平，但單一活躍節點仍受限於 $R/N$）。TDM 與 FDM 廣泛用於行動網路、WiFi、藍牙、衛星與有線電視存取網路。

下圖為 Kurose & Ross 官方講義 **`Channel partitioning MAC protocols: FDMA`** 原圖。觀察重點為左側共享電纜經頻帶切割後對應到右側 **`frequency bands`（縱軸）vs. `time`（橫軸）** 二維圖表：當 6 站點中**只有站點 `1`、`3`、`4` 有資料**時，僅對應的藍、紅、綠三條橫向頻帶有訊號，而 **`2`、`5`、`6` 頻帶在整段時間內完全閒置**。

![FDMA 分頻多工與頻帶閒置示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSkVnc0PqB9ab6s3irKr6HWuWJqpndo-4X7i0L5ljLoHHKR9ZxF19Cmpu6x&s=10) 資料來源：SlideServe

與上方 TDMA 原圖對照，兩者分別是在「**時間軸**」與「**頻率軸**」做靜態切割，因此都會面臨「閒置資源無法動態挪給活躍節點」的結構性限制。

* **CDMA（Code Division Multiple Access，分碼多工）**：賦予每個節點一組**唯一的編碼（code）**來對資料位元編碼；只要編碼挑選得當且接收端知道傳送端編碼，多個節點便能**同時傳輸**而不互相干擾。CDMA 是 **3G 行動網路**的關鍵基礎（在 4G 與 5G 中已被其他技術取代；細節見早期版本第 7 章）。

#### 隨機存取協定

核心設計：**傳送節點永遠以通道全速 $R\ \text{bps}$ 發送**；一旦發生碰撞，各涉事節點會選擇獨立的隨機延遲時間（random delay）再行重傳，藉此讓某個節點先一步成功搶佔通道。

##### (A) Slotted ALOHA

![Nodes 1, 2, and 3 collide in the first slot. Node 2 finally succeeds in the fourth slot, node 1 in the eighth slot, and node 3 in the ninth slot](images/6-10.png)

* **五項前提假設**：
    1. 所有訊框長度固定皆為 **$L$ 位元**。
    2. 時間切分為大小 **$L/R$ 秒**的時槽（slot，剛好等於傳送 1 個訊框的時間）。
    3. 節點只能於**時槽開頭**開始傳送。
    4. 所有節點已完成**時間同步（synchronized）**。
    5. 若同一時槽有 2 個以上訊框碰撞，**所有節點皆可在該時槽結束前偵測到碰撞**。


* **節點運作規則**（設定重傳機率 $p \in [0,1]$）：
    * 有新訊框 → 等到下個 slot 開頭直接送出完整訊框。
    * 無碰撞 → 傳送成功，可準備下一訊框。
    * 發生碰撞 → 在每個後續 slot 以**機率 $p$ 重傳**（如同擲不公平硬幣，反面機率 $1-p$ 跳過該 slot 等下次再擲），直到成功為止。


下圖為 Kurose & Ross **`Figure 6.10`** 原圖（摘自中文投影片）。觀察重點為橫軸第 1 至第 9 個 slot 下方的標記：**`C`（Collision 碰撞）**、**`E`（Empty 空置）** 與 **`S`（Success 成功）**——在第 1 個 slot 時 `node 1`、`2`、`3` 同時送出引發 **`C`**；第 4 個 slot 由 **`node 2`** 率先成功（`S`）；第 8 個 slot 由 **`node 1`** 成功（`S`）；第 9 個 slot 由 **`node 3`** 成功（`S`）。

![Slotted ALOHA 運作示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSZ5-r7HQm92O-cn1p8kbQin_ktpEh2k2-1FPAbwawJK3ZjgCrfyu3O_qrt&s=10) 資料來源：Slideshare

從圖中「有效 slot 僅佔 3/9、空置 3/9、碰撞 3/9」的現象，正好能理解為何課文強調效率受限於「碰撞浪費」與「全員忍住不送造成的空置」兩項損耗。

---

* **Slotted ALOHA 最大效率推導**：設共有 $N$ 個活躍節點，每節點於每個 slot 皆以機率 $p$ 嘗試傳送。某一個 slot 恰好只有 1 個節點成功的機率（即效率）為：

$$\text{Efficiency}(N, p) = Np(1-p)^{N-1}$$



對 $p$ 求最佳值 $p^*$ 後取 $N \to \infty$ 極限，最大效率為：

$$\max \text{Efficiency}_{\text{Slotted ALOHA}} = \frac{1}{e} \approx 0.37$$

也就是說，大量節點同時飽和傳送時，**最高僅有 37% 的 slot 做有用功**（另有約 **37% 空置**、**26% 碰撞**）。例如一條 100 Mbps 的 Slotted ALOHA 系統，長期總有效吞吐量仍**低於 37 Mbps**。

##### (B) Pure ALOHA

![Interfering transmissions in pure ALOHA](images/6-11.png)

由 Norman Abramson 於 1970 年提出（最初的 ALOHAnet 無線封包網路，後來直接啟發了 Bob Metcalfe 設計乙太網路的 CSMA/CD）。

* **無須時槽同步、完全分散式**：新訊框抵達時**立刻**送出完整訊框。若發生碰撞，待該訊框送完後，立刻以機率 $p$ 重傳，或等待 **1 個訊框傳輸時間**（之後再以機率 $p$ 傳送、或以機率 $1-p$ 再等 1 個訊框時間）。
* **碰撞脆弱期（Vulnerable period）與最大效率**：以訊框傳輸時間為單位時間 `1`，設節點 $i$ 於 $t_0$ 開始傳送，欲避免碰撞，其他節點不能在 **$[t_0 - 1,\ t_0]$**（會撞到前端）也不能在 **$[t_0,\ t_0 + 1]$**（會撞到後端）開始傳輸。故成功機率變為 $p(1-p)^{2(N-1)}$，取極限得最大效率：

$$\max \text{Efficiency}_{\text{Pure ALOHA}} = \frac{1}{2e} \approx 0.18$$

    **恰好只有 Slotted ALOHA 的一半**——這正是省去時槽同步所付出的代價。

下圖為 Kurose & Ross 官方講義 **`Pure (unslotted) ALOHA`** 原圖（對應課本 `Figure 6.11`）。觀察重點為時間軸上 `t0-1`、`t0`、`t0+1` 區間：中間黃色 **`node i frame`** 若要成功，左側綠色訊框（起點落在 $[t_0-1, t_0]$，`will overlap with start of i's frame`）與右側紫色訊框（起點落在 $[t_0, t_0+1]$，`will overlap with end of i's frame`）皆不能發生。

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSItKxNvLtps8x96KdXVhT2p2WOUigwIzOGzzHJZMur9KMvbSDf8x40jmdf&s=10)

圖中脆弱區間總長度為 **2 個訊框時間**（相較於 Slotted ALOHA 的 1 個時槽），直觀解釋了為何最大吞吐率直接折半為 $1/(2e)$。


##### (C) CSMA 與 CSMA/CD（載波感測多重存取／碰撞偵測）

在 ALOHA 中，節點不顧他人是否正在說話就逕自發送（如同雞尾酒派對上粗魯插嘴的人）。**CSMA** 與 **CSMA/CD** 引入兩條禮貌對話規則：

1. **先聽後說（Listen before speaking / Carrier sensing）**：傳送前先偵測通道；若有人正在傳送，等待通道閒置後才開始。
2. **聽到別人插話就停下（Collision detection）**：傳送過程中持續監聽通道；若偵測到他人干擾訊號，立刻**中止傳送**，避免浪費通道送完已損毀的封包。

* **為何「先聽後說」仍會發生碰撞？** 根本原因在於**傳播延遲（propagation delay）**。


下圖為 Kurose & Ross 官方講義 **`CSMA collisions`** 時空圖。觀察重點為橫軸 **`space`（沿線性匯流排排列的 `A`、`B`、`C`、`D` 四個節點）** 與向下遞增的縱軸 **`time`**：節點 `B` 於 **`t0`** 開始傳送黃色訊框，但因傳播延遲尚未抵達 `D`，`D` 在 **`t1`** 誤以為通道閒置而送出紅色訊框；兩者於中間棋盤紋區域相撞，且因**未做碰撞偵測**，`B` 與 `D` 仍將整份無用封包全部送完。

![CSMA 傳播延遲碰撞](images/6-12.png) 資料來源：www.cs.umd.edu

接著比較加上「碰撞偵測」後的差異。


下圖為 Kurose & Ross 官方講義 **`CSMA/CD collision detection`** 時空圖。觀察重點與上圖完全相同的 `A`、`B`、`C`、`D` 與 `t0`、`t1` 情境，但多了兩條指向黃紅交界處的箭頭 **`collision detect/abort time`**：一旦 `D` 與 `B` 各自在傳送途中偵測到對方干擾能量，便立刻中止傳送（abort），大幅縮短通道浪費時間。

![CSMA with collision detection](images/6-13.png)

* **CSMA/CD 網卡五步驟運作流程**：
    1. 自網路層取得資料報，組裝鏈路層訊框並放入網卡緩衝區。
    2. 感測通道：若**閒置**（無訊號能量）則開始傳送；若**忙碌**則等到偵測無能量後再開始。
    3. 傳送期間持續監測是否出現來自其他網卡的訊號能量。
    4. 若完整送完皆未偵測到他方能量 → **成功結束**；否則立即**中止（abort）**。
    5. 中止後等待一段**隨機時間**，返回**步驟 2**。


* **二元指數退避演算法（Binary Exponential Backoff）**：Ethernet 與 DOCSIS 皆採此法決定步驟 5 的隨機等待時間。當某訊框已連續發生 **$n$ 次碰撞**時：
    * 節點自集合 **$\{0, 1, 2, \dots, 2^n - 1\}$** 中等機率隨機抽選整數 $K$（**$n$ 上限鎖定在 10**，故最大集合為 $\{0, 1, \dots, 1023\}$）。
    * 在 Ethernet 中，實際等待時間為 **$K \times 512\ \text{bit times}$**（即傳送 $512$ 位元所需的時間；例如在 **100 Mbps** Ethernet 下 $512\ \text{bit times} = 5.12\ \mu\text{s}$）。
    * *範例*：$n=1 \Rightarrow K \in \{0, 1\}$；$n=2 \Rightarrow \{0, 1, 2, 3\}$；$n=3 \Rightarrow \{0, \dots, 7\}$；$n \ge 10 \Rightarrow \{0, \dots, 1023\}$。
    * *無記憶特性*：每當節點準備傳送**全新訊框**時，皆重新跑 CSMA/CD 而不計入近期碰撞紀錄，因此新訊框可能在舊節點退避期間「搶先插隊成功」。


* **CSMA/CD 近似效率公式**：設 $d_{\text{prop}}$ 為任意兩張網卡間的最大傳播時間，$d_{\text{trans}}$ 為傳送最大尺寸訊框的傳輸時間（**10 Mbps Ethernet 約為 1.2 ms**），則：

$$\text{Efficiency}_{\text{CSMA/CD}} = \frac{1}{1 + 5 \cdot \frac{d_{\text{prop}}}{d_{\text{trans}}}}$$


* 當 **$d_{\text{prop}} \to 0$**（碰撞立刻被察覺、幾乎不浪費通道）或 **$d_{\text{trans}} \to \infty$**（搶到通道後長時間做有用傳輸）時，效率皆趨近於 **1**。


#### 輪流存取協定

隨機存取協定雖滿足「單一節點全速 $R$」，但無法保證「$M$ 個節點各得近 $R/M$」。輪流存取協定即為同時兼顧兩者而設計，代表為 **Polling** 與 **Token Passing**：

* **輪詢協定（Polling）**：指定一台控制節點（controller / master node）**以**循環（round-robin）順序點名各節點，通知對方最多可傳送幾個訊框（透過通道靜默判斷該節點已傳完）。
    * *優點*：消除碰撞與空置時槽，效率高。
    * *缺點*：（1）**輪詢延遲（polling delay）**——即使只有 1 個節點活躍，控制節點仍須逐一點名其餘閒置節點，導致實際速率**低於 $R\ \text{bps}$**；（2）**單點故障**——控制節點當機即全網癱瘓。
    * *實務範例*：**藍牙（Bluetooth）**，由 piconet 中央控制器輪詢管理最多 8 台活躍設備。


下圖為 Kurose & Ross 官方講義 **`"Taking Turns" MAC protocols — Polling`** 原圖。觀察重點為右側 **`master`** 主動送出 **`poll`** 訊息逐一邀請左側 **`slaves`** 傳輸 **`data`**，下方列出三大考量：`polling overhead`、`latency` 與 `single point of failure (master)`。

![Polling 輪詢架構與風險示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTlrRvV9fSatHTKR9vNwsJNtF_NdzOX-JJihmA4ba4wnJ49yPZ6QfSLP0xX&s=10) 資料來源：SlideServe

接下來對比去中心化的「權杖傳遞」做法，觀察單點故障如何從「控制器」轉移為「環上任一節點與權杖本身」。


* **權杖傳遞協定（Token Passing）**：沒有控制節點，改由一個稱為 **token（權杖）** 的小型特殊訊框依固定順序循環傳遞（$1 \to 2 \to \dots \to N \to 1$）。節點收到 token 後，若有資料則送出不超過上限數量的訊框再往下傳；若無資料則立刻轉交。
    * *優點*：**分散式**且高效率。
    * *缺點*：（1）**單一節點故障**可能導致整個通道崩潰；（2）若某節點意外漏放 token，須啟動**復原程序**重新產生並流通。
    * *實務範例*：**FDDI**（`[Jain 1994]`）與 **IEEE 802.5 Token Ring**（`[IEEE 802.5 2012]`）。


下圖為 Kurose & Ross 官方講義 **`"Taking Turns" MAC protocols — Token passing`** 原圖。觀察重點為環狀拓撲上綠色 **`T`（token）** 順時針／逆時針依序傳遞，左側節點標示 **`(nothing to send)`** 會立即轉交，下方節點持有權杖時才送出藍色 **`data`**；考量點同樣包含 `token overhead`、`latency` 與 `single point of failure (token)`。

![Token Passing 權杖環狀傳遞示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTp7g7447PslIRS_5-6dIpIIm1W_GO2QA8q6fFU4UEiibovq1kMfWrWwrI&s=10) 資料來源：SlideServe

#### 綜合實戰案例：DOCSIS 有線電視存取協定

**DOCSIS**（`[DOCSIS 3.1 2014]`）連接數千台住家 **cable modem** 與電信頭端的 **CMTS**（Cable Modem Termination System），其精妙之處在於**同時整合了通道分割（FDM＋類 TDM）、集中排程（類 Polling）與隨機存取（含二元指數退避）三大類技術**：

* **FDM 切分上下行頻帶**：
    * **下行（CMTS → modem）**：每通道寬度 **`24 MHz–192 MHz`**，最高吞吐量約 **`1.6 Gbps`**；因僅有 CMTS 單一發送端，**不存在多重存取碰撞問題**。
    * **上行（modem → CMTS）**：每通道寬度 **`6.4 MHz–96 MHz`**，最高吞吐量約 **`1 Gbps`**；多台數據機共用同頻帶，會發生碰撞。


* **類 TDM／集中排程（`MAP` 與 `mini-slots`）**：每條上行通道在時間上切出多段 **mini-slots**。CMTS 在下行通道廣播 **`MAP` 控制訊息**，明確指派某段時間 $[t_1, t_2]$ 內「哪一台數據機可在哪幾個 mini-slot 傳送資料」，因此**已指派的資料 mini-slot 不會發生碰撞**。
* **隨機存取申請（`mini-slot-request frames`）**：CMTS 藉由特定保留區間的 **mini-slot-request frames** 得知誰有資料要送。數據機以**隨機存取**方式送出申請（可能碰撞）；由於數據機**無法感測上行通道是否忙碌，也無法直接偵測碰撞**，只能藉由「下一則下行控制訊息未收到核准」來**推論碰撞**，並使用**二元指數退避**延後重送申請。
* *低負載捷徑*：當上行流量很低時，數據機可直接於原本用來申請的 mini-slot 內傳送資料訊框，省去等待分配的延遲。

![Upstream and downstream channels between CMTS and cable modems](images/6-14.png)

### 各類協定效能與特性總比較（Key Findings & Comparison）

| 類別／協定 | 核心機制 | 單一節點吞吐 | 多節點（$M$）表現與上限效率 | 去中心化 | 主要缺點／限制 | 代表技術／場域 |
| --- | --- | --- | --- | --- | --- | --- |
| **通道分割：TDM／FDM** | 靜態切分時槽／頻帶 | **$R/N$**（浪費） | 公平、無碰撞，但各限 $R/N$ | —（需靜態配置） | 單節點閒置頻寬浪費 | 蜂巢、衛星、DOCSIS（FDM） |
| **通道分割：CDMA** | 每節點唯一正交編碼 | 可同時並發 | 編碼得當可抗干擾並發 | 是 | 編碼管理與系統複雜 | 3G 行動網路 |
| **隨機存取：Pure ALOHA** | 隨時即送、撞後隨機等 | **$R$** | 最大效率 **$1/(2e) \approx 18\%$** | **是** | 脆弱期達 2 倍訊框時間 | 早期 ALOHAnet |
| **隨機存取：Slotted ALOHA** | 時槽開頭送、機率 $p$ 重送 | **$R$** | 最大效率 **$1/e \approx 37\%$**（37% 空／26% 撞） | 需時槽同步 | 碰撞與空置損耗高 | 早期衛星、部分 IoT |
| **隨機存取：CSMA/CD** | 先聽後說＋撞即停＋指數退避 | **$R$** | $\frac{1}{1 + 5(d_{\text{prop}}/d_{\text{trans}})}$ | **是** | 受限傳播延遲；**無線網路難適用** | 傳統有線共享 Ethernet |
| **輪流存取：Polling** | 主節點循環點名 | **略小於 $R$**（輪詢延遲） | 高效率、無碰撞、近 $R/M$ | **否**（主節點單點故障） | 輪詢開銷＋主控端風險 | Bluetooth（piconet） |
| **輪流存取：Token Passing** | 環上固定順序傳遞 token | **略小於 $R$**（傳遞延遲） | 高效率、無碰撞、近 $R/M$ | **是** | 單節點／token 遺失須復原 | FDDI、IEEE 802.5 |

---

### 實務意涵、技術權衡與考前筆記速查（Implications & Study Notes）

* **為何沒有「通吃所有場景」的單一協定？**
    * **高負載 vs. 低負載權衡**：通道分割在高負載均勻分布時表現最穩健（零碰撞、公平）；隨機存取在低負載突發流量下最佳（零等待、全速 $R$）；輪流存取折衷兩者，但須承受控制訊框開銷與單點／掉權杖復原成本。
    * **實體層決定可行性**：**DOCSIS** 因為上行無法載波感測，不能用 CSMA/CD，故混合 FDM＋MAP 排程＋退避申請；**WiFi 無線網路**（第 7.3.1 節預告）因自身發射功率遠大於接收訊號且存在「隱藏終端（hidden terminal）」問題，也無法實作 CSMA/CD，因而改採 **CSMA/CA（碰撞避免）**。
* **跨章節延伸連結**：
    * 在 6.4 節的交換式乙太網路（Switched Ethernet）全面取代共用匯流排與 hub 之後，點對點全雙工鏈路大幅減少甚至消除了碰撞，但 CSMA/CD、退避與隨機存取的觀念依然活躍於 WiFi、4G/5G 控制平面與 DOCSIS 中。

## Switched Local Area Networks

### 背景與核心問題（Background & Objective）

* **交換式區域網路的定位（對應下圖）**：現代機構網路常採階層式交換架構（如下圖以 **4 台交換器**互連 3 個部門、2 台伺服器與 1 台路由器）。由於鏈路層交換器運作於 **Layer 2**，它們交換的是**鏈路層訊框（frames）**而非網路層資料報，**不辨識 IP 位址**，也不執行 OSPF 等路由演算法，而是完全依據**鏈路層（MAC）位址**轉送訊框。

![An institutional network connected together by four switches](images/6-15.png)

* **本節欲解決的四大核心問題**：
    1. **雙層定址與轉譯**：既然網路層已有 IP 位址，為何鏈路層仍需 MAC 位址？如何透過 **ARP** 完成同網段與跨子網路的位址轉譯？
    2. **主流有線標準**：稱霸有線 LAN 近半世紀的 **Ethernet** 訊框結構、服務模型與演進常數為何？
    3. **無碰撞自學習轉送**：交換器如何在「免人工設定」的前提下自動學習拓撲、過濾流量，並與路由器劃分適用邊界？
    4. **邏輯隔離與彈性擴展**：如何在單一實體交換架構上切分廣播域、提升埠利用率，並跨多台交換器串接虛擬區域網路（**VLAN／IEEE 802.1Q**）？


### 核心協定架構與運作機制（Methodology / Protocol Architecture）

#### 鏈路層定址與 ARP 解析機制

##### (A) MAC 位址核心特性 (Link-Layer Addressing and ARP)

![Each interface connected to a LAN has a unique MAC address](images/6-16.png)

* **歸屬對象**：真正擁有 MAC 位址的不是主機或路由器本體，而是它們的**網路介面卡（adapters / interfaces）**。因此多介面的路由器同時擁有多組 IP 與多組 MAC 位址。
* **交換器透明性**：鏈路層交換器連接主機與路由器的介面**沒有 MAC 位址**，因為交換器須對主機與路由器保持透明（transparent），傳送端無須將訊框定址給中繼交換器。
* **格式與配發機制**：又稱 LAN 位址或實體位址，多數 LAN（Ethernet、802.11）長度為 **6 bytes（48 bits）**，共 **$2^{48}$** 組可能位址，常以十六進位成對表示（如 `49-BD-D2-C7-56-2A`）。空間由 **IEEE** 統一管理：網卡製造商付費購買含 **$2^{24}$** 組位址的區塊（IEEE 固定**前 24 bits**，廠商自行分配唯一**後 24 bits**）。雖原設計為永久燒錄，現今已可透過軟體修改。
* **經典類比（MAC vs. IP）**：
    * **MAC 位址** ≈ **社會安全碼／身分證字號**：**平面結構（flat）**，無論設備搬到哪裡都不改變。
    * **IP 位址** ≈ **郵政地址**：**階層結構（hierarchical）**，設備移往不同網路時必須重新指派。
* **MAC 廣播位址**：48 個連續的 `1`，十六進位寫作 **`FF-FF-FF-FF-FF-FF`**，用以通知同一 LAN 上所有介面卡接收並處理該訊框。

##### (B) 位址解析協定 ARP（`RFC 826`）

* **功能邊界（ARP vs. DNS）**：ARP 負責將 **IP 位址轉譯為 MAC 位址**，但**僅限解析「同一子網路（same subnet）」內的主機與路由器介面**（若加州節點試圖用 ARP 查詢密西西比節點，ARP 會回傳錯誤；對照 DNS 可解析全球任一主機名稱）。
* **ARP Table**：每台主機與路由器記憶體中皆維護一張表，記錄 `IP 位址`、`MAC 位址` 與 **`TTL`（存活時間）**，典型逾期刪除時間為 **20 分鐘**（因此斷線主機的紀錄會自動清除）。

    ![A possible ARP table in 222.222.222.220](images/6-18.png)

* **查詢與回應流程（Plug-and-play）**：
    
    ![Each interface on a LAN has an IP address and a MAC address](images/6-17.png)

    1. 若傳送端（如 `222.222.222.220`）的 ARP 表查無目標（`222.222.222.222`），便建立 **ARP 查詢封包**（含收發雙方 IP／MAC 欄位；查詢與回應封包格式相同），裝入目的 MAC 為 **`FF-FF-FF-FF-FF-FF`** 的**廣播訊框**送入子網路（宛如在辦公室大喊詢問特定座位者的身分證字號）。
    2. 同網段所有網卡收到廣播訊框後皆將 ARP 封包交給各自的 ARP 模組比對 IP。
    3. 只有 IP 相符的目標主機以標準單播訊框（unicast frame）回傳 **ARP 回應封包**（帶入自身 MAC）；查詢端收到後更新 ARP 表，隨即將真正資料報封裝寄出。


* **協定分層歸屬（考點）**：ARP 封包封裝在鏈路層訊框內（架構位於 L2 之上），卻同時攜帶 L2（MAC）與 L3（IP）位址，因此教科書指出 ARP **橫跨鏈路層與網路層邊界**，無法僵硬歸入單一分層。

##### (C) 跨子網路傳送資料報（Sending a Datagram off the Subnet）

![Two subnets interconnected by a router](images/6-19.png)

設 **Subnet 1（`111.111.111/24`）** 與 **Subnet 2（`222.222.222/24`）** 透過一台雙介面路由器相連（故該路由器有 **2 個 IP、2 個 ARP 模組、2 張網卡／MAC**）。當主機 `111.111.111.111` 傳送 IP 資料報給 `222.222.222.222` 時：

1. **第一跳（Subnet 1 → 路由器）**：IP 資料報的目的 IP 填入最終目的地 **`222.222.222.222`**，但訊框的目的 MAC 必須填入第一跳路由器介面 **`111.111.111.110`** 的 MAC（原文為 **`E6-E9-00-17-BB-4B`**，由主機透過 ARP 取得）。
2. **路由器查表轉送**：路由器在 Subnet 1 介面收下訊框後，萃取 IP 資料報交給網路層，查轉送表得知應從介面 **`222.222.222.220`** 送出。
3. **第二跳（路由器 → Subnet 2 目標主機）**：路由器透過 Subnet 2 的 ARP 模組取得 **`222.222.222.222`** 的 MAC，重新封裝為**全新的鏈路層訊框**（來源 MAC＝路由器 Subnet 2 介面、目的 MAC＝最終主機 MAC），送往目的主機。

> **核心鐵律**：跨路由器傳輸時，**IP 來源／目的位址全程不變**；**MAC 來源／目的位址則在每一跳（每個子網路）重新改寫**。

#### Ethernet 演進、訊框結構與標準體系（Ethernet）

* **拓撲演進與 CSMA/CD 退場**：
    * 早期：同軸電纜**匯流排拓撲（bus topology）**（由 Metcalfe 與 Boggs 設計）。
    * 1990 年代末：改為**集線器星狀拓撲（hub-based star）**，但 **Hub 屬 Layer 1 實體層設備**，僅逐位元再生放大並送往所有其他埠，本質仍是會碰撞的廣播 LAN。
    * 2000 年代初至今：中心改為**交換器（switch-based star）**，搭配點對點全雙工鏈路與儲存轉送（store-and-forward）協調，**完全沒有碰撞，因此在純交換式全雙工 Ethernet 中實際上已不再需要 CSMA/CD MAC 協定**。
    * **近 50 年唯一不變的核心（`[Metcalfe 2025]`）**：儘管速率暴增超過三個數量級、實體介質百花齊放，**Ethernet 訊框格式**始終維持一致。


* **Ethernet 訊框六大欄位**：

```
+--------------+-----------+-----------+---+----------------- ... -----+-------+
|              |   Dest.   |  Source   |   |                           |       |
|   Preamble   |  address  |  address  |   |          Data             |  CRC  |
|              |           |           | | |                           |       |
+--------------+-----------+-----------+-+-+----------------- ... -----+-------+
                                         |
                                       Type
```

| 欄位名稱 | 長度 | 核心功能與細節 |
| --- | --- | --- |
| **Preamble（前導碼）** | **8 bytes** | 前 7 bytes 為 `10101010`（喚醒接收端並同步雙方時脈漂移）；第 8 byte 為 `10101011`（最後兩個連續 `1` 提醒「正式資料開始」） |
| **Destination address** | **6 bytes** | 目的網卡 MAC（或廣播 `FF-FF-FF-FF-FF-FF`）；不符則網卡直接丟棄 |
| **Source address** | **6 bytes** | 傳送端網卡 MAC |
| **Type** | **2 bytes** | 多工辨識上層協定（如 IP、IPX、AppleTalk，或 **ARP 專用代碼 `0806` 十六進位**）；功能類比 IP 的 `Protocol` 與傳輸層 `Port` |
| **Data** | **46–1,500 bytes** | 裝載 IP 資料報；**MTU = 1,500 bytes**（超過須做 IP 分片）；**最小 46 bytes**（不足須填充 stuffing，交給網路層後依 IP 標頭長度欄位去除填充） |
| **CRC** | **4 bytes** | 32 位元循環冗餘檢查，供接收端網卡偵測位元錯誤 |

下圖對應上圖的 Ethernet 訊框結構。觀察重點為底部色塊的位元組長度排列：左側將 8 bytes 的前導區細分為 **`Preamble (7)` ＋ `SFD (1)`**（對應課文前 7 bytes `10101010` 與第 8 byte `10101011`），接著依序為 **`DA (6)`**、**`SA (6)`**、**`Type (2)`**、綠色資料區（**`LLC`＋`PAD`**，合計 46–1,500 bytes），以及最右側的 **`FCS (4 bytes)`**（即 32-bit CRC）。

![Ethernet 訊框結構與各欄位位元組長度](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQe4b2NPMZ5Pvi_uJHEY6yh12nxGXFGYBxA2cKskluqQ1IO2fWROjsEB2o&s=10) 資料來源：Medium

留意圖中 `Preamble`（7 bytes）與 `SFD`（Start Frame Delimiter，1 byte）合併即為課本 `Figure 6.20` 所稱的 8-byte `Preamble`，而 `FCS`（Frame Check Sequence）即為課本的 4-byte `CRC`。


* **服務模型（兩大特點）**：
    1. **無連線（Connectionless）**：收發網卡事前不做交握（類比 IP 與 UDP）。
    2. **不可靠（Unreliable）**：接收網卡執行 CRC 檢查，通過不送 ACK、失敗不送 NAK 而是**直接丟棄訊框**；優點是簡單低成本，代價是交付給網路層的資料報流可能出現缺口（交由上層 TCP 補齊）。

* **IEEE 802.3 標準體系**：
    * 命名規律：**`<速率><BASE>-<物理介質>`**，例如 `10BASE-T`、`10BASE-2`、`100BASE-T`、`1000BASE-T`（雙絞線）、`1000BASE-SX / LX / LX10 / BX10`（光纖）、`1000BASE-CX`（銅纜）、`10GBASE-T`、`40GBASE-T`，現今高速標準已推進至 **10、40、100、200 與 400 Gbps**。
    * **`BASE`** 代表基頻（baseband，物理介質僅承載 Ethernet 流量）；**`T`** 通常指雙絞線銅纜（twisted-pair）。傳輸距離從雙絞線的數十公尺，延伸至光纖的數十公里。
    * 下圖核心觀念：**共用同一套鏈路層（MAC 協定與訊框格式），底層對應多種不同的實體層**。

        ![100 Gbps Ethernet standards: A common link layer, different physical layers](images/6-21.png)

#### 鏈路層交換器：轉送、過濾與自學習（Link-Layer Switches）

* **基本角色與緩衝**：交換器接收訊框並轉送至輸出鏈路；當輸入流量短暫超過某輸出埠速率時，透過輸出介面緩衝區（buffers）暫存。
* **轉送與過濾規則（Forwarding & Filtering）**：交換器維護 **Switch Table**，每筆紀錄包含三項：**`(1) MAC 位址`、` (2) 對應交換器介面`、`(3) 寫入時間戳`**。當目的 MAC 為 `DD-DD-DD-DD-DD-DD` 的訊框從介面 **`x`** 抵達時，有**三種處理情境**：
    
    ![Portion of a switch table for the uppermost switch in Figure 6.15](images/6-22.png)

    1. **表內查無該目的 MAC**：**廣播／泛洪（flood）**副本至**除 `x` 以外的所有介面**。
    2. **表內紀錄對應到同介面 `x`**：代表目標與來源在同一網段，無須跨埠轉送 → 執行**過濾（filtering）直接丟棄**。
    3. **表內紀錄對應到另一介面 `y`（$y \neq x$）**：執行**轉送（forwarding）**，精準送入介面 `y` 的輸出緩衝區。


* **自學習演算法（Self-Learning）**：無須管理員手動設定，具備隨插即用（plug-and-play）**與**全雙工（full-duplex）特性：

    ![Switch learns about the location of an adapter with address 01-12-23-34-45-56](images/6-23.png)
    1. 初始時 Switch Table 為空。
    2. 每當某介面收到訊框，便將訊框的 **`來源 MAC 位址`、`進入介面編號`、`當前時間`** 寫入表中（例如 `Figure 6.23` 於 `9:39` 從介面 `2` 收到來源 `01-12-23-34-45-56` 即新增紀錄）。
    3. 若超過老化時間（aging time）未再收到該來源 MAC 的任何訊框，自動將該筆紀錄刪除（例如老化時間設為 **60 分鐘**，`9:32` 的紀錄若至 `10:32` 無更新便清除，方便更換電腦／網卡）。


* **鏈路層交換三大優勢**：
    1. **消除碰撞（Elimination of collisions）**：無 Hub 的純交換網路不因碰撞浪費頻寬；最大總聚合吞吐量等於**所有交換器介面速率的總和**。
    2. **異質鏈路整合（Heterogeneous links）**：各埠彼此隔離，同一台交換器可混接不同速率與介質（例如 `1 Gbps 1000BASE-T` 銅線、`100 Mbps 100BASE-FX` 光纖與 `100BASE-T` 共存），極適合新舊設備並用。
    3. **簡化維運管理（Management）**：可偵測並於內部切斷持續亂發訊框的異常網卡（**jabbering adapter**）；單一網路線斷裂僅影響該台主機（告別同軸電纜時代「趴地查線」）；並能蒐集頻寬、碰撞率與流量統計。

* **資安專欄（*Focus on Security*：Switch Poisoning）**：相較於 Hub 與 WiFi，交換器僅將已知單播訊框送給目標埠，因此較難被旁聽嗅探；但攻擊者仍可嗅探「查無紀錄而被廣播的訊框」與 `FF-FF-FF-FF-FF-FF` 廣播訊框，甚至發動 **交換器下毒（switch poisoning，`[Skoudis 2006]`）**——大量發送偽造來源 MAC 塞爆 Switch Table，擠掉合法主機紀錄，迫使交換器退化為將多數訊框廣播出去以利攔截。

#### 虛擬區域網路 VLAN 與 IEEE 802.1Q（Virtual Local Area Networks (VLANs)）

* **傳統實體階層式交換網路的三大痛點**：
    
    ![](images/6-15.png)

    1. **缺乏流量隔離（Lack of traffic isolation）**：ARP、DHCP 與未知單播等廣播訊框仍會傳遍整座機構網路，拖累效能且有隱私風險（如高階主管流量可能被其他部門嗅探）。
    2. **交換器使用缺乏效率（Inefficient use of switches）**：若有 10 個少於 10 人的小部門，為隔離流量得買 10 台獨立交換器，而無法共用單台 96 埠交換器。
    3. **使用者異動管理困難（Managing users）**：員工換部門須重拉實體線路；若員工同時隸屬兩部門則更難處理。


* **基於連接埠的 VLAN（Port-based VLAN，`Figure 6.25`）**：
    ![ A single switch with two configured VLANs](images/6-25.png)

    * 透過軟體將單一實體交換器的連接埠分組，**每組構成獨立廣播域（broadcast domain）**，硬體只允許同 VLAN 連接埠互通。
    * 原文範例（`Figure 6.25`）：單台 16 埠交換器將 **Port 2–8 設為 EE VLAN**、**Port 9–15 設為 CS VLAN**（Port 1、16 未指派）。若 Port 8 使用者轉調至 CS，管理員僅需改軟體設定即可，完全免重拉線。
    * **跨 VLAN 互通機制**：完全隔離後，若 EE 需傳送資料報給 CS，可將交換器某一埠（如 Port 1）接至**外部路由器**並設為同時屬於 EE 與 CS VLAN（資料報路徑：EE VLAN → 路由器 → CS VLAN）；實務上廠商多直接提供**整合 VLAN 交換器與路由器的單一設備**（即三層交換器）。


下圖展示多個虛擬區域網路（`VLAN0`、`VLAN1`、`VLAN2`）跨越三台實體交換器（`SW0`、`SW1`、`SW2`）的邏輯分組概念，並由頂端 `SW0` 銜接右側 **`Router A`** 負責跨 VLAN 與對外路由。觀察重點在於**虛線框定的邏輯廣播域已不再受限於單一實體交換器邊界**（例如 `VLAN0` 同時包含 `SW0` 上的 `PC0/PC1` 與 `SW1` 上的 `PC4/PC5`；`VLAN2` 則橫跨 `SW1` 與 `SW2`）。

![跨交換器 VLAN 邏輯分組與路由器互連示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTrT2nJEzWh_8kzvAh06Bdujk0F1ermM7U_SbvnGOugj65wMwhmArOLb4Rs&s=10) 資料來源：翻轉工作室

當同一 VLAN 的主機分散於不同大樓的多台交換器時，便須仰賴下述的 **VLAN Trunking** 與 **IEEE 802.1Q** 協定在交換器間傳遞並區分所屬 VLAN。


* **VLAN Trunking 與 IEEE 802.1Q**：
    * **為何需要 Trunking？**：若兩台交換器各具 $N$ 個 VLAN，採「每個 VLAN 拉一條獨立實體線（`(a)`）」需消耗每台交換器 $N$ 個埠，完全無法擴展；改採 **VLAN Trunking（`(b)`）** 則只需各指派 **1 個特殊 Trunk Port**（例如左交換器 Port 16 連右交換器 Port 1），該 Trunk Port 屬於**所有 VLAN**，單條鏈路即可承載全數 VLAN 的訊框。

        ![Connecting two VLAN switches with two VLANs: (a) two cables (b) trunked](images/6-26.png)

    * **IEEE 802.1Q 擴充訊框格式**：在標準 Ethernet 標頭中（介於 Source MAC 與 Type 之間）插入 **4 bytes 的 VLAN Tag**——由**傳送側 Trunk 交換器加上**，並由**接收側 Trunk 交換器解析後移除**（同時重算 CRC）：

        ```
        Type
                                        |
        +----------+---------+---------+---+-------------- ... -----+-------+
        |          |  Dest.  | Source  |   |                        |       |
        | Preamble | address | address |   |     Data               |  CRC  |
        |          |         |         |   |                        |       |
        +----------+---------+---------+---+-------------- ... -----+-------+
        :                              : \                                   \
        :                              :   \    Type                           \
        :                              :     \   |                                \
        +----------+---------+---------+---+---+---+-------------- ... -----+-------+
        |          |  Dest.  | Source  |   |   |   |                        |       |
        | Preamble | address | address |   |   |   |     Data               |  CRC  |
        |          |         |         |   |   |   |                        |       |
        +----------+---------+---------+---+---+---+-------------- ... -----+-------+
                                        |   |                                  |
                                        |   +- Tag Control Information    Recomputed
                                        +- Tag Protocol Identifier            CRT
        ```

        * **TPID（Tag Protocol Identifier，2 bytes）**：固定十六進位值 **`81-00`**（`0x8100`），識別此為 802.1Q 訊框。
        * **TCI（Tag Control Information，2 bytes）**：內含 **12-bit VLAN Identifier（VID）**（可定義上限為 **$2^{12} = 4,096$** 個 VLAN）與 **3-bit Priority** 欄位（概念類似 IP 標頭的 TOS 欄位）。

* **其他 VLAN 定義方式與跨網延伸**：除 Port-based 外，還可依 **MAC 位址（MAC-based VLANs）** 或 **網路層協定（IPv4／IPv6／AppleTalk）** 劃分。由於 802.1Q 受限於 **4,096 個 VLAN 上限**且必須位於**單一純交換 Ethernet 架構**內，後續第 6.5.2 節便引入 **VXLAN（`RFC 7348`）**，以 24-bit VNI（支援 1,600 萬個虛擬網路）將 Ethernet 訊框封裝進 UDP/IP 隧道跨越全球 L3 邊界。（*註：原文第 6.5.2 節將 `802.1Q` 誤植為 `802.11Q`，整理筆記時請以正確的 `802.1Q` 為準。*）

### 核心設備與架構體系對照（Key Findings & System Hierarchy）
 
#### Hubs vs. Switches vs. Routers

| 比較維度 | 集線器（Hubs） | 鏈路層交換器（Switches） | 路由器（Routers） |
| --- | --- | --- | --- |
| **流量隔離（Traffic isolation，）** | **No** | **Yes**（單播隔離；但會轉發廣播） | **Yes**（完全隔離 L2 廣播域） |
| **隨插即用（Plug and play，）** | **Yes** | **Yes**（自學習免設定） | **No**（須設定 IP 與子網路） |
| **最佳路由（Optimal routing，）** | **No** | **No**（受限於**生成樹 Spanning Tree**） | **Yes**（階層定址支援多條活躍冗餘路徑） |
| **處理協定層級（`Figure 6.24`）** | Layer 1（實體位元） | **Layer 2**（較高過濾與轉送速率） | **Layer 3**（單封包處理時間較長） |
| **防迴圈機制** | 無 | 限制活躍拓撲為**生成樹（Spanning Tree）** | 階層路由＋IP 標頭 **TTL** 欄位 |
| **抗廣播風暴能力** | 極差 | **易受廣播風暴（broadcast storms）癱瘓** | **佳**（天然阻隔 L2 廣播風暴） |

> **SDN 補充視角（呼應 4.4 節）**：現代支援 **OpenFlow**「match-plus-action」的通用封包交換器，可依需求同時比對 L2 目的 MAC、L3 目的 IP 甚至 L4 標頭欄位，模糊了傳統 L2 交換器與 L3 路由器的硬體界線。

---

### 4. 實務意涵、部署權衡與考前筆記速查（Implications & Study Notes）

* **機構網路建置準則（Switch vs. Router 權衡）**：
    * **小型網路（數百台主機、少數 LAN 網段）**：直接以**交換器**建置即可，既能將流量本地化、倍增聚合吞吐量，又省去繁瑣的 IP 子網路規劃。
    * **大型網路（數千台以上主機）**：必須在網路內部**結合路由器與交換器**（並搭配 VLAN 切分廣播域，呼應第 6.6 節資料中心設計），藉此抑制龐大 ARP 表格與廣播風暴風險，並利用多條活躍冗餘鏈路獲得更智慧的最佳路徑。

## Link Virtualization: A Network as a Link Layer

### 背景與核心抽象演進（Background & Objective）

* **「鏈路（Link）」概念的三階段演進**：回顧第 6 章一路走來，「鏈路」的抽象層次不斷提高：
    1. **實體導線（Physical wire）**：早期連接兩台主機的單條實體線。
    2. **共享通道（Channel）**：多重存取協定中的共享線材、無線電頻譜等介質。
    3. **完整網路即鏈路（A network as a link）**：在交換式乙太網路與 VLAN中，連接主機的底層其實已是龐大的交換基礎設施，但終端主機始終「毫無察覺（blissfully unaware）」，只將其視為單純的鏈路層通道。


* **本節核心目標——鏈路虛擬化（Link Virtualization）**：探討兩種讓兩台設備之間的虛擬鏈路（virtual link）在邏輯上表現如「單一條實體鏈路」，但底層實際由複雜互連網路實作的關鍵技術：
    * **MPLS（Multiprotocol Label Switching）**：在路由式 IP 資料報網路中融入固定長度標籤（fixed-length label）**與**虛擬電路（virtual-circuit, VC）思維，以互連 IP 設備並提供進階流量工程能力。
    * **VXLAN（Virtual Extensible Local-Area Network）**：突破 802.1Q VLAN 僅限 **4,096 個 VLAN** 與**單一純交換乙太網路範圍**的雙重限制，透過 **Ethernet over UDP/IP 隧道**將 Layer 2 延伸跨越 Layer 3 邊界。

### 核心封裝格式與運作架構（Methodology / Architecture）

#### Multiprotocol Label Switching — MPLS（6.5.1，對應 `Figure 6.28–6.29`）

* **起源與定位（`RFC 3031`、`RFC 3032`）**：
    * 源於 **1990 年代中後期**業界希望借鏡虛擬電路網路的**固定長度標籤**來提升 IP 路由器轉送速度。
    * 設計目標**並非取代**基於目的 IP 的轉送架構，而是增強（augment）既有 IP 網路，與 IP 定址及路由協定並肩運作。
    * 教學分類上，MPLS 本身即為一套**封包交換、虛擬電路導向**的獨立網路（有自己的封包格式與轉送行為），可歸於網路層或鏈路層；但從網際網路視角來看，它如同電話網路與交換式乙太網路，扮演**互連 IP 設備的鏈路層技術**。


* **MPLS 標頭結構與位置（`Figure 6.28`，`RFC 3032`）**：
    ```
    +-------------------+---------------+-------------+-------------------------------+
    |  PPP or Ethernet  |               |             |                               |
    |      header       |  MPLS header  |  IP header  | Remainder of link-layer frame |
    |                   |               |             |                               |
    +-------------------+---------------+-------------+-------------------------------+
                    /                 \
                    /                     \
                /                         \
                /                             \
                +---------------+-----+---+-----+
                |               |     |   |     |
                |     Label     | Exp | S | TTL |
                |               |     |   |     |
                +---------------+-----+---+-----+
    ```
    * 在相鄰的支援 MPLS 路由器之間，於 **Layer 2（如 Ethernet）標頭**與 **Layer 3（IP）標頭之間**插入一小段 **32-bit MPLS 標頭**（俗稱 L2.5；ATM 與 Frame Relay 亦於其他 RFC 定義對應格式）。
    * 四大欄位包含：**`Label`（標籤，20 bits）**、**`Exp`（3 bits 保留供實驗用途）**、**`S`（1 bit，標記「堆疊式 stacked」MPLS 標頭的底部結尾）**，以及 **`TTL`（存活時間，8 bits）**。



---

下圖的標頭夾層位置與四個子欄位寬度。觀察重點在於綠色 **`Label Value`（20 BITS）**、橘色 **`Exp`（3 BITS）**、黃色 **`S`（1 BIT）** 與藍色 **`TTL Value`（8 BITS）** 共同構成的 **`MPLS Label`**，緊密夾在左側 **`Ethernet Header`** 與右側 **`IP Header`** 之間。

![MPLS 標頭位置與欄位結構](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQcHbRviqTJozr7TsD8UOXMh8yQ2x2TaYvmyTl2LqKyIr5-Y5PAaO1sqzk&s=10) 資料來源：IP With Ease

由於這段標頭插在 IP 標頭之前，**MPLS 訊框只能在「雙方皆支援 MPLS」的路由器之間傳送**——若送給一般不支援 MPLS 的傳統路由器，對方會在原本預期出現 IP 標頭的位置看到 MPLS 標頭而無法解析。

* **標籤交換路由器（Label-Switched Router, LSR）與範例**：
    * **運作核心**：LSR 收到 MPLS 訊框時，只需拿 **MPLS 標籤**直接查轉送表即可決定輸出介面與新標籤，**完全不需取出目的 IP 位址做最長前綴匹配（longest prefix match）**，也**全程不觸碰封包的 IP 標頭**。
    * **原文拓撲實例：設 **`R1`、`R2`、`R3`、`R4`** 為支援 MPLS 的路由器，**`R5`、`R6`** 為標準 IP 路由器，目標網路為 **`A`** 與 **`D`**：

        ![MPLSenhanced forwarding](images/6-29.png)

        * `R1` 向 `R2`、`R3` 通告：可到達 `A`，收到 **標籤 `6`** 即轉往 `A`。
        * `R3` 向 `R4` 通告：可到達 `A`（進入 **標籤 `10`**）與 `D`（進入 **標籤 `12`**）。
        * `R2` 向 `R4` 通告：可到達 `A`（進入 **標籤 `8`**）。
        * **關鍵結果**：`R4` 因此同時擁有**兩條通往 `A` 的 MPLS 路徑**——經 **介面 `0`** 貼上外送 **標籤 `10`**（`R4 → R3 → R1 → A`），以及經 **介面 `1`** 貼上外送 **標籤 `8`**（`R4 → R2 → R1 → A`）。


* **控制平面信令與路徑計算**：
    * **標籤分發信令**：IETF MPLS 工作小組於 **`RFC 3468`** 指出將以 RSVP 擴充協定 **`RSVP-TE`（`RFC 3209`）** 作為信令重心。
    * **鏈路狀態蒐集**：延伸既有鏈路狀態協定（如 **OSPF**），向 MPLS 路由器泛洪額外資訊（例如各鏈路尚未被 MPLS 保留的剩餘頻寬）。
    * **路徑計算演算法**：**並未標準化**，實務上由各設備**廠商自行實作（vendor-specific）**。

#### 2.2 VXLANs: Ethernet Over IP

* **設計動機（突破 802.1Q 兩大限制）**：前面介紹的 802.1Q VLAN 存在兩項瓶頸
    * 受限於 12-bit VID，最多只能建置 **4,096 個 VLAN**；
    * 必須侷限在**單一端對端全交換式 Ethernet LAN 基礎設施**內。
* **VXLAN 核心機制（`RFC 7348`）**：
    * 透過建立**鏈路層隧道（link-layer tunnel）**，將實體上遠隔重洋的兩座 Ethernet LAN（如下圖原文中的**美國加州 Sunnyvale** 與**印度 Bangalore**）整合成**單一邏輯 VXLAN**，讓 Layer 2 子網路得以跨越 Layer 3 路由器與全球 IP 網路邊界。

        ![A VXLAN containing segments in Sunnyvale and Bangalore](images/6-30.png)
    
    * **VTEP（VXLAN Tunnel Endpoint）**：負責建立隧道兩端的設備，可以是實體交換器／路由器，也可以是資料中心內的**虛擬交換器／路由器**。


* **跨洲傳輸六步驟流程**：
    1. Sunnyvale 的 **`Host A`** 送出標準 Ethernet 訊框，目的 MAC 直接填入 Bangalore **`Host B`** 的 MAC 位址。
    2. 連接於 Sunnyvale LAN 的 **`VTEP x`** 收到訊框，得知 `Host B` 位於隧道另一端。
    3. **`VTEP x` 封裝**：將**整份原始 Ethernet 訊框**連同 **VXLAN 標頭**（內含 **24-bit VNI, VXLAN Network Identifier**，單一延伸 LAN 最多可識別 **$2^{24} \approx 1,600$ 萬**個 VXLAN，特別契合大型多租戶資料中心需求），整體放進一筆標準 **UDP 資料報的 payload**。
    4. **`VTEP x` 外層定址**：將該 UDP 資料報裝入一筆**外層 IP 資料報**，目的 IP 設為遠端隧道端點 **`VTEP y`**。
    5. **穿越中間 IP 網路**：`x` 與 `y` 之間的 IP 網路如同一般 IP 封包般轉送該外層資料報，對內藏的 Ethernet 訊框**完全無感（oblivious）**。
    6. **`VTEP y` 解封裝交付**：`VTEP y` 收到封包後辨識出內含 VXLAN UDP 負載，**萃取**出原始 Ethernet 訊框（來源 MAC 仍為 `A`、目的 MAC 仍為 `B`）並送入 Bangalore LAN，最終由 **`Host B`** 接收。


下圖對應上圖中「**將原始 Ethernet 訊框塞進 UDP、再塞進 IP 資料報**」的 VXLAN 封裝結構。觀察重點由左至右的五層巢狀展開：最外層為 **`Outer MAC Header`（14 Bytes，可選 4 Bytes 802.1Q）** 與 **`Outer IP Header`（20 Bytes，指明 `Outer Src. IP` 與 `Outer Dst. IP`）**，內層為 **`UDP Header`（8 Bytes，`UDP Dst. Port = VXLAN Port`）**、紅色 **`VXLAN Header`（8 Bytes，關鍵欄位為 24 bits 的 `VNI`）**，以及最深處完整保留的綠色 **`Original Ethernet Frame`**（最右側加上外層 **`FCS`**）。

![VXLAN Ethernet-over-UDP/IP 封裝格式](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvVXrYBa6iqmmnAU5EowFxXjqGO7pjLPBMeb5Tn2UnIKKZPSA9pQuj66-v&s=10) 資料來源：胡伟煌

正如課文所強調：一旦徹底理解這種看似反常的「**Ethernet 訊框 → UDP segment → IP 資料報**」疊層封裝，就真正掌握了**隧道（tunneling）**與**將整座網路虛擬化為單一條邏輯鏈路**的精髓。

### 核心應用價值與技術體系對照（Key Findings & Comparison）

#### MPLS 的三大實質價值（為何今日仍受重視？）

資料強調，現今關注 MPLS 的主因**已非單純加速交換**，而是它解鎖了標準 IP 路由無法做到的三大流量管理能力：

1. **流量工程（Traffic Engineering, TE；`RFC 3346`、`RFC 3272`、`RFC 2702`）**：傳統第 5 章 IP 路由對同一目的地（如 `A`）通常只提供**單一條最小成本路徑**；MPLS 則能覆寫標準 IP 路由，強制將前往同一目的地的不同流量分別導向不同路徑（例如 `R4` 同時運用 `R4-R3-R1` 與 `R4-R2-R1`），滿足政策或效能調度需求。
2. **快速復原（Fast Restoration / Failover；`RFC 3469`）**：當鏈路中斷時，迅速將流量切換至**預先計算好的備援路徑（precomputed failover path）**。
3. **虛擬私人網路（MPLS VPNs）**：ISP 利用 MPLS 骨幹串接企業客戶分散各地的據點，並在共用骨幹上**同時隔離不同客戶的網路資源與 IP 位址空間**。

#### 跨章節連結：802.1Q VLAN vs. MPLS vs. VXLAN 綜合比較表

| 比較維度 | IEEE 802.1Q VLAN（6.4.4） | MPLS（6.5.1） | VXLAN（6.5.2） |
| --- | --- | --- | --- |
| **核心標準** | IEEE 802.1Q | `RFC 3031`、`RFC 3032`（信令 `RSVP-TE` / `RFC 3209`） | `RFC 7348` |
| **封裝方式與位置** | 在標準 Ethernet 標頭插入 **4-byte VLAN Tag** | 在 **L2 與 L3 標頭之間**插入 32-bit MPLS 標頭 | 將**完整 Ethernet 訊框＋VXLAN 標頭**封裝於 **UDP/IP** 內 |
| **識別欄位與規模上限** | 12-bit VID → 最多 **4,096** 個 VLAN | 20-bit Label（支援標籤堆疊 `S` bit） | **24-bit VNI** → 約 **1,600 萬**個 VXLAN |
| **作用範圍與邊界** | 侷限於**單一純交換式 Ethernet LAN** | 相鄰 **MPLS-capable LSR** 構成的骨幹網路 | **跨越 L3 IP 路由器邊界**（甚至橫跨全球） |
| **底層轉送依據** | 交換器埠／VLAN 對應＋MAC 表 | LSR 查 **MPLS 標籤表**（不碰 IP 標頭） | 中間 IP 網路依 **外層目的 IP（VTEP）** 轉送 |
| **主要應用場景** | 企業／校園內部廣播域隔離 | ISP 流量工程、快速備援、MPLS VPN | 大型雲端資料中心多租戶隔離、跨機房 L2 延伸／VM 遷移 |

### 4. 實務意涵、技術競合與考前筆記速查（Implications & Study Notes）

* **「隧道（Tunneling）」貫穿全書的統一視角（`[Zave 2024]`）**：
    * **network-layer-data-plan**：IPv6 over IPv4 隧道（跨過 IPv4 網路串接兩座 IPv6 孤島）。
    * **VXLANs: Ethernet Over IP**：VXLAN（Ethernet over UDP/IP，跨過 IP 網路串接兩座 L2 LAN，也是第 6.6 節資料中心實現虛擬機跨機櫃無縫遷移的關鍵思路）。
    * **wireless and mobile network**：5G 核心網路使用 GTP over UDP/IP 在基地台與 UPF 間建立隧道，將整個回程網路（backhaul）抽象為單一虛擬鏈路以支援行動裝置換手。


* **MPLS 與 SDN 的演進競合**：MPLS 興起於 **SDN** 出現之前；事實上，MPLS 的諸多流量工程能力如今亦可透過 **SDN 與廣義轉送** 達成。兩者未來是長期共存，抑或由 SDN 逐步取代 MPLS，課文將此留為開放的產業演進問題。
* **文本範圍邊界（作者刻意略過之進階議題）**：
    * MPLS 方面未展開完整的 `RSVP-TE` 標籤分發協定細節、標籤堆疊（label stacking）與各家廠商私有算路演算法（延伸閱讀見 `[Davie 2000]`）。
    * VXLAN 方面未展開控制平面學習機制（例如 `VTEP x` 最初如何得知 `Host B` 位於 `VTEP y` 之後，實務常透過 Flood-and-Learn 或 BGP EVPN 解決）、完整 UDP 內 VXLAN 標頭細節與多租戶案例（延伸閱讀見 `RFC 7348` 與 Cisco／Arista／Juniper 技術文件）。

##  Data Center Networking

### 背景、成本結構與核心挑戰（Background & Objective）

* **超大規模雲端資料中心情境**：Google、Microsoft、Amazon、Alibaba 等網際網路巨頭建置的巨型資料中心，單座即容納**數萬至數十萬台主機**。這些資料中心不僅對外連接網際網路，內部更仰賴高度複雜的資料中心網路（data center networks）互連所有運算與儲存節點。
* **建置成本結構（2024 年數據，攤提口徑；`[Greenberg 2009a]`）**：建置一座大型資料中心的成本介於**數億美元至逾十億美元**，各項攤提成本佔比如下：

    | 成本項目 | 佔比 | 關鍵構成與維運特徵 |
    | --- | --- | --- |
    | **主機硬體（Hosts）** | **約 45%** | 運算與儲存主體，每 **3–4 年**即須汰換更新 |
    | **基礎設施（Infrastructure）** | **25%** | 變壓器、不斷電系統（UPS）、長時間備援發電機與冷卻系統 |
    | **電力費用（Electric utility）** | **15%** | 持續營運的龐大耗電支出 |
    | **網路（Networking）** | **15%** | 交換器、路由器、負載平衡器、對外鏈路與中繼流量費 |

* **核心設計目標**：儘管網路僅佔總成本的 **15%**，卻是**降低整體營運成本與最大化叢集效能的關鍵槓桿**。資料中心網路必須同時支撐兩大流量類型：
    1. **南北向流量（North-South traffic）**：外部用戶端與內部主機之間的互動（透過**邊界路由器 border routers** 銜接公眾網際網路）。
    2. **東西向流量（East-West traffic）**：資料中心內部伺服器彼此之間的分散式運算與資料同步流量。

### 資料中心硬體積木與拓撲演進架構（Methodology / Architecture）

#### 基礎硬體單元與機架結構

* **刀鋒伺服器（Blades）**：資料中心的「工蜂」，外觀似披薩盒的通用商用主機（含 CPU、記憶體與磁碟），各具獨立的**資料中心內部 IP 位址**。
* **機櫃（Racks）與機架頂部交換器（TOR Switch）**：每個機櫃通常堆疊 **20 至 40 台 blades**，機櫃頂端配置一台 **Top of Rack（TOR）交換器**，負責互連同機櫃主機並上連至其他交換器。現今主機與 TOR 之間普遍採用 **40 Gbps 或 100 Gbps Ethernet** 連線（`[FB 2019; Greenberg 2015; Roy 2015; Singh 2015]`）。

#### 負載平衡器（Load Balancing）

* **核心職責**：雲端資料中心同時提供搜尋、電郵、影音等多項應用，各應用對外具備公開 IP 位址。外部請求先送達**負載平衡器**（大型資料中心常配置多台，分別專責特定應用），依據後端主機當前負載分派請求（`[Patel 2013; Eisenbud 2016]`）。
* **「第四層交換器（Layer-4 Switch）」與類 NAT 資安隔離**：因轉發決策同時依據封包的**目的連接埠號（Layer 4）**與**目的 IP 位址**，常被稱為 Layer-4 交換器。它同時提供 **NAT-like 轉譯功能**——將公開外部 IP 轉譯為目標主機的內部 IP，回程再轉譯回公開 IP；這能隱藏內部網路拓撲並阻絕外部用戶端直接接觸後端主機。

#### 傳統三層階層式拓撲與瓶頸

![A data center network with a hierarchical topology](images/6-31.png) Figure 6.31

* **階層擴展結構**：小型資料中心（數千台主機、數十個機櫃）用單台乙太網路交換器即可；但要擴展至數十萬台主機，須採**路由器與三層交換器的樹狀階層架構**（皆走 Ethernet，混用銅線與光纖）：
    * **頂端路由層**：`Border Router` 連接多台 `Access Routers`。
    * **三層交換層**：每台 Access Router 下方依序為 **Tier-1（top-tier / core）交換器**（同時連接負載平衡器與多台 Tier-2）→ **Tier-2（aggregation）交換器** → **Tier-3（TOR / access）交換器**。
    * **高可用性與子網路切分**：實務上會雙備援 Access Router、Tier-1、Tier-2 與鏈路（未繪於 `Figure 6.31`）；每台 Access Router 下方所有主機構成**單一子網路**，為限制 ARP 廣播範圍，會再切分為多個各約**數百台主機的 VLAN 子網路**（`[Greenberg 2009a]`）。


下圖對應三層階層式資料中心拓撲概念（`Access-Aggregation-Core`）。觀察重點由上而下分為四區：`Internet` 經 `Edge routers` 向下依序通過 **`Core layer`**（對應 Tier-1）、**`Aggregation / Distribution layer`**（對應 Tier-2，左側標示出 **`L3 / L2` 邊界**）與 **`Access layer`**（對應 TOR 交換器）連接底部各機櫃 **`Servers`**。

![三層階層式資料中心拓撲](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS6O1HnO0yQSHK6We4ywsx2eoG7U-MnU-oBe4cA9j5ZcGVpnU1fde_cYjLE&s=10) 資料來源：NAKIVO

細部差異在於：於 `Border router` 下方另有兩台 `Access routers`，並將 `Load balancer` 直接掛接在 Tier-1 交換器旁；但從上圖仍可清楚看見**越往上層鏈路越收斂、容易成為跨機櫃流量瓶頸**的樹狀結構特徵。


* **主機對主機容量瓶頸（`Figure 6.31`）**：
    * 假設主機連 TOR 為 **10 Gbps**、交換器之間為 **100 Gbps**。同機櫃內兩台主機可跑滿 **10 Gbps**。
    * 若同時出現 **40 條跨機櫃串流**（機櫃 1↔5、2↔6、3↔7、4↔8 各 10 條），全數 40 條流量皆須擠過同一條 **100 Gbps 的 A-to-B（與 B-to-C）鏈路** → 每條串流平均僅分得 **$100\ \text{Gbps} \div 40 = 2.5\ \text{Gbps}$**（遠低於 10 Gbps 網卡上限）；若流量還需爬升至更高層級，瓶頸將更嚴峻。


* **三大解法比較**：
    1. **升級更高速交換器／路由器**：高埠速設備極昂貴，大幅墊高成本。
    2. **服務共置（Co-location）**：將關聯服務與資料放在同機櫃或鄰近機櫃（`[Roy 2015; Singh 2015]`）；但侷限性大，因為搜尋引擎或雲端平台（AWS／Azure）需要**跨機櫃彈性佈署運算與 VM**。
    3. **強化層間互連密度 → Clos 網路與 Leaf-Spine 拓撲（根本解）**。



#### 高互連三層架構、Leaf-Spine 與多路徑路由

* **三層高度互連拓撲**：在 TOR（access）、Tier-2（aggregation）與 Tier-1（core）之間大量增設交叉鏈路（例如每台 TOR 連接 2 台 Tier-2），提供多條鏈路與交換器皆不重疊（link- and switch-disjoint）的路徑。
    
    ![A three-tier, highly interconnected data network topology](images/6-32.png) Figure 6.32

    * *效益*：同時提升**總頻寬容量**（如 `Figure 6.32` 前兩台 Tier-2 間具 4 條獨立路徑，聚合容量達 **400 Gbps**）與**路徑多樣性容錯（reliability）**。
    * *產業案例*：Facebook 資料中心（`[FB 2019]`）中，每台 TOR 連接 **16 台** Tier-2 交換器，每台 Tier-2 再連接 **16 台** Tier-1 交換器。


* **二層 Leaf-Spine 拓撲（`[Alizadeh 2013]`）**：由三層進一步演化為兩層織網（fabric），**每台 Leaf（access）交換器與每一台 Spine（core）交換器全互連**。

    ![Leaf and spine switch interconnection](images/6-33.png) Figure 6.33

    * *擴展方式*：升級 Leaf-Spine 鏈路速率，或**水平增加更多 Spine 節點**。
    * *固定延遲跳數*：任何跨機櫃通訊離開存取交換器後，**固定只需經過 2 次交換器跳點（two switch hops）**，免除傳統三層拓撲跳數不定且較長的問題。
    * *背後驅動力*：**東西向流量**大幅超越傳統南北向流量；最新研究甚至探索在 SDN 控制下以可重組直連光學互連（reconfigurable direct optical interconnects）串接 Leaf／彙聚交換器，直接繞過 Spine（`[Poutievski 2022]`）。


下圖對應 `Figure 6.33` 的 **Leaf-Spine（Folded Clos）** 二層全互連架構。觀察重點為上方綠色核心層 **`Spine 0` 至 `Spine M`** 與下方藍色存取層 **`Leaf 0` 至 `Leaf N`** 之間的**全網狀雙分圖連線**——每一台 Leaf 皆有直連路徑通往每一台 Spine，確保任意兩座機櫃間皆具多條等長等成本路徑，且跨機櫃轉發跳數恆定。

![Leaf-Spine（Folded Clos）二層全互連拓撲](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQHiq-Gq30k70wVWkHVCqSeujO5pK29zk6LXieH6T4Qhhd3cKwf3itGv_Ek&s=10) 資料來源：NAKIVO

* **Clos 網路理論與白牌商用晶片**：`Figure 6.32` 與 `Figure 6.33` 這類多級分層交換網路統稱為 **Clos 網路**（源自 Charles Clos 於 **1953 年**提出的電話交換網路理論）。超大規模營運商常直接以現成商用交換晶片（commodity, off-the-shelf merchant silicon）自研交換器，而不依賴傳統設備商。
* **多路徑路由成為一等公民（First-class citizen）**：
    * **ECMP（Equal Cost Multi Path，`RFC 2992`）**：最簡潔的串流層級（flow-level）方案，沿途交換器於等成本路徑間隨機挑選下一跳。
    * 進階研究更提出更細粒度的串流負載平衡（`[Alizadeh 2014; Noormohammadpour 2018]`）以及將**單一串流內的個別封包**分散至多條路徑的**封包層級多路徑路由**（`[He 2015; Raiciu 2010]`）。

### 3. 核心架構比較與五大演進趨勢（Key Findings & Industry Trends）

#### 3.1 資料中心三大拓撲體系對照

| 比較維度 | 傳統階層式（`Figure 6.31`） | 三層高度互連 Clos（`Figure 6.32`） | 二層 Leaf-Spine（`Figure 6.33`） |
| --- | --- | --- | --- |
| **交換器層數** | 3 層（Tier-1 / Tier-2 / TOR） | 3 層（Core / Aggregation / Access） | **2 層（Spine / Leaf）** |
| **跨機櫃跳數** | 變動且較多 | 變動且較多 | **離開存取層後固定為 2 跳** |
| **跨機櫃容量與容錯** | 上行嚴重收斂瓶頸；單路徑易單點失效 | 多條獨立路徑，高聚合容量（如 400 Gbps）與容錯 | 水平增設 Spine 即可線性擴充容量與容錯 |
| **主要適配流量型態** | 早期南北向流量為主 | 中大型混合流量 | **現代高密度東西向流量為主** |
| **路由機制** | 傳統樹狀轉送＋VLAN 分割 | 預設多路徑（**ECMP** 等） | 預設多路徑（**ECMP**／封包級多路徑／直連光學探索） |

#### 資料中心網路五大現代趨勢

受成本壓縮、虛擬化、物理限制、可管理性、擴展性與客製化驅動，現代資料中心呈現五大關鍵趨勢：

1. **集中式 SDN 控制與自動化管理**：
    * 因整座資料中心隸屬**單一管理組織**，Google、Microsoft、Facebook 等大廠天然適合採用邏輯集中的 SDN 控制（例如第 5.5 節的 **Google Orion** 平台同時管控資料中心與 B4 廣域骨幹），落實「商用交換器資料平面＋軟體控制平面」分離，並結合第 5.7 節的**自動化組態與運作狀態管理**（`[Vahdat 2024]`）。


2. **虛擬化與跨機櫃 VM 無縫遷移（Flat L2 + 類 DNS 目錄 ARP）**：
    * 虛擬機（VM）解耦軟體與硬體，支援 VM 在不同機櫃的實體伺服器間**無縫遷移且維持既有連線**。
    * 標準 Ethernet／IP 不利於跨網段遷移，因此單一管理域的資料中心可將全網視為**單一平面 Layer-2 網路**，並將傳統廣播式 ARP 改造成**類 DNS 目錄查詢系統（directory query system）**——維護「VM IP 位址 ↔ 當前所在實體交換器」的映射，徹底消除大規模 ARP 廣播風暴（`[Mysore 2009; Greenberg 2009b]`）。


3. **極端物理限制下的傳輸與擁塞控制革新**：
    * 資料中心具備**極高頻寬（40／100 Gbps）**與**極低延遲（微秒級 microseconds）**，且交換器緩衝區極小；傳統廣域網 TCP 及其變體難以擴展（丟包恢復與逾時將導致嚴重效能崩潰）。
    * *對應技術*：**資料中心專用 TCP 變體**（如 DCTCP，`[Alizadeh 2010]`）、於標準 Ethernet 上實作 **RDMA（Remote Direct Memory Access）**（`[Zhu 2015; Moshref 2016; Guo 2016]`），以及借重排程理論將**流量排程（flow scheduling）與速率控制（rate control）解耦**（`[Alizadeh 2013; Hong 2012]`）。


4. **硬體模組化、全棧客製化與可用區域（Availability Zones）**：
    * **模組化資料中心（MDC）**：工廠將數十機櫃（多達**數千台主機**）預組於標準 **12 公尺貨櫃**內運抵現場。因不易入內維修，設計遵循**優雅降級（graceful performance degradation）**——元件陸續損壞時降速續行，低於門檻即整只貨櫃汰換。MDC 包含**貨櫃內網路**（便宜商用 GbE 全互連）與難度較高的**跨貨櫃核心網路**（如混合電／光交換架構 `[Farrington 2010]`）。
    * **全棧自研客製化**：雲端巨頭愈來愈傾向從網卡、交換器、路由器、TOR、軟體到協定**全面自建客製**（`[Greenberg 2015; Singh 2015]`）。
    * **可用區域（Availability Zones, AZs）**：由 **Amazon** 率先推行，將獨立資料中心複寫部署於**相距數公里內的鄰近建築**，兼顧交易資料低延遲同步與跨棟容錯（`[Amazon 2014]`）。


5. **能源效率與碳效率（Energy-efficiency & Carbon-efficiency，第 9 版新增焦點）**：
    * 依 `[Goldman 2024]` 估計，**2024 年**全球資料中心耗電量約達 **400 太瓦時（400 TWh）**，佔全球總用電量的 **1% 至 2%**。
    * 受 **AI 應用（含大型語言模型 LLMs）** 龐大算力與資料需求推升，預期本十年底將攀升至全球用電量的 **3% 至 4%**。
    * 產業焦點已由單純的**能源效率**（`[Microsoft 2025]`）升級為**碳效率（carbon-efficiency）**——主動最佳化營運調度以降低整體碳足跡（`[Shenoy 2022]`）。

### 實務意涵、架構權衡與考前筆記速查（Implications & Study Notes）

* **架構演進的系統性權衡（Trade-offs）**：
    * **樹狀低成本 vs. 東西向無阻塞彈性**：傳統三層樹狀架構省線、便於擴充主機總數，卻把跨機櫃通訊鎖死在狹窄上行骨幹上（導致習題 `P33` 中應用必須強制綁定在同一台 Tier-2 底下，無法跨機櫃統計多工共享備援機櫃）；Clos／Leaf-Spine 雖然大幅增加線纜與交換器埠數並需導入 ECMP／SDN，卻換得**固定低跳數、高對分頻寬、路徑容錯與跨機櫃自由調度運算資源**的雲端彈性。
    * **廣播透明性 vs. 大規模擴展**：為讓 VM 任意跨機櫃遷移，資料中心不能靠傳統 L2 廣播 ARP，而必須以集中目錄查詢取代廣播，反映出「**用控制平面目錄狀態換取資料平面扁平化**」的設計哲學。


* **AI 時代的延伸呼應（章節訪談補充）**：針對機器學習與數十萬顆緊密耦合加速器的同步 all-to-all 通訊需求，資料中心網路頻寬密度須較傳統運算／儲存再提升 **1 至 2 個數量級**，推動超低延遲、可預測效能、高可靠性與高能效的新一代設計。

## Retrospective: A Day in the Life of a Web Page Request

### 背景與全棧回顧目的（Background & Objective）

* **核心探討情境**：以一個看似最簡單的日常動作——**學生 Bob 將筆記型電腦插上學校乙太網路交換器，並在瀏覽器輸入並下載 `[www.google.com](https://www.google.com)` 首頁**——揭開「幕後（under the hood）」究竟動員了多少協定彼此接力協作。
* **聚焦目標**：本節偏重實作層面的「如何運作（how / nuts and bolts）」，串聯 **Ethernet、Switch 自學習、DHCP、UDP、IP、ARP、Intra-AS 路由（RIP/OSPF/IS-IS）、BGP、DNS、TCP 與 HTTP**；若欲進一步反思協定設計背後的「為什麼（why）」，教材建議回頭搭配第 4.5 節〈Architectural Principles of the Internet〉閱讀，並可配合章末的 **Wireshark Lab** 觀察真實封包軌跡。

### 網路拓撲與四階段 24 步驟協定流程（Methodology / End-to-End Walkthrough）

#### 場景拓撲與關鍵位址速查

![A day in the life of a Web page request: Network setting and actions](images/6-34.png)

| 網路區域／設備 | IP 位址／網段 | MAC 位址 | 角色與關鍵假設 |
| --- | --- | --- | --- |
| **Bob 的筆電** | 初始無 → 取得 **`68.85.2.101`** | **`00:16:D3:23:68:8A`** | 連至學校乙太網路交換器 |
| **學校網路** | **`68.85.2.0/24`** | — | 隸屬 Comcast 位址區塊內 |
| **學校閘道路由器** | 內網介面 **`68.85.2.1`** | **`00:22:6B:45:1F:1B`** | 兼任本地 **DHCP 伺服器** |
| **Comcast ISP 網路** | `68.80.0.0/13`（見圖） | — | 學校的上游 ISP，代管 DNS 服務 |
| **Comcast DNS 伺服器** | **`68.87.71.226`** | — | 位於 Comcast 網內（非學校網內），假設已快取目標紀錄 |
| **Google 網路／Web 伺服器** | 網段 `64.233.160.0/19`／主機 **`64.233.169.105`** | — | 提供 `[www.google.com](https://www.google.com)`（Port 80） |

---

下圖觀察重點在於**四條帶有編號區間的藍色路徑箭頭**如何依序向外擴張涵蓋範圍：左上角學校區網內的 **`1–7`**（DHCP 取得組態）與 **`8–13`**（準備 DNS 並以 ARP 查詢閘道 MAC）皆止於學校閘道路由器；接著 **`14–17`** 跨越學校進入 `Comcast's network` 抵達右上角的 `comcast.net DNS server (68.87.71.226)`；最後 **`18–24`** 跨出 Comcast 經由 BGP 連入下方 `Google's network` 抵達左下角的 `[www.google.com](https://www.google.com) Web server (64.233.169.105)`。

![A day in the life of a Web page request: Network setting and actions](images/6-34.png)

> **⚠️ 讀書筆記必看（步驟編號對照）**：下方整理同時標註「**`[總步驟]`（小節步驟）**」，方便對照課本與圖示。

#### 四階段 24 步驟完整拆解

##### 階段一：開機入網與取得組態——DHCP、UDP、IP、Ethernet（圖中 `1–7`）

開機插線後，筆電尚無 IP 位址，無法執行任何網路操作，必須先執行 **DHCP**。

* **`[1]`封裝 DHCP 請求**：Bob 筆電 OS 建立 **DHCP request** → 裝入 **UDP**（`Dst Port = 67` DHCP 伺服端、`Src Port = 68` 用戶端）→ 裝入 **IP 資料報**（`Dst IP = 255.255.255.255` 廣播、`Src IP = 0.0.0.0` 因尚未有 IP）。
* **`[2]`Ethernet 廣播封裝**：裝入 Ethernet 訊框，**`Dst MAC = FF:FF:FF:FF:FF:FF`**（廣播給所有接在交換器上的設備）、**`Src MAC = 00:16:D3:23:68:8A`**。
* **`[3]`交換器廣播與自學習**：訊框抵達學校交換器；交換器將廣播訊框轉送至所有輸出埠（包含連接路由器的埠），同時**自學習記下** Bob 筆電 MAC 與所在埠的對應。
* **`[4]`路由器解封裝交付 DHCP**：學校路由器自介面 `00:22:6B:45:1F:1B` 收到訊框 → 取出 IP 資料報（因目的 IP 為廣播位址，須交由本機上層處理）→ 依 UDP 解多工交給路由器內的 **DHCP 伺服器**。
* **`[5]`配發位址並封裝 DHCP ACK**：DHCP 伺服器自學校 CIDR 網段 **`68.85.2.0/24`** 配發 **`68.85.2.101`** 給 Bob，並建立 **DHCP ACK**，一口氣提供四項關鍵參數：
    1. 本機 IP：**`68.85.2.101`**
    2. 本地 DNS 伺服器 IP：**`68.87.71.226`**
    3. 預設閘道路由器 IP：**`68.85.2.1`**
    4. 子網路遮罩／網段：**`68.85.2.0/24`**
        封裝順序：DHCP ACK → UDP → IP → Ethernet（`Src MAC = 00:22:6B:45:1F:1B`、`Dst MAC = 00:16:D3:23:68:8A`）。*（註：課文此處小筆誤將學校網路印成 `"home network"`。）*
* **`[6]`交換器單播轉送**：路由器送出單播訊框至交換器；因交換器在步驟 `[3]` 已透過**自學習（self-learning）**學會 `00:16:D3:23:68:8A` 的位置，這次**僅單播轉送**至 Bob 筆電所在的埠。
* **`[7]`完成主機網路初始化**：Bob 筆電逐層解封裝取得 DHCP ACK，記下自身 IP 與 DNS IP，並將**預設閘道 `68.85.2.1`** 寫入本機 IP 轉送表（凡目的地在 `68.85.2.0/24` 之外的資料報一律交給預設閘道）。*（課文備註：此處精簡示範第 4 章 DHCP 四步驟中的後兩步。）*

##### 階段二：輸入網址、發起 DNS 查詢與 ARP 解析閘道 MAC（圖中 `8–13`）

Bob 在瀏覽器輸入 `[www.google.com](https://www.google.com)`；瀏覽器欲建立 TCP socket 送出 HTTP 請求，但前提是先透過 **DNS** 查出 `[www.google.com](https://www.google.com)` 的 IP 位址。

* **`[8]`封裝 DNS 查詢**：OS 建立查詢 `"[www.google.com](https://www.google.com)"` 的 **DNS query** → **UDP**（`Dst Port = 53`）→ **IP**（`Dst IP = 68.87.71.226`、`Src IP = 68.85.2.101`）。
* **`[9]`遇 L2 缺口——不知閘道 MAC**：因 `68.87.71.226` 不在 `68.85.2.0/24` 內，筆電須將此資料報交給預設閘道 `68.85.2.1`；然而 DHCP 只給了閘道的 **IP**，並未給閘道的 **MAC** → 必須暫停先執行 **ARP**。
* **`[10]`廣播 ARP 查詢**：筆電建立 **ARP query**（目標 IP = `68.85.2.1`）→ 裝入廣播 Ethernet 訊框（`Dst MAC = FF:FF:FF:FF:FF:FF`）→ 交換器廣播至所有設備（含閘道路由器）。
* **`[11]`單播 ARP 回應**：閘道路由器比對目標 IP 與自身介面吻合，建立 **ARP reply**（宣告 `68.85.2.1` 對應 `00:22:6B:45:1F:1B`），裝入單播 Ethernet 訊框（`Dst MAC = 00:16:D3:23:68:8A`）經交換器回送 Bob。
* **`[12]`取得閘道 MAC**：Bob 筆電收到 ARP reply，萃取出閘道路由器 MAC **`00:22:6B:45:1F:1B`**。
* **`[13]`送出 DNS 查詢訊框**：筆電終於將步驟 `[8]` 的 DNS 查詢資料報裝入 Ethernet 訊框——**注意 L3 與 L2 目的不同**：**`Dst IP = 68.87.71.226`**（DNS 伺服器）、**`Dst MAC = 00:22:6B:45:1F:1B`**（學校閘道路由器）——經交換器送達閘道路由器。

##### 階段三：域內路由送達 DNS 伺服器並取回目標 IP（圖中 `14–17`）

* **`[14]`學校閘道轉送至 ISP**：學校閘道路由器取出 IP 資料報，依目的 IP `68.87.71.226` 查轉送表，重新封裝為適合連接 Comcast 的鏈路層訊框，送往 Comcast 網路最左側的邊界路由器。
* **`[15]`Comcast 內部路由轉送**：Comcast 最左側路由器查轉送表轉往 DNS 伺服器；該轉送表由 Comcast 的**域內路由協定（intra-domain protocol，如 RIP、OSPF 或 IS-IS）**以及**域間協定 BGP** 共同填入。
* **`[16]`DNS 查表與回應回程**：DNS 伺服器收到查詢後在資料庫檢索 `[www.google.com](https://www.google.com)`（假設已有來自 `google.com` 權威 DNS 的**快取**），查得 **`64.233.169.105`** → 建立 **DNS reply** → UDP → IP（`Dst IP = 68.85.2.101`）→ 循 Comcast → 學校路由器 → 交換器送回 Bob 筆電。
* **`[17]`解析出 Google IP**：Bob 筆電從 DNS reply 取出 `[www.google.com](https://www.google.com)` 的 IP 位址 **`64.233.169.105`**，至此才真正具備聯繫目標伺服器的條件。

##### 階段四：客戶端與伺服器互動——TCP 三向交握與 HTTP 擷取（圖中 `18–24`）

* **`[18]`建立 TCP Socket 與送出 SYN**：筆電建立 TCP socket 並啟動**三向交握（three-way handshake）**：建立 **TCP SYN**（`Dst Port = 80`）→ **IP**（`Dst IP = 64.233.169.105`）→ **Ethernet**（`Dst MAC = 00:22:6B:45:1F:1B`，閘道路由器）→ 經交換器送出。
* **`[19]`跨 AS 路由（BGP 登場）**：學校、Comcast 與 Google 網路中的路由器依序查表轉送 TCP SYN；其中跨越 Comcast 與 Google 之間的域間鏈路（inter-domain link）之轉送表項目，正是由 **BGP** 協定所決定。
* **`[20]`Google 伺服端受理並回覆 SYNACK**：TCP SYN 抵達 `[www.google.com](https://www.google.com)` → 解多工至監聽 Port 80 的 **welcome socket** → 替 Bob 建立專屬的 **connection socket** → 產生 **TCP SYNACK** → IP（`Dst IP = 68.85.2.101`）→ 封裝為鏈路訊框送往 Google 第一跳路由器。
* **`[21]`建立連線狀態**：TCP SYNACK 沿 Google → Comcast → 學校網路返回 Bob 筆電網卡 → OS 解多工至步驟 `[18]` 建立的 TCP socket → socket 進入 **`connected`** 狀態。
* **`[22]`送出 HTTP GET**：Bob 的瀏覽器建立含目標 URL 的 **HTTP GET** 訊息，寫入 TCP socket 成為 TCP segment 的 payload，再封裝進 IP 與 Ethernet 訊框送往 `[www.google.com](https://www.google.com)`。
* **`[23]`伺服端回傳 HTTP Response**：Google HTTP 伺服器自 TCP socket 讀取 HTTP GET → 建立 **HTTP response** 並將網頁 HTML 內容置於訊息主體（body）→ 寫入 TCP socket 送回。
* **`[24]`瀏覽器渲染網頁**：HTTP 回應穿越 Google、Comcast 與學校網路抵達 Bob 筆電 → 瀏覽器讀取回應、萃取 HTML 並**最終顯示出網頁**。

---

### 跨層協定協作矩陣與封包位址演變（Key Findings & Cross-Layer Synthesis）

#### 全流程協定與五層堆疊對應總表

| 階段與步驟 | 應用層（L5） | 傳輸層（L4） | 網路層（L3） | 鏈路層（L2） | 核心學習／轉送機制 |
| --- | --- | --- | --- | --- | --- |
| **階段一：`1–7`** | **DHCP**（Request / ACK） | **UDP**（Port `68 → 67`） | **IP**（`0.0.0.0 → 255.255.255.255`） | **Ethernet**（去程廣播 `FF:...`／回程單播） | Switch **自學習**、DHCP 寫入預設閘道 |
| **階段二：`8–13`** | **DNS**（Query 備妥待發） | **UDP**（Port `53`） | **IP**（`68.85.2.101 → 68.87.71.226`） | **ARP**（跨 L2/L3，廣播查／單播回）＋Ethernet | ARP 解析同網段**預設閘道 MAC** |
| **階段三：`14–17`** | **DNS**（Query / Reply） | **UDP**（Port `53`） | **IP**＋**RIP / OSPF / IS-IS**＋**BGP** | 各段鏈路層訊框（逐跳重封裝） | 域內轉送表查表、DNS 快取命中 |
| **階段四：`18–24`** | **HTTP**（GET / Response） | **TCP**（Port `80`，SYN / SYNACK / 資料） | **IP**＋**BGP**（Comcast ↔ Google） | 各段鏈路層訊框（逐跳重封裝） | Welcome vs. Connection Socket、BGP 跨 AS 轉送 |

#### 關鍵封包「L3 IP vs. L2 MAC」位址變化比較（高頻考點）

以 Bob 送出 **DNS Query（步驟 `[13]`）** 與 **TCP SYN（步驟 `[18]`）** 為例，最能驗證第 6.4.1 節「**IP 端對端不變、MAC 逐跳改寫**」的黃金原則：

| 封包類型（離開 Bob 筆電時） | Source IP | Destination IP（最終目標） | Source MAC | Destination MAC（下一跳） |
| --- | --- | --- | --- | --- |
| **DHCP Request（`[1–2]`）** | `0.0.0.0` | `255.255.255.255`（廣播） | `00:16:D3:23:68:8A` | `FF:FF:FF:FF:FF:FF`（廣播） |
| **ARP Query（`[10]`）** | —（ARP 目標 IP：`68.85.2.1`） | — | `00:16:D3:23:68:8A` | `FF:FF:FF:FF:FF:FF`（廣播） |
| **DNS Query（`[13]`）** | `68.85.2.101` | **`68.87.71.226`**（Comcast DNS） | `00:16:D3:23:68:8A` | **`00:22:6B:45:1F:1B`**（學校閘道） |
| **TCP SYN / HTTP GET（`[18]`, `[22]`）** | `68.85.2.101` | **`64.233.169.105`**（Google） | `00:16:D3:23:68:8A` | **`00:22:6B:45:1F:1B`**（學校閘道） |


### 實務意涵、簡化假設與考前筆記速查（Implications & Study Notes）

* **分層抽象的工程威力**：
    * 單一「開啟網頁」操作在幕後自動觸發 **10 餘種協定**跨越四個層級與三個獨立自治系統（學校、Comcast、Google）；然而對使用者與瀏覽器開發者而言，**各層介面封裝**完美隱藏了底層複雜度（例如 HTTP 只需寫入 TCP socket，完全不必知道 ARP、Switch 自學習或 BGP 的存在）。
    * 開機初始化的依賴鏈（Bootstrapping Chain）缺一不可：`實體連線 → DHCP（取得 IP/遮罩/閘道 IP/DNS IP）→ ARP（取得閘道 MAC）→ DNS（取得目標伺服器 IP）→ TCP（建立可靠連線）→ HTTP（交換網頁內容）`。任何一環中斷（例如沒取得閘道 MAC 或 DNS 解析失敗），網頁都無法載入。


* **本節刻意簡化之處與現實差異（延伸思考）**：
    1. **DHCP 步數簡化**：真實開機首次連網採四步 **DORA**（`Discover → Offer → Request → ACK`），本節僅展開 `Request` 與 `ACK`。
    2. **DNS 快取假設**：本節假設 Comcast 本地 DNS 已快取 `[www.google.com](https://www.google.com)`；若未快取（如習題 `P31` 或冷啟動環境），本地 DNS 尚需向 **Root → `.com` TLD → `google.com` 權威 DNS** 進行迭代查詢。
    3. **忽略安全與現代傳輸演進**：實務上造訪 `[www.google.com](https://www.google.com)` 會使用 **HTTPS（Port 443）** 並於 TCP 交握後執行 **TLS 1.3** 加密交握（第 8.6 節），或直接改走基於 UDP 的 **HTTP/3（QUIC）**（第 2.2.7 節）；此外，真實網頁還包含多項圖片／腳本物件與可能的 CDN／Anycast 導流。
