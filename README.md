# AX Dogfood playtest downloads

## Play the latest builds

**[Windows Console 30a816bef79d](https://github.com/nethercore-systems/nethercore-ax/releases/download/ax-playtest-30a816bef79d/Nethercore-AX-Console-30a816bef79d-windows-x64.zip)** · [How to play with friends](https://github.com/RobDavenport/ax-dogfood-releases/blob/main/PLAY.md#play-with-friends) · [Build 1eb17e66a35586ab](https://github.com/RobDavenport/ax-dogfood-releases/releases/tag/ax-pack-1eb17e66a35586ab)

**Joining a friend?** Download just Console. Extract the ZIP, keep `ax-console.pair` beside `ax-console.exe`, then press **Ctrl+V** in **My games** to paste a private invite from a trusted host. Check the host and game before choosing **Play once**. The host sends the game.

**Hosting or playing locally?** Download Console once and pick a cartridge below. Open the `.axrom` in Console and choose **Play locally** or **Play with friends**. Click in the game and press **Enter** when ready.

| Download one game | Try this first | Controls |
| --- | --- | --- |
| [Bankshot Bay](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/bankshot-bay.axrom) | Solo vs. bots or 2–4 drivers | In Battle, use W/S to choose a setting, A/D to change it and Space to start. Drive with W/S, turn with A/D, aim with the left/right arrows and fire with Space. |
| [Bellpost Run](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/bellpost-run.axrom) | 1–4 player race | WASD to run and steer, Space to join, jump or vote for a rematch. |
| [Cannonade Cup](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/cannonade-cup.axrom) | Two pilots on one or two devices | Space accepts the turn. Left/Right face, Up/Down aim, A/D drive. Press Space to start power and again to fire. C changes gear between rounds. |
| [Fantasy Fighter](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/fantasy-fighter.axrom) | Keyboard training | WASD moves. I, O and P attack. K calls your partner. Press 4 then Z in Training for a CPU match, or 6 for moves. |
| [Kill Circuit](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/kill-circuit.axrom) | Solo vs. bot | WASD to move, mouse to aim, left click to fire. Click or press F8 to resume mouse look. |
| [Night Shift](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/night-shift.axrom) | Solo or 2–4 co-op | WASD to walk, mouse to look, Space to interact, E for the torch, Q to drop the key, F to run, R to whistle. Expect flashing lights and sudden sounds. |
| [Redline ZERO](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/overdrive.axrom) | Playground drift practice · 5 night roads | W to accelerate, A/D to steer, 5 for handbrake, Q for camera, F to recover, R to retry. Press 4 then 2 then F for the Playground hairpin. |
| [Resonance](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/resonance.axrom) | Solo · beat-synced puzzle | Space starts. A/D move, Q/E turn, S lowers and Space drops the pair. F pauses. |
| [Untitled Frontier RPG](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/untitled-frontier-rpg.axrom) | Solo or 2–4 co-op | WASD move, mouse looks, Space/E/Q/F/R/C/Z/X skills, G interacts. |
| [UwU Golf!](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/uwu-golf.axrom) | Solo or team scramble | A/D aim and W/S change club. Tap Left Shift to start, again to set power and a third time on gold. Hold Left Shift with WASD to add spin. |
| [XENOHAZARD](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/xenohazard.axrom) | 3 stages + 18 drills + 8 quick runs · 1 per Console, online 2–4 | Choose campaign and one local player. W/S selects a stage, C changes kit on fresh cards, V previews sector drills, E toggles Brood Alert, F deploys. Mouse aims, WASD moves, left click fires, Q sprints, R reloads. Hold F to use, Z calls D01, hold X to leave. On the list, Z swaps runs and X opens the log. |

[Console + all 11 games](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/AX-Playtest-30a816bef79d-1eb17e66a35586ab.zip) · [All games only](https://github.com/RobDavenport/ax-dogfood-releases/releases/download/ax-pack-1eb17e66a35586ab/AX-Games-30a816bef79d-1eb17e66a35586ab.zip) · [Latest release](https://github.com/RobDavenport/ax-dogfood-releases/releases/latest)

Choose Play locally in Battle for a duel against one bot. For **Fantasy Fighter** training, try `pair=1` and `dummy=5` for the reply drill. For **Kill Circuit** practice, try `duration_seconds=90`. For **Untitled Frontier RPG**, set **Seed** to `7` for the documented solo or co-op run. In **XENOHAZARD**, try `sensitivity=80` for shorter pointer travel. Enter each name and value separately under **Match settings → Game parameters → Add by name** where offered.

Use the same unsigned Windows x64 Console on both PCs. If you see **Invalid or unsupported ROM**, extract a fresh copy. For build **30a816bef79d**, check `ax-console.exe --version` for SHA-256 `1159c60a0c1c876bb8622469bb06f05b80ba7666983458f2e49b51d1f3959d64`.

The cartridges passed startup and graphics checks on AX 30a816bef79d and the linked Console. An Internet invite still needs a reachable host. Keep invites private.

Pack SHA-256 `a11860f489928e5fb1a60912fc8fbfdc83286a5a1e26a2a5e5498fc598865e2c`

## About

This public repository hosts verified playtest downloads only. Game source, design notes and operations remain in private repositories.
