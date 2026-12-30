# Embedded Linux Field Diagnostics
Field checklists for embedded Linux bring-up and diagnostics, distilled from 25 years of firmware/BSP work (Foxconn, Cisco projects). Based in Melbourne, Australia.

## Free Sample Chapter — Board Won't Boot and the Log Just Stops
Four-stage localization: 1) BootROM/SPL (no log: power/clock/reset/boot pins) 2) U-Boot (banner then stop: DDR init, image, bootargs) 3) Kernel early boot (Starting kernel then silence: DTS, console, decompression) 4) Kernel late/init (driver probe stuck, rootfs mount, init scripts).
Three classic illusions: wrong console (console= vs stdout-path mismatch), low loglevel (add loglevel=8 earlyprintk), baud-rate switch between U-Boot and kernel.
Driver probe stuck: boot with initcall_debug, check /sys/kernel/debug/devices_deferred.
Checklist: stage? console match? loglevel? baud match? initcall_debug? DTS git diff?

## Paid Pack — Early Access US$5
Ch2 Kernel Panic localization, Ch3 DTS debugging, Ch4 Network layered verification. Early buyers get all expansions free; price rises to US$12 when expanded with real bring-up cases. Gumroad link coming soon.

## Author
Ian Chang — Senior Embedded Linux Engineer / Technical Lead, 25+ years embedded Linux, firmware, BSP, board bring-up.

---

# Embedded Linux 診斷手冊
Embedded Linux bring-up 與診斷的實戰檢查清單，源自 25 年 firmware/BSP 經驗（Foxconn、Cisco 專案）。現居澳洲墨爾本。

## 免費樣章 — 第 1 章：板子開不了機，log 就這樣停住
四段定位：1) BootROM/SPL（完全沒 log：電源／時脈／reset／boot pins）2) U-Boot（出現 banner 後停住：DDR init、image、bootargs）3) Kernel 早期開機（Starting kernel 後一片沉默：DTS、console、解壓縮）4) Kernel 後期／init（driver probe 卡住、rootfs 掛載、init scripts）。
三個經典假象：console 選錯（console= 與 stdout-path 不一致）、loglevel 太低（加上 loglevel=8 earlyprintk）、U-Boot 與 kernel 之間 baud rate 切換不一致。
Driver probe 卡住：以 initcall_debug 開機，檢查 /sys/kernel/debug/devices_deferred。
檢查清單：卡在哪一段？console 一致嗎？loglevel？baud rate 一致嗎？initcall_debug？DTS git diff？

## 付費版 — Early Access US$5
第 2 章 Kernel Panic 定位、第 3 章 DTS 除錯、第 4 章網路分層驗證。早期購買者可免費取得所有後續擴充內容；加入真實 bring-up 案例擴充後，價格將調漲至 US$12。Gumroad 連結即將推出。

## 作者
Ian Chang — 資深 Embedded Linux 工程師／技術主管，25 年以上 Embedded Linux、firmware、BSP 與板子 bring-up 經驗。
