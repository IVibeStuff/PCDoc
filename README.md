# PCDoc

A health check for Windows 10 and 11 PCs, built for troubleshooting. It inventories the hardware and drivers, compares them with the manufacturers' latest BIOS and driver releases and the Microsoft Update Catalog, reads the Windows Update history and the event logs, and shows the result in one report.

The scan only reads. Updates are downloaded and installed only when you click a button and confirm.

## What it does

- **Hardware and drivers**: every device with its driver version, date and provider, with links to the maker's support page. Custom builds are identified from the motherboard.
- **Updates**: latest BIOS and drivers from ASRock, ASUS, Gigabyte and MSI; BIOS from HP, Dell (with Dell's driver list) and Lenovo's own catalogs; for any other PC maker, the BIOS Windows Update has for that exact PC; NVIDIA and AMD graphics drivers; AMD chipset software; newer drivers for the same chip in the Microsoft Update Catalog, including ones published by other makers.
- **Download and install**: downloads go to `Downloads\PCDoc\<PC>\<date>\` and are kept for review. Only the makers' and Microsoft's own download servers are allowed, every file's digital signature is checked, and nothing is installed or opened without asking. Driver installs create a System Restore point first. BIOS files are download-only.
- **Windows Update**: the full update history, with each failure marked as fixed by a later update, superseded, or still unresolved.
- **Event logs and crashes**: driver and hardware errors grouped by source, blue screens, GPU hangs and dump files. Crash reports that Windows re-logs at every boot are counted once.
- **Change history**: what changed since the previous scan of the same PC, and whether PCDoc recommended or installed it.
- **Dismiss and time window**: hide old problems you've dealt with. They come back if they happen again.

## Download

Get `PCDoc.exe` (or `PCDoc-<version>-win.zip`, which adds the README) from [Releases](../../releases) and run it. It asks for administrator rights once.

## Build

**Windows**: run `build-windows.cmd`. It uses the C# compiler that ships with Windows, so nothing needs installing. Output: `dist\PCDoc.exe`.

**Linux** (Mono): `build/build-linux-mono.sh`.


## License

[MIT](LICENSE)
