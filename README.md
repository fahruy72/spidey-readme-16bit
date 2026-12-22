<p align="center">
  <img src="./assets/banner-main.svg" alt="16-bit Spider-Man animated GitHub profile banner" width="100%" />
</p>

<h1 align="center">spidey-readme-16bit</h1>

<p align="center">
  Animated 16-bit Spider-Man GitHub profile banner built with pure SVG, CSS keyframes, and a Vercel serverless endpoint for real-time clock, status, and repo stats.
</p>

<p align="center">
  <a href="https://github.com/fahruy72/spidey-readme-16bit/stargazers">
    <img src="https://img.shields.io/github/stars/fahruy72/spidey-readme-16bit?style=for-the-badge&color=f43f5e&labelColor=090d16" alt="GitHub Stars" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge&labelColor=090d16" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/SVG-Pure%20CSS%20%2B%20SMIL-2dd4bf?style=for-the-badge&labelColor=090d16" alt="Pure SVG + CSS" />
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/fahruy72/spidey-readme-16bit">
    <img src="https://img.shields.io/badge/Deploy-Vercel-facc15?style=for-the-badge&logo=vercel&logoColor=white&labelColor=090d16" alt="Deploy to Vercel" />
  </a>
</p>

<p align="center">
  <img src="./assets/web-divider.svg?v=3" alt="Spider-web divider" width="100%" />
</p>

## Quick Setup

### Option 1: Instant Use (Zero Deploy)

Paste this into your `<username>/<username>/README.md` and replace `YOUR_USERNAME` with your GitHub handle:

```html
<p align="center">
  <img src="https://fahruy72.vercel.app/banner?user=YOUR_USERNAME&tz=7" width="100%" />
</p>
```

### Option 2: Self-Host on Vercel

<p>
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/fahruy72/spidey-readme-16bit">
    <img src="https://vercel.com/button" alt="Deploy with Vercel" />
  </a>
</p>

1. Fork this repository or click **Deploy with Vercel** above.
2. Point your profile `README.md` to your own deployment:

```html
<p align="center">
  <img src="https://YOUR-VERCEL-URL.vercel.app/banner?user=YOUR_USERNAME&tz=7" width="100%" />
</p>
```

### Option 3: Static SVG Only

If you do not need the live clock or GitHub stats, copy `assets/banner-main.svg` into your profile repo and embed it directly:

```html
<p align="center">
  <img src="./assets/banner-main.svg" width="100%" />
</p>
```

<p align="center">
  <img src="./assets/web-divider.svg?v=3" alt="Spider-web divider" width="100%" />
</p>

## Query Parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `user` | `fahruy72` | GitHub username used to calculate the `HI` score from public repos and stars. |
| `tz` | `7` | UTC timezone offset (`-12` to `14`). Uses `WIB` when set to `7`, `UTC` at `0`, or `UTC+N` / `UTC-N`. |
| `label` | `by_<user>` | Custom text shown on the bottom-right corner of the status bar. |

Examples:

```html
<!-- US Eastern (UTC-5) with custom label -->
<img src="https://fahruy72.vercel.app/banner?user=octocat&tz=-5&label=OCTO_LAB" width="100%" />

<!-- UTC (0) -->
<img src="https://fahruy72.vercel.app/banner?user=octocat&tz=0" width="100%" />
```

<p align="center">
  <img src="./assets/web-divider.svg?v=3" alt="Spider-web divider" width="100%" />
</p>

## Animation Breakdown (25s Loop)

| Timestamp | Scene | Action |
| :--- | :--- | :--- |
| `0.0s – 4.0s` | Intro | Upside-down swinging Spider-Man with 8-bit stepped arm motion and synced `HELLO!` bubble. |
| `4.0s – 5.0s` | Transition | Scalloped cyberpunk `THWIP!` spiderweb burst across the arena. |
| `5.0s – 25.0s` | Act 1 (`PCB`) | Slingshot launch into a `-360` backflip with three chromatic Spider-Verse afterimages. |
| `5.0s – 25.0s` | Act 2 (`FAHRUY`) | High-arc ceiling pendulum web-swing. |
| `5.0s – 25.0s` | Act 3 (`ESP32`) | Bio-electric Venom Blast shattering a hovering glitch drone mid-air. |
| `5.0s – 25.0s` | Act 4 (`404`) | Inverted ceiling wall-crawl, web-pellets disabling the laser gate, and Iron-Spider 3-point slam. |
| `5.0s – 25.0s` | Act 5 (`BUG`) | Dual-wrist electro-web barrage trapping the `BUG` in a cocoon, followed by a victory flip (`+100`). |

<p align="center">
  <img src="./assets/web-divider.svg?v=3" alt="Spider-web divider" width="100%" />
</p>

## Matching 16-Bit Avatar

A matching `512x512` pixel-art profile picture is included at [`assets/avatar-spiderman.png`](./assets/avatar-spiderman.png).

<p align="center">
  <img src="./assets/avatar-spiderman.png" alt="16-bit Spider-Man avatar" width="140" />
</p>

## How It Works

1. **Zero JS inside SVG**: GitHub strips `<script>` tags from SVGs, so all motion uses CSS `@keyframes` and SMIL `<animate>` / `<animateTransform>`.
2. **Server-side injection**: `api/banner.js` reads `assets/banner-main.svg`, replaces the `HI` score, live clock/date, status (`LAB: ACTIVE`, `NIGHT OWL`, `SLEEPING...`), and bottom-right label on each request.
3. **Cache bypass**: Responses return `Cache-Control: no-cache, no-store, must-revalidate, max-age=0` so GitHub Camo fetches fresh data.

## License

MIT — see [LICENSE](./LICENSE). Built by [fahruy72](https://github.com/fahruy72).
