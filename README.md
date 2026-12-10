# Zyra Loading Screens

Nine loading screens for FiveM servers by Zyra Store. Each one is a standalone NUI resource built with plain HTML, CSS and JavaScript: no build step, no dependencies.

All of them have a `config.js` to change the branding, playlist and links.

## Gallery and downloads

Each ZIP contains one ready-to-install resource.

| | | |
|---|---|---|
| ![Cyberpunk Synthwave](docs/screenshots/01-cyberpunk-synthwave.png)<br>**01 · Cyberpunk Synthwave**<br>Particle canvas, split screen<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-01-cyberpunk-synthwave.zip) | ![Neo-Glassmorphism](docs/screenshots/02-neo-glassmorphism.png)<br>**02 · Neo-Glassmorphism**<br>Frosted glass cards, ambient particles<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-02-neo-glassmorphism.zip) | ![Minimal Slate](docs/screenshots/03-minimal-slate.png)<br>**03 · Minimal Slate**<br>Dark slate, Outfit typography<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-03-minimal-slate.zip) |
| ![Luxury Editorial](docs/screenshots/04-luxury-editorial.png)<br>**04 · Luxury Editorial**<br>Playfair Display, radial progress ring<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-04-luxury-editorial.zip) | ![Sci-Fi Dashboard](docs/screenshots/05-scifi-dashboard.png)<br>**05 · Sci-Fi Dashboard**<br>Orbitron HUD, changelog, telemetry<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-05-scifi-dashboard.zip) | ![Editorial Split](docs/screenshots/06-editorial-split.png)<br>**06 · Editorial Split**<br>Montserrat italic, showcase cards<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-06-editorial-split.zip) |
| ![Constellation HUD](docs/screenshots/07-constellation-hud.png)<br>**07 · Constellation HUD**<br>Interactive starfield network<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-07-constellation-hud.zip) | ![Liquid Metal](docs/screenshots/08-liquid-metal.png)<br>**08 · Liquid Metal**<br>Mercury fluid background, audio visualizer<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-08-liquid-metal.zip) | ![Hyperspace Warp](docs/screenshots/09-hyperspace-warp.png)<br>**09 · Hyperspace Warp**<br>3D warp-speed particle tunnel<br>[Download](https://github.com/pablofdevv/zyra-loading-screens/releases/latest/download/zyra-loading-09-hyperspace-warp.zip) |

## Installation

1. Download the ZIP of the screen you want (see above) and unzip it into your server's `resources` folder. You can also copy its folder from `screens/` if you cloned the repo.
2. Add it to `server.cfg`, using the folder name:

   ```cfg
   ensure zyra-loading-03-minimal-slate
   ```

3. Restart the server, or run `refresh` and `ensure zyra-loading-03-minimal-slate` from the console.

Only one loading screen can be active at a time, so keep a single `ensure` line.

## Configuration

Edit `config.js` inside the screen you use:

- Server name, slogan and logo
- Playlist (MP3 URLs and track info)
- Discord, website and social links
- Rules and news cards

## Structure

```
screens/
  zyra-loading-01-cyberpunk-synthwave/
  zyra-loading-02-neo-glassmorphism/
  ...
  zyra-loading-09-hyperspace-warp/
    index.html
    config.js        branding, playlist, links
    fxmanifest.lua
    assets/
docs/screenshots/    previews used in this README
```

Every folder under `screens/` is an independent FiveM resource with its own `fxmanifest.lua` and `README.md`.

## Preview in the browser

Each screen is a static page, so you can open it without FiveM:

```bash
cd screens/zyra-loading-03-minimal-slate
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Stack

HTML · CSS · JavaScript · Canvas · FiveM NUI (Lua manifest)

## License

Open code, resale prohibited. You may modify and use these resources on your own FiveM servers. Selling, reselling or distributing them commercially (Tebex, Discord or any other platform) is not allowed.

Created by Zyra Store.
