# HiveDesk

A local Windows companion for **Bee Swarm Simulator**. Compare your hive with a build, check which combos you can keep, and review your farm sessions in one place.

**[Download for Windows x64](https://github.com/rushbluefire-beep/HiveDesk/releases/latest)** · [Quick start](#quick-start) · [Data and privacy](#data-and-privacy) · [Roadmap](ROADMAP.md) · [Get involved](CONTRIBUTING.md)

English · Português (Brasil) · Español · Русский

![A HiveDesk build preview with separate panels for the hive, combo effects and missing requirements](docs/meta.png)

## Quick start

1. Open the [latest release](https://github.com/rushbluefire-beep/HiveDesk/releases/latest). Under **Assets**, download the file named `HiveDesk-Setup-…-x64.exe`. The JSON file is for the updater. GitHub's automatic source archives only contain the distribution repository.
2. Check the SHA-256 against the release notes. The installer has no Windows Authenticode signature. Run the installer for the current Windows user. Save any open draft before upgrading.
3. On first launch, choose English (preselected), Português (Brasil), Español or Русский and press **Continue**. You can switch later from the top bar or Settings. Updates preserve your existing language.
4. Open **Hive → Hive Builder**. Paste a screenshot with Ctrl+V for reference, or start with an empty grid. Drag bees onto the separate 50-cell board. Right-click a filled cell for Gifted. Use Ctrl+Z and Ctrl+Y to undo or redo edits. Screenshots are optional and stay in the editor.
5. Set the unlocked slot count in your player profile. Open **Hive → Meta hives** to compare variants. Use **Add variant** to save a separate copy. Keep the main hive for your actual bees.

![First launch with English selected and four language choices](docs/welcome.png)

## Smart Hive Optimizer

Open **Hive > Smart Optimizer** and choose a color. Start with a replacement limit of **0** for swaps only. Pin any slots that must stay in place. Active and contested combos are locked automatically.

Allow up to three surplus duplicates to be replaced. Mythic, Event, Gifted, mutated and equipped bees can move but stay in the hive. Review the numbered steps in order, then save a separate variant. The search considers up to four additional combos and does not predict honey income.

## What to check first

| Question | Where to look |
| --- | --- |
| Can I use a combo without losing my Fuzzy Bee? | **Hive → Combos** filters recipes by bee, effect, mutation and readiness. Inspect blocked moves and overlapping cells before making changes. |
| Am I ready to switch colors? | **Meta hives** compares 30 Mixed, Blue, Red and White variants. Review species, Gifted and mutation gaps, equipment and SSA passives. Historical Gifted discoveries and currently placed bees are separate. |
| Where did my farm time go? | **Farm overview** and **Sessions** show available activity, timing and errors. Compare similar runs. A timing correlation alone cannot establish cause. |
| Which materials block several purchases? | **Purchase planner** accounts for reservations, goal order and nested crafting. Unknown stock is marked with a question mark. |
| What can I add to the Sticker Stack? | **Stickers** tracks copies, wanted items, sets and Stack history separately. Stack marks do not consume a copy. Check quest needs before using duplicates. |

![Sticker collection showing the book, wishlist, missing set pieces and Stack history](docs/stickers.png)

## ChatGPT report

Select **ChatGPT report** in Farm overview or Sessions to save a Markdown file locally. It includes a prompt in your interface language, up to 30 sessions, errors, inventory samples, saved rewards and known equipment and goals. Natro snapshots are listed separately. Review the file before sharing it. HiveDesk does not upload it.

## Scenarios for Revolution Macro

Save a field rotation while farming. Exit Revolution completely before applying it, refresh Scenarios and confirm the preset. Restart Revolution in regular mode. Your existing background schedules stay in Revolution. [Setup and rollback guide](SCENARIOS.md)

## Data and privacy

No account or macro is needed to plan hives, use the reference or manage collections. HiveDesk stores profiles and backups under your Windows account. Analytics read supported macro files locally. The optional Scenarios editor can replace the selected Revolution Gather queue after confirmation. HiveDesk does not control Roblox. Optional inventory readings process the left side of the Roblox window locally without saving images.

| Source | Available when recorded | Limits |
| --- | --- | --- |
| Revolution Macro | Session history, honey readings, fields, errors, planter records and inventory samples | Stock changes can include spending. Text reward summaries are separate. |
| Natro Macro | Main-loop sessions and activity from `settings/debug_log.txt`, selected counters and planter schedules from `settings/nm_config.ini` | StatMonitor snapshots may belong to another run. They are shown separately. Scheduled times do not prove growth or harvest. |
| Your profile | Hive layout, owned equipment, SSA history, reserves and Sticker Stack | User-entered. The app does not infer a hive from a screenshot. |

Use the source selector in Farm overview if automatic detection finds the wrong folder. Pick the macro root containing its settings. Empty or incompatible logs limit the data shown. Only share cropped, redacted screenshots when reporting problems.

**Updates.** HiveDesk checks the configured GitHub feed, verifies the signed manifest and checks the downloaded installer. You choose when to install. Check manually or disable checks under **Settings → Updates**. Backups are under **Settings → Data**.

`https://github.com/rushbluefire-beep/HiveDesk/releases/latest/download/hivedesk.json`

## Community references

Builds are dated examples, with adaptations for different play styles. Rankings are estimates. Check disputed effects in game, especially after patches. See [BSSMeta](https://bssmeta.org/guides/hive-meta), [BSS Tools](https://bss-tools.com/hive-combos), [BSS Wiki](https://bee-swarm-simulator.fandom.com/wiki/Sticker_Stack) and [Natro Macro](https://github.com/NatroTeam/NatroMacro).

This repository hosts public builds and documentation. HiveDesk is an independent community project, unaffiliated with Roblox, Onett or the macro developers.
