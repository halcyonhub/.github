<div align="center">
  <a href="https://halcyonhub.github.io/">
    <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/hero-showcase.png" alt="Halcyon: Native Windows hub for gacha dailies, visual routines, unified profiles, and live telemetry" width="900" />
  </a>

  <p>
    <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-7E97B8?style=flat-square&labelColor=1e1c22" alt="Windows 10/11" />
    <a href="https://halcyonhub.github.io/PERFORMANCE.md">
      <img src="https://img.shields.io/badge/installer-11.1%20MB%20native-a696d6?style=flat-square&labelColor=1e1c22" alt="11.1 MB native installer" />
    </a>
    <a href="https://halcyonhub.github.io/">
      <img src="https://img.shields.io/badge/website-halcyonhub.github.io-8fb5b0?style=flat-square&labelColor=1e1c22" alt="Halcyon Website" />
    </a>
    <img src="https://img.shields.io/badge/status-launching%20soon-d6b46a?style=flat-square&labelColor=1e1c22" alt="Launching soon" />
    <img src="https://img.shields.io/badge/license-AGPL--3.0-82be90?style=flat-square&labelColor=1e1c22" alt="AGPL-3.0 License" />
  </p>

  <p>
    <strong>Wake up to finished gacha dailies.</strong><br />
    A quiet, native Windows hub for automated daily bots, visual routines, unified 7-game profiles, pre-launch graphics tuning, playtime tracking, and Discord alerts.<br />
    <sub>Created and maintained by <a href="https://github.com/zequen">@zequen</a>.</sub>
  </p>

  <p>
    <a href="https://halcyonhub.github.io/">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/btn-website.svg" alt="Live Preview: halcyonhub.github.io" />
    </a>
  </p>

  <p>
    <a href="#supported-games">Supported Games</a> ·
    <a href="#inside-halcyon">Inside Halcyon</a> ·
    <a href="#native-footprint">Native Footprint</a> ·
    <a href="#repositories">Repositories</a> ·
    <a href="#ecosystem--special-thanks">Ecosystem</a> ·
    <a href="#privacy-security--disclaimer">Privacy &amp; Security</a>
  </p>
</div>

---

## Supported Games

Halcyon unites **7 games across 5 publishers** in one desktop hub: **6 wired for daily bot automation** and **all 7** integrated with unified profiles, pre-launch game settings, and automatic local playtime tracking.

| Game | Bot Engine | Telemetry &amp; Profile | Endgame &amp; Resets | Check-ins / Codes | Pity Counter |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <img src="https://halcyonhub.github.io/assets/icon-genshin.jpg" width="20" height="20" alt="" align="absmiddle" /> **Genshin Impact** | BetterGI | HoYoLAB *(+ Enka)* | Abyss · Theater · Stygian | Auto / 1-Click + Codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-hsr.jpg" width="20" height="20" alt="" align="absmiddle" /> **Honkai: Star Rail** | March7thAssistant | HoYoLAB *(+ Enka)* | MoC · Pure Fiction · AS | Auto / 1-Click + Codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-zzz.jpg" width="20" height="20" alt="" align="absmiddle" /> **Zenless Zone Zero** | OneDragon | HoYoLAB *(+ Enka)* | Shiyu · Deadly Assault | Auto / 1-Click + Codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-endfield.jpg" width="20" height="20" alt="" align="absmiddle" /> **Arknights: Endfield** | MaaEnd | SKPort | Daily &amp; Protocol Pass | Auto / 1-Click | — |
| <img src="https://halcyonhub.github.io/assets/icon-arknights.jpg" width="20" height="20" alt="" align="absmiddle" /> **Arknights** | MAA | Yostar Passport | Weekly Annihilation | — | — |
| <img src="https://halcyonhub.github.io/assets/icon-nikke.jpg" width="20" height="20" alt="" align="absmiddle" /> **Goddess of Victory: NIKKE** | NIKKEAutoScript | BlaBlaLink | Outpost · Campaign · Towers | — | — |
| <img src="https://halcyonhub.github.io/assets/icon-morimens.jpg" width="20" height="20" alt="" align="absmiddle" /> **Morimens** | *Launcher &amp; Profile* | Eremora *(UID)* | D-Zone · Phantasmal Dive | — | — |

> [!NOTE]
> **On the roadmap:** <img src="https://halcyonhub.github.io/assets/icon-wuwa.jpg" width="16" height="16" alt="" align="absmiddle" /> **Wuthering Waves** *(ok-wuthering-waves)* and <img src="https://halcyonhub.github.io/assets/icon-fgo.jpg" width="16" height="16" alt="" align="absmiddle" /> **Fate/Grand Order** *(MaaFgo)* are already scaffolded for upcoming releases.

---

## Inside Halcyon

### Visual Routine Builder
Chain community bots sequentially on an interactive node canvas with **Trigger**, **Condition** (weekday, bot readiness, live Stamina/Sanity thresholds), **Game** (with crash-safe per-node stage overrides), and **End Action** nodes (close, lock, sleep, or shut down with a 30s cancelable countdown).

<p align="center">
  <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-routines.png" alt="Halcyon Visual Routine Builder chaining 6 games with per-node overrides and end actions" width="880" />
</p>

### Overview Dashboard & Unified Game Dossiers
Track all 7 games from a customizable **6-column widget grid** (19 widgets, 9 live endgame reset timers, auto web check-ins, 1-click redeem codes, and local 5★ pity), then drill into native **Profile Dossiers** with Crit Value (CV) scoring and monthly pull ledgers.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-overview.png" alt="Halcyon 6-column Overview dashboard with dithered game cards, quick routines, and server reset timers" />
      <br />
      <sub><strong>Overview Grid &amp; Telemetry</strong>: 19 drag-and-resize widgets, live stamina watches, and server reset odometers.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-profiles.png" alt="Halcyon Unified Game Profile Dossier with endgame cycles, monthly ledger, and build showcase" />
      <br />
      <sub><strong>Unified 7-Game Dossiers</strong>: HoYoLAB + Enka CV scoring, Arknights RIIC/Recruitment timers, Endfield, NIKKE, and Morimens.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-settings.png" alt="Halcyon Pre-Launch Game Settings writing native Windows Registry graphics controls" />
      <br />
      <sub><strong>Pre-Launch Settings &amp; Playtime</strong>: FPS caps, HDR/DLSS/Frame Gen via native Registry FFI + local playtime history.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-discord.png" alt="Halcyon Discord Webhook Settings with Braille-masked SecretField and 1:1 live embed preview" />
      <br />
      <sub><strong>Discord Alerts &amp; Tailscale Remote</strong>: 5 structured embeds, quiet hours, completion captures, and private mobile PWA control.</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>More desktop &amp; remote capabilities</strong></summary>

- **Remote Control over Tailscale:** Embedded loopback-only HTTP + SSE bridge (`127.0.0.1:1422`) for private phone/tablet PWA access and **On-Demand Peek PC Screen**, plus a `--headless-bridge` CLI mode.
- **Zero-Scroll Guided Setup:** Scans drives (`C:`–`F:`) for existing games and bots, installs prerequisites and missing community bots in 1 click, and syncs elevated Windows Task Scheduler jobs (`HalcyonGachaDailies`).
- **Silent Update Checks:** Tracks upstream GitHub Releases for Halcyon and all 6 community bots with auto-translated English patch notes.

</details>

---

## Native Footprint

Built natively with **Tauri v2 + Rust** (`lto = true`, `strip = true`, `opt-level = 3`) using Windows' built-in Edge WebView2 instead of shipping a bundled Chromium runtime:

| Metric | Halcyon (`v0.2.1`) | Typical Electron Hubs |
| :--- | :--- | :--- |
| **Installer / Binary** | **11.1 MB** NSIS `.exe` · **12.3 MB** MSI · **16.8 MB** `halcyon.exe` | ~180 – 350 MB installed |
| **Tray / Idle Memory** | **~33 MB** working set (~4.3 MB private) · **0 MB** when closed | ~150 – 350+ MB in tray |
| **Background Footprint** | **~0%** idle CPU · **0** background Windows services · **1 bot at a time** | Persistent Chromium/Node tray |

> Full benchmark methodology and breakdown: **[halcyonhub.github.io/PERFORMANCE.md](https://halcyonhub.github.io/PERFORMANCE.md)**

---

## Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| **`halcyonhub/Halcyon`** | Core Windows desktop application (Tauri v2, Rust, React 19, TypeScript) | *Private until public launch* |
| **[`halcyonhub/halcyonhub.github.io`](https://github.com/halcyonhub/halcyonhub.github.io)** | Interactive showcase website served live at **[halcyonhub.github.io](https://halcyonhub.github.io/)** | Public |
| **[`halcyonhub/.github`](https://github.com/halcyonhub/.github)** | Organization profile, security policy, and third-party attributions | Public |

---

## Ecosystem & Special Thanks

Halcyon stands on the shoulders of an incredible open-source gacha community. Huge thanks to the maintainers and services that inspired and power it:

### Inspiration & Community Services
- **[Collapse Launcher](https://github.com/CollapseLauncher/Collapse)** ([@neon-nyan](https://github.com/neon-nyan) &amp; contributors) — a massive inspiration for Halcyon and the community launcher I've relied on for years. It set the bar for how thoughtful, fast, and dependable a fan-made gacha desktop tool can be.
- **[Enka.Network](https://enka.network)** ([EnkaNetwork/API-docs](https://github.com/EnkaNetwork/API-docs)) — huge thanks for powering HoYo showcase enrichment, namecards, and build data across Genshin Impact, Honkai: Star Rail, and Zenless Zone Zero.
- **[Eremora](https://eremora.com)** — huge thanks for making Morimens UID profiles, Awakener showcases, and D-Zone / Phantasmal Dive challenge tracking possible.
- **[hoyo-codes.seria.moe](https://hoyo-codes.seria.moe)** — thank you for keeping active Genshin, Star Rail, and ZZZ redeem codes reliably up to date for 1-click claiming.
- **Arknights &amp; NIKKE community data maintainers** — thank you to [Kengxxiao/ArknightsGameData_YoStar](https://github.com/Kengxxiao/ArknightsGameData_YoStar), [yuanyan3060/ArknightsGameResource](https://github.com/yuanyan3060/ArknightsGameResource), [fexli/ArknightsResource](https://github.com/fexli/ArknightsResource), [NKAS BlaBlaLink Data](https://nkas.pages.dev), [nikke-db-legacy](https://nikke-db-legacy.pages.dev), and [DotGG NIKKE](https://dotgg.gg/nikke/) for keeping game catalogs, sprites, and portraits freely available to the community.

### Community Automation Engines
Halcyon **does not** bundle or redistribute bot source code. Installing or updating a bot fetches official upstream releases directly from each project:

| Engine | Game | License | Upstream |
| :--- | :--- | :--- | :--- |
| **BetterGI** | Genshin Impact | GPL-3.0 | [babalae/better-genshin-impact](https://github.com/babalae/better-genshin-impact) |
| **March7thAssistant** | Honkai: Star Rail | GPL-3.0 | [moesnow/March7thAssistant](https://github.com/moesnow/March7thAssistant) |
| **OneDragon** | Zenless Zone Zero | GPL-3.0 | [OneDragon-Anything/ZenlessZoneZero-OneDragon](https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon) |
| **MaaEnd** | Arknights: Endfield | AGPL-3.0 | [MaaEnd/MaaEnd](https://github.com/MaaEnd/MaaEnd) |
| **MAA** | Arknights | AGPL-3.0 | [MaaAssistantArknights/MaaAssistantArknights](https://github.com/MaaAssistantArknights/MaaAssistantArknights) |
| **NIKKEAutoScript** | Goddess of Victory: NIKKE | GPL-3.0 | [megumiss/NIKKEAutoScript](https://github.com/megumiss/NIKKEAutoScript) |
| **MaaFramework** *(framework)* | Arknights / Endfield ecosystem | LGPL-3.0 | [MaaXYZ/MaaFramework](https://github.com/MaaXYZ/MaaFramework) |
| **ok-wuthering-waves** *(roadmap)* | Wuthering Waves | GPL-3.0 | [ok-oldking/ok-wuthering-waves](https://github.com/ok-oldking/ok-wuthering-waves) |

### Core Open-Source Stack
Built with [Tauri](https://github.com/tauri-apps/tauri), [React](https://github.com/facebook/react), [Vite](https://github.com/vitejs/vite), [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), [React Flow](https://github.com/xyflow/xyflow), [Lucide](https://github.com/lucide-icons/lucide), [Tabler Icons](https://github.com/tabler/tabler-icons), [Sonner](https://github.com/emilkowal/sonner), [cmdk](https://github.com/pacocoursey/cmdk), and [Tailscale](https://tailscale.com). Full crate and license attributions live in **[THIRD_PARTY_NOTICES.md](https://github.com/halcyonhub/.github/blob/main/THIRD_PARTY_NOTICES.md)**.

---

## Privacy, Security & Disclaimer

- **100% Local Storage:** All cookies, tokens, Discord webhooks, routines, playtime logs, and caches stay strictly under `%APPDATA%\Halcyon\`. Zero analytics, zero telemetry, zero cloud backend.
- **No Game Binary Modification:** Halcyon never patches game executables, injects DLLs, or touches anti-cheat drivers.
- **Loopback-Only Remote Bridge:** The embedded bridge binds strictly to `127.0.0.1:1422` and is designed to be accessed only over your private Tailscale tailnet.
- **Policies:** Read our **[Security Policy](https://github.com/halcyonhub/.github/blob/main/SECURITY.md)**, **[Code of Conduct](https://github.com/halcyonhub/.github/blob/main/CODE_OF_CONDUCT.md)**, and **[Third-Party Notices](https://github.com/halcyonhub/.github/blob/main/THIRD_PARTY_NOTICES.md)**.

<p align="center">
  <sub>
    Halcyon is free and open-source software licensed under <strong>AGPL-3.0</strong>.<br />
    Halcyon is an independent, fan-made utility and is <strong>not affiliated with</strong> HoYoverse / COGNOSPHERE,
    Hypergryph / GRYPHLINE, Yostar, SHIFT UP / Level Infinite, B.I.A.V. Studio, or Discord Inc.
  </sub>
</p>