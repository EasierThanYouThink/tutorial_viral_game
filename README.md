# +1 Speed Every Step — Roblox System

A simple, satisfying speed-simulator system for Roblox. Every step you take gives you speed, pops a shoe icon with "+1 SPEED", bounces a counter, and fills a 10-level progress bar. Your progress saves between sessions.

This is the full system from the video. Follow the steps below to drop it into your own game.

---

## What's in here

- `StepSpeedClient.lua` — the client script (all the visuals + gameplay)
- `StepSpeedDataStore.lua` — the server script (saving & loading)
- `shoe.png` — the shoe icon that pops up on each step

---

## Setup (about 5 minutes)

### 1. Add the shoe image
1. In Roblox Studio, open the **Asset Manager** (View tab → Asset Manager).
2. Click the **+** and upload `shoe.png`.
3. Once it's uploaded, right-click it → **Copy ID to Clipboard**.
4. Open `StepSpeedClient.lua` and find this line near the top:
   ```lua
   local SHOE_IMAGE = "rbxassetid://128110171533831"
   ```
   Replace the number with **your own** uploaded image ID.

> You have to upload the image yourself — image IDs are tied to your own account, so mine won't work in your game.

### 2. Place the client script
1. In the Explorer, go to **StarterPlayer → StarterPlayerScripts**.
2. Add a **LocalScript** inside it.
3. Paste in all of `StepSpeedClient.lua`.

### 3. Place the server script
1. In the Explorer, go to **ServerScriptService**.
2. Add a **Script** (a normal Script, NOT a LocalScript).
3. Paste in all of `StepSpeedDataStore.lua`.

> You don't need to create the RemoteEvent yourself — the server script makes it automatically.

### 4. Turn on saving (DataStores)
Saving won't work in Studio until you enable API access:
1. **File → Game Settings → Security**
2. Turn ON **"Enable Studio Access to API Services"**
3. Save.

### 5. Test it
Press **Play**, walk around, and watch the speed climb. Leave and rejoin — your progress will still be there.

---

## Tweaking it

Everything you'd want to change is at the top of `StepSpeedClient.lua`:

| Setting | What it does |
|---|---|
| `DISPLAY_PER_STEP` | how much the on-screen Speed number goes up per step |
| `REAL_PER_STEP` | how much your actual movement speed rises per step (hidden) |
| `STEP_DISTANCE` | how far you walk (in studs) to count as one step |
| `POPUP_TEXT` | the text on the popup (e.g. "+1 SPEED") |
| `MAX_POPUPS` | how many shoe popups can be on screen at once |
| `SPREAD_X`, `SPREAD_Y` | how spread out the popups are |
| `LEVEL_REQUIREMENTS` | steps needed for each of the 10 levels |

---

## Notes

- The displayed "Speed" and your real movement speed are two separate numbers on purpose — the number you see goes up faster than your actual speed, which is what makes these games feel satisfying.
- This setup keeps the gameplay on the client and only uses the server for saving. That's great for learning and for a simple game. For a large public game you'd want to move more of the logic onto the server to prevent cheating.

---

## Credit

Built in the video — drop a like/sub if it helped, and feel free to use this in your own games.
