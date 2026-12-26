# Diagnostics and Troubleshooting

## Packet Capture 

### Background / Objective（背景與核心目的）

* **核心情境與動機**：在日常網路故障排除（Troubleshooting）中，當內部主機（如實驗室內的 Kali Linux 主機 10.0.1.4）反映無法解析網域名稱（DNS）或無法連線至外部網站時，管理員必須確認封包是否已實際抵達邊界防火牆 FW1（管理 IP 192.168.100.200）的內部介面 LAN (port3)，以及防火牆是否收到對端伺服器的回應封包。
* 欲解決之核心問題 / 技術缺口
    * 無需額外實體分接器（Network TAP）即可即時側錄：透過 FortiOS 內建的 `Network > Diagnostics > Packet Capture` 工具，直接在特定網路介面上側錄即時封包標頭（Headers）與十六進位/ASCII 酬載（Packet Data），快速定位連線卡在 ARP 解析、DNS 查詢、TCP 三向交握或應用層回應的哪一個環節。
    * 匯出標準 `.pcap` 進行深度協定解碼：支援將擷取結果下載為標準 `.pcap` 格式匯入 Wireshark 進行專家級封包分析，並可儲存過濾條件範本（Save settings for later）供後續重複排查使用。

### Methodology / Architecture（方法與封包擷取流程架構）

![alt text](images/13-1.png)

如上圖所示，內部區域網路 10.0.1.0/24 的測試主機 10.0.1.4 發出 DNS、HTTP、ICMP 或 ARP 封包後，流經 FW1 的 LAN (port3) 介面；管理員於 `Network > Diagnostics > Packet Capture` 設定監聽條件（預設名稱 port3_root），可選擇 `Basic Filter`（基礎欄位過濾） 或 `Advanced Filter`（tcpdump 語法過濾） 精準捕捉目標封包，並於 Web 介面即時檢視標頭與酬載或下載 .pcap 交由 Wireshark 深度解析。

1. 建立基礎過濾器封包擷取（Basic Filter）
    Network > Diagnostics > Packet Capture
    登入管理介面，前往 `Network > Diagnostics > Packet Capture` 並點擊 `New packet capture`。將 Interface 選為 LAN (port3)、Maximum captured packets 設為 100；在基礎過濾器中將 Host 設為 10.0.1.4、Ports 填入 80、53，點擊 Start capture 開始監聽。
    Verification: 擷取狀態列顯示為運行中（Running），且計數器準備接收符合 10.0.1.4 與埠號 80/53 的封包。

2. 產生 DNS 與 HTTP 測試流量並檢視封包細節
    於終端 10.0.1.4 執行
    在主機（10.0.1.4）開啟終端機執行 `nslookup google.com` 觸發 UDP 53 查詢，接著開啟瀏覽器造訪 google.com 或 youtube.com 觸發 TCP 80/443 連線。返回 FW 點擊該筆擷取紀錄的 View 檢視即時封包列表、標頭（Packet Header）與酬載（Packet Data），或點擊 Download 匯出 .pcap 檔以 Wireshark 開啟。
    Verification: 封包清單中可清楚辨識 10.0.1.4 發往 8.8.8.8:53 的 DNS 查詢/回應，以及 TCP 80 的 SYN、SYN-ACK 與視窗大小（Window Size）標頭資訊。

3. 清理既有擷取工作階段並切換為進階過濾器（Advanced Filter）
    釋放介面監聽鎖定
    由於同一介面無法同時啟動兩個平行擷取任務，先對第一筆任務點擊 `Delete > Capture file and settings` 釋放 `port3` 介面；接著再次點擊 New packet capture 選取 LAN (port3)、將最大封包數設為 5，切換至 `Advanced` 過濾模式並輸入 `src 10.0.1.4`（若需捕捉 ARP 等非 IP 封包，可在基礎模式勾選 Include non-IP packets），點擊 Start capture。
    Verification: 介面順利啟動新的擷取工作階段，無「interface currently in use」衝突提示。

4. 觸發 ICMP 與 ARP 流量並驗證達標自動停止
    於終端 10.0.1.4 執行
    在 10.0.1.4 執行 ping 8.8.8.8 與 nslookup，當捕捉滿 5 個封包後擷取任務自動停止。點擊 View 檢查標頭欄位，完成排查後執行 Delete > Capture file and settings 清除暫存檔以釋放系統記憶體。
    Verification: 擷取清單顯示狀態為已完成（Completed），封包標頭可驗證 ICMP Type 8 / Code 0（Echo Request）與本地網段 ARP 解析封包。

>![WARNING]
> 避免未過濾監聽管理介面引發迴圈風暴
> 在執行 GUI 封包擷取時，應避免在管理員當前登入 HTTPS 網頁介面的實體埠（如本實驗的 MGMT port5: 192.168.100.200）上啟動「無過濾條件」的擷取。即時刷新封包清單的網頁流量本身會不斷產生新的管理封包並再次被側錄，容易形成自我放大的迴圈效應（Loopback Effect）並耗盡設備 CPU 與記憶體。

### Key Findings / System Hierarchy（核心體系與過濾器/檢視階層對比）

#### 基礎過濾器（Basic Filter）與進階過濾器（Advanced Filter）對照

|比較維度|基礎過濾器（Basic Filter）|進階過濾器（Advanced Filter）|
|---|---|---|
|設定介面與語法|圖形化欄位填寫（Host、Ports、Protocol），無需記憶指令語法|直接輸入標準 tcpdump 布林邏輯表達式（如 src 10.0.1.4、host 10.0.1.4 and (port 80 or port 53)）|
|多條件組合彈性|適合單一主機搭配多個埠號（如 80、53）的快速過濾|支援精細的方向性（src / dst）、子網段（net）與邏輯運算（and、or、not）|
|非 IP 封包支援|勾選 Include non-IP packets 即可一併捕捉 ARP、STP 等第二層訊框|須於 tcpdump 語法中明確包含協定關鍵字（如 arp or host 10.0.1.4）|
|適用排查情境|一般快速定位特定用戶端主機的網頁、DNS 或單一協定連通性問題|複雜多網段交叉排查、過濾特定 TCP 旗標或排除大量背景雜訊流量|

#### 擷取任務生命週期與介面鎖定機制

* 單一介面獨占鎖定：在 FortiOS GUI 中，同一張網路介面同一時間僅允許存在一筆封包擷取設定；若前次任務尚未移除，直接對同一介面新增擷取會跳出介面使用中提示。

* 範本複用與空間清理：點擊 `Save settings for later` 可保留介面與過濾條件供日後一鍵 `Restart` 重複抓包；完成除錯後應選擇 `Delete > Capture file and settings` 徹底刪除紀錄與暫存檔案，避免佔用系統有限的緩衝記憶體。

### Implications / Practical Insights（結論與實務除錯意涵）

* 硬體加速卸載（NPU/ASIC Offload）對封包擷取的影響：
    * 在具備專屬網路處理器（NP6/NP7）的 FortiGate 實體機型上，一旦連線完成初始建立並被卸載至硬體晶片轉發，後續封包將繞過核心 CPU，導致 GUI Packet Capture 與 CLI `diagnose sniffer packet` 僅能看到連線開頭的幾個封包（如 TCP 三向交握）而看不到後續傳輸資料。在針對已建立的長連線進行深層抓包除錯時，通常需要在對應的防火牆策略上暫時關閉硬體加速（`set auto-asic-offload disable`），排查完畢後再重新啟用。

* Packet Capture 與 Debug Flow 的互補診斷策略：
    * Packet Capture（封包擷取） 回答的是「封包有沒有進出這張網卡？封包內容是什麼？」；若確認封包已進入 LAN (port3) 卻未從 WAN 送出，則應搭配同在 Network > Diagnostics 下的 Debug Flow（除錯流追蹤 / diagnose debug flow），進一步檢視封包是被哪一條 Firewall Policy 拒絕、路由查表失敗或是觸發了逆向路徑轉發檢查（RPF Check）。

## Packet Sniffing Commands 

### Background / Objective（背景與核心目的）
* 核心情境與動機：當網路連通性發生異常，或需要透過 SSH / Console 直接在邊界防火牆 FW1（管理 IP 192.168.100.200）即時驗證封包進出狀態時，圖形化介面（GUI Packet Capture）受限於單一介面鎖定與網頁操作延遲，難以同時跨多張網卡快速比對封包流向。
* 欲解決之核心問題 / 技術缺口
    * 跨介面即時封包追蹤（Multi-Interface Visibility）：透過 FortiOS 內建的 `diagnose sniffer packet` 指令，可指定單一介面（如 port3）或同時監聽所有介面（any），即時觀察封包從內部介面進入（in）並從外部介面轉發離開（out）的完整路徑。
    * 高流量環境下的精準過濾與控制：結合標準 tcpdump 語法過濾特定來源/目的 IP、通訊埠與協定，並透過 verbose（1–6 級）、count（封包上限）與時間戳參數精確控制輸出內容，避免終端畫面遭背景廣播封包淹沒。

### Methodology / Architecture（語法結構與監聽實驗架構）

FortiGate CLI 封包嗅探器直接掛載於核心網路堆疊上，能在不影響正常流量轉發的前提下即時鏡像封包標頭與酬載內容。

![alt text](images/13-2.png)

如上圖所示，指令由五個依序排列的位置參數構成；在實驗室拓撲中，測試端主機 PC4 / Attacker（10.0.1.4）向外部 8.8.8.8 發送 ICMP Ping 或向 DMZ 伺服器 SRV1（10.0.2.1:80）發送 HTTP 請求，流量經由 LAN-SW 進入 FW1 的 LAN (port3) 介面，管理員即可在 CLI 終端機依據不同過濾條件與詳細度層級即時側錄封包互動。

#### CLI 指令完整語法架構

```bash
diagnose sniffer packet <interface> '<filter>' <verbose> <count> <tsformat>
```

* `<interface>`：指定監聽的實體或虛擬介面名稱（如 port3、wan1、ssl.root），或輸入 any 同時監聽設備上所有網路介面。
* '`<filter>'`：使用單引號包裹的標準 tcpdump 過濾條件（如 'host 10.0.1.4 and port 80'）；若輸入空引號 '' 或省略，則捕捉該介面上所有流量。
* `<verbose>`：輸出詳細度等級，範圍為 1 至 6（預設為 1）。
* `<count>`：指定捕捉多少個封包後自動停止（例如 5）；若省略或設為 0，則持續執行直到手動按下 Ctrl + C 中斷。
* `<tsformat>`：時間戳顯示格式，支援 a（UTC 絕對時間）、l（本地系統時間），或省略以顯示自啟動嗅探起的相對秒數。

#### 實驗室漸進式過濾與驗證執行流程

1. 無過濾器全流量觀察（port3）
    * 執行 diagnose sniffer packet port3（不加過濾條件），同時在 Kali Linux（10.0.1.4）執行 traceroute cnn.com，按下 Ctrl + C 後可觀察到高達 112 個封包，除了目標的 UDP 追蹤封包外，還夾雜大量背景 ARP 查詢與 LLDP（鏈路層發現協定）廣播雜訊。

2. 單一主機過濾（host）
    * 執行 `diagnose sniffer packet port3 'host 10.0.1.4'` 並於終端執行 ping 8.8.8.8，畫面立即過濾掉無關雜訊，僅清晰呈現 10.0.1.4 發往 8.8.8.8 的 icmp: echo request 與回傳的 icmp: echo reply。

3. 交集（and）與聯集（or）複合條件過濾
    * 雙主機交集（and）：執行 `diagnose sniffer packet port3 'host 10.0.1.4 and host 8.8.8.8'`；此時在終端 ping 1.1.1.1 不會觸發任何輸出（僅滿足單一條件），唯有 ping 8.8.8.8 時才會捕捉封包。
    * 主機與通訊埠交集（and port）：執行 `diagnose sniffer packet port3 'host 10.0.1.4 and port 80'`；此時 ICMP Ping 均被排除，唯有當 10.0.1.4 透過瀏覽器連線至 DMZ 網頁伺服器 10.0.2.1:80 時，終端才會印出 TCP SYN、SYN-ACK 等網頁交握封包。
    * 多主機聯集（or）：執行 `diagnose sniffer packet any 'host 10.0.1.4 or host 1.1.1.1'`，只要滿足任一 IP 條件（無論存取 1.1.1.1 或 8.8.8.8）皆會被捕捉。
4. 詳細度層級（4 / 5 / 6）、數量限制（5）與時間戳（a / l）組合驗證
    * 執行` diagnose sniffer packet any 'host 10.0.1.4 and host 8.8.8.8' 4 5 a`：系統僅捕捉 5 個封包即自動停止（無需手動按 Ctrl + C），每行開頭精準標示 YYYY-MM-DD HH:MM:SS.ms 的 UTC 絕對時間，並藉由層級 4 顯示進出介面名稱（如 port3 in 與 port3 out）。

> ![WARNING]
> 生產環境高負載嗅探與硬體卸載注意事項
> 在正式生產環境的高流量防火牆上，切勿執行無過濾條件且包含資料酬載的指令（如 diagnose sniffer packet any '' 6），大量終端輸出會急劇消耗管理平面 CPU 並可能導致 SSH 連線卡頓甚至中斷。此外，具備 NPU/ASIC 硬體加速晶片的機型在連線建立後會將封包卸載至硬體轉發，導致嗅探器僅能看到連線開頭的交握封包。

### Key Findings / System Hierarchy（核心體系與參數階層對照）

#### Verbose 詳細度層級（Level 1 至 Level 6）規格對照
FortiOS 將嗅探輸出分為「不含介面名稱（1–3 級）」與「包含介面名稱（4–6 級）」兩大對稱組別，各級別的資訊深度如下：

|Verbose 等級|封包基本標頭（IP/Port/Flag）|進出介面名稱（如 port3 in）|十六進位/ASCII 酬載資料|乙太網路 L2 標頭（MAC）|典型除錯與分析用途|
|---|---|---|---|---|---|
|1|包含|無|無|無|快速確認單一特定介面上是否有目標流量通過|
|2|包含|無|包含（從 IP 層起）|無|檢視應用層明文內容（如 HTTP Header、DNS 查詢字串）|
|3|包含|無|包含（從 Ethernet 層起）|包含|檢查底層 MAC 位址或 VLAN 標籤（802.1Q）異常|
|4|包含|包含|無|無|最常用於跨介面排錯：追蹤封包從哪張介面進（in）、哪張介面出（out）及 NAT 轉換狀態|
|5|包含|包含|包含（從 IP 層起）|無|同時追蹤進出介面路徑與 IP 層/應用層資料內容|
|6|包含|包含|包含（從 Ethernet 層起）|包含|Wireshark 轉換專用：透過 fgt2eth.pl 工具將輸出轉為標準 .pcap 檔案|

#### 時間戳格式（Timestamp Format）與常用過濾語法表

* 時間戳參數對照
    * `a`（Absolute UTC Time）：顯示協調世界時（例如 2025-06-20 15:30:12.104），適合跨時區多台防火牆或與雲端日誌進行時間軸比對。\\
    * `l`（Absolute Local Time）：顯示防火牆系統設定的本地時區時間，便於直接對照本地機房事件紀錄。
    * 預設（省略參數）：顯示自啟動 `diagnose sniffer packet` 指令起算的相對秒數與毫秒（例如 5.717060），適合精確計算請求與回應之間的往返延遲（RTT）。
* 常用 tcpdump 過濾條件速查
    * 指定來源或目的方向：`'src host 10.0.1.4'` 或 `'dst host 10.0.2.1'`
    * 指定網段與排除特定協定：`'net 10.0.1.0/24 and not port 22'`（排除 SSH 管理流量避免畫面洗版）
    * 指定特定傳輸層協定：`'icmp'`、`'udp and port 53' `或 `'tcp[tcpflags] & (tcp-syn) != 0'`（僅捕捉 TCP SYN 連線請求）

### Implications / Practical Insights（結論與實務除錯意涵）

* 善用 `any` 搭配 `Verbose 4` 驗證路由與 NAT 行為：
    * 在排查「內網主機無法上網」或「VPN 隧道流量未通」時，使用 `diagnose sniffer packet any 'host 10.0.1.4 and host 8.8.8.8' 4` 是最高效的診斷手法。透過觀察輸出中是否同時出現 `port3 in 10.0.1.4 -> 8.8.8.8`（內網進入）與 `port1 out 192.168.1.1 -> 8.8.8.8`（外網送出並已完成 SNAT），可立即判斷防火牆是否正確執行了路由選路與來源位址轉換。

* 從 CLI 文本轉換為 Wireshark 封包檔（.pcap）：
    * 當需要針對沒有 GUI 存取權限的純 CLI 設備進行深度協定解析時，可將終端機（如 PuTTY 或 SecureCRT）開啟 `Session Logging` 紀錄功能，執行 `diagnose sniffer packet any '<filter>' 6 0 a`，事後使用 Fortinet 官方提供的 `fgt2eth.pl` 腳本即可將文字檔無損轉換為完整的 Wireshark .pcap 封包檔進行視覺化分析。

## Network Layer T-Shoot Commands

### Background / Objective（背景與核心目的）

* **核心情境與動機**：當企業邊界防火牆 FW1（管理介面 port5: 192.168.100.200）出現對外連線逾時、多 WAN 出口路徑不明或系統效能異常時，僅依賴網頁管理介面（GUI）往往難以精準指定測試來源介面、檢視底層硬體統計或快速確認路由決策細節。
* 欲解決之核心問題 / 技術缺口
    * **打破預設出口盲區**：預設執行 `execute ping` 或 `execute traceroute` 時，系統會依路由表自動選擇出口介面（如本實驗預設走 port1: 192.168.1.1）；若需個別驗證備援線路 port2（192.168.2.1）或內部介面 port3（10.0.1.254）的連通性，必須透過選項參數明確覆寫來源介面或來源 IP。
    * 建立分層排錯框架（Bottom-Up Troubleshooting）：將 L1/L2 介面與 ARP 解析、L3 路由表查核、主動連通探測、工作階段（Session）與系統資源監控整合為標準化 CLI 排查順序，避免在尚未確認底層連通性前就誤判為防火牆崩潰或盲目重啟設備。

### Methodology / Architecture（方法與分層診斷架構）

進行 CLI 故障排除時，建議由底層實體狀態向上層路徑探測與會話監控逐一確認。下圖整理了 FW1 實驗室拓撲各介面 IP 規劃，以及對應的四大診斷層級與核心指令群組：

![alt text](images/13-3.png)

註：圖中路由表卡片標示之三個指令於底層角色不同，`routing-table all` 對應當前生效的路由表，`database `涵蓋含備援在內的完整 RIB，`diagnose ip route list` 則檢視核心層轉發路徑，細節見下方第 3.2 節對照。

依據實際排錯順序，可在 FW1 的 CLI 終端機依序執行下列五個步驟：

1. 驗證底層實體介面、硬體統計與 ARP 對應（L1 / L2）
    執行介面物理狀態、網卡硬體計數器與 ARP 快取查詢，排除實體斷線、雙工不符、MTU 異常或 MAC 位址未解析的問題：
    ```bash
    get system interface physical
    diagnose hardware deviceinfo nic port3
    get system arp
    ```

    * 驗證方式：確認 `port1`、`port2`、`port3` 皆顯示 `status: up`、`duplex: full` 且速率正常；網卡資訊中確認 Link 為 Up、MTU 值正確且無持續攀升的 drop 封包；ARP 表中應可看到直連主機（如 10.0.1.4、10.0.1.2、10.0.1.5、192.168.100.230 及 192.168.2.254）的 IP 與 MAC 對應紀錄。

2. 檢視路由表與核心轉發表（L3 Routing Verification）
    分別確認當前生效的動態/靜態路由、完整候選路由資料庫（含未啟用的備援或黑洞路由）以及核心層（Kernel）轉發表：
    ```bash
    get router info routing-table all
    get router info routing-table static
    get router info routing-table connected
    get router info routing-table database
    diagnose ip route list
    ```

    * 驗證方式：確認往外部（如 8.8.8.8 或 8.8.4.4）存在有效的預設路由指向 port1 或 port2 閘道（192.168.1.254 / 192.168.2.254），且 `diagnose ip route list` 顯示的協定代碼、遮罩、閘道與出口介面與預期拓撲一致。

3. 執行自訂來源的 Ping 與 Traceroute 主動探測（Active Path Probing）
    先透過 `execute ping-options` 或 `execute traceroute-options` 指定測試次數、封包大小（預設 56 data bytes，可改為 100）、出口介面或來源 IP，再發送探測封包；`traceroute` 預設最大 32 跳、每跳 3 個探測封包（84 bytes）：
    ```bash
    # 1. 調整 Ping 參數並指定出口介面或來源 IP
    execute ping-options repeat-count 5
    execute ping-options data-size 100
    execute ping-options interface port2
    execute ping 8.8.4.4

    # 或改以來源 IP 指定（執行前建議先 reset 避免與 interface 衝突）
    execute ping-options reset
    execute ping-options source 192.168.1.1
    execute ping 8.8.4.4

    # 2. 逐跳路徑追蹤（確認下一跳閘道 192.168.1.254 -> 172.x.x.254）
    execute traceroute-options source 192.168.1.1
    execute traceroute 8.8.8.8
    ```

    * 驗證方式：Ping 成功回應時確認封包大小顯示為自訂的 `100 data bytes` 且零掉包；`traceroute` 應逐跳印出第一跳閘道位址與每跳延遲（ms）。測試完畢後立即執行 `execute ping-options reset` 與 `execute traceroute-options reset` 清除黏著設定。

4. 交叉核對活躍會話表與系統效能負載（Session & System Health）
    利用簡潔會話表搭配 grep 過濾確認探測封包的實際來源 IP，並排查 CPU/記憶體瓶頸或單一處理程序異常佔用：
    ```bash
    get system session list | grep 8.8.4.4
    diagnose sys session list
    diagnose sys top
    get system performance status
    ```
    * 驗證方式：於 `get system session list | grep 8.8.4.4` 輸出中確認來源位址對應至預期介面（例如 port1 顯示 192.168.1.1、port2 顯示 192.168.2.1）；在 `diagnose sys top` 中按 Ctrl + C 或 q 退出，並透過 `get system performance status` 確認 CPU 各項比例（user、system、nice、idle）與記憶體餘裕正常。

5. 運用 CLI 階層說明與組態比對定位設定遺漏（Config Inspection）
    忘記指令或懷疑特定模組參數錯誤時，使用 `?` 逐層查詢可用指令，或進入特定組態區塊比較「已修改項目」與「完整預設項目」：
    ```bash
    # 檢視完整設定或特定區塊（如 DNS、靜態路由）
    show full-configuration
    config system dns
        show
        show full-configuration
    end
    config router static
        edit 1
            show
            show full-configuration
        next
    end
    ```

    * 驗證方式：`show` 僅列出與預設值不同的自訂設定，而 `show full-configuration` 會展開該區塊所有參數與預設值（按 q 離開分頁瀏覽），可快速辨識遺漏或誤設的欄位（如 DNS 協定、Timeout、Retry 或靜態路由 Distance/Tag）。


> ![WARNING]
> Sticky 探測參數衝突與重開機風險警示
> `execute ping-options` 與 `execute traceroute-options` 的設定會持續保留在當前 CLI 工作階段中。若先前已指定 interface port5（管理介面），後續直接改設 source 192.168.2.1（port2 IP）卻未先執行 `execute ping-options reset`，將因出口介面與來源 IP 不匹配而導致 network is unreachable 或發包錯誤；這往往不是防火牆當機。此外，execute reboot（確認輸入 y）會立即中斷所有生產流量，正式環境應於完成上述路由與參數重設檢查後，確認有必要且處於維運時段再執行。

### Key Findings / System Hierarchy（核心體系與指令對照）

#### 常用第三層與系統層 CLI 排錯指令總覽

|診斷層級|指令語法|核心用途與觀察重點|
|---|---|---|
|L1 / L2 介面與硬體|`get system interface physical`|檢視所有實體埠的運作模式（static/DHCP）、IP、Link 狀態（up/down）、速率與全/半雙工|
|L1 / L2 網卡計數器|`diagnose hardware deviceinfo nic <port>`|查詢驅動程式版本、匯流排、MAC 位址、MTU 大小，以及收發封包/位元組、壓縮與丟棄（drop）統計|
|L2 / L3 位址映射|`get system arp`|確認 IPv4 位址與 MAC 位址映射關係及其所屬介面/VLAN（如 VLAN20、VLAN30）|
|L3 路由表查詢|`get router info routing-table <all|static|connected|ospf|bgp|rip|database>`|檢視生效中的動態/靜態路由或完整路由資料庫（database）|
|L3 核心轉發表|`diagnose ip route list`|顯示底層核心路由表，含協定代碼、子網遮罩、下一跳閘道與出口介面|
|主動連通探測|`execute ping <dest> / execute ping-options <opt>`|測試 L3 可達性；支援調整 interface、source、repeat-count、data-size、interval、pattern、timeout、ttl 與 reset|
|逐跳路徑追蹤|`execute traceroute <dest> / execute traceroute-options <opt>`|追蹤封包經過每一跳閘道的路徑與延遲；支援調整 device、source、vrf（虛擬路由轉發）與 reset|
|會話表檢視|`get system session list / diagnose sys session list`|前者為精簡摘要適合搭配 | grep <IP> 快速過濾來源；後者顯示完整會話旗標、NAT 與策略詳細資訊|
|系統效能與程序|`diagnose sys top / get system performance status`|即時追蹤 CPU/記憶體佔用最高的處理程序（類似 Linux top），或取得 CPU（user/system/nice/idle）、記憶體與連線數快照|
|組態查核與重啟|`show` / `show full-configuration` / `execute reboot`|檢視目前自訂組態、展開含預設值之完整組態，或執行系統重開機|

#### 關鍵差異與實驗異常成因解析

* 為何在教學示範中 `port3` 與 `port5` Ping `8.8.4.4` 會失敗
    * 當 `execute ping-options interface port3` 強制將封包從內部 `LAN` 介面（10.0.1.0/24）送往公網 8.8.4.4 時，由於 port3 後方並無通往網際網路的預設路由閘道，系統回傳 `Network is unreachable` 屬預期現象。
    * 同理，port5（192.168.100.200）為帶外管理網段，除非管理網段另有對外閘道且路由指向 port5，否則強制從 port5 探測外網亦會失敗。
    * 當後續切換為 `source 192.168.2.1` 或 `192.168.1.1` 時，若先前設定的 `interface port5` 並未執行 `execute ping-options reset` 清除，便容易造成介面與來源 IP 衝突失敗（未必是設備崩潰）。
* 三大路由指令的分工差別
    * `get router info routing-table all`：僅顯示目前被系統選中、真正負責導向封包的「最佳生效路由（Active Routes）」。
    * `get router info routing-table database`：顯示所有已知的候選路由（含管理距離 AD 較高而處於待命狀態的備援靜態路由或 Blackhole 路由）。
    * `diagnose ip route list`：直接檢視 Linux 核心層實際使用的轉發路由項目，便於排查策略路由（Policy Route）或 SD-WAN 與一般靜態路由交互異常。

* FortiOS CLI 五大頂層動詞結構：按下 `?` 即可看見 `config`（進入修改模式）、`get`（查詢即時狀態與統計）、`show`（查詢設定語法）、`diagnose`（底層硬體與除錯追蹤）與 `execute`（執行即時動作，如 ping、備份、重啟）。

### Implications / Practical Insights（結論與實務除錯意涵）

* 建立標準 `ping-options reset` 肌肉記憶：每次透過 `execute ping-options` 或 `execute traceroute-options` 完成特定線路測試後，養成立即執行 `reset` 的習慣，避免下次測試時忘記先前鎖定了 `interface port2` 或 `data-size 100`，造成後續所有連通性判讀失真。
* 善用 `| grep` 取代全表傾倒：在高併發的正式防火牆上，直接執行 `get system session list` 或 `diagnose sys session list` 會傾倒數萬行會話並造成 `SSH` 畫面凍結；實務上務必加上過濾管道（如 get system session list | grep 8.8.4.4）或先以 `diagnose sys session filter dst 8.8.4.4` 限定條件後再讀取。
* 從 L1/L2 到 L3 逐層排除再決定重啟：遇到連線異常時，先以 `get system interface physical`、`diagnose hardware deviceinfo nic` 與 `get system arp` 確認硬體鏈路與 ARP 正常，再以 `get router info routing-table` 驗證路徑；同時可輔以 GUI 的 `Dashboard > FortiView Sessions`（結束殘留異常會話）或前幾單元介紹的 `diagnose sniffer packet` 交叉比對，通常能避免非必要的 `execute reboot` 造成服務中斷。