# Embedded Linux 診斷手冊

[English](README.md) | [繁體中文](README_zh.md)

開源實戰指南與診斷檢查清單（Open-source Field Guide & Diagnostic Checklists），用於 Embedded Linux bring-up 與診斷，源自 25 年 Embedded Linux/firmware/BSP 經驗。現居澳洲墨爾本。

## 免費樣章 — 第 1 章：板子開不了機，log 就這樣停住
四段定位：1) BootROM/SPL（完全沒 log：電源／時脈／reset／boot pins；DDR init 是在 SPL 階段做的，所以 DDR 問題通常在這一段、還沒進 U-Boot 本體前就浮現）2) U-Boot（出現 banner 後停住：image 載入、environment、bootargs）3) Kernel 早期開機（Starting kernel 後一片沉默：DTS、console、解壓縮）4) Kernel 後期／init（driver probe 卡住、rootfs 掛載、init scripts）。
三個經典假象：console 選錯（console= 與 stdout-path 不一致）、loglevel 太低（加上 loglevel=8 ignore_loglevel，以及 arm64 用 earlycon／ARM32 用 earlyprintk — earlyprintk 需要對應的 kernel config 有開啟）、U-Boot 與 kernel 之間 baud rate 不一致（那會造成亂碼輸出，不是沉默 — 乾淨的沉默代表問題在別處）。
Driver probe 卡住：以 initcall_debug + ignore_loglevel 開機，並檢查 /sys/kernel/debug/devices_deferred — 它列的是 deferred probe（延後 probe），本身不代表 hang（probe 合法地等一個還沒 probe 的 supplier 也會列在這裡）；使用它也需要 debugfs 已掛載在 /sys/kernel/debug。
檢查清單：卡在哪一段？DDR/SPL？console 一致嗎？loglevel/ignore_loglevel？earlycon/earlyprintk？亂碼還是沉默（baud）？initcall_debug？devices_deferred（debugfs 掛了嗎）？DTS git diff？

## Roadmap（規劃藍圖）
即將推出的 bring-up 案例：SPI/I2C timing、QSPI recovery、SerDes link down，以及更多真實板子 bring-up 案例。

## 作者
Ian Chang — 資深 Embedded Linux 工程師／技術主管，25 年 Embedded Linux/firmware/BSP 經驗，包含板子 bring-up。

## Disclaimer（免責聲明）
本文件僅為一般工程參考，不能取代你的硬體文件、datasheet 或安全程序 — 請務必依你的板子與實驗室環境遵循那些文件。

## 付費章節 — US$9 early access
第 3 章 DTS deep-dive 已推出；第 2 章 Kernel Panic 定位與第 4 章網路分層驗證即將推出。附完整案例研究與離線 PDF，v1.x 更新免費。

在 Gumroad 以 US$9 取得 early access：[https://ian22.gumroad.com/l/lkoktk](https://ian22.gumroad.com/l/lkoktk)
