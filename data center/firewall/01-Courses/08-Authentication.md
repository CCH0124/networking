# Authentication

## Auentication 

### Background / Objective（背景與核心目的）

* **核心情境與動機**：傳統網路防火牆政策主要依賴 Layer 3 與 Layer 4 資訊（來源/目的 IP 位址、傳輸埠與協定）進行存取控制。然而，現代企業網路普遍面臨動態主機配置（DHCP）、NAT 轉譯、遠端 VPN 接入與自攜設備（BYOD）的普及，單純依賴 IP 位址已無法準確代表實際存取者的真實身分，容易導致安全政策被輕易繞過或溯源困難。
* **欲解決之核心問題 / 技術缺口**：
    * **身分驗證與授權之本質界定**：身分驗證（Authentication）僅在於「確認主體是否如其所聲稱的身分（Confirming Identity）」，本身不決定存取權限；權限劃分則交由防火牆 Policy 授權（Authorization）判定。
    * **從 IP-Based 到 User-ID 的演進**：下一代防火牆（NGFW）引進使用者識別（User-ID）機制，解決傳統防火牆無法跨越 IP 辨識應用程式使用者的盲區，構建以「應用程式（Applications）、使用者（Users）、內容（Content）」為核心的三大安全防禦支柱。

### Methodology / Architecture（方法與架構設計）

在 FortiOS 7.4.12 架構中，防火牆身分驗證可分為主動式驗證（Active Authentication）**與**被動式驗證（Passive Authentication）兩大路徑，並透過安全策略（Firewall Policy）綁定使用者與群組進行動態連線授權：

```text
               [ 終端使用者 / 設備連線請求 ]
                            │
                            ▼
     +─────────────────────────────────────────────+
     │       FortiGate 識別與驗證機制 (Identity)      │
     +──────────────────────┬──────────────────────+
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
    【主動式驗證 (Active)】          【被動式驗證 (Passive)】
    • 網頁強制轉向 (Captive Portal) • 網域登入監聽 (FSSO / AD Event)
    • 憑證輸入 (Form / Basic / NTLM)• 802.1X / RADIUS Accounting
    • 傳輸加密 (HTTPS Redirect)     • 無感知透明繫結 (IP <-> User)
            │                               │
            └───────────────┬───────────────┘
                            ▼
    +──────────────────────────────────────────────+
    │     User-ID 會話狀態表 (WAD / Auth Engine)    │
    │     • 映射表項: IP <-> User Name <-> User Group │
    │     • 計時器: 閒置逾時 (Idle Timeout, 預設 5 分鐘)│
    +──────────────────────┬───────────────────────+
                            │
                            ▼
    +──────────────────────────────────────────────+
    │     次世代防火牆政策比對 (NGFW Policy Match)   │
    │     • 來源條件: Source IP + [User / Group]   │
    │     • 內容檢測: App Control + IPS + Web Filter│
    +──────────────────────┬───────────────────────+
                            ▼
               [ 放行並記錄詳細稽核日誌 (Logs) ]

```

#### 核心驗證與逾時機制

* **認證生命週期管理**：使用者通過驗證後，FortiGate 會在認證引擎（如 WAD/Auth Table）中建立暫存的「IP 與使用者/群組」對應表記錄。
* **閒置逾時（Idle Timeout）**：當連線保持閒置無任何流量傳輸達 **5 分鐘（預設值）**，該使用者的認證會話即自動失效過期，後續流量須重新觸發認證或更新狀態，防止終端離線後 IP 遭他人冒用。
* **資料庫整合（User Repositories）**：原生支援本地使用者資料庫（Local User DB）、遠端 LDAP、Active Directory、RADIUS 以及 SAML 2.0 識別提供者（IdP）整合。


### Key Findings / System Hierarchy（核心體系與階層）

User-ID 在次世代防火牆中實現了 7 大核心體系維度，大幅強化安全縱深：

```text
                   ┌── [1. User Identification] ──── 跨越 IP 限制，精準辨識背後人員
                   ├── [2. Application Recognition] 識別各使用者正在執行的特定應用
                   ├── [3. Precise Policies] ─────── 依據 User/Group 與 App 制定精細策略
【User-ID 核心維度】├── [4. Threat Monitoring] ───── 鎖定具體帳號的潛在安全威脅與異常
                   ├── [5. User Activity Tracking] ─ 全網追蹤單一使用者的行為軌跡
                   ├── [6. Detailed Reporting] ───── 產出以人員/群組為維度的鑑識報告
                   └── [7. User Repositories] ────── 無縫介接各類企業身分庫 (AD/LDAP)

```

| 核心維度 (Core Pillar) | 技術特性與功能描述 |
| --- | --- |
| 1. User Identification<br>（使用者身分識別） | 超越純 IP 限制，將網路流量與帳號名稱、角色明確綁定，消除共用 IP 或動態 IP 帶來的模糊盲點。 |
| 2. Application Recognition<br>（應用程式關聯識別） | 結合 DPI 與 L7 簽章，明確解析特定使用者正在存取哪些應用程式（例如識別是誰在存取雲端儲存或影音服務）。 |
| 3. Precise Policies<br>（精細化存取策略） | 策略規則得以「來源 IP + 使用者群組 + 應用程式」同時作為比對條件，落實部門級最小權限控管。 |
| 4. Threat Monitoring<br>（威脅行為監控） | 當 IPS 或防毒引擎觸發告警時，可直接精確定位遭感染或發動攻擊的具體帳號，加速事件應變。 |
| 5. User Activity Tracking<br>（跨網活動軌跡追蹤） | 即時追蹤並關聯使用者在內部網路、跨網段至網際網路的完整存取時序與軌跡。 |
| 6. Detailed Reporting<br>（鑑識與合規報表） | 提供以使用者及群組為單位的流量分析報告，支援資安法規稽核與內部資安事故鑑識。 |
| 7. User Repositories<br>（外部身分庫整合） | 彈性銜接 Active Directory、LDAP、RADIUS 等集中管理庫，維運人員無需在防火牆重複建立帳號。 |

### Implications / Practical Insights（結論與實務意涵）

* **安全策略維運的最佳實踐（Zero Trust 演進）**：
    * **擺脫 IP 僵化配置**：在大量使用 DHCP 或動態無線網路的環境中，嚴禁僅以 IP 位址作為權限劃分基準。應全面於防火牆 Policy 的 `Source` 欄位加入 `User` 或 `User Group`，實現跟隨人員身分移動的安全邊界。

* **驗證模式架構選擇（Active vs. Passive）**：
    * **內網辦公區推薦 FSSO（被動驗證）**：透過監聽 Windows AD 網域登入事件或安裝 FSSO Agent，使用者登入電腦即可自動完成防火牆身分繫結，無須跳出 Captive Portal 認證頁面，兼顧安全性與使用者體驗。
    * **訪客與非網域主機採 Captive Portal（主動驗證）**：對未加入網域的設備，強制透過 HTTPS 重導向進行網頁身分驗證，並確保連線配置深層檢測與安全憑證。

* **逾時參數與效能權衡（Timeout Tuning）**：
    * 預設的 5 分鐘閒置逾時（Idle Timeout）適合一般終端存取；若過長可能導致公用電腦被下一位使用者沿用權限，若過短則可能頻繁中斷長連線應用。在生產環境中應依據辦公型態（如專屬主機或共享終端）進行彈性調優。

## Method of Authentication

### Background / Objective（背景與核心目的）

* **核心情境與動機**：在次世代防火牆（NGFW）落地落實「身分導向（Identity-Based）」安全控制時，身分驗證是確認使用者身分（Identity Verification）並套用精細化存取策略的前提。然而，在多元網路場景中，不同存取主體（企業內網員工、遠端辦公人員、外來訪客、網管人員）的信任等級與作業模式存在顯著差異。
* **欲解決之核心問題**：傳統單一的強制登入介面會造成企業內部員工日常作業的中斷與頻繁認證負擔（Authentication Fatigue），而放任不驗證又將退化回脆弱的純 IP 控管。FortiOS 透過劃分「主動式認證（Active Authentication）」與「被動式認證（Passive Authentication）」雙軌架構，解決安全性、控管精度與使用者體驗（User Experience）之間的權衡矛盾。


### Methodology / Architecture（方法與架構設計）

FortiGate 將認證模式依據「使用者是否需要手動介入」解耦為主動式與被動式兩大機制，並以 Fortinet Single Sign-On（FSSO）作為企業網域環境的核心被動識別骨幹：

#### 認證機制架構圖

```text
                        [ 終端連線請求 (Access Request) ]
                                      │
                                      ▼
                      +───────────────────────────────+
                      │   FortiGate 防火牆認證決策引擎  │
                      +───────────────┬───────────────+
                                      │
            ┌─────────────────────────┴─────────────────────────┐
            ▼                                                   ▼
  【主動式認證 (Active)】                                【被動式認證 (Passive)】
  • 觸發: 存取受保護網段/外網                           • 觸發: 終端登入 Windows AD / 網域
  • 互動: 彈出 Captive Portal / 網頁重導向               • 互動: 使用者端完全透明無感 (Zero Prompt)
  • 憑證: 帳號/密碼 + OTP (2FA 雙因子)                 • 機制: FSSO / RSSO (RADIUS) / Kerberos
  • 適用: 訪客網路、遠端 VPN、管理登入                  • 適用: 企業內網網域主機 (Domain Members)
            │                                                   │
            │ (手動提交驗證)                                     │ (DC 截獲 Event Log 自動同步)
            ▼                                                   ▼
  +───────────────────────────────────────────────────────────────────────────+
  │            FortiGate 核心會話映射表 (User / Group <-> IP Mapping)           │
  +─────────────────────────────────────┬─────────────────────────────────────+
                                        ▼
                  +───────────────────────────────────────────+
                  │    Firewall Policy 身分授權與安全檢驗      │
                  │   • 放行符合群組權限之流量                │
                  │   • 啟用 Security Profiles (AV/IPS/Web)   │
                  +───────────────────────────────────────────+

```

#### FSSO 運作流程與資料流

1. **網域登入**：使用者於端點工作站開機，輸入 Windows Active Directory（AD）網域認證帳密。
2. **事件截獲**：網域控制站（Domain Controller, DC）產生成功登入事件日誌（Security Event ID 4624）；部署於 DC 或伺服器上的 FSSO Agent 即時剖析該日誌。
3. **資訊傳遞**：FSSO Agent 萃取使用者帳號、所屬安全性群組（AD Security Group）與分配之來源 IP 位址，透過加密通道將映射三元組回傳至 FortiGate。
4. **策略匹配**：當該 IP 發起對外連線時，FortiGate 查表確認身分所屬群組，直接命中防火牆 Policy 放行，使用者全程無感知且無需二次輸入帳密。

### Key Findings / System Hierarchy（核心發現與體系）

主動式與被動式驗證機制的技術特性、協定依賴與適用情境整理如下：

| 評比維度 | 主動式認證（Active Authentication） | 被動式認證（Passive Authentication） |
| --- | --- | --- |
| **使用者互動** | **顯式互動**：需手動輸入帳號、密碼，或回填 OTP 驗證碼 | **透明無感**：背景自動識別，使用者無任何彈跳視窗或操作中斷 |
| **技術實作手段** | 防火牆 Captive Portal（網頁強制導向認證）<br>SSL-VPN / IPsec VPN 撥接認證<br>設備管理介面（GUI / CLI）登入 | **FSSO（Fortinet Single Sign-On）**<br>**RSSO（RADIUS Single Sign-On）**<br>**Kerberos 認證** |
| **多因子支援 (2FA)** | 支援度高；可輕易整合 FortiToken、SMS/Email OTP 等 2FA 機制 | 通常依賴端點初始登入機制（如 Windows Hello、智慧卡或 IdP 聯合認證） |
| **主要依賴元件** | FortiGate 本地認證伺服器、外部 RADIUS/LDAP Server | 網域控制站（DC）、FSSO Collector Agent / DC Agent、Fabric Connectors |
| **核心優勢** | 驗證即時性高、安全邊界嚴格，不受作業系統或網域架構限制 | 極佳的使用者體驗，有效杜絕內網使用者的認證抗拒與帳密側錄風險 |
| **最佳應用場景** | 訪客網路（Guest Wi-Fi）<br>外部遠端存取（Remote Access VPN）<br>管理員特權登入（Admin Logins） | 企業內部 Windows AD 企業網域環境<br>需常態維持無縫存取內部資源之辦公網段 |

### Implications / Practical Insights（結論與實務意涵）

* **架構整合之最佳實踐（Best Practice Architecture）**：
    * **內網辦公網段以 FSSO 為骨幹**：企業應全面利用 FSSO 串接 Active Directory，將防火牆 Policy 與 AD 群組綁定，取代傳統純 IP 子網段劃分，實施動態的角色型存取控制（RBAC）。
    * **非受管設備實施主動式認證降級（Fallback to Active）**：針對非網域主機、Linux/Mac 個人工作站或行動設備（BYOD），當無法被 FSSO 識別時，防火牆 Policy 應配置 Captive Portal 作為後備驗證，確保未授權設備無法繞過身分檢查。


* **維運與邊界考量（Operational Considerations）**：
    * **DC Agent 負載與收集模式**：大型網域架構下，若有多台 DC，可採用 *DC Agent Mode* 或 *Polling Mode*。在超大型企業環境中，建議透過專屬伺服器部署 FSSO Collector Agent，減輕網域控制站本機的 CPU 與事件讀取開銷。
    * **IP 漂移與會話同步時效**：被動式驗證高度依賴「IP 與使用者」的對照關係。若終端發生 IP 變更（如切換無線 Wi-Fi 與有線網路）而 DC 尚未產生新的登入事件時，可能產生短暫的身分不同步。實務上應搭配 FSSO Workstation Verify（連線偵測探針）定期驗證終端在線狀態，避免前一手使用者的權限遭下一位共用主機者繼承。