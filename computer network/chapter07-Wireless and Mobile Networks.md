# Wireless and Mobile Networks

## Introduction

### 背景、產業規模與學習策略轉向（Background & Objective）

* **無線與行動網路的爆發性成長（第 7 章開篇數據）**：
    * **用戶規模反轉**：2008 年時，固定（有線）寬頻與無線寬頻的網際網路訂戶數大致相當；到了 **2025 年**，連網的**無線訂戶數已是有線訂戶數的 5 倍**。
    * **流量佔比主導**：依據 `[Statista Mobile 2025]` 估計，2025 年約有 **60%** 的網站流量流向行動裝置（相較於固定裝置）。
    * **萬物連網與第四次工業革命**：無線存取提供隨時隨地、免線材束縛的連網能力，應用已從手機、筆電延伸至遊戲機、家電、保全系統、手錶、眼鏡、汽車與穿戴式衣物，推動整合實體與數位世界的「**第四次工業革命**」（網宇實體系統 cyber-physical systems，`[Schwab 2016]`）。

### 無線網路四大核心元素與運作架構（Methodology / Architecture）

本節屬無線網路高層次架構抽象（無受控實驗樣本），刻意保持一般性以同時涵蓋 **5G 行動網路**、**WiFi 區域網路（WLAN）** 以及 **Bluetooth、IoT 等隨意網路（ad hoc networks）**。

#### 無線網路四大共通元素

![Elements of a wireless network](images/7-1.png)

1. **無線存取網路（Wireless Access Networks）**：
    * 位於整體網路最外圍的「邊緣（edge）」，透過無線電通道將終端裝置接入更大的網路。
    * 性質近似第 6 章的區域網路（LAN）：地理範圍有限、由單一服務供應商控制、主要提供**鏈路層服務**。
    * *各領域專稱*：行動通訊網路稱為 **RAN（Radio Access Network，無線電存取網路）**；WiFi 網路稱為 **WLAN（Wireless Local Area Network，無線區域網路）**。


2. **無線核心網路（Wireless Core Network）**：
    * 由位於供應商存取網路與外部網際網路之間的伺服器、儲存設備、路由器與（通常為有線的）鏈路組成；地理上可分散部署（部分與存取基礎設施共置、部分位於遠端資料中心）。
    * 負責兩大平面服務：**控制與管理平面**（使用者與裝置身分識別、行動性管理、存取安全管理），以及**資料平面**（在存取網裝置與大型網際網路間雙向轉送資料報）。
    * **關鍵差異**：4G／5G 行動網路擁有明確且由電信商維運的**專屬無線核心網路**（7.4 節）；**WiFi 則沒有對應的無線核心網路**——企業直接沿用既有的有線 LAN 基礎設施，將 WiFi 視為企業網路內另一種鏈路層技術。


3. **無線裝置（Wireless Devices）**：
    * 包含智慧型手機、平板、筆電，以及感測器、家電等 IoT 裝置；如同有線主機，負責託管並執行應用程式，並附著於無線存取網路。
    * **關鍵觀念辨析**：無線裝置**不一定具備行動性（may or may not be mobile）**（例如固定於牆面的無線溫溼度感測器屬無線但不移動）。


4. **基地台（Base Station）**：
    * 可說是無線網路中**最重要且最獨特**的元件，**在有線網路中沒有對應物**。負責向與其關聯的多台無線裝置收發封包，所有進出網際網路的封包皆經由基地台轉送。
    * **「關聯（Associated）」的兩項必要條件**：
        1. 裝置位於該基地台的無線通訊覆蓋距離內；
        2. 裝置與基地台已完成協定互動，確立由該基地台擔任裝置與外部網際網路間的封包中繼站。

    * **上下行通道方向術語**：
        * 基地台 → 關聯裝置：**下行鏈路（downstream / downlink channel）**。
        * 關聯裝置 → 基地台：**上行鏈路（upstream / uplink channel）**。

    * **跨標準專有名詞對照**：
        * **5G 網路**：**`gNodeB`（縮寫 `gNB`）**，即 *Next Generation Node B*。
        * **4G 網路**：**`eNodeB`（縮寫 `eNB`）**，即 *evolved Node B*。（作者幽默指出這兩個 3GPP 縮寫堪稱網路界最不直覺的術語，因此課文多直稱 *base station*。）
        * **WiFi 網路**：**`Access Point`（縮寫 `AP`，存取點）**。


下圖以 **5G 服務導向架構**具體呈現上述四個元素的分層對應關係（細部控制平面功能如 `AMF`、`SMF`、`UDM` 將於下面章節展開，本節請先聚焦底層四段主幹）。觀察重點由左至右為：**`5G UE`**（無線裝置）→ 經無線電鏈路連至 **`gNB / NG-RAN`**（基地台／無線存取網路）→ 進入中央 **`Core`**（上方為控制平面 `Control Plane Function Group`，下方灰色方塊 **`UPF`** 負責資料平面轉送）→ 最右側接往 **`Data Network`**（外部網際網路）。

![5G 無線裝置、gNB/RAN 與核心網架構對應](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSamh7Z8d5YEMVEEaZzZElOh0hcr9Vgg67OK8hgCONw5xBdBLp63ZfCawmP&s=10) 資料來源：iT 邦幫忙::一起幫忙解決難題，拯救IT 人的一天

4G／5G 在存取網（`NG-RAN`）與外部網路（`Data Network`）之間明確獨立出具備控制與資料雙平面的**無線核心網路**，而 WiFi 則省略該層專屬核心、直接銜接企業現有有線網路。


#### 運作模式分類與換手機制

* **基礎設施模式（Infrastructure Mode）vs. 隨意網路（Ad Hoc Networks）**：
    * **基礎設施模式**：無線裝置與基地台建立關聯，由基地台背後的網路基礎設施統一提供位址指派（如 DHCP）、身分與存取權限管理及路由等傳統網路服務。
    * **隨意網路（Ad Hoc）**：不存在可供連接的網路基礎設施與基地台，所有無線裝置必須**自我組織（self-organize）**，自行協作提供路由、位址指派與類 DNS 名稱轉譯等功能（延伸閱讀 `[Mohapatra 2004]`）。
    * *代表技術歸屬*：**WiFi** 同時支援基礎設施與隨意兩種模式（但第此章預設討論具 AP 基地台的基礎設施模式）；**Bluetooth（藍牙）** 則是**純粹的隨意網路**範例。

下圖清楚對照 **`Infrastructure Mode`**（左）與 **`Ad-hoc Mode`**（右）的通訊拓撲差異。觀察重點在於節點 `A`、`B`、`C` 之間無線閃電線段的連接方式：左側所有裝置皆須以中央 **`AP`** 為中繼樞紐交換資料並對外連網；右側移除了 `AP` 與基礎設施，`A`、`B`、`C` 直接兩兩互連並自我協作完成轉送。

![基礎設施模式與隨意網路拓撲對比](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRcTRZFlVdRzdDW9qpT8SXI7n6xyrj4Vm-kF7QlJIr1i2wYPQwhUGT4GjU&s=10) 資料來源：ResearchGate

* **換手／交遞（Handoff / Handover）與行動性三大核心問題**：
    * 當行動裝置移出原本基地台的訊號範圍並進入另一基地台範圍時，必須切換其接入大型網路的附著點（變更關聯的基地台），此過程稱為 **handoff** 或 **handover**。
    * 裝置可自由移動引發三項貫穿第 7.5 節的核心難題：
        1. **位置追蹤（Location）**：裝置持續移動時，網路如何定位其當前所在處以正確轉送封包？
        2. **動態定址（Addressing）**：裝置可能現身於眾多不同網段，位址應如何規劃與處理？
        3. **連線延續（Session Continuity）**：若換手發生於進行中的 **TCP 連線**或**語音／視訊通話**期間，如何即時重導資料報確保連線不中斷？


##  核心體系比較與跨架構對照

#### 三大代表無線網路架構對照表

| 比較維度 | 4G／5G 行動網路（Cellular） | WiFi（802.11 WLAN） | Bluetooth（7.6 節預告） |
| --- | --- | --- | --- |
| **無線存取網名稱** | **RAN**（Radio Access Network） | **WLAN**（Wireless LAN） | WPAN／Piconet（無存取基礎設施） |
| **基地台名稱** | 5G：**`gNodeB (gNB)`**；4G：**`eNodeB (eNB)`** | **`Access Point (AP)`** | **無基地台** |
| **運作模式** | 基礎設施模式（Infrastructure mode） | 支援兩種模式（本章預設為**基礎設施模式**） | **純隨意網路（Purely ad hoc）** |
| **專屬無線核心網路** | **有**（電信商建置 4G／5G Core，管理身分、行動性與安全） | **無**（直接共用企業有線 LAN 基礎設施） | **無**（由節點自行組織） |
| **無線電覆蓋尺度（對照 1.2 節）** | 廣域（數十公里） | 區域（十至數百公尺） | 極短距（一至數十公尺） |

#### 無線存取網路 vs. 無線核心網路職責邊界

| 比較項目 | 無線存取網路（RAN / WLAN） | 無線核心網路（Wireless Core Network） |
| --- | --- | --- |
| **空間位置** | 網路最外圍邊緣（Edge） | 介於存取網路與外部網際網路之間（可分散於多地資料中心） |
| **是否包含終端使用者裝置？** | **是**（無線裝置附著於存取網路） | 否 |
| **是否包含無線電鏈路？** | **是**（第一跳無線電通道連結裝置與基地台） | 否（核心內部通常採用**有線**鏈路） |
| **是否直接銜接大型網際網路？** | 否（須經由核心網路或企業骨幹轉接） | **是**（資料平面雙向轉送資料報至外部網際網路） |
| **主要職責層級** | 鏈路層服務與第一跳無線通訊 | 高層控制／管理平面（身分、行動性、安全）＋資料平面轉送 |

### 結論、實務意涵與考前筆記速查（Implications & Study Notes）

* **架構思維與工程啟發**：
    * **「無線（Wireless）」不等於「行動（Mobile）」**：兩者雖常並提，卻屬於不同維度的工程問題——無線聚焦於「克服空氣介質的衰減、干擾與共享通道」（7.2–7.3 節），而行動性聚焦於「跨基地台換手時的身分轉移、定位與連線不中斷」（7.4–7.5 節）。
    * **基礎設施集中化 vs. 自組網自治權衡（Trade-offs）**：基礎設施模式藉由基地台與核心網路分攤路由、定址、認證等重擔，讓終端裝置得以輕量化、省電並具備廣域連通能力；隨意網路（如 Bluetooth）雖免除基礎設施建置成本並適合短距隨插即連，卻必須把協調、定址與路由責任下放給終端節點自身。

## The Physical Layer in Wireless Networks

### 背景與實體層研究動機（Background & Objective）

* 前幾章（第 2–6 章）幾乎避開實體層細節，僅靠位元傳輸率、位元錯誤率（BER）與傳播延遲等少數抽象指標便足以理解有線網路。但在無線網路中，底層無線電通道的物理限制直接支配了上層 MAC 協定、排程、功率控制與吞吐量上限，**無法被輕易抽象隱藏**。
* **本節探討視角**：採**計算機科學（CS）的直覺視角**（而非傳統電機工程的繁複數學推導），依循「由下而上」邏輯拆解兩大核心議題：
1. **無線通道的物理本質（7.2.1）**：電磁波參數、功率頻譜密度與頻寬、雜訊與夏農容量上限、路徑損耗、隱藏終端、多重路徑、MIMO／波束成形，以及頻譜監管制度。
2. **從位元到波形的轉換（7.2.2）**：實體層編碼、基礎調變（ASK／FSK／PSK）、高階星座圖調變（QPSK／QAM），以及因應通道變動的**自適應調變（Adaptive Modulation）**。


### 無線通道物理特性與調變編碼機制（Methodology / Physical Mechanisms）

本節屬通訊物理模型與訊號調變原理（無受控實驗樣本），依教材脈絡分為四大技術模組。

#### 電磁波基礎、頻寬定義與夏農容量

* **電磁波產生與五大特徵**：傳送端天線中隨時間變動的電流會輻射出電磁（無線電）波，以接近**光速 $c \approx 3 \times 10^8\ \text{m/s}$** 傳播，並在接收端天線感應電流。主要特徵包含：

    ![Electromagnetic wave: amplitude, wavelength, and phase](images/7-2.png)
    * **振幅（Amplitude）**：波形在特定時空點的高度。
    * **波長（Wavelength, $\lambda$）**：相鄰兩波峰間的空間距離（由頻率與光速決定：$\lambda = c / f$）。
    * **週期（Cycle time）**：相鄰兩波峰間的時間間隔。
    * **頻率（Frequency, $f$）**：週期的倒數（$1 / \text{cycle time}$），單位為赫茲（Hz）；例如 $1\ \text{MHz} = 10^6\ \text{cycles/sec}$。
    * **相位（Phase）**：截至時間 $t$ 所涵蓋的週期比例，以振幅為零且遞增的時刻為參考點，記為 **$0^\circ$ 至 $360^\circ$**（例如走過 75% 週期即為 **$270^\circ$**）。


* **功率、功率頻譜密度（PSD）與頻寬**：
    
    ![(a) Signal power spectral density, (b) signal bandwidth (idealized)](images/7-3.png)

    * **功率（Power）**：發射端注入電磁波的單位時間能量（訊號強度），無線網路常用線性單位 **毫瓦（mW）**（電機工程常改用對數單位 **dBm**，即相對於 1 mW 的對數比）。
    * **功率頻譜密度（Power Spectral Density, `Figure 7.3(a)`）**：真實訊號能量不會只集中於單一頻率，而是以載波頻率（carrier frequency）為中心分布在一段頻率區間（課本範例載波為 `1 GHz`）。
    * **無線電訊號頻寬（Bandwidth, `Figure 7.3(b)`）**：訊號所佔據的頻率範圍寬度，單位為 **Hz**（例如 WiFi Channel 6 佔用 **22 MHz** 寬的通道；*註：課文此處將起訖頻率誤印為 `2.427 and 2.429 GHz`（僅差 2 MHz），實際 Channel 6 中心頻率為 2.437 GHz，22 MHz 涵蓋 2.426–2.448 GHz*）。
    * **關鍵辨析（Hz vs. bps）**：實體層的 **bandwidth（Hz）** 與網路常說的「鏈路傳輸速率（bps）」意義不同；一般而言頻寬越大可達位元率越高（例如 802.11n：**20 MHz** 最高 **72.2 Mbps**，**40 MHz** 最高 **150 Mbps** `[Intel 2024]`），但實際速率還取決於 SNR 與調變方式。


* **雜訊來源、SNR 與夏農容量定理**：

    ![Original signal, noise, and noisy received signal](images/7-4.png)
    * **三大雜訊來源**：
        1. **干擾發射器（Interfering transmitters）**：如免執照 `2.4–2.5 GHz` 頻段內未協調運作的鄰近 WiFi、Bluetooth、Zigbee（802.15.4）、嬰兒監視器與車庫門遙控器（*「一個人的網路傳輸，就是別人的雜訊」*）。
        2. **電磁輻射源（EM radiators）**：電動馬達、屏蔽不佳的舊式微波爐。
        3. **熱雜訊與電子雜訊（Thermal and electronic noise）**：收發端電子元件的自然熱波動與硬體不完美性。


    * **訊噪比（Signal-to-Noise Ratio, SNR）**：

        $$\text{SNR (dB)} = 10 \log_{10}\left(\frac{\text{received signal power}}{\text{noise power}}\right)$$


        * $\text{SNR} = 0\ \text{dB}$ 表示訊號功率等於雜訊功率。
        * 實務最低門檻：**WiFi** 約 **20 dB**（`[Meraki 2023]`）；**LTE** 依調變方式介於 **-5 至 18 dB**（`[Rohde and Schwarz 2013]`）。


    * **夏農容量定理（Shannon's Capacity Theorem）**：給定通道頻寬 $B$（Hz）與線性訊噪功率比（如 mW/mW），通道無誤傳輸速率的理論上限 $C$（bps）為：

        $$C = B \log_2\left(1 + \frac{\text{received signal power}}{\text{noise power}}\right)$$


        * **兩大推論**：(1) 固定 SNR 下，容量 $C$ 隨頻寬 $B$ **線性成長**；(2) 在高 SNR 區間，繼續提升 SNR 的收益遞減，因容量只呈對數（次線性 sublinear）增加。

#### 傳播損耗、隱藏終端與多重路徑效應（Characteristics of wireless channels）

* **路徑損耗／衰減（Path Loss / Attenuation）**：

    ![Free space path loss decreases according to the square of the distance between transmitter and receiver](images/7-5.png)

    * 在自由空間無遮蔽視距（LoS）下，接收與發射功率比遵循**距離與頻率的平方反比律**：

        $$\frac{P_{\text{received}}}{P_{\text{transmitted}}} \propto \frac{1}{(fd)^2}$$


    * *幾何直覺*：能量分布於半徑 $d$ 的球面上，距離變為 $2d$ 時面積放大 4 倍、$3d$ 時放大 9 倍。
    * *環境路徑損耗指數*：自由空間空氣為 **2**；戶外都會環境約 **3**；建築物室內達 **4 或更高**。
    * *頻率對覆蓋的衝擊*：若將同等頻寬通道從 **5 GHz** 移至 **50 GHz**（頻率 10 倍），接收功率將驟降為 **$1/100$**！因此低頻（kHz）適合遠距低速（如無線電導航），高頻（GHz）適合短距高速（WiFi、行動網路）。


* **隱藏終端問題（Hidden Terminal Problem）**：節點 A 與 B 互聞、B 與 C 互聞，但 **A 與 C 彼此聽不到對方**，各自偵測通道閒置後同時傳給 B，在 B 處發生碰撞。兩大成因為：**（1）路徑損耗**使接收功率跌破偵測門檻（`Figure 7.6(a)`）；**（2）實體障礙物阻隔**（`Figure 7.6(b)`）。此現象直接促使 7.3 節 WiFi CSMA/CA 引入 RTS/CTS 預約機制。

    ![Hidden terminals: A and B can hear each other, B and C can hear each other, but A and C cannot hear each other](images/7-6.png) Figure 7.6`

* **多重路徑傳播與同調時間（Multipath & Coherence Time）**：
    * 訊號除了沿直接**視距（Line-of-Sight, LoS）**抵達外，也會經建築物、樹木等障礙物反射，因路徑較長而稍晚到達接收端（），使單一脈衝在時間上被拉散並引發**多重路徑衰落（multipath fading）**。

        ![(a) Line-of-sight (LoS) signal; (b) LoS and reflected signal reception](images/7-7.png)

    * **同調時間（Coherence time）**：為了不讓前一脈衝的所有多重路徑反射波與下一脈衝的 LoS 主波在接收端重疊混雜，傳送端在兩次訊號變化之間必須保留的**最小時間間隔**，進而限制了最大位元傳輸率。

        ![Multipath reflections determine coherence time](images/7-8.png)


#### 多天線技術：MIMO、波束成形與 MU-MIMO

2000 年代初起，無線系統由單收發天線演進為 **MIMO（Multiple-Input, Multiple-Output）**。$N$ 根接收天線粗估即可取得 $N$ 倍接收功率，更關鍵的是透過兩種截然不同的方式將「多重路徑」化敵為友：

![Simple MIMO (a) spatial diversity, (b) spatial multiplexing](images/7-9.png)

1. **MIMO 空間分集（Spatial Diversity，`Figure 7.9(a)`）**：將**同一份資訊的冗餘副本**經不同物理路徑傳送（即使手機天線僅相距數公分，各路徑通道條件仍差異顯著），接收端合併多份訊號以對抗多重路徑衰落、**最大化訊號強度並壓低誤碼率**。
2. **MIMO 空間多工（Spatial Multiplexing，`Figure 7.9(b)`）**：由多根發射天線**平行傳送多條不同資料串流**（如 $x_1$、$x_2$）；每根接收天線收到空間中疊加的混合訊號（例如上方接收天線收到 $y_1 = H_{1,1}(x_1) + H_{2,1}(x_2)$），再依各路徑通道響應 $H_{i,j}$ 解算還原，大幅**倍增吞吐量**。


下圖對應教材 `Figure 7.7`（多重路徑反射）與 `Figure 7.9(b)`（MIMO 空間多工）的結合概念。觀察重點為左側 5G 基地台多天線同時發出三條獨立資料流（`DATA 1` 青色直達視距、`DATA 2` 粉紅與 `DATA 3` 黃色分別經由建築障礙物反射），抵達右側手機接收端後再重新解算重組為完整資料。

![MIMO 空間多工與多重路徑示意](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRh_jLAU3wByQRgzi146w_hopqPaFGoJoR3mY9O-qNat9XPvABndtCLHEc&s=10) 資料來源：AmiNext

圖中清楚體現 MIMO 空間多工如何將原本令人頭痛的建築物反射路徑，轉化為可平行傳輸多條獨立串流的額外空間維度。


* **波束成形（Beamforming）**：運用天線陣列動態調整各發射天線的**相位與振幅**，在目標使用者方向形成**建設性干涉（constructive interference）**、在其他方向形成**破壞性干涉（destructive interference）**，聚焦出可追蹤移動使用者的定向無線電波束。四大效益包含：
    1. **增強訊號強度**：提高目標用戶速率與連線可靠度。
    2. **降低干擾**：減少訊號洩漏至無關方向。
    3. **擴大覆蓋範圍**：改善覆蓋邊緣連線品質。
    4. **提升系統容量**：更有效利用頻譜以同時服務更多用戶。


* **SU-MIMO vs. MU-MIMO（Massive MIMO）**：
    ![alt text](images/7-10.png)
    * **SU-MIMO（Single-user MIMO）**：多天線僅對單一裝置傳輸（如 WiFi AP 常見 2–4 根天線）。
    * **MU-MIMO（Multi-user / Massive MIMO）**：行動基地台將天線陣列劃分為多組子集合，結合空間分集與波束成形**同時**對多位使用者傳輸；現代 5G 基地台陣列可配備高達 **64 個**波束成形發射元件與相近數量的接收元件（`[Ericsson 2024; Samsung 2021]`）。

下圖以電子控制主動式相位陣列天線說明 **Beamforming** 如何單純透過調整「天線間相位偏移」來塑造並偏轉主波瓣方向。觀察重點由左至右的變化：左側單一天線元件呈現**無指向性**均勻輻射；中央改用 **4 個天線元件**且相鄰相位偏移為 **`0 度`** 時，能量集中於 **`0 度方位角`** 形成窄主波瓣；右側維持相同硬體但將相鄰元件相位偏移改調為 **`90 度`** 時，主波瓣即動態轉向 **`-30 度方位角`**。

![相位陣列天線波束成形示意.](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ1qOwi0EBl1yBdyySYW0-DDUJmTyv3XxcL4PZD8-lmQSPhzzxECegVi9u4&s=10) 料來源：CTIMES: 電子產業社群平台- 元件、次系統、自動控制

這正呼應對波束成形的定義：無須機械轉動天線，只要動態控制陣列相位與振幅即可鎖定移動中的使用者。


#### 實體層編碼與數位調變：從位元、符號到波形（ Coding and Modulation: from bits to symbols to waveforms）

* **收發管線與實體層編碼**：

    ![Major steps in physical-layer transmission and reception](images/7-11.png)

    * 鏈路層交付位元 → **實體層編碼（Coding）** → **調變（Modulation：位元分組為符號並轉成電磁波形）** → 無線通道 → 接收端解調還原符號與位元交回鏈路層。
    * **實體層編碼定位**：藉由附加冗餘位元保護資料抵抗雜訊；這些冗餘位元是**額外加在鏈路層 CRC／Checksum 之上**的——實體層對待鏈路層的 CRC 位元與一般資料位元完全相同，同樣會一併加上實體層保護編碼。


* **三種基礎載波調變**：分別改變電磁波的振幅、頻率或相位來代表 `0` 與 `1`（頻率與相位偏移的精準偵測仰賴**收發端時脈嚴格同步**）：

    ![Amplitude, frequency, and phase modulation](images/7-12.png) Figure 7.12

    * **ASK（Amplitude Shift Keying / 振幅調變）**：以不同離散振幅代表位元（如課本範例以振幅 `0` 代表 `0`、振幅 `1` 代表 `1`）。
    * **FSK（Frequency Shift Keying / 頻率調變）**：以兩種不同載波頻率代表 `0` 與 `1`。
    * **PSK（Phase Shift Keying / 相位調變）**：以相差 **$180^\circ$** 的兩種相位代表 `0` 與 `1`（例如時段起點為零且遞增代表 `0`、零且遞減代表 `1`）。

下圖對應 `Figure 7.12`，並列比較相同二進位位元串 **`0 1 0 0 1 1 0 1 0 0`** 在三種基礎調變下的波形變化。觀察重點為三個橫向時間軌道的對應特徵：**`(a) FSK`** 在位元 `1` 區間震盪頻率變密；**`(b) ASK`** 在位元 `1` 區間波峰振幅拉高（註：課本範例以振幅 0/1 區分，本圖以低/高振幅區分，核心原理一致）；**`(c) PSK`** 則於 `0` 與 `1` 交界處呈現明顯的 $180^\circ$ 相位反轉跳變。

![FSK、ASK 與 PSK 調變波形](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQbphduYyB5sDwBuFGwG_AMAL-C5-TWfBroayKXpJI3vB8oDtIIal8fYKQ&s=10) 資料來源：翻轉工作室

* **多符號調變：QPSK 與 QAM**：
    * **QPSK（Quadrature Phase Shift Keying）**：每 **2 bits** 組成 1 個符號（`00`, `01`, `10`, `11`），以**相同振幅**搭配 4 個間隔 $90^\circ$ 的相位（**`45°`、`135°`、`225°`、`315°`**）表示。因符號率僅為位元率的一半，留給硬體處理每個符號的時間更充裕。
        ![Quadrature Phase Shift Keying (QPSK)]()

        ![QPSK constellation diagram—four symbols represented by four signal waveforms that have four different phases and identical amplitudes]()
    
    * **星座圖（Constellation Diagram，）**：平面座標上每個符號點以**至原點距離代表振幅**、以**自東方（3 點鐘方向）逆時針角度代表相位**。

        ![it encodings for 4-QAM, 16-QAM, 64-QAM, constellations (for WiFi)]()
        
    * **QAM（Quadrature Amplitude Modulation）**：**同時調變振幅與相位**。前置數字即符號總數：**4-QAM**（實質同 QPSK，2 bits/symbol）、**16-QAM**（4 bits/symbol）、**64-QAM**（6 bits/symbol）、**256-QAM**（8 bits/symbol，常見於 4G/5G 與 WiFi）；更高階的 **1024-QAM** 與 **4096-QAM** 則已應用於 **WiFi-6 與 WiFi-7** 標準。
    * **雜訊導致符號誤判**：在 16-QAM 中傳送 `"1111"` 時，雜訊與量測誤差會使接收點散布於目標周圍；一旦偏移幅度大到**更靠近相鄰符號 `"1011"`**，接收端就會誤判為 `"1011"` 而造成符號錯誤。

        ![Transmitted versus received 16-QAMmodulated signals]()

* **自適應調變與關鍵門檻（Adaptive Modulation）**：
    * 高階 QAM 星座點更密集，容錯邊距縮小，在雜訊干擾下誤碼率（BER）急遽攀升。因此收發雙方必須協調量測並回報 SNR／BER，**動態挑選契合當前通道條件的調變方式**。
    * 原文決策規則（在要求 **$\text{BER}$ 低於 $10^{-4}$** 的前提下追求最高速率）：
        ![SNR versus BER for 4-QAM, 16-QAM, and 64-QAM]()
        * **$\text{SNR}$ 小於 `13 dB`** → 採用 **4-QAM**
        * **$\text{SNR}$ 介於 `13` 至 `17 dB`** → 採用 **16-QAM**
        * **$\text{SNR}$ 大於 `17 dB`** → 採用 **64-QAM**

### 頻譜配置體系與關鍵技術對照（Key Findings & System Hierarchy）

#### 無線電頻譜監管

無線電頻譜涵蓋 **`3 Hz` 至 `3 THz`**，屬國家資產並由各國政府監管（聯合國 **ITU** 僅負責跨國協調而不直接監管），分為兩大類：

    * **執照頻譜（Licensed spectrum）**：須獲政府核發執照（常經拍賣創造數百億至數千億美元標金，如美、英、印），為商業行動通訊主力，營運商須藉資費回收高昂標金與基地台建設成本。
    * **免執照頻譜（Unlicensed spectrum）**：個人與機構免執照即可使用（如 WiFi、Bluetooth、家電），但須遵守發射功率上限，且網路協定必須自行處理多方未協調干擾。
    * **頻譜共享前沿**：為紓解執照頻譜稀缺與高價，現正發展如美國 **3.5 GHz CBRS**（無海軍雷達佔用時開放基地台使用）及動態偵測閒置頻段的**認知無線電（cognitive radio，`[Parvini 2023]`）**。

美國常見無線網路頻譜，非窮舉；其他國家頻段略有差異:

| 頻譜名稱（通稱） | 網路類型 | 執照（L）／免執照（U） | 課文備註與特性 |
| --- | --- | --- | --- |
| **`2.4 GHz`（2.40–2.49 GHz）** | WiFi, Bluetooth, Zigbee | **U** | WiFi: 802.11 b/g/n/ax（7.3.2 節）；Bluetooth（7.6.1 節） |
| **`5 GHz`（5.17–5.83 GHz）** | WiFi | **U** | 802.11 a/h/n/ac/ax（7.3.2 節） |
| **`6 GHz`（5.9–7.12 GHz）** | WiFi | **U** | 802.11 ax/be（7.3.2 節） |
| **低於 `1 GHz`（行動 low-band）** | Cellular | **L** | 2G/3G/4G/5G；覆蓋遠（數十英里），速率較低（**50–250 Mbps**） |
| **`1.8 GHz, 3.3–3.8 GHz, 6 GHz`（行動 mid-band）** | Cellular | **L** | 2G/3G/4G/5G；**甜蜜點（sweet spot）**，平衡距離（約 **5 英里**）與速率（**100–900 Mbps**） |
| **`3.5 GHz` CBRS** | Cellular | **L / U** | Citizens Broadband Radio Service，亦稱 **「Private 5G」**（與海軍雷達共享） |
| **`26, 40, 50, 66 GHz`（行動 high-band）** | Cellular | **L** | 5G **毫米波（mmWave）**；極短距（小於 1 英里），極高速（上限達 **3 Gbps**） |
| **`915 MHz`（902–928 MHz）** | LoRa (IoT) | **U** | 詳見 7.6.3 節 |

#### 核心技術體系比較：MIMO 兩大模式與 QAM 階數演進

| 技術比較項目 | 核心運作方式 | 達成目標 | 適用條件／權衡 |
| --- | --- | --- | --- |
| **MIMO 空間分集** | 多路徑傳送**冗餘相同**資訊並於接收端合併 | **對抗多重路徑衰落、提升強度、降 BER** | 犧牲平行容量換取高可靠度 |
| **MIMO 空間多工** | 多天線平行傳送**不同**串流，依通道矩陣解算 | **倍增總吞吐量** | 需較佳 SNR 與可分辨的獨立空間路徑 |
| **低階調變（4-QAM / QPSK）** | 4 符號、**2 bits/symbol**（僅調相位） | **強抗雜訊、低 BER** | 適用低 SNR（低於 13 dB）、遠距覆蓋 |
| **中階調變（16-QAM）** | 16 符號、**4 bits/symbol**（調振幅＋相位） | 平衡速率與誤碼率 | 適用中等 SNR（13–17 dB） |
| **高階調變（64 / 256 / 1024 / 4096-QAM）** | 6 / 8 / 10 / 12 bits/symbol | **極致頻譜效率與高吞吐量** | 星座點密集、對雜訊極敏感，需高 SNR（64-QAM 需高於 17 dB） |

### 4. 結論、工程權衡與考前筆記速查（Implications & Study Notes）

* **貫穿無線網路設計的四大物理權衡（Trade-offs）**：
1. **頻率高低 vs. 覆蓋距離**：依 $1/(fd)^2$ 平方反比律，高頻（如 5G 毫米波）雖擁大片可用頻寬 $B$ 帶來極高夏農容量，卻面臨劇烈衰減與穿牆困難；低頻覆蓋廣但頻寬窄，因此 5G 必須以**低／中／高三頻混搭**部署。
2. **頻寬擴充 vs. 功率拉升**：依夏農定理 $C = B \log_2(1 + S/N)$，增加頻寬 $B$ 帶來線性回報，而高 SNR 下拉高發射功率僅有對數回報（還伴隨耗電與鄰區干擾），因此歷代 WiFi 與 5G 極力爭取更寬通道（如 6 GHz 頻段與通道聚合）。
3. **吞吐量 vs. 抗噪可靠度**：高階 QAM 在近距離高 SNR 時飆速，但在訊號衰減時會引發嚴重誤碼重傳；自適應調變讓鏈路在「快」與「穩」之間動態切換。
4. **單機控制 vs. 跨層保護**：實體層編碼保護的是整串包含 L2 CRC 在內的位元，與鏈路層 ARQ 形成互補，盡可能在第一跳就地抑制無線誤碼。

