# AX Dogfood playtest downloads

## Play the latest builds

[Latest release](https://github.com/RobDavenport/ax-dogfood-releases/releases/latest) · [Build 803cef36bf247486](https://github.com/RobDavenport/ax-dogfood-releases/releases/tag/ax-pack-803cef36bf247486) · **[Download everything — Windows Console + 7 games](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-803cef36bf247486/AX-Playtest-c7082578b3b7-803cef36bf247486.zip)** · [Game pack only](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-803cef36bf247486/AX-Games-c7082578b3b7-803cef36bf247486.zip) · **[Windows Console c7082578b3b7](https://github.com/nethercore-systems/nethercore-ax/releases/download/ax-playtest-c7082578b3b7/Nethercore-AX-Console-c7082578b3b7-windows-x64.zip)** · [Match settings and multiplayer](PLAY.md)

The **Playtest bundle** contains `ax-console.exe`, `ax-console.pair`, `README.md`, `PLAY.md` and all **7 games**, one `.axrom` each. Extract it and run `ax-console.exe`. Older Console builds report **Invalid or unsupported ROM** on some cartridges; run `ax-console.exe --version` to confirm it prints **c7082578b3b7** (SHA-256 `3c35ddb21197424f54e40c75b7f7d989883eb5f566f99bdf7c26dbd87453811b`). Only the host needs the games. Open a cartridge, choose **Play locally**, click in the game and press **Enter**. No session file is needed.

For **Fantasy Fighter** training, try `pair=1` and `dummy=5`. For **Kill Circuit** practice, try `duration_seconds=90`. For **Untitled Frontier RPG**, set **Seed** to `7` for the documented solo or co-op run. Enter each name and value separately under **Match settings → Game parameters → Add by name** where offered.

| Controls | Suggested setup |
| --- | --- |
| Bankshot Bay | Two drivers |
| Fantasy Fighter | Keyboard training |
| Kill Circuit | Solo vs. bot |
| Redline ZERO | Solo lap |
| Resonance | Solo · beat-synced puzzle |
| Untitled Frontier RPG | Solo or 2–4 co-op |
| XENOHAZARD | Switchback · 1–4 players |

**Night Shift** is awaiting a successful full-store export. The intact cartridge exceeds the AX size limit.

The publisher checks every minute while the workstation is awake and signed in. All cartridges passed startup and graphics checks on AX c7082578b3b7 and the linked Windows Console.

Pack SHA-256 `3a12f80244882b9645dd3adbe9f21eaf7a176081c4bcb33bee2cc43cab7ddae0`

## About

This public repository hosts verified playtest downloads only. Game source, design notes and operations remain in private repositories.
