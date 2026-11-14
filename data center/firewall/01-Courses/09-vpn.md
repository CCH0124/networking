# SSL and IPsec VPN

## VPN Technologies

### Background / Objective（背景與核心目的）

* **核心情境與動機**：在企業跨據點互通與遠端辦公需求遽增的環境下，直接依賴公共網際網路（Public Internet）進行通訊，如同搭乘開放式的渡輪（Ferry）航行於公海，所有傳輸行為與敏感資料皆暴露於外部視野中，缺乏任何隱私保護。


* **欲解決之核心問題 / 威脅缺口**：早期企業仰賴昂貴的實體專線（Leased Lines）連接分支機構，成本高且擴展不易；若改走公網，則面臨三大嚴峻威脅：

    1. **竊聽攻擊（Eavesdropping Attacks）**：未受保護的公網傳輸鏈路容易遭到側錄與封包嗅探。
    2. **網路偽冒攻擊（Network Spoofing Attacks）**：攻擊者偽造合法節點身分滲透企業邊界。
    3. **中間人攻擊（Man-in-the-Middle Attacks, MitM）**：攻擊者攔截並竄改通訊內容，破壞資料真實性。


* **VPN 核心使命**：虛擬私人網路（Virtual Private Network, VPN）利用軟體定義與密碼學技術，在不安全的公網基礎設施上建立一條邏輯隔離的專屬安全通道（Secure Tunnel），模擬潛水艇（Submarine）深潛於水下的防護狀態，確保端到端傳輸具備**機密性（Confidentiality）**、完整性（Integrity）**與**身分鑑別（Authentication）三大資安支柱。


### Methodology / Architecture（方法與架構設計）

![VPN 穿隧加密與封裝架構](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcRmHt7P-dZnPLdyG1tx3RaAXhmXpexgQulU0L56MmjmsCpfjVTzEdcTiP-AmctlLUzlJoB2_017lOr7zeo)

VPN 的核心實作機制依賴於**封裝（Encapsulation）**、加密（Encryption）**與**解封裝（Decapsulation）的協同流程：

#### 封包穿隧封裝與解封裝架構

```text
+-----------------------------------------------------------------------------------------+
| 發送端 (Sender: L7 Application)                                                         |
| 產生原始明文資料: Payload (e.g., HTTP / Data)                                           |
+--------------------------------------------┬--------------------------------------------+
                                             │
                                             ▼
+-----------------------------------------------------------------------------------------+
| 通道封裝與加密處理 (Tunnel Encapsulation & Encryption)                                  |
| 1. 原始封包 (Passenger Protocol): L7 Data + L4/L3/L2 標頭                               |
| 2. 加密防護: 對原始 Payload/Header 執行對稱加密 (e.g., AES)                             |
| 3. 完整性簽署: 計算雜湊鑑別碼 (e.g., SHA-256 HMAC)                                      |
| 4. 外層封裝 (Carrier Protocol): 包覆新的外層 IP/ESP 標頭 (New Public IP Headers)        |
+--------------------------------------------┬--------------------------------------------+
                                             │
                                             ▼
+-----------------------------------------------------------------------------------------+
| 公共網際網路安全傳輸 (Encrypted Tunnel over Public Internet)                            |
| 外部監聽者僅能識別外層 IP 傳輸，內部原始位址、埠號與資料完全隱蔽 (Anti-Eavesdropping)    |
+--------------------------------------------┬--------------------------------------------+
                                             │
                                             ▼
+-----------------------------------------------------------------------------------------+
| 接收端通道解密與還原 (Decapsulation & Integrity Verification)                           |
| 1. 驗證標頭防偽簽章 (HMAC Check) ──(若遭竄改則丟棄，防範 MitM)                           |
| 2. 解密還原內部原始封包 (Decryption)                                                    |
| 3. 剝除外層通道標頭，將明文轉發至目標應用伺服器 (Receiver: L7 Web Server)               |
+-----------------------------------------------------------------------------------------+

```

#### FortiOS 7.4.12 系統實作與策略對照

在 FortiOS 7.4.12 中，企業等級 VPN 主要分為 **IPsec VPN**（Site-to-Site 或 Client-to-Gateway）與 **SSL VPN**：

* **介面架構（Route-Based IPsec）**：FortiOS 預設採用虛擬通道介面（Tunnel Interface，如 `HUB` 或 `spoke_vfl`），將 IPsec 隧道虛擬化為標準網路介面，支援靜態路由、動態路由協定（BGP/OSPF）以及 SD-WAN 智慧選路整合。
* **狀態檢驗整合**：在 FortiGate 核心處理流程中，解密後的 VPN 流量仍必須經由防火牆策略（Firewall Policy）進行嚴格存取授權，並可直接套用 Antivirus、IPS、Web Filter 等安全性設定檔執行深度內容檢驗。


### Key Findings / System Hierarchy（核心體系與階層）

#### VPN 核心優勢與效益體系

| 核心維度 (Dimension) | 技術意涵與業務效益 |
| --- | --- |
| **成本效益 (Cost Savings)** | 以標準網際網路寬頻取代高單價的電信租用專線（MPLS/Leased Lines），大幅縮減廣域網路架設與維運開銷。 |
| **架構擴展性 (Scalability)** | 新增分支據點、遠端辦公室或公有雲（AWS/Azure/GCP）VPC 節點時，僅需具備對外公網連線即可迅速對接。 |
| **資安防護 (Security)** | 採用現代密碼學演算法（如 AES-256-GCM、ChaCha20）與身分驗證協定，建立具備數學保證的安全防線。 |
| **網路相容性 (Compatibility)** | 傳輸介質無關性（Transport Agnostic），可跨越乙太網路、光纖寬頻、5G/LTE 行動網路與衛星連線靈活部署。 |
| **彈性與可靠度 (Flexibility & Reliability)** | 支援多重路徑備援（Multi-WAN Failover）與流量負載平衡，在公網線路故障時能無縫切換。 |

#### 攻擊防禦比對矩陣

| 攻擊類型 (Attack Vector) | 傳統公網風險情境 | VPN 核心防禦機制與抵禦成效 |
| --- | --- | --- |
| **竊聽攻擊 (Eavesdropping)** | 惡意第三方於路由節點嗅探未加密的明文傳輸（如 HTTP/FTP 帳密）。 | **Payload 全文加密**：密文狀態下即便封包被側錄，無金鑰亦無法解析內容，徹底杜絕資訊外洩。 |
| **網路偽冒 (Network Spoofing)** | 攻擊者假造 IP 來源位址，冒充內部伺服器或合法對等節點。 | **雙向身分驗證**：透過 IKE 協商預共用金鑰（PSK）或數位憑證（X.509/PKI），未經驗證的主機無法建立隧道。 |
| **中間人攻擊 (MitM Attacks)** | 傳輸路徑上的中間節點攔截封包、竄改資料內容或發動重送攻擊（Replay Attack）。 | **訊息鑑別與序號校驗**：內建 HMAC 雜湊簽章與防重送滑動視窗（Anti-Replay Window），遭竄改之封包於解封裝時直接被丟棄。 |


### Implications / Practical Insights（結論與實務意涵）

* **運算效能與硬體加速（NP/CP Offload）**：
    * 大規模加密與雜湊運算會對一般通用 CPU 造成沉重負擔，導致高頻寬傳輸時延遲暴增。
    * 在 FortiGate 硬體架構中，應確保 IPsec 加密/解密作業順暢卸載至專屬網路處理器（如 NP7）與內容處理器（如 CP9），以維持線速（Wire-Speed）轉發並降低封包抖動。


* **零信任邊界與通道內部安全（Security In-Tunnel）**：
    * 「建立 VPN 隧道」僅代表傳輸管道安全，並不等於「內部流量絕對無害」。若遠端分公司或連線端點本身已遭勒索軟體感染，其惡意流量仍會透過 VPN 通道向企業核心內網橫向擴散。
    * **維運落實準則**：在 FortiOS 防火牆策略中，針對 VPN 傳入介面的存取規則應落實最小授權原則（Least Privilege），並強制啟用 IPS、Antivirus 與 Application Control 安全設定檔，確保解密後的明文流量受到即時威脅攔截。

## Type of VPNs

### Background / Objective（背景與核心目的）

* **核心情境與動機**：企業網路邊界正從單一集中式總部演進為跨地域多據點（Multi-Site）與混合遠端辦公（Remote Work）的分散式架構。為了讓位於不同地理位置的分支機構與行動員工能安全地跨越公共網際網路（Public Internet）存取內部私有資源，必須依據連線主體與拓撲型態選擇匹配的虛擬私人網路（VPN）架構。
* **欲解決之核心問題 / 技術缺口**：
    * **連線模型錯配風險**：網路對網路的常態性骨幹互連（LAN-to-LAN）與個人終端隨選接入（Client-to-Gateway）在路由轉發、用戶端依賴性與通道維持機制上截然不同；若選用不當，將導致路由擴展瓶頸或終端部署維護成本過高。
    * **密碼學套件安全性差異**：不同 VPN 協定支援的加密、雜湊與身分鑑別演算法強度不一，需建立清晰的密碼學標準以防範竊聽與資料竄改。

### Methodology / Architecture（方法與分類架構設計）

依據連線拓撲與用戶端部署需求，VPN 架構可解耦為 **Site-to-Site VPN（站對站）** 與 **Remote Access VPN（遠端存取）** 兩大體系，並對應至 FortiOS 7.4.12 的具體實作模組：

#### VPN 分類階層與協定映射架構圖

```text
                           [ 虛擬私人網路 (VPN Architecture) ]
                                            │
              ┌─────────────────────────────┴─────────────────────────────┐
              ▼                                                           ▼
  【 Site-to-Site VPN (站對站 / LAN-to-LAN) 】           【 Remote Access VPN (遠端存取) 】
  • 目標: 總部 (Head Office) <-> 分支機構 (Branch)        • 目標: 遠端個人主機 <-> 企業內網
  • 拓撲: Point-to-Point 或 Hub-and-Spoke                 • 拓撲: Client-to-Gateway
              │                                                           │
      ┌───────┴───────┐                                           ┌───────┴───────┐
      ▼               ▼                                           ▼               ▼
[Route-Based]   [Policy-Based]                            [Client-Based]    [Clientless]
(路由導向型)     (策略導向型)                               (用戶端軟體型)    (無用戶端網頁型)
• 介面模式       • 策略模式                                 • 需安裝 FortiClient • 僅需瀏覽器 (Web Mode)
• 虛擬通道介面   • 依 SA 流量選擇器                         • 支援雙協定:      • 僅支援單一協定:
• 支援 BGP/OSPF  • 不支援動態路由                             ├── IPsec VPN      └── SSL / TLS
• 支援 SD-WAN    • 僅適用靜態單網段                           └── SSL / TLS

```

![alt text](images/09-01.png)

#### FortiOS 7.4.12 實作與運作機制解析

* **Site-to-Site VPN 雙模式運作邏輯**：
    * **Route-Based VPN（路由導向型 / Interface Mode）**：為 FortiOS 7.4.12 預設且推薦之組態模式（`config vpn ipsec phase1-interface`）。系統會為 VPN 通道建立一張獨立的虛擬網路介面（Tunnel Interface），封包轉發完全交由路由表（Routing Table）決定，可無縫整合靜態路由、動態路由協定（BGP、OSPF）以及 SD-WAN 智慧選路與備援。
    * **Policy-Based VPN（策略導向型）**：直接在防火牆策略中啟用 `IPsec` 動作，透過 Phase 2 的流量選擇器（Selectors，即來源與目的子網段）匹配並觸發加密。此模式缺乏獨立邏輯介面，無法搭配動態路由或 SD-WAN 使用。


* **Remote Access VPN 雙接入架構**：
    * **Client-Based（用戶端模式）**：終端設備（Windows、macOS、Linux 或行動裝置）需預先安裝 **FortiClient** 代理程式，於系統層建立虛擬網卡，攔截並封裝所有或指定網段流量（Full Tunnel / Split Tunneling），支援 **IPsec** 與 **SSL/TLS（Tunnel Mode）** 兩種協定。
    * **Clientless（無用戶端模式）**：在 FortiOS 中稱為 **SSL VPN Web Mode**，使用者無需安裝任何軟體，直接透過標準瀏覽器連線至 FortiGate 的 HTTPS 入口網站（Web Portal），藉由系統內建的反向代理書籤（Bookmarks）存取內部 Web 系統、RDP 遠端桌面或 SSH 服務，底層僅能使用 **TLS** 協定。

### Key Findings / System Hierarchy（核心體系與協定演算法階層）

#### VPN 類型、協定與適用場景對照表

| 主分類 | 子分類 | 運作機制與終端需求 | 支援核心協定 | 典型企業應用場景 |
| --- | --- | --- | --- | --- |
| **Site-to-Site VPN**<br>站對站） | **Route-Based**<br>路由導向） | 建立虛擬通道介面，依據路由表轉發封包 | IPsec、GRE over IPsec、MPLS VPN | 總部與多間分公司（Hub-and-Spoke）常態互連、跨雲 VPC 整合與 SD-WAN 骨幹網路 |
| **Site-to-Site VPN**<br>站對站） | **Policy-Based**<br>（策略導向） | 依據防火牆策略與 SA 網段選擇器觸發加密 | IPsec | 僅需單一固定網段互通的簡易點對點連線，或與特定舊式第三方設備對接 |
| **Remote Access**<br>（遠端存取） | **Client-Based**<br>（用戶端型） | 需安裝專屬代理程式（如 FortiClient）建立虛擬網卡 | **IPsec** 或 **SSL/TLS** | 居家辦公（WFH）、外勤人員需完整存取企業內網多樣化協定與應用程式 |
| **Remote Access**<br>（遠端存取） | **Clientless**<br>（無用戶端型） | 免安裝軟體，直接透過網頁瀏覽器存取代理書籤 | 僅限 **TLS**（SSL VPN Web Mode） | 外部合作夥伴、臨時合約人員或使用非受管設備（BYOD）存取特定網頁/RDP 資源 |

#### 常見 VPN 穿隧與安全協定階層

* **IPsec（Internet Protocol Security）**：運作於網路層（Layer 3），透過 IKE（Internet Key Exchange）協商安全關聯，支援傳輸模式與通道模式，是企業站對站與高吞吐量遠端存取的標準協定。
* **SSL / TLS（Secure Sockets Layer / Transport Layer Security）**：運作於傳輸層/應用層之上，預設走標準 HTTPS（TCP 443 埠），具備極佳的防火牆與 NAT 穿透能力。
* **GRE（Generic Routing Encapsulation）**：通用路由封裝協定，支援多播（Multicast）與非 IP 協定封裝，但本身不具備加密能力，實務上常與 IPsec 結合（GRE over IPsec）以傳遞動態路由協定封包。
* **MPLS（Multiprotocol Label Switching）**：電信骨幹層級的標籤交換網路，提供低延遲與嚴格 QoS 保障，但建置成本遠高於基於網際網路的 IPsec VPN。
* **PPTP / L2TP / L2FP**：早期第二層穿隧協定；其中 PPTP 安全性已遭破解淘汰，L2TP 則通常需搭配 IPsec（L2TP/IPsec）以補足加密與驗證機制。

#### VPN 密碼學演算法規格（機密性、完整性與鑑別）

在 FortiGate 設定 VPN Phase 1 / Phase 2 加密套件（Proposal / Cipher Suites）時，三大資安支柱對應之演算法選項如下：

| 安全目標 | 演算法類別 | FortiOS 支援規格與金鑰長度 | 安全等級與技術特性 |
| --- | --- | --- | --- |
| **機密性**<br>（Confidentiality） | **加密演算法**<br>>（Encryption） | **DES**（64-bit）<br>**3DES**（168-bit）<br> **AES-128**（128-bit）<br>**AES-192**（192-bit）<br> **AES-256**（256-bit） | DES 與 3DES 屬過時弱加密演算法，運算慢且具安全風險<br> **AES-128 / AES-256**（及 AES-GCM）為現代標準，支援硬體加速 |
| **完整性**<br>（Integrity） | **雜湊演算法**<br>（Hashing） | **MD5**（128-bit）<br> **SHA-1**（160-bit）<br> **SHA-256**（256-bit）<br>**SHA-384**（384-bit）<br>**SHA-512**（512-bit） | MD5 與 SHA-1 存在碰撞攻擊（Collision）弱點，應避免使用<br>**SHA-256** 及以上屬於 SHA-2 家族，具備高強度防竄改驗證能力 |
| **身分鑑別**<br>（Authentication） | **驗證方式**<br>（Auth Method） | **Pre-Shared Key（PSK）**<br>**Digital Certificates（數位憑證）** | PSK 透過雙方預先設定之高強度密鑰驗證，部署快速<br> Digital Certificates（X.509 Signature）依賴 PKI 架構，適合大型多節點擴展 |

### Implications / Practical Insights（結論與實務意涵）

* **FortiOS 7.4.12 架構選型與演進準則**：
    * **站對站優先採用 Route-Based IPsec**：在規劃分支機構互連時，應一律使用介面模式（Route-Based）建立 IPsec VPN。此舉不僅簡化防火牆策略數量，更能直接納入 FortiGate SD-WAN 成員中，實現多條 WAN 線路間的動態延遲偵測與自動容錯切換（Failover）。
    * **遠端存取的 IPsec vs. SSL VPN 權衡**：雖然 SSL VPN（TCP 443）在飯店或公共 Wi-Fi 環境中穿透率極高，但其在高併發連線下較耗費 FortiGate 通用 CPU 資源（且部分 FortiOS 7.4.x 入門級 2GB RAM 機型已限制或移除 SSL VPN 功能）。對於常態性企業配發筆電，建議優先部署 **Client-Based IPsec VPN**，以充分利用 FortiGate 專屬 NP/CP 晶片進行硬體加解密卸載。

* **密碼學合規與淘汰清單（Cryptographic Hardening）**：
    * **嚴禁啟用弱演算法**：建立 IPsec VPN 時，雖介面選單仍向下相容提供 `DES`、`3DES`、`MD5` 與 `SHA-1`，但在任何生產環境中皆應徹底移除上述選項，強制規定加密至少採用 **AES-128 / AES-256**，完整性驗證至少採用 **SHA-256**，並搭配 Diffie-Hellman（DH）Group 14（2048-bit）或以上等級，以抵禦現代算力破解與中間人攻擊。
    * **大規模部署改用憑證驗證**：當分公司數量超過 10 個節點時，管理成對的 Pre-Shared Key（PSK）會面臨金鑰輪替困難與外洩風險；此時應導入內部 CA 核發之數位憑證（Digital Certificates）進行 IKE 雙向驗證，提升維運擴展性與安全性。

## Understanding Remote-Access VPNs

### Background / Objective（背景與核心目的）

* **核心情境與動機**：隨著混合辦公與遠端差旅常態化，企業員工需要從居家環境、飯店或公共場所透過不安全的網際網路（Public Internet）存取公司內部私有資源。遠端存取 VPN（Remote Access VPN）在個人終端設備與企業總部 FortiGate 防火牆之間建立加密通道，確保資料傳輸的機密性與完整性。

* **欲解決之核心問題 / 技術缺口**：
    * **部署便利性與協定完整度之衝突**：部分情境（如外部承包商或臨時使用非受管設備）無法預先安裝 VPN 軟體，但一般辦公人員又需要存取非網頁類型的企業內部系統（如檔案共享、ERP 或遠端桌面）。
    * **總部頻寬負載與資安稽核盲區之權衡**：若將遠端員工的所有上網流量全數導回總部防火牆，會消耗大量 WAN 頻寬與防火牆運算資源；若放任員工直接連網，則該流量將脫離企業資安檢測（UTM）的保護傘。

### Methodology / Architecture（方法與架構設計）

在 FortiOS 7.4.12 架構中，遠端存取 VPN 的運作可拆解為「**通道協定與接入模式**」以及「**終端流量路由導向**」兩個架構維度。

#### 遠端存取協定與接入模式（IPsec VPN vs. SSL VPN）

![alt text](images/09-02.png)

如上圖所示，FortiGate 支援三種主要的遠端存取連線架構，各架構在用戶端依賴性與通道建立方式上具有明確分工：

* **Dial-up IPsec VPN（撥接式 IPsec 通道）**：
    * 終端必須安裝 **FortiClient** 代理程式，與總部 FortiGate 的 WAN 介面透過 IKE 協商建立網路層（Layer 3）加密通道。
    * 支援所有基於 IP 的通訊協定與企業應用，且可充分利用 FortiGate 專屬網路/內容處理器（NP/CP）進行硬體加解密卸載。

* **SSL VPN — Web Mode（網頁入口模式 / Clientless）**：
    * **免安裝任何用戶端軟體**，使用者僅需透過標準瀏覽器以 HTTPS（預設 TCP 443 埠）連線至 FortiGate 的 SSL VPN Web Portal。
    * FortiGate 扮演反向代理（Reverse Proxy）角色，使用者登入後透過管理員預先定義的書籤（Bookmarks）存取內部網站、SSH、RDP 或檔案傳輸服務，僅支援入口網站代理的特定協定。

* **SSL VPN — Tunnel Mode（隧道模式 / Client-Based）**：
    * 終端需安裝 **FortiClient** 軟體，連線後會在作業系統中建立虛擬網路卡（Virtual Adapter），並由 FortiGate 的 `ssl.root` 虛擬介面指派一組專屬的虛擬內網 IP 位址（Virtual IP）。
    * 透過虛擬網卡路由，所有標準 TCP/UDP/ICMP 應用程式流量皆可透明地經由 TLS 加密通道傳送至企業內網。

#### 流量路由導向機制（Split Tunneling vs. Full Tunneling）

![alt text](images/09-03.png)

當終端建立 Tunnel Mode 連線後，路由表（Routing Table）的派送策略決定了封包的流向路徑：

* **Split Tunneling（分流模式）**：
    * FortiGate 僅將指定的企業內網子網段（Routing Address）推送給 FortiClient；只有目的位址屬於企業內網的封包才會進入加密通道（圖左側綠色路徑）。
    * 使用者瀏覽一般外部網站（如影音串流或公開網頁）的流量，則直接由本機端點透過當地網路服務商（ISP）對外連線（圖左側藍色路徑），大幅節省總部頻寬與防火牆負載。

* **Full Tunneling（全隧道模式）**：
    * FortiClient 會在端點建立預設路由（`0.0.0.0/0`）指向 VPN 虛擬網卡，強制所有對內與對外網際網路的流量一律進入加密通道送回總部 FortiGate（圖右側紅色路徑）。
    * 遠端使用者的上網流量必須經過總部 FortiGate 的防火牆策略（Firewall Policy），可完整套用 Antivirus、Web Filter 與 IPS 等安全設定檔進行威脅掃描後再轉發至網際網路。

### Key Findings / System Hierarchy（核心體系與架構對比）

#### SSL VPN Portal 功能模組階層

在 FortiOS 7.4.12 中，SSL VPN 入口網站（SSL-VPN Portal）可依據使用者群組彈性啟用 Tunnel Mode、Web Mode 或雙模式並行：

```text
[ FortiGate SSL VPN Portal ]
  │
  ├── Tunnel Mode（隧道模式：需安裝 FortiClient 並取得 Virtual IP）
  │     ├── Enable Split Tunneling（啟用分流：僅指定網段走 VPN）
  │     ├── Routing Address（定義走 VPN 通道的目標內網位址物件）
  │     └── Source IP Pools（定義指派給遠端用戶端的虛擬 IP 網段）
  │
  └── Web Mode（網頁模式：Clientless 純瀏覽器存取）
        ├── Portal Message / Theme（自訂登入歡迎頁面與介面配置）
        ├── Pre-Defined Bookmarks（管理員預設內網 HTTP/RDP/SSH/SMB 書籤）
        ├── User Bookmarks（允許使用者自建個人書籤）
        └── FortiClient Download（提供終端下載 FortiClient 安裝檔連結）

```

#### 端存取 VPN 三大模式技術對比

| 比較維度 | Dial-up IPsec VPN | SSL VPN（Tunnel Mode） | SSL VPN（Web Mode） |
| --- | --- | --- | --- |
| **用戶端軟體需求** | 必須安裝 **FortiClient** | 必須安裝 **FortiClient** | **無需安裝**（僅需現代瀏覽器） |
| **底層加密協定** | IPsec（IKEv1 / IKEv2 + ESP） | SSL / TLS（預設 TCP 443） | HTTPS（SSL / TLS，預設 TCP 443） |
| **OSI 運作層級** | Layer 3（網路層）封裝整個 IP 封包 | Layer 4–7（傳輸/應用層）承載，透過虛擬網卡模擬 L3 路由 | Layer 7（應用層）網頁反向代理 |
| **支援協定範圍** | 完整支援所有 IP 協定與應用程式 | 完整支援所有 IP 協定與應用程式 | 僅限 Portal 支援之協定（HTTP/S、RDP、SSH、VNC、SMB/FTP） |
| **防火牆穿透能力** | 中等（部分飯店或公共 Wi-Fi 可能封鎖 UDP 500/4500） | 極高（使用標準 HTTPS 443 埠，不易被外部網路阻擋） | 極高（標準 HTTPS 網頁流量） |
| **硬體加速效能** | 支援 NP/CP 晶片硬體卸載，吞吐量高 | 仰賴通用 CPU 進行 TLS 加解密 | 仰賴通用 CPU 進行代理轉發 |


#### Split Tunneling 與 Full Tunneling 運作特性對比

| 評估指標 | Split Tunneling（分流模式） | Full Tunneling（全隧道模式） |
| --- | --- | --- |
| **內網資源流量** | 經由 VPN 加密通道存取總部內網 | 經由 VPN 加密通道存取總部內網 |
| **一般上網流量** | 直接由本機透過當地 ISP 連網，不經過總部 | 強制繞行總部 FortiGate 後再連網 |
| **總部頻寬與 CPU 消耗** | **低**（僅承載內網業務流量） | **高**（承載所有員工的網頁與影音流量） |
| **安全檢測覆蓋率** | 無法針對員工的外部上網行為執行 UTM 掃描 | 完整套用防火牆 Policy 與 AV/Web Filter/IPS 檢測 |
| **潛在資安風險** | 若端點遭外部網站感染，可能成為跳板滲透內網 | 無分流繞過風險，所有進出封包皆受統一稽核 |

### Implications / Practical Insights（實務意涵與架構選型考量）

* **FortiOS 7.4.12 版本與硬體資源規劃**：
    * **優先採用 Dial-up IPsec VPN**：SSL VPN 在高併發連線下對 FortiGate CPU 與記憶體消耗較高；且在 FortiOS 7.4.x 版本中，部分 2GB 記憶體的入門級 FortiGate 機型已預設停用或移除 SSL VPN 功能，官方架構指南建議將遠端存取逐步遷移至 **Dial-up IPsec VPN**，以發揮硬體加速晶片效能並降低潛在網頁入口漏洞暴露面。
    * **僅在受限網路保留 SSL VPN**：針對經常於嚴格管制對外埠號（僅開放 TCP 443）的飯店、機場或客戶端現場辦公之人員，可保留 SSL VPN 作為備援接入通道。


* **分流（Split Tunnel）與全隧道（Full Tunnel）的治理策略**：
    * **高資安合規場景採 Full Tunnel**：金融、研發或處理機密資料的部門應強制實施 Full Tunneling，並於 `ssl.root`（或 IPsec 通道介面）往 `WAN` 的防火牆策略中掛載 SSL 深度檢測與安全設定檔，確保員工在外上網同樣受到防毒與惡意網址攔截保護。
    * **大頻寬混合辦公採 Split Tunnel + 終端防護**：若企業頻繁使用雲端視訊會議（如 Teams、Zoom）且總部頻寬有限，可啟用 Split Tunneling 並精確定義內部網段（Routing Address）以釋放總部頻寬；同時應搭配端點防毒（FortiClient EMS）與多因子認證（FortiToken 2FA）彌補本機直接連網的防護缺口。

## LAB

### 1. Background / Objective（背景與核心目的）

* **核心情境與動機**：在企業遠端辦公（Remote Work）與跨網域協作場景下，外部終端主機（`EXT-PC`）需跨越公共網際網路安全存取總部邊界防火牆（`FW1`）後方受保護的內部伺服器與工作站。針對終端設備受管程度、應用程式協定多樣性及防火牆硬體資源限制，FortiOS 7.4.12 提供了三種主流遠端存取 VPN 部署模式。

* **欲解決之核心問題 / 技術缺口**：
    * **場景一（SSL VPN Web Mode）**：解決「外部合作夥伴或非受管設備無法安裝 VPN 軟體（Clientless）」的存取限制，透過瀏覽器直接存取內部網頁資源。
    * **場景二（SSL VPN Tunnel Mode）**：解決「Web Mode 僅能代理有限應用層協定」的痛點，透過虛擬網卡建立完整 L3 通道並搭配分流（Split Tunneling），兼顧全協定互通與總部頻寬節省。
    * **場景三（Dial-up IPsec Remote Access VPN）**：解決「SSL VPN 在高併發連線下消耗通用 CPU 資源」的效能瓶頸，利用 IPsec 網路層加密發揮 FortiGate 專屬晶片（NP/CP）硬體卸載優勢。


### 2. Methodology / Architecture（三種場景架構設計與配置參數解析）

網路拓撲：`FW1`（管理 IP `192.168.100.200`）透過 `WAN-1 (port1)`（`192.168.1.1/24`）對接外部網路（`172.29.129.0/24`），內部連接 `LAN (port3)`（`10.0.1.0/24`）與 `DMZ-ZONE (port4)`（含 `VLAN 20: 10.0.2.0/24` 之 `SRV1 10.0.2.1` 及 `VLAN 30: 10.0.3.0/24` 之 `SRV2 10.0.3.2`）。


#### 2.1 場景一：SSL VPN Web Mode（無用戶端網頁反向代理模式）

![alt text](images/09-04.png)

* **架構運作路徑解析**：外部主機 `EXT-PC`（`172.29.129.38`）無需安裝任何代理軟體，直接開啟瀏覽器以 TLS 加密連線至 `[https://192.168.1.1:4433](https://192.168.1.1:4433)`。通過 `HR-Group`（帳號 `hr1`）身分鑑別後，進入 `web-access` 入口網站；`FW1` 扮演 Layer 7 反向代理（Reverse Proxy），將使用者對內部 `SRV1`（`10.0.2.1`）的請求改寫為代理路徑 `/proxy/7fa2871a/http/10.0.2.1/` 並執行來源位址轉換（NAT）後轉發至 `DMZ-ZONE`。


* **關鍵配置值與技術用意**：

| 設定模組 | 參數欄位 | 配置值 | 配置用意與技術原理 |
| --- | --- | --- | --- |
| **System Settings / Global** | `gui-sslvpn` / `sslvpn-web-mode` | `enable` | FortiOS 7.4.x/7.6.x 為縮減攻擊面，預設隱藏 SSL VPN 選單並停用 Web Mode，須透過 CLI 顯式開啟方能建立網頁入口 |
| **SSL-VPN Settings** | `Listen on Interface(s)` | `WAN-1 (port1)` | 指定 SSL VPN 服務僅綁定對外網際網路介面（`192.168.1.1`）接收遠端連線 |
| **SSL-VPN Settings** | `Listen on Port` | `4433` | 避開 FortiGate 管理介面預設的 HTTPS `443` 埠號，防止行政管理頁面與外部 VPN 連線產生通訊埠衝突 |
| **SSL-VPN Settings** | `Server Certificate` | `Fortinet_Factory` | 使用設備內建自簽憑證建立 TLS 交握（生產環境應替換為受信任 CA 憑證以消除瀏覽器警告） |
| **SSL-VPN Settings** | `Restrict Access` | `Allow access from any host` | 允許來自網際網路任意動態公網 IP 的遠端使用者發起連線請求 |
| **SSL-VPN Settings** | `Idle Logout` | `300` Seconds | 閒置逾時（5 分鐘）自動登出機制，防止公用電腦或無人看管瀏覽器工作階段遭未授權沿用 |
| **Portal Mapping** | `HR-Group / IT-Group / SAL-Group` | `web-access` | 將指定部門群組映射至僅開啟網頁模式（`Tunnel Mode: Disabled`）的入口網站，強制實施 Clientless 存取 |
| **Firewall Policy** | `SSL-Web-VPN-IN` (`ssl.root` → `DMZ-ZONE`) | `Source: all` + `User Groups`、`NAT: Enabled` | 授權通過驗證之群組經由虛擬介面 `ssl.root` 存取 DMZ 伺服器；啟用 NAT 使封包以 `port4` IP 進入 DMZ，免除後端伺服器設定回程路由之需求|

---

#### 2.2 場景二：SSL VPN Tunnel Mode（用戶端隧道與路由分流模式）

![alt text](images/09-05.png)

* **架構運作路徑解析**：外部主機 `EXT-PC`（`172.29.129.38`）安裝 `FortiClient 7.4.3` 後，與 `192.168.1.1:4433` 建立 SSL/TLS 隧道，並於本機產生虛擬網卡取得由 `FW1` 配發的虛擬內網 IP（`10.212.134.200`）。因啟用基於政策目的地的分流（Split Tunneling），僅目標為 `VLAN 20`（`10.0.2.0/24`）與 `VLAN 30`（`10.0.3.0/24`）的封包（含 ICMP Ping 與原生 HTTP）會進入加密通道；其餘一般網際網路瀏覽則直接由 `EXT-PC` 當地 ISP 送出。


* **關鍵配置值與技術用意**：

| 設定模組 | 參數欄位 | 配置值 | 配置用意與技術原理 |
| --- | --- | --- | --- |
| **SSL-VPN Portals** | Portal Name (`tunnel-access`) | `Tunnel Mode: Enabled` | 啟用完整網路層隧道模式，允許 FortiClient 透過虛擬網卡傳送任意 IP 協定（如 ICMP、SMB、ERP） |
| **SSL-VPN Portals** | `Split tunneling` | `Enabled Based on Policy Destination` | 僅將符合防火牆策略目的地的流量導向 VPN 隧道，一般上網流量直接走終端本機線路，大幅節省總部頻寬與 `FW1` 運算資源 |
| **SSL-VPN Portals** | `Routing Address Override` | `VLAN20 address`, `VLAN30 address` | 覆寫並精確推送 `10.0.2.0/24` 與 `10.0.3.0/24` 兩條靜態路由至 FortiClient 路由表，確保只有 DMZ 流量進入隧道 |
| **SSL-VPN Portals / Settings** | `Source IP Pools` / `IP Ranges` | `SSLVPN_TUNNEL_ADDR1` (`10.212.134.200-210`) | 為撥入的 FortiClient 虛擬網卡動態分配專屬內網 IP 位址（本實驗中 `hr1` 取得 `10.212.134.200`），實現 L3 端到端定址 |
| **SSL-VPN Settings** | `DNS Server` | `Same as client system DNS` | 保留終端原有的 DNS 解析設定，避免外部一般網域查詢繞經總部造成延遲 |
| **Portal Mapping** | `HR-Group / IT-Group / SAL-Group` | `tunnel-access` | 綁定三組使用者群組至具備分流設定的隧道入口（其餘使用者預設映射至 `full-access`） |
| **Firewall Policy** | `SSL-Tunnel-VPN-IN` (`ssl.root` → `DMZ-ZONE`) | `Destination: VLAN20, VLAN30`、`NAT: Enabled` | 嚴格限制隧道流量僅能存取指定 VLAN；啟用 NAT 將 `10.212.134.200` 轉譯為 DMZ 介面位址，確保雙向封包暢通|


#### 2.3 場景三：Dial-up IPsec Remote Access VPN（撥接式 IPsec 隧道模式）

![alt text](images/09-06.png)

* **架構運作路徑解析**：Windows 遠端主機 `EXT-PC-WIN`（`172.29.129.161`）透過 `FortiClient` 發起 IPsec 撥接連線至 `192.168.1.1`。雙方透過 `IKEv1 Aggressive Mode` 完成預共用金鑰（PSK）驗證，並經由 `XAuth` 驗證 `SAL-Group`（帳號 `sal1`）身分與 `Mode Config` 動態配發虛擬 IP（`100.1.1.1/32`）。因啟用 IPv4 Split Tunnel，僅目的為 `LAN-Subnet`（`10.0.1.0/24`）的封包經由虛擬介面 `IPSEC-RVPN` 進入總部 `LAN (port3)` 存取 `PC2`（`10.0.1.2`）與 `PC3`（`10.0.1.3`）。


* **關鍵配置值與技術用意**：

| 設定模組 | 參數欄位 | 配置值 | 配置用意與技術原理 |
| --- | --- | --- | --- |
| **VPN Wizard (Endpoint)** | `IP range` / `Subnet` | `100.1.1.1-100.1.1.50` / `255.255.255.255` | 透過 IKE Mode Config 為每個撥入終端分配獨立的 `/32` 主機位址，隔離各遠端用戶端避免 L2 廣播干擾 |
| **VPN Wizard (Endpoint)** | `Save password` / `Auto Connect` / `Always up` | `Enabled` | 允許用戶端儲存憑證、自動撥接並啟用 DPD/Keep-Alive 維持隧道長連線 |
| **VPN Wizard (Tunnel)** | `Authentication method` / `PSK` | `Pre-shared key` (`123456`) | 第一階段設備層級身分鑑別密鑰（生產環境應採用高複雜度金鑰或數位憑證） |
| **VPN Wizard (Tunnel)** | `IKE` / `Mode` | `Version 1` / `Aggressive` | 在 IKEv1 撥接架構中結合 PSK 與 XAuth 時，必須使用積極模式（Aggressive Mode）方能在 Phase 1 交換 Peer ID 以識別對應的使用者群組 |
| **VPN Wizard (Tunnel)** | `NAT traversal` / `Keepalive` | `Enable` / `10` sec | 偵測路徑中存在 NAT 設備時自動將 ESP 封包封裝於 `UDP 4500` 埠傳輸，並每 10 秒發送心跳封包防止家用路由器 NAT 映射表過期斷線 |
| **VPN Wizard (Tunnel)** | `User group` / `IPv4 Split Tunnel` | `SAL-Group` / `Enabled` | 透過擴展驗證（XAuth）核對 `SAL-Group` 帳號密碼，並僅將 `LAN-Subnet`（`10.0.1.0/24`）納入隧道路由 |
| **Phase 1 Proposal** | `Encryption - Authentication` / `DH Group` | `AES256-SHA256`, `AES128-MD5` / `14` | 移除預設較弱的 DH Group 5，強制採用 2048-bit MODP（DH Group 14）進行金鑰交換，提升防破解強度 |
| **Phase 2 Selectors** | `Local / Remote Address` | `0.0.0.0/0.0.0.0` | 採用萬用字元選擇器（Wildcard Selectors），將實際允許通行的網段控制權交由路由表與防火牆策略管理（Route-Based 設計） |
| **Phase 2 Proposal** | `Replay detection` / `PFS` / `DH Group` | `Enable` / `Enable` / `14` | 防重送攻擊（Anti-Replay）阻擋封包側錄重放；完美前向保密（PFS）確保 Phase 2 每次重新協商皆產生獨立金鑰，即使長期主金鑰外洩亦不影響歷史通訊機密性|


### Key Findings / System Hierarchy（核心體系對比與驗證發現）

#### 3.1 三種遠端存取部署架構綜合對照

| 比較維度 | 場景一：SSL VPN Web Mode | 場景二：SSL VPN Tunnel Mode | 場景三：Dial-up IPsec VPN |
| --- | --- | --- | --- |
| **終端軟體需求** | 無需安裝（純瀏覽器存取） | 必須安裝 `FortiClient` | 必須安裝 `FortiClient` |
| **傳輸埠與協定** | TCP `4433`（HTTPS 反向代理） | TCP `4433`（SSL/TLS 虛擬網卡封裝） | UDP `500`（IKE）+ UDP `4500`（NAT-T ESP） |
| **終端虛擬 IP 分配** | 無（以防火牆 NAT 介面 IP 代理連線） | 有（`SSLVPN_TUNNEL_ADDR1` 配發 `10.212.134.200`） | 有（`Mode Config` 配發 `100.1.1.1/32`） |
| **應用層存取表現** | 網址遭改寫為 `/proxy/<hash>/http/10.0.2.1/`，不支援 ICMP Ping | 直接輸入 `[http://10.0.2.1](http://10.0.2.1)` 存取，完整支援 ICMP Ping 與任意 IP 協定 | 直接輸入 `[http://10.0.1.2](http://10.0.1.2)` 存取，完整支援 ICMP Ping 與企業全協定 |
| **分流機制 (Split Tunnel)** | 天然僅代理入口網站內點選的書籤或 Quick Connection 目標 | 透過 `Routing Address Override` 推送特定子網段路由 | 透過 `IPv4 Split Tunnel` 綁定 `Local Address`（`LAN-Subnet`）推送路由 |
| **FortiGate 稽核日誌特徵** | `VPN Events` 顯示 `Action: ssl-web-pass`、`SSL web application activated` | `VPN Events` 顯示 `Action: tunnel-up`、`SSL tunnel established` | `VPN Events` 顯示 `negotiate IPsec phase 1/2` 與 `install IPsec SA` |

#### 架構關鍵發現與要點

* **NAT 啟用的必要性**：在場景一與場景二的防火牆政策中，皆開啟了 `NAT: Enabled`。這是因為後端 DMZ 伺服器（`10.0.2.1` 與 `10.0.3.2`）的預設閘道雖指向 `FW1`，但在複雜企業多層網路中，若目標伺服器位於更深層的三層交換器後方，啟用 NAT 可讓來源 IP 轉換為防火牆出介面 IP，直接省去在所有內部路由器新增 `10.212.134.0/24` 或 `100.1.1.0/24` 回程路由的繁瑣作業。
* **SSL VPN 監聽埠號隔離**：在場景一與場景二中將 `Listen on Port` 設為 `4433`（非預設 `443`），能確保外部管理員仍可透過標準 HTTPS `443` 埠存取系統管理介面，不會被 SSL VPN 登入頁面攔截覆蓋。

### Implications / Practical Insights（結論與實務維運意涵）

* **FortiOS 7.4.12 安全加固與架構演進建議**：
    * **限制或淘汰 SSL VPN Web Mode**：正如實驗中系統介面提示（*For increased security, use SSL-VPN tunnel mode instead of the legacy web mode*），Web Mode 需在防火牆端執行複雜的 HTTP/HTML 內容重寫與代理，歷史上較易成為應用層漏洞目標；因此 FortiOS 7.4.x 起預設將其關閉，僅建議在無法安裝用戶端的特殊臨時情境下搭配高強度多因子驗證（MFA）短暫開啟。
    * **優先採用 Dial-up IPsec VPN 承載常態辦公**：針對公司配發的筆電與固定外勤人員，應優先部署 **場景三（Dial-up IPsec VPN）**，不僅可藉由 FortiGate 網路與內容處理器（NP/CP）獲得最佳加解密吞吐量，亦能避免部分入門級機型在 7.4.x 版本後對 SSL VPN 功能的限制。

* **密碼學與憑證合規修正（Production Hardening）**：
    * **汰除弱雜湊演算法**：實驗三的 Phase 1 與 Phase 2 提案中保留了 `AES128-MD5` 作為相容備選；在正式生產環境中，**務必移除 `MD5` 與 `SHA-1**`，僅保留 `AES256-SHA256`（或 `AES256GCM`）並搭配 `DH Group 14`（2048-bit）或 `Group 19/20`（ECDH），以符合現代資安合規標準。
    * **替換預設伺服器憑證**：在 SSL VPN 部署中，應將 `Fortinet_Factory` 替換為由公開憑證機構（如 Let's Encrypt）或企業內部 PKI 簽發並包含正確網域名稱（FQDN）的數位憑證，避免養成使用者在 FortiClient 或瀏覽器中習慣性點擊「忽略憑證警告（Accept）」的資安壞習慣，防範中間人攻擊。

## Template based IPsec Site to Site VPN

### Background / Objective（背景與核心目的）

* **核心情境與動機：**企業總部（FW1）與遠端分公司（FW2）各自擁有獨立的內部私有區域網路（10.0.1.0/24 與 10.0.4.0/24），在未建立加密通道前，兩端內網主機（如 PC2 與 Remote-PC1）無法直接跨越公共網際網路進行路由互通。若手動逐一建立 IPsec Phase 1/Phase 2 介面、位址物件、雙向防火牆策略與路由規則，不僅設定繁瑣且容易因遺漏造成連線失敗。

* **欲解決之核心問題 / 技術缺口：**
    * 自動化模板部署（Template-Based Deployment）：透過 FortiGate 內建的 IPsec VPN Wizard（Site-to-Site 範本精靈），以標準化參數精靈一次性自動產生通道介面、區域（Zone）、位址群組、雙向存取策略與防洩漏路由。
    * 端到端私有網路無縫互通與防窺探：在不執行位址轉換（No NAT between sites）的前提下，透過 ESP（Encapsulating Security Payload）協定對跨網段流量進行全程加密，實現總部與分公司內網主機的透明互訪。

### Methodology / Architecture（方法與架構設計）

![alt text](images/09-07.png)

如上圖所示，本實驗在兩台 FortiGate 防火牆之間建立基於路由介面（Route-Based）的點對點 IPsec 加密隧道：左側總部 `FW1` 透過 `WAN-1 (port1: 192.168.1.1)` 與右側分公司 `FW2` 的 `WAN-1 (port1: 192.168.3.1)` 進行 IKE 交握與 ESP 封裝傳輸，使兩端 `LAN (port3)` 子網段得以直接以原始私有 IP 互訪。

#### 雙端網路拓撲與 IP 規劃架構

|網路節點與介面|總部防火牆 (`FW1`)|分公司防火牆 (`FW2`)|網路角色與用途說明|
|---|---|---|---|
|Management 介面 (port5)|	192.168.100.200/24|	192.168.100.210/24|	設備帶外管理（OOB Management）介面|
|WAN-1 對外介面 (port1)	|192.168.1.1/24| 192.168.3.1/24	|IPsec VPN 通道綁定之公網對等閘道（Peer Gateway）|
|LAN 內部閘道 (port3)|	10.0.1.254/24|10.0.4.254/24| 各自內部區域網路之預設閘道（Default Gateway）|
|本地受保護子網段 (Local)|10.0.1.0/24|10.0.4.0/24|允許進入 VPN 加密通道的本地端網段|
|遠端目標子網段 (Remote)|10.0.4.0/24|10.0.1.0/24|透過 VPN 隧道存取的對端私有網段|
|測試終端主機 (Hosts)|`PC1` (`.1`), `PC2` (`.2`), `PC3` (`.3`)|Remote-PC1 (`.1`), Remote-PC2 (`.2`)	|執行 ICMP Ping 與 HTTP 網頁服務連通性驗證|

#### VPN Wizard 精靈配置流程與參數用意

在 `FW1`（FortiOS 7.6.0 介面：`VPN > VPN Wizard`）與 FW2（舊版介面：`VPN > IPsec Wizard`）分別執行精靈設定，兩端關鍵參數必須保持鏡像對稱：

* **範本與拓撲類型（VPN Setup）：**
    * 通道名稱分別命名為 ToFW2（於 FW1）與 ToFW1（於 FW2），明確標示流量導向目標。
    * 選擇 Site to Site 範本、對端設備為 FortiGate，並設定 No NAT between sites，確保兩端內網主機以真實私有 IP 進行端到端通訊，便於伺服器日誌溯源與雙向主動連線。
* **對端與驗證設定（Authentication）：**
    * 選擇 Accessible and static 並輸入對端 WAN IP（FW1 填 192.168.3.1；FW2 填 192.168.1.1）。
    * 雙方設定一致的預共用金鑰（Pre-shared key: 123456），採用 IKE Version 1，啟用 NAT traversal（自動偵測並透過 UDP 4500 穿透中間 NAT 設備）與 Keepalive frequency: 10 秒。
* **本地介面與子網段綁定（Policy & Routing）：**
    * 外部介面皆綁定 WAN-1 (port1)，內部介面皆綁定 LAN (port3)，並分別填入本地與遠端網段（10.0.1.0/24 與 10.0.4.0/24）。

### Key Findings / System Hierarchy（核心體系與驗證結果）

#### 範本精靈（VPN Wizard）自動生成之五大系統物件體系

當點擊 Submit 完成精靈後，FortiOS 會在背景自動建立完整的 Route-Based IPsec 物件依賴鏈：

```text
[ VPN Wizard 自動化部署物件架構 (以 FW1 為例) ]
  │
  ├── 1. 邏輯介面與安全區域 (Interfaces & Zone)
  │     ├── VPN Phase 1 / Phase 2 虛擬介面: ToFW2 (綁定於 WAN-1 port1)
  │     └── 安全區域 (Zone): vpn_ToFW2_zone (納入 ToFW2 虛擬介面)
  │
  ├── 2. 位址物件與群組 (Addresses & Address Groups)
  │     ├── 本地群組 ToFW2_local  ──► 包含子網段 ToFW2_local_subnet_0 (10.0.1.0/24)
  │     └── 遠端群組 ToFW2_remote ──► 包含子網段 ToFW2_remote_subnet_0 (10.0.4.0/24)
  │
  ├── 3. 雙向防火牆存取策略 (Bi-directional Firewall Policies, No NAT)
  │     ├── Outbound 策略 (vpn_ToFW2_local):  LAN (port3) ──► vpn_ToFW2_zone (允許去程流量)
  │     └── Inbound 策略 (vpn_ToFW2_remote): vpn_ToFW2_zone ──► LAN (port3) (允許回程流量)
  │
  └── 4. 雙層路由容錯與防洩漏機制 (Static Route + Blackhole Route)
        ├── 目的靜態路由 (Destination Route): 10.0.4.0/24 ──► 導向 ToFW2 介面 (優先級高)
        └── 黑洞路由 (Blackhole Route):       10.0.4.0/24 ──► 導向 Blackhole 介面 (優先級低/備援)
```

> Blackhole Route（黑洞路由）的關鍵設計用意：依據官方文件，當 IPsec 隧道正常運作時，指向 ToFW2 虛擬介面的靜態路由（預設 Administrative Distance 為 10）會優先轉發封包；一旦隧道因網路異常中斷（Down），該靜態路由會自動從路由表中移除。此時，管理距離較高（預設 AD 為 254）的 Blackhole Route 會立即接管發往 10.0.4.0/24 的私有網段封包並將其丟棄，防止內網私有流量意外匹配預設路由（0.0.0.0/0）洩漏至公共網際網路。

#### 端到端連通性與封包加密驗證

* 控制平面狀態確認（Control Plane）：在兩台防火牆的 `Dashboard > Network > IPsec` 中，隧道 ToFW2 與 ToFW1 狀態均由紅色向下箭頭轉為綠色向上（Up）。檢視 `Log & Report > System Events > VPN Events `可見完整的協商歷程：`progress IPsec phase 1 → negotiate IPsec phase 2 → install_sa → phase2-up → tunnel-up`。

* 資料平面互通驗證（Data Plane）
    * 從分公司 Remote-PC2（10.0.4.2）執行 ping 10.0.1.2 成功取得回應（RTT 約 2.79–4.05 ms），且開啟瀏覽器輸入 [http://10.0.1.2](http://10.0.1.2) 可順利載入總部 PC2 的 Apache2 網頁。
    * 從總部 PC2（10.0.1.2）反向執行 ping 10.0.4.1 亦順利通達（RTT 約 2.36–3.63 ms）。

* 封包側錄加密驗證（Packet Capture）：在 WAN 介面上進行封包擷取時，完全看不到明文的 ICMP Ping 請求或回應封包，所有跨網段通訊皆已封裝為 ESP（Encapsulating Security Payload） 加密封包傳輸，證實資料機密性已受完整保護。

### Implications / Practical Insights（結論與實務維運意涵）

* **生產環境密碼學強制升級（Production Cryptographic Hardening）**
    * 實務標準配置：Phase 1 與 Phase 2 應強制採用 AES-256（或 AES256-GCM）搭配 SHA-256 以上雜湊演算法，Diffie-Hellman 群組至少選用 Group 14（2048-bit） 或橢圓曲線群組 Group 19 / 20，並建議優先採用 IKEv2 以提升交握效率與安全性。

* **從範本精靈轉向自訂隧道的維運擴展性**
    * 範本精靈（VPN Wizard）極適合快速建立標準單一子網段的站對站連線；但當企業需要引入 SD-WAN 多線路備援、動態路由協定（BGP / OSPF over IPsec） 或為虛擬通道介面配置專屬管理 IP（Tunnel Interface IP）以進行網管監控時，應將精靈產生的設定執行 Convert to Custom Tunnel，再進行進階路由與安全設定檔（IPS / Antivirus）的精細化調校。

* **通道內部流量之安全檢測（UTM Inspection Inside Tunnel）：**
    * 精靈自動建立的防火牆策略（`vpn_ToFW2_local` 與 `vpn_ToFW2_remote`）預設未掛載安全設定檔（Security Profiles）。為防止分公司主機遭勒索軟體感染後透過 VPN 隧道橫向擴散至總部核心伺服器，建議在雙向 VPN 策略中啟用 IPS 與 Antivirus 設定檔進行縱深防禦。