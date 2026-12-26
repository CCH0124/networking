# Fundamental Maintenance

## Backup and restore

### Background / Objective（背景與核心目的）

* 核心情境與動機：企業邊界防火牆 FW1（管理介面 port5: 192.168.100.200，韌體 v7.6.3 build3510）承載著網路介面、路由表、安全策略與 VPN 隧道等核心組態；在進行重大變更（如修改 DNS 設定）或遭遇硬體故障前，必須建立可靠的組態備份機制以確保業務連續性。
* 欲解決之核心問題 / 技術缺口：
    * **防止組態設定檔內含機密外洩**：明文組態檔（Cleartext .conf）會直接暴露設備管理架構與部分配置細節，需透過加密備份（Encrypted Backup）防止未授權人員讀取或竄改組態後重新載入。
    * **兼顧單機快速操作與集中化自動化維運**：透過圖形化介面（GUI）本地端備份與命令列介面（CLI）TFTP 遠端備份雙軌架構，滿足日常臨時變更前手動快照與伺服器集中備份的雙重需求。

### Methodology / Architecture（方法與雙模式架構設計）

![alt text](images/12-1.png)

如上圖所示，FW1（192.168.100.200）提供兩條獨立的組態備份與還原資料路徑：左側透過 HTTPS 管理連線將加密或明文 .conf 檔下載至管理員本機瀏覽器；右側則經由管理交換器 MGMT-SW（192.168.100.0/24）透過 TFTP 協定（UDP 69）與網域伺服器 AD / Tftpd64（192.168.100.230）雙向傳輸備份檔。

#### 方法一：圖形化介面（GUI）本地備份與還原流程

1. 下載加密與明文組態備份
    * 點擊右上角管理員帳號 `admin > Configuration > Backup`，將 `Backup to` 設為 `Local PC`、`File format` 選取 `FortiOS`（亦可選 `YAML` 格式）。
    * 開啟 `Encryption` 開關並輸入密碼點擊 OK 下載加密檔（如 FW1_7-6_3510_202506201109.conf）；隨後再關閉 `Encryption` 下載一份明文對照檔（如 FW1_7-6_3510_202506201117.conf）。
    * 驗證方式：開啟瀏覽器下載清單並以文字編輯器檢視兩個檔案，確認加密檔內容呈現亂碼密文，而明文檔完整顯示 CLI 設定指令。

2. 執行組態變更與 GUI 還原
    * 於 `Network > DNS` 修改 DNS 伺服器位址以模擬誤操作，接著點擊 `admin > Configuration > Restore`。
    * 選擇 `Local PC` 並點擊 `Upload` 上傳先前下載的加密備份檔，輸入解密密碼後點擊 OK，並在系統跳出重啟確認視窗時點擊 OK 觸發設備自動重開機。
    * 驗證方式：待設備重開機完成並重新以 admin 登入後，前往 `Network > DNS` 確認 DNS 位址已成功還原為備份前的 8.8.8.8 與 1.1.1.1。

#### 方法二：命令列介面（CLI）透過 TFTP 伺服器備份與還原

1. 前置準備 TFTP 伺服器（AD: 192.168.100.230）
    * 在 Windows Server（192.168.100.230）啟動 Tftpd64，將 Server interfaces 綁定至 192.168.100.230（避免預設使用 Loopback 介面），並將 Current Directory 指定為桌面路徑。
    * 驗證方式：確認 Tftpd64 主視窗的介面下拉選單顯示 192.168.100.230，且 FW1 可透過 execute ping 192.168.100.230 正常連通管理網段。
2. CLI 執行備份與還原指令：

    ```
    # 1. 將組態備份上傳至 TFTP 伺服器（檔名可自訂，此處為 FW1-Backup）
    execute backup config tftp FW1-Backup 192.168.100.230

    # 2. 從 TFTP 伺服器下載指定備份檔並還原（輸入 y 確認重開機）
    execute restore config tftp FW1-Backup 192.168.100.230
    ```

    * 驗證方式：執行備份時 CLI 顯示 `Send config file to tftp server ok.` 且伺服器桌面出現 FW1-Backup 檔案；執行還原時 CLI 顯示 `Get file from TFTP server OK`. 與 `File check ok.`，設備重啟完成後即可正常登入。

    > ![WARNING]
    > 還原全域系統組態（Global System Configuration）會直接覆寫現有設定並強制防火牆立即重開機（Reboot），執行前務必確認已處於維運時段。重開機啟動後若終端出現 The config file may contain errors. 提示，請立即執行 diagnose debug config-error-log read 檢視是否有跨版本或硬體介面不相容的語法錯誤。

### Key Findings / System Hierarchy（核心體系與檔案結構對比）

#### 加密與明文組態檔標頭（Header）結構差異
無論是否啟用加密，FortiGate 組態檔的第一行皆以明文標頭（Header）記錄目標設備型號與韌體建置編號，供系統在還原前校驗檔案相容性：

|比較維度|加密組態備份檔（Encrypted .conf）|明文組態備份檔（Cleartext .conf）|
|---|---|---|
|首行標頭格式|#FGBK|6|FGVMK6|7|06|3510|（包含加密標記 #FGBK、平台代號 FGVMK6 與韌體版本 7.06.3510）|#config-version=FGVMK6-7.6.3-FW-build3510-250415:opmode=0:vdom=0:user（明文列出機型、版本、運作模式與 VDOM 狀態）|
|主體內容可讀性|第二行起全數為不可讀二進位密文，必須輸入正確備份密碼方能還原載入|完整呈現純文字 CLI 組態指令（如 config system global、set admintimeout 480），可直接用編輯器修改|
|安全與適用場景|防止防火牆拓撲、IP 規劃與管理細節外洩，為日常異地保存之標準首選|僅適合在受控隔離環境下進行人工組態比對（Diff）、批次腳本改寫或跨機型轉換（FortiConverter）|

#### GUI 與 CLI 備份還原模式技術對照

|評估指標|GUI 網頁備份與還原（HTTPS）|CLI TFTP 備份與還原（UDP 69）|
|---|---|---|
|傳輸加密性|傳輸過程受 HTTPS（TLS）加密保護，且支援檔案層級密碼加密|TFTP 為明文傳輸協定（無傳輸加密），僅限於受隔離的帶外管理網段（OOB MGMT）內使用|
|檔案格式支援|支援原生 FortiOS（.conf）與 YAML 雙格式匯出|匯出標準 .conf 組態檔（CLI 亦支援 ftp、sftp、scp 與 usb 等協定）|
|自動化與集中化能力|仰賴管理員手動點擊瀏覽器操作，適合單機臨時變更快照|可搭配 FortiOS Automation Stitch（自動化排程）定期自動推送至集中備份伺服器|

### Implications / Practical Insights（結論與實務維運意涵）

* 建立「先加密、後傳輸」的企業備份標準：
    * 雖然在 GUI 關閉加密或使用傳統 TFTP 備份在實驗室測試十分便捷，但在正式生產環境中，組態檔內包含網路拓撲、策略規則與雜湊憑證。建議優先在 CLI 改用支援傳輸加密的 SFTP / SCP（execute backup config sftp）取代明文 TFTP，並在所有手動匯出備份時強制啟用 Encryption 且妥善保管解密密碼。

* 跨韌體版本與跨設備還原檢查清單：
    * 組態檔首行的 `#FGBK` 或 `#config-version` 標頭嚴格綁定硬體型號（Model）與韌體建置號（Build Number）。若將舊版韌體的備份檔還原至新版設備，或將實體機組態還原至虛擬機，系統會在開機時嘗試進行語法升級轉換；管理員務必在設備重啟後第一時間執行` diagnose debug config-error-log read`，逐條排查是否有介面名稱不符或廢棄指令遭略過，避免因部分安全策略遺失而產生防護缺口。

## Upgrade Firmware

### Background / Objective（背景與核心目的）

* 核心情境與動機：總部虛擬防火牆 FW1（型號 FortiGate-VM64-KVM，管理介面 port5: 192.168.100.200）目前運行 FortiOS v7.6.0 build3401 (Feature)，需安全升級至目標穩定版本 v7.6.3 build3510 以修補已知漏洞並取得最新功能。
* **欲解決之核心問題 / 技術缺口**
    * **避免跳版升級導致組態遺失或無法開機**：跨越多個次要版本直接刷入目標韌體映像檔，可能因組態語法結構不相容而造成部分安全策略在重開機後遭系統略過；必須嚴格遵循官方 Recommended Upgrade Path（建議升級路徑） 循序漸進安裝中介版本。
    * **兼顧線上自動化與離線手動升級彈性**：透過 FortiGuard 註冊授權實現一鍵依序自動升級（Follow Upgrade Path），同時支援指定版本逐步升降級（All Upgrades / Downgrades）與無外網環境下的本地檔案上傳（File Upload）。

### Methodology / Architecture（方法與升級路徑架構）

![alt text](images/12-2.png)

如上圖所示，執行韌體升級前必須先透過 Fortinet 官方工具確認中介過渡版本（v7.6.0 → v7.6.2 → v7.6.3），接著在 FW1 的 `System > Firmware & Registration` 頁面依據設備連線與授權狀態選用對應的升級管道，並歷經「組態自動備份 → 映像檔完整性校驗（Image Verification）→ 系統重開機（System Reboot）→ 版本確認」四階段生命周期。

#### 前置作業：查詢官方建議升級路徑

1. 開啟瀏覽器前往 Fortinet 官方升級路徑工具（[https://docs.fortinet.com/upgrade-tool/fortigate](https://docs.fortinet.com/upgrade-tool/fortigate)），在 Product Model 選取 FortiGate-VM-KVM。
2. 將 Current Version 設為 7.6.0F、Target Upgrade Version 設為 7.6.3F 並點擊 Go。
3. 確認系統顯示的建議遷移路徑為 7.6.0 F (build 3401) → 7.6.2 F (build 3462) → 7.6.3 F (build 3510)，驗證目標版本的中繼跳板需求。

#### 執行步驟：三種 GUI 升級作業流程

1. 進入韌體管理中心並選擇升級範圍
    * 登入 FW1，前往 `System > Firmware & Registration`（舊版 FortiOS 介面名稱為 `System > Firmware`），勾選目標設備 FW1 並點擊 Upgrade（若納管多台設備可點擊 Upgrade all）。
    * 在 `Choose Upgrade Type` 畫面中，選擇 `FortiGate only`（若為企業完整拓撲，亦可選用 `Full Fabric upgrade`）後點擊 Next，確認頁面顯示當前版本 v7.6.0 build3401。
2. 模式 A — 線上自動化依序升級（Recommended + Follow upgrade path）
    * 在 `Recommended` 分頁中確認目標版本顯示為 FortiOS v7.6.3 build3510（屬 GA），勾選 `Follow upgrade path`（系統自動排程安裝 v7.6.0 → v7.6.2 → v7.6.3 多個中介映像檔）。
    * 選擇排程時間（`Immediate` 立即執行或 `Specify` 指定排程），點擊 `Next` 檢視預估耗時（約 30 分鐘內完成），點擊確認並於重啟提示框點選 Yes；待設備自動下載、校驗並多次重開機後，重新登入確認版本更新為 v7.6.3 build3510。

3. 模式 B — 指定版本逐步手動升級（All Upgrades 漸進測試）
    * 切換至 `All Upgrades` 分頁，展開 7.6 版本樹狀選單並手動選取 7.6.1 Feature（v7.6.1 build3457），點擊 `Select` 與 `Next`。
    * 選擇 `Immediate` 立即升級，在 `Review` 畫面點擊 `Confirm and Backup Config`（先自動下載組態備份再執行升級）並於彈窗點擊 Yes 確認重開機。
    * 設備重開機完成後重新登入，前往 `Dashboard > Status` 與 `System > Firmware & Registration` 確認 Firmware 欄位已更新為 v7.6.1 build3457 (Feature)，且畫面提示 A new firmware version is available: v7.6.3；接著可再次透過 Recommended 路徑直接從 v7.6.1 自動升級至 v7.6.3。
4. 模式 C — 離線本地韌體檔案上傳（File Upload）
    * 登入 Fortinet Support Portal（support.fortinet.com）的 Firmware Images 下載中心，進入 /FortiGate/v7.00/7.6/7.6.2 目錄下載對應平台的原始升級映像檔 FGT_VM64_KVM-v7.6.2.F-build3462-FORTINET.out（注意：全新部署虛擬機才使用 .out.kvm.zip，既有設備升級必須下載純 .out 檔）。
    * 回到 FW1 的 `Firmware Selection` 切換至 `File Upload` 分頁，拖曳或上傳該 .out 檔案（系統自動辨識出 FortiOS v7.6.2 build3462），點擊 Next 並確認重開機；重啟後登入確認版本已變更為 v7.6.2。

> ![WARNING]
> 執行任何韌體升級或降級（Downgrade）都會強制設備立即重開機並中斷現行網路連線，正式環境務必安排於維運時段操作。此外，若虛擬機或入門級設備未配置本地日誌磁碟（Disk Storage），系統將停用 Specify 預約排程升級功能並提示 `Specifying an upgrade schedule is not available because the following FortiGates do not have disk storage`，僅能使用 Immediate 立即升級。

### Key Findings / System Hierarchy（核心體系與升級模式對比）

#### 三種韌體升級模式技術規格對照

|升級模式分頁|FortiGuard 註冊與授權需求|升級路徑處理機制|適用網路與維運場景|
|---|---|---|---|
|Recommended（建議自動模式）|必須已完成 FortiCare 註冊且具備有效授權合約，設備需能連線至 FortiGuard 伺服器|勾選 Follow upgrade path 後，系統自動依序下載並安裝所有必要的中介版本，全程全自動執行|具備穩定外網連線的標準企業環境，追求最省時且零人為選錯版本的自動化升級|
|All Upgrades / Downgrades|必須已完成註冊與授權，由 FortiGuard 線上提供完整歷史版本清單|允許管理員手動挑選特定過渡版本逐一升級，或回退（Downgrade）至先前舊版韌體|需分階段跨日逐步驗證功能穩定性，或升級後發現應用相容性問題需緊急降級回退|
|File Upload（本地檔案上傳）|不依賴設備即時外網連線（僅需管理員帳號具備登入 Fortinet Support Portal 下載 .out 檔之權限）|每次僅能上傳單一 .out 映像檔，若跨越多個版本需由管理員依序手動重複上傳與重啟|處於高度隔離的封閉內網（Air-gapped Network），防火牆無法直接連線至 FortiGuard 雲端|

#### 升級生命週期狀態與主控台驗證指標

* 自動化補丁升級開關（Automatic Patch Upgrades）：在 `System > Firmware & Registration` 頂部工具列可切換開啟 `Automatic patch upgrades enabled`，允許系統在偵測到同分支修補版本時自動排程套用。
* 底層主控台（CLI Console）關鍵狀態確認：升級過程中透過實體 Console 或虛擬機終端觀察，系統會依序輸出 `Image verification is okay`（數位簽章與雜湊校驗通過）→ `Firmware upgrade in progress` → `System is going down now`（觸發重開機）；若映像檔損毀或型號不符（例如誤傳 .zip 或其他型號檔案），系統會在校驗階段直接中止並保留原系統開機。

### Implications / Practical Insights（結論與實務維運意涵）

* FortiCare 註冊與 BIOS 安全強制規定
    * 依據 FortiOS-7.4.12-Administration_Guide.pdf，新型號 FortiGate 搭載的強化版 BIOS 規定設備在出廠 7 天試用期滿後，必須完成 FortiCare 註冊並匯入註冊憑證，否則將無法透過 GUI 或 CLI 執行韌體升級；因此在採購新機上線時，應將 FortiCare 註冊列為標準初始化必備步驟。
* 生產環境高可用性（HA）與升級前檢查清單
    * 升級前雙重備份：雖然手動升級精靈提供 `Confirm and Backup Config` 選項，但在生產環境執行重大升級前，仍強烈建議先手動下載一份加密組態備份（Encrypted .conf） 並同時記錄當前的路由表與 VPN 狀態，以便在極端情況下執行跨版本降級還原（因降級有時會重置部分新版本專屬指令）。
    * 閱讀版本發行說明（Release Notes）：在執行 v7.6.0 升至 v7.6.3 或跨大版本遷移前，務必點選精靈中的 Release notes 檢視特殊限制（例如 2 GB 記憶體入門機型在 7.4.4+ 版本移除 Proxy 功能等架構異動），確保升級後現有安全策略與功能運作不受影響。