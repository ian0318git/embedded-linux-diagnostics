# Embedded Linux Field Diagnostics

[English](README.md) | [繁體中文](README_zh.md)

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
