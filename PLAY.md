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
| Bankshot Bay | Choose `battle` and **Play locally** for a duel against one bot. Use **W/S** to select Bots, Map or Seed, **A/D** to change it and **Space** to start. | Use **Change players on this PC** and connect a gamepad for each extra driver. Two or more humans can turn bots off or fill up to four tanks. Try Pier 09 with seeds `1234` and `4321`. |
| Cannonade Cup | Choose **1 player on this PC** for hotseat. Press **F** for solo and **E** to change rivals. Press **Space** to take a turn, aim with the arrows, then press **Space** to charge and again to fire. **C** opens gear before a round. | Press **R** at setup for 2v2 hotseat. For separate controls, choose **2 players** for a duel or **4 players** for 2v2 with Console teams. In teams, **W/S** switches the range marker. Friendly fire is on. |
| Fantasy Fighter | Click **Training** or **Versus CPU**. Pick a team slot and a portrait, then click **Start Training** or **Start Match**. Press **Enter** in a fight to change teams or return to the title. | Before launch, select **Change players on this PC** and connect a pad for each extra player. Choose **Local Versus** in the game. |
| [Kill Circuit](#kill-circuit) | Choose `loadout` for Eight Guns against one Rookie on Skyfall. In `practice` on Skyfall, tap **W** for Loadout, **D** for Eight Guns and **F** to start. On a pad use **Up**, **Right**, **North**. | Choose `deathmatch` for two to four players. |
| Night Shift | Close the shop and get out the back. **WASD** moves, the mouse looks around, **Space** interacts and **E** switches the torch. Expect flashing lights and sudden sounds. | Choose two to four players on this PC to work together. |
| Redline ZERO (`overdrive.axrom`) | Choose `trial` for a solo run. For Toki Skyway, tap **Z** once from the Kiri grid. Hold **W** through the countdown. The clock starts on GO. Choose `playground` for drift practice. | Choose `battle` for two drivers. |
| Resonance · PULSE | Start solo. From Starfall, tap **Down**, then **Left** three times and **Space** for Dawn Mix. Move with **A/D**, turn with **Q/E** and drop with **Space**. | Connect a gamepad and select **Change players on this PC → 2 players → Play locally** for **Duet**. In **V12** P1 can tap **Q** or **West** for **Versus**. Ready up with **Space** and gamepad **South**. |
| [XENOHAZARD](#xenohazard) | Choose `campaign` with one local player. Press **V** on a stage card for sector drills and **E** for Brood Alert. Press **Z** for eight quick runs. | One human per Console; online squads of two to four use separate Consoles. |
| Untitled Frontier RPG | Choose `solo` and set **Seed** to **7**. Try Bran with Guard Wraps on Frostmere Shelf, Short. | Choose **Play with friends** for `coop` with two to four players, one per Console. |
| [UwU Golf!](#uwu-golf) | Start all six holes at Calico Cove. To jump to **Ball Haul** (4–6), have P1 press **W + S** before anyone swings, release both keys and tap **Left Shift**. | For a scramble, select two players on this PC. One uses the keyboard and one uses the mouse. Vote on the next shot and confirm with Swing between holes. |

### Kill Circuit

Ordinary matches start with the Rivet Gun alone. In **Eight Guns**, select weapons with **1–8** or cycle through them. Press **Q** or gamepad **West** to return to the last loaded gun. Fire with **left click / RT** and use alternate fire with **right click / LT**.

**Shunt** · Press **8** or tap **D-pad left** once from the Rivet Gun. Aim level down the bridge and tap **right click / LT** to launch a lime orb. Tap again to warp with your speed and facing intact. A blocked or occupied landing prevents the warp. Alternatively, shoot your moving ring with **left click / RT** to detonate it. The blast can hurt you too. Defending pilots can strafe away, take cover or guard the landing.

**Jet Mill** · Press **7** or tap **D-pad left** twice from the Rivet Gun. Lead a crossing pilot with your shots. Hold alternate fire to accelerate away from your aim while shooting. Aim down to climb, release, draw **2** for Deadbolt and hold alternate fire again to stop in midair. Release to coast.

**Backpressure** · Select **3** for Warhead. Fire a rocket at your feet to jump at a cost of up to 22 hull. In flight, draw **2** for Deadbolt and hold alternate fire to hang in place. Aim, fire, then release to resume your flight. Warhead’s alternate fire pushes opponents away.

Hold alternate fire with **6** for Welder to hook a surface and swing. Tap alternate fire with **1** for Rivet Gun melee, **4** for a Scrapnel rush or **5** to drop a Frag Drum mine and skid.

For **Low Sun**, choose **Dispatch** if listed. Otherwise use `practice` with `duration_seconds=90`, move Arena one step right from Skyfall and choose five Easy bots. Press **F** to start.

### Redline ZERO

Open `overdrive.axrom`, choose **Play locally** with one player and pick **Time Trial**, **Rival Race** or **Playground** with **A / D**. Press **W** to accelerate, **S** to brake, **A / D** to steer, **5** for the handbrake, **Q** for camera, **F** to recover and **R** to retry. Choose a course with **C / Z**, a car with **T** and the S24 nose setting with **G**; hold **1** to look back. Choose `battle` for two local drivers.

For the Playground hairpin, press **4**, then **2**, then **F**. Hold **W** and turn right with **D** before the red stripe. Near the stripe, tap **5** and release **5** and **D** together while keeping **W** down. A little **D** tightens the slide, easing off **W** reduces the angle, and a short **A** catches the exit. Carry on past the green stripe for **SETTLED EXIT**. After a clean pass, let go and press **F** to repeat, **C** to toggle the last clean line, or **Z** to compare the last two runs. Press **2** for the sweeper or **4** to return to the grid.

### XENOHAZARD

Open `xenohazard.axrom` and choose **campaign** with **one local player**. For the same opening, select **Advanced → Match settings** and enter **seed 2** last. Choose **Play locally**. Select Outfall and leave **Brood Alert** off for the first run. If you see eight quick runs, tap **Z**. Online squads of two to four use one player per Console.

**W/S** selects a stage. **C** changes kit on a fresh card, **V** previews drills and **F** deploys. Hold **Tab** to see the plan. Move with **WASD**, aim with the mouse and fire with **left click** or **Space**. **E** steadies your aim. **R** reloads. Hold **F** to interact or **C** to use your kit. With one to three players, D01 follows automatically. **Z** parks or recalls it. Friendly fire is live.

**One session, one report.** Allow about 10–12 minutes. If you have five minutes, play Outfall blind first. All three stages are unlocked.

On fresh Outfall or either opening drill, hold **Tab** to compare kits. Tap **C** to change yours or **E** to vote for Rack, Clamp or Pass. Release **Tab** so P1 can press **F** to deploy. Skip the chart to keep the locker. **E** on its own changes Brood Alert on a fresh card. A saved lift keeps its kits and order.

1. **Outfall** — Look for **INTAKE 09**. If a lift is already saved, press **V** once to try the first drill without replacing that save. Decide between the sluice and the winch before defending the pump.
2. **Sector drill** — Return to Outfall's card and tap **V** twice for **Drill 2/6 · Condensers / Rime Line**, then **F**. Take the cold charge through the icehouse or send it down the rail. Press **F** at the result to try the other route. **X** on the drill card restores the full stage.
3. **Last Light** — Fit the battery, stay within 9 m of the crawler and hold **F** to unload. Notice when you wait or lose track of it.
4. **Burn Through** — Shoot the marked nests, watch your ammo and race the breach clock. You can finish after a missed seal.
5. **Optional** — Tap **Z** on the list for **01 Switchback**, then **F** at its lift for **08 Backhaul**. Compare the bypass in **06 Cold Freight** or the exits in **07 Dead Letter**.

Hold **X** for 0.6 seconds to leave. At a result, **F** continues or retries, **X** returns to the list and **C** starts over. **R** on a stage card or result replaces the layout; press it again within two seconds to confirm a saved lift. The Console profile keeps a separate lift for each stage and crew size, plus the Field Log; drills do not write to it.

**Before quitting**, tap **X** on each list you played and screenshot the **Field Log**. Tap **X** again to close it. Send one line per stage, even unfinished. Include sector, time, device, seats, any changed seed or plan, one good moment and one problem. Where did aim or the camera let you down? Which route or fight would you replay, and why?

### Resonance

Open `resonance.axrom` and choose **Play locally**. Start Starfall with **Space** or gamepad South. Use **Left/Right**, **A/D** or the stick to move. Turn the pair with **Q/E** or gamepad West/East. Hold **Down** or **S** to lower it. Tap **Up**, **W**, **Space** or gamepad South to drop it immediately. **F** or gamepad North pauses.

Join four matching tiles edge to edge. The sweep turns them gold, then they burst one bar later. You can add tiles before the burst. To try a slower sweep, return to the title with **F** at results, then tap **E**, **Up**, **E**, **F** to change Quarter to Half.

**Two players** share a song and each get a board. Connect a gamepad, select **Change players on this PC**, choose **2 players**, then **Play locally**. The title starts on **Duet**. In **V12**, player one can tap **Q** or **West** to switch to **Versus**. Pick a song with **Left/Right**. Press **Space** on the keyboard and **South** on the pad to ready both players. Either player can pause both boards with **F** or **North**.

In **Duet**, burst together or on consecutive beats to build a shared chain. In **Versus**, outscore your rival in each four-beat bar. Fill your well and your rival gets two bars. You return on the next downbeat. The most bars wins, with total points breaking ties. Ready up together for a rematch. To replay the same pairs, player one taps **Q** or **West** before readying up.

### Untitled Frontier RPG

Open `untitled-frontier-rpg.axrom`. For the Brawler run, choose **Play locally**, set **Match settings → Seed** to **7** and start with Bran on an empty profile. Choose **Frostmere Shelf** and **Short** at the Board. Guard Wraps give a new Bran **Brace & Bash** in slot **1**. Existing heroes keep their saved bars.

Move with **WASD** and hold the **right mouse button** to look. Click a target or press **T** to cycle enemies. Use **1–8** for unlocked skills, **H** then a number to inspect, **G** to interact and **E** to close a panel.

Press **G** at a Save Obelisk or Trailhead Beacon to save before leaving. For co-op, use **Play with friends** with one player per Console. Use test profiles with trusted players. A party save can replace everyone’s checkpoint, so agree before saving.

### UwU Golf!

**Pirate Beach** is six holes, par 24. Swing at Calico Cove to play all six. Before the first swing, P1 can press **W + S** together and release to open the chart. Use **A/D** to choose an outing and **Left Shift** to confirm.

- **Ball Haul (4–6)** is highlighted first. Tap **Left Shift** for Crab Wash, Pearl Fold and Yarn Wharf.
- **Cove Run (1–3)** starts with **A**, then **Left Shift** for Calico Cove, Puffjaw Cay and Boom Bay.
- For solo practice, use **W/S** on the chart to choose a tee, then **Left Shift** to play. After a solo shot, press **W + S** with Swing released to retry in practice.

On the course, **A/D** aim and **W/S** change clubs. Tap **Left Shift** to start, set power and strike on gold. Hold Swing with **WASD** to set spin.

**Tricks** · At Calico Cove, hold **Left Shift** alone until you see **Release for tricks**, then let go. From Dive + Skip, press **D** once to choose Hook Turn + Kick. Each golfer can change their pair before their first shot or in solo practice.

- **Kick** · Tap **S** to set up. Tap **Left Shift** to start and again at 90% on mint. Tap **S**, then **W** on the return and press **Left Shift** on gold.
- **Hook Turn** · Set the line with **W**. Hit full power, then tap **W**, then **D** on the return to turn right around the wreck.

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
