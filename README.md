# Self-Study Map

A calm, minimal daily study & routine tracker that runs entirely in your browser.
Built for **kids, students and adults** — pick a preset, follow the day, and keep a gentle record of sleep, screen-time blocks, goals and places.

**Live (English):** https://dive-buddy-agentic-web.github.io/self-study-map/
**한국어 버전:** https://dive-buddy-agentic-web.github.io/self-study-map/ko.html

---

## What's inside

| File | Description |
| --- | --- |
| `index.html` | English **Self-Study Map** — presets: Kids · Student · Adult |
| `ko.html` | Korean **방학 하루 체크표** with an `EN` link at the top |

No build step, no dependencies, no CDN. Just open the file in any modern browser.

## Features

- **4 tabs** — Today · Calendar · Goals & Places · Setup
- **3 ready-made presets** — switching a preset applies the schedule, target wake time, target bedtime and block limit in one tap
  - **Kids** — Math · English · Science · Taekwondo / Sports · Piano · Reading · 3 screen-time blocks · bedtime 22:30
  - **Student** — Deep Study Block 1 & 2 · Practice / Problem Sets · Review & Notes · Exercise · Break / Screen-Time blocks · bedtime 23:30
  - **Adult** — Morning Routine · Deep Work / Study · Skill Practice · Reading / Language · Workout · Evening Reset · bedtime 23:00
- **Today** — date navigation (`M/D (Day)`), daily progress bar, checklist with category dots, **Wake & Sleep Tracker** with automatic sleep-length calculation, **Focus / Screen-Time Blocks** with a running total and limit warning, one-line reflection with auto-save
- **Calendar** — monthly view with a completion % and a green (100%) / amber (in progress) dot for each day; tap a date to jump straight to that day
- **Goals & Places** — add, check off and delete places to visit, learning goals and bucket-list ideas
- **Setup** — preset picker, title, target wake / bedtime, daily block limit, add / delete / reset schedule items, **Data Backup** (export & import JSON)
- **Light & dark mode** — follows your system theme automatically
- **Fully offline** — zero external network requests; all state is saved key by key in `localStorage` (`ssm:*`)

## Privacy

There is no account, no analytics, no tracking and no server. Everything you type stays in your browser on your device. Use **Setup → Data Backup** to export a JSON backup before changing devices or clearing browser data.

## Run locally

```bash
git clone https://github.com/dive-buddy-agentic-web/self-study-map.git
cd self-study-map
open index.html        # macOS  (or double-click the file)
# xdg-open index.html  # Linux
# start index.html     # Windows
```

## Etsy edition

The same app is available as a downloadable offline pack (single HTML file + Quick Start Guide PDF) from **SeasonpickCo** on Etsy: https://seasonpickco.etsy.com

## License

© SeasonpickCo by jenn. Free for personal use — please don't resell or redistribute the files as-is.
