---
layout: default
title: "PVE 掛載 NAS 的 NFS：access denied 與 mkdir File exists 兩個錯誤怎麼排除？"
date: 2026-12-09
categories: [PVE, NFS, NAS, Troubleshooting]
permalink: /docs/pve/pve-nfs-mount-nas-troubleshooting/
last_modified_at: 2026-12-09
---

# PVE 掛載 NAS 的 NFS：access denied 與 mkdir File exists 兩個錯誤怎麼排除？

> **一句話**：從 PVE 新增 NAS（Synology）的 NFS 儲存時連續碰到兩個錯誤：第一個是 NAS 的 NFS 規則填成了**管理網**的 IP，而節點連的是**儲存網**，被 `access denied by server` 拒絕；第二個是 PVE 移除舊儲存時**沒有卸載舊掛載**，同名重新新增就 `mkdir … File exists`；兩個都排除後，三台節點都以儲存網掛上。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 在 PVE 新增 NFS 儲存失敗的人；從 2.5G 的線路改成 NAS 的 10G 線路，要重新掛載的人 |
| 環境 | PVE 9.2 三節點（node10／11／12，每台兩張網卡：管理／服務網與叢集／儲存網）；NAS 為 Synology DS723+（Tokyo16），10G 網卡接儲存網；DSM 的 NFS 最高協定 4.1（使用者確認），PVE 以 `vers=4.1` 掛載 |
| 日期 | 2026-12-09 |
| 結論 | ✅ DSM 的 NFS 權限規則改為三台節點的**儲存網 IP** ✅ 清掉三台舊掛載後重新新增成功，`active`，三台都以儲存網掛載 ⚠️ 預定用途是 **VM 磁碟**，目前 `非同步` 設成「是」**不適合**，建議另建專用資料夾並設「否」（第 7 節）⏳ 寫入測試、要放哪些 VM、PBS 儲存方式（iSCSI 或 CIFS）尚未確認 |

> 文中 IP 都是文件示範位址：服務／管理網 192.0.2.0/24、叢集／儲存網 198.51.100.0/24；最後一個數字和真實環境對得上（NAS 是 .16、節點是 .10／.11／.12），網段不是真的。

## 1. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| **NFS** | 網路檔案系統：NAS 把一個資料夾「匯出」，別的主機掛載後像本機資料夾一樣用 |
| **Export（匯出路徑）** | NAS 上被分享的資料夾，例如 `/volume1/PVE_NFS` |
| **NFS 權限規則（DSM）** | 每個共用資料夾各自設定「哪些來源 IP 可以掛載、權限多大」；**來源 IP 不在規則裡就會被拒絕** |
| **來源 IP** | NAS 看到的「是誰在連我」；節點有兩張網卡時，**走哪條路連過去，來源就是那張網卡的 IP** |
| **Squash** | NAS 把用戶端的 root 映射成別的使用者；PVE 以 root 寫入，要選「不調整」（等同 `no_root_squash`） |
| **掛載點** | 節點上 NFS 掛上來的資料夾，PVE 固定放在 `/mnt/pve/<儲存 ID>` |
| **儲存 ID** | 在 PVE 裡幫這個儲存取的名字，掛載點的名稱就是它 |
| **管理／服務網與叢集／儲存網** | 本環境兩個獨立網段，分別接在兩台不同的交換器（見[內網橫向感染評估](https://kbwangtw.github.io/IT-Knowledge-Base/docs/network/internal-network-lateral-movement-assessment/)） |

## 2. 全貌

```text
節點 node10／11／12（各兩張網卡）
   │  管理／服務網 192.0.2.x    ← 舊規則填的是這個（走 2.5G）
   │  叢集／儲存網 198.51.100.x ← 這次要走的路（NAS 的 10G 網卡在這個網段）
   ▼
NAS Tokyo16：198.51.100.16（儲存網）、192.0.2.16（服務網）
   NFS 權限規則：只有「規則裡列出的來源 IP」才能掛載 /volume1/PVE_NFS

PVE 新增儲存時，每台節點都會各自掛載，所以三台的來源 IP 都要在規則裡。
```

## 3. 步驟一：在 DSM 設 NFS 權限

**做什麼**：讓 NAS 允許三台節點用**儲存網的 IP** 掛載。

**怎麼做**：DSM 控制台 → **共用資料夾** → 選 `PVE_NFS` → **編輯** → **NFS 權限** 頁籤 → 新增或編輯規則，**每台節點一條**：

| 欄位 | 這次的設定 |
| --- | --- |
| 用戶端 | `198.51.100.10`、`198.51.100.11`、`198.51.100.12`（三台節點在儲存網的 IP，各一條） |
| 存取權限 | 可讀寫 |
| Squash | **不調整** |
| 非同步 | 是 |
| 非特殊權限之連線 | 拒絕 |
| 交互掛載 | 拒絕 |

**應該看到**：規則清單有三條，用戶端都是儲存網的 IP。

| 選項 | 說明 |
| --- | --- |
| 三台各一條 IP（本次採用） | 只有這三台能以 root 身分存取，最小權限 |
| 整個儲存網網段 | 方便，但 PBS31、ProxCenter 的資料網卡也在這個網段，會一起被允許 |

「非同步：是」的代價是 NAS 突然斷電、當機時，已回報寫好、但還沒真的寫進硬碟的資料可能遺失。這個設定適合 ISO、範本這類不怕遺失的檔案；**預定用途是 VM 磁碟，就不建議**（見第 7 節）。DSM 的 NFS 服務已啟用，最高協定是 4.1（使用者確認），和 PVE 掛載的 `vers=4.1` 一致。

## 4. 步驟二：在 PVE 新增 NFS 儲存

**怎麼做**：PVE 網頁 → **資料中心 → 儲存 → 新增 → NFS**：

| 欄位 | 值 |
| --- | --- |
| ID | 儲存 ID，例如 `Tokyo16_NFS` |
| 伺服器 | NAS 在**儲存網**的 IP（`198.51.100.16`） |
| Export | 建議用下拉選單選 `/volume1/PVE_NFS`，比手打穩 |
| 內容 | 依用途勾選（本案尚未確認，見待辦） |

## 5. 步驟三：驗收（唯讀）

```bash
pvesm status | grep -i nfs
for n in node10 node11 node12; do echo "== $n"; ssh root@$n 'findmnt -t nfs,nfs4'; done
```

| 片段 | 意思 |
| --- | --- |
| `pvesm status \| grep -i nfs` | PVE 認得這個儲存、是否 `active`、容量 |
| `findmnt -t nfs,nfs4` | 這台節點實際掛了哪些 NFS：來源、掛載點、協定與選項，`clientaddr` 就是 NAS 看到的來源 IP |

**看到的結果**（2026-12-09）：

| 檢查 | 結果 |
| --- | --- |
| `pvesm status` | `Tokyo16_NFS`、`nfs`、**active**；總容量 2,802,450,432 KiB（約 2.61 TiB）、已用 974,903,040 KiB（約 930 GiB）、可用 1,827,547,392 KiB（約 1.70 TiB）、34.79% |
| 三台的掛載 | 來源都是 `198.51.100.16:/volume1/PVE_NFS`，掛在 `/mnt/pve/Tokyo16_NFS`，`nfs4`、`vers=4.1`、`rsize`／`wsize` 131072、`hard`、`timeo=600` |
| `clientaddr` | node10 是 `198.51.100.10`、node11 是 `.11`、node12 是 `.12` |
| 舊的服務網掛載 | 一個都沒有 |

## 6. 踩到的兩個錯誤

### 6-1 `access denied by server while mounting`

```text
create storage failed: mount error: mount.nfs: access denied by server while mounting 198.51.100.16:/volume1/PVE_NFS (500)
```

| 項目 | 說明 |
| --- | --- |
| 意思 | NAS **有回應**，但拒絕這台節點掛載。有回應就代表不是網路或防火牆不通（那種情況通常是逾時），而是 NFS 權限規則 |
| 原因 | DSM 的 NFS 規則原本填的是**服務網（192.0.2.x）**的 IP；這次節點連的是儲存網的 IP，NAS 看到的來源是**儲存網（198.51.100.x）**，不在規則裡 |
| 解法 | 第 3 節：把規則改成三台節點在儲存網的 IP |

### 6-2 `mkdir … File exists`

```text
create storage failed: mkdir /mnt/pve/Tokyo16_NFS: File exists at /usr/share/perl5/PVE/Storage/Plugin.pm line 2943. (500)
```

| 項目 | 說明 |
| --- | --- |
| 背景 | 之前用同一個 ID `Tokyo16_NFS` 走 2.5G 的服務網掛過；改走 10G 後，在 PVE 把舊儲存移除，再用同名重新新增 |
| 原因 | **PVE 移除儲存設定時，不會卸載已掛的 NFS，也不會刪掉掛載點**。舊掛載還留在三台節點上；NAS 規則改掉後，舊來源不再被允許，掛載變成「掛著但不能用」，PVE 要建立同名掛載點時就失敗 |

**診斷**（唯讀，在新增失敗的那台節點）：

```bash
ls -ld /mnt/pve/Tokyo16_NFS
stat /mnt/pve/Tokyo16_NFS
findmnt /mnt/pve/Tokyo16_NFS
mount | grep -i tokyo16
grep -n -i -A6 tokyo16 /etc/pve/storage.cfg
grep -rn "Tokyo16_NFS" /etc/pve/ 2>/dev/null | head
```

| 片段 | 意思 |
| --- | --- |
| `ls -ld`、`stat` | 路徑本身是什麼；失效的掛載會回報 `Permission denied`（或 `Stale file handle`） |
| `findmnt`、`mount \| grep` | 有沒有舊的 NFS 還掛著，來源 IP 是哪個 |
| `grep … storage.cfg` | 設定檔裡還有沒有舊儲存；**注意**：用 `-i tokyo16` 搜會同時命中 PBS 的儲存設定（那個 datastore 剛好也叫 Tokyo16），那和 NFS 無關，不要動它 |
| `grep -rn "Tokyo16_NFS" /etc/pve/` | **有沒有 VM、CT 設定或備份排程還在引用這個儲存 ID**；有的話先處理，不要直接清 |

**看到的結果**：

| 檢查 | 結果 |
| --- | --- |
| `ls`、`stat` | `Permission denied` |
| `findmnt`、`mount` | 舊掛載還在：來源 `192.0.2.16:/volume1/PVE_NFS`（`nfs4`、`vers=4.1`），`clientaddr` 是各節點的服務網 IP |
| `/etc/pve` 裡的引用 | 沒有輸出（沒有 VM、備份在用） |
| node11、node12 | **有同樣的舊掛載**，一樣 `Permission denied` |

**清理**（**三台節點都要做**；卸載不會動 NAS 上的資料）：

```bash
umount /mnt/pve/Tokyo16_NFS
findmnt /mnt/pve/Tokyo16_NFS || echo "已卸載"
ls -ld /mnt/pve/Tokyo16_NFS
ls -A /mnt/pve/Tokyo16_NFS
rmdir /mnt/pve/Tokyo16_NFS
```

| 片段 | 意思 |
| --- | --- |
| `umount` | 卸載舊掛載；回報 `target is busy` 時依序改用 `umount -f`（強制）、再不行用 `umount -l`（lazy） |
| `ls -ld`、`ls -A` | 確認它是空的普通目錄（本案是 12/03 14:24 建立的空目錄） |
| `rmdir` | **只刪空目錄**；裡面有東西或還掛著會直接失敗，所以安全 |

> ⚠️ **不要對這個路徑用 `rm -rf`**。只要它還掛著 NAS，`rm -rf` 會真的刪掉 NAS 上的資料（Squash 不調整，root 有完整權限）。只用 `umount` 加 `rmdir`。

**清完後確認三台**：

```bash
for n in node10 node11 node12; do echo "== $n"; ssh root@$n 'findmnt /mnt/pve/Tokyo16_NFS || echo "沒有掛載"; ls -ld /mnt/pve/Tokyo16_NFS 2>&1'; done
```

**應該看到**：三台都是「沒有掛載」，`ls` 回報 `No such file or directory`。之後回到第 4 節重新新增。**只要有一台還有舊殘留**，新增成功後那一台會再報同樣的 `File exists`。

## 7. 要注意的風險

使用者確認這個 NFS 預定放 **VM 磁碟**，這是三種用途裡要求最高的，以下依此整理（**目前只有 `PVE_NFS` 這一個資料夾，且非同步為「是」，尚未放任何 VM**）。

### 7-1 先修正：`非同步` 不適合 VM 磁碟

| 設定 | 對 VM 磁碟的影響 |
| --- | --- |
| 非同步 = 是（目前） | NAS **先回報「寫好了」再真的寫進硬碟**。NAS 當機、核心卡住、電源異常時，VM 以為已存檔的資料可能遺失，資料庫與檔案系統有損毀風險；UPS 只防斷電，擋不住當機 |
| 非同步 = 否 | 較安全，寫入變慢（硬碟尤其明顯） |

**建議（尚未執行）**：VM 磁碟用**另一個專用的共用資料夾**，NFS 規則一樣設三台儲存網 IP、Squash 不調整，但**非同步設「否」**，PVE 另新增一個儲存 ID、內容勾「磁碟映像檔」；現在的 `PVE_NFS` 留給 ISO、範本。

### 7-2 放 VM 磁碟要想清楚的事

| 項目 | 說明 |
| --- | --- |
| **單點故障** | Ceph 是三副本，一台節點壞了不影響資料；放在 NAS 的 VM，**NAS 一停（DSM 更新、當機）所有 VM 一起卡住**。HA 只能處理節點故障，救不了 NAS |
| **VM 磁碟和備份在同一台 NAS** | PBS 的 datastore 也在 Tokyo16。VM 磁碟和備份放在**同一台設備**，NAS 壞掉兩者一起沒了，等於沒有獨立備份；是否要有第二份（例如另一台 NAS）需要評估 |
| **和 PBS 共用空間（推測）** | 容量顯示的是整個磁碟區，不是這個資料夾。KB 先前的 PBS 紀錄（透過 CIFS 掛載，總量 2.7T、已用約 33～34%）和這個 NFS 的使用率（34.79%）相近，**推測在同一個磁碟區，沒有在 DSM 確認**；放大量 VM 磁碟會和備份搶空間 |
| **效能** | NAS 是硬碟，隨機讀寫和 Ceph（SSD）差很多；節點在這條線上的網卡依 KB 是 Realtek、推測 2.5G（沒有實測），所以單一節點上限仍是 2.5G |
| **和 Ceph、Corosync 共用叢集網** | 這個 NFS 走叢集／儲存網（198.51.100.x），也是 Ceph 的 `cluster_network` 和 Corosync link 0 所在的網段（Corosync 另有備援 link，見[第二條 link](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/corosync-second-link/)）。VM 磁碟的讀寫會和 Ceph 複寫搶頻寬（推測，沒有實測） |
| **尖峰時段** | KB 記載 Tokyo16 每晚約 21:00～00:30 有備份、Verify、GC，溫度也偏高；VM 磁碟的 I/O 會在這段時間和它們搶 |
| **`hard` 掛載** | 掛載選項是 `hard`：NAS 離線時，VM 的 I/O 會**卡住等待而不是出錯**，VM 看起來凍結。這是對的選擇（避免破壞資料），但要知道會發生；NAS 維護或當機時，這個儲存在每台節點也會變 `unknown`，PVE 網頁與部分操作可能變慢（推測，未實測） |
| **全叢集關機流程** | 關機腳本要確認 NAS 上的 VM 已先停，再關 NAS（見[叢集關機與開機](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/pve-cluster-full-shutdown/)） |

### 7-3 如果決定放，設定與試法

| 項目 | 建議 |
| --- | --- |
| 磁碟格式 | `raw`：效能較好、沒有快照；`qcow2`：支援快照與連結複製，開銷較大。**要不要快照**決定選哪個 |
| 先用小 VM 試 | 先放一台不重要的 VM，觀察效能與 `ceph -s`（NFS 和 Ceph 複寫共用叢集網），再決定要不要搬重要的 |
| 備份 | 照常用 PBS；第二份放哪裡另外決定 |

## 8. 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| `access denied by server while mounting` | NAS 有回應但拒絕：檢查 DSM 的 NFS 權限規則有沒有**這台節點在這條線上的來源 IP**；有兩個網段時，規則要填**實際走的那個網段**的 IP（第 6-1 節） |
| 逾時、`Connection refused` | 不是規則問題（規則錯誤是 `access denied`）；檢查 NAS 的 NFS 服務、DSM 防火牆（NFS 要放行 TCP／UDP 2049、111 等）、網路 |
| `mkdir … File exists` | 舊掛載或同名路徑殘留；`umount` 加 `rmdir`，**三台都要做**（第 6-2 節） |
| 移除儲存後，掛載還在 | PVE 移除設定不會卸載，要自己 `umount`；同名重新新增前務必先清 |
| 舊掛載 `ls`、`stat` 都是 `Permission denied` | 來源已不在 NAS 規則裡，掛載失效；卸載即可 |
| `umount` 回報 `target is busy` | 先用 `lsof` 或 `fuser` 看誰在用；仍要卸載時依序 `umount -f`、`umount -l` |
| 用 `grep -i tokyo16` 在 `storage.cfg` 找到 `datastore Tokyo16` | 那是 PBS 的儲存設定，和 NFS 無關 |
| 不確定節點連 NAS 時的來源 IP | 在節點執行 `ip route get <NAS 儲存網 IP>`，`src` 後面就是 NAS 看到的來源（診斷用指令，本案沒有留下輸出） |
| 不確定 NAS 匯出了什麼 | `showmount -e <NAS IP>`、`pvesm scan nfs <NAS IP>`（診斷用指令，本案沒有留下輸出） |
| NFS 規則的「非同步」要選是還是否？ | ISO、範本可以選「是」；**VM 磁碟建議選「否」**，否則 NAS 當機時已回報寫好的資料可能遺失（第 7-1 節） |
| NAS 離線時 VM 凍結、沒有報錯 | 掛載是 `hard`，I/O 會一直等待 NAS 回來而不是出錯，這是為了避免損毀資料；先恢復 NAS，不要強制重開 VM（第 7-2 節） |

## 9. 待辦

- [x] 確認用途：**VM 磁碟**（使用者回答，2026-12-09）
- [x] 確認 DSM 的 NFS 協定：最高 4.1（使用者回答，2026-12-09）
- [ ] 要放哪些 VM、為什麼放 NFS 而不是 Ceph（容量？減輕 Ceph？）；決定值不值得，以及先放哪一台試
- [ ] 為 VM 磁碟另建專用共用資料夾、NFS 規則設「非同步：否」，PVE 新增對應儲存 ID，內容勾「磁碟映像檔」（第 7-1 節，尚未執行）
- [ ] 寫入測試：`touch /mnt/pve/Tokyo16_NFS/.write-test` 後，擁有者應是 `root`（確認 Squash 不調整生效），再刪掉測試檔
- [ ] 確認 PBS 的儲存方式：使用者回報「PBS 有另一個資料夾透過 iSCSI 銜接」，KB 先前記載是 CIFS 掛載（`ProxCenter-PBS-Update-and-DR-Validation-SOP.md`）。是**取代**還是**另外一個**？何時換的？若已換，要更正那篇
- [ ] 確認 NFS 的磁碟區與 PBS 的資料夾（CIFS 或 iSCSI LUN）是否共用空間：DSM 看共用資料夾所在磁碟區；iSCSI 在 SAN Manager 看 LUN 的位置與類型（一般檔案型 LUN 佔磁碟區空間，區塊型從儲存集區配置；選單名稱以 DSM 版本為準）
- [ ] 評估 VM 磁碟與 PBS 備份在同一台 NAS 的風險，決定第二份放哪裡
- [ ] 大量讀寫前先小量測試並觀察 `ceph -s` 有沒有慢操作，評估頻寬上限（PVE 有 `bwlimit` 選項，**未在本環境驗證**）


## 10. 延伸閱讀

- [Proxmox VE：Storage: NFS](https://pve.proxmox.com/wiki/Storage:_NFS)
- [Proxmox VE：Storage（pvesm）](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [整個 PVE 叢集安全關機與開機：一鍵腳本（含 HA、Ceph）](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/pve-cluster-full-shutdown/)：Tokyo16 加裝 10G 網卡與儲存網的流量路徑（第 8 節）
- [Corosync 加第二條 link（備援）](https://kbwangtw.github.io/IT-Knowledge-Base/docs/pve/corosync-second-link/)
