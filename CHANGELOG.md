# Changelog

## 0.4.7 (not released yet)
- Driver dates before 1990 are shown as "No date" instead of the year. Intel (chipset, Management Engine, Serial IO and similar packages) deliberately dates some drivers 07/18/1968 so Windows ranks other drivers above them; that date says nothing about the driver's age. Such drivers are no longer flagged as old, and their updates are compared by version only.

## 0.4.6
- BIOS checks for laptops and prebuilt PCs: HP (HP's BIOS catalog), Dell (Dell Command Update catalog, with Dell's driver list) and Lenovo (ThinkPad, ThinkCentre, ThinkStation, ThinkBook).
- Every other PC maker (HP consumer models, Lenovo IdeaPad / Legion / Yoga, Acer, Surface, Samsung, Razer, Huawei and more): the BIOS Windows Update has for that exact PC, found by its firmware ID in the Microsoft Update Catalog.
- BIOS downloads from HP, Dell and Lenovo; PCDoc never starts a BIOS update itself and explains how to install each kind of file.
- Support links for more makers (Biostar, Supermicro, Colorful, Maxsun, NZXT, EVGA, Apple, LG, VAIO, Xiaomi, Panasonic, Getac).

## 0.4.5
- Renamed from PC Audit to PCDoc: `PCDoc.exe`, `Invoke-PCDoc.ps1`, `Documents\PCDoc reports`, `Downloads\PCDoc`. Existing PC Audit folders are moved to the new names on first run, so history, dismissals and downloads carry over.
- MIT license.

## 0.4.4
- "Pending file rename operations" no longer counts as a pending restart when it holds only temp-file cleanups, or when a program re-adds the same entries after every boot. The Windows page lists the files.

## 0.4.3
- "Show issues from: All / 30 days / 7 days / 1 day" hides dated issues older than the chosen window. Current problems always show. Remembered per PC.

## 0.4.2
- Dismiss old findings, event log entries, failed updates, blue screens and failed driver installs. They come back, marked "Happened again", if they recur.
- Crash reports re-logged by Windows Error Reporting are counted once and dated by the dump file.

## 0.4.1
- Gigabyte boards whose support page covers several revisions (for example "rev. 1.0/1.1/1.2") are found again.

## 0.4.0
- Download buttons: Catalog drivers, NVIDIA and AMD installers, board-maker packages and BIOS files, with signature checks and confirmation before installing.
- Change history tab, with attribution to PC Audit, Windows Update or other sources.
- AMD chipset and Adrenalin checks.

## 0.3.0
- The scan runs inside PCAudit.exe with Windows' own PowerShell engine (no separate powershell.exe), which stops antivirus false alarms.

## 0.2.0 and earlier
- Single-window app with progress and the report in the same window; dark report with folded "no issues" sections; Microsoft Update Catalog checks; maker BIOS and driver lookups.
