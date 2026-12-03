<p align="center">
  <img src="banner.png" alt="GoldL.it - Golden Hour on your Schedule" width="820">
</p>

<p align="center">
  <b>Warm, dim, eye-friendly screen colors for Windows 10 and 11, on a schedule that follows the sun.</b><br>
  Vibe coded by WarTowels.
</p>

<p align="center">
  <a href="https://github.com/gmw2122/goldl.it-releases/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

---

This page is where GoldL.it is downloaded from. It holds the installers only. GoldL.it also checks here for updates and installs them for you.

## Download and install

1. Open the **[latest release](https://github.com/gmw2122/goldl.it-releases/releases/latest)**. (Releases are also listed on the right side of this page.)
2. Under **Assets**, click **`goldlit-setup-<version>.exe`** to download it.
3. Run it. If Windows says *"Windows protected your PC"*, click **More info > Run anyway**. GoldL.it is signed with a test certificate for now, so Windows doesn't recognize it yet.
4. Follow the installer. It shows the license and lets you choose the folder. It can also:
   - start GoldL.it when you sign in,
   - add a desktop shortcut,
   - **allow very warm colors** (recommended; you may need to restart).
5. A short setup runs the first time. After that, GoldL.it lives in the tray (the sun icon). Left-click it for Settings, right-click it for the menu.

## Updating

You don't need to come back here. GoldL.it checks for new versions twice a day and shows a notification when one is ready. Click it, or use **Settings > General > Check now**, and GoldL.it downloads the update, checks its signature, closes, updates and starts again. Your settings are kept.

## What it does

- 🌅 Warms your screen at sunset and returns to daylight at sunrise (or at times you choose), with an optional extra-warm bedtime color.
- 🌙 Dims below your monitor's lowest brightness.
- 🖥️ Gives each monitor its own color profile, calibration and dimming.
- 🎨 Leaves colors alone for Photoshop, video editors, CAD and games while they're maximized or full screen.
- 🎬 Movie mode, Windows dark mode at sunset, and Philips Hue lights that follow along.
- ⌨️ Shortcuts for keys, the scroll wheel and mouse buttons, plus control from Claude or ChatGPT.

## Use it with Claude or ChatGPT

GoldL.it can be controlled by an AI assistant: *"make my screen warmer for an hour"*, *"dim to 40%"*, *"movie mode"*, *"turn color off for Steam games"*. GoldL.it has to be running.

- **Claude Desktop**: in GoldL.it, open **Settings > AI connector**, click **Add to Claude Desktop**, then quit Claude from its tray icon and open it again. GoldL.it shows up in the chat's tools menu.
- **Claude Code**: click **Copy Claude Code command** on the same page and paste it into a terminal. It runs `claude mcp add --scope user goldlit -- "C:\Program Files\GoldL.it\goldlit.exe" --mcp`.
- **ChatGPT** (paid plans with Developer mode): turn on **Let ChatGPT control GoldL.it**, copy the private link, and add it in ChatGPT under **Settings > Apps & Connectors > Create**. Keep the link private; **New secret link** revokes it.

If Claude doesn't see it, use **Test the connector** on the AI connector page and restart Claude completely.

## Files in each release

| File | What it is |
| --- | --- |
| `goldlit-setup-<version>.exe` | The installer. Most people want this one. |
| `goldlit-signing.cer` | The test signing certificate, for IT or testers who want Windows to trust the build. |

## Requirements

Windows 10 (version 1809 or later) or Windows 11, 64-bit.

## Uninstalling

Go to Windows **Settings > Apps > Installed apps > GoldL.it > Uninstall**. Your screen colors go back to normal.

---

<p align="center">GoldL.it · Golden Hour on your Schedule · Vibe coded by WarTowels</p>
