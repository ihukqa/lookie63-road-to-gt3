# Lookie63 — Road to GT3

A free website following the **Lookie63** channel — a Kenyan car creator's
road to a Porsche 911 GT3
(YouTube ~100K subscribers, Instagram [@lookie63s_ke](https://www.instagram.com/lookie63s_ke) ~540K).

The site follows Lookie's journey flipping cheap cars to afford a **Porsche 911 GT3**:
the cars from each episode, the story of each flip, and a blog per episode —
plus a way to sell the very cars from the episodes.

## Plan A

Built **free** by [Brand ihukqa](https://hirbo-portfolio-ihukqas-projects.vercel.app),
in exchange for Lookie featuring Brand ihukqa on his YouTube and/or Instagram.
This repository is **public and free for everyone** — reuse it, learn from it,
or adapt it for your own road to your own GT3.

## The journey so far

- **Lexy** — the Subaru Forester SF5, bought for KES 350,000, rebuilt and flipped.
- **E63** — the **white** Mercedes-AMG E63, wrecked, then brought back to its first start and first drive.
- **The GT3** — the goal. 2026 Porsche 911 GT3, base MSRP **$235,800**
  (indicative ≈ **KES 30.4M**). Earned, not bought.

## The site (v6 — round-3 checker fixes, 15 Dec 2026)

A single static site — `index.html` plus car photography under `assets/`.
No build step, no server, no database. Open `index.html` in a browser and it runs.
Dark only (volcanic black) — no light theme anywhere.

- Showroom: cars in a row on a dim hexagon floor — tap a car and it steps into
  the light while the rest fades to blurry black-and-white; tap again to open its story.
- Scroll-drive sequence on the homepage: Lexy drives, becomes the E63, becomes
  the GT3, and the GT3 drives away leaving dust.
- GT3 configurator (Power / Aero / Colours / Wheels / Interior / Finish) with a
  live price from the $235,800 base. Each paint colour is a separately rendered
  image of the same GT3 — a real paint change, never a filter tint. The Finish
  step ends in the donate flow, never a checkout.
- Episode blogs are written articles with genuine episode stills where they
  exist (YouTube thumbnails, labelled). Where no genuine still exists, the stage
  is described in words — never a wrong car passed off as the real one.
- "Sell your car to Lookie" — dead cars at a good deal, via WhatsApp/Instagram DM.
- Footer: *Designed and built by ihukqa* (only "ihukqa" is the link).
- Name is "Lookie" everywhere on the site. Tagline is "Road to GT3" (no "the").

## Images — what is real and what is rendered

- `lexy.webp` — the real finished Lexy (World Rally Blue, gold rims), photographed being washed.
- `lexy-cut.png` — clean studio render of a same-model Forester SF5 in World Rally Blue with gold wheels (v4: replaces the v3 cut-out — wrong angle, magenta background, water droplets; v6: windshield sheen flattened to flat dark grey to match the side windows). True transparent background, no reflections.
- `e63-bought.jpg`, `e63-start.jpg`, `e63-drive.jpg`, `lexy-reveal.jpg`,
  `bentley-crashed.jpg` — genuine YouTube thumbnails (maxres) from the channel's
  own episode videos, used to link back to the episodes. Faces are blurred in
  the image files (24 Dec 2026 — thumbnails retained with faces covered, per
  Hirbo's order).
- `e63-white.webp` — clean studio render of a same-model E63 in white (v4: replaces the v3 cut-out — a building reflected in the side windows). True transparent background, no reflections. The real car is verified white in the start-attempt and first-drive episode stills.
- `gt3-{white,red,blue,yellow,green}.webp` — one GT3 studio photo repainted into
  five distinct colours (Guards Red, Shark Blue, Racing Yellow, Python Green,
  White). Each is a separate rendered image, verified by screenshot.
- `gt3.jpg` — dark studio GT3 photo, used for the manifesto blog and home scene.

## Live

Deployed on Vercel: https://lookie63-road-to-gt3-ihukqas-projects.vercel.app
(pending — see `../PUBLISH-STATUS.md`; the v3 deploy is blocked on image uploads,
same 128 KiB argv cap as v2. `index.html` v3 and `assets/e63-white.webp` are
already uploaded to Vercel; the other 12 assets still need the github.com web-UI
route or another path past the cap.)
