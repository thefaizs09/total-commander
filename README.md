<div align="center">

# Total Commander: Unrestricted Power Setup

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://thefaizs09.github.io/total-commander/)

[![channel](https://img.shields.io/badge/CHANNEL-RELEASED-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-CORE-6366f1?style=social&labelColor=0d1117)]() [![code](https://img.shields.io/badge/CODE-PYTHON-818cf8?style=social&labelColor=0d1117)]()

</div>

---

Total Commander is a complete standalone setup with every feature unlocked, ready to run on your desktop without a trial clock or license nag. This configuration ships fully enabled so you spend time working instead of hunting down activators. Everything is contained in a single self-sufficient package with nothing left to configure after launch.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Key Features

**Zero-friction configuration** — every option is already dialed in; clone, symlink, and go.
- **One tree, every machine** — a single source of truth that behaves identically across shells and hosts.
- **Opinionated defaults, minimal noise** — sensible choices baked in, with clean override points where you actually need them.
- **Modular by design** — drop or swap individual configs without untangling the rest.
- **Fast to bootstrap, safer to change** — idempotent setup logic that lets you re-run and iterate without fear.
- **Readable and auditable** — flat, commented structure so you can understand what everything does at a glance.
- **Batteries included** — aliases, keybinds, and tooling wired up out of the box.

## Keybinds

`Ctrl + T` opens a new tab — this is the primary navigation verb, and the tab strip is where you live. Pair it with `Ctrl + Tab` to cycle forward and `Ctrl + Shift + Tab` to cycle back; do not reach for the mouse.

`F3` / `F4` open the viewer and editor respectively. `F5` copies, `F6` moves, `F7` creates a directory. These are the classic file-manager verbs, unchanged and non-negotiable — remapping them only costs you muscle memory built across three decades.

`Ctrl + B` toggles the directory hotlist. `Ctrl + D` pulls up the list of favorite destinations; treat it as your launcher panel and keep it curated, not cluttered.

`Alt + F1` / `Alt + F2` switch the active drive on the left and right panel. `Tab` hops focus between panels; `Ctrl + U` swaps them outright when you realize you started on the wrong side.

`Ctrl + F` fires the find dialog, scoped to the active panel by default. `Ctrl + Q` toggles the quick-view panel for a glance at the file under the cursor without opening anything.

Function keys are the spine: `F8` deletes, `F9` opens the menu bar, `F10` opens the context menu, `F12` opens the hotkey list. Run the built-in configuration editor for anything beyond these defaults — the setup ships with the full complement of features enabled, so the point is to tune bindings to your hands, not to unlock the tool.

## Installation

Unpack the archive to a folder you control. Keep the layout intact; the configuration files reference each other by relative path, and scattering them breaks the include chain.

Run the bundled executable once from its new location so it can register its own paths. After that first launch, move the folder anywhere you like — the setup tracks its own root and follows along. Do not run it from a temporary directory; the registers settle on first run and will point at whatever location you used.

Copy the sample configuration to the live one before your first real session. The sample ships with sane defaults and the keybinds documented in the Keybinds section; edit the live copy, never the sample, so future updates stay mergeable.

If you already maintain a config directory, merge rather than replace. The layout is opinionated but forgiving: existing files with matching names are read on startup, and anything you add lands in the overlay without touching the core.

Trim what you do not use. Every module you leave enabled costs startup time, and the defaults enable more than most desktops need.

## FAQ

### Is this build really complete?

Yes. Every module ships enabled—no separate activation step, no nag screens, no feature caps.

### Does it phone home?

No. Total Commander runs fully local. No accounts, no telemetry, no license checks.

### Why is the package this large?

All components are bundled for offline use. You get the full toolset in one archive, not a stub that pulls pieces later.

### Can I run it from a USB stick?

Yes. Extract anywhere and launch. Settings stay in the app folder—nothing is written outside it unless you choose to.

### Will it clash with my existing setup?

Only if you point both at the same config directory. Keep Total Commander's profile separate and they coexist fine.

### Is there a portable mode toggle?

It's automatic when the drive is removable. For fixed disks, set the config path in the launcher options.

### What about updates?

Replace the folder with a newer build. Your config survives—back it up first if you're cautious.

### Why no installer wizard?

Wizards hide decisions. Extract, run, done. If you want system integration, add it yourself; the build won't do it behind your back.

### Is this the official release channel?

No. This is an independent packaged build. Treat it as a self-contained distribution, not a vendor mirror.

### Something broke—where do I look?

Check the logs folder beside the executable first. Nine times out of ten it's a path with spaces or a locked config file.

## License

Total Commander ships as a self-contained build — every capability is already active, no keys, no activation steps, no feature gates. Use it, modify it, fold it into your own configuration. The only ask: keep the attribution line intact if you redistribute. Anything beyond that is your call.