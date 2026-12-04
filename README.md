<p align="center">
 <img width="800" height="800" alt="WinOptmizer" src="https://github.com/user-attachments/assets/cf1edc7d-303d-48e0-9f95-505ab7b9f237" />
</p>

#  Win-Optimizer — Windows Audit & Optimization
 
A native, single-file Windows tool to see what your PC is really doing and clean it up safely. Audit network flows, processes and applications (native vs third-party), live CPU/RAM per application, temp folders and caches, TLS/SSL (Schannel) configuration and system information — then apply a **reversible** cleanup of useless services, telemetry tasks and outbound flows. **Windows Update is never touched.**

![Rust](https://img.shields.io/badge/Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black)
![Dioxus](https://img.shields.io/badge/Dioxus-0.7-4EAA25?style=for-the-badge&logo=rust&logoColor=black)
![Windows](https://img.shields.io/badge/Windows_10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
---
[![Version](https://img.shields.io/badge/Version-v0.0.17-blue?style=for-the-badge&logo=github)](https://github.com/iwebbo/Win-Optimizer/releases/tag/v0.0.17)
[![Reference](https://img.shields.io/badge/Reference-aecoding.local-ff8800?style=for-the-badge)](https://iwebbo.github.io/products/win-optimizer.html)
---

## Features

| Page | What it does |
|---|---|
| **System** | Windows edition / version / build, hardware (manufacturer, model, BIOS, CPU, cores/threads), RAM and page file, disks with free space and usage. |
| **CPU / RAM live** | Real-time CPU and RAM per application (grouped by product, not by raw process), average and peak, private RAM, IO. Adjustable refresh rate, pause, CSV export. |
| **Network flows** | Real throughput (in/out) per adapter, processes with active connections (TCP/UDP, destinations), listening ports exposed on the network. |
| **Processes** | All processes with owning application, origin (native / Microsoft non-OS / third-party), path, CPU, private/working-set RAM and IO; sortable, filterable, exportable. |
| **Applications** | Installed apps (Win32 + Appx), services, scheduled tasks outside `\Microsoft\Windows`, startup items — each classified native or third-party. |
| **Temp folders** | Scan user/system temp, WER, shader and thumbnail caches, optional browser caches; large files; clean files older than N days (default 7). Locked files are skipped. |
| **Cleanup** | Dry-run plan, then apply: unneeded services, telemetry tasks, registry privacy policies, third-party auto-start services (manual selection), outbound firewall block for third-party executables. Journalled and fully **undoable**. |
| **TLS / SSL** | Read-only Schannel audit: protocols (SSL → TLS 1.3, OS defaults by build), .NET / WinHTTP / WinINet layers, cipher-suite policy and its source (local / MDM / domain GPO), key sizes, Schannel overrides, effective cipher suites graded, suggested fixes (PowerShell commands or strict/compat lists). Nothing is applied. |
| **Themes** | Built-in themes + your own JSON themes, language (FR / EN), refresh rate. |
 
Live, Network, Processes, Applications, Temp and TLS pages export to CSV (`;` separator); most tables can also be filtered.
 
## Safety guarantees
 
- **Windows Update is protected twice**: excluded from the catalogue *and* re-checked at apply time (`wuauserv`, `UsoSvc`, `BITS`, `DoSvc`, `WaaSMedicSvc`, `CryptSvc`, `TrustedInstaller`…). The firewall never blocks native binaries or Windows Update processes.
- **Plan first**: nothing changes until you review the proposal and confirm.
- **Reversible**: a restore point is attempted and every change is written to an undo journal (`undo\undo_*.json`); one click rolls back the last cleanup.
- **Temp cleanup guard-rails**: `SoftwareDistribution`, Delivery Optimization, Prefetch, WinSxS and `Windows.old` are read-only targets and can never be deleted by the tool.
- **TLS audit is read-only** and only *suggests* changes.
 
## Install & run

Download `winopt-<version>.exe` from the [releases / packages](exe/) and check it against `SHA256SUMS`. No installer, no dependency besides WebView2.
 
- **Requirements**: Windows 10 / 11 with the Microsoft Edge WebView2 runtime (preinstalled on Windows 11).
- **Administrator rights** are needed to apply the cleanup and to see every process. Without them the app starts in limited mode — use the **Restart as administrator** button in the banner.
 
## Languages & themes
 
- **UI language**: French (default) and English, switchable in *Themes*; the choice is saved.
- **Themes** are JSON files `{ "name": "...", "tokens": { "--bg": "#101010", ... } }`. Drop them in `<folder of winopt.exe>\themes` or in the folder set by `WINOPT_THEMES_DIR`, then press *Reload*. See `themes/example-vert.json`. Scrollbars and native controls follow the theme (light/dark detected from `--bg`).
 
## Data
 
`%LOCALAPPDATA%\WinOpt`:
 
| Path | Content |
|---|---|
| `settings.json` | theme, language, refresh interval, temp age |
| `exports\*.csv` | CSV exports (`;` separator, UTF-8 BOM, Excel-friendly) |
| `undo\undo_*.json` | cleanup journals used for rollback |

---
### Demo
> **Screenshot** : 

[![Demo Badge](https://img.shields.io/badge/Demo-blue?style=for-the-badge&logo=github)](doc/screenshot/doc.md)
