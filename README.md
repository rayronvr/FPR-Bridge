<p align="center"><img src="fpr-crest.png" alt="Frostline and Pacific Railroad crest" width="200"></p>

# FPR Bridge

FPR CTC Bridge connects your HO layout's command station to **FPR CTC**, the desktop control program for the Frostline and Pacific Railroad, Rayron VR's HO-scale fantasy-freelance model railroad. It's a standalone Windows program that handles switches, signals, occupancy, track power, and throttles, with no Java or JMRI needed. FPR CTC Bridge is free and will never be for sale.

## Download

Get the latest installer `FPR-CTC-Bridge-Setup-1.1.4.2-win-x64.exe` or the portable `FPR-CTC-Bridge-1.1.4.2-win-x64-portable.exe` from the [Releases page](../../releases/latest).

## What it does

- Connects to 65 command stations and interfaces across Digitrax LocoNet, DCC-EX, Roco/Fleischmann Z21, ESU ECoS, NCE, XpressNet, SPROG, Märklin CAN, and WiThrottle, plus a built-in simulator
- Controls switches and trackside signals with live state
- Reports block occupancy from sensors
- Runs DCC throttles, with per-locomotive and all-stop emergency stops
- Auto-detects Digitrax USB and reconnects if the cable is unplugged and replugged
- Includes a live protocol monitor for troubleshooting

## Requirements

- Windows 10 or 11, 64-bit
- A supported command station or interface
- [FPR CTC 1.1.4.3 or later](https://github.com/rayronvr/FPR-CTC-desktop/releases/latest)

## Install

1. Download `FPR-CTC-Bridge-Setup-1.1.4.2-win-x64.exe` from the release, or `FPR-CTC-Bridge-1.1.4.2-win-x64-portable.exe` to run without installing.
2. Run the installer. It isn't code-signed yet, so if Windows SmartScreen warns about an unknown publisher, choose **More info**, then **Run anyway**.
3. Choose to install for all users or just you, pick a folder, and finish. Start menu and desktop shortcuts are created.
4. Open FPR CTC Bridge, select your command station, set its COM port or network address, and connect.

Uninstall from Windows **Installed apps**. Your settings are kept for a later reinstall.

## Verify your download

SHA-256: `c33054b6165fbed8253816c972b09820e765ee8f1e8c4ce9fdc65838c90ece72`

In a command prompt: `certutil -hashfile FPR-CTC-Bridge-Setup-1.1.4.2-win-x64.exe SHA256`

## Known issues

None reported at this time.

## Roadmap

FPR is still in active development, and parts of it are still being built. This roadmap covers all three FPR programs: [FPR CTC](https://github.com/rayronvr/FPR-CTC-desktop), the [FPR CTC APP](https://github.com/rayronvr/FPR-CTC-APP), and FPR Bridge.

### Up next

- **Signal logic and block detection**, coming as an update to all three programs

### Future

- **Multiple camera detection**
- **IR (infrared) camera detection**

## License

Copyright © 2026 Rayron VR. All rights reserved. This repository hosts release downloads only.

## Follow along

- [Rayron VR on YouTube](https://www.youtube.com/channel/UCuyjaxhnaSWOvl01Wbk1h4g)
- [Support Rayron VR on Ko-fi](https://ko-fi.com/rayronvr)
