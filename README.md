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
  GNOME&nbsp;51 look and feel, the Yaru theme, a working terminal, 40+ apps, and a <b>step-by-step installer</b>, all in <b>one HTML file</b>.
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
3. Press **F11** for a full-screen experience.
4. The first time you open it you start at the **GRUB** boot menu, like a real Ubuntu install disc. Choose **Try or Install Ubuntu**, then either try the live desktop or run the installer (see [The installer](#-the-installer)).

> The file is around 16 MB because the wallpapers, icons and a small video-conversion helper are embedded in it. That is what keeps it a single file.

Live demo: `https://kaizenoxd.github.io/Ubuntu-Web-Desktop/`

---

## 💿 The installer

A literal Ubuntu installation, modelled on the real 26.04 installer, from power-on to first login:

1. **GRUB** menu: Try or Install Ubuntu, Boot from next volume, UEFI Firmware Settings (arrow keys, `Enter`, `e` to edit, `c` for a `grub>` prompt)
2. Boot log, then **Welcome to Ubuntu**
3. Language, keyboard layout, internet connection
4. **Try or install Ubuntu**. *Try* gives you a live desktop with an "Install Ubuntu 26.10" icon, and nothing is saved.
5. Type of installation, applications (default or extended), optimise your computer (third-party software and media codecs)
6. Disk setup, encryption and file system (ext4, LVM, ZFS)
7. **Create your account**: name, computer name, username, password, "require my password to log in"
8. **Select your timezone** on a clickable world map
9. Ready to install, then the install progress with the slideshow and a log you can open
10. Restart, remove the installation medium, press `Enter`, and log in as the user you just created

Your answers are applied for real: the username, home folder, computer name, timezone, password check, installed apps and auto-login all follow what you chose. To start over, use **Settings → About → Reinstall Ubuntu…**.

| Add to the address | Does |
|---|---|
| `?install` | Always start at GRUB and the installer, even if a system is already saved |
| `?noinstall` | Skip the installer and go straight to the desktop |

---

## 🗺️ Maps

A GNOME Maps style app that works **offline and online**.

- **Built-in world map** (no internet needed): drag, zoom, country names, about 6,000 cities and every capital, a scale bar, and search. Zooms to about city level.
- **Street Map and Satellite layers** (online): real street (Esri World Street Map) and aerial tiles, with a dark map in the dark style (the street tiles are inverted on the fly). When the page is hosted on a website, an OpenStreetMap layer is offered too. If the tiles cannot load, Maps falls back to the built-in map and says so.
- **Search** for places, cities, countries and coordinates. Online it also finds streets, addresses and businesses.
- **Place card** with the local time, population, coordinates, **Favorites** (star), share link, and a shortcut to Weather.
- **Directions** by car, bike or on foot, with turn-by-turn steps, `km` or `mi`, and a straight-line estimate when you are offline.
- Right-click for **What's here?**, **Directions from/to here** and **Copy coordinates**. **My Location** uses Location Services.
- Open it from the terminal: `gnome-maps Paris`.

---

## 🖥️ What is in it

**The desktop**
- Top bar with Activities, clock/calendar, quick settings (Wi-Fi, Bluetooth, sound, power) and notifications
- Dock with running-app indicators, Activities overview with search, workspaces, hot corner
- Window manager: drag, resize, tile left/right, maximise, minimise, Alt+Tab switcher
- Light and dark styles, accent colours, wallpapers (including the Stonking Stingray default), lock screen and login with the password you set in the installer
- Desktop icons on a grid, with Small / Standard / Large sizes, **Arrange By** (name, date, type, size), **Keep Arranged**, and a choice of which corner new icons start from (Settings → Ubuntu Desktop → Desktop Icons)
- **Change Background…** and **Set as Background** (right-click a picture on the desktop or in Files)

**Terminal**: 200+ command names, tab completion, history, pipes and redirects, `vim`, `nano`, `less`, `man`, `apt`/`snap` simulation, `neofetch`, and a few easter eggs. `Ctrl+Alt+T` opens it.

**Apps**

| Area | Apps |
|---|---|
| Files & system | Files (with image and video thumbnails, trash), Settings (24 panels), Software Updater, **App Center**, Disk Usage Analyzer, Resources, Help |
| Internet & mail | Firefox-style Browser, Thunderbird Mail, Calendar |
| Media | Video Player (with a built-in converter), Rhythmbox (playlists), Sound Recorder, Camera, Image Viewer |
| Utilities | Terminal, Text Editor, Calculator, Clocks, Weather, **Maps**, Characters, Fonts, Archive Manager (zip) |
| Games | Mines, Sudoku, Solitaire (Klondike, FreeCell, Spider) |
| Install from the App Center | VLC, GIMP, Inkscape, Krita, Blender, Audacity, OBS Studio, Spotify, Steam, Discord, Slack, Telegram, Visual Studio Code, LibreOffice and more |

Your files, settings and installed apps are saved in your browser's local storage, so they are still there next time. Nothing is ever uploaded.

---

## 📝 Changelog

### v1.8 · Desktop Update *(latest)*
- **Desktop icon size**: Small, Standard or Large, in Settings → Ubuntu Desktop → Desktop Icons. The grid, icons, thumbnails and labels all scale.
- **Arrange By…** on the desktop menu: Name, Name (Descending), Modified Time, Type and Size. **Keep Arranged…** keeps new and renamed files in order, and **Sort Home/Drives/Trash…** sorts Home in with the rest.
- **New icons alignment**: Top left, Top right, Bottom left or Bottom right.
- **Set as Background** for pictures, from the desktop and from Files. **Desktop Icons Settings** is in the desktop menu.
- Fix: Maps street tiles now come from Esri (key-free), because the old free provider started requiring an API key. See v1.7 below.

### v1.7 · Maps Update
- **New Maps app.** See the Maps section above. A built-in offline world map, optional street and satellite layers, search, place cards, favorites, directions, units, and keyboard shortcuts.
- `gnome-maps` and `gnome-maps <place>` work in the terminal.

### v1.6 · Installer Update
- **A full installer**, from the GRUB menu to the first login. See [The installer](#-the-installer). It runs in a live session, installs with a progress slideshow, restarts through a shutdown screen, and boots into the system you configured.
- **Real accounts**: the password you choose is required at login and on the lock screen (a wrong one shakes the box). Pick "Require my password" off to auto-login instead.
- **Timezone map** with country shading, a location pin, and place or timezone search. The zone shows in Settings → Date & Time.
- **Try Ubuntu** gives a live session that saves nothing. **Reinstall Ubuntu…** in Settings → About starts the installer again.
- The official Stonking Stingray mascot is used throughout the installer.
- Fix: the browser tab now says "Ubuntu 26.10" and shows the Ubuntu icon (it still had the 26.04 name).

### v1.5 · "Stonking Stingray"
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
- [x] Installer (GRUB, live session, setup pages, first boot)
- [x] Maps
- [ ] Maps: public-transit directions, rotating the map, saved offline areas
- [ ] Installer: translated languages, and a top-bar clock that follows the chosen timezone
- [x] Desktop: icon size, sort order, change background from the desktop menu
- [ ] Desktop: wallpaper slideshow, light/dark background pairs
- [ ] Files: sort by duration, thumbnail cache
- [ ] Video Player: play while converting
- [ ] Sound Recorder: trim, system audio
- [ ] Archive Manager: 7z and RAR
- [ ] Real Writer, Calc, Impress, Draw, Math and Papers (they open as placeholders today)

## ⚠️ Known limits

- It is a simulation. The terminal, `apt`, the networking commands, the App Center install flow and the installer do not touch a real system or the internet. Nothing is partitioned or written to your disks.
- **Do not use a real password in the installer.** It is stored in your browser as a simple salted hash, which is fine for a demo and not real security.
- Maps: the street map, satellite imagery, place search and road directions use free online services (Esri street and imagery tiles, OpenStreetMap tiles when hosted, Photon search, OSRM routing). They need internet, can rate-limit, can change their terms at any time (a popular free map provider recently started requiring an API key), and and receive the places you view and search for while you are online. The built-in map and straight-line directions work offline.
- Maps: the built-in map has country and city detail only. Local time on a place card is estimated from the nearest time zone.
- Installer: choosing another language is recorded but the interface stays in English. Manual partitioning, Active Directory and Autoinstall show an explanatory dialog. The top-bar clock follows your browser's timezone.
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

Ubuntu, the Ubuntu logo and App Center are trademarks of Canonical Ltd. Yaru, GNOME and the other apps and names mentioned belong to their respective projects and owners. This project only imitates their look for fun, learning and demonstration. The Stonking Stingray mascot is Canonical's artwork. The installer's other illustrations were drawn for this project, and its world map is built from Natural Earth data. Map data: © OpenStreetMap contributors, street tiles and satellite imagery © Esri, search by Photon (komoot), routing by OSRM (FOSSGIS). The built-in map uses Natural Earth (public domain) and GeoNames (CC BY 4.0). Wallpapers and icons keep the licences they were published under. If you are a rights holder and want something changed or removed, please open an issue.

Built by **Kaizeno** with vanilla HTML, CSS and JavaScript.

## License

Released under the [MIT License](LICENSE). The Ubuntu name and logo, the Stonking Stingray mascot and other third-party material stay the property of their owners (see Disclaimer & credits above).
