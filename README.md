<div align="center">
  <img src="public/profile.JPG" alt="Carnox Logo" width="96" height="96" style="border-radius: 50%;" />

  # Carnox

  **One bot to run your whole Discord server — moderation, community utilities, economy, and a complete Pokétwo toolkit.**

  [**Visit Official Website →**](https://carnoxs.web.app/)
</div>

---

## About

This repository contains the source code for the official **[Carnox Website](https://carnoxs.web.app/)**, the documentation and interactive reference hub for the **Carnox** Discord bot.

Carnox replaces a stack of single-purpose Discord bots with **156 commands** across four core modules—all configurable directly inside Discord through interactive button-and-menu dashboards (`?viewallconfig`), with no external web login required.

| Metric | Details |
| :--- | :--- |
| **Live Website** | [carnoxs.web.app](https://carnoxs.web.app/) |
| **Default Prefix** | `?` (plus `/` slash command support) |
| **Total Commands** | 156 across 4 modules |
| **Pokétwo Recognition** | 1,272 Pokémon & forms via MobileNetV3 + ONNX Runtime |
| **Configuration** | 100% in-Discord interactive dashboards |

---

## Bot Capabilities

### 1. Moderation & Server Administration
- **Member Moderation:** Kick, ban, mute, timeout, and warn members with automated DM notices, warning history, and configurable auto-punishment thresholds.
- **Automod & Join Handling:** Anti-spam controls, spam-bot trap channel, custom word filters, welcome/leave logs, ghost pings, autoroles, member counters, and booster perks.
- **Channel, Category & Role Controls:** Create, rename, hide, lock/unlock, sync category permissions, manage roles with permission presets, and build reaction-role panels with live previews.
- **Message Utilities:** Purge, pin/unpin, snipe the last 5 deleted messages, sticky messages, sticky reactions, scheduled reminders, and custom text/embed announcements.

### 2. Community Utilities & Automation
- **Giveaways:** Full lifecycle management (`create`, `end`, `reroll`, `delete`) with role requirements, blacklists, role-based bonus entries, winner DMs, and transcript logs.
- **Tickets:** Button or dropdown panels, custom intake forms, staff claiming, welcome messages, and live panel previews.
- **Verification & Applications:** Code/puzzle verification gates and DM-based staff/community applications with review workflows and direct ticket handoff.
- **Invites & Events:** Opt-in invite tracking with leaderboards and bonus invites, plus Roll events and Guess The Number games.

### 3. Persistent Economy & Mini-Games
- **Banking & Progression:** Wallets, upgradable banks, guaranteed-interest time deposits, daily rewards, transfers, and XP/level progression.
- **Zoo & Earning Activities:** Hunt, fish, dig, and beg to earn currency and collect animals to manage or sell.
- **Interactive Gambling:** Blackjack and High-Low (both supporting pause and resume), Slots, Coinflip, and Rock-Paper-Scissors.

### 4. Pokétwo Community Toolkit
- **Image Recognition (`?recognize`):** Identify 1,272 Pokémon and forms from replies, uploads, or image URLs.
- **Automatic Hint Solver:** Solves Pokétwo hint prompts automatically (configurable per server).
- **Smart Channel Locks:** Lock/unlock Pokétwo access with delays, auto-unlock timers (1–24h), whitelists/blacklists, and section toggles (shiny hunt, collection, rare, regional, GMax, eevos, paradox, reserve).
- **Pings, Shiny Hunt Protection & Reserves:** Custom role/personal pings, AFK ping filters, shiny-hunt timers with automatic steal alerts, and member-specific Pokémon reservations.
- **Starboards, Stats & Mass Incense:** Category-specific catch starboards, catch leaderboards, live spawn-rate voice channel counters, Pokédex/message extraction tools, and an end-to-end guided Mass Incense coordinator (`?mass setup`, `?massconfig`).

---

## Website Features

The static web application in [`public/`](public/) is zero-dependency HTML, CSS, and vanilla JavaScript deployed on Firebase Hosting:

- **Searchable Command Explorer:** Filter all 156 commands by module, subcategory chip, name, alias, or description, with one-click command copying and dashboard badges.
- **Interactive Discord Demo:** Animated channel previews showcasing `?help`, the Pokétwo hint solver, giveaways, tickets, and shiny-steal protection.
- **Browser Pokétwo Hint Solver:** Client-side solver backed by [`public/pokemon.json`](public/pokemon.json) supporting all 1,272 entries.
- **Responsive Dark & Light Themes:** Automatic `prefers-color-scheme` detection with persistent theme switching and reduced-motion accessibility support.

### Repository Structure

```text
.
├── .github/workflows/
│   └── deploy.yml        # Automated Firebase Hosting deployment on push to main
├── public/
│   ├── index.html        # Main single-page website, styles, command data, and scripts
│   ├── pokemon.json      # 1,272 Pokémon & form names for the browser hint solver
│   └── profile.JPG       # Carnox brand icon and social preview image
├── .firebaserc           # Firebase project alias configuration
├── firebase.json         # Firebase Hosting configuration
├── .gitignore            # Git exclusion rules for secrets, keys, and local caches
├── LICENSE               # Proprietary copyright license
└── README.md             # Project documentation
```

---

## Getting Started with Carnox

1. Invite **Carnox** to your Discord server and grant the permissions required for the modules you plan to use.
2. Run `?help` in any text channel to browse command categories, or `?help <command>` for usage, aliases, and required permissions.
3. Run `?viewallconfig` to view all configuration dashboards and customize features directly inside Discord.

---

## License

Copyright © 2026 **Kasper**. **All Rights Reserved.**

This repository is publicly viewable for reference only. Copying, modifying, redistributing, or rehosting this website, its code, or Carnox branding without prior written permission is prohibited. See [`LICENSE`](LICENSE) for full terms.
