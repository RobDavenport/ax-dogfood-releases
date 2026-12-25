# Play the game pack on Windows

[Download the latest verified game pack and matching Windows Console](README.md#play-the-latest-builds)

Everyone needs **the same Console build**. This is an unsigned playtest build for people you trust. Only the host or local player needs the private game pack. The version in the pack filename identifies the export tools. Use the Console linked above for this playtest; `ax-console.exe --version` must print `c7082578b3b7` and SHA-256 `3c35ddb21197424f54e40c75b7f7d989883eb5f566f99bdf7c26dbd87453811b`.

## Play locally

Extract both ZIPs. Start `ax-console.exe`, open one `.axrom` and select **Play locally**. Click inside the game and press **Enter** when ready. For a different setup, open **Match settings** first. These cartridges work without a session file or DevKit.

### If a cartridge says "Invalid or unsupported ROM"

That message means the `.axrom` was opened with an older `ax-console.exe` that cannot read the current cartridge format. Close it, download the matching Console from the [download page](README.md#play-the-latest-builds), extract the whole ZIP into a new folder, keep `ax-console.pair` beside `ax-console.exe`, and open the ROMs from the new pack with that copy. Check `ax-console.exe --version`: it must print `c7082578b3b7` and SHA-256 `3c35ddb21197424f54e40c75b7f7d989883eb5f566f99bdf7c26dbd87453811b`.

| Game | Local setup | Multiplayer |
| --- | --- | --- |
| Bankshot Bay | Two drivers minimum. Connect a gamepad for the second local driver. | Choose `pier-09` with one driver per team. Try seed 9. |
| Fantasy Fighter | Choose `training` with one player. | Choose `versus` with two to four players. |
| Kill Circuit | Choose `practice` for a bot duel. | Choose `deathmatch` for two to four players. |
| Redline ZERO (`overdrive.axrom`) | Choose `trial` for a solo lap. | Choose `battle` for two drivers. |
| Resonance | Choose `solo` with one player. | Duet and versus are not in the R1 prototype yet. |
| [XENOHAZARD](#xenohazard) | Choose `halls` (default) for Switchback or `pressure` for the four-deck campaign. | Choose two to four players, each on a separate team. |
| Untitled Frontier RPG | Choose `solo` with one player or `coop` with 2–4 players. | Choose `coop` with 2–4 players and try seed 7. |

### XENOHAZARD

Open `xenohazard.axrom`. The default mode `halls` starts Switchback; choose `pressure` in Match settings for the four-deck campaign. One to four seats are supported; local P2–P4 need gamepads, so press **F8** to seat connected pads. Try Switchback with seed **2** first.

Move the mouse to turn and aim, **WASD** to strafe, **left click** or **Space** to fire, **Q** to sprint with the weapon down, hold **F** for 0.6 seconds to use a letter or stabilize a casualty, **R** to reload, **C** at the debrief to retry, **R** to roll a new plan, and **Z** to call D01 in a smaller squad. The cursor hides during play; results, Esc and switching away release it. After switching back, click inside the game or press **F8** to resume mouse look; the resume click does not fire. On a controller, use the left and right sticks to move and aim. The `pressure` campaign runs Pressure Door, Black Start, Last One Out and Quarantine Line; unlocks last for the Console session and there is no persistent campaign save yet.

### Resonance

Open `resonance.axrom` and choose **Play locally** with `solo` and seed **0**. Start solo endless with **Space**, **left mouse** or gamepad South. Move and soft drop with **arrows**, **WASD** or either stick; **Space** hard drops; **E**, right mouse or gamepad East pauses. Build a group of 3+ connected same-color pieces and let the rhythmic sweep clear it on the beat. R1 is a single solo stage; duet, versus and high scores are later checks.

### Untitled Frontier RPG

Open `untitled-frontier-rpg.axrom`. Choose `solo` with one player or `coop` with 2–4 players; set **Match settings → Seed** to **7** for the documented Frostmere Shelf run. Move with **WASD**, look with the mouse or arrow keys, use skills 1–8 with **Space, E, Q, F, R, C, Z, X**, cycle targets with **T**, interact with **G**, and swap weapon or close a menu with **1**. Local P2–P4 need gamepads. Cross-launch saving is blocked by the missing public save API; in-session save/load works. Full controls, stations and loop are in the game's `PLAYTEST.md`, linked from the download page.

### Optional presets

Open **Match settings → Game parameters → Add by name**. Type each name exactly as shown and enter its value separately. These older cartridges do not list the names automatically.

| Mode | Parameter | Try | Supported values |
| --- | --- | --- | --- |
| Fantasy Fighter training | `pair` | `1` for Ethan vs Malik | `0` (default) or `1` |
| Fantasy Fighter training | `dummy` | `5` for low guard | Integers from `0` (default) to `5` |
| Kill Circuit practice | `duration_seconds` | `90` for a short round | Whole seconds from `1` to `599`, default `300` |

For the tested presets, choose seed **2** and enter both Fantasy Fighter values together or the single Kill Circuit value.

## Play with friends

**Host.** Open the cartridge and choose the multiplayer mode, players, teams and seed under **Match settings**. Check **Network seats**, especially for three or four players. Select **Play with friends**, pick the network option and choose **Start hosting**. Keep the room open. Use **Copy private invite** and send it privately to trusted players. It includes the host address and expires after 15 minutes. Guests can retain and share the game.

**Guest.** In **My games**, press **Ctrl+V** to paste the complete invitation. Verify the host address before choosing **Connect**. Review **Match details** and your seat, set your name and choose **Play once** or **Save to library and play**. The host supplies the game. Set names and devices locally for each Console session.

**Everyone.** Click in the game and press **Enter** when ready. Press **Esc** to leave. To reconnect, the host selects **Resume your room** and guests select **Rejoin playtest**.

Same-PC and isolated routed tests passed. Separate-household Internet play remains unverified and requires a reachable TCP host. See the [AX connection guide](https://github.com/nethercore-systems/nethercore-ax/blob/3b3a67a54aca0e69666de0fa8ff06122f7ddfa08/docs/peer-input.md#private-playtests).
