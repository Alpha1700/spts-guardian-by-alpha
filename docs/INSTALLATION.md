# Install SPTS Guardian on Windows

[Español](INSTALACION.md) · [Back to overview](../README.md)

Use 64-bit Windows 10 or 11 with the desktop Roblox client and English OCR support. Guardian includes its own runtime. You do not need Python, a development environment or a Discord account.

## Verify the file

Choose the [installer](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Setup.exe) or [portable ZIP](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Portable.zip) from the [beta release](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.2). Open PowerShell in your downloads folder. Run the command matching your file.

```powershell
Get-FileHash -Algorithm SHA256 .\SPTS-Guardian-v1.0-Beta-Setup.exe
Get-FileHash -Algorithm SHA256 .\SPTS-Guardian-v1.0-Beta-Portable.zip
```

Compare all 64 characters with the matching entry in [SHA256SUMS.txt](../SHA256SUMS.txt). Confirm the expected hash with Alpha through a trusted channel. A matching hash alone does not prove publisher identity. Stop on a mismatch or a Windows security block. Do not disable antivirus.

## Start Guardian

- **Installer** — Close any older Guardian instance. Run the verified EXE, confirm the current-user installation and open SPTS Guardian from Start.
- **Portable** — Right-click the ZIP, choose **Extract All**, then open **SPTS Guardian → Guardian.exe**. Keep the entire extracted folder together.

## Calibrate and test

1. Join SPTS in the Roblox desktop client. Use the English game interface. If possible start at 1920 × 1080 and 100% scaling. Put the dumbbell in slot 6.

2. Open Guardian. Choose English. If setup does not appear, click Setup wizard on the dashboard. Select the game window. Refresh windows rescans open windows.

3. For each capture click the step in Guardian and return to Roblox within four seconds. Capture HUD with menus closed, Info with total Fist Strength visible, Weights with the grid open (6), Gains during a red FS popup and Defeat Log with your personal entries visible.

4. Skip Discord for local testing. Choose Best available, automatic upgrades and the recovery options you want. Run Diagnostics. A closed panel may show yellow. Save setup without selecting automatic start.

5. In Training choose Observation only. Click Start, return to Roblox and check that the FS matches Info. Stop before changing modes.

6. Once verified, choose Full recovery in Training, click Start and return to the game. Leave Roblox in front. Look for the right available weight and three distinct FS gains. Check recovery only during ordinary play.

7. Press F9 immediately if the cursor acts unexpectedly. Default keys are F6 start/resume, F7 pause, F8 stop, F9 emergency stop, F10 overlay, F11 diagnostic capture. Check Settings if changed.

## Updating or removing
Close the app first. Extract a new portable folder or rerun Setup. Keep local data private. Recheck calibration after display changes. To remove, turn off Launch with Windows, close Guardian, then remove the portable folder or installed app folder under `%LOCALAPPDATA%\Programs\SPTS Guardian` and its Start menu shortcut. Read [Privacy](../PRIVACY.md) before removing personal data.

[Discord help](https://discord.gg/dU5cbvhYzG) · [Common problems](../TROUBLESHOOTING.md) · [Local data and removal](../PRIVACY.md)
