# Embedded Linux Field Diagnostics

[English](README.md) | [繁體中文](README_zh.md)

Open-source Field Guide & Diagnostic Checklists for embedded Linux bring-up and diagnostics, distilled from 25 years embedded Linux/firmware/BSP experience. Based in Melbourne, Australia.

## Free Sample Chapter — Board Won't Boot and the Log Just Stops
Four-stage localization: 1) BootROM/SPL (no log: power/clock/reset/boot pins; DDR init happens at the SPL stage, so a DDR problem often shows up here, before U-Boot proper) 2) U-Boot (banner then stop: image loading, environment, bootargs) 3) Kernel early boot (Starting kernel then silence: DTS, console, decompression) 4) Kernel late/init (driver probe stuck, rootfs mount, init scripts).
Three classic illusions: wrong console (console= vs stdout-path mismatch), low loglevel (add loglevel=8 ignore_loglevel, plus earlycon on arm64 / earlyprintk on ARM32 — earlyprintk needs the corresponding kernel config enabled), and baud-rate mismatch between U-Boot and kernel (that gives garbled output, not silence — clean silence points elsewhere).
Driver probe stuck: boot with initcall_debug + ignore_loglevel, and check /sys/kernel/debug/devices_deferred — it lists deferred probes, which is not by itself proof of a hang (a probe can legitimately wait on a supplier that has not probed yet); it also needs debugfs mounted at /sys/kernel/debug.
Checklist: stage? DDR/SPL? console match? loglevel/ignore_loglevel? earlycon/earlyprintk? garbled or silent (baud)? initcall_debug? devices_deferred (debugfs mounted)? DTS git diff?

## Roadmap
Bring-up cases coming: SPI/I2C timing, QSPI recovery, SerDes link down, and more real board bring-up cases.

## Author
Ian Chang — Senior Embedded Linux Engineer / Technical Lead, 25 years embedded Linux/firmware/BSP experience, including board bring-up.

## Disclaimer
This is a general engineering reference only. It is not a substitute for your hardware documentation, datasheets, or safety procedures — always follow those for your specific board and lab setup.

## Want the complete case studies & offline PDF?
The paid pack covers Ch2 Kernel Panic localization, Ch3 DTS debugging, and Ch4 Network layered verification, with complete case studies and an offline PDF. Early access is US$9, with v1.x updates free; the formal release will be US$24 when expanded with real bring-up cases. Gumroad link coming soon.
