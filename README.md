<div align="center">

<img src="docs/cs2ac-logo.png" width="720" alt="CS2AC">

### Server-side anti-cheat for Counter-Strike 2 community servers

*A good match should be decided by the players, not by who brought the better cheat.*

[![Status](https://img.shields.io/badge/status-legacy-d29922?style=flat-square)](https://karola3vax.com)
[![Version](https://img.shields.io/badge/version-1.0.14-5c7cfa?style=flat-square)](https://github.com/karola3vax/CS2AC/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-5c7cfa?style=flat-square)](#-installation)
[![Metamod](https://img.shields.io/badge/Metamod%3ASource-2.x-5c7cfa?style=flat-square)](https://www.sourcemm.net/)
[![License](https://img.shields.io/badge/license-AGPL--3.0-2ea44f?style=flat-square)](LICENSE)

[**Current version**](https://karola3vax.com) · [**Discord**](https://discord.com/invite/gaAUsKAuqQ) · [**Releases**](https://github.com/karola3vax/CS2AC/releases) · [**Support the project**](https://buymeacoffee.com/karola3vax)

</div>

---

> [!IMPORTANT]
> **This is the legacy open-source version, and it is no longer maintained.**
> It isn't updated for current CS2 builds, so it can break after a game update or protect less than you'd expect.
> The actively developed CS2AC and CS2FOW are available at **[karola3vax.com](https://karola3vax.com)**, with a free 7-day trial.

<details>
<summary><b>Why development moved to closed source</b></summary>
<br>

CS2AC and CS2FOW started here as open-source projects, and I loved building them in the open. Several things made that impossible to keep up:

- I kept losing access to this GitHub account for weeks at a time.
- People copied the code and sold it as their own without respecting the license.
- Cheat developers read the detection code to see exactly what gets caught.
- Keeping an anti-cheat alive through every CS2 update became a full-time job.

So development moved to closed source, where the work can be protected and keep going. It never stopped.
Thank you to everyone who starred, tested, reported bugs and believed in this project early on. It's a big part of why it still exists.

</details>

## 📑 Contents

- [Overview](#-overview)
- [Detections](#-detections)
- [Showcase](#-showcase)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Console commands](#-console-commands)
- [Good to know](#-good-to-know)
- [Credits](#-credits)
- [License](#-license)

## 🔎 Overview

CS2AC runs on your server and analyses what players send to it: where they aim, how they shoot, how they move and which game settings they use. When it sees clear signs of cheating, it can:

- announce the detection in chat and on screen,
- send a detailed report to your Discord,
- kick or ban the player through your admin plugin.

| | |
| --- | --- |
| **Server-side only** | Players install nothing. CS2AC never looks at a player's PC. |
| **Community servers** | Runs on servers you host yourself, not in Premier or Valve matchmaking. |
| **Evidence-based** | Every punishment comes with the evidence that triggered it. |
| **37 languages** | Player-facing messages in your server's language. |

## 🎯 Detections

<table>
<tr>
<th width="33%">Aim</th>
<th width="33%">Movement</th>
<th width="34%">Cheat traces</th>
</tr>
<tr valign="top">
<td>

**Aimbot**: snaps onto an enemy right before a hit<br>
**Aimlock**: stays glued to a moving enemy, even behind walls<br>
**Triggerbot**: fires the instant the crosshair touches an enemy<br>
**Silent aim**: hits where the player never looked<br>
**Inhuman accuracy**: more hits than any real player could land<br>
**Irregular behavior**: rage-style jump shots and no-scopes that keep connecting

</td>
<td>

**Bhop**: perfectly timed jumps, landing after landing<br>
**Autostrafe**: automatic air strafing to gain speed<br>
**Hyperscroll**: an unnatural flood of jump presses<br>
**Nulls**: a script switching A and D with perfect timing

</td>
<td>

**Anti-aim**: impossible, spinning or jittering view angles<br>
**DLL injection**: the game asking for things only cheats need<br>
**Subtick abuse**: desubticking, subtick spam, invalid input<br>
**Doubletap**: one gun firing twice at once<br>
**Invalid CVar**: settings changed to impossible values<br>
**Namechanger**: rapid name changes to spam or confuse

</td>
</tr>
</table>

> [!NOTE]
> No anti-cheat catches everything. CS2AC can only judge what reaches the server.

## 🎬 Showcase

<table>
<tr>
<td width="50%" align="center"><img src="docs/showcase/aimbot.gif" width="100%" alt="CS2AC catching an aimbot snap"><br><sub><b>Aimbot</b></sub></td>
<td width="50%" align="center"><img src="docs/showcase/aimlock.gif" width="100%" alt="CS2AC catching an aimlock"><br><sub><b>Aimlock</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/showcase/silentaim.gif" width="100%" alt="CS2AC catching silent aim"><br><sub><b>Silent aim</b></sub></td>
<td width="50%" align="center"><img src="docs/showcase/antiaim.gif" width="100%" alt="CS2AC catching anti-aim"><br><sub><b>Anti-aim</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/showcase/bhop.gif" width="100%" alt="CS2AC catching a bhop script"><br><sub><b>Bhop</b></sub></td>
<td width="50%" align="center"><img src="docs/showcase/irregular-behavior.gif" width="100%" alt="CS2AC catching rage-style shots"><br><sub><b>Irregular behavior</b></sub></td>
</tr>
</table>

**What players and staff see**

<table>
<tr>
<td width="50%" align="center" valign="middle"><img src="docs/showcase/detection.png" width="300" alt="CS2AC detection announcement in game"><br><sub>In-game announcement</sub></td>
<td width="50%" align="center" valign="middle"><img src="docs/showcase/webhook.png" width="360" alt="A CS2AC detection report in Discord"><br><sub>Discord report with evidence</sub></td>
</tr>
</table>

## 📦 Installation

**Requirements:** a Windows or Linux CS2 dedicated server with [Metamod:Source](https://www.sourcemm.net/) 2.x.

1. Download the Windows or Linux package from [**Releases**](https://github.com/karola3vax/CS2AC/releases).
2. Unzip it into your server's main folder. The archive starts with a `game` folder, so every file lands in the right place.
3. Review `game/csgo/cfg/cs2ac.cfg` (see [Configuration](#-configuration)).
4. Start the server.
5. Run `cs2ac_status` in the server console to confirm it's running.

> [!WARNING]
> This legacy version receives no updates and may stop working after a CS2 update.

## 📝 Configuration

All settings live in `game/csgo/cfg/cs2ac.cfg`, and every option is explained there in plain words. Run `cs2ac_reload` after a change.

| Setting | Description |
| --- | --- |
| `cs2ac_enabled` | Turns CS2AC on (`1`) or off (`0`). |
| `cs2ac_whitelist` | Steam IDs that can be detected but are never punished, for example your admins. |
| `cs2ac_punishment_command` | The ban command it sends. Defaults to [CS2-SimpleAdmin](https://github.com/daffyyyy/CS2-SimpleAdmin); change it for another admin plugin. |
| `cs2ac_kick_command` | The kick command, used for lighter cases. |
| `cs2ac_chat_announcements`<br>`cs2ac_center_announcements` | Show detections in chat and in the middle of the screen. |
| `cs2ac_language` | Message language, for example `en`, `de`, `tr`, `ru`, `pt-br`. |
| `cs2ac_webhook_url` | A Discord webhook link that receives a report for every detection. |

<details>
<summary><b>Setting up Discord reports</b></summary>
<br>

1. In your Discord channel settings, create a webhook and copy its link.
2. Paste the link into `cs2ac_webhook_url`.
3. Run `cs2ac_reload`, then `cs2ac_webhook_test` to send a test report.

</details>

## 💻 Console commands

| Command | Description |
| --- | --- |
| `cs2ac_status` | Shows whether everything is working. |
| `cs2ac_reload` | Reloads and validates the settings file. |
| `cs2ac_check_config` | Points out mistakes in your settings without changing them. |
| `cs2ac_test_announcement` | Shows a harmless test message in chat and on screen. |
| `cs2ac_webhook_test` | Sends a test report to your Discord. |
| `cs2ac_help` | Lists all administrator commands. |

## 💡 Good to know

- **Joining players** see a short private message that the server is protected by CS2AC.
- **Whitelisted players** are still detected and reported, but never kicked or banned.
- **Free-for-all modes** are supported.

## 🤝 Credits

**CS2AC is created and maintained by [karola3vax](https://github.com/karola3vax).**

- **Contributors:** Timo Scholz (development container setup).
- **Built on:** [CS2KZ](https://github.com/KZGlobalTeam/cs2kz-metamod) (engine helpers, movement framework and movement-analysis detectors), [Metamod:Source](https://github.com/alliedmodders/metamod-source), the [Source 2 SDK](https://github.com/alliedmodders/hl2sdk), [ClientCvarValue](https://github.com/komashchenko/ClientCvarValue), [DynLibUtils](https://github.com/komashchenko/DynLibUtils), [Funchook](https://github.com/kubo/funchook), [tinyformat](https://github.com/c42f/tinyformat), [PicoSHA2](https://github.com/okdshin/PicoSHA2) and [miniz](https://github.com/richgel999/miniz).

See [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for details.

**Works well with [CS2FOW](https://github.com/karola3vax/CS2FOW):** CS2FOW hides enemies you can't see, CS2AC catches cheating behavior. Both run only on your server, side by side.

## 📄 License

CS2AC is free software under the [GNU AGPL-3.0](LICENSE), with an attribution term under section 7(b): any copy, fork or derived work must keep the copyright notices, the [NOTICE](NOTICE) file and the credit **"CS2AC by karola3vax"**. Third-party components keep their own licenses.

---

<div align="center">
<sub>
CS2AC © 2026 <a href="https://github.com/karola3vax">karola3vax</a> ·
<a href="https://karola3vax.com">karola3vax.com</a> ·
<a href="https://buymeacoffee.com/karola3vax">Buy me a coffee</a>
</sub>
</div>
