# Play the game pack on Windows

[Pick a game or download Windows Console](README.md#play-the-latest-builds)

Use **the same Windows x64 Console** on both PCs. This is an unsigned playtest build for people you trust. Get the Console ZIP from the download page and extract it to a new folder. Keep `ax-console.pair` beside `ax-console.exe`. To check your copy, compare the SHA-256 from `ax-console.exe --version` with the one on that page.

**Joining a friend?** Console is enough. Skip to [Play with friends](#play-with-friends). The host sends you the game.

**Hosting or playing locally?** Click one game title on the public download page to save its `.axrom`. You can also extract the games ZIP or the full bundle. Keep older builds in a separate folder.

## Play locally

Start `ax-console.exe`, open the cartridge and select **Play locally**. Click inside the game and press **Enter** when ready. For a different setup, open **Match settings** first. No session file or DevKit is needed.

### If a cartridge says "Invalid or unsupported ROM"

An older Console may not read the new format. Verify the Console hash, download the cartridge again from the same release, and open it from that Console. If it still fails, report the game title, build and error. Keep private invites out of the report.

| Game | Local setup | Multiplayer |
| --- | --- | --- |
| Bankshot Bay | Two drivers minimum. Connect a gamepad for each additional local driver. | Choose `map-1-pier-09` with two drivers on separate teams. Set the seed last. Try `1234`, then `4321`. |
| Fantasy Fighter | Choose `training` with one player. Press **Space**, **E**, **Q** for light, medium, heavy. Add **I**, **O**, **P** in Controls to use the alternate layout. | Choose `versus` with two to four players. |
| Kill Circuit | Choose `practice` for a bot duel. | Choose `deathmatch` for two to four players. |
| Redline ZERO (`overdrive.axrom`) | Choose `trial` for a solo lap. | Choose `battle` for two drivers. |
| Resonance | Choose `solo` with one player. | Solo only in this playtest. |
| [XENOHAZARD](#xenohazard) | Choose `campaign` for three stages. Press Z on the list for eight quick runs. | Choose two to four players, each on a separate team. |
| Untitled Frontier RPG | Choose `solo` with one player or `coop` with 2–4 players. | Choose `coop` with 2–4 players and try seed 7. |

### XENOHAZARD

Open `xenohazard.axrom`, choose **campaign** and **Play locally**. Look for **Stages 0/3** and **Outfall**. If you see eight quick runs, tap **Z** on the list. To reproduce the route below, choose **Advanced → Match settings**, set the mode and players, then enter **seed 2** last. Extra local seats need gamepads. **F8** seats connected pads.

**Pick with W/S, change kit on fresh cards with C, deploy with F.** Move with **WASD**, aim with the mouse and fire with **left click** or **Space**. **Q** sprints with your weapon down. **R** reloads. Hold **F** to interact. **Z** calls the drone with fewer than four marines. Friendly fire is live.

**One session, one report.** Allow about 15–30 minutes. If you have five minutes, try Outfall first. All three stages are unlocked.

1. **Outfall** — In Intake on seed 2, plan 1, go north to the first balcony. Aim right across the gap, fire over the rail and step off the red mark. Try the west stairs to the violet valve. It silences perches and opens the shortcut. Follow the gold line to the feeds. Gold first gives health, blue first gives ammo. Blue crosses mark supplies.
2. **Last Light** — Fit the battery, stay within 9 m of the crawler and hold **F** to unload. Notice when you wait or lose track of it.
3. **Burn Through** — Shoot the marked nests, watch your ammo and race the breach clock. You can finish after a missed seal.
4. **Optional** — Tap **Z** on the list for **01 Switchback**, then **F** at its lift for **08 Backhaul**. Compare the bypass in **06 Cold Freight** or the exits in **07 Dead Letter**.

Hold **X** for 0.6 seconds to leave. At a result, **F** continues or retries, **X** returns to the list and **C** starts over. **R** on a stage card or result replaces the layout and clears its checkpoint. Saves last only for this session.

**Before quitting**, tap **X** on each list you played and screenshot the **Field Log**. Tap **X** again to close it. Send one line per stage, even unfinished. Include sector, time, device, seats, any changed seed or plan, one good moment and one problem. Where did aim or the camera let you down? Which route or fight would you replay, and why?

### Resonance

Open `resonance.axrom` and choose **Play locally** with `solo` and seed **0**. Press **Space**, left mouse or gamepad South to start a three-minute set. Move sideways with **Left/Right**, **A/D** or a stick. **Down** soft drops. **Up**, **Q** or gamepad West rotates. **E**, right mouse or gamepad East pauses.

Connect four or more cells of one color and let the sweep clear them on the beat. Use **Space**, left mouse or gamepad South to hard drop in time with the click. A gold flash means you hit the beat and built your streak.

### Untitled Frontier RPG

Open `untitled-frontier-rpg.axrom`. Choose `solo` with one player or `coop` with 2–4 players. Set **Match settings → Seed** to **7** for the documented Frostmere Shelf run. Move with **WASD**, look with the mouse or arrow keys, use skills 1–8 with **Space, E, Q, F, R, C, Z, X**, cycle targets with **T**, interact with **G**, and swap weapon or close a menu with **1**. Press **2** for the controls and icon legend. Local P2–P4 need gamepads. Saves last only within the current session.

### Optional presets

Open **Match settings → Game parameters → Add by name**. Type each name exactly as shown and enter its value separately. These older cartridges do not list the names automatically.

| Mode | Parameter | Try | Supported values |
| --- | --- | --- | --- |
| Fantasy Fighter training | `pair` | `1` for Ethan vs Malik | `0` or `1` (default) |
| Fantasy Fighter training | `dummy` | `3` for low guard, `5` for reply or `6` for mixed guard | Integers from `0` (default) to `6` |
| Kill Circuit practice | `duration_seconds` | `90` for a short round | Whole seconds from `1` to `599`, default `300` |

For the tested presets, choose seed **2** and enter both Fantasy Fighter values together or the single Kill Circuit value.

## Play with friends

**Host.** Open the cartridge and choose the multiplayer mode, players, teams and seed under **Match settings**. Check **Network seats**, especially for three or four players. Select **Play with friends**, pick the network option and choose **Start hosting**. Keep the room open. Use **Copy private invite** and send it privately to trusted players. It includes the host address and expires after 15 minutes. Guests can retain and share the game.

**Guest.** In **My games**, press **Ctrl+V** to paste the complete invitation. Verify the host address before choosing **Connect**. Review **Match details** and your seat, set your name and choose **Play once** or **Save to library and play**. The host supplies the game. Set names and devices locally for each Console session.

**Everyone.** Click in the game and press **Enter** when ready. Press **Esc** to leave. To reconnect, the host selects **Resume your room** and guests select **Rejoin playtest**.

Same-PC and isolated routed tests passed. Separate-household Internet play remains unverified and requires a reachable TCP host. See the [AX connection guide](https://github.com/nethercore-systems/nethercore-ax/blob/3b3a67a54aca0e69666de0fa8ff06122f7ddfa08/docs/peer-input.md#private-playtests).
