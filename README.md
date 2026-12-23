# SALVE — RAN Online Utility

**SALVE** is a lightweight, **offline** Windows helper for **RAN Online**
It is made for **subscribers** and is **licensed per computer**.

> Official updates for this project are published here.  
> License keys are **not** generated on GitHub — they are issued privately by the developer

---

## Features

| Module | Description |
|--------|-------------|
| **Smart Auto-Pots** | HP / MP / SP thresholds with configurable keys (`QWEASD`) |
| **Refine Pill** | Optional continuous refine key spam |
| **Auto-Loot** | Repeat loot key (default *Page Down*) |
| **Auto-PK** | Repeat PK key (default *End*) |
| **Auto-Macro** | Cycle Alt + digit macros (1–0) |
| **Pet check** | Status when the pet box is missing / hidden |
| **Themes** | Black and Green, Black and White, Transparent, Christmas |
| **Mini mode** | Compact status-only window |
| **Save / Load** | JSON configuration files |
| **Updates** | Manual “Check for Updates” with signed manifest + file hash |

All automation is **local** (keyboard + on-screen bar reading).  
SALVE does **not** inject into the game process or modify game memory.

---

## Requirements

- **Windows** 10 / 11 (64-bit recommended)
- **Administrator** rights (required so global hotkeys and focus work reliably)
- RAN Online client running (`gameclient2.exe` / compatible title)
- A valid **`license.key`** for this PC (see Licensing)

---

## Licensing (important)

- SALVE is **offline**. No account login is required to run day to day.
- Each license is **bound to one PC** (machine fingerprint).
- You receive a `license.key` file from the developer after you send your **Machine ID**.
- Place the file here:

```text
%LOCALAPPDATA%\SalveApp\license.key
```

- **Transfer to another PC** requires a **new** license from the developer (send the new Machine ID).
- Do not share your `license.key`; it will not work on a different computer.

**How to get your Machine ID**

1. Run SALVE (or open the activation window if not licensed yet).
2. Open **Options → Show Machine ID**.
3. Copy the full ID and send it to the developer through the official channel.

Pricing and subscription details are handled **outside** this repository (e.g. Facebook / private group).

---

## Installation (subscribers)

1. Download the latest **`.exe`** from [Releases](../../releases).
2. Run it **as Administrator**.
3. If prompted, install your `license.key` as described above.
4. Start RAN Online, use **Detect Game** if needed, then enable the modules you want.

---

## Updates

1. Open **Options → Check for Updates**.
2. If a newer version is available, SALVE downloads it to your **Downloads** folder.
3. The download is checked for integrity (hash / signature) before you are asked to open it.
4. Your existing license on this PC stays valid — no need to re-activate after a normal update.

Only builds listed in the official `version.json` and Releases of this repository should be trusted.

---

## Usage tips

- Keep the cursor in the game window while automation is active.
- Enable **Focus Ran Window** if keys should force the client to the foreground.
- Set HP / MP / SP letters to the same potion keys you use in-game.
- For Auto-Macro, enable the Alt digit slots you need first, then toggle Auto-Macro with its shortcut.
- **Mini mode** is available when Spam START and Autos are not actively running.

---

## Privacy & security

- SALVE runs **offline** for normal play.
- Network access is used only when **you** click **Check for Updates**.
- No telemetry or account password collection.
- License verification uses a signed local key bound to your PC.
- Always download the EXE from **this official GitHub** (or the link the developer gives you).

---

## Support

SALVE was developed by the **Mina-9240 team**.

For licenses, transfers, updates, or questions, please inquire on Facebook:

**https://www.facebook.com/mina9240**

Please include your **SALVE version** and a short description of the issue when asking for help.

---

## Disclaimer

SALVE is an independent convenience utility for personal / subscriber use.  
It is not affiliated with or endorsed by the official RAN Online publishers or operators.  
Use of automation may be restricted by the server’s rules — you are responsible for complying with the terms of the game you play.  
The software is provided as-is; the developer is not liable for account actions taken by game operators.

---

## Repository contents

| Path / area | Purpose |
|-------------|---------|
| **Releases** | Official Windows builds (`.exe`) |
| **`version.json`** | Signed update manifest used by the app |

---

© 2024–2026 Mina-9240 team. All rights reserved.  
**Subscribers exclusive · Licensed per PC · Offline**
