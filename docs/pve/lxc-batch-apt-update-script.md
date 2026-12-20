---
layout: default
title: "批次更新 PVE 上的 LXC：dry-run、分批、更新後驗證（含 Grafana 13.4 升級）"
date: 2026-12-11
categories: [PVE, LXC, Update, Grafana]
permalink: /docs/pve/lxc-batch-apt-update-script/
last_modified_at: 2026-12-20
---

{% raw %}

# 批次更新 PVE 上的 LXC：dry-run、分批、更新後驗證（含 Grafana 13.4 升級）

> **一句話**：三台 PVE 節點上有十多個 Debian／Ubuntu 的 LXC，用一支腳本在每台節點先 **dry-run 列出可更新套件**、再依風險**分批 `--apply`**，每個 CT 更新後自動比對失敗的服務數；這次 9 個 CT（含 12/14 的 LibreNMS）全部成功，其中 Grafana 從 13.2.3 升到 13.4.0 時，發現它啟動會**自動下載外掛並回報使用統計**，已改設定關閉。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 要更新叢集上多個 LXC 的人；要升級 Grafana 小版本、想先評估風險的人 |
| 環境 | PVE 9.2 三節點（node10／11／12）；CT 為 Debian 13 與 Ubuntu；儲存為 Ceph |
| 日期 | 2026-12-11～2026-12-20 |
| 結論 | ✅ CT100、101、103、109、110、113、114、116 更新完成，容器與服務正常 ✅ Grafana 13.2.3 → 13.4.0，資料庫遷移成功 ✅ 已關閉 Grafana 的使用統計回報、自動檢查更新、啟動預先安裝外掛 ✅ CT102（LibreNMS）12/14 更新完成（MariaDB 11.8.6 → 11.8.9） 🚫 CT105（Graylog）、CT112（Wazuh）有專屬 SOP，不納入 |

## 1. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| LXC／CT | PVE 上的輕量容器；`pct` 是管理它的指令 |
| `pct exec <ID> -- …` | 從 PVE 節點在 CT 裡執行一條指令，不用先登入 CT |
| dry-run | 只模擬、不真的更新；本文用 `apt-get -s upgrade` |
| `apt-get upgrade` | 只升級已安裝的套件，不移除、不跨大版本（比 `dist-upgrade` 安全） |
| hold | 被鎖住不更新的套件，`apt-mark showhold` 可查 |
| `needrestart` | 套件更新後判斷哪些服務要重啟的工具；`NEEDRESTART_MODE=l` 只列出、不自動重啟 |
| `reboot-required` | 套件更新後留下的標記，代表有程序還在使用舊版核心函式庫，找空檔重開即可 |
| restart policy | Docker 容器的重啟策略；`unless-stopped` 表示 Docker 重啟後自動起來 |
| 資料庫遷移（migration） | 新版 Grafana 啟動時自動修改 `grafana.db` 結構，**只能往前、不能退回** |

## 2. 全貌

```text
每台節點各跑一次（只處理「這台節點上、執行中」的 CT）

  dry-run（預設）──▶ 看每個 CT 有哪些套件、有沒有 hold
         │
         ▼ 依風險分批
  低風險 ──▶ --apply ──▶ 結果碼＝0 且 failed 服務數沒增加？ ──是──▶ 下一個 CT（間隔 20 秒）
                                                  │否
                                                  ▼
                                           立即停止，看日誌
  中高風險（Docker、資料庫、應用程式）──▶ 先查版本與備份，再單獨處理
```

## 3. 步驟一：建立腳本（每台節點各一次）

**做什麼**：建立 `/root/ct-apt-update.sh`。`pct exec` 只能操作本機的 CT，CT 又會被 HA 搬家，所以每台節點各放一份，只處理當下在這台的 CT。

```bash
cat > /root/ct-apt-update.sh <<'EOF'
#!/usr/bin/env bash
# 用法：ct-apt-update.sh [--apply] [--snapshot]
# 環境變數：EXCLUDE="105 112"（不處理的 CT ID，空白分隔）
set -u
EXCLUDE="${EXCLUDE:-}"
APPLY=0; SNAP=0
for a in "$@"; do
  case "$a" in
    --apply) APPLY=1 ;;
    --snapshot) SNAP=1 ;;
    *) echo "未知參數：$a"; exit 1 ;;
  esac
done

LOG=/var/log/ct-apt-update
mkdir -p "$LOG"
TS=$(date +%Y%m%d-%H%M%S)
echo "== 節點 $(hostname)，模式：$([ $APPLY = 1 ] && echo APPLY || echo DRY-RUN)，時間 $TS"

if pgrep -x vzdump >/dev/null; then
  echo "偵測到 vzdump（備份）正在執行，先不動手。"; exit 1
fi

for id in $(pct list | awk 'NR>1 && $2=="running" {print $1}'); do
  name=$(pct config "$id" | awk '/^hostname:/ {print $2}')
  if echo " $EXCLUDE " | grep -q " $id "; then
    echo "[$id $name] 略過（排除名單）"; continue
  fi
  os=$(pct exec "$id" -- sh -c '. /etc/os-release; echo $ID' 2>/dev/null)
  case "$os" in
    debian|ubuntu) ;;
    *) echo "[$id $name] 略過（OS=${os:-未知}）"; continue ;;
  esac

  if [ $APPLY = 0 ]; then
    n=$(pct exec "$id" -- sh -c 'apt-get update -qq >/dev/null 2>&1; apt-get -s upgrade | grep -c "^Inst"')
    echo "[$id $name] ($os) 可更新套件：$n 個"
    pct exec "$id" -- sh -c 'apt-get -s upgrade | grep "^Inst" | cut -d" " -f2 | head -30'
    hold=$(pct exec "$id" -- apt-mark showhold | tr '\n' ' ')
    [ -n "$hold" ] && echo "    被鎖住（hold）的套件：$hold"
    continue
  fi

  echo "[$id $name] ($os) 開始更新"
  before=$(pct exec "$id" -- sh -c 'systemctl --failed --no-legend | wc -l')
  if [ $SNAP = 1 ]; then
    pct snapshot "$id" "pre-apt-$(date +%Y%m%d)" || { echo "    快照失敗，略過這個 CT"; continue; }
  fi
  pct exec "$id" -- sh -c 'export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=l; apt-get update -qq && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold upgrade' \
    >> "$LOG/ct$id-$TS.log" 2>&1
  rc=$?
  after=$(pct exec "$id" -- sh -c 'systemctl --failed --no-legend | wc -l')
  rb=$(pct exec "$id" -- sh -c 'test -f /var/run/reboot-required && echo 需要重開機 || echo 不用')
  echo "    apt 結果碼=$rc；failed 服務 $before→$after；重開機：$rb；日誌 $LOG/ct$id-$TS.log"
  if [ "$rc" != 0 ] || [ "$after" -gt "$before" ]; then
    echo "!! $id 更新後有異常，停止後續 CT，請先檢查。"; exit 2
  fi
  sleep 20
done
echo "== 完成"
EOF
chmod +x /root/ct-apt-update.sh
```

| 片段 | 意思 |
| --- | --- |
| `pct list \| awk 'NR>1 && $2=="running" …'` | 只取這台節點上執行中的 CT |
| `pgrep -x vzdump` | 備份在跑就不動手，避開夜間備份與 Ceph 慢操作時段 |
| `. /etc/os-release; echo $ID` | 判斷是 `debian` 或 `ubuntu`，其他系統略過 |
| `apt-get -s upgrade \| grep "^Inst"` | 模擬升級，`Inst` 開頭的行就是會被更新的套件 |
| `--force-confdef` + `--force-confold` | 設定檔有衝突時用預設，沒有預設就**保留你現有的** |
| `NEEDRESTART_MODE=l` | 只列出要重啟的服務，不自動重啟 |
| `failed 服務 $before→$after` | 更新前後 `systemctl --failed` 的數量；變多就停止，避免連鎖 |
| `sleep 20` | CT 之間暫停，避免一次對 Ceph 寫入太多 |
| `--snapshot` | 更新前拍 `pre-apt-日期` 快照（選用；快照期間 Ceph 對該 CT 的新寫入會多一次 COW，在意 SSD 磨損時不建議常用） |

**驗證檔案沒貼壞**（貼上長腳本時，終端機畫面可能錯亂，檔案本身通常沒事）：

```bash
bash -n /root/ct-apt-update.sh && echo "語法OK"
grep -c '' /root/ct-apt-update.sh
grep -n -E 'force-confold|exit 2|sleep 20' /root/ct-apt-update.sh
```

**應該看到**：`語法OK`、行數 60、三個關鍵字各出現在一行。三台都符合。

## 4. 步驟二：dry-run（三台各一次）

```bash
EXCLUDE="105 112" /root/ct-apt-update.sh
```

**看到的結果**（只列重點）：

| 節點 | CT | 套件數 | 主要內容 | 風險判斷 |
| --- | --- | --- | --- | --- |
| node10 | 100 AdGuard | 4 | base-files、dhcpcd-base、libnghttp2、patch | 低 |
| node10 | 114 grafana | 23 | systemd 全家、apparmor、nftables、**grafana** | 中 |
| node11 | 103 IPAM | 10 | base-files、sudo、postgresql-common（共用工具，不是資料庫伺服器）、nodejs | 低～中 |
| node11 | 109 wireguard | 7 | sudo、base-files、freetype、nghttp2 | 低（沒有 wireguard 套件本身） |
| node11 | 110 ProxCenter | 11 | **docker-ce、containerd.io** | 中高（容器會重啟） |
| node11 | 116 rustdesk | 55 | **libc6、libssl3、perl、python3.10、docker-ce** | 中高 |
| node12 | 101 Pihole | 3 | base-files、dhcpcd-base、libnghttp2 | 低 |
| node12 | 102 librenms | 18 | **mariadb-server／client 全家** | 中（資料庫重啟） |
| node12 | 113 ai | 35 | systemd 全家、mesa、cups 函式庫 | 中低（沒有應用程式套件） |

所有 CT 都沒有被 hold 的套件。

## 5. 步驟三：分批 `--apply`

**原則**：先低風險、一次一台節點；每批先看輸出再做下一批。第一批不加 `--snapshot`（套件小、風險低，而且有每晚備份）。

| 批次 | 節點 | 指令 | 處理的 CT |
| --- | --- | --- | --- |
| 1-a | node10 | `EXCLUDE="105 112 114" /root/ct-apt-update.sh --apply` | 100 |
| 1-b | node11 | `EXCLUDE="105 112 110 116" /root/ct-apt-update.sh --apply` | 103、109 |
| 1-c | node12 | `EXCLUDE="105 112 102 113" /root/ct-apt-update.sh --apply` | 101 |
| 2 | node10／node12 | 見第 6 節 | 114、113 |
| 3 | node11 | 見第 7 節 | 110、116 |

**應該看到**（每個 CT 一行）：

```text
[100 AdGuard] (debian) 開始更新
    apt 結果碼=0；failed 服務 0→0；重開機：不用；日誌 /var/log/ct-apt-update/ct100-<時間>.log
```

| 看到 | 判讀 |
| --- | --- |
| `apt 結果碼=0`、failed 前後相同 | ✅ 成功（`failed` 字樣被標紅只是字面，看數字） |
| `重開機：需要重開機` | 正常，找空檔重開 CT（`pct reboot <ID>`） |
| `!! … 更新後有異常，停止後續 CT` | 腳本自動停止；看日誌 `tail -30 /var/log/ct-apt-update/ct<ID>-*.log` |

**結果**：第一批 CT100、103、109、101 全部 `結果碼=0`、failed `0→0`、不用重開機。腳本只看 systemd 服務，不看網頁或 VPN，所以 IPAM 網頁、WireGuard 連線要另外手動確認。

## 6. 步驟四：Grafana（CT114）13.2.3 → 13.4.0

**風險在哪**：升級跳過 13.3，次版本更新會**自動做資料庫遷移**，遷移只能往前，所以出事時只退回程式版本不夠，還要還原當時備份的資料庫。

### 6-1 更新前檢查（在 node10）

```bash
pct exec 114 -- sh -c 'apt-cache policy grafana | head -3'
pct exec 114 -- sh -c 'ls -l /var/lib/grafana/grafana.db; ls /var/lib/grafana/plugins; cp -a /var/lib/grafana/grafana.db /root/grafana.db.pre-13.4.0 && ls -l /root/grafana.db.pre-13.4.0'
pct exec 114 -- grep -E '"version"|"grafanaDependency"' /var/lib/grafana/plugins/yesoreyeram-infinity-datasource/plugin.json
```

| 指令 | 意思 |
| --- | --- |
| `apt-cache policy grafana` | 目前版本與可更新版本；**看主版本有沒有變** |
| `ls -l …grafana.db` ＋ `cp -a` | 確認是預設的 SQLite 並複製備份（約 2 MB，比快照省 SSD）；若顯示找不到檔案，代表用外部資料庫，做法不同 |
| `ls /var/lib/grafana/plugins` | 列出外掛 |
| `grep … plugin.json` | 第三方外掛（本案的 Infinity）宣告的 Grafana 版本範圍 |

**看到的結果**：

| 檢查 | 結果 |
| --- | --- |
| 版本 | `Installed: 13.2.3`、`Candidate: 13.4.0`（主版本相同） |
| `grafana.db` | 2,146,304 bytes，備份大小相同 |
| 外掛 | 20 個；只有 `yesoreyeram-infinity-datasource` 是第三方，其他是 Grafana 自家名稱 |
| Infinity 4.1.1 | `grafanaDependency` 最後一段 `>=12.2.5-0` 沒有上限，13.4.0 在範圍內（只是外掛宣告，不是保證） |

另外官方的 [Breaking changes 頁面](https://grafana.com/docs/grafana/latest/breaking-changes/)本次**沒有逐條查**，是風險之一。

### 6-2 更新與驗證

```bash
EXCLUDE="100 105 112" /root/ct-apt-update.sh --apply
pct exec 114 -- journalctl -u grafana-server -n 30 --no-pager
pct exec 114 -- sh -c 'grafana-server --version 2>/dev/null || grafana server --version'
pct exec 114 -- journalctl -u grafana-server --since "09:55:14" --no-pager | grep -i -E 'error|fail|migrat' | grep -v 'plugin process exited' | head -30
```

（`--since` 的時間換成服務重啟後的時間。）

**看到的結果**：

| 檢查 | 結果 |
| --- | --- |
| 套件更新 | 結果碼 0、failed `0→0`、不用重開機 |
| 版本 | `Version 13.4.0` |
| 啟動 | 重啟後 `All modules healthy`、`HTTP Server Listen :3000` |
| 資料庫遷移 | 約 13 個 migration，每個都 `successfully executed`，沒有 `failed`、沒有 `level=error` |
| 日誌裡一大批 `plugin process exited … signal: terminated` 的 error | 行首是**舊程序**（PID 不同於新程序），是重啟關機時外掛子程序被終止的雜訊，不是失敗 |
| `GET /apis/quotas.grafana.app/v0alpha1/…/usage` 回 `status=501` | 網頁 Dashboards 頁面去查實驗性 API，這版沒實作；頁面本身正常，視為可忽略（推測，沒看原始碼） |

### 6-3 發現：Grafana 會自己上網下載外掛、回報使用統計

重啟後的日誌出現：

| 行為 | 內容 |
| --- | --- |
| 新安裝 | `grafana-assistantonboarding-app` v2.1.21（從 grafana.com 下載到 `/var/lib/grafana/plugins/`） |
| 更新 | `grafana-metricsdrilldown-app` 3.0.0 → 3.3.0 |
| 日誌 | `Usage stats are ready to report` |

這是 Grafana 13 的「啟動預先安裝外掛」功能（推測，沒有看官方說明）；`grafana-assistantonboarding-app` 的名稱看起來與 Grafana 雲端 AI 助理有關，**在沒設定的情況下會不會傳送資料我不確定**。檢查設定：

```bash
pct exec 114 -- grep -n -E 'reporting_enabled|check_for_updates|check_for_plugin_updates|preinstall' /etc/grafana/grafana.ini
```

**看到的結果**：四項都是行首有 `;` 的註解（用預設值，預設全部**開啟**）。注意 `preinstall_disabled` 那行是 `; preinstall_disabled = false`（分號後**有空格**）。

### 6-4 關閉這四項（依「資料不上雲」原則）

```bash
pct exec 114 -- sh -c 'cp -a /etc/grafana/grafana.ini /root/grafana.ini.bak-20261211 && sed -i -e "s/^;reporting_enabled = true/reporting_enabled = false/" -e "s/^;check_for_updates = true/check_for_updates = false/" -e "s/^;check_for_plugin_updates = true/check_for_plugin_updates = false/" -e "s/^; preinstall_disabled = false/preinstall_disabled = true/" /etc/grafana/grafana.ini && grep -n -E "^(reporting_enabled|check_for_updates|check_for_plugin_updates|preinstall_disabled)" /etc/grafana/grafana.ini && sed -n "1,2034p" /etc/grafana/grafana.ini | grep "^\[" | tail -1'
```

| 片段 | 意思 |
| --- | --- |
| `cp -a … .bak-20261211` | 先備份設定檔 |
| `s/^;X = true/X = false/` | 把註解那一行取消註解並改值；**樣式要和實際內容完全一致**（`; preinstall_disabled` 有空格，少寫就改不到） |
| 最後的 `sed -n … \| grep "^\[" \| tail -1` | 印出該行所屬的區段標題，確認 `preinstall_disabled` 在 `[plugins]` |

**應該看到**：四行行首沒有 `;` 的設定（`reporting_enabled`、`check_for_updates`、`check_for_plugin_updates` 為 `false`，`preinstall_disabled` 為 `true`）與 `[plugins]`。

**重啟並驗證**：

```bash
pct exec 114 -- systemctl restart grafana-server
pct exec 114 -- journalctl -u grafana-server --since "-2min" --no-pager | grep -i -E 'installing plugin|updating plugin|HTTP Server Listen|error' | grep -v 'plugin process exited'
```

**看到的結果**：新程序 `HTTP Server Listen :3000`，**沒有** `Installing plugin`／`Updating plugin`，網頁與儀表板正常。

**留下的備份**：CT114 內 `/root/grafana.db.pre-13.4.0`、`/root/grafana.ini.bak-20261211`，確認幾天沒問題再刪。

### 6-5 CT113（ai）

35 個套件（systemd 全家、mesa、cups 函式庫，沒有應用程式套件），`EXCLUDE="101 102 105 112" /root/ct-apt-update.sh --apply`，結果碼 0、failed `0→0`、不用重開機。

## 7. 步驟五：Docker 的 CT（110 ProxCenter、116 rustdesk）

**風險**：`docker-ce`、`containerd.io` 更新時 Docker 服務會重啟，容器停一下再起來；能不能自己起來要看重啟策略。

```bash
for id in 110 116; do
  echo "=== CT$id"
  pct exec $id -- sh -c 'apt-cache policy docker-ce | head -3; docker ps --format "{{.Names}}\t{{.Status}}\t{{.Image}}"'
  echo "-- 重啟策略"
  pct exec $id -- sh -c 'for c in $(docker ps -q); do docker inspect -f "{{.Name}} {{.HostConfig.RestartPolicy.Name}}" $c; done'
done
```

| 片段 | 意思 |
| --- | --- |
| `apt-cache policy docker-ce \| head -3` | Docker 版本變化 |
| `docker ps --format …` | 執行中的容器 |
| `docker inspect -f "{{.Name}} {{.HostConfig.RestartPolicy.Name}}"` | 每個容器的重啟策略；`always`／`unless-stopped` 會自動起來，`no` 或空白不會 |

**看到的結果**：

| CT | Docker 版本 | 容器與策略 |
| --- | --- | --- |
| 110 ProxCenter | 29.9.3 → 29.10.2 | orchestrator、frontend、postgres、weasyprint，全 `unless-stopped`、healthy |
| 116 rustdesk | 29.10.0 → 29.10.2 | hbbs、hbbr，全 `unless-stopped` |

**更新與驗證**（CT110 與 CT116 各自單獨做，更新前先確認 PBS 上該 CT 昨晚的備份成功，且沒有人在用 RustDesk 遠端）：

```bash
EXCLUDE="103 105 109 112 116" /root/ct-apt-update.sh --apply
pct exec 110 -- docker ps --format "{{.Names}}\t{{.Status}}"
EXCLUDE="103 105 109 110 112" /root/ct-apt-update.sh --apply
pct exec 116 -- docker ps --format "{{.Names}}\t{{.Status}}"
```

**看到的結果**：

| CT | 結果 |
| --- | --- |
| 110 | 結果碼 0、failed `0→0`；更新約 1 分鐘後 4 個容器 `Up About a minute (healthy)`（原本 `Up 58 minutes`，代表 Docker 重啟過、容器自己起來） |
| 116 | 結果碼 0、failed `0→0`、**需要重開機**（`libc6`、`libssl3`）；`hbbs`、`hbbr` `Up 52 seconds` |

CT116 用 `pct reboot 116` 重開後，容器自動回來（`unless-stopped`），RustDesk 客戶端可連。hbbs／hbbr 是容器，用的是映像檔自己的函式庫，所以「需要重開機」不急。

## 8. 步驟六：CT102（LibreNMS）MariaDB 11.8.6 → 11.8.9（2026-12-14）

等 rrdcached 的快照刪除、每日寫入穩定後才更新（避免把 MariaDB 更新的寫入混進比對數據）。

| 步驟 | 指令（在 CT102 所在節點） | 結果 |
| --- | --- | --- |
| 版本檢查 | `pct exec 102 -- sh -c 'apt-cache policy mariadb-server \| head -3; mariadb --version'` | Installed 11.8.6 → Candidate 11.8.9（同為 11.8 系列修補版）；服務 `active` |
| 備份 | PBS 網頁 Content 看 `ct/102` 昨晚備份 | 成功 |
| 更新 | `EXCLUDE="101 105 112 113" /root/ct-apt-update.sh --apply` | 結果碼 0、failed `0→0`、不用重開機 |
| 驗證 | `systemctl is-active mariadb`、`mariadb --version`、`ps … rrdcached`、`runuser -u librenms -- /opt/librenms/validate.php` | `active`、11.8.9、rrdcached 程序仍在（跑了 3 天多，沒被重啟）；`validate.php` 資料庫與 rrdcached 項目全是 `[OK]`，但有**兩個 `[FAIL]`**：`The poller is not running. No poller ran in the last 300 seconds`、`No active python wrapper pollers found` |

**兩個 FAIL 是暫時的**：MariaDB 重啟後，`validate.php` 剛好跑在輪詢恢復之前。約 5 分鐘後再查：

```bash
pct exec 102 -- sh -c 'date; mariadb -e "select now(), max(last_polled) from librenms.devices"'
pct exec 102 -- systemctl list-timers --all --no-pager | grep -i librenms
pct exec 102 -- runuser -u librenms -- /opt/librenms/validate.php | grep -E 'poller|FAIL|WARN'
```

| 片段 | 意思 |
| --- | --- |
| `select now(), max(last_polled) from librenms.devices` | 現在時間與設備最近一次被輪詢的時間（root 以本機 socket 連資料庫，不用密碼） |
| `systemctl list-timers … grep -i librenms` | LibreNMS 新版用 `librenms-scheduler.timer` 觸發輪詢 |
| `validate.php \| grep …` | 只看 poller 相關與有問題的項目 |

**看到的結果**：`last_polled` 比現在早約 3 分鐘；`librenms-scheduler.timer` 每分鐘觸發；cron 也有 `poller-wrapper.py`；`validate.php` 變成 `[OK] Active pollers found`、`[OK] Python poller wrapper is polling`，兩個 FAIL 消失。

## 9. 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| 貼長腳本後畫面錯亂 | 多半是終端機顯示問題；用 `bash -n`、`grep -c ''`、`grep -n -E …` 驗證檔案（第 3 節） |
| `failed` 被標成紅色 | 只是字面；看 `0→0` 的數字 |
| `重開機：需要重開機` | 正常；`pct reboot <ID>`，重開前確認沒有人在用該服務 |
| dry-run 沒有被 hold 的套件行 | 代表沒有 hold；有的話腳本會多印一行 |
| `sed -i` 改設定檔沒生效 | 比對實際內容：`; preinstall_disabled`（分號後有空格）與 `;reporting_enabled`（沒有空格）寫法不同，樣式要完全一致 |
| Grafana 日誌一堆 `plugin process exited … signal: terminated` | 行首是舊程序的 PID，是重啟關機的雜訊；看新程序有沒有 `All modules healthy` |
| 更新資料庫後 `validate.php` 出現 `The poller is not running` | 資料庫剛重啟的暫時現象；等 5～10 分鐘，確認 `max(last_polled)` 在最近 5～6 分鐘內再重跑（第 8 節） |
| 忘記某個 CT 的登入密碼 | 在 CT 所在的 PVE 節點用 `pct enter <ID>` 進去（不用密碼），再 `passwd <帳號>` 重設；先用 `ha-manager status \| grep ct:<ID>` 確認 CT 在哪台。SSH 直連 root 在 Ubuntu 預設可能被拒（`PermitRootLogin prohibit-password`），要用一般使用者或金鑰 |
| 腳本只在這台節點的 CT 有動作 | 設計如此；CT 被 HA 搬走後，到新節點執行 |

## 待辦

- [ ] CT105（Graylog）、CT112（Wazuh）：用各自 SOP 更新，不用本腳本
- [x] CT114 的 `/root/grafana.db.pre-13.4.0`、`/root/grafana.ini.bak-20261211`：12/20 確認 Grafana 13.4.0 運作正常後已刪除（`rm -v` 只列兩個明確檔名）
- [ ] 查 Grafana 13.3、13.4 的 Breaking changes（本次沒有逐條查）
- [ ] 確認 IPAM 網頁與 WireGuard 連線在更新後是否正常（腳本看不到）

## 延伸閱讀

- [Grafana 13.3 新版整理](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/grafana-13-3-release-notes/)
- [RustDesk Server OSS 部署](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/rustdesk-server-oss-lxc-docker-sop/)
- [ProxCenter 與 Ceph 滾動更新](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/proxcenter-ceph-rolling-update/)

{% endraw %}
