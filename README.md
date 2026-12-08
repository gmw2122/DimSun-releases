<p align="center">
  <img src="banner.png" alt="DimSun" width="820">
</p>

<p align="center">
  <b>Warm, dim, eye-friendly screen colors for Windows 10 and 11, on a schedule that follows the sun.</b><br>
  Claude coded orchestration by WarTowels.
</p>

<p align="center">
  <a href="https://github.com/gmw2122/dimsun-releases/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

---

> **GoldL.it is now DimSun.** Same app, new name. If you had GoldL.it, it updates to DimSun by itself and keeps your settings, startup choice and Claude Desktop link. Claude Code users: run the `claude mcp add` command in [AI Control](#ai-control-claude-and-chatgpt-experimental) again, because the program is now `dimsun.exe`. Then restart Claude Desktop once so it picks up the new name.

This page is where DimSun is downloaded from. It holds the installers only. DimSun also checks here for updates and installs them for you.

DimSun shifts your screen toward warm, golden colors in the evening and back to daylight in the morning. It
can also dim the screen below the monitor's own lowest brightness. Each monitor can have its own colors, and
apps that need accurate color (Photoshop, DaVinci Resolve, CAD) or games can be left alone. Your Philips Hue
lights can follow along, Windows dark mode can switch at sunset, and you can control it all by asking Claude or ChatGPT.

## Highlights

- 🌅 **Follows the sun.** Sunrise and sunset for your location, or set your own times, with smooth transitions and an optional extra-warm bedtime color.
- 🖥️ **Per monitor.** Color profiles, calibration and extra dimming for each display, so two different monitors can look the same.
- 🌙 **Dims below zero.** A click-through dark layer takes the screen darker than the monitor can go, and stays out of screenshots.
- 🎨 **Knows your apps.** It turns color off for about 100 design, photo, video and CAD apps, and for games from Steam, EA, Ubisoft, Epic, Rockstar, Battle.net, GOG, Xbox and more. Each rule applies only to the monitor that app is on.
- 🎬 **Movie mode.** One tap holds a natural 4100K for 2.5 hours, with no dimming, and sets your Hue or Govee lights to 5000K at 20%.
- ⌨️ **Shortcuts everywhere.** Keys, scroll wheel, wheel tilt and mouse side buttons (Logitech Options and G Hub buttons work too).
- 💡 **Philips Hue or Govee.** Your lights warm up with your screen.
- 🌗 **Windows dark mode.** Switches at sunset, at bedtime or at set times.
- 🌙 **App color scheme: Light, Dark or Auto.** Light is cream, and the background behind the cards warms to peach during the evening transition. Dark is navy with white text. Auto is light by day and dark through the night and bedtime. Click the sun in the settings window to switch between light and dark. Every look keeps WCAG AA contrast.
- 🤖 **AI control.** "Make my screen warmer for an hour" from Claude Desktop, Claude Code or ChatGPT ([setup](#ai-control-claude-and-chatgpt-experimental)).
- 🔄 **Updates itself**, and keeps your settings, with export and import for backups.

## Download and install

1. Open the **[latest release](https://github.com/gmw2122/dimsun-releases/releases/latest)**. (Releases are also listed on the right side of this page.)
2. Under **Assets**, click **`dimsun-setup-<version>.exe`** to download it.
3. Run it. If Windows says *"Windows protected your PC"*, click **More info > Run anyway**. DimSun is signed with a test certificate for now, so Windows doesn't recognize it yet.
4. Follow the installer. It shows the license and lets you choose the folder. It can also:
   - start DimSun when you sign in,
   - add a desktop shortcut,
   - **allow very warm colors** (recommended). Windows normally blocks colors below about 3400K, and this lifts the limit the same way f.lux does. A restart may be needed.
5. A short setup runs the first time and asks when your day starts, which colors you like, and how you want to dim. After that, DimSun lives in the tray (the sun icon). Left-click it for Settings, right-click it for the menu.

## Support DimSun

DimSun is free. If it helps your eyes or your sleep, you can chip in on Venmo: **[@DimSunApp](https://venmo.com/u/DimSunApp)**. You can also click **Donate with Venmo** under **Settings > General > Support DimSun**. DimSun works the same either way.

## Updating

You don't need to come back here. DimSun checks for new versions twice a day and shows a notification when one is ready. Click it, or use **Settings > General > Check now**, and DimSun downloads the update, checks its signature, closes, updates and starts again. Your settings are kept.

## Using DimSun

Settings opens on the **General** page. Under **Options**, choose:
- **Simple** (the default for new installs): your schedule and colors, brightness, shortcuts, which monitors change color, and one switch that turns color off for full-screen games and color-accurate apps.
- **Advanced** (where existing installs start): everything below, including color profiles, per-monitor correction, app groups, movie mode, Windows dark mode and per-monitor shortcuts.

DimSun remembers your choice. Settings you made in Advanced keep working in Simple, even when they're hidden.

### Tray menu
- Current status (color, phase, dimming)
- **Off for 1 hour**, **Off until sunrise**, or off until you turn it back on
- **Movie mode** (2.5 hours by default)
- Brightness levels, from full brightness to 70% dimmed
- **Preview** plays day, night, bedtime and back in about 15 seconds
- Install update (when one is available), Settings, Exit

### Schedule
Choose how DimSun knows when it's day:
- **Automatic**: your approximate location from your internet connection
- **ZIP / postal code**: 27 countries
- **Coordinates**: works anywhere
- **Set times myself**: no location needed

Sunrise and sunset are calculated on your PC every day. Shift them by up to 3 hours, choose how long each change takes (instant to 3 hours), and add an optional **bedtime** color, even after midnight. Bedtime is set on the Schedule page; in Advanced, you can give each night of the week its own bedtime.

### Color Profiles
- Daytime, night and bedtime temperatures from 1000K to 6500K (new installs start at a gentle 6500K, 6000K and 5700K, and **Reset colors to defaults** goes back to them), with presets named for how the screen actually looks (Normal screen, Halogen, Soft white, Movie, Warm white, Golden, Amber, Deep amber, Orange). The numbers and names are approximate, since every screen and bulb shows the same K a little differently. Sliders preview live.
- The **Default** profile is used by every monitor. Add as many of your own as you like, then assign them in **Monitors**.
- **Movie mode** settings: its color (4100K), how long it lasts, whether it turns dimming off, and the color and brightness it sets your smart lights to (5000K at 20%; their brightness goes back when it ends).

### Brightness
- Dim from 0 to 95%, with a step size (5% by default) and a **minimum brightness** (20% by default), so the screen never goes fully black.
- **Dim levels in each color profile**: daytime, night and bedtime each get their own dim next to their color (Color Profiles page), and it fades in with the color change. Darker and Brighter add to it, and the on-screen message counts it: with Night dim at 20%, one step darker shows *Brightness 75% · Night dim 20% + 5% · Min: 20%*. "Min" is your minimum brightness, and the two together never go below it. (This replaces Auto dim; an Auto dim level you had moves to night and bedtime.)
- Hover over the tray icon to see the color, the dim level (and how much of it comes from the color profile) and any monitors with color off, one per line.

### Monitors
In Simple, each monitor has one checkbox: change color on it or not. In Advanced, for each monitor you can:
- pick a color profile,
- add extra dimming,
- set a warmth offset and red, green and blue levels to match panels,
- turn color changes off for that monitor only.

### Shortcuts
Every action can have two shortcuts. A shortcut can be a key combination, a modifier plus the scroll wheel, a wheel tilt, the middle button, or the Back and Forward buttons. Buttons that mouse software remaps to F13-F24 work on their own.

| Action | Default |
| --- | --- |
| Darker | Ctrl + Alt + Down, or Ctrl + Alt + scroll down |
| Brighter | Ctrl + Alt + Up, or Ctrl + Alt + scroll up |
| Full brightness | Ctrl + Alt + Home |
| Warmer / cooler | Ctrl + Alt + Left / Right |
| Turn DimSun off / on | Ctrl + Alt + End |
| Movie mode on / off | (choose your own) |

**Per-monitor shortcuts** (Advanced) are off by default. Turn them on in Settings > Shortcuts to dim, brighten, warm or cool one monitor on its own.

> Some Intel graphics drivers use Ctrl + Alt + arrows to rotate the screen. Turn that off in the driver, or pick other keys.

### Applications
Rules for what happens while an app is in front:
- **Color**: follow the schedule, normal color, or a fixed color.
- **Dimming**: keep it, remove it, or set a fixed level.

In Simple, one switch (on by default) turns color off for full-screen games and color-accurate apps. Turn it off to keep DimSun on for everything. Advanced shows the full set of app groups.

A group matches by program name, by launcher (everything Steam starts, for example) or by install folder. Each group has three switches: **Active**, **Whenever the app is in front** (any window size) and **While the app is full screen or maximized**. Rules work **per monitor**: a maximized Photoshop keeps its monitor accurate while your other monitor stays warm. Fades take 6 seconds by default (adjustable). **Reset built-in groups** puts the built-in ones back as they came, keeping your own groups and your Keep on exceptions.

Built-in groups:
- **Color-accurate Apps (DimSun Off)**, first in the list (while the app is maximized or full screen): Adobe (Photoshop, Illustrator, InDesign, Lightroom, Premiere, After Effects...), Affinity, GIMP, Krita, Figma, Capture One, DaVinci Resolve, Vegas, Blender, AutoCAD, SolidWorks, Fusion, Revit, Rhino, Maya, 3ds Max, Cinema 4D, Unreal, Unity and more.
- A default for any other full-screen app.

### Game Mode (Advanced)
One setting for all your games, on its own page. By default the monitor a game is on goes back to normal color with no dimming while the game is full screen or maximized. The game groups (Steam, EA, Ubisoft, Epic, Rockstar, Battle.net, GOG, Xbox / Microsoft Store, Riot, and big studios by install folder) all share that one setting. Add games that should keep DimSun's colors to **Keep on (add your exceptions)**, or turn a store's group off or remove it.

### Windows dark mode
In Settings > Schedule, switch apps, Windows itself, or both to dark mode from sunset to sunrise, from bedtime, or between two times. DimSun only switches at the start and end, so a change you make by hand is kept until the next switch.

### Smart Lights (Philips Hue or Govee, experimental)
In Settings > Smart Lights (Advanced mode), choose **Philips Hue** or **Govee**. Lights that are on take the screen's color and can dim with the screen. DimSun never switches a light on.

- **Philips Hue**: click **Find bridge**, press the button on your Hue Bridge, click **Pair**, and tick the rooms or zones to follow. Hue goes down to 2000K, and everything stays on your home network.
- **Govee**: get a free API key in the Govee Home app (Profile > Settings > Apply for API Key; Govee emails it to you), paste it, click **Find my lights**, and tick the lights to follow. This goes through Govee's cloud, which limits how often apps can send changes, so the lights follow in 100K steps, at most every 30 seconds. Govee whites look much cooler than a screen at the same number, so DimSun sends them 1500K less by default (6500K on the screen becomes 5000K on the lights); change it with **Shift lights' color by**. The key isn't included when you export settings.

### AI Control (Claude and ChatGPT, experimental)
DimSun includes an MCP server, so AI assistants can read and change your screen settings. Ask things like *"make my screen warmer for the next hour"*, *"dim to 40%"*, *"movie mode"*, *"move bedtime to 11:30"* or *"turn color off for Steam games"*. DimSun has to be running (the sun is in the tray) for the assistant to reach it. The AI Control page is in Advanced mode. **Let AI assistants control DimSun** at the top of it is the on/off switch for all of it. When it's on, tick the assistants you use (Claude Desktop, Claude Code, ChatGPT) to show their setup steps.

#### Claude Desktop
1. In DimSun, open **Settings > AI Control**, make sure **Let AI assistants control DimSun** is on, tick **Claude Desktop**, and click **Add to Claude Desktop**. This works for both the regular and the Microsoft Store version of Claude.
2. Quit Claude completely (right-click its tray icon > Quit), then open it again.
3. DimSun appears under Claude's **Settings > Developer** and in the chat's tools menu.

To add it by hand, click **Copy setup** (or copy the JSON below), then in Claude open **Settings > Developer > Edit Config** and paste it into `claude_desktop_config.json` (usually `%APPDATA%\Claude\`, or `%LOCALAPPDATA%\Claude-Data\claude_...\` for the Microsoft Store version; change the path if you installed DimSun somewhere else):

```json
{
  "mcpServers": {
    "dimsun": {
      "command": "C:\\Program Files\\DimSun\\dimsun.exe",
      "args": ["--mcp"]
    }
  }
}
```

#### Claude Code
Tick **Claude Code** on the AI Control page, then **Copy Claude Code command** copies this command:

```powershell
claude mcp add --scope user dimsun -- "C:\Program Files\DimSun\dimsun.exe" --mcp
```

#### ChatGPT
This needs a paid plan with Developer mode turned on.
1. In **Settings > AI Control**, tick **ChatGPT**, then turn on **Let ChatGPT control DimSun**. DimSun starts a free Cloudflare tunnel and shows a private link.
2. In ChatGPT, go to **Settings > Apps & Connectors > Create** and paste the link.

Anyone who has the link can control your screen colors, so keep it private. **New secret link** revokes the old one. The link only works while your PC is on and DimSun is running.

#### Tools the assistant can use

| Tool | What it does |
| --- | --- |
| `get_status` | Current color, dimming, on/off, schedule, today's sunrise and sunset, the next change, and any app rule in effect |
| `set_color` | Hold a color temperature until the next scheduled change, or go back to the schedule |
| `set_brightness` | Set the dim level (0 to your maximum) |
| `turn_off` / `turn_on` | Turn DimSun off for some minutes, until sunrise, or until turned back on; or turn it back on |
| `movie_mode` | Start or stop movie mode |
| `update_schedule` | Change the saved colors, bedtime, sun or set-times mode, morning and evening times, sunrise/sunset offsets, transition length and night dimming |
| `set_location` | Set the location from a postal code, coordinates, or automatically |
| `preview` | Play the 15-second day-to-night preview |
| `list_app_groups` | List the app rules |
| `set_app_group` | Create or change an app group, for example color off for a game |

An assistant can't change saved settings while the Settings window is open, so your edits there aren't overwritten.

#### If it doesn't connect
- Make sure DimSun is running, then restart Claude completely.
- **Test the connector** on the AI Control page starts the connector the way Claude does and shows whether it answers.
- Claude's log for the connector is `mcp-server-dimsun.log` in Claude's `logs` folder (next to `claude_desktop_config.json`).

### Updates and backups
- DimSun checks for new versions twice a day (or click **Check now** in Settings > General). Installing downloads the new installer, checks its signature, closes DimSun, updates it and starts it again.
- Settings are stored in `%APPDATA%\DimSun\settings.json` and survive updates. A copy is saved in `backups\` before each new version first runs.
- **Export settings** and **Import settings** in Settings > General move your setup to another PC. Your ChatGPT link, tunnel token and Govee key aren't exported.

### On-screen messages
A short message near the bottom of the screen says what changed: brightness, color, on/off, sunrise or sunset starting, an app rule, movie mode or dark mode. You can turn these off in Settings > General.

## Privacy
DimSun has no account and no tracking. It only goes online when:
- you look up your location (ipwho.is or ipapi.co for automatic, Zippopotam.us for postal codes; once, when you press the button),
- it checks for updates (GitHub),
- you search for a Hue Bridge (Philips' discovery service; control itself stays on your network),
- you use Govee lights (Govee's cloud API, with your key),
- you turn on the ChatGPT connector (Cloudflare tunnel).

## Known limits
- Color changes don't apply while HDR is on for a display, because Windows ignores color ramps in HDR. Dimming still works.
- Turn off Windows Night light, or the two will stack.
- Some games and color-managed apps reset screen colors. DimSun notices within a second and puts them back.

## Files in each release

| File | What it is |
| --- | --- |
| `dimsun-setup-<version>.exe` | The installer. Most people want this one. |
| `dimsun-signing.cer` | The test signing certificate, for IT or testers who want Windows to trust the build. |

## Requirements

Windows 10 (version 1809 or later) or Windows 11, 64-bit.

## Uninstalling

Go to Windows **Settings > Apps > Installed apps > DimSun > Uninstall**. Your screen colors go back to normal.

---

<p align="center">DimSun · Claude coded orchestration by WarTowels</p>
