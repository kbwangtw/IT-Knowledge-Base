---
layout: default
title: "降低 Ceph SSD 寫入：關掉展示 VM、LibreNMS 啟用 rrdcached，並建立 SMART 新基準"
date: 2026-12-11
categories: [PVE, Ceph, SSD, LibreNMS]
permalink: /docs/pve/librenms-rrdcached-ssd-wear/
last_modified_at: 2026-12-20
---

{% raw %}

# 降低 Ceph SSD 寫入：關掉展示 VM、LibreNMS 啟用 rrdcached，並建立 SMART 新基準

> **一句話**：三顆 M.2 NVMe 當 Ceph OSD，其中一顆（Lexar）已用掉 22% 壽命；先量出各 VM／CT 每天寫多少，關掉五台展示用 VM、替 LibreNMS 啟用 `rrdcached`，LibreNMS 的每日寫入從約 15～16 GB 降到約 **5.3 GB**，並在 2026-12-11 讀下三顆 SMART 當**新基準**，2～4 週後再比較。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 用 Ceph＋消費級 NVMe 當 OSD、想知道寫入從哪來並降低磨損的人 |
| 環境 | PVE 9.2 三節點；Ceph 三份副本（size=3）；每節點一顆 2TB NVMe（BIWIN、Lexar、KINGSTON 各一）；LibreNMS 跑在 CT102 |
| 日期 | 2026-12-09～2026-12-20 |
| 結論 | ✅ 五台展示 VM 已關機（保留每晚備份）✅ LibreNMS 啟用 `rrdcached`，CT102 每日寫入 15～16 GB → 約 5.3 GB（12/10～12/13 四個完整日平均，降約 66%）✅ 三顆 OSD SMART 新基準已記錄 ✅ 快照 `pre-rrdcached-20261209` 已刪除（12/14）✅ CT102 的 MariaDB 更新完成（12/14） ⏳ 2～4 週後再讀 SMART，算實際每日寫入 |

## 1. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| OSD | Ceph 存資料的單位；本案一顆 NVMe = 一個 OSD |
| size=3 | 每份資料寫三份，**三顆 OSD 各寫一份**，所以每顆都承受全部寫入 |
| SMART | 碟自己記錄的健康資訊；用 `smartctl` 讀 |
| `Data Units Written` | 累計寫入量；**1 單位 = 512,000 bytes** |
| `Percentage Used` | 廠商依自己的耐寫額度算出的壽命消耗百分比；到 100% 不等於立刻壞，但之後風險升高 |
| 寫入放大 | VM 寫 1 GB，實際落到 SSD 的資料更多（Ceph BlueStore 的日誌與 RocksDB、小量隨機寫入）；本案估算約 2.5 倍（**估算，非實測**） |
| `rrdcached` | RRD 檔案的快取服務；LibreNMS 每 5 分鐘更新上千個 RRD 檔，用它把更新暫存、約每 30 分鐘批次寫回 |
| HA 資源 | 由 PVE HA 管理的 VM／CT；要用 `ha-manager` 停啟，不能只用 `qm stop` |

## 2. 全貌

```text
VM／CT 寫入 ──▶ Ceph（size=3）──▶ 三顆 OSD 各寫一份（含寫入放大）
                     │
   降低來源 ◀────────┴──────── 量：每個 guest 每天寫多少 → 找最大的
   ① 關掉不用的 VM（五台展示 VM）
   ② LibreNMS 用 rrdcached 合併小量寫入（CT102）
   ③ 讀 SMART 建立新基準 → 2～4 週後算實際每日寫入
```

## 3. 步驟一：量出每個 guest 每天寫多少

**做什麼**：用 PVE 內建的歷史資料算每天寫入 GB。

**注意**：只開部分時段的 VM（展示機常關機），**要把關機時間也算進去**（每日總量 ÷ 整天），否則平均值會被誇大；本案第一版腳本曾把一台 VM 估成 23.9 GB／天，實際只有 5.6 GB／天。

在**任一 PVE 節點**執行（CT102 若被 HA 搬家，`node12` 要換成它所在的節點）：

```bash
daily() { pvesh get /nodes/$1/lxc/$2/rrddata --timeframe month --cf AVERAGE --output-format json | python3 -c '
import json,sys,time
d=json.load(sys.stdin)
step=d[1]["time"]-d[0]["time"]
acc={}
for x in d:
    v=x.get("diskwrite")
    if v is None:
        continue
    day=time.strftime("%m-%d",time.localtime(x["time"]))
    acc[day]=acc.get(day,0)+v*step
for k in sorted(acc)[-14:]:
    print(k,"%.1f GB"%(acc[k]/1e9))
'; }
echo "== CT102 (LibreNMS)"; daily node12 102
```

| 片段 | 意思 |
| --- | --- |
| `pvesh get /nodes/$1/lxc/$2/rrddata --timeframe month` | 取該 CT 近一個月的歷史資料（VM 把 `lxc` 換成 `qemu`） |
| `diskwrite` | 每秒寫入位元組的平均 |
| `v*step` | 每個資料點的寫入量 = 速率 × 間隔秒數 |
| 依日期加總 | 該日總寫入量 |

**看到的結果**（改前，CT102）：每天 13.2～17.4 GB，多數 15～16 GB。

**寫入來源排序**（改前，估算）：

| 來源 | 結論 |
| --- | --- |
| LibreNMS（CT102） | **每天穩定 15～17 GB，最大且最容易降** |
| Wazuh（CT112） | 平常 3～7 GB／天；重啟或升級後會有一次性高峰（漏洞偵測資料庫），不是持續性問題 |
| 五台展示 VM | 關機後不再寫入 |
| 每顆 OSD | 改前約 170 GB／天（SMART 累計寫入推算） |

## 4. 步驟二：關掉不用的展示 VM

**做什麼**：WinClient、UBClient、DC01、DC02、CA 都是展示環境，不真的使用，關機並保留每晚備份。

**HA 管理的 VM 要用 `ha-manager` 停**，不能只用 `qm shutdown`（HA 會把它再開起來）：

```bash
ha-manager set vm:<ID> --state stopped
ha-manager status | grep vm:<ID>
```

| 片段 | 意思 |
| --- | --- |
| `ha-manager set vm:<ID> --state stopped` | 讓 HA 把這台 VM 保持關機 |
| `--state started` | 要重新開機時改成這個 |
| `ha-manager status \| grep vm:<ID>` | 確認狀態是 `stopped` |

**AD 相關的注意事項**：

| 項目 | 說明 |
| --- | --- |
| 關機順序 | 先關非 FSMO 角色那台（DC01 持有全部 FSMO），再關 DC01 |
| 開機順序 | **先開 DC01** |
| 兩台一起開關 | 兩台 DC 要一起關、一起開；長時間不同步超過墓碑存活期（約 180 天）會有複寫問題 |
| CA | 是企業根 CA，長時間關機會讓 CRL 過期 |

## 5. 步驟三：LibreNMS 啟用 rrdcached（CT102，Debian 13）

**做什麼**：安裝 `rrdcached`，設定 30 分鐘批次寫回，再讓 LibreNMS 透過 socket 使用它。**官方說明預期效果**是磁碟 Ops/sec 通常降 30～40%（[官方文件](https://docs.librenms.org/Extensions/RRDCached/)）；寫入位元組降幅依環境而異，本案實測見第 6 節。

### 5-1 更新前快照（在 CT102 所在節點）

```bash
pct snapshot 102 pre-rrdcached-20261209
```

快照名稱不要含 `reboot`。快照存在期間，Ceph 對 CT102 的新寫入會多一次 COW（推測），**不宜放太久**。

### 5-2 安裝與設定（在 CT102 內，`pct enter 102`）

```bash
apt-get install rrdcached
cp -a /etc/default/rrdcached /root/rrdcached.default.orig
cat > /etc/default/rrdcached <<'EOF'
BASE_OPTIONS="-B -F -R"
BASE_PATH=/opt/librenms/rrd/
DAEMON_GROUP=librenms
DAEMON_USER=librenms
DAEMON=/usr/bin/rrdcached
JOURNAL_PATH=/var/lib/rrdcached/journal/
PIDFILE=/var/run/rrdcached.pid
SOCKFILE=/run/rrdcached.sock
SOCKGROUP=librenms
WRITE_JITTER=1800
WRITE_THREADS=4
WRITE_TIMEOUT=1800
EOF
chown librenms:librenms /var/lib/rrdcached/journal/
systemctl restart rrdcached
```

| 片段 | 意思 |
| --- | --- |
| `-B -F -R` | `-B` 只允許存取 `BASE_PATH` 之下；`-F` 關機時刷寫；`-R` 允許遞迴建立目錄 |
| `WRITE_TIMEOUT=1800` | 資料最多在記憶體停 30 分鐘才寫回，所以圖上最新資料點可能晚到約 30 分鐘 |
| `WRITE_JITTER=1800` | 讓各檔案的寫回時間隨機分散，避免同時寫 |
| `WRITE_THREADS=4` | 寫回用的執行緒數 |
| `JOURNAL_PATH` | 日誌目錄；非正常關機後用它回放，資料通常不會丟（**未實測**） |
| `SOCKGROUP=librenms` | socket 的群組，LibreNMS 用這個群組存取（socket 本身沒有驗證，不要開放給其他使用者） |

**驗證**（舊式 SysV 腳本轉成的單元會顯示 `RemainAfterExit`，**用 `ps` 與 socket 判斷，不要看 `is-active`**）：

```bash
ps -o pid,user,args -C rrdcached
ls -l /run/rrdcached.sock
ls -ld /var/lib/rrdcached/journal
```

**應該看到**：程序使用者是 `librenms`，參數含 `-w 1800 -z 1800 -t 4 -b /opt/librenms/rrd/ -j … -G librenms -U librenms`；socket 是 `srwxrw---- root librenms`；日誌目錄 owner 是 `librenms`。此時 LibreNMS **還在直接寫檔**，因為還沒告訴它使用 rrdcached。

### 5-3 告訴 LibreNMS 使用它

先記下改前的基準，再設定：

```bash
find /opt/librenms/rrd -name '*.rrd' -mmin -6 | wc -l
ls /etc/rc2.d/ | grep -i rrdcached
systemctl is-enabled rrdcached
runuser -u librenms -- /opt/librenms/lnms config:set rrdcached "unix:/run/rrdcached.sock"
runuser -u librenms -- /opt/librenms/lnms config:get rrdcached
```

| 指令 | 意思 |
| --- | --- |
| `find … -mmin -6 \| wc -l` | **基準**：最近 6 分鐘被更新的 RRD 檔數（LibreNMS 每 5 分鐘輪詢一次） |
| `ls /etc/rc2.d/ \| grep -i rrdcached` | 開機啟動連結（`S01rrdcached`） |
| `systemctl is-enabled rrdcached` | 舊式腳本轉成的單元，通常回 `enabled` 或 `generated` |
| `runuser -u librenms -- …` | 以 `librenms` 身分執行；這個 CT **沒有裝 `sudo`** |
| `lnms config:set rrdcached "unix:/run/rrdcached.sock"` | 官方文件的設定指令 |

**看到的結果**：基準 **1691**、`S01rrdcached`、`enabled`、`config:get` 回 `unix:/run/rrdcached.sock`。

### 5-4 驗證

| 時間 | 指令 | 結果 |
| --- | --- | --- |
| 設定後約 15 分鐘 | `find … -mmin -6 \| wc -l` | **0**（所有更新暫存在記憶體，還在第一個 30 分鐘內） |
| 同上 | `ls -l /var/lib/rrdcached/journal/` | 出現 `rrd.journal.*`，約 688 KB 且持續增長 |
| 約 46 分鐘 | `find … -mmin -6 \| wc -l` | **277**（開始刷寫，且遠小於 1691） |
| 同上 | `ps -o pid,user,etime,args -C rrdcached` | 程序存活 46:43，沒有重啟 |
| 同上 | 日誌 `grep -i -E 'rrd\|error' /opt/librenms/logs/librenms.log \| tail -5` | 沒有 `rrd` 錯誤 |
| 同上 | LibreNMS 網頁看一張圖 | 沒有資料缺口 |

**277 怎麼看**：每個檔案約每 30 分鐘才寫一次，一個 6 分鐘的視窗約只有 6/30＝20% 的檔被寫，推算約 340（**推算，非官方數字**），277 落在合理範圍。

## 6. 結果：CT102 每日寫入

| 日期 | 每日寫入 |
| --- | --- |
| 12/01～12/08 | 15.1～16.7 GB（平均約 15.6） |
| 12/09 | 13.8（換設定當天，混有改前數據） |
| **12/10** | **4.8** |
| **12/11** | **6.0** |
| **12/12** | **5.5** |
| **12/13** | **4.7** |
| 12/14（只過了一部分） | 3.1（不計） |

12/09 是換設定當天（混有改前數據），12/10～12/13 是四個完整日，**平均約 5.3 GB／天**。

降幅約 **66%**（15.6 → 5.3 GB），比官方的「Ops/sec 降 30～40%」好很多；兩者是不同指標（位元組數 vs 操作數）。12/11 稍高（6.0 GB），沒有查原因，單日波動在合理範圍。

**對 SSD 的意義（估算）**：CT102 在 guest 端少寫約 11 GB／天，乘上寫入放大約 2.5，每顆 OSD 約少寫 27 GB／天，約佔原本 170 GB／天的 16%。實際效果以 SMART 差值為準。

## 7. 步驟四：讀 SMART 建立新基準

**做什麼**：先找出每顆 OSD 對應的裝置。**NVMe 裝置名稱會在重開機後對調，不要記名稱**（11/02 整叢集重開機後 node11 與 node12 對調過），每次先查：

```bash
for i in 0 1 2; do echo "== osd.$i"; ceph osd metadata $i | grep -E '"hostname"|"devices"|bluestore_bdev_dev_node'; done
```

| 片段 | 意思 |
| --- | --- |
| `ceph osd metadata <id>` | 該 OSD 的主機與實體裝置 |
| `"devices"` | 底層實體碟（例如 `nvme0n1`） |
| `bluestore_bdev_dev_node` | 顯示 `/dev/dm-*` 是 LVM 邏輯卷，不是實體碟 |

**看到的結果**（2026-12-11）：三台都是 `nvme0n1`（osd.0 在 node10、osd.1 在 node11、osd.2 在 node12）。

再到**各 OSD 所在節點**讀 SMART：

```bash
smartctl -a /dev/nvme0n1 | grep -E 'Model Number|Percentage Used|Data Units Written'
```

**新基準（2026-12-11 約 09 點）**：

| OSD | 節點 | 型號 | Percentage Used | Data Units Written |
| --- | --- | --- | --- | --- |
| osd.0 | node10 | BIWIN NV7200 2TB | 6% | 55,688,854（28.5 TB） |
| osd.1 | node11 | Lexar SSD THOR PRO 2TB | **22%** | 55,044,442（28.1 TB） |
| osd.2 | node12 | KINGSTON SNV3S2000G | 5% | 49,617,231（25.4 TB） |

**讀法**：

| 項目 | 說明 |
| --- | --- |
| 型號 | 一定要核對，才不會讀到系統碟 |
| 累計寫入 | 三顆差不多（25～28.5 TB） |
| 壽命消耗 | 差很多：Lexar 22%，另兩顆 5～6% |

**反推「100% 對應多少寫入」**（寫入量 ÷ 已用百分比；**反推，不是廠商規格**，實際 TBW 以規格書為準，我沒有查）：

| 碟 | 估算 |
| --- | --- |
| Lexar（osd.1） | 28.1 ÷ 0.22 ≈ **128 TB** |
| BIWIN（osd.0） | 約 440～520 TB（百分比是整數四捨五入，範圍很寬） |
| Kingston（osd.2） | 約 460～560 TB（同上） |

Lexar 的耐寫額度約只有另兩顆的 1/4，是叢集的**壽命瓶頸**。

**Lexar 剩餘壽命粗估**（剩約 100 TB）：

| 情境 | 每顆 OSD 每日寫入（估算） | 到 100% |
| --- | --- | --- |
| 改前 | 約 170 GB／天 | 約 1.6 年 |
| 關五台 VM＋rrdcached 後 | 約 78～98 GB／天 | 約 3 年上下 |

以上都是估算；真正的每日寫入要等下次讀 SMART。**下次讀取**：2026-12-25～2027-01-08 之間，同樣的指令，每日寫入 ＝ `(新 Data Units − 今天的值) × 512000 ÷ 天數`。

**更換時機（我的建議，不是廠商規定）**：osd.1 的 `Percentage Used` 到 **40%** 時備好備品，到 **60%** 排定更換。

## 8. 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| 在節點上 `qm status`／`qm config` 找不到某台 VM | `qm` 只看本機的 VM；改用 `pvesh get /nodes/<node>/qemu/<ID>/config` 或 `pvesh get /cluster/resources` |
| 用 `qm shutdown` 關 HA 管理的 VM，過一會又開起來 | 要用 `ha-manager set vm:<ID> --state stopped` |
| `sudo: command not found` | 這個 CT 沒裝 `sudo`；用 `runuser -u librenms -- <指令>` |
| `systemctl is-active rrdcached` 回 `inactive`，程序明明在跑 | 舊式 SysV 腳本轉成的單元，用 `ps`、socket 判斷 |
| 設定後圖上最新資料晚約 30 分鐘 | `WRITE_TIMEOUT=1800` 的預期行為，不是壞掉 |
| `smartctl` 的通電時數或 `Percentage Used` 與先前對不上 | 很可能讀到另一顆 NVMe（系統碟）；先 `ceph osd metadata` 查裝置，再核對 `Model Number` |
| 用平均值估 VM 每日寫入，開關機的 VM 數字太大 | 要把關機時間算進去：每日總量 ÷ 整天（本文第 3 節的腳本） |
| `/proc/<pid>/io` 的 `write_bytes` 看起來比該程序實際寫的多 | 它包含已結束的子程序累計的寫入（CT 裡 PID 1 常因此偏大） |

## 待辦

- [x] 刪除快照：`pct delsnapshot 102 pre-rrdcached-20261209`（12/14，四個完整日數據穩定後；`pct listsnapshot 102` 只剩 `current`）
- [x] CT102 套件更新（12/14）：MariaDB 11.8.6 → 11.8.9，輪詢恢復，見[批次更新文章](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/lxc-batch-apt-update-script/)
- [ ] 12/25～01/08：再讀三顆 SMART，算實際每日寫入並更新本文
- [ ] 規劃 osd.1（Lexar）備品；`Percentage Used` 到 40% 時備好、60% 時排定更換（建議值，非廠商規定）
- [ ] 評估 LibreNMS 裡五台已關機 VM 的裝置：停止輪詢與告警（選單位置未確認）
- [ ] 先前文章中「node10、node11 是 `nvme0n1`、node12 是 `nvme1n1`」已過時，以 `ceph osd metadata` 為準

## 延伸閱讀

- [Ceph 出現 BlueStore 慢操作告警：硬碟壞了嗎？](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/ceph-bluestore-slow-op-backup-schedule/)
- [批次更新 PVE 上的 LXC](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/lxc-batch-apt-update-script/)
- [LibreNMS 官方文件：RRDCached](https://docs.librenms.org/Extensions/RRDCached/)

{% endraw %}
