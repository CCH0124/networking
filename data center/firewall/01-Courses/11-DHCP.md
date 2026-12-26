# DHCP

### 研究背景與核心目的（Background & Objective）

* **背景脈絡**：在現代企業網路中，大量終端電腦、行動裝置與網路電話（VoIP Phones）頻繁接入或移動於不同網段之間；若由管理員逐台手動配置靜態 IP 位址，不僅耗費大量維運工時，更極易因人為輸入疏失引發 IP 衝突或閘道設定錯誤。


* **欲解決之核心問題 / 技術缺口：**：
    * 集中化自動化網路參數派發：透過應用層（OSI Layer 7）的客戶端-伺服器（Client-Server）協定 DHCP，在終端連網時自動動態分配 IP 位址、子網路遮罩（Subnet Mask）、預設閘道（Default Gateway）、DNS 伺服器、網域名稱與 WINS 伺服器等完整組態。
    * 位址池回收再利用與跨子網延伸：藉由租約（Lease）機制回收離線設備的閒置位址以節省總 IP 消耗，並利用 DHCP Relay（中繼代理） 突破廣播封包無法跨越第三層路由器的限制，實現多子網段集中配發管理。


### 協定架構與通訊機制（Methodology / Protocol Architecture）

![alt text](images/11-1.png)

如上圖所示，FortiGate 防火牆在 FortiOS 中具備完整的 DHCP 實作能力，可依據介面位置同時扮演 DHCP Server（伺服器）、DHCP Client（用戶端） 與 DHCP Relay Agent（中繼代理） 三種網路角色。

#### 底層傳輸與 DORA 四向交握協定機制

* 傳輸層埠號規範：DHCP 採用無連線的 UDP 協定傳輸，其中伺服器端固定監聽 UDP Port 67，用戶端則固定使用 UDP Port 68 接收回應。
* DORA 四階段互動流程（Discover → Offer → Request → Acknowledgement）
    1. DHCPDISCOVER（探索）：新接入網路的用戶端尚無 IP 位址，以來源 0.0.0.0:68 向目標廣播位址 255.255.255.255:67 發送廣播封包尋找可用伺服器。
    2. DHCPOFFER（提供）：DHCP 伺服器收到探索請求後，從預設的位址池（Address Pool / Range）中保留一組可用 IP，連同遮罩、閘道、DNS 與租約期限回傳給用戶端。
    3. DHCPREQUEST（請求）：用戶端選定其中一組（通常是首個抵達的）Offer 後，再次發送廣播訊息正式請求使用該 IP 位址，並通知其他未獲選的伺服器釋放預留位址。
    4. DHCPACK（確認）：伺服器正式確認該筆位址租約並寫入資料庫，用戶端收到後即完成網卡 IP 組態並啟用網路連線。

#### FortiGate 三大 DHCP 運作模式解析

* 模式一：FortiOS DHCP Server（伺服器模式 / Easy IP Lease）
    * FortiGate 支援在多個內部介面（如 LAN、VLAN 子介面）同時獨立啟用完整的 DHCP 伺服器服務。
    * 除基本位址池配發外，亦支援**位址保留（Address Reservations，綁定特定 MAC 位址）**、**排除位址（Exclusions）**以及**自訂選項欄位（Custom Option Fields**，如 VoIP 電話所需的 Option 66/150），DNS 伺服器則可指定手動位址或直接繼承防火牆系統當前的 DNS 設定。
* 模式二：FortiOS DHCP Client（用戶端模式）
    * 當 FortiGate 的對外廣域網路介面（如圖中 Port1 連接 192.168.2.0/24 網段的 ISP 伺服器 .1）未配置固定公網 IP 時，可將介面設為 DHCP Client 模式。
    * Port1 會主動透過 UDP Port 67 發送廣播請求，向電信業者（ISP）的 DHCP 伺服器動態取得 WAN IP、子網路遮罩、預設閘道與 DNS 參數。
* 模式三：FortiOS DHCP Relay Agent（中繼代理模式）
    * 由於標準 IP 路由器預設不會轉發第二層/第三層廣播封包，當用戶端（位於 192.168.1.0/24）與中央 DHCP 伺服器（位於 192.168.2.0/24 的 .1 主機）分處不同實體子網段時，必須由連接兩網段的 FortiGate 擔任中繼代理。
    * **封包改寫與轉發機制**：FortiGate 在 192.168.1.1 介面收到用戶端廣播後，並非執行一般 IP 路由轉發，而是重新封裝產生單播（Unicast）封包從 192.168.2.2 介面送往遠端伺服器，並在封包標頭填入 `GIADDR`（Gateway IP Address，即接收請求之介面 IP 192.168.1.1），讓遠端伺服器據此判斷該從哪一個子網段位址池配發 IP；若啟用進階防護，亦會一併插入 DHCP Option 82（Relay Agent Information Option）。

### Key Findings / System Hierarchy（核心體系與角色對照）

#### FortiGate 三種 DHCP 運作角色技術對比

|比較維度|DHCP Server（伺服器模式）|DHCP Client（用戶端模式）|DHCP Relay Agent（中繼代理模式）|
|---|---|---|---|
|適用介面位置|內部區域網路（LAN、DMZ、各部門 VLAN 介面）|對外廣域網路（WAN 介面，如連線至浮動 IP 之 ISP）|連接無本地 DHCP 伺服器之子網段的邊界介面|
|封包處理行為|接收 UDP 67 廣播並直接從本地位址池核發 IP 租約|主動發送 UDP 67 廣播向外部伺服器申請介面 IP|攔截本地 UDP 67 廣播，改寫為單播封包轉發至異地伺服器|
|關鍵技術欄位|IP Pool、Subnet Mask、Gateway、DNS、MAC Reservation、Custom Options|Lease Time、動態取得之預設閘道與 DNS|GIADDR（閘道位址欄位）、DHCP Option 82|
|跨網段能力|僅服務直連廣播域（除非搭配遠端 Relay 轉發）|僅限於直連之 ISP 廣播網段|核心價值：讓單一中央 DHCP 伺服器服務多個跨路由子網段|

#### 集中化 DHCP 架構之核心維運效益

* 降低配置錯誤率：自動化指派消除手動輸入重複 IP 或錯誤子網路遮罩造成的網路斷線問題。
* 提升 IP 位址利用率：透過動態租約回收機制，讓有限的 IPv4 位址空間得以在不同時段連網的設備間循環重複使用。
* 單點集中管理與擴展性：新用戶端接入無需逐台設定，所有網段的網路參數變更（如更換 DNS 伺服器）皆可從集中端統一下發更新。

### Implications / Practical Insights（結論與實務維運意涵）

* 啟用 DHCP Option 82 強化跨網段防偽造與防耗盡攻擊
    * 依據 FortiOS-7.4.12-Administration_Guide.pdf，在部署跨子網段的 DHCP Relay 架構時，建議在 FortiGate 中繼介面與伺服器端啟用 Option 82（DHCP Relay Information Option）。Option 82 會在轉發封包中注入客戶端接入的交換器埠號與 VLAN 識別資訊（`circuit-id` 格式為 `vlan-mod-port`），協助 DHCP 伺服器精準綁定實體埠位配發保留 IP，有效防範惡意終端偽造 MAC/IP 位址（Spoofing）或發動 DHCP IP Starvation（位址池耗盡攻擊）。

* FortiOS 跨子網 DHCP Relay 排錯指令要訣
    * 在多子網段環境若發現終端無法取得 IP，除了確認 `GIADDR` 所屬網段在中央 DHCP 伺服器上已建立對應的作用域（Scope）外，可直接在 FortiGate CLI 執行 `diagnose debug application dhcprelay -1`（搭配 `diagnose debug enable`）即時追蹤 `DHCPDISCOVER` 是否成功注入 `Option(82)` 並單播轉發至目標伺服器 IP。