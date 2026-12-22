# SHIIIIBEEEE.DEV — Profile README Setup Guide

This workspace contains your dark, anime-inspired cybersecurity & developer GitHub Profile README plus custom local visual assets and a GitHub Actions workflow.

## Files Included

| Path | Purpose |
| --- | --- |
| `README.md` | Complete GitHub-compatible profile README |
| `assets/banner.png` | Custom panoramic dark-anime cyberpunk cloud header banner (1280×317) |
| `assets/divider.svg` | Animated orange / electric-blue / purple section separator |
| `assets/about-card.svg` | Terminal-style profile identity card (`shiiiibeeee@dev`) |
| `assets/footer.svg` | Minimal neon-horizon footer with tagline & brand mark |
| `assets/projects/*.svg` | Five crisp mockup placeholder cards (Cybersecurity, Flutter, Web Dev, AI Software, Open Source) |
| `.github/workflows/snake.yml` | GitHub Action generating dark & light contribution snakes on the `output` branch |

## 3-Minute Publish Checklist

1. **Create your special profile repository** named identically to your GitHub username (`<username>/<username>`), set it to **Public**, and upload everything in this folder (including the hidden `.github/` directory and `assets/` directory).
2. **Replace placeholders in `README.md`:**
   - Find & replace `YOUR_GITHUB_USERNAME` with your exact GitHub username (updates profile views, followers badge, stats cards, streak stats, activity graph, contribution calendar, snake animation, and trophies).
   - Find & replace `YOUR_INSTAGRAM_HANDLE` with your real Instagram handle (and change the `Add_Your_URL_Here` label on the bottom Instagram badge if desired).
   - When ready, replace the placeholder project cards in `assets/projects/` with real screenshots and wrap each image in `<a href="https://github.com/<username>/<repo>">...</a>`, or uncomment the **GitHub Repository Pin Card Templates** section.
3. **Enable the Contribution Snake workflow:**
   - On GitHub, open **Actions → Generate Contribution Snake → Run workflow** once.
   - Verify your repository has **Settings → Actions → General → Workflow permissions → Read and write permissions** enabled (also declared in `.github/workflows/snake.yml`).
   - Wait ~30 seconds for the `output` branch to be created — your snake SVG will then appear automatically in `README.md` and refresh every 12 hours.

## Reliability Notes (Public Stats Services)

All external endpoints embedded in `README.md` were tested directly when generating this profile:

- **Typing Intro:** `readme-typing-svg.demolab.com` (HTTP 200)
- **Skill Icons:** `skillicons.dev` (HTTP 200)
- **Profile Views:** `komarev.com/ghpvc` (HTTP 200)
- **Followers & Skill Badges:** `img.shields.io` (HTTP 200; custom SVG LinkedIn logo embedded as base64 data URI)
- **Stats & Top Languages:** `github-readme-stats.vercel.app` (HTTP 200 — note public instance can occasionally hit rate limits; you can fork and self-host on Vercel for free anytime)
- **Streak Stats:** `streak-stats.demolab.com` (HTTP 200 — also supports generating static SVGs via `DenverCoder1/github-readme-streak-stats@v1` in GitHub Actions)
- **Activity Graph:** `github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev` (HTTP 200 — replaced the older `.vercel.app` endpoint which currently returns 402)
- **Contribution Calendar:** `ghchart.rshah.org` (HTTP 200)
- **Trophies:** `trophy.ryglcloud.net` (HTTP 200 — community mirror of `ryo-ma/github-profile-trophy`; for guaranteed long-term uptime, fork `ryo-ma/github-profile-trophy` to Vercel and swap the domain)
