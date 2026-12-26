# SD-WAN

## Softwar Defined SD-WAN

### Background / Objective（背景與核心目的）

* **核心情境與動機**：現代企業的分支機構（Branch Offices）需要同時存取總部資料中心（Data Centers）、公有雲服務（Cloud Services）與網際網路，並且常混合部署 MPLS 專線、寬頻網路（Broadband）與 4G/5G LTE 等多條廣域網路（WAN）鏈路。傳統 WAN 路由器如同依賴「紙本地圖（Paper Road Map）」從曼徹斯特開車前往倫敦的駕駛，每台設備僅能依據有限的本地端拓撲與靜態路由度量值（Metric）獨立決策，無法預先得知前方路徑是否發生壅塞或事故。
* **欲解決之核心問題 / 技術缺口**：傳統路由協定對線路品質劣化缺乏感知能力，往往在連線完全中斷後才被動切換，無法防範高延遲（Latency）、抖動（Jitter）與封包遺失（Packet Loss）對關鍵業務的衝擊。FortiGate 軟體定義廣域網路（SD-WAN）如同結合即時衛星圖資的「GPS 導航系統」，透過集中化控制平面與主動健康偵測，動態將應用流量導向品質最佳的鏈路，並大幅簡化多 WAN 介面的策略與路由管理。

### Methodology / Architecture（方法與架構設計）

在 FortiOS 7.4.12 架構中，SD-WAN 將底層異質實體連線抽象化為統一的邏輯介面與區域，並透過三大核心引擎進行智慧選路：

```text
+-----------------------------------------------------------------------------+
|                    內部區域網路 (Internal LAN / Users)                       |
+--------------------------------------+--------------------------------------+
                                       │
                                       ▼
+-----------------------------------------------------------------------------+
|                FortiGate SD-WAN 控制與決策平面 (Control Plane)               |
|                                                                             |
|  1. 統一防火牆策略與路由 (Simplified Policy & Routing)                       |
|     • 單一靜態路由: 0.0.0.0/0 ──► 指向 SD-WAN Zone (如 virtual-wan-link)     |
|     • 單一安全策略: LAN ──► SD-WAN Zone (套用一次即可涵蓋所有成員介面)        |
|                                                                             |
|  2. 智慧選路引擎 (Traffic Steering Engine — 由上而下循序比對)                 |
|     ├── [Explicit Service Rules] (最多 4,000 條規則 / VDOM)                  |
|     │     • 識別條件: 來源/目的 IP、User Group、Application (DPI)、ISDB      |
|     │     • 選路策略: Manual / Best Quality / Lowest Cost (SLA)             |
|     └── [Implicit Rule] (預設隱含規則 — ECMP 負載平衡)                        |
|           • 演算法: Source IP / Sessions / Spillover / Src-Dst IP / Volume  |
|                                                                             |
|  3. 主動健康偵測 (Performance SLA / Health Checks)                          |
|     • 定期發送探針 (Ping/HTTP/DNS/TWAMP) 測量各鏈路 Latency、Jitter、Loss    |
+-------+------------------------------+------------------------------+-------+
        │ (Member 1)                   │ (Member 2)                   │ (Member N)
        ▼                              ▼                              ▼
+---------------+              +---------------+              +---------------+
|  MPLS 專線    |              | 寬頻 Broadband |              |  4G/5G LTE    |
| (Underlay 1)  |              | (Underlay 2)  |              | (或 IPsec VPN)|
+-------+-------+              +-------+-------+              +-------+-------+
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       ▼
         [ 總部資料中心 (Data Centers) / 雲端服務 (Cloud) / 網際網路 ]

```

* **SD-WAN 邏輯抽象與區域架構（Members & Zones）**：
    * 將 1 至 255 個底層傳輸連線（Underlays，如 MPLS、光纖寬頻、LTE）或覆蓋網路（Overlays，如 IPsec VPN 通道介面）納管為 SD-WAN 成員（Members），並歸屬至邏輯區域（SD-WAN Zones，預設為 `virtual-wan-link`）。
    * 在 FortiOS 7.4.12 中，管理員僅需針對 SD-WAN Zone 建立一組靜態路由與防火牆策略，該規則即自動套用至該區域內的所有成員介面，徹底消除逐條介面重複設定的負擔。


* **主動式服務水準協議偵測（Performance SLA / Health Checks）**：
    * 系統定期透過 ICMP、HTTP、DNS、TCP/UDP Echo 或 TWAMP 協定對外部或總部目標伺服器發送探針，即時量測每條成員鏈路的 **延遲（Latency）**、**抖動（Jitter）** 與 **封包遺失率（Packet Loss）**。
    * 當某條鏈路的品質指標超出預設 SLA 門檻，或連續探測失敗達指定次數時，SD-WAN 引擎會立即將其標記為異常並無縫將流量切換至健康鏈路。

* **應用層識別導向（Application & ISDB Steering）**：
    * 整合 FortiGate 深層封包檢測（DPI）與網際網路服務資料庫（ISDB），能依據具體應用程式（如 Microsoft 365、Zoom、YouTube）或雲端服務分類進行精細化路徑指派。


* **集中化管理與全網可視性（Centralized Control & Visibility）**：
    * 透過 `Network > SD-WAN` 與 `Dashboard > Network` 介面，管理員可於單一畫面監控所有鏈路的閘道狀態、上下行即時頻寬、成本權重（Cost）以及延遲/抖動/掉包率的歷史趨勢圖表。

### Key Findings / System Hierarchy（核心體系與階層）

#### 傳統 WAN 與 FortiGate SD-WAN 核心差異對比

| 比較維度 | 傳統廣域網路（Traditional WAN） | FortiGate SD-WAN |
| --- | --- | --- |
| **路由決策依據** | 靜態度量值（跳數、固定介面成本），缺乏鏈路即時品質感知 | 動態效能指標（Latency、Jitter、Packet Loss）與 SLA 達標狀態 |
| **多鏈路運作模式** | 常見為主備模式（Active/Passive），備援線路平時閒置浪費 | 支援多活併行（Active/Active），可依策略與負載平衡演算法同時利用多條線路 |
| **組態與維運複雜度** | 須為每條 WAN 介面獨立建立路由與防火牆策略，擴展性低 | 抽象為單一 SD-WAN 邏輯區域，策略與路由集中配置一次即可全域生效 |
| **應用層顆粒度** | 僅能依據 L3/L4（IP 位址與通訊埠）進行粗略分流 | 支援依據 L7 應用程式簽章（App Control）與 ISDB 服務進行智慧選路 |
| **故障切換速度** | 仰賴路由協定收斂時間，切換期間易造成語音或視訊連線中斷 | 毫秒/秒級主動探針偵測，超越 SLA 門檻即主動平滑切換路徑 |

#### SD-WAN 規則選路策略階層（Service Rules vs. Implicit Rule）

依據 `FortiOS-7.4.12-Administration_Guide`，封包進入 SD-WAN 引擎後採「由上而下（Top-Down）」循序比對明確定義的 **SD-WAN 服務規則（Explicit Service Rules）**；若均未命中，則交由最底層的 **隱含規則（Implicit Rule）** 處理：

| 策略層級與名稱 | SLA 依賴性 | 運作邏輯與選路機制 | 典型適用場景 |
| --- | --- | --- | --- |
| **Manual（手動策略）** | 不使用 SLA | 嚴格依照管理員指定的介面優先順序轉發流量；亦可於內部啟用負載平衡（Load Balance） | 強制特定網段或測試主機固定走指定 ISP 線路 |
| **Best Quality（最佳品質）** | 必須綁定 SLA | 依據選定的單一效能指標（Latency、Jitter、Packet Loss、Bandwidth 或綜合加權）即時選出品質最優的鏈路 | 語音通話（VoIP）、視訊會議等對延遲與抖動極度敏感的即時互動業務 |
| **Lowest Cost (SLA)（最低成本）** | 必須綁定 SLA | 篩選出所有符合 SLA 門檻的鏈路後，優先選用介面 Cost 值最低者；若啟用 Load Balance（舊版 *Maximize Bandwidth*），則在所有符合 SLA 的鏈路間平均分擔流量 | 優先使用月租制固網寬頻（低 Cost），僅當固網品質不達 SLA 時才切換至按量計費的 5G/LTE（高 Cost） |
| **Automatic（自動策略）** | 必須綁定 SLA | 舊版相容策略，依據 SLA 檢測排名自動挑選指定順位（Rank）的介面 | 向下相容舊版 FortiOS 的分級排程需求 |
| **Implicit Rule（隱含規則）** | 不使用 SLA | 當流量未匹配任何自訂規則時觸發，透過等價多路徑（ECMP）演算法在所有可用成員間分配流量 | 作為全域預設出口規則，承接一般未分類的常規上網流量 |

#### 隱含規則負載平衡演算法體系（Load-Balancing Algorithms）

在 FortiOS 7.4.12 的預設隱含規則中，支援五種等價多路徑（ECMP）流量分配演算法：

1. **Source IP（`source-ip-based`，預設值）**：依據來源 IP 進行雜湊，確保同一台內部主機發起的所有連線皆走同一條 WAN 鏈路，避免網銀或加密網站因來源公網 IP 跳動而遭強制登出。
2. **Sessions（`weight-based`）**：依據管理員為各成員介面設定的權重比例（Weight），按比例分配新建工作階段（Session）的數量。
3. **Spillover（`usage-based`）**：優先將所有流量集中於主要成員介面，直到該介面的上行或下行頻寬達到設定的溢出閾值（Threshold）後，才將新增流量導向下一條備援介面。
4. **Source-Destination IP（`source-dest-ip-based`）**：依據「來源 IP + 目的 IP」組合雜湊分配路徑，使單一用戶端連線至不同外部伺服器時能分散至不同鏈路。
5. **Volume（`measured-volume-based`）**：SD-WAN 專屬演算法，依據各成員介面設定的流量比例（Volume Ratio）與實際傳輸的封包/位元組累計總量進行動態頻寬比例平衡。

### 4. Implications / Practical Insights（結論與實務意涵）

* **系統規格邊界與部署前置限制**：
    * **單一 VDOM 容量上限**：每個虛擬網域（VDOM）僅能建立 **1 組** SD-WAN 邏輯實體，內部最多可納管 **255 個成員介面**，並配置最多 **4,000 條 SD-WAN 規則**與健康檢查（Health Checks）。
    * **介面納管依賴性檢查**：欲加入 SD-WAN 的實體介面或 VPN 介面，**必須處於未被參照狀態**（不得已綁定於既有的防火牆策略、靜態路由或特定系統服務中）。在現網環境將傳統雙線架構遷移至 SD-WAN 時，必須預先規劃維護時段（Maintenance Window），先移除舊有 WAN 策略與預設路由，再將介面納入 SD-WAN Zone 並重建統一規則。

* **成本、效能與硬體加速權衡（Engineering Trade-offs）**：
    * **混合線路經濟效益最佳化**：建議將高頻寬固定月租線路（如企業光纖）設為低 Cost，將計量付費線路（如 5G/LTE Backup）設為高 Cost，並搭配 **Lowest Cost (SLA)** 策略；如此平時可零額外成本承載全部業務，僅在主線路劣化時自動無感切換。
    * **硬體加速卸載限制（NP Offload Caveat）**：依據 `FortiOS-7.4.12-Administration_Guide`，當使用 **Spillover（`usage-based`）** 演算法進行頻寬閾值導向時，為確保系統能精確即時計算介面吞吐量，對應防火牆策略需停用 ASIC 硬體加速卸載（`set auto-asic-offload disable`），在高流量骨幹節點部署時應評估通用 CPU 負載餘裕。

## SD-Wan components

### Background / Objective（背景與核心目的）

* **核心情境與動機：**企業分支機構在混合使用 MPLS 專線、光纖寬頻（Broadband）與 4G/5G LTE 等多條廣域網路（WAN）鏈路時，若各實體介面各自獨立運作，管理員必須為每條線路分別撰寫防火牆策略與路由規則，且無法即時感知線路品質的細微劣化（如高延遲或封包遺失）。

* **欲解決之核心問題 / 技術缺口：**FortiGate SD-WAN 透過「實體介面虛擬化抽象」、「主動與被動鏈路品質量測」以及「應用層感知政策路由」三大機制，將底層多條異質線路整合為單一邏輯控制平面，實現自動化流量調度、應用程式體驗最佳化與毫秒級故障切換（Failover）。

### Methodology / Architecture（方法與架構設計）

FortiGate SD-WAN 並非單一功能開關，而是由五個緊密耦合的核心組件共同構成閉環式的智慧選路與監控系統：

![alt text](images/10-01.png)

如上圖所示，底層的實體與虛擬介面首先抽象化為 SD-WAN Members 並歸納進 SD-WAN Zone，使上層防火牆策略與靜態路由得以集中引用；同時，Health Checks 持續發送探針並將量測數據回傳給 Performance SLA 引擎評估鏈路健康度，最終由 SD-WAN Rules 結合業務條件與 SLA 狀態做出即時選路決策。

#### 五大核心組件運作機制與配置解析

* 組件一：SD-WAN Members（成員介面）
    * 技術定義：實際承載廣域網路流量的底層傳輸介面（Underlay，如實體 `wan1`、`wan2`、`lte1`）或覆蓋通道介面（Overlay，如 `IPsec VPN` 虛擬介面）。
    * 關鍵規格與用意：單一虛擬網域（VDOM）內最多可納管至 255 / 256 個成員介面（依 FortiOS 7.4.12 平台規格與講義標示）；每個成員可獨立配置預設閘道（Gateway）與線路成本權重（Cost），作為後續選路演算法的基礎指標。

* 組件二：SD-WAN Zone（邏輯安全區域）
    * 技術定義：將多個功能或安全等級相同的 SD-WAN 成員介面納管為單一邏輯群組，系統預設提供 `virtual-wan-link` 區域，管理員亦可依業務拓撲自訂多個區域（例如將網際網路線路與專線分區管理）。
    * 關鍵規格與用意：在 `Firewall Policy`（安全策略）與 `Static Route`（靜態路由）中，管理員僅需引用單一 SD-WAN Zone 而非逐一指定實體埠號，即可讓規則自動套用至區域內所有成員介面，大幅降低大型多線架構的維運複雜度。

* 組件三：Performance SLA（效能服務水準協議）
    * 技術定義：負責定義企業對網路傳輸品質的最低容忍門檻（SLA Targets），並彙整評估各成員鏈路的即時連線表現。
    * 關鍵規格與用意：透過追蹤三大核心指標——**延遲（Latency）**、**抖動（Jitter）** 與**封包遺失率（Packet Loss）**，系統能隨時判斷哪一條 WAN 鏈路處於最佳狀態，並在品質低於門檻時觸發告警或路徑降級。

* 組件四：SD-WAN Rules（智慧選路規則 / 政策路由）
    * 技術定義：控制特定業務流量如何分配至各成員介面的決策引擎，採用 由上而下（Top-Down） 的循序比對邏輯（類似 Policy Route）。
    * 關鍵規格與用意：可依據 L7 應用程式（如 Microsoft 365、Zoom、VoIP）、來源/目的 IP 位址、子網段、通訊埠或協定識別流量，並套用 Manual（手動指定順序）、Best Quality（最佳品質） 或 Lowest Cost (SLA) / Maximum Bandwidth（最低成本與頻寬負載平衡） 策略選出最佳出口。

* 組件五：Health Checks（鏈路健康檢查引擎）
    * 技術定義：隸屬於 Performance SLA 的底層探測與量測執行機制，定期驗證各成員介面的可達性與傳輸品質。
    * 關鍵規格與用意：在 GUI 可直接選用 `Ping`、`HTTP`、`DNS`，透過 CLI（set protocol）更支援 TCP-Echo、UDP-Echo、HTTPS、TWAMP 與 FTP 等協定向目標伺服器（如 8.8.8.8）發送探針；當連續失敗達設定次數時立即判定路徑失效（Path Failure）並將流量無縫切換至備援介面。

### Key Findings / System Hierarchy（核心體系與階層）

#### SD-WAN 五大組件功能與設定層級總覽

|核心組件|所屬網路層級 / 平面|核心配置要素|系統運作角色與價值|
|---|---|---|---|
|SD-WAN Members	|資料平面（Data Plane）|實體埠（wan1/wan2）、虛擬介面（IPsec/VLAN）、Gateway、Cost	| 提供底層實體與邏輯頻寬通道，支援異質網路混用|
|SD-WAN Zone|邏輯抽象層（Abstraction）|預設 virtual-wan-link 或自訂 Zone 群組|統一政策與路由參照介面，實現「一次設定、全域套用」|
|Health Checks|探測監控層（Monitoring）|探測目標 IP/域名、協定（Ping/HTTP/DNS/TCP/TWAMP）、檢測頻率	|週期性驗證鏈路連通性與品質，負責觸發故障切換|
|Performance SLA|品質評估層（Analytics）|Latency、Jitter、Packet Loss 閾值（SLA Targets）|將探測數據轉化為品質評分與 SLA 達標狀態，供選路規則決策|
|SD-WAN Rules|控制決策層（Control Plane）|流量匹配條件（App/IP/Port）、選路策略（Manual/Best Quality/Lowest Cost）|由上而下精準調度應用流量，確保關鍵業務走最佳路徑|

#### 健康檢查量測模式階層（FortiOS 7.4.12 進階機制）

依據 FortiOS-7.4.12-Administration_Guide 與教學示範，Health Check 支援三種量測模式以兼顧精準度與探針開銷：

```text
[ Health Check 鏈路品質量測模式 (detect-mode) ]
  │
  ├── 1. Active（主動模式 — 系統預設）
  │     └── 持續按固定間隔主動發送探針封包（如 ICMP Ping）至目標伺服器，即使無業務流量亦即時掌握品質。
  │
  ├── 2. Passive（被動模式）
  │     └── 不發送額外探針，直接從通過該介面的「真實業務流量（Live Traffic）」計算延遲、抖動與掉包率，零額外頻寬開銷。
  │
  └── 3. Prefer-Passive（混合優先被動模式）
        └── 平日優先利用真實業務流量進行被動量測；若連續 3 分鐘無業務流量通過，則自動切換為主動發送探針維持監控。
```

### Implications / Practical Insights（結論與實務意涵）

* 故障切換（Failover）與回切（Failback）的自動化閉環
    * 當主要線路（如教學示範中的 `wan2`）因實體斷線（`set status down`）或延遲、抖動超出 Performance SLA 門檻時，Health Check 會立即標記該成員為不可用，SD-WAN Rule 隨即將流量無縫切換至備援線路（`wan1`）；一旦 `wan2` 恢復正常並通過連續健康檢查，流量便會自動回切至高優先級線路，全程無需人工介入。
* 生產環境監控目標（Probe Server）設計準則
    * 雙目標冗餘設定：在設定 Performance SLA 的探測伺服器時（如講義範例使用 8.8.8.8），建議至少配置**兩個不同自治系統（AS）的穩定公網 IP**（例如同時填入 8.8.8.8 與 1.1.1.1），避免因單一外部 DNS 伺服器短暫限流或故障，誤判企業本地端 WAN 專線中斷而引發不必要的路由震盪（Route Flapping）。
    * 內網或總部通道偵測：若該 SD-WAN 成員為連回總部的 IPsec VPN 虛擬介面，探測目標應改設為總部內網的核心伺服器或迴圈位址（Loopback IP），方能真實反映整條加密隧道的端到端傳輸品質。

### Example

![alt text](images/10-02.png)

如上圖所示，內部主機 PC2（10.0.1.2）發出的網際網路流量進入 FW1 的 LAN (port3) 後，匹配統一策略 LAN-to-Internet 並查詢預設路由 0.0.0.0/0 導向邏輯區域 Underlay；接著由 SD-WAN 預設隱含規則（Implicit Rule）依據 source-dest-ip-based 雜湊演算法，將不同外部目的地的連線自動分流至 WAN-1 (port1) 與 WAN-2 (port2) 並執行來源位址轉換（SNAT）送出。

#### 建立 SD-WAN 邏輯區域與成員介面（Zones & Members）

* 前往 `Network > SD-WAN > SD-WAN Zones`，點擊 + `Create new > SD-WAN Zone` 建立名為 Underlay 的自訂區域（與系統預設的 virtual-wan-link 並列）。
* 點擊 + `Create new > SD-WAN Member`，依序將 WAN-1 (port1)（Gateway `192.168.1.254`）與 WAN-2 (port2)（Gateway `192.168.2.254`）加入 Underlay 區域，Cost 均維持 0、Status 為 Enabled。

#### 配置統一預設路由與負載平衡演算法（Static Route & Algorithm）

* 前往 Network > Static Routes，新增目的網段為 0.0.0.0/0.0.0.0 的預設路由，並將 Interface 直接指定為 Underlay（此時系統會自動隱藏手動輸入 Gateway IP 的欄位，改由各 SD-WAN 成員各自的閘道接管）。

* 透過 FortiGate CLI 設定 SD-WAN 預設隱含規則的負載平衡模式：

    ```bash
    config system sdwan
        set load-balance-mode source-dest-ip-based
    end
    ```
#### 建立統一防火牆與 NAT 策略（Firewall Policy）

* 前往 Policy & Objects > Firewall Policy，建立 LAN-to-Internet 策略：設定 Incoming interface 為 LAN (port3)、Outgoing interface 為 Underlay、Source 與 Destination 為 all、Service 為 ALL，並啟用 NAT（Use Outgoing Interface Address）。

## SD-WAN Source IP Load Balancing Method

### Background / Objective（背景與核心目的）

* 核心情境與動機：在總部邊界防火牆 FW1（管理 IP 192.168.100.200）已建立包含 WAN-1 (port1)（閘道 192.168.1.254）與 WAN-2 (port2)（閘道 192.168.2.254）的 Underlay 雙線 SD-WAN 區域後，管理員需決定預設隱含規則（Implicit (sd-wan)）如何將內部區域網路（10.0.1.0/24）的多台主機流量分配至兩條 ISP 線路。

* 欲解決之核心問題 / 技術缺口：
    * 來源會話黏著性（Session Stickiness）：許多外部網路服務（如網路銀行、企業雲端入口、SSL/TLS 身分驗證系統）會檢查用戶端的來源公網 IP 是否一致；若同一台主機的多個併發連線在兩條 ISP 之間跳動（SNAT 為 192.168.1.1 與 192.168.2.1），極易觸發安全機制導致連線中斷。
    * 預設負載平衡基線建立：透過配置 FortiOS 7.4.12 預設的 Source IP（source-ip-based） 演算法，在確保多台內網終端能平均分攤雙線頻寬的同時，強制讓單一來源主機的所有對外連線固定黏著於同一條 ISP 出口。

### Methodology / Architecture（方法與架構設計）

![alt text](images/10-3.png)

如上圖所示，內部網段 10.0.1.0/24 的主機流量進入 FW1 後，由 Implicit (sd-wan) 規則執行 Source IP Hash（僅針對封包來源 IP 進行雜湊運算）：PC1、PC2、PC3 經雜湊後固定對應至 WAN-1 (port1)（下一跳 192.168.1.254），而 PC4 / Attacker（10.0.1.4）則固定對應至 WAN-2 (port2)（下一跳 192.168.2.254）；只要來源 IP 不變，無論目的網站如何切換，出口路徑皆維持一致。

#### GUI 與 CLI 配置步驟

1. 圖形化介面（GUI）設定路徑：
    * 前往 `Network > SD-WAN > SD-WAN Rules`，雙擊列表最底部的預設規則 Implicit (sd-wan)（先前實驗曾將其改為 `Source-Destination IP` 或 `Spillover`）。
    * 在 `Load Balancing Algorithm` 區塊中選取 `Source IP`，點擊 OK 套用變更。

2. CLI
    source-ip-based 為 FortiOS 建立 SD-WAN 時的出廠預設演算法。
    ```bash
    config system sdwan
        set load-balance-mode source-ip-based
    end
    ```

### Implications / Practical Insights（結論與實務意涵）


* 適用場景與優勢：source-ip-based 最適合具備 大量內部終端使用者（如數十至數百台員工電腦） 的辦公室環境。當來源 IP 樣本數充足時，雜湊結果在統計上能自然均分至雙線，同時提供最嚴格的來源 IP 一致性，徹底杜絕 HTTPS 網銀、ERP 或 VPN 雙向驗證因公網 IP 切換而異常斷線的問題。
* 架構侷限與排錯重點（Engineering Trade-offs）：
    * 少數大流量主機造成的頻寬傾斜：若內網中僅有少數幾台伺服器或下載主機（例如本實驗僅有 4 台測試機，其中 3 台皆被雜湊至 WAN-1），source-ip-based 無法將單一主機的龐大流量拆分至多條線路，容易出現一條 ISP 滿載而另一條閒置的「頻寬不均」現象。
    * 代理伺服器（Proxy）環境失效風險：若內部架構中所有用戶端流量皆先匯聚至同一台內部 Explicit Proxy 或 NAT 閘道器後才進入 FortiGate，則防火牆看到的來源 IP 永遠只有該台 Proxy 的單一 IP，將導致所有流量全數集中於同一條 WAN 鏈路；此類架構應改用 source-dest-ip-based 或 measured-volume-based 演算法


## SD-WAN Source-Dest-IP-Base Load Balancing Method

### Background / Objective（背景與核心目的）

* 核心情境與動機：在總部邊界防火牆 FW1（管理 IP 192.168.100.200）已建立包含 WAN-1 (port1)（閘道 192.168.1.254）與 WAN-2 (port2)（閘道 192.168.2.254）的 Underlay 雙線 SD-WAN 區域環境中，先前測試的 source-ip-based（來源 IP 雜湊）模式雖然能維持同一台主機的公網 IP 一致性，但卻限制了單一內部終端同時利用多條 WAN 頻寬的能力。
* 欲解決之核心問題 / 技術缺口：
    * 打破單一主機單線頻寬瓶頸：當企業內部存在需要同時對外存取多組不同雲端服務或外部網站的高負載工作站、伺服器或代理閘道器時，需讓單一來源 IP 也能將併發連線分散至兩條 ISP 鏈路。
    * 兼顧連線狀態黏著性（Per-Pair Stickiness）：透過配置 FortiOS 7.4.12 的 Source-Destination IP（source-dest-ip-based） 負載平衡演算法，讓同一對「來源 IP 與目的 IP」組合的連線始終固定於同一條 ISP 出口，在實現雙線頻寬聚合的同時，避免針對同一外部伺服器的多條連線因公網 IP 跳動而異常斷線。

### Methodology / Architecture（方法與架構設計）

![alt text](images/10-4.png)

如上圖所示，內部網段 10.0.1.0/24 中的單一主機 PC2（10.0.1.2）或 PC4 / Kali（10.0.1.4）對外發起連線時，FW1 的 Implicit (sd-wan) 規則會同時提取封包標頭的 Source IP 與 Destination IP 進行雜湊運算：當 PC2 連線至 twitter.com 時，流量經由 WAN-1 (port1)（下一跳 192.168.1.254）轉發；當同一台 PC2 改為連線至 msn.com 時，因目的 IP 改變而產生不同的雜湊結果，流量隨即自動分流至 WAN-2 (port2)（下一跳 192.168.2.254）。

#### GUI 與 CLI 配置步驟（含驗證前置清理）

1. 圖形化介面（GUI）設定路徑：
    * 登入 FW1，前往 `Network > SD-WAN > SD-WAN Rule`，雙擊列表最底部的預設隱含規則 Implicit (sd-wan)。
    * 在 Load Balancing Algorithm 選單中點選 Source-Destination IP，點擊 OK 儲存並重新整理頁面，確認該規則的 Criteria 欄位已更新為 Source-Destination IP。

2. CLI

    ```bash
    config system sdwan
        set load-balance-mode source-dest-ip-based
    end
    ```

    可再次進入 `config system sdwan` 執行 show 指令，確認輸出中包含 set load-balance-mode source-dest-ip-based 且 status 為 enable。


由於 FortiGate 為狀態化防火牆（Stateful Firewall），先前在 `source-ip-based` 模式下建立且尚未逾期的 Session 仍會沿用舊有路徑；開始測試前須先關閉終端既有連線或於防火牆清除舊有會話（diagnose sys session clear），確保新流量立即套用 `source-dest-ip-based` 演算法。

### Key Findings / System Hierarchy（核心發現與體系對照）

#### source-ip-based 與 source-dest-ip-based 核心機制對比


|比較維度 | source-ip-based（來源 IP 雜湊）|source-dest-ip-based（來源-目的 IP 雜湊）|
|---|---|---|
|ECMP |雜湊運算鍵值僅提取封包 Source IP | 同時提取 Source IP 與 Destination IP|
|單一主機最大可用頻寬| 受限於單一 WAN 成員介面頻寬上限 |可跨多條 WAN 成員平行傳輸，突破單線頻寬限制|
|對同一目標伺服器的 IP |一致性高度一致（所有對外連線皆為同一公網 IP）|高度一致（同一主機對同一目的 IP 固定走同一公網 IP）|
|對不同外部服務的 IP 一致性|全部相同（即使存取不同網站也使用同一出口）|依雜湊分散（存取不同網站可能使用不同出口公網 IP）|
|最適合之企業網路環境 |終端數量龐大（數十至數百台）且分散的一般辦公內網|終端數量較少、單機多執行緒大流量，或內部設有 Proxy / NAT 集中出口之架構|

### Implications / Practical Insights（結論與實務維運意涵）

* 解決集中式出口與少數主機的頻寬傾斜：當企業內網僅有少數幾台核心伺服器，或所有員工流量皆先經過內部代理伺服器（Explicit Proxy）才送往 FortiGate 時，採用 source-dest-ip-based 能有效依據外部目的地分散流量，避免單條 ISP 頻寬過載而另一條完全閒置。
* 多域名現代網頁應用之相容性考量：現代大型網站（如網路銀行、SSO 單一登入系統）常在單一頁面內同時向主網域（如 login.example.com）與多個不同 IP 的 CDN 網域（如 api.example.com、cdn.example.com）發起 API 請求；在 `source-dest-ip-based` 模式下，這些請求可能被分配至不同的 WAN 介面並呈現不同的 SNAT 公網 IP。若特定雲端系統嚴格校驗「跨網域工作階段的來源 IP 必須一致」，建議針對該特定網域或 ISDB 服務建立獨立的 SD-WAN Service Rule（Manual 策略） 固定走指定線路，其餘一般流量則保留由 `source-dest-ip-based` 進行雙線分流。
* 切換演算法後的即時排錯要訣：在實務維運中修改 `load-balance-mode` 後，既有的連線狀態表（Session Table）不會自動重新雜湊；驗證時除了在終端發起全新的連線目標外，亦可透過 `Dashboard > FortiView Sessions 與 Log & Report > Forward Traffic` 確認新建連線是否已均勻分布於 WAN-1 與 WAN-2。

## SD-WAN Session Load Balancing Method

### Background / Objective（背景與核心目的）

* 核心情境與動機：在前兩個實驗中，無論採用 `source-ip-based` 或 `source-dest-ip-based`，FortiGate 預設皆將外送流量以「1:1 等比例」均分至 WAN-1 (port1) 與 WAN-2 (port2)。然而在實際企業網路中，兩條 ISP 線路的頻寬規格或承載能力往往並不對等（例如一條為 100 Mbps 備援線、另一條為 400 Mbps 主力光纖），若強制等比例分配將導致低速鏈路提前壅塞。

* 欲解決之核心問題 / 技術缺口：
    * 自訂比例會話調度（Weighted Session Distribution）：透過配置 Sessions（CLI 稱為 weight-based） 負載平衡演算法，依管理員為各成員介面設定的權重比例（本實驗設定 WAN-1 為 20%、WAN-2 為 80%）分配新建連線工作階段（Sessions），精準匹配非對稱雙線頻寬。
    * 兼顧路徑黏著性與比例收斂：在 weight-based 模式下，相同來源 IP 與目的 IP（src-ip 與 dst-ip）的連線仍會維持走同一條路徑（視裝置型號與路由快取狀態而定），但系統會將這些連線納入整體會話比例計算中，確保新建連線持續向設定的 20:80 權重比例收斂。

### Methodology / Architecture（方法與架構設計）

![alt text](images/10-5.png)

如上圖所示，內網測試主機 PC2（10.0.1.2）對外發起多筆不同目的地的連線請求後，流量經由 FW1 的 LAN (port3) 進入 Implicit (sd-wan) 規則引擎；該引擎依據 Underlay 區域內各成員的權重設定（port1 權重 20、port2 權重 80），將約 80% 的新建會話（如 yahoo.com、facebook.com、twitter.com、bbc.com）導向高權重的 WAN-2 (port2)（閘道 192.168.2.254），僅將約 20% 的會話（如 cnn.com）導向 WAN-1 (port1)（閘道 192.168.1.254）。

#### GUI 與 CLI 配置步驟

1. 圖形化介面（GUI）設定路徑
    * 前往 `Network → SD-WAN → SD-WAN Rule`，雙擊列表最底部的預設規則 Implicit (sd-wan)。
    * 在 `Load Balancing Algorithm` 選單中選取 `Sessions`，隨即於下方出現的 `Sessions Configuration` 圓餅圖與成員列表中，將 WAN-1 (port1) 的 Weight 設為 20、WAN-2 (port2) 的 `Weight` 設為 80，點擊 OK 儲存並重新整理頁面確認 `Criteria` 已更新為 `Sessions`。

2. CLI

    ```bash
    config system sdwan
        set status enable
        set load-balance-mode weight-based
        config members
            edit 1
                set interface "port1"
                set zone "Underlay"
                set gateway 192.168.1.254
                set weight 20
            next
            edit 2
                set interface "port2"
                set zone "Underlay"
                set gateway 192.168.2.254
                set weight 80
            next
        end
    end
    ```

### Implications / Practical Insights（結論與實務維運意涵）

* 「會話數量比例」不等於「實際頻寬流量比例」的工程權衡：
    * `weight-based`（Sessions）演算法僅計算連線個數（Session Count），而不考量單一連線實際消耗的頻寬大小。舉例而言，若分配至 WAN-1（權重 20%）的 1 個連線恰好是大型 ISO 映像檔下載，而分配至 WAN-2（權重 80%）的 4 個連線皆為輕量級網頁瀏覽，則 WAN-1 仍可能發生頻寬滿載。若企業的核心目標是精準控制「實際傳輸位元組總量比例」，應改用 `Volume（measured-volume-based）` 演算法。

* 路由快取（Route Cache）對同源同目的連線之影響：

    * 依據 FortiOS-7.4.12-Administration_Guide，當硬體平台與核心版本支援路由快取時，同一台主機連線至同一個外部 IP 的多個工作階段會優先沿用相同路徑以維持穩定性；但若系統未啟用快取或網路狀態發生刷新，這些連線亦會依據 20 : 80 權重進行分配。因此若需要針對特定 SaaS 應用（如網銀或視訊會議）強制鎖定單一線路，仍建議在 Implicit (sd-wan) 上方建立明確的 SD-WAN Service Rule 進行精準導向。

## SD-WAN Spillover Load Balancing Method

### Background / Objective（背景與核心目的）

* 核心情境與動機：企業在規劃雙 WAN 線路時，常採用「混合計費模式」以兼顧成本與備援，例如 WAN-1 (port1)（閘道 192.168.1.254）為固定月租費率的主力固網專線（假設頻寬為 10 Mbps 下行 / 2 Mbps 上行），而 WAN-2 (port2)（閘道 192.168.2.254）則為按傳輸流量計費（Volume-based）的 4G/5G 備援線路。

* 欲解決之核心問題 / 技術缺口：
    * 避免平日計量線路產生額外費用：若採用傳統均分或權重比例演算法，平時低負載時也會將部分流量送往計量付費的 WAN-2，造成不必要的流量資費支出。
    * 頻寬飽和自動溢出保護（Bandwidth Overflow Protection）：透過配置 Spillover（usage-based） 演算法，讓系統優先將所有連線集中於高優先級的包月主力線 WAN-1；唯有當 WAN-1 的上行（Egress）或下行（Ingress）即時頻寬超過預設門檻（Threshold）時，才自動將新增的工作階段「溢出（Spill Over）」分流至備援線 WAN-2。

### Methodology / Architecture（方法與架構設計）

![alt text](images/10-6.png)

如上圖所示，內部區域網路 10.0.1.0/24（測試主機 PC2: 10.0.1.2）發出的上網流量經由 FW1 的 LAN (port3) 進入防火牆策略，且該策略已關閉硬體加速（`auto-asic-offload disable`）以確保 CPU 精確計算瞬時頻寬；接著由 Implicit (sd-wan) 規則依據 Spillover 策略將流量優先導向 WAN-1 (port1)，一旦 WAN-1 吞吐量觸及設定閾值（`Egress-overbps=1` 或 ` `），新增連線便立即溢流至 WAN-2 (port2)。

#### 完整配置步驟（GUI 與 CLI）

1. 切換 SD-WAN 預設規則演算法並設定閾值（GUI 路徑）：
    * 前往 `Network > SD-WAN > SD-WAN Rule`，雙擊列表最底部的 Implicit (sd-wan) 規則。
    * 在 `Load Balancing Algorithm` 中選取 `Spillover`
    * 於下方 `Spillover Configuration` 表格中，針對高優先級主力成員 WAN-1 (port1)（Priority: 1），將 `Ingress Spillover Threshold (kbps)` 設為 1024、`Egress Spillover Threshold (kbps)` 設為 1024；備援成員 WAN-2 (port2) 維持 0（不設上限），點擊 OK 並重新整理頁面確認 `Criteria` 顯示為 `Spillover`（驗證指標：規則列表顯示 `Spillover` 且圓餅圖呈現 1,024 kbps 分配）。

2. CLI

    ```bash
    config system sdwan
        set status enable
        set load-balance-mode usage-based
        config members
            edit 1
                set interface "port1"
                set zone "Underlay"
                set gateway 192.168.1.254
                set spillover-threshold 1024
                set ingress-spillover-threshold 1024
            next
        end
    end
    ```
3. 停用對應防火牆策略的 ASIC 硬體卸載

    ```bash
    config firewall policy
        edit 1
            set auto-asic-offload disable
        next
    end
    ```

### Implications / Practical Insights（結論與實務維運意涵）

* 閾值設定的黃金安全邊際（80%～85% 法則）
    * 在實際企業環境中，切勿將 `spillover-threshold` 設為 ISP 合約標稱頻寬的 100%（例如 100 Mbps 線路不應設為 102400 kbps），因為 TCP 協定在接近實體頻寬上限時便會出現排隊延遲與封包重傳。實務上建議將閾值設定在合約頻寬的 80% 至 85%（如 100 Mbps 線路設為 85000 kbps），預留 15%～20% 緩衝空間給既有連線與控制封包，在用戶感受到卡頓前提前將新流量平滑溢流至備援線。
* 效能與硬體加速的工程權衡（CPU Offload Trade-off）：
    * 由於 `usage-based`（Spillover）必須在防火牆策略上設定 `set auto-asic-offload disable`，這意味著所有經過該策略的封包都必須交由 FortiGate 通用 CPU（Kernel）處理而無法使用 NP6/NP7 網路處理器硬體加速。在中低階設備或高吞吐量環境部署時，務必透過 `get system performance status` 持續監控 CPU 使用率；若設備流量極大且對硬體加速有剛性需求，應評估改用 `Lowest Cost (SLA)` 搭配頻寬指標（Bandwidth SLA）來取代傳統隱含規則的 Spillover 模式。

## SD-WAN Volume Load Balancing Method

### Background / Objective（背景與核心目的）

* 核心情境與動機：在總部邊界防火牆 FW1（管理 IP 192.168.100.200）已納管 WAN-1 (port1)（閘道 192.168.1.254）與 WAN-2 (port2)（閘道 192.168.2.254）於 Underlay 區域的架構下，先前測試的 Sessions（weight-based）演算法僅依據「連線數量（Session Count）」按比例分配路徑，無法感知單一連線實際傳輸了多少資料量；若少數連線進行大檔案下載，仍可能導致低頻寬線路滿載。

* 欲解決之核心問題 / 技術缺口：
    * 基於實際位元組/封包吞吐量的精準分流：透過配置 FortiOS 專屬的 Volume（measured-volume-based） 負載平衡演算法，依管理員為各成員介面設定的流量比例（本實驗設定 WAN-1 為 80%、WAN-2 為 20%），動態追蹤各線路累積傳輸的封包與位元組總量，並即時計算剩餘可用的「流量配額空間（Volume Room）」來決定新連線出口。
    * 主力高速專線最大化利用：在異質頻寬環境中（例如 WAN-1 頻寬為 WAN-2 的四倍），確保兩條 ISP 線路的實際數據承載量嚴格維持在 80 : 20 的比例，避免出現連線數達標但實際頻寬嚴重傾斜的狀況。   

### Methodology / Architecture（方法與架構設計）

![alt text](images/10-7.png)

如上圖所示，內部區域網路 10.0.1.0/24（測試主機 PC2: 10.0.1.2 與 PC4 / Kali: 10.0.1.4）發出的外網流量經由 FW1 的 LAN (port3) 進入 Implicit (sd-wan) 規則引擎；該引擎持續統計 Underlay 區域內兩條成員鏈路的累積傳輸位元組數（last reading），並依據 80% : 20% 的配額比例（volume-ratio）動態計算剩餘可用空間（volume room: 71MB vs 19MB），將約 80% 的資料流量導向主力線路 WAN-1 (port1)（閘道 192.168.1.254），其餘 20% 導向 WAN-2 (port2)（閘道 192.168.2.254）。

#### GUI 與 CLI 完整配置步驟

1. 圖形化介面（GUI）設定路徑：
    * 登入 FW1，前往 `Network → SD-WAN → SD-WAN Rule`，雙擊列表最底部的預設規則 Implicit (sd-wan)。
    * 在 `Load Balancing Algorithm` 選單中點選 `Volume`，隨即於下方展開的 `Volume Configuration` 圓餅圖與成員列表中，將 WAN-1 (port1) 的 Weight（Volume Ratio）設為 80、WAN-2 (port2) 設為 20，點擊 OK 儲存並重新整理頁面，確認 Criteria 欄位已更新為 Volume。

2. CLI

    ```bash
    config system sdwan
        set status enable
        set load-balance-mode measured-volume-based
        config members
            edit 1
                set interface "port1"
                set zone "Underlay"
                set gateway 192.168.1.254
                set volume-ratio 80
            next
            edit 2
                set interface "port2"
                set zone "Underlay"
                set gateway 192.168.2.254
                set volume-ratio 20
            next
        end
    end
    ```

### Key Findings / System Hierarchy（核心發現與驗證結果）

#### Sessions (weight-based) 與 Volume (measured-volume-based) 核心機制對比

|比較維度|Sessions（weight-based）|Volume（measured-volume-based）|
|---|---|---|
|分配計算基準|僅計算新建連線工作階段個數（Session Count）|持續量測介面實際通過的封包與位元組總量（Bytes / Packets）|
|CLI 成員配置參數| `set weight <1-255>` | `set volume-ratio <1-255>`
|應對大檔案下載（Elephant Flows）|無法感知單一連線的高頻寬消耗，可能導致低權重線路因單一巨量下載而擁塞|能即時察覺某條線路已累積大量位元組，自動縮減其 volume room 並將後續新連線導向另一條線路|
|傳統 ECMP 支援度|傳統 VDOM 層級 ECMP 與 SD-WAN 皆支援|僅支援於 SD-WAN 架構（measured-volume-based）|


### Implications / Practical Insights（結論與實務維運意涵）

* FortiOS 五大 SD-WAN 隱含負載平衡演算法總結選型指南：
    * `source-ip-based`（預設）：適合終端用戶數量龐大、要求最高來源 IP 黏著性（網銀/SSO 不斷線）的企業辦公內網。
    * `source-dest-ip-based`：適合終端數量少或後方設有 Proxy 集中出口、需要讓單一主機同時利用多線頻寬的環境。
    * `weight-based`（Sessions）：適合連線大小均勻（如大量短連線 API 或網頁請求）、需依固定比例分配連線數的非對稱雙線架構。
    * `usage-based`（Spillover）：適合「包月主力線 + 按量計費備援線」的混合資費架構，平時零備援費用，僅在主線頻寬超標時溢出（須注意對應策略需停用 auto-asic-offload）。
    * `measured-volume-based`（Volume）：最適合大流量下載與多媒體混合環境，能依據實際傳輸位元組總量精準維持雙線頻寬比例，是無需手動設定頻寬閾值即可實現按比例負載平衡的最佳選擇。
* 實務部署注意事項：
    * 設定 `volume-ratio` 時，數值本身代表相對比例（例如設定 80 與 20，或設定 4 與 1，效果完全相同），且不可將任何活躍成員的 volume-ratio 設為 0；若完全不希望某條備援線在平時分擔流量，應改用 `Spillover` 模式或透過上層 SD-WAN Service Rule（Manual / Lowest Cost SLA） 進行主備隔離。

## SD-WAN Rules


### 研究背景與核心目的（Background & Objective）

* **背景脈絡**：企業導入多條 WAN 線路（SD-WAN 成員）後，傳統靜態路由僅依目標網段轉發，無法針對特定使用者群組、應用程式（ISDB）或即時線路品質（SLA）動態調配流量。


* **核心目的**：解析 FortiGate **SD-WAN Rules（系統底層亦稱為 Services）** 作為智慧型路徑選擇引擎的運作機制，包含由上而下的首條匹配原則（First Fit）、四種選路策略、與轉發資訊庫（FIB）的相依性，以及未命中時的隱含規則（Implicit Rule）退回邏輯。

### 架構設計與配置邏輯（Methodology / Rule Architecture）

##### 1. 匹配條件與選路策略（Criteria & Strategies）

SD-WAN 規則本質上屬於進階版的策略路由（Policy Route），可定義精細的流量識別與轉發策略：

* **流量識別條件（Matching Criteria）**：來源位址（Source IP）、使用者/群組（User/Group）、目的位址（Destination IP）、通訊協定（Protocol）或網際網路服務資料庫（ISDB 應用程式）。

* **四大介面選路策略（Interface Selection Strategies）**：
    * **Manual（手動指定）**：強制綁定特定成員介面（例如案例中指定 PC2 `10.0.1.2` 一律走 `WAN-1`）。
    * **Best Quality（最佳品質）**：根據 Performance SLA 測得的延遲（Latency）、抖動（Jitter）或丟包率動態挑選最優線路。
    * **Lowest Cost (SLA)（最低成本）**：在符合最低 SLA 品質門檻的成員中，優先挑選成本（Cost）參數最小的介面。
    * **Maximize Bandwidth (SLA)（最大頻寬/負載平衡）**：在符合 SLA 門檻的成員間分散流量。

##### 2. 範例規則階層架構（由上至下 First Fit）

1. **Rule 1（最高優先）**：Source 為 PC2（`10.0.1.2`），Destination/Protocol 為 Any $\to$ 手動指定（Manual）強制走 `WAN-1`。
2. **Rule 2（次高優先）**：其他所有來源（除 PC2 外的內部終端）$\to$ 優先偏好 `WAN-2`，其次為 `WAN-1`。
3. **Implicit Rule（預設兜底規則）**：若上方自訂規則皆未命中，流量落入系統預設的隱含規則，依標準路由表（如基於流量比例 Volume-based 80% / 20% 的 ECMP 負載平衡）轉發。


### 關鍵機制與底層決策流程（Key Findings & Lookup Flowchart）


```mermaid
flowchart TD
    %% 註解說明
    Note["<b>Note:</b><br/>oif: Outgoing interface<br/>dstip: Destination IP"]
    style Note fill:#ffffff,stroke:#333333,stroke-width:1px,text-align:left

    %% 節點定義
    Start([Start])
    CheckFirst["Check the first rule"]
    MatchCriteria{"Packet matches rule<br/>criteria?"}
    ReadNext["Read the next rule"]
    LastRule{"Was it the<br/>last rule?"}
    ImplicitRule["Implicit rule<br/>(standard routing)"]
    End([End])

    SDWANSettings{"SD-WAN<br/>rule<br/>settings?"}
    SelectBest["Select the best acceptable<br/>members in the oif list"]
    FIBLookup["FIB lookup based on<br/>dstip <b>(1)</b>"]
    ResolvedMember{"Is the resolved<br/>interface a<br/>member?"}
    LookAcceptable["Look for acceptable<br/>members in the oif list <b>(2)</b>"]
    OIFFound{"oif<br/>found?"}
    SendPacket["Send the packet over oif"]

    %% 流程連線
    Start --> CheckFirst
    CheckFirst --> MatchCriteria

    MatchCriteria -- No --> LastRule
    LastRule -- No --> ReadNext
    ReadNext --> MatchCriteria
    LastRule -- Yes --> ImplicitRule
    ImplicitRule --> End

    MatchCriteria -- Yes --> SDWANSettings

    SDWANSettings -- "set default enable<br/>set gateway enable" --> SelectBest
    SelectBest --> SendPacket

    SDWANSettings -- "set default disable<br/>set gateway disable" --> FIBLookup
    FIBLookup --> ResolvedMember

    ResolvedMember -- No --> LastRule
    ResolvedMember -- Yes --> LookAcceptable
    LookAcceptable --> OIFFound

    OIFFound -- No --> LastRule
    OIFFound -- Yes --> SendPacket
    SendPacket --> End

    %% 樣式設定（還原原圖藍底黑字與起訖點外觀）
    classDef blueBox fill:#42a5f5,stroke:#1e88e5,color:#000000,rx:5,ry:5;
    classDef ovalNode fill:#42a5f5,stroke:#1e88e5,color:#000000;
    classDef diamondNode fill:#ffffff,stroke:#b0bec5,color:#000000;

    class Start,End ovalNode;
    class CheckFirst,ReadNext,ImplicitRule,SelectBest,FIBLookup,LookAcceptable,SendPacket blueBox;
    class MatchCriteria,LastRule,SDWANSettings,ResolvedMember,OIFFound diamondNode;
```[cite: 1]


流程圖揭示了 FortiGate 評估 SD-WAN 規則時的底層核心分支（取決於規則是否啟用 `default` 與 `gateway` 參數）：

1. **規則匹配檢查（Packet matches rule criteria?）**：由第一條規則開始逐條比對，若不符則讀取下一條；若已是最後一條且仍不符，直接進入 **Implicit Rule（標準路由表轉發）**。


2. **配置模式分支（SD-WAN rule settings?）**：當封包命中規則條件時，依底層 CLI 設定分為兩條路徑：

    * **路徑 A（`set default enable` / `set gateway enable`，如 Manual 指定介面）**：不需先查 FIB，直接從該規則允許的出接口清單（`oif list`）中挑選最佳可用成員並送出封包。
    * **路徑 B（`set default disable` / `set gateway disable`，一般動態選路）**：
        1. **FIB 查找（FIB lookup based on dstip）**：先依據目的地 IP 查詢核心轉發資訊庫（FIB），確認存在有效路由條目。
        2. **成員驗證（Is the resolved interface a member?）**：驗證 FIB 找出的出接口是否屬於 SD-WAN 成員；若不在 FIB 中或非成員，**該條規則會被直接跳過（Skipped）**，繼續比對下一條規則。
        3. **挑選最佳成員（Look for acceptable members in the oif list）**：在符合條件且 SLA 達標的出接口清單中選出最優介面轉發封包。

### 實務意涵與設計限制（Implications）

* **FIB 相依性鐵律（無路由即跳過）**：與傳統強制重導向的 Policy Route 不同，常規 SD-WAN 規則高度依賴底層 FIB 路由表。若路由表中缺乏對應的靜態或動態路由（例如忘記將預設路由 `0.0.0.0/0` 指向 `sd-wan` 虛擬介面），即使封包完全符合 SD-WAN 規則條件，系統仍會直接跳過該規則。
* **路由查找優先順位**：在 FortiGate 整體查找管線中，SD-WAN Rules 位於「常規 Policy Routes」與「ISDB Routes」之後，但在「Route Cache」與「FIB 路由表」之前。

## Maual Strrategy

### 研究背景與核心目的（Background & Objective）

* **背景脈絡**：在多 WAN 成員組成的 SD-WAN 架構中，系統預設僅有一條隱含規則（Implicit Rule），採用基於來源 IP（Source IP）或流量比例等負載平衡演算法分配流量。當企業需要針對特定終端主機強制指定專屬線路，並為其餘所有流量設定明確的「主備優先順序」時，預設負載平衡難以滿足精細導流需求。


* **核心目的**：在 Firewall 1（FW1）上實作兩條採用 **Manual（手動指定）** 策略的自訂 SD-WAN 規則，確立「由上而下（Top-to-Bottom）首條匹配」的規則排序原則，並透過模擬 WAN-2 介面斷線與復原，驗證自動容錯轉移（Failover）與復原切換（Failback）機制。

### 架構設計與配置步驟（Methodology / Implementation Design）

路徑：前往 Web GUI 的 **Network > SD-WAN > SD-WAN Rule**，點選 **Create New**。

##### 1. 建立全網段備援規則（`Manual-Rule`）

* **Name**：`Manual-Rule`
* **Source / Destination / Protocol**：皆設為 `all` 與 `ANY`
* **Interface selection strategy**：選擇 **`Manual`**（手動指定出接口）
* **Interface preference（優先序設定）**：依序選入 **`WAN-2 (port2)`**（第一順位），其次為 **`WAN-1 (port1)`**（第二順位）



##### 2. 建立特定主機專屬規則（`PC2-Rule`）

* **Name**：`PC2-Rule`
* **Source Address**：建立並選取單一主機物件 `PC2-10.0.1.2`（`10.0.1.2/32`）
* **Destination / Protocol**：設為 `all` 與 `ANY`
* **Interface selection strategy**：選擇 **`Manual`**
* **Interface preference**：僅指定 **`WAN-1 (port1)`**



##### 3. 規則排序調整（關鍵步驟）

* 必須在清單中將範圍較精確的 **`PC2-Rule` 拖曳至最頂端**（優先於範圍廣泛的 `Manual-Rule`），以確保規則自頂向下比對時不會被提前攔截。
* 最終規則優先序由上至下為：`PC2-Rule` $\to$ `Manual-Rule` $\to$ `Implicit (sd-wan)`。



##### 4. 對應底層 CLI 配置語法

```text
FW1 # config system sdwan
FW1 (sdwan) # config service
FW1 (service) # edit 1
FW1 (1) # set name "Manual-Rule"
FW1 (1) # set dst "all"
FW1 (1) # set src "all"
FW1 (1) # set priority-members 2 1
FW1 (1) # next
FW1 (1) # end

```


### 關鍵機制與多維度驗證成果（Key Findings & Verification）

##### 1. 常態流量分流驗證

* **PC2（`10.0.1.2`）測試**：執行 `traceroute 8.8.8.8 -n`，第 2 跳閘道為 `192.168.1.254`（命中 `PC2-Rule`，強制走 **WAN-1**）。
* **PC3（`10.0.1.3`）測試**：執行 `traceroute 8.8.8.8 -n`，第 2 跳閘道為 `192.168.2.254`（跳過第一條規則，命中 `Manual-Rule` 首選出口 **WAN-2**）。
* **日誌與計數核對**：於 **Log & Report > Forward Traffic**、**FortiView Sessions** 以及 SD-WAN 規則頁面的 **Hit Count** 與綠色 **`Selected route`** 標籤，均可確認兩台主機各自對應正確出口。

##### 2. 鏈路故障容錯與復原驗證（Failover & Failback）

1. **模擬 WAN-2 斷線**：至 **Network > Interfaces** 將 `WAN-2 (port2)` 狀態設為 `Down`。
2. **自動切換（Failover）**：重新整理 SD-WAN Rule 清單，`Manual-Rule` 的綠色 `Selected route` 標籤自動從 `WAN-2` 轉移至備援成員 **`WAN-1 (port1)`**；此時從 PC3 再次執行 `traceroute 8.8.8.8 -n`，第 2 跳自動改走 `192.168.1.254`。
3. **鏈路恢復（Failback）**：將 `WAN-2` 狀態重新設為 `Up` 後，`Manual-Rule` 自動將流量切回首選成員 `WAN-2`（PC3 第 2 跳恢復為 `192.168.2.254`）。

##### 3. 底層 CLI 診斷指令

```text
FW1 # diagnose sys sdwan service 1

```

*(可用於檢視指定編號之 SD-WAN 規則當前的成員狀態、優先順序與連線命中情形)。*

### 實務意涵與設計建議（Implications）

* **由具體到廣泛的排序鐵律**：SD-WAN 規則與傳統防火牆安全策略（Security Policy）完全相同，採用「自頂向下、首條命中即停止（First Fit）」機制；若將 `Source: all` 的通用規則置於頂端，下方的特定主機或特定應用程式規則將永遠無法觸發（Shadowed Rule）。
* **手動策略的容錯設計**：使用 `Manual` 策略時，建議在 `Interface preference` 清單中依優先順序放入多條成員（如 `WAN-2` 搭配 `WAN-1`）；若清單中僅放入單一介面（如 `PC2-Rule` 僅放 `WAN-1`），當該介面斷線時，系統會略過該規則並向下尋找下一條可用規則（如落入 `Manual-Rule` 或 `Implicit Rule`）。

## SD-WAN Performance SLAs

### 研究背景與核心目的（Background & Objective）

* **背景脈絡**：在多 WAN 線路架構中，實體連接埠維持連線（Link-Up）並不代表網路品質良好；若線路出現高延遲、嚴重抖動或封包遺失，卻未觸發路徑切換，將嚴重影響關鍵業務（如語音、視訊或雲端應用）的使用體驗。
* **核心目的**：解析 FortiGate **Performance SLAs（又稱 Health Check，健康檢查）** 如何持續追蹤各 SD-WAN 成員介面的**延遲（Latency）、抖動（Jitter）與封包遺失率（Packet Loss）**，並在線路劣化或中斷時自動將流量導向健康鏈路，同時配合「Update static route（更新靜態路由）」功能保持路由表潔淨。

### 架構設計與偵測模式（Methodology / Detection Modes）

##### 1. Performance SLA 的三大組成結構

* **Link Health Monitor**：定義偵測模式（Active、Passive 或 Prefer Passive）與測試協定，判斷成員介面是否存活（Alive/Dead）。
* **SLA Targets（服務水準目標）**：設定可接受的延遲、抖動與丟包率上限閾值；若實測數值超標，在介面上會標示為紅色（Failed to meet SLA）。
* **Status Check（狀態檢查參數）**：定義探測間隔（Check interval，如 `500 ms`）、判定斷線的連續失敗次數（Failures before inactive，如 `5` 次），以及判定復原所需的連續成功次數（Restore link after，如 `5` 次）。

##### 2. 三大健康偵測模式對比

| 偵測模式 | 運作原理與流量依據 | 優缺點與適用特性 |
| --- | --- | --- |
| **Active（主動模式）** | 定期向設定的目標伺服器（支援雙伺服器主備配置）發送主動探測封包（Probe packets）以測量品質。 | 精確且獨立於真實業務流量，但會產生額外探測封包開銷。 |
| **Passive（被動模式）** | 透過防火牆策略中啟用被動 WAN 健康測量的真實 TCP 連線 Session 資訊來計算網路品質。 | 零額外探測流量，但若該介面無實際使用者流量經過，則無法評估線路狀態。 |
| **Prefer Passive（被動優先模式）** | 優先採用被動模式監測實際 TCP 流量；**若介面連續閒置達 3 分鐘（硬編碼計時器，不可修改）未偵測到 TCP 流量，自動切換為主動發送探測封包**，一旦重新偵測到 TCP 流量則立即切回被動模式。 | 兼顧節省頻寬與閒置時期的線路存活監控。 |

### 關鍵機制與探測協定支援（Key Findings & Protocols）

##### 1. 路由表聯動（Update Static Route）

* 啟用 **Update static route** 後，當某個 SD-WAN 成員介面因健康檢查失敗而被標記為 Inactive 時，FortiOS 會自動將該介面相關的靜態路由從系統路由表（RIB）中移除；待線路連續成功探測達標並復原後，再自動將路由寫回路由表，徹底防止黑洞路由。


##### 2. 支援的探測協定（GUI 與 CLI 差異）

* **Web GUI 介面支援**：提供最常用的 3 種協定——**Ping**、**HTTP (HTTP-GET)** 與 **DNS**（查詢 A 紀錄並比對預期 IP）。
* **底層 CLI 完整支援**：除上述 3 種外，額外支援 **TCP-echo**、**UDP-echo**、**TWAMP**（Two-Way Active Management Protocol）、**TCP-connect**（支援 `half-open` SYN/SYN-ACK 與 `half-close` FIN/FIN-ACK 兩種延遲測量法）以及 **FTP**（支援 `passive` 與 `port` 模式）。


### 實務意涵與設計建議（Implications）

* **雙探測目標備援設計**：設定 Health Check 目標伺服器時，建議配置主備兩組高可用性目標（如 `8.8.8.8` 搭配 `1.1.1.1`）；僅當兩者同時無法回應時才判定線路斷線，避免因單一遠端伺服器維護或阻擋 ICMP 而導致誤判切換。
* **調校敏感度權衡**：縮短 `Check interval`（如設為 500ms）與降低失敗次數可加快容錯切換速度，但在線路輕微波動時易引發路由震盪（Route Flapping）；實務上應依據業務對斷線的容忍度設定合理的恢復計數器（Restore link）。