---
layout: default
title: "Windows Server 2025 OEM 授權啟用：COA 金鑰刮糊一碼，加上 slmgr 一直回 0x80041008"
date: 2026-12-01
categories: [Hardware, Dell, Windows Server, Licensing]
permalink: /docs/hardware/dell/windows-server-2025-oem-coa-activation-0x80041008/
last_modified_at: 2026-12-01
---

# Windows Server 2025 OEM 授權啟用：COA 金鑰刮糊一碼，加上 slmgr 一直回 0x80041008

> **一句話**：機殼上的 COA 標籤刮太用力，產品金鑰有一碼看不到；本來想用 `slmgr /ipk` 把 24 個可能的字元逐一試出來，結果每一組（連微軟公開的 KMS 金鑰）都回 `0x80041008 參數無效`。原因不是金鑰，而是 2026 年 11 月累積更新造成的已知 bug；系統更新到修正版後再試，第一輪就找到正確金鑰，成功啟用。

| 項目 | 內容 |
| --- | --- |
| 適合誰看 | 第一次幫 Windows Server 輸入 OEM 金鑰、遇到啟用錯誤的人；COA 標籤字跡模糊的人 |
| 環境 | Dell 實體伺服器、Windows Server 2025 Standard（Build 26100）、另外購買的 OEM 授權（Windows Server 2025 STD 16 Core，COA 貼在機殼上） |
| 日期 | 2026-12-01 |
| 需要的權限 | 伺服器本機 Administrator；`/ato` 需要能連上網際網路 |
| 風險 | 低：`slmgr /ipk` 只在本機安裝金鑰、不會連到微軟；換錯金鑰可以再換回來 |
| 結論 | ✅ 找出看不到的那一碼（第 2 組第 3 碼）<br>✅ 授權通路由 `VOLUME_KMSCLIENT` 改成 `OEM_COA_NSLP`，狀態「已取得授權」（2026-12-01 17:08）<br>✅ 確認 `0x80041008` 是 11 月累積更新的 bug，不是金鑰錯誤<br>✅ 金鑰已另外抄寫存檔（不放在本文） |

## 1. 先認識幾個名詞

| 名詞 | 白話解釋 |
| --- | --- |
| **COA**（Certificate of Authenticity） | 貼在機殼上的微軟授權標籤，上面印著產品金鑰；金鑰的位置有一層刮漆要刮開 |
| **OEM 授權** | 綁定某一台實體機器的授權，標籤上會寫「LABEL NOT TO BE SOLD SEPARATELY」 |
| **產品金鑰** | 25 個字元、分 5 組的序號，例如 `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX` |
| **GVLK**（KMS 用戶端金鑰） | 微軟公開的「通用」金鑰，大量授權版 ISO 裝好時預設就帶這組；它本身不能啟用，要靠公司內部的 KMS 伺服器 |
| **KMS** | 企業內部的啟用伺服器；沒有 KMS 的環境，帶 GVLK 的系統永遠啟用不了 |
| **`slmgr.vbs`** | Windows 內建的授權管理腳本：`/ipk` 裝金鑰、`/ato` 連線啟用、`/dlv` 看詳細狀態 |
| **授權通路（Channel）** | `/dlv` 裡的「描述」欄位，例如 `VOLUME_KMSCLIENT`（KMS 用戶端）、`OEM_COA_NSLP`（貼標籤的 OEM 授權） |
| **檢查碼** | 金鑰內建的驗算機制；隨便亂打的金鑰，`/ipk` 在本機就會判定無效 |

## 2. 全貌

```text
COA 標籤刮糊一碼
   │
   ├─ 拍照、調對比 → 讀出 24/25 碼，第 2 組第 3 碼看不到
   │
   ├─ /dlv 檢查現況 → VOLUME_KMSCLIENT、部分金鑰 MY832（GVLK）、0xC004F056
   │                    → 系統還沒裝 COA 金鑰，一定要換
   │
   ├─ 用迴圈試 24 個字元 → 全部 0x80041008 參數無效 ✗
   │
   ├─ 連公開 GVLK 也 0x80041008 → 問題在系統，不在金鑰
   │     sppsvc 正常、WMI 存放庫一致、sfc 無違規
   │     → 查到：2026 年 11 月累積更新的已知 bug
   │
   ├─ 更新到修正版（Build 26100.33822 → 26100.33828）
   │
   └─ 再跑一次 24 字元迴圈 → 找到正確金鑰 → /ato → 已取得授權 ✅
```

## 3. 步驟

### 3-1 讀出標籤上的金鑰

**做什麼**：先把看得到的字元全部確定下來，只留下真正看不到的位置。

**怎麼做**：

- 不要再刮或用東西擦，灰色殘渣是刮漆，越擦越糊。
- 手機用斜光（手電筒約 15–30 度斜打）、不開閃光燈，多拍幾個角度。
- 把照片裁切、轉灰階、拉高對比，幾張照片互相比對。
- 用金鑰的規則縮小範圍：
  - 金鑰只會用到這 25 個字元：`BCDFGHJKMNPQRTVWXY2346789`（沒有 A、E、I、O、U、L、S、0、1、5）。看起來像 `1` 的，一定是別的字。
  - Windows 8 之後的金鑰，字母 `N` 只會出現一次（**推測**，未找到官方文件；本例實際結果符合）。

**看到的結果**：25 碼裡讀出 24 碼，只剩第 2 組第 3 碼完全看不到。

### 3-2 先看系統目前的授權狀態

**做什麼**：確認系統現在裝的是哪一組金鑰、為什麼沒啟用。

**怎麼做**：

```powershell
slmgr /dlv
```

**看到的結果**：

| 欄位 | 值 | 意思 |
| --- | --- | --- |
| 描述 | `VOLUME_KMSCLIENT channel` | 目前是 KMS 用戶端 |
| 部分產品金鑰 | `MY832` | Windows Server 2025 Standard 的公開 GVLK |
| 授權狀態 | 通知 | 沒有啟用，會一直跳提醒 |
| 通知原因 | `0xC004F056` | 找不到 KMS 伺服器，啟用失敗 |

結論：安裝時用的是大量授權版 ISO，系統帶著 GVLK，**還沒裝過 COA 上的金鑰**，一定要用 `/ipk` 換成 COA 金鑰。

### 3-3 用迴圈試出看不到的那一碼

**做什麼**：只缺一碼時，最多只有 24 種可能，用迴圈交給 `slmgr /ipk` 逐一檢查。因為有檢查碼，通常只有一組會通過。

**怎麼做**：用「系統管理員」身分開 PowerShell（不是 cmd），把 `<第1組>` 等換成自己標籤上讀到的字元：

```powershell
$chars = 'BCDFGHJKMPQRTVWXY2346789'.ToCharArray()
foreach ($c in $chars) {
  $key = "<第1組>-<第2組前2碼>$($c)<第2組後2碼>-<第3組>-<第4組>-<第5組>"
  Write-Host "試 $key"
  $out = cscript //nologo C:\Windows\System32\slmgr.vbs /ipk $key
  Write-Host $out
  if ("$out" -match '成功|successfully') { Write-Host "找到: $key" -ForegroundColor Green; break }
}
Write-Host "跑完"
```

| 片段 | 意思 |
| --- | --- |
| `$chars = '…'.ToCharArray()` | 把可能的字元拆成一個一個；這裡少了 `N`，因為金鑰裡已經有一個 N（見 3-1 的推測） |
| `"…$($c)…"` | 把目前試的字元填進缺的位置 |
| `cscript //nologo slmgr.vbs /ipk` | 用命令列模式執行 slmgr，結果印在畫面上，不會跳出視窗 |
| `-match '成功\|successfully'` | 中文或英文系統的「成功」訊息都抓得到 |
| `break` | 找到就停，不再往下試 |

**應該看到什麼**：

| 回傳 | 意思 | 下一步 |
| --- | --- | --- |
| 綠色「找到: …」 | 金鑰已安裝 | 做 3-5 |
| 每組都 `0xC004F050` | 檢查碼都不對，代表其他字元判讀有誤 | 換掉判讀沒把握的字元再試（例如 `T`↔`7`／`Y`、`W`↔`N`） |
| 每組都 `0x80041008 參數無效` | **不是金鑰的問題** | 做 3-4 |

**看到的結果（第一次）**：24 組全部 `0x80041008`；擴大到 144 組也一樣。

### 3-4 遇到 0x80041008：先確認是不是系統的問題

**做什麼**：用一組「一定正確」的金鑰測試，分辨是金鑰錯，還是系統根本不收任何金鑰。

**怎麼做**：拿微軟公開的 Windows Server 2025 Standard GVLK 來測（就是系統原本帶的那組，重裝不會有任何影響）：

```powershell
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk TVRH6-WHNXV-R9WG3-9XRFY-MY832
```

> GVLK 是微軟官方文件公開的金鑰，不是機密，見延伸閱讀。

**看到的結果**：連這組也回 `0x80041008`。再往下查：

```powershell
# 直接呼叫底層 WMI，結果一樣：HRESULT 0x80041008 InvalidArgument
$s = Get-CimInstance SoftwareLicensingService
Invoke-CimMethod -InputObject $s -MethodName InstallProductKey -Arguments @{ProductKey='TVRH6-WHNXV-R9WG3-9XRFY-MY832'}

Get-Service sppsvc            # Running（授權服務正常）
winmgmt /verifyrepository     # WMI 存放庫一致
sfc /scannow                  # 找不到任何完整性違規
```

系統檔、服務、WMI 都正常，最後查到原因：

- 2026 年 11 月 10 日 Patch Tuesday 的累積更新（Windows Server 2025 為 KB5131080）會讓 `slmgr.vbs /ipk` 和 `/skms-domain` 回 `0x80041008`，影響 Windows 10、11 23H2、Server 2019／2022／2025。已經啟用的機器不受影響。
- 微軟之後發布緊急修正，Windows Server 2025 為 KB5136489。

**怎麼處理**：執行 Windows Update，或到 Microsoft Update Catalog 搜尋 `KB5136489` 手動安裝，然後重新開機。

**看到的結果**：系統版本從 `26100.33822` 變成 `26100.33828`。（推測是修正已套用；當天沒有另外記錄安裝的 KB 編號。）

### 3-5 重跑迴圈並啟用

**做什麼**：bug 修好後，重新跑 3-3 的迴圈，再正式啟用。

**怎麼做**：

1. 先用 3-4 的 GVLK 指令確認回「成功」，代表 bug 已修好。
2. 重新跑 3-3 的 24 字元迴圈。
3. 找到後啟用並檢查：

```powershell
slmgr /ato
slmgr /dlv
```

**看到的結果**：迴圈第一輪就找到正確金鑰（缺的是第 2 組第 3 碼）。`/dlv` 結果：

| 欄位 | 值 |
| --- | --- |
| 名稱 | Windows(R), ServerStandard edition |
| 描述 | `OEM_COA_NSLP channel` |
| 產品金鑰通路 | `OEM:NONSLP` |
| 授權狀態 | **已取得授權** |
| 軟體授權服務版本 | 10.0.26100.33828 |
| 信任時間 | 2026/12/1 下午 05:08:49 |

### 3-6 收尾

- 金鑰抄下來，連同 Service Tag、發票、COA 照片、標籤上的料號一起存進公司的授權管理文件。**標籤已經刮壞，不能再當唯一依據。**
- 這套是 16 Core 授權：確認這台實體機的 CPU 總核心數沒有超過 16。

## 4. 常見問題

| 現象 | 怎麼辦 |
| --- | --- |
| `slmgr /ipk` 回 `0x80041008 參數無效 (SWbemObjectEx)` | 先用公開 GVLK 測（3-4）。GVLK 也失敗就是系統問題：2026 年 11 月累積更新的 bug，裝 KB5136489 後重開機 |
| `slmgr /ipk` 回 `0xC004F050` | 金鑰無效（檢查碼不符），通常是字元讀錯或打錯 |
| `/dlv` 顯示 `VOLUME_KMSCLIENT`、部分金鑰 `MY832`，通知原因 `0xC004F056` | 系統帶的是公開 KMS 金鑰，環境裡又沒有 KMS；用 `/ipk` 換成自己的金鑰 |
| 執行 slmgr 跳出一個一個視窗 | 直接執行 `slmgr` 會用 wscript 跳視窗；在前面加 `cscript //nologo`，結果就會印在主控台 |
| 把範例裡的 `xxxxx` 或 `?` 一起貼進去 | 會被當成格式錯誤；確認 25 碼都是有效字元、5 組之間用半形 `-` |
| 標籤字跡看不清 | 不要再擦；斜光重拍、調對比；仍有兩碼以上看不到時，拿發票找購買的經銷商協助 |
| 網路上的「KMS 啟用工具」 | 不要用：有資安風險，也過不了授權稽核 |

## 5. 延伸閱讀

- [Microsoft：KMS 用戶端啟用金鑰（GVLK）](https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys)
- [Dell：用 slmgr 排查 Windows Server 授權與啟用問題](https://www.dell.com/support/kbdoc/en-us/000257429/window-server-diagnosing-licensing-and-activation-issues-with-the-slmgr-command)
- [ShiftDelete：11 月更新造成 0x80041008（受影響的 KB 清單）](https://shiftdelete.net/en/windows-activation-error)
- [BetaNews：微軟發布緊急修正（Windows Server 2025 為 KB5136489）](https://betanews.com/article/microsoft-releases-emergency-patch-for-windows-activation-errors/)
- [Dell R770 + PERC H965i：安裝 Windows Server 2025 看不到硬碟怎麼辦](../dell-r770-h965i-windows-server-2025-driver/)
