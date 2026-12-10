<div align="center">

**English** · [Русский](README.ru.md)

<img src="assets/icon.png" width="112" alt="Chelka">

# Chelka

**A notch-style island for Windows.** Music, weather, notes, phone file transfer and handy tools in a neat island at the top of your screen.

[![Latest version](https://img.shields.io/github/v/release/BotValery/chelka-releases?label=version&color=ff9f0a)](https://github.com/BotValery/chelka-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BotValery/chelka-releases/total?label=downloads&color=30d158)](https://github.com/BotValery/chelka-releases/releases)
![Windows 10 / 11](https://img.shields.io/badge/Windows-10%202004%2B%20%7C%2011-0078d4)

### [⬇ Download ChelkaSetup.exe](https://github.com/BotValery/chelka-releases/releases/latest/download/ChelkaSetup.exe)

[All versions](https://github.com/BotValery/chelka-releases/releases) · [Report a problem](https://github.com/BotValery/chelka-releases/issues)

</div>

<p align="center">
  <img src="assets/island-en.png" width="760" alt="The island with the player, weather and forecast">
</p>

---

## Features

| | |
| --- | --- |
| 🎵 **Player** | Title, artist, cover art and playback controls for any Windows player: Spotify, Apple Music, music in the browser and more. When the track changes, the island shows its name for a moment. |
| 🌤 **Weather** | Current weather for your city and a 12-hour forecast. The city is found as you type. |
| ⌘ **Launcher** | Launch apps and websites, calculator, unit converter, currency rates and web search in Google or Yandex. |
| 📋 **Clipboard** | Clipboard history with search. Pin what you need and it stays. |
| 📲 **Transfer** | Text and files between your phone and your computer over Wi-Fi. The phone only needs a browser: point the camera at the QR code. |
| 📝 **Notes and timer** | Notes with your own tabs and a timer with 1, 5, 10 and 25 minute presets or any time you type. Notes save themselves. |
| 🎨 **Themes and languages** | Dark and light themes, English and Russian interface. Menus and dropdowns match the island too. |
| 🔤 **Text** | Keyboard layout fix (English ↔ Russian), transliteration, letter case, Base64, JSON formatting and text recognition from images. |
| 🖥 **System monitor** | CPU load, memory, system disk and sensor temperatures, one click on the tray icon away. |

The island hides itself in fullscreen games and videos and comes back when you leave them.

## Installation

1. Download [`ChelkaSetup.exe`](https://github.com/BotValery/chelka-releases/releases/latest/download/ChelkaSetup.exe) and run it. No administrator rights are needed. In the first window, pick English or Russian: Chelka will use the same language.
2. Open Chelka from the Start menu. Its icon appears in the tray next to the clock. If you don't see it, expand the hidden icons with the arrow.
3. To start Chelka with Windows, right-click the icon and turn on **Start with Windows**.

> [!NOTE]
> Requires 64-bit Windows 10 version 2004 or later, or Windows 11. You don't need to install .NET separately, everything is inside the installer.

## How to use

- **Hover** over the island to expand it. Move the cursor away and it collapses.
- **📌** keeps the island expanded, **⚙** opens the settings.
- **Right-click** clipboard entries, note tabs and text fields for a menu. The island stays open while it is shown.
- **Left-click the tray icon** for the system monitor, **right-click** for the menu: launcher, text from screen, settings, what's new, autostart and exit.

### Shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>I</kbd> | Hide or show the island |
| <kbd>Alt</kbd> + <kbd>Space</kbd> | Open the launcher |
| <kbd>Pause</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> | Fix the keyboard layout of the selected text |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>O</kbd> | Select an area of the screen and copy the text in it |
| <kbd>Esc</kbd> | Collapse the island |

Any shortcut can be changed in **Settings → Shortcuts**: click the shortcut and press a new one. **↺** restores the default, **×** turns it off. You'll also see which shortcuts are taken by other programs.

### What the launcher understands

<p align="center"><img src="assets/launcher-en.png" width="620" alt="Launcher: converting euros to dollars"></p>

| Query | Result |
| --- | --- |
| `12*34`, `2^10`, `sqrt(2)`, `3x4` | Math |
| `200 + 15%`, `15% of 200` | Percentages |
| `20 euro to rub`, `100$`, `5000 ₸` | Currencies at the Bank of Russia rate for today |
| `5 miles in km`, `100 fahrenheit in celsius`, `1 gb in mb` | Length, weight, volume, temperature, area, data, time, pressure, energy, speed |
| `notep`, `telegram` | Launch apps from the Start menu and the desktop |
| `github.com` | Open a website |
| Anything else | Search in Google or Yandex |

<kbd>↑</kbd> <kbd>↓</kbd> select a row, <kbd>Enter</kbd> runs it. A calculation result is copied to the clipboard.

### Clipboard

Click an item to copy it again. Hover over an item and click the pin on the right to pin it: pinned items stay on top and aren't removed by **Clear**. <kbd>Ctrl</kbd> + <kbd>P</kbd> pins too.

### Notes

**+** adds a tab, double-click a tab to rename it, right-click for rename and delete.

### Transfer to and from your phone

<p align="center"><img src="assets/transfer-en.png" width="620" alt="The Transfer tab with a QR code"></p>

1. Open the **Transfer** tab and click **Turn on**.
2. Point your phone camera at the QR code. Chelka's page opens; no app is needed on the phone.
3. Send text or files from the phone. Text goes straight to the computer's clipboard, files are saved to `Downloads\Chelka`. You can change the folder in **Settings → Transfer**.
4. To send to the phone, type text in the tab or drop files onto the island. **Copy** and **Download** buttons appear on the phone.

> [!IMPORTANT]
> The phone and the computer must be on the same Wi-Fi network. The first time, Windows asks about network access: allow it for private networks. The address contains a random key, and the transfer turns off after 10 minutes of inactivity. The connection inside your network is not encrypted, so avoid sending anything private on public Wi-Fi.

### Text from images

In the **Text** tab, open an image file or paste one from the clipboard, and the recognized text appears in the editor. <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>O</kbd> recognizes a selected area of the screen straight into the clipboard. English and Russian are recognized on your computer, without the internet.

### Language and theme

Chelka's language is picked during installation. You can change it and the theme, dark or light, in **Settings → Appearance**, where the language list also has a **Same as Windows** option. Changes apply after a restart; a **Restart** button appears right there.

### CPU temperature

If the system monitor shows no CPU temperature, open **Settings → System monitor** and click **Turn on**. Windows asks for administrator rights to install the background sensor. Which sensors are available depends on your hardware.

## Updates

Chelka checks for updates at startup and once a day. When a new version is out, click **Update** in the settings or in the tray menu: Chelka downloads the installer, checks its signature and checksum, installs it and restarts. You can check manually in **Settings → Updates**. **What's new** there shows what the update will change, and **Changelog** shows the notes for past versions.

> [!TIP]
> The `update.json` file in the releases is only for the built-in updater. For a manual install, download `ChelkaSetup.exe`.

## Data and privacy

- Settings, notes and clipboard history stay on your computer, in `%LOCALAPPDATA%\Chelka.Windows`. The folder path is shown at the bottom of the settings window.
- Chelka goes online only for the weather (Open-Meteo, MET Norway and fallback services), Bank of Russia exchange rates, update checks and release notes on GitHub.
- Text recognition and clipboard history work offline.
- Transfer goes directly between devices on your network, with no third-party servers.

## Troubleshooting

<details>
<summary><b>Windows won't run the installer</b></summary>

SmartScreen may warn about an unrecognized app. Click **More info → Run anyway**.
</details>

<details>
<summary><b>The island is gone</b></summary>

The island hides in fullscreen apps and with <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>I</kbd>. Press that shortcut or choose **Open the island** in the tray icon menu.
</details>

<details>
<summary><b>A shortcut doesn't work</b></summary>

It's most likely taken by another program. Open **Settings → Shortcuts** and assign a different one.
</details>

<details>
<summary><b>Music doesn't show up</b></summary>

Chelka reads Windows media sessions. Your player has to show the track in the Windows volume flyout. In a browser, restart playback if the tab was opened before Chelka started.
</details>

<details>
<summary><b>The phone can't open the transfer page</b></summary>

Make sure the phone is on the same Wi-Fi as the computer, not on mobile data. If Windows asked about network access and you denied it, allow Chelka in **Windows Defender Firewall → Allow an app through firewall**. Guest and public networks often isolate devices from each other.
</details>

<details>
<summary><b>Weather doesn't show up</b></summary>

Check your internet connection and choose the city again in **Settings → Weather**. If one weather service is down, Chelka switches to another one by itself.
</details>

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/BotValery/chelka-releases/issues) and include:

- the Chelka version (shown in **Settings → Updates**);
- your Windows version;
- what you did and what went wrong. A screenshot helps a lot.

## Credits

Chelka uses [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) for sensors, [Tesseract](https://github.com/tesseract-ocr/tesseract) for text recognition, [PawnIO](https://github.com/namazso/PawnIO.Setup) for the background temperature sensor, [QRCoder](https://github.com/Shane32/QRCoder) for QR codes, city data from [GeoNames](https://www.geonames.org/), and weather from [Open-Meteo](https://open-meteo.com/) and [MET Norway](https://api.met.no/). License texts are installed with the app.
