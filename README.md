<p align="center">
  <picture>
    <!-- banner-light.png has WHITE lettering (for dark backgrounds); banner-dark.png has BLACK lettering (for light backgrounds) -->
    <source media="(prefers-color-scheme: dark)" srcset="banner-light.png">
    <source media="(prefers-color-scheme: light)" srcset="banner-dark.png">
    <img src="banner-dark.png" alt="Ubuntu Web Desktop" width="100%">
  </picture>
</p>

<h1 align="center">Ubuntu Web Desktop</h1>

<p align="center">
  A replica of <b>Ubuntu 26.10 "Stonking Stingray"</b> that runs entirely in your browser.<br>
  GNOME&nbsp;51 look and feel, the Yaru theme, a working terminal, and 40+ apps, all in <b>one HTML file</b>.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-orange">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-26.10-E95420?logo=ubuntu&logoColor=white">
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="Made with" src="https://img.shields.io/badge/HTML%20·%20CSS%20·%20vanilla%20JS-informational">
</p>

> **Unofficial.** This is a fan-made tribute and simulation. It is not made by, affiliated with, or endorsed by Canonical or the Ubuntu project. Nothing here installs or changes anything on your real computer. See [Disclaimer & credits](#disclaimer--credits).

---

## ✨ Try it

1. Download **`index.html`** (or clone the repo).
2. Open it in a desktop browser (Chrome, Edge, Firefox). No server, no install, no internet needed.
3. Press **F11** for a full-screen desktop.

> The file is around 16 MB because the wallpapers, icons and a small video-conversion helper are embedded in it. That is what keeps it a single file.

Live demo: `https://<your-new-username>.github.io/Ubuntu-Web-Desktop/` *(update this link after you rename your account; GitHub Pages addresses do not redirect)*

---

## 🖥️ What is in it

**The desktop**
- Top bar with Activities, clock/calendar, quick settings (Wi-Fi, Bluetooth, sound, power) and notifications
- Dock with running-app indicators, Activities overview with search, workspaces, hot corner
- Window manager: drag, resize, tile left/right, maximise, minimise, Alt+Tab switcher
- Light and dark styles, accent colours, wallpapers (including the Stonking Stingray default), lock screen and login
- Desktop icons on a grid

**Terminal**: 200+ command names, tab completion, history, pipes and redirects, `vim`, `nano`, `less`, `man`, `apt`/`snap` simulation, `neofetch`, and a few easter eggs. `Ctrl+Alt+T` opens it.

**Apps**

| Area | Apps |
|---|---|
| Files & system | Files (with image and video thumbnails, trash), Settings (24 panels), Software Updater, **App Center**, Disk Usage Analyzer, Resources, Help |
| Internet & mail | Firefox-style Browser, Thunderbird Mail, Calendar |
| Media | Video Player (with a built-in converter), Rhythmbox (playlists), Sound Recorder, Camera, Image Viewer |
| Utilities | Terminal, Text Editor, Calculator, Clocks, Weather, Characters, Fonts, Archive Manager (zip) |
| Games | Mines, Sudoku, Solitaire (Klondike, FreeCell, Spider) |
| Install from the App Center | VLC, GIMP, Inkscape, Krita, Blender, Audacity, OBS Studio, Spotify, Steam, Discord, Slack, Telegram, Visual Studio Code, LibreOffice and more |

Your files, settings and installed apps are saved in your browser's local storage, so they are still there next time. Nothing is ever uploaded.

---

## 📝 Changelog

### v1.5 · "Stonking Stingray" *(latest)*
- **Now Ubuntu 26.10 "Stonking Stingray"** (Linux 7.3, GNOME 51). Settings → About, `os-release`, `lsb_release`, `uname`, `hostnamectl`, `neofetch`, `apt`, the login screen, the Updater and Help all agree. Saved systems are migrated automatically and your own edits are kept.
- **New App Center**, rebuilt to match the real one: sidebar (Explore, Featured, Productivity, Development, Games, Manage, Add-ons, About), banners, a 20-category grid, app bundles, search, app pages with install/remove, update management, light/dark and a narrow layout. Uses the official App Center icon with a clean transparent cut-out.
- **Games**: Mines, Sudoku, and Solitaire (Klondike, FreeCell, Spider) with undo, hints, statistics and save/restore.
- **Weather**, **Characters** and **Fonts** apps.
- **Camera** and a **Rhythmbox** upgrade (playlists), as promised in the last roadmap.
- Desktop icons snap to a grid.
- Fix: Activities search "in App Center" and "on Google" now carry what you typed.

### v1.4 · Sound + Archive Update
- Sound Recorder (voice recording), Archive Manager, zip uploads

### v1.3 · Thumbnails
- Image and video thumbnails in Files

---

## 🗺️ Roadmap

- [x] Terminal, Files, Settings, Browser, Calculator, Text Editor
- [x] Media Player, Sound Recorder, Camera, Archive Manager
- [x] Games, Weather, Characters, Fonts
- [x] App Center
- [ ] Maps
- [ ] Desktop: icon size, sort order, change background from the desktop menu
- [ ] Files: sort by duration, thumbnail cache
- [ ] Video Player: play while converting
- [ ] Sound Recorder: trim, system audio
- [ ] Archive Manager: 7z and RAR
- [ ] Real Writer, Calc, Impress, Draw, Math and Papers (they open as placeholders today)

## ⚠️ Known limits

- It is a simulation. The terminal, `apt`, the networking commands and the App Center install flow do not touch a real system or the internet.
- The App Center catalogue is small, so many categories are empty.
- Browser apps are a mock-up. Open the real site in your own browser for the real thing.
- Desktop browsers work best. Phones get a narrow layout, but this is a desktop experience.

---

## 💬 Community

- Discord: `https://discord.gg/zpmEa57r54`
- YouTube: `https://www.youtube.com/@KaizenoXD`
- Twitch: `https://www.twitch.tv/kaizeno_xd`

Issues and ideas are welcome, so please open one.

## Disclaimer & credits

Ubuntu, the Ubuntu logo and App Center are trademarks of Canonical Ltd. Yaru, GNOME and the other apps and names mentioned belong to their respective projects and owners. This project only imitates their look for fun, learning and demonstration. Wallpapers and icons keep the licences they were published under. If you are a rights holder and want something changed or removed, please open an issue.

Built by **<your name>** with vanilla HTML, CSS and JavaScript.

## License

`<choose one>`. No licence is set yet, which means other people cannot legally reuse the code. MIT is a common choice for a project like this.
