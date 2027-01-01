<p align="center">
  <img src="docs/banner.svg" alt="VoidPanel" width="100%">
</p>

<p align="center">
  <a href="https://github.com/swamie/voidpanel/releases/latest"><img src="https://img.shields.io/github/v/release/swamie/voidpanel?label=download&color=8e5cff" alt="Download"></a>
  <img src="https://img.shields.io/badge/minecraft-26.4.1-55aa55" alt="Minecraft 26.4.1">
  <img src="https://img.shields.io/badge/loader-fabric-dbb69b" alt="Fabric">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

VoidPanel is an Essentials-style mod for Fabric servers. Everything runs on the server, so players join with a normal vanilla client. Menus are chest GUIs, and feedback shows up as clickable chat and action bar messages.

## Install

1. Get the jar from the [latest release](https://github.com/swamie/voidpanel/releases/latest).
2. Put it in your server's `mods/` folder together with [Fabric API](https://modrinth.com/mod/fabric-api).
3. Start the server and run `/voidpanel` (or `/vp`).

| Requirement | Version |
| --- | --- |
| Minecraft | 26.4.1 |
| Java | 25 |
| Fabric Loader | 0.20.1 or newer |
| Fabric API | 0.170.1+26.4.1 or newer |

Settings are saved to `config/voidpanel.json`. Player data is saved to `<world>/voidpanel/data.json`.

## One menu for everything

<p align="center">
  <img src="docs/menu.svg" alt="Illustration of the VoidPanel main menu" width="100%">
</p>

`/voidpanel` opens a single menu with every feature the player has permission for. Staff tools sit in their own row and stay hidden from everyone else.

## Features

| | |
| --- | --- |
| **Travel** | Homes, warps, `/tpa`, `/rtp`, `/spawn` and `/back`, with a short warmup and a combat block |
| **Chat** | Custom formats, private messages, nicknames, colour gradients, tags, emotes and @mentions |
| **Ranks** | Prefixes, colours, per-rank permissions, timed ranks and playtime auto-promotion |
| **Moderation** | Punish menu with warn, mute, kick, ban and IP blacklist, plus history, vanish and inventory viewing |
| **Extras** | Graves, pet recall, daily rewards, leaderboards, profiles, `/hat` and `/sit` |

<p align="center">
  <img src="docs/chat.svg" alt="Illustration of VoidPanel chat formatting" width="85%">
</p>

<details>
<summary><b>Full command list</b></summary>

### Travel
- `/sethome`, `/home`, `/homes` (icon picker, rename, delete), with per-player home limits
- `/warps`, `/warp`, `/setwarp`, `/delwarp`
- `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`
- `/rtp` with a crate-style spin, `/spawn`, `/setspawn`, `/back`
- Teleports have a 5 second warmup that cancels if you move, and are blocked for 7 seconds after you are hit
- `/pets` pulls your tamed pets to you, even from unloaded chunks
- `/graves`: items go into a locked chest when you die, with server-wide and personal toggles

### Chat
- Chat, join, leave and first-join formats using `{rank}`, `{tag}`, `{display}`, `{name}` and `{message}`
- `/msg`, `/r`, `/socialspy`
- Emotes (`o/`, `<3`, `:shrug:` and more), `[item]` to show your held item, @mentions
- `/nick`, `/gradient`, `/tags`
- `/ignore`, `/afk` with auto-AFK, staff chat (`#message` or `/sc`)

### Ranks and permissions
- `/ranks`: prefix, name colour, icon, weight, home limit and permissions for each rank
- Default rank for new players, playtime auto-promotion, and timed ranks that revert when they expire
- Separate toggles for showing a rank's prefix in chat and in the tab list
- `/permissions` for per-player rules. Order: player rule, rank, default rank, built-in default

### Moderation
- `/punish` menu and `/history`
- `/ban`, `/unban`, `/tempban`, `/mute`, `/unmute`, `/kick`, `/warn`, `/blacklist`, `/unblacklist`
- `/whitelist panel`, `/invsee`, `/endersee` (online and offline players), `/vanish`

### Extras
- `/daily` rewards calendar with streaks, `/profile`, `/players`, `/top`
- `/hat`, `/sit`
- Enchanted golden apple recipe: 5 gold blocks, 1 totem of undying, 1 apple and 2 echo shards (shapeless)

</details>

## Building from source

```bash
./gradlew build
```

The jar is written to `build/libs/`. You need JDK 25.

## License

MIT
