<p align="center">
  <img src="assets/banner.svg" alt="SPTS Guardian — Fist Strength Edition" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.2"><img src="assets/beta.svg" alt="v1.0.0-beta.2"></a>
  <img src="assets/windows.svg" alt="Windows x64">
  <img src="assets/language.svg" alt="English and Spanish">
  <a href="releases/v1.0.0-beta.2.md"><img src="assets/tests.svg" alt="284 tests passed for this build"></a>
  <a href="https://discord.gg/dU5cbvhYzG"><img src="assets/discord.svg" alt="Join the Discord community"></a>
</p>

# SPTS Guardian

**A Windows companion for Fist Strength training in Super Power Training Simulator.** Guardian reads the visible game window, tracks FS gains and checks which dumbbells are available. You can watch in observation mode or enable supervised equipment and training recovery.

Developed by **Alpha** · [English guide](docs/INSTALLATION.md) · [Guía en español](docs/INSTALACION.md) · [FAQ](FAQ.md) · [Release notes](releases/v1.0.0-beta.2.md)

## Download the closed beta

<p align="center">
  <a href="https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Setup.exe"><img src="assets/setup.svg" alt="Download Windows installer"></a>
  &nbsp;
  <a href="https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Portable.zip"><img src="assets/portable.svg" alt="Download portable ZIP"></a>
</p>

**Choose one.** Setup adds a Start menu shortcut. The portable ZIP runs after extraction. Both use the same Windows profile. These links require access to the [tagged GitHub prerelease](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.2) and its uploaded assets.

[SHA-256 checksums](SHA256SUMS.txt) · [Verify a download](docs/INSTALLATION.md#verify-the-file) · [All releases](https://github.com/Alpha1700/spts-guardian-by-alpha/releases)

> [!WARNING]
> This beta is unsigned. Verify your download before opening it. Use automation only where permitted. Stay present and press **F9** to stop input immediately with the default key bindings.

## First session

1. Join SPTS in the Roblox desktop client. Keep the game in English and the dumbbell in slot **6**.
2. Open **Setup wizard** and capture the HUD, Info, weights, FS gains and personal Defeat Log.
3. In **Training**, select **Observation only**. Click **Start** and return to Roblox. Compare the FS reading with Info.
4. Stop before changing modes. If readings match, try **Full recovery** under supervision. Look for the correct weight and three distinct gains.

![Dashboard before a game window is selected](assets/dashboard.png)

<details>
<summary>View the equipment table and Spanish setup wizard</summary>

![Dumbbell table before an FS reading](assets/weights.png)

![Spanish calibration instructions](assets/calibration-es.png)

</details>

The screenshots show a fresh local profile with no game connected. Empty readings are intentional.

## Features

| Area | What Guardian does |
| --- | --- |
| FS tracking | Reads Fist Strength with Windows OCR, checks agreement between readings, tracks moving gain notifications and plots progress. |
| Equipment | Checks all 21 thresholds against visible availability. Supports best available, previous and manual selection, automatic upgrades, locked-tier fallback and catalog import, export and editing. |
| Recovery | Distinguishes equipment loss, personal defeat and game rejoin. Checks the Defeat Log, records evidence, waits for respawn or a stable interface, and verifies three gains after restoration. |
| Statistics | Tracks FS per hour, session efficiency, downtime, milestones and period comparisons. Includes a calculator with gain interval, multipliers, bonuses, daily hours and projected unlocks. |
| History | Filters deaths by player and date, searches records, displays evidence, and supports CSV export and deletion. Separates estimated survival time from verified game readings. |
| Discord | Optional webhooks, mentions, appearance controls, screenshots, event selection, reports, retries and delivery receipts. Review attachment settings before testing. |
| Setup | English and Spanish controls, window detection, guided or manual calibration, profile import and export, diagnostics and an offline replay mode. |
| Operation | Observation, equipment-only or full recovery, focus checks, pause and emergency stop, configurable keys, overlay, themes, performance modes, streamer controls and optional startup with Windows. |
| Evidence | Optional MP4 clips, screenshot masks, configurable evidence buffers, storage caps and retention periods. Review every export before sharing. |
| Reliability | Watchdog checks, bounded recovery retries, local 24–72 hour endurance recording, resource measurements, versioned settings backups and a checks-only feedback export. |

## Dumbbell requirements

| Weight | Required FS | Weight | Required FS | Weight | Required FS |
|:--|--:|:--|--:|:--|--:|
| I | 250T | VIII | 74Sp | XV | 490Dc |
| II | 20Qa | IX | 1.7Oc | XVI | 9.8Ud |
| III | 3Qi | X | 62Oc | XVII | 290Ud |
| IV | 120Qi | XI | 1.7No | XVIII | 8.6Dd |
| V | 5.3Sx | XII | 34No | XIX | 160Dd |
| VI | 150Sx | XIII | 630No | XX | 4.7Td |
| VII | 3.5Sp | XIV | 18Dc | XXI | 100Td |

Thresholds come from this build’s catalog. A visually locked weight takes precedence over a calculated unlock. [Suffix and catalog notes](docs/WEIGHTS.md)

## Controls

| F6 | F7 | F8 | F9 | F10 | F11 |
| --- | --- | --- | --- | --- | --- |
| Start or resume | Pause | Stop | **Emergency stop** | Toggle overlay | Diagnostic capture |

These defaults can be changed in Settings. Check that the emergency key is available before enabling input.

## Community and support

**[Join the official Discord](https://discord.gg/dU5cbvhYzG)** for setup help, suggestions, bug reports and beta news. Approved testers share beta feedback there.

**[Únete al Discord oficial](https://discord.gg/dU5cbvhYzG)** para pedir ayuda, proponer mejoras, informar de errores y seguir las novedades de la beta.

[Report a bug](https://github.com/Alpha1700/spts-guardian-by-alpha/issues/new?template=bug_report.md) · [Request an FS feature](https://github.com/Alpha1700/spts-guardian-by-alpha/issues/new?template=feature_request.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Security](SECURITY.md) · [Privacy](PRIVACY.md) · [Changelog](CHANGELOG.md)

This repository hosts documentation and release information. Application source is private. GitHub-generated source archives contain only the repository files. SPTS Guardian is independent of Roblox and the game’s developers.
