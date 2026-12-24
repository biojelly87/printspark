# PrintSpark — Personalized Printable Workbooks for Kids

**Ready in 60 seconds. $1.99 one-time · No subscription.**

Live demo: https://biojelly87.github.io/printspark/

PrintSpark is a working single-page MVP. Pick a child's name, age, theme, pack type and paper size and page 1 of a 6-page workbook renders instantly as a real, print-ready page (US Letter or A4). Pages 2–6 are shown as locked previews; the `$1.99` checkout modal runs in validation mode.

## What's inside

- `index.html` — the whole app: no server, no build step, no backend.
- **Themes:** Dinosaurs, Space, Ocean, Cute Animals, Fairy Tales (each with its own palette and line-art SVG icon set).
- **Packs:** Math & Counting, Sight Words & Tracing, Cut & Play Mini Cards, Mixed Fun Pack.
- **Ages:** 3–4, 5–6, 7–8 — counting range, tracing size and words adapt to the age picked.
- **Paper:** US Letter (8.5 × 11 in) and A4 (210 × 297 mm), with `@page` rules so "Test Print Sample Page" prints page 1 alone at the exact paper size.
- **Sales sections:** Why PrintSpark over ChatGPT, 3-step How It Works, FAQ.

## Validation mode (pre-launch)

Checkout is a pre-launch validation demo: it never asks for card details and processes no payment. Submitting an email stores a reservation locally in the visitor's browser (`localStorage: printspark_leads`) and shows a launch-alert confirmation with a free first-pack coupon code (`PRESPARK-FREE`). The footer's "Pre-launch admin" opens the local lead list with CSV export (`PrintSparkAdmin.exportCsv()`, `PrintSparkAdmin.getLeads()`).

Pricing shown: Single Pack **$1.99** (one-time) · 10-Pack Bundle **$9.99** ($0.99/pack).
