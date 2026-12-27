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

![CSMA 傳播延遲碰撞](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRzlJp2fKPVcchJ9UV6J3GwYDr8pkVrZTsEeVeOMxQ7DFmoTacrr7_9Er-9&s=10) 資料來源：www.cs.umd.edu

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


下圖觀察重點為左側頭端 **`CMTS`** 與右側住家 **`cable modems`** 之間的兩條寬箭頭：上方 **`Downstream channel i`** 攜帶標示區間 $[t_1, t_2]$ 的 **`MAP frame`**；下方 **`Upstream channel j`** 在時間段 $[t_1, t_2]$ 則清楚切分為兩區——前段為競爭申請用的 **`Minislots containing minislot request frames`**，後段為保證無碰撞的 **`Assigned minislots containing cable modem upstream data frames`**。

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