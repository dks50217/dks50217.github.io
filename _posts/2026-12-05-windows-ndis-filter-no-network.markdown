---
layout: post
title: Windows 更新後有線、Wi-Fi 都連不上，元凶是一個 NDIS 過濾驅動
date: 2026-12-05 00:00:00 +0000
description: 網卡正常、TCP/IP 卻找不到網卡，最後是第三方過濾元件卡在中間
img: windows-ndis-filter.jpg
fig-caption: Photo by Stephen Phillips - Hostreviews.co.uk on Unsplash
tags: [Windows,Network,PowerShell]
---

## 症狀

一台 ASUS 筆電（Windows 11 22H2）跑完 Windows 更新，重開機後插網路線就沒網路了，路由器燈是亮的

換 Wi-Fi 也不行，顯示已連線、安全，但實際上沒網路

`ipconfig` 只剩藍牙網路連線，乙太網路和 Wi-Fi 都不見

## 查了什麼

| 檢查 | 結果 |
| --- | --- |
| 裝置管理員 | 兩張網卡都在，沒有驚嘆號 |
| `Get-NetAdapter` | 乙太網路 Up |
| `Get-NetAdapterBinding` | `ms_tcpip` = True |
| `Get-NetIPConfiguration` | ObjectNotFound |
| `netsh` 重設、`netcfg -d`、網路重設 | 都沒用 |

網卡是 Up、TCP/IP 綁定是 True，TCP/IP 卻說沒有這張卡

`netcfg -d` 還回了「失敗。錯誤碼：0x0」，0x0 明明就是成功，看看就好

## 元凶

把網卡上所有綁定列出來：

```powershell
Get-NetAdapterBinding -Name "乙太網路" -AllBindings | ft DisplayName, ComponentID, Enabled
```

其他都是 `ms_` 開頭，只有一個 `net_ndisfilter`（Network LightWeight Filter）不是

它是 NDIS 過濾驅動，剛好夾在網卡驅動和 TCP/IP 中間，兩邊單獨看都正常，所以怎麼查都找不到

```powershell
Disable-NetAdapterBinding -Name "乙太網路","Wi-Fi" -ComponentID net_ndisfilter
Restart-NetAdapter -Name "乙太網路","Wi-Fi"
```

停掉之後兩張網卡馬上回來

其實第一次看綁定時它就在清單裡了，只是當時只盯著 `ms_tcpip`

## 找出是誰裝的

停用只是暫時的，軟體更新可能又把它打開

```powershell
Get-ChildItem C:\Windows\INF\oem*.inf | Select-String "net_ndisfilter" -List | Select Path
Get-Content C:\Windows\INF\oemXX.inf | Select-String "Provider"
```

看到提供者再去解除安裝，常見來源是 VPN、網路加速（像 ASUS GameFirst）、流量監控和防毒

**`ipconfig` 看不到網卡、`Get-NetAdapter` 看得到，先查不是 `ms_` 開頭的綁定，再考慮重設**
{: style="font-size: 1.3em"}
