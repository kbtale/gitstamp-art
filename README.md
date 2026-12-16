<div align="center">

<a href="https://gitstamp.carlosblog.com">
  <img src="https://gitstamp.carlosblog.com/logo.png" width="72" height="72" alt="GitStamp logo" />
</a>

# gitstamp-art

**GitHub contribution graph art for [@kbtale](https://github.com/kbtale) (2025, 2024, 2023, 2022, 2021, 2020, 2018), maintained by [GitStamp](https://gitstamp.carlosblog.com).**

[![Profile](https://img.shields.io/badge/Profile-%40kbtale-0d1117?style=for-the-badge&logo=github&logoColor=39d353)](https://github.com/kbtale)
[![Grid](https://img.shields.io/badge/Grid-7%20x%209-161b22?style=for-the-badge&labelColor=0d1117)](https://gitstamp.carlosblog.com)
[![Sync](https://img.shields.io/badge/Sync-Static%20Calendar-161b22?style=for-the-badge&labelColor=0d1117)](https://gitstamp.carlosblog.com)

<br />

<a href="https://gitstamp.carlosblog.com">
  <img src="./preview.svg" alt="gitstamp-art contribution graph preview" width="100%" />
</a>

<br />

[![Launch GitStamp Studio](https://img.shields.io/badge/Launch-GitStamp%20Studio-26a641?style=for-the-badge&logo=github&logoColor=white)](https://gitstamp.carlosblog.com)
[![Star kbtale/gitstamp](https://img.shields.io/badge/Star-kbtale%2Fgitstamp-161b22?style=for-the-badge&logo=github&logoColor=39d353)](https://github.com/kbtale/gitstamp)

</div>

---

| Setting | Value |
| --- | --- |
| **Profile** | `@kbtale` |
| **Grid Dimensions** | `7 x 9` (63 active cells) |
| **Target Years** | 2025, 2024, 2023, 2022, 2021, 2020, 2018 |
| **Sync Schedule** | Static calendar-year render (manual dispatch only) |

---

## Want to Create Your Own Contribution Graph Art?

**[Click here to launch GitStamp Studio ->](https://gitstamp.carlosblog.com)**

- **Start in seconds (no image needed):** Type any word or handle in crisp 5x7 pixel text, pick from 300+ starter presets, or drop in your own PNG, JPG, SVG, or WebP.
- **Live profile preview:** Preview how your artwork blends with your real GitHub contributions before deploying.
- **Multi-year stamping:** Assign different designs to past calendar years while keeping the current rolling year centered automatically.
- **Safe and reversible:** Only this dedicated art repository is touched. Click **Unstamp Art** in GitStamp (or delete this repo) anytime to clear stamped commits completely.

Enjoying GitStamp? **[Star kbtale/gitstamp on GitHub](https://github.com/kbtale/gitstamp)** to support the project.

---

## Or Tell Your AI Agent to Do It

Copy and paste this prompt into your AI coding agent:

```text
Open https://gitstamp.carlosblog.com and help me create custom GitHub contribution graph art for my profile using GitStamp. Walk me through designing a crisp pixel text banner, choosing a starter preset, or converting my logo, previewing it against my real contribution graph, and deploying it to my GitHub account.
```

---

## How It Works

### 1. Multi-Year & Weekly Self-Centering
GitHub's contribution graph displays a rolling 53-week window for the current year and fixed calendar grids for past years. GitStamp stamps your configured matrix across the selected profile years (2025, 2024, 2023, 2022, 2021, 2020, 2018). Because only past calendar years are configured, `.github/workflows/render.yml` runs on `art.json` updates or manual `workflow_dispatch` without running unnecessary weekly cron jobs.

### 2. GraphQL Quartile Calibration
Before generating commits, `scripts/render.mjs` queries GitHub's GraphQL `contributionsCollection` API to read the profile's actual contribution counts and quartile thresholds. It computes the exact number of commits needed per cell to hit each green intensity level (`1` to `4`) accurately, skips rewriting history when nothing changed, and enforces a safety commit ceiling.

### 3. Clean Orphan History with `git fast-import`
Instead of appending commits forever or rewriting any of your real repositories, the renderer creates a fresh orphan branch in a single high-speed `git fast-import` stream, pushes in indexed batches, and replaces only this dedicated repo's default branch. Repository size stays minimal and clone time stays instant.

### 4. Repository Files

| File | Purpose |
| --- | --- |
| `art.json` | Stores your 7-row pixel matrix, assigned years, shading mode, and author metadata. |
| `preview.svg` | Vector snapshot of your stamped GitHub contribution graph artwork. |
| `scripts/render.mjs` | Zero-dependency Node.js renderer that calibrates quartiles and streams commits via `git fast-import`. |
| `.github/workflows/render.yml` | GitHub Actions runner that keeps the graph synced on updates or weekly schedule. |
| `README.md` | Visual summary and documentation for this repository. |

### 5. Updating or Removing Your Art
Open **[GitStamp Studio](https://gitstamp.carlosblog.com)**, sign in with GitHub to load your existing `art.json`, and edit or redeploy anytime. To remove all stamped commits from your contribution graph, click **Unstamp Art** in the Deploy panel (or delete this repository on GitHub).
