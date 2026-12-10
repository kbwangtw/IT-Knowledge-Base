---
layout: default
title: "PBS31 的備份與資料流是不是走資料網？用 findmnt、ss 實測確認"
date: 2026-12-10
categories: [PVE, PBS, Network, Troubleshooting]
permalink: /docs/pve/pbs31-data-network-verification/
last_modified_at: 2026-12-10
---

# PBS31 的備份與資料流是不是走資料網？用 findmnt、ss 實測確認

> **一句話**：想把 PBS31 的備份與資料流從管理網搬到 10G 的資料網，先實測發現**早就走資料網了，不用改任何設定**；PBS 網頁「Connection Information」顯示的是管理網位址，容易誤會成資料流走管理網，真正要看的是 `findmnt`（NAS 掛載來源）、`storage.cfg`（PVE 連哪個位址）與 `ss`（實際連線）。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 想確認備份流量走哪張網卡的人；看到 PBS 網頁位址不確定資料流走哪的人 |
| 環境 | PVE 9.2 三節點；PBS31（PBS 4.2.14，跑在 NAS 的 Virtual Machine Manager 裡，兩張網卡）；NAS 為 Synology DS723+（Tokyo16），datastore 以 CIFS（SMB）掛載 |
| 日期 | 2026-12-10 |
| 結論 | ✅ 節點 → PBS31 走資料網 ✅ PBS31 → NAS 走資料網 ✅ 管理網只用在網頁與登入 ⏳ node11、node12 的備份連線尚未逐一抓過 |

> 文中 IP 都是文件示範位址：管理網 192.0.2.0/24、資料（儲存）網 198.51.100.0/24；最後一個數字和真實環境對得上（PBS31 是 .31、NAS 是 .16、node10 是 .10、使用者的電腦是 .27），網段不是真的。

## 1. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| 管理網 | 登入網頁、SSH、Gateway 走的網段，本文是 192.0.2.0/24 |
| 資料網（儲存網） | 備份與檔案資料走的網段，本文是 198.51.100.0/24，NAS 的 10G 網卡在這個網段 |
| PBS31 | Proxmox Backup Server，收 PVE 的備份；它自己有兩張網卡，一張管理、一張資料 |
| datastore | PBS 存備份的空間；本案叫 Tokyo16，實際是 PBS31 掛載 NAS 的 SMB 資料夾（`/mnt/tokyo16`） |
| `findmnt` | 看某個目錄「實際掛載自哪裡」的指令 |
| `ss` | 看目前有哪些網路連線（誰連到誰、用哪個 IP） |
| `dport` / `sport` | 連線的「目的埠」與「來源（本機）埠」，過濾連線時方向要選對（見常見問題） |
| 雙堆疊（`::ffff:`） | 程式同時聽 IPv4 與 IPv6；IPv4 連線會顯示成 `[::ffff:198.51.100.31]`，只是顯示方式，位址還是 IPv4 |

## 2. 全貌：備份資料到底走哪幾段

```text
管理：   192.0.2.27（使用者的電腦） ──▶ 192.0.2.31（PBS31 網頁 :8007）
備份：   198.51.100.10（node10）    ──▶ 198.51.100.31（PBS31 :8007）
資料：   198.51.100.31（PBS31）      ──▶ 198.51.100.16（NAS SMB :445）
```

PBS31 是 NAS 上的 VM，PBS31 ↔ NAS 這段在 NAS 內部的虛擬交換器，**不一定經過實體網卡**（推測，沒有實測），所以不用期待這段因為網卡是 10G 就變快；細節見[全叢集關機文章](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/pve-cluster-full-shutdown/)第 8 節。

## 3. 為什麼會誤會：PBS 網頁的 Connection Information

PBS 網頁 Datastore → Summary → **Show Connection Information** 顯示：

| 欄位 | 看到的 | 實際意思 |
| --- | --- | --- |
| Hostname/IP | 192.0.2.31（管理網位址） | 給「別的機器要連這個 datastore」用的連線字串（`proxmox-backup-client` 用）；內容多半跟著你登入網頁用的位址（推測，沒有看原始碼） |
| Repository | `192.0.2.31:Tokyo16` | 客戶端用的 Repository 字串 |
| 沒有的東西 | NAS 的位址 | datastore 掛載 NAS 的資訊在作業系統（`/etc/fstab`），網頁看不到 |

**所以這個對話框不能拿來判斷備份或資料流走哪張網卡**。

## 4. 步驟一：看 PBS31 的網卡與 NAS 掛載來源

**做什麼**：確認 PBS31 有哪些 IP、datastore 目錄掛載自哪個 NAS 位址。

**在 PBS31 執行**（網頁 Administration → Shell，或 SSH）：

```bash
ip -br addr
ip route
findmnt --mountpoint /mnt/tokyo16
grep -n -i -E 'cifs|tokyo16' /etc/fstab
ping -c 3 198.51.100.16
```

| 指令 | 意思 |
| --- | --- |
| `ip -br addr` | 簡短列出每張網卡與 IP |
| `ip route` | 路由表；直連網段會顯示 `dev nicX`，default 顯示預設閘道 |
| `findmnt --mountpoint /mnt/tokyo16` | 該目錄實際掛載自哪裡（SOURCE 欄）與選項 |
| `grep … /etc/fstab` | 開機自動掛載的設定行 |
| `ping -c 3 198.51.100.16` | 從 PBS31 能不能到 NAS 的資料網位址 |

**看到的結果**：

| 檢查 | 結果 | 判讀 |
| --- | --- | --- |
| `ip -br addr` | `nic0` 192.0.2.31/24、`nic1` 198.51.100.31/24 | ✅ 兩張網卡，管理與資料分開 |
| `ip route` | default 走 `nic0`（管理網閘道）；198.51.100.0/24 直連 `nic1` | ✅ 資料網是直連網段，不經閘道 |
| `findmnt` | SOURCE `//198.51.100.16/PBS_BK_Folder`、`vers=3.1.1`、`addr=198.51.100.16` | ✅ NAS 掛載走資料網 |
| `fstab` | `//198.51.100.16/PBS_BK_Folder /mnt/tokyo16 cifs credentials=…`（帳密放在獨立的 credentials 檔，不在 fstab 裡） | ✅ 開機也會用資料網位址 |
| `ping` | 0.3～0.4 ms | ✅ 通 |

## 5. 步驟二：看 PVE 的 PBS storage 連哪個位址

**在任一 PVE 節點執行**：

```bash
ip -br addr | grep -E '198\.51\.|192\.0\.2\.'
grep -B1 -A10 '^pbs:' /etc/pve/storage.cfg
ping -c 3 198.51.100.31
```

| 指令 | 意思 |
| --- | --- |
| `ip -br addr \| grep …` | 節點有沒有資料網與管理網的位址 |
| `grep -B1 -A10 '^pbs:' /etc/pve/storage.cfg` | 看 PVE 的 PBS storage 設定；`/etc/pve/storage.cfg` 是叢集共用的，三台看到的一樣 |
| `ping -c 3 198.51.100.31` | 節點到 PBS31 資料網位址通不通 |

> 貼出或留存時，`storage.cfg` 的 `username`、`password` 值要遮掉（`fingerprint` 是憑證指紋，不是密碼）。

**看到的結果**：

| 檢查 | 結果 | 判讀 |
| --- | --- | --- |
| node10 網卡 | `vmbr0` 192.0.2.10/24（管理）、`Cluster` 198.51.100.10/24（資料） | ✅ 節點有資料網位址 |
| `pbs: PBS31` | `server 198.51.100.31`、`datastore Tokyo16` | ✅ PVE 連的是 PBS31 的資料網位址 |
| `ping` | 0.3～0.6 ms，0% loss | ✅ 通 |

## 6. 步驟三：看實際連線（最有說服力）

**做什麼**：設定可能寫對、實際連線卻走別條，所以要看**真正建立的連線**。

**PBS31 → NAS（SMB，埠 445）**，在 PBS31 執行：

```bash
ss -tn state established '( dport = :445 )'
```

| 片段 | 意思 |
| --- | --- |
| `ss -tn` | 列出 TCP 連線，不做名稱解析 |
| `state established` | 只看已建立的連線 |
| `dport = :445` | 目的埠是 445（SMB）；PBS31 在這裡是客戶端，所以用 `dport` |

**看到的結果**：Local `198.51.100.31:<隨機埠>` → Peer `198.51.100.16:445`。✅ PBS31 讀寫 NAS 走資料網。

**節點 → PBS31（埠 8007）**，**備份進行中**在 PBS31 執行：

```bash
ss -tn state established '( sport = :8007 )'
```

| 片段 | 意思 |
| --- | --- |
| `sport = :8007` | 本機（來源）埠是 8007；PBS31 在這裡是伺服器，8007 是它自己的埠，所以用 `sport` |

**看到的結果**（備份 VM 時；`[::ffff:…]` 是雙堆疊對映顯示，位址就是 IPv4）：

| Local（PBS31） | Peer | 判讀 |
| --- | --- | --- |
| `192.0.2.31:8007`（三條） | `192.0.2.27`（使用者電腦，不同來源埠） | 管理網：網頁與登入 session |
| `198.51.100.31:8007` | `198.51.100.10:<埠>`（node10） | ✅ **備份連線走資料網** |

備份當時進度訊息：`scsi0: dirty-bitmap status: created new`（這個 VM 沒有可用的變更追蹤，整顆 60 GiB 磁碟重讀一遍），`read` 約 145～175 MiB/s、`write: 0 B/s`（內容 datastore 已有，去重後不用再傳）。`write` 為 0 不代表沒有備份，是去重的結果；速度被限制在哪裡（讀 Ceph、計算雜湊還是網路）**沒有實測**，只是依數字推測不是網路瓶頸。

## 7. 結論

| 項目 | 結果 |
| --- | --- |
| PBS31 `fstab`（`//198.51.100.16/…`） | ✅ 已是資料網，不用改 |
| PVE 的 PBS storage（`server 198.51.100.31`） | ✅ 已是資料網，不用改 |
| 管理／資料網分離 | ✅ 符合設計 |
| 網頁顯示管理網位址 | 只是登入網址，不影響備份路徑 |

## 8. 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| PBS 網頁 Connection Information 顯示管理網位址，擔心資料流走管理網 | 它不代表掛載來源；用 `findmnt`、`storage.cfg`、`ss` 實測（本文第 4～6 節） |
| 備份進行中用 `ss … '( dport = :8007 )'` 在 PBS31 上卻沒有輸出 | 方向選錯：PBS31 是伺服器，8007 是本機埠，要用 `sport = :8007`；用 `dport` 一定是空白；在**節點**上看才用 `dport = :8007` |
| `ss` 顯示 `[::ffff:198.51.100.31]` | 雙堆疊的 IPv4 對映顯示，看中間的 IPv4 位址即可 |
| 資料網網卡（nic1）掛掉 | PBS31 不會自動改走管理網（NAS 與節點的位址都是資料網），備份會直接失敗而不是變慢；排查先看 `nic1` 與 NAS 的區域網路 3 |
| 抓連線時備份已結束 | 備份進行中才有連線；可以先在 PBS31 貼迴圈等連線出現，再去 PVE 啟動小備份：`for i in $(seq 1 120); do out=$(ss -tn \| grep -E ':8007\b' \| grep ESTAB); [ -n "$out" ] && { echo "$out"; break; }; sleep 2; done` |

## 待辦

- [ ] node11、node12 的備份連線（預期同為資料網，沒有逐一抓過）
- [ ] 確認 ProxCenter 的 PBS endpoint 設的是哪個位址（管理網或資料網；先前文件記載 endpoint 與資料網不一致會找不到 datastore）

## 延伸閱讀

- [全叢集關機與 NAS 加裝 10G 網卡](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/pve-cluster-full-shutdown/)
- [ProxCenter／PBS 更新與還原驗證](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/ProxCenter-PBS-Update-and-DR-Validation-SOP/)
- [PVE 掛載 NAS 的 NFS 排錯](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/pve-nfs-mount-nas-troubleshooting/)
