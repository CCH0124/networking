# Basic Admin

## Admin Accounts

### Background / Objective（背景與核心目的）

* **核心情境與動機**：在 FortiGate 網路安全設備的維運體系中，管理員帳號（Administrator Account）是用於存取管理介面以執行系統設定、安全監控與政策派送的核心身分主體。存取途徑涵蓋 Web 視覺化圖形介面（GUI）、指令列介面（CLI via SSH/Console）以及自動化 REST API 介面。

* **欲解決之核心問題 / 權限缺口**：出廠預設的 `admin` 帳號具備全域最高權限，若企業內部多人共用該帳號，將導致操作無法審計溯源（Audit Accountability 失效）、權限過大衍生配置誤操作風險。因此，FortiOS 透過管理者設定檔（Administrator Profiles）將「身分鑑別（Authentication）」與「功能授權（Authorization）」解耦，藉此落實以角色為基礎的存取控制（Role-Based Access Control, RBAC）與最小權限原則（Least Privilege）。

### Methodology / Architecture（方法與架構設計）

FortiGate 管理者架構由「存取控制管道」、「身分驗證引擎」與「權限設定檔（Admin Profile）」三重關卡構成：

```text
       [ 系統管理員存取連線 (GUI / SSH / Console / REST API) ]
                                 │
                                 ▼
+─────────────────────────────────────────────────────────────────+
| 1. 存取安全控制層 (Access Control & Boundary)                   |
|    • 信任主機限制 (Trusted Hosts): 限定管理來源 IPv4/IPv6 子網   |
|    • 雙因子驗證 (2FA): 整合 FortiToken / OTP 憑證驗證           |
+────────────────────────────────┬────────────────────────────────+
                                 │
                                 ▼
+─────────────────────────────────────────────────────────────────+
| 2. 身分驗證引擎 (Authentication Source)                         |
|    ├── 本機認證 (Local Admin): 帳號密碼存儲於本機資料庫          |
|    └── 遠端認證 (Remote Admin): 整合 AD / LDAP / RADIUS / SAML  |
+────────────────────────────────┬────────────────────────────────+
                                 │
                                 ▼
+─────────────────────────────────────────────────────────────────+
| 3. 權限設定檔評估 (Administrator Profile RBAC)                  |
|    ┌───────────────────────────┴───────────────────────────┐    |
|    ▼                                                       ▼    |
| 【 super_admin 】                                    【 Custom / prof_admin 】
| • 根層級全域控制 (Full Access)                       • 各模組細部授權劃分:
| • 獨佔關鍵系統權限:                                    - None (無權限)
|   - 增刪 / 異動其他管理員                               - Read-Only (唯讀檢視)
|   - 系統組態備份與還原 (Backup/Restore)                - Read/Write (讀寫修改)
|   - VDOM 虛擬防火牆全域管理                          • CLI 指令權限裁切
+────────────────────────────────┬────────────────────────────────+
                                 │
                                 ▼
+─────────────────────────────────────────────────────────────────+
| 4. 模組功能授權執行 (FortiOS Functional Areas)                 |
|    • Network / System / Firewall & Objects / Security Profiles   |
|    • VPN / User & Devices / Security Fabric / FortiView & Logs   |
+─────────────────────────────────────────────────────────────────+

```

* **管理員帳號屬性（Account Attributes）**：
    * **內建管理者（Built-in Admin）**：系統預設使用者名稱為 `admin`，預設無密碼；此帳號具備系統底層標識，在系統中**無法被刪除**，但允許變更密碼、套用信任主機與綁定雙因子認證。
* **認證模式解耦**：支援本機自建（Local）與外部身分目錄整合（Remote，如 Windows AD、LDAP、RADIUS 等），遠端帳號可經由群組配對自動繼承權限設定檔。

* **權限範本配置維度（Profile Permissions）**：
    * 管理者設定檔決定該帳號在 FortiOS 系統各功能區塊的讀寫範圍（None、Read-Only、Read/Write）。
    * 支援 CLI 專屬權限控制，可針對 `config`、`diagnose`、`execute`、`get`、`show` 等指令集進行顆粒度限制。

### Key Findings / System Hierarchy（核心發現與體系）

#### 管理者設定檔（Profile）權限位階對比

* **super_admin（超級管理員）**
    * 系統預設且不可刪除的最高權限設定檔，類似 Linux 的 Root 權限。
    * 具備所有功能模組的完全存取權，且僅有此層級能執行全系統備份/還原、增刪其他管理者及進階韌體升級操作。
    * 預設內建 `admin` 帳號預設指派此設定檔。

* **prof_admin（預設維運設定檔）**
    * 系統預設建立的次級管理設定檔，管理員可進一步自訂調整。
    * 擁有一般安全策略、物件與網路的讀寫能力，但受限於關鍵系統級操作（無法變更其他具備更高權限的管理員、限制全域備份）。

* **自訂設定檔（Custom Profiles）**
    * 依據組織維運矩陣（如 Helpdesk、資安稽核員、網路工程師）建立，可彈性針對 10 餘種系統模組單獨配置權限。

#### 系統功能模組之授權控制矩陣

```text
[FortiOS 權限矩陣分配維度]
  ├── Security Fabric      (None / Read / Read-Write)
  ├── FortiView & Monitors (None / Read / Read-Write)
  ├── Network Configuration(None / Read / Read-Write)
  ├── Policy & Objects     (None / Read / Read-Write)
  ├── Security Profiles    (None / Read / Read-Write)
  ├── VPN Configuration    (None / Read / Read-Write)
  ├── User & Authentication(None / Read / Read-Write)
  ├── System Settings      (None / Read / Read-Write)
  ├── Log & Report         (None / Read / Read-Write)
  └── CLI Commands Access  (Disabled / Full / Custom: config, diag, exec, get, show)

```

### Implications / Practical Insights（結論與實務意涵）

* **最小特權原則與防禦加固（Hardening Best Practices）**：
    * **停用或嚴格管控預設 `admin**`：出廠預設的 `admin` 帳號往往是暴力破解與字典攻擊的首要目標。在生產環境中，應設置高強度密碼、強制啟用雙因子認證（2FA/FortiToken），或在建立其他具備 `super_admin` 的替代帳號後，將預設帳號降級或專門留作應急破門帳號（Break-glass Account）。
    * **強制配置信任主機（Trusted Hosts）**：管理員帳號應綁定特定的內部維運網段或管理跳板機 IP（如指定遮罩為 `/32` 或特定 `/24` 網段），徹底防堵來自非預期網段的橫向滲透或掃描探測。

* **維運分工與審計合規（Operational Role Delegation）**：
    * **角色分權（RBAC）劃分**：日常維運應避免全員使用 `super_admin`。資安審計人員應套用全域 `Read-Only` 設定檔；一線支援人員僅開放 `Log & Report` 與 `FortiView`；系統組態備份與帳號異動等核心操作則嚴格鎖定於資深架構師層級。

    * **集中化驗證整合**：針對企業跨節點管理架構，應優先串接 Active Directory 或 LDAP 身分庫，當維運人員離職或轉調時，可於企業中心端即時註銷管理存取權限，避免本地靜態帳號長期殘留帶來的資安漏洞。