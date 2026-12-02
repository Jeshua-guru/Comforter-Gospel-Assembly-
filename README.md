# Comforter Gospel Assembly — Official Landing Page

**"Behold The Lamb of God"** — John 1:29

Single-file, mobile-first landing page for Comforter Gospel Assembly,
23 Adekunle Bombata Street, Ikorodu, Lagos, Nigeria.

<p align="center">
  <img src="https://z-cdn-media.chatglm.cn/files/da19b409-fd32-487a-aa39-431949c1ed75.png?auth_key=1896210476-ae2ceff4f71948d291b4f8c8ce0c5f4a-0-0a4a7c600e311a6d81edc9c194ca2e39" alt="Comforter Gospel Assembly badge" width="180">
</p>

## Features

- **Live service clock (Africa/Lagos)** — detects which gathering is happening right now, counts down to the next one, and computes Power Night as the actual last Friday of the month.
- **Weekly schedule cards** — Sun 9:00 AM · Mon 11:00 PM–12:00 AM (Network Prayers) · Tue 6:00–7:00 PM (Bible Study) · Wed 8:00–10:00 AM ("He Has Done It Before") · Power Night, last Friday 11:00 PM.
- **Dual-purpose form** — "Reserve a Seat" / "Prayer Request" modes with inline validation and personalized confirmations.
- **Program spotlights** — Wednesday encounter and Power Night (day & night panels) with live next-date chips.
- **Location & contact** — embedded map, exact Google Maps pin link, copy-address button, WhatsApp / phone / email.
- **Socials** — Facebook, TikTok, YouTube.
- **Logo** — the exact church logo image loads in the header, hero badge, footer and favicon, with a self-healing fallback chain (CDN link → local `cga-logo.png` → drawn badge).

## Service Schedule

| Day | Gathering | Time |
| --- | --- | --- |
| Sundays | Celebration & Worship Service | 9:00 AM |
| Mondays | Network Prayers | 11:00 PM – 12:00 AM |
| Tuesdays | Bible Study | 6:00 PM – 7:00 PM |
| Wednesdays | "He Has Done It Before" (Morning Prophetic & Prayer Session) | 8:00 AM – 10:00 AM |
| Last Friday monthly | Power Night (Overnight Breakthrough Vigil) | 11:00 PM |

## Run it

Everything lives in a single `index.html` — no build step.

- **Locally:** open `index.html` in any browser.
- **Publish with GitHub Pages:** Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save.
  The site will go live at `https://jeshua-guru.github.io/Comforter-Gospel-Assembly-/`.

## Logo / icon

The page favicon and every logo slot use the church's exact logo image, referenced by URL.
For a fully self-contained site, save that image as `cga-logo.png` in this folder — the
built-in fallback chain picks it up automatically. To make the browser-tab icon permanent,
update the `<link rel="icon">` line in `index.html` to point to `cga-logo.png`.

## Contact

- 23 Adekunle Bombata Street, Ikorodu, Lagos, Nigeria
- Phone / WhatsApp: +234 802 345 6789
- Email: comfortergospelassembly@gmail.com
- Facebook: facebook.com/profile.php?id=61566325597515
- TikTok: tiktok.com/@comfortergospelassembly
- YouTube: youtube.com/@ComforterGospelAssembly
