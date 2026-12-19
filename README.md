# FeatherLauncher versions 2

Self-hosted copies of extra Eaglercraft JavaScript builds for [FeatherLauncher](https://eaglercraftlaunchers.github.io/featherlauncher/).
Each folder holds one single-file offline build at `<folder>/index.html`. Sourced from Beacon Launcher's `mc` folder, with FeatherLauncher's auto-join support added.

| Folder | Size |
|---|---|
| `1.0-offline` | 27 MB |
| `1.1` | 4 MB |
| `1.2.3` | 19 MB |
| `1.4.7` | 32 MB |
| `1.6.4-offline` | 29 MB |
| `1.9.4` | 18 MB |
| `1.15.2` | 37 MB |
| `1.16.5` | 39 MB |
| `1.19.4` | 47 MB |
| `a1.0.1_01` | 1 MB |
| `a1.0.4` | 1 MB |
| `a1.0.6_03` | 29 MB |
| `a1.2.6-offline` | 9 MB |
| `b1.0.2` | 2 MB |
| `b1.1-offline` | 24 MB |
| `b1.6.4` | 19 MB |
| `b1.8.1` | 17 MB |
| `b1.9` | 18 MB |
| `c0.30-offline` | 4 MB |
| `indev-20100214` | 17 MB |
| `rd-132211-offline` | 1 MB |
| `rd-132328-offline` | 1 MB |
| `aero-1.12.2` | 21 MB — Aero Client v1.0.7 (Eaglercraft 1.12.2, JS); auto-join added. Reads the launcher username and skin from `_eaglercraft_1.12.p` on its own |
| `aero-1.21.1` | 105 MB (147 MB page, stored gzipped in 3 parts and unpacked in the browser) — Aero 1.21.1: Minecraft 1.21.1 with NeoForge and Create Aeronautics, Create Big Cannons and 15 more Create mods built in (IdeunClient). Made by FeatherLauncher's `scripts/split-big-client-gz.py`; `/*feather-profile-aero*/` (`scripts/add-profile-sync-aero.py`) gives it the launcher username and skin |
| `aura-1.12.2` | 33 MB — Aura Client (Eaglercraft 1.12.2); auto-join added |
| `stratus-1.12.2` | 25 MB — Stratus Client (Eaglercraft 1.12.2, WASM-GC); auto-join added |
| `kozmo-1.12.2` | 45 MB — Kozmo Client (Eaglercraft 1.12.2); auto-join added |
| `myven-1.8.8` | 68 MB — Myven Client (EaglercraftX 1.8.8, WASM-GC); auto-join added |
| `precision-1.8.8` | 28 MB — Precision Client 1.0.0 (EaglercraftX 1.8.8); auto-join and launcher username (`/*feather-profile-pc*/`) added |
| `huzzium-1.8.8` | 13 MB — Huzzium Client (EaglercraftX 1.8.8, WASM-GC); auto-join added |
| `eclipse-1.8.8` | 18 MB — Eclipse Client PvP Edition (EaglercraftX 1.8.8, JS); auto-join added |
| `efi-1.12.2` | 21 MB — EFI Client v2.7.97 (EaglerForge 1.12.2, JS); auto-join added |
| `efi-1.8.8` | 12 MB — EFI Client v2.7.97 (EaglerForge 1.8.8, JS); auto-join added |
| `larp-1.12.2` | 22 MB — Larp Client (1.12.2, WASM); auto-join added |
| `larp-1.14.4` | 38 MB — Larp Client (1.14.4, WASM); auto-join and launcher-name sync added |
| `shadownetwork-1.12.2` | 42 MB — Shadow Network (1.12.2, WASM); auto-join added |
| `eaglet-1.8.8` | 3 MB — Eaglet (EaglercraftX 1.8.8, packed WASM); auto-join added |
| `astra-1.8.8-wasm` | 51 MB — Astra Client (EaglercraftX 1.8.8, WASM); auto-join added |

All of these except Precision read the profile FeatherLauncher's Skins page writes (`_eaglercraftX.p` / `_eaglercraft_1.12.p`), so they get the launcher username and skin by themselves.
