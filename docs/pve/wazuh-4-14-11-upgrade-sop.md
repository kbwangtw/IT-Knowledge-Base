---
layout: default
title: "Wazuh 4.14.9 升級到 4.14.11 SOP（All-in-one，LXC）"
date: 2026-12-08
categories: [PVE, Wazuh, Upgrade]
permalink: /docs/pve/wazuh-4-14-11-upgrade-sop/
last_modified_at: 2026-12-09
---

# Wazuh 4.14.9 升級到 4.14.11 SOP（All-in-one，LXC）

> **一句話**：Dashboard 又提示有新版（4.14.10 與 4.14.11 兩個修補版）；這篇是 2026-12-08 實際升級的完整紀錄：先備份，再依序升級 Indexer、Manager、Filebeat、Dashboard，最後用內建的 `agent_upgrade` 腳本與手動 MSI 升級 19 台 Agent。全部升級並驗收完成。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 用 LXC 架設 Wazuh All-in-one、想升級 patch 版本的人；照著 [4.14.9 的 SOP](../wazuh-4-14-9-upgrade-sop/) 做過一次的人 |
| 環境 | PVE 叢集上的 LXC（Ubuntu 22.04），Wazuh All-in-one、Cluster 為 Disabled（單節點）；19 台 Agent（Linux、Windows 11、Windows Server 2025） |
| 日期 | 2026-12-08 實測 |
| 版本 | 4.14.9 → 4.14.11（4.14.10 於 2026-11-05、4.14.11 於 2026-11-25 發布）；修補版是累積的，直接升到最新版即可 |
| 風險 | 中：升級期間 Indexer、Manager、Dashboard 會中斷；有快照與 PBS 備份即可還原 |
| 實測中斷時間 | Filebeat 停到 16:22 才重新啟動、Dashboard 到 16:29 才起來，約 20 分鐘（含逐步確認時間，實際停機時間未精確記錄） |
| 結論 | ✅ 中央元件（Indexer、Manager、Filebeat、Dashboard）與 19 台 Agent 全部升到 4.14.11 並驗收；⏳ 觀察 Windows Defender 新規則、弱點數量，並清除含金鑰與密碼的備份（見待辦） |

> **關於指令**：指令依官方[升級中央元件](https://documentation.wazuh.com/current/upgrade-guide/upgrading-central-components.html)的流程整理，並已在本環境實測；若與官方當下版本不同，以官方為準。文中位址用 `192.0.2.x` 與 `<…>` 代稱，`<管理帳號>` 要換成實際的 Indexer 管理帳號（連同 `<` `>` 一起換掉）。

## 1. 4.14.10 與 4.14.11 改了什麼（跟本環境有關的重點）

> 來源是官方 release notes（[4.14.10](https://documentation.wazuh.com/4.14/release-notes/release-4-14-10.html)、[4.14.11](https://documentation.wazuh.com/current/release-notes/release-4-14-11.html)）。兩頁都沒有列 CVE 編號，但修了不少安全問題（路徑穿越、命令注入、緩衝區與整數問題、授權檢查錯誤）。後段內容我是讀模型摘要，不是逐字原文；升級前請自己也看一眼官方原文。兩頁都**沒有**提到 Indexer、Filebeat 範本、`api.yaml`、Dashboard 設定檔要改，也沒有提到 MSI 升級的特殊事項。

| 項目 | 變更 | 對本環境的意義 |
| --- | --- | --- |
| #36459（4.14.11） | Windows 事件欄位 `win.eventdata` 的名稱若含空白會被移除（例如 `threat Name` 變 `threatName`）；Windows Defender 錯誤事件改觸發 level 12 的規則（62162 至 62212），不再是 62102 | 有 Windows 主機：升級後可能出現**新的高嚴重度告警**；自訂規則若用到名稱含空白的欄位要改。本環境的自訂規則只用 `targetUserName`、`param4`，名稱沒有空白，**推測不受影響** |
| #40477（4.14.10） | 集中設定（`agent.conf`）推送的 socket 與 socket 目標會被 logcollector 忽略，除非啟用 `logcollector.remote_commands` | 先 `grep` 確認有沒有用集中設定推 socket；本環境沒有。Manager 自己 `ossec.conf` 裡的 `full_command` 是本機設定，不受影響 |
| #41441（4.14.11） | 預設 `ossec.conf` 拿掉 `df -P` 這個指令 | 你的 `ossec.conf` 改過，套件不會覆蓋，既有的 `df -P` 會留著；它是磁碟用量監控的來源，**建議保留** |
| #39267（4.14.11） | Ubuntu 核心變體套件（HWE、cloud、OEM 等）改用來源套件評估弱點 | 有 Ubuntu Agent：**弱點數量可能上升**，不代表主機變差 |
| #39607（4.14.10） | 完整弱點重新掃描只掃已連線的 Agent | 關機的 Agent 不會被重掃 |
| API 相關 [摘要] | 沒權限的使用者查安全資源一律回 403、登入失敗計數修正等 | 升級後確認 jt-ipam 同步沒有錯誤 |
| #40427（4.14.11） | 建立升級任務時遇到被刪除或斷線的 Agent，不再讓整個請求出錯 | 對 `agent_upgrade` 是好事 |

AWS、Azure、GCP、macOS、Solaris 的修復與本環境無關，略過。

## 2. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| **All-in-one** | Indexer、Manager、Dashboard 全部裝在同一台，本環境就是這樣 |
| **Indexer** | 存放告警資料的資料庫（OpenSearch 系列） |
| **Manager** | 接收各台 Agent 回報、套用規則、產生告警的主程式 |
| **Filebeat** | 把 Manager 的告警送進 Indexer 的搬運工 |
| **Dashboard** | 網頁介面 |
| **Agent** | 裝在各台被監控主機上的小程式 |
| **shard allocation** | Indexer 把資料分片分配給節點的機制；升級前先暫停，避免重啟時亂搬資料 |
| **預檢（preflight）** | 動手前先用指令檢查條件，不符就不做任何事；本篇把「備份在不在、套件有沒有、主分片有沒有卡住」寫成指令的門檻 |
| **`agent_upgrade`** | Wazuh 內建的遠端升級工具，由 Manager 把升級包推給 Agent，不需要登入每台主機 |
| **快照（snapshot）** | PVE 對 LXC 的瞬間還原點；本篇用來當「後悔藥」 |

## 3. 全貌

```text
讀 release notes、確認與本環境的關係
   ↓
快照 + PBS 備份 + 設定檔備份；暫時啟用 apt 來源
   ↓
預檢（備份在、套件有、主分片沒卡住）
   ↓
① Indexer ─→ ② Manager ─→ ③ Filebeat 模組與範本 ─→ ④ Dashboard
   ↓
apt 來源註解回去 ─→ 驗收（版本、告警、API、Grafana、jt-ipam）
   ↓
⑤ 各台 Agent：Linux 用腳本，Windows 手動 MSI
```

重點：

- **順序固定**：Indexer → Manager → Filebeat → Dashboard，最後才升 Agent（Agent 版本不能高於 Manager）。
- **中斷的起點**：停 Filebeat 與 Dashboard 的那一刻；在那之前都可以直接中止。
- **跨過不可輕易回頭的點**：停 Indexer 並安裝新套件；這之後要退回只能還原快照。

## 4. 升級前準備

### 4.1 取得基準

做什麼 → 記錄升級前的版本、服務與 Agent，當作驗收基準。

```bash
dpkg -l | grep -E "wazuh|filebeat" | awk '{print $2, $3}'
systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard indexer-proxy
/var/ossec/bin/agent_control -ls | awk -F, '{print $4}' | sort | uniq -c
/var/ossec/bin/agent_upgrade -l
```

看到的結果：wazuh-indexer、wazuh-manager、wazuh-dashboard 都是 `4.14.9-1`，filebeat 是 `7.10.2-2`；五個服務都是 `active`；Agent 是 18 台 Active、1 筆 Active/Local（Manager 自己）、1 台 Disconnected（WinClient 關機）；`agent_upgrade -l` 顯示 `All agents are updated.`。

### 4.2 檢查 release notes 與本環境有沒有衝突（唯讀）

```bash
grep -rnE "<socket>|<target>|remote_commands" /var/ossec/etc/shared/ /var/ossec/etc/ossec.conf 2>/dev/null | head
grep -rn "eventdata" /var/ossec/etc/rules/local_rules.xml 2>/dev/null | head
```

| 指令 | 為什麼 |
| --- | --- |
| 第一行 | 看有沒有用集中設定推 socket（#40477 會影響） |
| 第二行 | 看自訂規則有沒有用到 Windows 事件欄位（#36459 會影響，名稱含空白的才受影響） |

看到的結果：第一行**沒有輸出**；第二行命中 `win.eventdata.targetUserName`（兩條）與 `win.eventdata.param4`，名稱都沒有空白，不受影響。

### 4.3 備份

| 備份 | 做法 | 為什麼 |
| --- | --- | --- |
| LXC 快照 | PVE 節點：`pct list \| grep -i wazuh` 確認 CT ID，再 `pct snapshot <CTID> pre-wazuh-4.14.11` 與 `pct listsnapshot <CTID>` | 最快的還原方式（`<CTID>` 要換成實際編號） |
| PBS 備份 | PVE 網頁：該 CT → Backup → Backup now，儲存選 PBS、模式 `Snapshot` | 快照與 CT 在同一個儲存池，壞了一起壞；避開排程備份時段 |
| 設定檔 | 下方指令 | 升級後比對有沒有被改動 |

```bash
mkdir -p /root/wazuh-pre-4.14.11
cp -a /var/ossec/etc /root/wazuh-pre-4.14.11/ossec-etc
cp -a /etc/wazuh-indexer /root/wazuh-pre-4.14.11/indexer-etc
cp -a /etc/wazuh-dashboard /root/wazuh-pre-4.14.11/dashboard-etc
cp -a /etc/filebeat /root/wazuh-pre-4.14.11/filebeat-etc
ls /root/wazuh-pre-4.14.11
```

看到的結果：`dashboard-etc  filebeat-etc  indexer-etc  ossec-etc` 四個目錄。這個資料夾**含連線密碼與 Agent 金鑰**，升級穩定後要清掉（見待辦）。

### 4.4 暫時啟用 Wazuh 的 apt 來源

安裝完成後這個來源是註解掉的（避免誤升級），升級要先啟用：

```bash
cp -a /etc/apt/sources.list.d/wazuh.list /root/wazuh-pre-4.14.11/wazuh.list.bak
sed -i 's/^#deb/deb/' /etc/apt/sources.list.d/wazuh.list
apt-get update
apt-cache madison wazuh-indexer wazuh-manager wazuh-dashboard | grep 4.14.11
```

看到的結果：三個套件都列出 `4.14.11-1`，`apt-get update` 沒有 GPG 錯誤。

> 啟用期間**不要**執行不帶套件名的 `apt upgrade`，它可能一次升級所有 Wazuh 套件、打亂順序。只用 `apt-get install <套件>=4.14.11-1`。升完要註解回去（見第 6 節）。

## 5. 升級步驟

> 以下指令都在 Wazuh 的 LXC 內，用 root 執行。**輸入密碼那一行要單獨執行**（見常見問題第一列）。

### 5.1 ① 升級 Indexer

**1. 單獨執行，手動輸入 Indexer 管理帳號的密碼**（畫面不顯示輸入）：

```bash
read -s -p "Indexer 密碼: " P; echo
```

**2. 預檢加基準**：

```bash
PF=fail
ls -d /root/wazuh-pre-4.14.11/ossec-etc /root/wazuh-pre-4.14.11/indexer-etc /root/wazuh-pre-4.14.11/dashboard-etc /root/wazuh-pre-4.14.11/filebeat-etc >/dev/null 2>&1 && apt-cache madison wazuh-indexer wazuh-manager wazuh-dashboard | grep -c 4.14.11-1 | grep -qx 3 && PF=ok
echo "PREFLIGHT=$PF"
curl -sk -u "<管理帳號>:$P" https://127.0.0.1:9200/_cluster/health?pretty | grep -E "\"status\"|number_of_nodes|active_shards\"|unassigned_shards"
```

| 片段 | 意思 |
| --- | --- |
| `ls -d ...` | 確認四個設定備份目錄都在 |
| `grep -c 4.14.11-1 \| grep -qx 3` | 三個套件都有 `4.14.11-1` |
| `PF=ok` | 兩項都通過才設成 ok，下一步看這個變數 |
| `_cluster/health` | 升級前的叢集基準 |

看到的結果：`PREFLIGHT=ok`；`status` 為 `yellow`、`number_of_nodes` 為 1、`active_shards` **159**、`unassigned_shards` **29**。`yellow` 在單節點是預期狀態：沒有第二台機器可放副本分片，那些副本一直是未分配。**把 159 與 29 記下來，升級後要回到相同數字。**

**3. 停寫入端、暫停 allocation**（`PREFLIGHT=ok` 才會動作）：

```bash
if [ "$PF" = ok ]; then
  systemctl stop filebeat wazuh-dashboard
  curl -sk -u "<管理帳號>:$P" -X PUT https://127.0.0.1:9200/_cluster/settings -H 'Content-Type: application/json' -d '{"persistent":{"cluster.routing.allocation.enable":"primaries"}}'; echo
  curl -sk -u "<管理帳號>:$P" -X POST https://127.0.0.1:9200/_flush; echo
  systemctl is-active filebeat wazuh-dashboard wazuh-indexer
else
  echo "PREFLIGHT 未通過，停止，沒有做任何事"
fi
```

| 片段 | 意思 |
| --- | --- |
| `stop filebeat wazuh-dashboard` | 先停寫入端與網頁（**服務中斷從這裡開始**） |
| `allocation.enable: primaries` | 暫停副本分片重新分配，避免重啟時資料亂搬 |
| `_flush` | 把記憶體中的資料寫到磁碟 |

看到的結果：`"acknowledged":true`；`_flush` 回傳 `total 132, successful 131, failed 0`（有 1 個分片既未成功也未失敗，原因未確認，下一步會檢查沒有主分片卡住）；最後三行依序是 `inactive`、`inactive`、`active`。Filebeat 與 Dashboard 可以立刻恢復：`systemctl start filebeat wazuh-dashboard`。

**4. 確認沒有主分片卡住，通過才停 Indexer 並安裝**：

```bash
np=$(curl -sk -u "<管理帳號>:$P" "https://127.0.0.1:9200/_cat/shards?h=index,shard,prirep,state" | awk '$3=="p" && $4!="STARTED"' | wc -l)
echo "未啟動的主分片數量: $np"
if [ "$np" = "0" ]; then
  systemctl stop wazuh-indexer
  apt-get install wazuh-indexer=4.14.11-1
else
  echo "有主分片未啟動，停止，沒有動 Indexer"
fi
```

看到的結果：`未啟動的主分片數量: 0`；`Unpacking wazuh-indexer (4.14.11-1) over (4.14.9-1)`、`Setting up wazuh-indexer (4.14.11-1)`，沒有設定檔提問。Wazuh 套件裝完**不會自動啟動**（`NOT starting on installation`），這一步結束時 Indexer 是停止的，是預期的。

**5. 比對設定、啟動並驗證**：

```bash
diff -rq /root/wazuh-pre-4.14.11/indexer-etc /etc/wazuh-indexer && echo "Indexer 設定未被改動"
```

看到的結果：`Indexer 設定未被改動`（沒有 `differ`）。再啟動：

```bash
systemctl daemon-reload
systemctl start wazuh-indexer
sleep 60
systemctl is-active wazuh-indexer
curl -sk -u "<管理帳號>:$P" https://127.0.0.1:9200/_cluster/health?pretty | grep -E "\"status\"|number_of_nodes|active_shards\"|unassigned_shards"
```

看到的結果：`active`；`yellow`、1 個節點、`active_shards` **159**、`unassigned_shards` **29**，與升級前相同。最後恢復 allocation 並確認版本：

```bash
curl -sk -u "<管理帳號>:$P" -X PUT https://127.0.0.1:9200/_cluster/settings -H 'Content-Type: application/json' -d '{"persistent":{"cluster.routing.allocation.enable":null}}'; echo
dpkg -l wazuh-indexer | awk 'END{print $2, $3}'
```

看到的結果：`{"acknowledged":true,"persistent":{},"transient":{}}`（`persistent` 回到空的）；`wazuh-indexer 4.14.11-1`。

### 5.2 ② 升級 Manager

```bash
apt-get install wazuh-manager=4.14.11-1 && systemctl daemon-reload && systemctl enable --now wazuh-manager && sleep 20 && systemctl is-active wazuh-manager
dpkg -l wazuh-manager | awk 'END{print $2, $3}'
```

看到的結果：`Unpacking wazuh-manager (4.14.11-1) over (4.14.9-1)`、`Setting up wazuh-manager (4.14.11-1)`，沒有設定檔提問；`active`；`wazuh-manager 4.14.11-1`。用 `&&` 串接，安裝失敗就不會啟動。

**比對設定**：

```bash
diff -rq /root/wazuh-pre-4.14.11/ossec-etc /var/ossec/etc
grep -n "host" /var/ossec/api/configuration/api.yaml
diff /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.new
```

看到的結果：`diff -rq` 只有兩項，`internal_options.conf` differ（套件自己管理的檔案）與 `ossec.conf.new` differ（新版預設值又更新了一次），都是預期內，**你的 `ossec.conf` 沒有被動到**；`api.yaml` 的 `host` 與升級前一致。

`ossec.conf` 與新版預設值（`ossec.conf.new`）的差異，逐項判斷（`<` 是目前設定、`>` 是新版預設）：

| 差異 | 目前 | 新版預設 | 處理 |
| --- | --- | --- | --- |
| `agents_disconnection_alert_time` | `1m`（自訂） | `0` | 保留現有 |
| indexer `host` | `127.0.0.1:9200` | `0.0.0.0:9200` | 保留現有（Indexer 只對本機） |
| 憑證檔名 | `wazuh-server.pem` | `filebeat.pem` | 保留現有（要與實際憑證一致） |
| `nodiff` | 多一行 `/etc/ssl/private.key` | 沒有 | 保留 |
| **`df -P` 的 `<localfile>`** | 有 | 新版拿掉（#41441） | **保留**：拿掉就不再監控磁碟用量，磁碟用量告警依賴它的輸出（推測）；保留無害 |
| 檔案後段的自訂區塊（journald、`dpkg.log`、轉送日誌的 `syslog_output`、自訂監控指令） | 有 | 沒有 | 都是自己加的，保留 |

新版預設裡**沒有你缺少的新區塊**，所以沒有要手動加的設定。

確認 Manager 正常：

```bash
systemctl is-active wazuh-manager
tail -n 8 /var/ossec/logs/ossec.log | cut -c1-200
/var/ossec/bin/agent_control -ls | awk -F, '{print $4}' | sort | uniq -c
```

看到的結果：`active`；日誌出現 `IndexerConnector initialized successfully for index: wazuh-states-inventory-*`、弱點掃描模組 `Database decompression finished` 與 `Vulnerability scanner module started`，沒有 `ERROR`；Agent 重新連線後 19 台全部 Active（WinClient 這時剛好開機，所以 Disconnected 變 0），要等 2 到 5 分鐘。

### 5.3 ③ 升級 Filebeat 模組與範本

Filebeat 套件本身仍是 `7.10.2-2`，要更新的是 Wazuh 的模組與告警範本。**Filebeat 此時仍是停止的。**

```bash
cp /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.old
curl -fs https://packages.wazuh.com/4.x/filebeat/wazuh-filebeat-0.5.tar.gz | tar -xvz -C /usr/share/filebeat/module
curl -fso /etc/filebeat/wazuh-template.json https://raw.githubusercontent.com/wazuh/wazuh/v4.14.11/extensions/elasticsearch/7.x/wazuh-template.json
chmod go+r /etc/filebeat/wazuh-template.json
python3 -m json.tool /etc/filebeat/wazuh-template.json > /dev/null && echo "template OK"
apt-get install filebeat
diff /etc/filebeat/filebeat.yml.old /etc/filebeat/filebeat.yml && echo "filebeat.yml 未被改動"
```

| 片段 | 意思 |
| --- | --- |
| `wazuh-filebeat-0.5.tar.gz` | Wazuh 的 Filebeat 模組；官方升級指南上模組版本仍是 `0.5` |
| `wazuh-template.json`（`v4.14.11`） | 告警欄位的資料格式定義；**網址裡的版本號要換成目標版本** |
| `json.tool` | 確認範本是合法 JSON，避免只下載到錯誤頁 |
| `diff ... .old` | 確認設定沒被套件覆蓋 |

看到的結果：`tar` 列出 `wazuh/alerts/...`、`wazuh/archives/...` 等檔案；`template OK`；`filebeat is already the newest version (7.10.2-2)`；`filebeat.yml 未被改動`。

測試連線、上傳管線與範本，最後才啟動 Filebeat：

```bash
filebeat test output
filebeat setup --pipelines
filebeat setup --index-management -E output.logstash.enabled=false
systemctl daemon-reload
systemctl enable --now filebeat
sleep 10
systemctl is-active filebeat
```

看到的結果：`talk to server... OK`；`Loaded Ingest pipelines`；`Index setup finished.`（`ILM policy and write alias loading not enabled.` 是正常訊息）；`active`。

**確認告警真的有寫進去**：

```bash
curl -sk -u "<管理帳號>:$P" "https://127.0.0.1:9200/wazuh-alerts-*/_count?pretty" | grep count
sleep 60
curl -sk -u "<管理帳號>:$P" "https://127.0.0.1:9200/wazuh-alerts-*/_count?pretty" | grep count
```

看到的結果：兩次都是 `143090`，**60 秒內沒有增加**。這不一定是 Filebeat 的問題，判斷順序見常見問題；過幾分鐘再數，`143097`，已增加。

再比對現行範本與 4.14.11 範本的欄位定義（`filebeat setup` 預設不覆蓋既有範本，日誌會出現 `Template wazuh already exists and will not be overwritten`）：

```bash
curl -sk -u "<管理帳號>:$P" https://127.0.0.1:9200/_template/wazuh -o /root/wazuh-pre-4.14.11/live-template.json
python3 -c "
import json
live = json.load(open('/root/wazuh-pre-4.14.11/live-template.json'))['wazuh']
new = json.load(open('/etc/filebeat/wazuh-template.json'))
print('mappings:', 'SAME' if live.get('mappings') == new.get('mappings') else 'DIFFERENT')
"
```

看到的結果：`mappings: SAME`，不需要強制覆蓋。若是 `DIFFERENT`，再用 `filebeat setup --index-management -E output.logstash.enabled=false -E setup.template.overwrite=true` 套用（只影響之後新建的索引）。

### 5.4 ④ 升級 Dashboard

```bash
cp /etc/wazuh-dashboard/opensearch_dashboards.yml /etc/wazuh-dashboard/opensearch_dashboards.yml.old && apt-get install wazuh-dashboard=4.14.11-1
```

官方指南說，安裝時若詢問設定檔，要選擇**替換成新版**（輸入 `Y`），再手動套回自訂設定；**有出現提問時先停下來看是哪個檔案再決定**。本次**沒有**出現 `opensearch_dashboards.yml` 的提問；只有一行 `Installing new version of config file /etc/wazuh-dashboard/node.options`，這個檔案沒改過，套件直接換成新版，不會提問，是正常的。

啟動並驗證（`&&` 串接，`opensearch_dashboards.yml` 有變動就不會啟動）：

```bash
diff /etc/wazuh-dashboard/opensearch_dashboards.yml.old /etc/wazuh-dashboard/opensearch_dashboards.yml && echo "opensearch_dashboards.yml 未被改動" && systemctl daemon-reload && systemctl enable --now wazuh-dashboard && sleep 60 && systemctl is-active wazuh-dashboard
diff -rq /root/wazuh-pre-4.14.11/dashboard-etc /etc/wazuh-dashboard
grep -nE "ssl|opensearch.hosts|server.port" /etc/wazuh-dashboard/opensearch_dashboards.yml
journalctl -u wazuh-dashboard -n 8 --no-pager | cut -c1-200
ls -l /usr/share/wazuh-dashboard/data/wazuh/config/
```

看到的結果：`active`；`diff -rq` 只有 `node.options` differ（新版）；`opensearch.hosts` 仍是本機 9200、`server.port: 443`、SSL 啟用，三個憑證路徑與升級前相同；日誌出現 `Server running at https://0.0.0.0:443`；`wazuh.yml`（Wazuh 外掛連 Manager API 的設定）完整保留。

## 6. 收尾：把 apt 來源註解回去

```bash
sed -i 's/^deb /#deb /' /etc/apt/sources.list.d/wazuh.list
cat /etc/apt/sources.list.d/wazuh.list
apt-get update 2>&1 | tail -n 3
```

看到的結果：`#deb [signed-by=...] https://packages.wazuh.com/4.x/apt/ stable main`；`apt-get update` 只剩 Ubuntu 的來源。

## 7. 中央元件驗收

| 檢查 | 指令／位置 | 本次結果 |
| --- | --- | --- |
| 套件版本 | `dpkg -l \| grep -E "wazuh\|filebeat"` | wazuh 三個套件 `4.14.11-1`，filebeat `7.10.2-2` ✅ |
| 服務 | `systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard indexer-proxy` | 五個都是 `active` ✅ |
| 連接埠 | `ss -ltn \| grep -E ":55000\|:9200\|:9201\|:443"` | 443、9200（本機）、9201、55000 都在 LISTEN ✅ |
| nftables | `nft list ruleset \| grep -E "55000\|9201"` | 55000 只放行本機與指定來源、其餘 drop；9201 只放行指定來源、其餘 drop ✅ |
| Dashboard 版本 | 網頁 Server APIs（API Connections 表格） | `v4.14.11`、`Online`、Updates status `Up to date` ✅ |
| Agent | `agent_control -ls \| awk -F, '{print $4}' \| sort \| uniq -c` | 19 台 Active、1 筆 Active/Local ✅ |
| 告警持續寫入 | `_count` 前後比較 | 143090 → 143097 ✅ |
| Grafana | 資料來源 → Wazuh Alerts → Save & test | `Index OK. Time field name OK.` ✅ |
| jt-ipam | `pct exec <CTID> -- journalctl -u jt-ipam-sync --since '-10min' --no-pager \| grep -iE "wazuh\|ERROR"` | Wazuh 那行 `fetched 20`、`updated 19`、`matched_ip 19`、`ambiguous_ip 0`；LibreNMS `errors=[]` ✅ |

## 8. ⑤ 升級各台 Agent

Agent 版本不能高於 Manager，所以 Manager 升完、驗收通過才做。Linux 用 Wazuh 內建的 `agent_upgrade` 加[依序升級腳本](https://github.com/kbwangtw/it-knowledge-base/tree/main/tools/wazuh-agent-upgrade)（一次一台、失敗就停）；Windows 手動 MSI。

### 8.1 Linux：用腳本，指定版本

腳本預設的版本是上一次的 4.14.8 到 4.14.9，這次要用環境變數指定：

```bash
cd /root && TARGET_VERSION=v4.14.11 FROM_VERSION=v4.14.9 ./wazuh-upgrade-agents.sh 013 006 010 020 018 005 004 007 011
```

這是**預演**（沒有 `--run`，只列出會做什麼，不升級任何東西）。看到的結果：每台列出 `(dry-run) 會升級 <名稱>：v4.14.9 → v4.14.11`，指令是 `agent_upgrade -a <ID> -v v4.14.11 --package_type deb`。

**先試跑一台低影響的**（本案用 ai，013）：

```bash
cd /root && TARGET_VERSION=v4.14.11 FROM_VERSION=v4.14.9 ./wazuh-upgrade-agents.sh --run 013
```

看到的結果：`Agent 013 upgraded: Wazuh v4.14.9 -> v4.14.11`、`成功：ai 已是 v4.14.11、Active`（約 1 分鐘）。成功才放開跑其餘一般主機（librenms 排在 17:00 整點的輪詢之前）：

```bash
cd /root && TARGET_VERSION=v4.14.11 FROM_VERSION=v4.14.9 ./wazuh-upgrade-agents.sh --run 006 010 020 018 005 004 007 011
```

跑完用 `agent_upgrade -l` 確認剩下哪些：本案只剩 3 台 PVE 節點、2 台 DNS、pbs31 與 4 台 Windows。

> **腳本問 `y/N` 時不要在後面接別的指令**：貼多行時，後面的指令會被當成答案。這類「重要主機」（DNS、PVE 節點、備份伺服器）要**一台一台、分開貼**。

### 8.2 DNS 兩台：分開做，前後各測一次

AdGuard 與 Pihole **分開時間**，一台升完、DNS 解析正常才做另一台。分三段貼：

```bash
nslookup example.com <DNS 位址>
```

```bash
cd /root && TARGET_VERSION=v4.14.11 FROM_VERSION=v4.14.9 ./wazuh-upgrade-agents.sh --run <Agent ID>
```

```bash
nslookup example.com <DNS 位址>
```

腳本問 `現在可以升級嗎？(y/N)` 時確認沒有人依賴 DNS 後輸入 `y`。看到的結果：AdGuard（008）17:00:44 開始、17:01:59 成功；Pihole（009）17:03:54 開始、17:05:08 成功；前後 DNS 解析都正常。AdGuard 升級**前**第一次查詢出現一次逾時，之後正常，與 11 月那次相同，逾時發生在升級前，與升級無關（推測是第一次查詢沒有快取）。

### 8.3 PVE 節點與 pbs31：先確認沒有進行中的工作

每台節點升級前（在該節點上）：

```bash
pvesh get /nodes/$(hostname)/tasks --source active --output-format text; echo "active-tasks-check: done"
```

看到的結果：`active-tasks-check: done` 上面沒有任何工作列出（沒有進行中的備份、遷移或更新）。備份排程在晚上，選下午升級、離備份很遠。**pbs31** 要先在 PBS 網頁（Administration → Tasks）確認沒有進行中的 Backup、Verify、Garbage Collection 或 Prune。

三個節點與 pbs31 都**一次一台**升級，每台用腳本的 `--run`，輸入 `y` 確認。升級後確認：

```bash
systemctl is-active pve-cluster pvedaemon pveproxy
pvecm status | grep -E "Quorate|Nodes"
systemctl is-active proxmox-backup proxmox-backup-proxy
```

前兩行在每台 PVE 節點上看：三個服務 `active`、`Nodes: 3`、`Quorate: Yes`；最後一行在 pbs31 上看，兩個服務都是 `active`。

| Agent | 升級時間 | 結果 |
| --- | --- | --- |
| node11（001） | 17:07:15 到 17:08:34 | ✅ 節點與叢集正常 |
| node10（002） | 17:10:12 到 17:11:28 | ✅ 同上 |
| node12（003） | 17:13:23 到 17:14:39 | ✅ 同上 |
| pbs31（017） | 17:18:14 到 17:19:33 | ✅ 備份服務 `active` |

### 8.4 Windows：手動 MSI，先檢查待處理項目

**4.14.10 與 4.14.11 的說明都沒有提到 MSI 升級的特殊事項**，所以沿用 4.14.9 的做法：先檢查三項待重開機標記、備份、MSI 升級、驗證。**不帶 `WAZUH_MANAGER` 等參數**，避免被當成重新註冊。

**事前檢查加備份加下載**（系統管理員的 PowerShell）。有待重開機標記時不會備份也不會下載：

```powershell
$v = (Get-Item "C:\Program Files (x86)\ossec-agent\wazuh-agent.exe").VersionInfo.FileVersion
"WazuhSvc: " + (Get-Service WazuhSvc).Status + " / 版本: $v"
$p1 = Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
$p2 = Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'
$p3 = (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager' -Name PendingFileRenameOperations -ErrorAction SilentlyContinue).PendingFileRenameOperations
"RebootPending=$p1 RebootRequired=$p2 PendingFileRename=" + ($null -ne $p3)
$p3 | Where-Object { $_ }
if ($p1 -or $p2) { "有待重開機標記，停止，沒有備份也沒有下載" } else {
  New-Item -ItemType Directory -Force C:\Temp | Out-Null
  Copy-Item "C:\Program Files (x86)\ossec-agent" C:\Temp\ossec-agent-pre-4.14.11 -Recurse
  Test-Path C:\Temp\ossec-agent-pre-4.14.11\client.keys
  Test-Path C:\Temp\ossec-agent-pre-4.14.11\ossec.conf
  Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi" -OutFile "C:\Temp\wazuh-agent-4.14.11-1.msi"
  Get-Item C:\Temp\wazuh-agent-4.14.11-1.msi | Select-Object Name, Length
}
```

| 片段 | 意思 |
| --- | --- |
| `$p1`、`$p2` | 兩個待重開機標記（元件服務、Windows Update） |
| `$p3`（`PendingFileRenameOperations`） | 待處理的檔案更名：**要看內容**，不能只看有沒有 |
| `if ($p1 -or $p2)` | 兩個標記任一為 `True` 就停；`PendingFileRename` 只顯示清單，由人判斷（網域控制站與憑證伺服器的重開機要先評估） |

看到的結果：`WazuhSvc: Running / 版本: v4.14.9`；兩個 `Test-Path` 是 `True`；MSI **6,111,232 bytes**（約 6 MB，只有幾 KB 代表下載到錯誤頁，不要安裝）。**`client.keys` 的內容不要貼到任何地方。**

**升級**（備份完成後）：

```powershell
$p = Start-Process msiexec.exe -ArgumentList '/i','C:\Temp\wazuh-agent-4.14.11-1.msi','/q','/l*v','C:\Temp\wazuh-agent-upgrade-4.14.11.log' -Wait -PassThru
"ExitCode: " + $p.ExitCode
```

| ExitCode | 做法 |
| --- | --- |
| `0` | 成功，往下驗證 |
| `3010` | 成功但要求重開機；網域控制站先不要重開，排維護時段 |
| 其他（例如 `1603`） | 失敗。**先不要重試**，備份在 `C:\Temp\ossec-agent-pre-4.14.11` |

**驗證**（網域控制站再加 `dcdiag /q`，沒有輸出代表正常）：

```powershell
hostname
Get-Service WazuhSvc, NTDS, DNS, Netlogon, kdc | Select-Object Name, Status
(Get-Item "C:\Program Files (x86)\ossec-agent\wazuh-agent.exe").VersionInfo.FileVersion
Test-Path "C:\Program Files (x86)\ossec-agent\client.keys"
dcdiag /q
"dcdiag-done"
```

在 Wazuh 主機確認（版本回報可能要 1 到 2 分鐘）：

```bash
/var/ossec/bin/agent_control -i <Agent ID> | grep -iE "version|status"
/var/ossec/bin/agent_control -ls | grep -E "^ *<Agent ID>"
/var/ossec/bin/agent_upgrade -l
```

看到的結果：`Wazuh v4.14.11`、`Active`；第二行只有 1 筆（沒有重新註冊）；全部升完後 `agent_upgrade -l` 顯示 `All agents are updated.`。

**順序與本案結果**（一次一台；網域控制站兩台要分開時段）：

| 順序 | Agent | 事前檢查 | 結果 |
| --- | --- | --- | --- |
| 1 | WinClient（Windows 11，012） | `PendingFileRename=True`：Edge 更新程式舊版資料夾與 OneDrive 更新殘留，共 5 筆，沒有 `Config.Msi` 回復檔 | 這是用戶端電腦，選擇**先重開機**清掉，再重跑檢查（全 `False`）；`ExitCode: 0`、`v4.14.11`、Manager 端 `Active` |
| 2 | ca（Windows Server 2025，016） | `PendingFileRename=True`：兩筆 Edge 更新程式舊版資料夾；`CertSvc` `Running` | **不重開機**直接升級；`ExitCode: 0`、`v4.14.11`、`CertSvc` 仍 `Running` |
| 3 | DC02（014） | 一筆 Edge 殘留；服務 `Running`；`dcdiag /q` 無輸出 | **不重開機**；`ExitCode: 0`、`v4.14.11`、`dcdiag /q` 無輸出 |
| 4 | DC01（015） | 一筆 Edge 殘留；服務 `Running`；`dcdiag /q` 無輸出（11 月的 `DFSREvent` 警告已自行消失） | **不重開機**；等 DC02 驗證完、隔了一段時間才做；`ExitCode: 0`、`v4.14.11`、`dcdiag /q` 無輸出 |

> **為什麼 ca 與網域控制站可以不重開機**：判斷待重開機要看三項（`RebootPending`、`RebootRequired`、`PendingFileRenameOperations`）。這幾台的 `PendingFileRenameOperations` 只剩 Edge 更新程式的舊版資料夾，沒有 `C:\Config.Msi\*.rbf`（MSI 的回復檔），也沒有 Wazuh 的檔案；而 4.14.9 的 MSI 已把「待重開機」判斷縮小到 Agent 自己的檔案（#39746）。這是依版本說明做的判斷，本案 3 台都升級成功。**若清單含 `Config.Msi\*.rbf` 或 Wazuh 的檔案，一定要先重開機。**

## 9. 還原

| 狀況 | 怎麼辦 |
| --- | --- |
| 停 Indexer 前就想中止 | `systemctl start filebeat wazuh-dashboard`，並把 allocation 設回 `null`（命令同 5.1 最後一步） |
| 升級中途失敗、服務起不來 | 在 PVE 把這台 CT 還原到 `pre-wazuh-4.14.11` 快照 |
| 快照有問題 | 從 PBS 備份還原 |
| 只有設定被改掉 | 從 `/root/wazuh-pre-4.14.11` 取回設定檔，重啟對應服務 |
| 某台 Agent 升級失敗 | Wazuh 的遠端升級會自動回復舊版；Windows 用 `C:\Temp\ossec-agent-pre-4.14.11` 還原設定與金鑰 |

還原後記得確認 Agent 能重新連回、Dashboard 版本為 4.14.9。

## 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| `curl` 回 `Unauthorized`，貼上多行時 `read -s -p` 之後的指令沒有照預期執行 | 貼多行時，`read` 會把**下一行貼上的內容當成密碼**。輸入密碼那一行要**單獨執行**，輸入完再貼其他指令；同理，會等你輸入 `y` 的腳本後面也不能接別的指令。出現 `Unauthorized` 時沒有改到任何設定，重新輸入密碼即可 |
| 步驟 2 的 `if` 區塊印出 `Unauthorized`，Filebeat 與 Dashboard 卻已停止 | 預檢通過所以停了寫入端，但密碼變數是錯的所以 allocation 沒暫停、flush 沒做；Indexer 還是 `active`、沒動。重新輸入密碼，補做 allocation 與 flush 即可 |
| 啟動 Filebeat 後 60 秒內告警筆數沒增加 | 先別急著下結論：依序看 ① Filebeat 日誌（`/var/log/filebeat/filebeat`）有沒有連上 Indexer、有沒有 `ERROR`；② `alerts.json` 的最後寫入時間（`ls -l --time-style=full-iso`）；③ `/var/ossec/bin/wazuh-control status`，**`wazuh-analysisd` 必須是 running**。本案是那一段剛好沒有新告警，幾分鐘後恢復。`clusterd`、`maild`、`agentlessd`、`integratord` 顯示 `not running` 是這個環境沒有啟用，預期內 |
| `journalctl -u grafana-server ... \| grep "Plugin Request Completed"` 沒有輸出 | 只有**有人查詢**時才會留下紀錄，且要在 **Grafana 主機**上執行（本案第一次是在 Graylog 主機上執行的，提示字元看一眼就知道）。更直接的驗證：Grafana 網頁 → Connections → Data sources → 該資料來源 → **Save & test** |
| 驗收時貼的是「指令」而不是「輸出」 | 看不到結果就不能判斷；請貼輸出。腳本、`nslookup` 這類結果尤其要貼輸出 |
| 沒有出現 `opensearch_dashboards.yml` 的設定檔提問，但安裝訊息有 `Installing new version of config file ... node.options` | 正常：那個檔案沒改過，套件直接換新版。備份在 `/root/wazuh-pre-4.14.11/dashboard-etc` |
| 日誌出現 `Template wazuh already exists and will not be overwritten` | Filebeat 預設不覆蓋既有範本；用 5.3 的比對確認欄位定義是否相同（本案 `SAME`） |
| Windows 事前檢查：兩個標記是 `False`，但 `PendingFileRename` 是 `True` | 要看**內容**：只有 Edge、OneDrive 這類更新殘留，可以像 ca 與網域控制站一樣不重開機升級；含 `C:\Config.Msi\*.rbf` 或 Wazuh 的檔案就先重開機 |
| 腳本整批停下來 | 腳本會印出是哪一台、為什麼（非 Active、版本不符、逾時）。**不要重跑**，先用 `agent_control -i <ID>` 看狀態，並在該主機看 `/var/ossec/logs/upgrade.log`；失敗時 Wazuh 會自動回復舊版 |
| jt-ipam 或 Grafana 連不上 | 檢查 `api.yaml` 的 host、nftables 55000 與 9201 規則、`indexer-proxy`，見 [Wazuh 維運（二）](../wazuh-lxc-ubuntu2204-operations/) |

## 待辦

- [x] 升級 Indexer、Manager、Filebeat、Dashboard 並驗收（2026-12-08）
- [x] 升級 19 台 Agent：Linux 用腳本，Windows 手動 MSI；`agent_upgrade -l` 回報 `All agents are updated.`
- [ ] 觀察 Windows Defender 的新 level 12 規則（#36459）會不會產生大量新告警，必要時調校
- [ ] 觀察弱點數量的前後差異（#39267 讓 Ubuntu 核心變體改用來源套件評估）
- [ ] 清除含金鑰與連線密碼的升級備份：Wazuh 主機的 `/root/wazuh-pre-4.14.9/`、`/root/wazuh-pre-4.14.11/`，各 Linux 主機的 `ossec-etc-pre-*`，Windows 的 `C:\Temp\ossec-agent-pre-4.14.9`、`C:\Temp\ossec-agent-pre-4.14.11` 與 MSI 檔（刪除由人執行，穩定後再做）
- [ ] 決定要不要拿掉 `ossec.conf` 裡的 `df -P`（目前保留）
- [ ] 11 月留下的「Graylog 與 wireguard 是誰升級的」仍未釐清（見 [4.14.9 SOP](../wazuh-4-14-9-upgrade-sop/) 8.9 節）

## 延伸閱讀

- [Wazuh 4.14.8 升級到 4.14.9 SOP](../wazuh-4-14-9-upgrade-sop/)（上一次的完整紀錄）
- [Wazuh 4.14.10 Release notes](https://documentation.wazuh.com/4.14/release-notes/release-4-14-10.html)、[Wazuh 4.14.11 Release notes](https://documentation.wazuh.com/current/release-notes/release-4-14-11.html)
- [Wazuh 官方升級中央元件指南](https://documentation.wazuh.com/current/upgrade-guide/upgrading-central-components.html)
- [在 PVE Cluster 用 LXC 架設 Wazuh（一）：安裝與接上 Agent](../wazuh-lxc-ubuntu2204-sop/)
- [Wazuh 維運（二）：資料保留、告警調校、弱點修補與整合](../wazuh-lxc-ubuntu2204-operations/)
