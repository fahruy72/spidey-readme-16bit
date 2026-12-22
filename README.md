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

- **25-second two-scene loop** (`assets/banner-main.svg`): starts with an upside-down swinging Spider-Man and a `HELLO!` bubble, fires a `THWIP!` web transition, and switches into a 5-act 16-bit action sequence.
- **No JS in SVG**: everything runs on CSS keyframes and SMIL so GitHub renders it natively.
- **Dynamic Vercel endpoint** (`api/banner.js`): injects live time/date, status (`LAB: ACTIVE`, `NIGHT OWL`, `SLEEPING...`), and a `HI` score based on your public repos and stars.
- **Matching avatar**: `assets/avatar-spiderman.png` (`512x512`).
- **Social preview**: `assets/social-preview.png` (`1280x640`).

## Quick setup

1. Fork this repo or click **Deploy with Vercel** above.
2. Add the banner to your `<username>/<username>/README.md`:

```html
<p align="center">
  <img src="https://YOUR-VERCEL-URL.vercel.app/banner?user=YOUR_GITHUB_USERNAME&tz=7" width="100%" />
</p>
```

If you don't need the live clock or stats, copy `assets/banner-main.svg` into your profile repo and embed it directly:

```html
<p align="center">
  <img src="./assets/banner-main.svg" width="100%" />
</p>
```

## Query parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `user` | `fahruy72` | GitHub username used to calculate the `HI` score from public repos and stars. |
| `tz` | `7` | UTC timezone offset (`-12` to `14`). Example: `0` for UTC, `-5` for EST, `7` for WIB. |
| `label` | `by_<user>` | Custom text shown on the bottom-right corner of the status bar. |

## License

MIT — see [LICENSE](LICENSE). Built by [fahruy72](https://github.com/fahruy72).
