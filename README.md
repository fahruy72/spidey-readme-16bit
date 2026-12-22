<p align="center">
  <img src="./assets/banner-main.svg" alt="16-bit Spider-Man animated GitHub profile banner" width="100%" />
</p>

<h1 align="center">spidey-readme-16bit</h1>

<p align="center">
  Animated 16-bit Spider-Man GitHub profile banner built with pure SVG, CSS animations, and a Vercel endpoint for real-time clock and repo stats.
</p>

<p align="center">
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/fahruy72/spidey-readme-16bit">
    <img src="https://vercel.com/button" alt="Deploy with Vercel" />
  </a>
</p>

## What's inside

- **25-second two-scene loop** (`assets/banner-main.svg`): starts with an upside-down swinging Spider-Man and a `HELLO!` bubble, shoots a full-screen `THWIP!` web transition, and switches into a 5-act 16-bit action sequence.
- **No JS in SVG**: everything runs on CSS keyframes and SMIL so GitHub renders it natively.
- **Dynamic Vercel endpoint** (`api/banner.js`): injects live `UTC+7` time/date, status (`LAB: ACTIVE`, `NIGHT OWL`, `SLEEPING...`), and a `HI` score based on your public repos and stars.
- **Matching avatar**: `assets/avatar-spiderman.png` (`512x512`).

## Setup

1. Fork this repo or click **Deploy with Vercel** above.
2. Point your `<username>/<username>/README.md` to your Vercel URL:

```html
<p align="center">
  <img src="https://YOUR-VERCEL-URL.vercel.app/banner?user=YOUR_GITHUB_USERNAME" width="100%" />
</p>
```

If you don't need the live clock/stats, copy `assets/banner-main.svg` into your profile repo and embed it directly:

```html
<p align="center">
  <img src="./assets/banner-main.svg" width="100%" />
</p>
```

---

Built by [fahruy72](https://github.com/fahruy72).
