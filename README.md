<h1 align="center">plugforge</h1>

<p align="center">A plugin-based desktop setup system for Arch-based distros</p>

<p align="center">
<a href="https://github.com/waceke-engineering/plugforge/stargazers"><img src="https://img.shields.io/github/stars/waceke-engineering/plugforge?style=social" alt="GitHub stars" /></a>
&nbsp;
<img src="https://img.shields.io/github/last-commit/waceke-engineering/plugforge" alt="Last commit" />
&nbsp;
<img src="https://img.shields.io/github/issues/waceke-engineering/plugforge" alt="Open issues" />
&nbsp;
<img src="https://img.shields.io/github/languages/top/waceke-engineering/plugforge" alt="Top language" />
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

plugforge is a desktop setup manager for Arch-based distributions. It manages the set of configuration files that make up a desktop: window manager, shell, input method skin, terminal, and so on. Each piece is a plugin that you can turn on or off independently, and turning a plugin off removes its files.

This repository mirrors the upstream project [ech678/Nyxuri](https://github.com/ech678/Nyxuri). The project's own name inside the code, commands, and documentation is **Nyxuri**, and the command-line tool is `nyxuri`. See [Provenance and credits](#provenance-and-credits) for details.

## What it does

Nyxuri-style setups are built from plugins. The tool:

- Shows what it will change before it changes anything.
- Lets you enable and disable each plugin on its own. A plugin that is turned off does not run.
- Removes a plugin's files when you turn it off.
- Reports where your live configuration has drifted from what Nyxuri expects, through `nyxuri doctor`.
- Keeps your own edits when plugins are updated or forms are switched.

## Features

| Area | What you get |
| :--- | :--- |
| Window managers | Niri and MangoWM. Keybinds go through a single action bridge, so switching WM or shell does not require relearning keys. |
| Shells | Noctalia V5, and Nyxuri Shell, a Quickshell-based shell that is still early in development. |
| Theming | Colors are taken from static or video wallpapers and applied to the shell, GTK, kitty, fcitx5, and more. |
| Plugins | NyxMellow skin, Fastfetch, Kitty, Starship, Greeter, Zed, wallpapers, and others. |
| Custom edits | Files named `__custom__` and `monitor.kdl` survive updates. |
| Forms | Preset variants of a plugin, such as Kitty transparency levels, that switch with one command. |
| Rollback | Snapshots let you roll back changes. |
| Dependencies | Pure Python standard library, with no pip dependencies. |

<details>
<summary>Extra tools for Noctalia</summary>

- **Orbit Launcher**: a vector ring menu for favorite apps, web links, and an AI/search wheel, configurable in TOML.
- **Wallpaper Picker**: search and live preview for static images and video wallpapers.
- **Pop-up Translator**: select any text to get a quick translation.
- **Night Light** and **Scratchpad**: `Super` + `~` drops down a floating Kitty terminal.

</details>

### Nyxuri Shell (work in progress)

Nyxuri Shell is under active construction. Its look and structure will still change a lot, so do not daily-drive it yet.

## Quick start / Installation

> [!WARNING]
> The `main` branch moves quickly. For something more stable, use the latest release tag.

### From the AUR (recommended)

```bash
paru -S nyxuri-git        # installs the nyxuri tool itself, without desktop apps
nyxuri                    # open the panel and pick plugins to install
```

Installing puts `nyxuri` into system-package mode, so updates are handled by pacman. Desktop apps are not bundled. Enabling a plugin installs only what that plugin needs. `paru`, `yay`, and Shelly are supported. If you have no AUR helper, you will be asked before one is installed from the official repositories.

The first install of `nyxuri-git` clones the full Git history, which can be large. Later updates are small.

<details>
<summary>No AUR helper? Build the package by hand</summary>

```bash
# Clone the PKGBUILD repository
git clone https://aur.archlinux.org/nyxuri-git.git

# Build and install
cd nyxuri-git && makepkg -si
```

</details>

### From the Git repository (development)

```bash
# Shallow clone: fetches only the latest snapshot
git clone --depth 1 https://github.com/waceke-engineering/plugforge.git ~/plugforge
cd ~/plugforge && ./install.sh
```

Drop `--depth 1` if you want the full Git history.

## Usage

Run `nyxuri` with no arguments to open the interactive panel, which has overview, plugins, forms, and system views. You can also use the verbs directly:

```bash
nyxuri list                    # every plugin and its state
nyxuri on <plugin>             # turn a plugin on
nyxuri off <plugin>            # turn it off and clean up its files
nyxuri use <plugin> <form>     # switch to a form
nyxuri doctor                  # check what is off or has drifted
```

> [!NOTE]
> Put your own tweaks in files or folders with `__custom__` in the name (for example `__custom__.kdl` or `__custom__.conf`), or in `monitor.kdl`. Updates and form switches do not overwrite them.

## Configuration

Configuration is organized by plugin. Each plugin directory holds a `manifest.toml` plus the files it deploys. Plugin variants live under `__forms__/`. Your own changes go in `__custom__` files or in `monitor.kdl`, which are preserved across updates.

For the full layout and the rules for keeping edits, see [humans-wiki/Configuration.md](humans-wiki/Configuration.md).

## Documentation

| Topic | Where to read |
| :--- | :--- |
| Configuration | [humans-wiki/Configuration.md](humans-wiki/Configuration.md) |
| Forms | [humans-wiki/Forms.md](humans-wiki/Forms.md) |
| Keybindings | [humans-wiki/Keybindings.md](humans-wiki/Keybindings.md) |
| CLI reference | [humans-wiki/CLI-Reference.md](humans-wiki/CLI-Reference.md) |
| Troubleshooting | [humans-wiki/Troubleshooting.md](humans-wiki/Troubleshooting.md) |
| Home page | [humans-wiki/Home.md](humans-wiki/Home.md) |
| 简体中文 README | [README.zh-CN.md](README.zh-CN.md) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |
| Roadmap | [ROADMAP.md](ROADMAP.md) |

Notes for AI agents and tooling are in [AGENTS.md](AGENTS.md) and [llms-wiki/](llms-wiki/).

## Project structure

```text
.
├── nyxuri/             # Python package: CLI, deploy engine, host integration, state, system helpers, TUI
├── plugins/            # One directory per plugin (fish, kitty, mango, niri, noctalia, theme, umbriel, zed, ...)
├── shell/              # Nyxuri Shell (Quickshell-based, work in progress)
├── packaging/          # PKGBUILD, nyxuri-git.install, and dependency generator
├── humans-wiki/        # User-facing wiki pages (English and Chinese)
├── llms-wiki/          # Design notes and specs for contributors and tooling
├── .github/            # Issue and PR templates, CI workflows
├── install.sh          # Installer for the Git checkout
└── LICENSE
```

## Development

The Python package lives in `nyxuri/`, and its entry point is `nyxuri/__main__.py`. Plugins are declared by `manifest.toml` files, and the format is described in `llms-wiki/manifest-schema.md`. The test suite runs in GitHub Actions through `.github/workflows/tests.yml`. Testing notes are in `llms-wiki/testing.md`.

To try a change from a checkout, run the installer from the repository root:

```bash
cd ~/plugforge && ./install.sh
nyxuri list
```

## Contributing

Contributions are welcome. A typical workflow:

```bash
git clone https://github.com/waceke-engineering/plugforge.git
cd plugforge
git checkout -b my-change
# edit files, then commit
git add -A
git commit -m "describe the change"
git push -u origin my-change
```

Then open a pull request against the repository. The pull request template is in `.github/PULL_REQUEST_TEMPLATE.md`. For bugs and feature requests, use the templates in `.github/ISSUE_TEMPLATE/`, which are available in English and Chinese.

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for the full text.

## Provenance and credits

plugforge is a mirror of [ech678/Nyxuri](https://github.com/ech678/Nyxuri), a plugin-based desktop setup system for Arch-based distros. Credit for the design, code, plugins, and documentation goes to its author, ech678, and to the Nyxuri contributors.

The commit history in this repository has been re-authored under the waceke-engineering owner. It does not reflect the original authorship of each change. The upstream project remains the reference for the original history and the latest development.

The bundled `.agents/skills/m3-expressive/` directory carries its own `LICENSE`, `NOTICE.md`, and `PROVENANCE.md` files, which should be consulted for that material. The `shell/` directory also includes its own `LICENSE`.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/waceke-engineering/plugforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="waceke-engineering/plugforge star, fork and clone history" src="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/waceke-engineering/plugforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="waceke-engineering/plugforge sponsor" src="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/waceke-engineering/plugforge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
