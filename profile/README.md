<div align="center">
  <a href="https://halcyonhub.github.io/">
    <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/hero-showcase.png" alt="Halcyon: Native Windows hub for gacha dailies, visual routines, unified profiles, and live telemetry" width="900" />
  </a>

  <p>
    <img src="https://img.shields.io/badge/Windows%2010%2F11-x64-7E97B8?style=flat-square&labelColor=1e1c22" alt="Windows 10/11 x64" />
    <a href="https://halcyonhub.github.io/PERFORMANCE.md">
      <img src="https://img.shields.io/badge/installer-11.1%20MB-a696d6?style=flat-square&labelColor=1e1c22" alt="11.1 MB native installer" />
    </a>
    <img src="https://img.shields.io/badge/license-AGPL--3.0-82be90?style=flat-square&labelColor=1e1c22" alt="AGPL-3.0 License" />
  </p>

  <p>
    <strong>Wake up to finished gacha dailies.</strong><br />
    A native Windows desktop hub for scheduled bots, visual routines, unified 7-game profiles, pre-launch graphics controls, and playtime tracking.<br />
    <sub>Built by <a href="https://github.com/zequen">@zequen</a>.</sub>
  </p>

  <p>
    <a href="https://halcyonhub.github.io/">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/btn-website.svg" alt="Live Preview: halcyonhub.github.io" />
    </a>
  </p>
</div>

---

## Supported games

Six games are wired for scheduled daily automation; all seven include unified profiles, pre-launch graphics/display controls, and local playtime tracking.

| Game | Automation engine | Profile &amp; telemetry | Endgame timers | Check-ins / codes | Pity |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <img src="https://halcyonhub.github.io/assets/icon-genshin.jpg" width="20" height="20" alt="" align="absmiddle" /> **Genshin Impact** | BetterGI | HoYoLAB + Enka | Abyss, Theater, Stygian | Auto / 1-click + codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-hsr.jpg" width="20" height="20" alt="" align="absmiddle" /> **Honkai: Star Rail** | March7thAssistant | HoYoLAB + Enka | MoC, Pure Fiction, AS | Auto / 1-click + codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-zzz.jpg" width="20" height="20" alt="" align="absmiddle" /> **Zenless Zone Zero** | OneDragon | HoYoLAB + Enka | Shiyu, Deadly Assault | Auto / 1-click + codes | Local WebCache |
| <img src="https://halcyonhub.github.io/assets/icon-endfield.jpg" width="20" height="20" alt="" align="absmiddle" /> **Arknights: Endfield** | MaaEnd | SKPort | Daily &amp; Protocol Pass | Auto / 1-click | - |
| <img src="https://halcyonhub.github.io/assets/icon-arknights.jpg" width="20" height="20" alt="" align="absmiddle" /> **Arknights** | MAA | Yostar Passport | Weekly Annihilation | - | - |
| <img src="https://halcyonhub.github.io/assets/icon-nikke.jpg" width="20" height="20" alt="" align="absmiddle" /> **NIKKE** | NIKKEAutoScript | BlaBlaLink | Outpost, Campaign, Towers | - | - |
| <img src="https://halcyonhub.github.io/assets/icon-morimens.jpg" width="20" height="20" alt="" align="absmiddle" /> **Morimens** | *Launcher &amp; profile* | Eremora (UID) | D-Zone, Phantasmal Dive | - | - |

> [!NOTE]
> **In progress:** <img src="https://halcyonhub.github.io/assets/icon-wuwa.jpg" width="16" height="16" alt="" align="absmiddle" /> **Wuthering Waves** (`ok-wuthering-waves`) and <img src="https://halcyonhub.github.io/assets/icon-fgo.jpg" width="16" height="16" alt="" align="absmiddle" /> **Fate/Grand Order** (`MaaFgo`) are scaffolded for upcoming releases.

---

## Inside Halcyon

Wire **Trigger**, **Condition** (weekday, bot status, live Stamina/Sanity thresholds), **Game** (with crash-safe per-node stage overrides), and **End Action** nodes (close, lock, sleep, or shut down with a 30s cancelable countdown) on a visual routine canvas.

<p align="center">
  <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-routines.png" alt="Halcyon Visual Routine Builder chaining 6 games with per-node overrides and end actions" width="880" />
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-overview.png" alt="Halcyon 6-column Overview dashboard" />
      <br />
      <sub><strong>Overview grid</strong>: 19 drag-and-resize widgets, live stamina watches, check-ins, and server reset timers.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-profiles.png" alt="Halcyon Unified Game Profile Dossier" />
      <br />
      <sub><strong>Unified game dossiers</strong>: Crit Value (CV) gear scoring, monthly pull ledgers, and Arknights RIIC / Recruitment timers.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-settings.png" alt="Halcyon Pre-Launch Game Settings" />
      <br />
      <sub><strong>Pre-launch settings &amp; playtime</strong>: FPS caps, HDR, DLSS, and Frame Gen via native Windows Registry FFI.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/feature-discord.png" alt="Halcyon Discord Webhook Settings and Live Preview" />
      <br />
      <sub><strong>Discord alerts &amp; Tailscale remote</strong>: 5 structured embeds, quiet hours, completion captures, and private mobile PWA control.</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>Remote access, setup, and update checks</strong></summary>

- **Tailscale remote control:** Embedded loopback-only HTTP + SSE bridge (`127.0.0.1:1422`) for private phone/tablet PWA access and on-demand screen snapshots, plus a `--headless-bridge` CLI mode.
- **Guided first-run setup:** Scans local drives (`C:`–`F:`) for existing games and bots, installs prerequisites and upstream community bots in 1 click, and registers elevated Windows Task Scheduler jobs (`HalcyonGachaDailies`).
- **Release tracking:** Checks upstream GitHub Releases for Halcyon and all 6 integrated bots with English patch-note translation.

</details>

---

## Native footprint

Compiled with **Tauri v2 + Rust** (`lto = true`, `strip = true`, `opt-level = 3`) using Windows' built-in Edge WebView2 instead of bundling Chromium.

| Metric | Halcyon (`v0.2.1`) | Typical Electron hubs |
| :--- | :--- | :--- |
| **Installer &amp; binary** | **11.1 MB** NSIS `.exe`, **12.3 MB** MSI, **16.8 MB** `halcyon.exe` | 180–350 MB installed |
| **Tray memory** | **~33 MB** working set (~4.3 MB private), **0 MB** when closed | 150–350+ MB in tray |
| **Background load** | **~0%** idle CPU, **0** background services, **1** bot at a time | Persistent Chromium/Node tray |

Full measurement methodology lives in [halcyonhub.github.io/PERFORMANCE.md](https://halcyonhub.github.io/PERFORMANCE.md).

---

## Repositories

| Repository | Role | Visibility |
| :--- | :--- | :--- |
| `halcyonhub/Halcyon` | Desktop application (Tauri v2, Rust, React 19, TypeScript) | Private until launch |
| [halcyonhub/halcyonhub.github.io](https://github.com/halcyonhub/halcyonhub.github.io) | Website served at [halcyonhub.github.io](https://halcyonhub.github.io/) | Public |
| [halcyonhub/.github](https://github.com/halcyonhub/.github) | Organization profile, security policy, and third-party notices | Public |

---

## Credits & thanks

<p align="center">
  <a href="https://github.com/CollapseLauncher/Collapse">
    <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/thanks-collapse.svg" alt="Thank you to Collapse Launcher (@neon-nyan and contributors)" width="840" />
  </a>
</p>

### Community services

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://enka.network">
        <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/icon-enka.png" width="34" height="34" alt="Enka.Network" />
      </a><br /><br />
      <strong><a href="https://enka.network">Enka.Network</a></strong><br />
      <sub>Powers HoYo showcase enrichment, namecards, and build data across Genshin, HSR, and ZZZ via <a href="https://github.com/EnkaNetwork/API-docs">EnkaNetwork/API-docs</a>.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://eremora.com">
        <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/icon-eremora.svg" width="34" height="34" alt="Eremora" />
      </a><br /><br />
      <strong><a href="https://eremora.com">Eremora</a></strong><br />
      <sub>Makes Morimens UID dossiers, Awakener showcases, and D-Zone / Phantasmal Dive challenge tracking possible.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://hoyo-codes.seria.moe">
        <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/icon-seria.png" width="34" height="34" alt="hoyo-codes" />
      </a><br /><br />
      <strong><a href="https://hoyo-codes.seria.moe">hoyo-codes</a></strong><br />
      <sub>Maintained by <a href="https://github.com/seriaati">@seriaati</a>. Keeps live Genshin, Star Rail, and ZZZ redeem codes up to date for 1-click claiming.</sub>
    </td>
  </tr>
</table>

### Community automation engines

Halcyon does not bundle or redistribute bot source code. Installing or updating a bot downloads official releases directly from each upstream repository:

| Engine | Game | License | Repository |
| :--- | :--- | :--- | :--- |
| <img src="https://halcyonhub.github.io/assets/icon-genshin.jpg" width="20" height="20" alt="" align="absmiddle" /> **BetterGI** | Genshin Impact | <code>GPL&#8209;3.0</code> | [babalae/better-genshin-impact](https://github.com/babalae/better-genshin-impact) |
| <img src="https://halcyonhub.github.io/assets/icon-hsr.jpg" width="20" height="20" alt="" align="absmiddle" /> **March7thAssistant** | Honkai: Star Rail | <code>GPL&#8209;3.0</code> | [moesnow/March7thAssistant](https://github.com/moesnow/March7thAssistant) |
| <img src="https://halcyonhub.github.io/assets/icon-zzz.jpg" width="20" height="20" alt="" align="absmiddle" /> **OneDragon** | Zenless Zone Zero | <code>GPL&#8209;3.0</code> | [OneDragon-Anything/ZenlessZoneZero-OneDragon](https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon) |
| <img src="https://halcyonhub.github.io/assets/icon-endfield.jpg" width="20" height="20" alt="" align="absmiddle" /> **MaaEnd** | Arknights: Endfield | <code>AGPL&#8209;3.0</code> | [MaaEnd/MaaEnd](https://github.com/MaaEnd/MaaEnd) |
| <img src="https://halcyonhub.github.io/assets/icon-arknights.jpg" width="20" height="20" alt="" align="absmiddle" /> **MAA** | Arknights | <code>AGPL&#8209;3.0</code> | [MaaAssistantArknights/MaaAssistantArknights](https://github.com/MaaAssistantArknights/MaaAssistantArknights) |
| <img src="https://halcyonhub.github.io/assets/icon-nikke.jpg" width="20" height="20" alt="" align="absmiddle" /> **NIKKEAutoScript** | NIKKE | <code>GPL&#8209;3.0</code> | [megumiss/NIKKEAutoScript](https://github.com/megumiss/NIKKEAutoScript) |
| <img src="https://raw.githubusercontent.com/halcyonhub/.github/main/assets/icon-maaxyz.png" width="20" height="20" alt="" align="absmiddle" /> **MaaFramework** | MAA core framework | <code>LGPL&#8209;3.0</code> | [MaaXYZ/MaaFramework](https://github.com/MaaXYZ/MaaFramework) |
| <img src="https://halcyonhub.github.io/assets/icon-wuwa.jpg" width="20" height="20" alt="" align="absmiddle" /> **ok-wuthering-waves** | Wuthering Waves *(soon)* | <code>GPL&#8209;3.0</code> | [ok-oldking/ok-wuthering-waves](https://github.com/ok-oldking/ok-wuthering-waves) |

### Data catalogs & stack

- **Arknights data &amp; art:** [Kengxxiao/ArknightsGameData_YoStar](https://github.com/Kengxxiao/ArknightsGameData_YoStar), [yuanyan3060/ArknightsGameResource](https://github.com/yuanyan3060/ArknightsGameResource), and [fexli/ArknightsResource](https://github.com/fexli/ArknightsResource).
- **NIKKE data &amp; sprites:** [NKAS BlaBlaLink Data](https://nkas.pages.dev), [nikke-db-legacy](https://nikke-db-legacy.pages.dev), and [DotGG NIKKE](https://dotgg.gg/nikke/).
- **Core stack:** [Tauri](https://github.com/tauri-apps/tauri), [React](https://github.com/facebook/react), [Vite](https://github.com/vitejs/vite), [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), [React Flow](https://github.com/xyflow/xyflow), [Lucide](https://github.com/lucide-icons/lucide), [Tabler Icons](https://github.com/tabler/tabler-icons), [Sonner](https://github.com/emilkowal/sonner), [cmdk](https://github.com/pacocoursey/cmdk), and [Tailscale](https://tailscale.com).

Full crate licenses and attributions live in [THIRD_PARTY_NOTICES.md](https://github.com/halcyonhub/.github/blob/main/THIRD_PARTY_NOTICES.md).

---

## Privacy, security & disclaimer

- **Local storage only:** Cookies, tokens, Discord webhooks, routines, playtime logs, and caches stay under `%APPDATA%\Halcyon\`. No cloud backend or telemetry.
- **No game binary changes:** Halcyon never patches executables, injects DLLs, or touches anti-cheat drivers.
- **Loopback-only bridge:** The remote bridge binds strictly to `127.0.0.1:1422` for private Tailscale access.
- **Policies:** [Security Policy](https://github.com/halcyonhub/.github/blob/main/SECURITY.md), [Code of Conduct](https://github.com/halcyonhub/.github/blob/main/CODE_OF_CONDUCT.md), and [Third-Party Notices](https://github.com/halcyonhub/.github/blob/main/THIRD_PARTY_NOTICES.md).

<p align="center">
  <sub>
    Licensed under <strong>AGPL-3.0</strong>. Independent fan-made utility; not affiliated with HoYoverse / COGNOSPHERE,
    Hypergryph / GRYPHLINE, Yostar, SHIFT UP / Level Infinite, B.I.A.V. Studio, or Discord Inc.
  </sub>
</p>