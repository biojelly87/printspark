# PrintSpark — Personalized Printable Workbooks for Kids

**20-page printable workbooks · Unlimited generations forever for $1.99 one-time.**

Live site: https://printspark.site/ · ReadSpark: https://printspark.site/read/

PrintSpark is a working single-page app. Pick a child's name, age, theme, pack type and paper size and page 1 of a 20-page workbook renders instantly as a real, print-ready page (US Letter or A4).

- **Free preview:** page 1 is always free and live.
- **Founder Pass ($1.99, Early-Bird Launch Price):** unlimited 20-page printable workbooks — 80 unique workbooks across 4 ages × 5 themes × 4 packs (1,600+ printable pages), plus unlimited custom names — lifetime unlimited template workbook generations, no subscription. Includes all current & future template themes (Ages 3–9 / Pre-K to Grade 3) — zero API cost, no subscription. Optional future AI custom illustration packs sold separately.
- **Unlock in demo mode:** completing the validation checkout modal, pressing "Test / Download Full 20-page (demo)" in the pre-launch admin panel, or opening `?founder=1` generates the real 20-page workbook (print-ready, "Print all 20 pages").

## What's inside

- `index.html` — the whole app: no server, no build step, no backend.
- **Themes:** Dinosaurs, Space, Ocean, Cute Animals, Fairy Tales (each with its own palette and line-art SVG icon set).
- **Packs:** Math & Counting, Sight Words & Tracing, Cut & Play Mini Cards, Mixed Fun Pack.
- **Ages:** 3–4, 5–6, 7–8, 8–9 (Grade 3) — counting range, tracing, sight words, arithmetic, vocabulary and puzzles adapt to the age picked. Grade 3 covers multiplication and division facts, two-digit addition and subtraction with regrouping, word problems, Grade 3 vocabulary and sentence completion.
- **Tracing style:** soft solid light-gray letters (`#bfc6cf`) — no dotted outline letters — on the preview page, hero mockup, locked thumbnails and print output.
- **20-page workbook generator:** page 1 cover-activity, name writing, tracing, addition, subtraction, multiplication, division, word problems, missing numbers, sight words, word hunts, fill-in-the-blanks, sentence tracing, writing, scissor skills, cut-and-play flashcards, matching pairs, puzzles, review, color by number and a certificate.
- **Paper:** US Letter (8.5 × 11 in) and A4 (210 × 297 mm), with `@page` rules so "Test Print Sample Page" prints page 1 alone at the exact paper size and "Print all 20 pages" prints the full workbook, one page per sheet.
- **Legal footer:** `Privacy Policy` and `Terms of Service` modals (last updated 2026-12-24) plus `Support: kkrpost87@gmail.com`, linked from the footer and the checkout modal.

## Checkout & validation mode

- `CHECKOUT_CONFIG = { creemUrl: 'https://www.creem.io/product/prod_39SW5moWkfyzRfxHlHTAYV' }` — live Creem payment link for the $1.99 Founder Pass (Return URL `https://printspark.site/?founder=1`). Every `$1.99 Founder Pass` button opens Creem checkout directly. While empty, the validation modal runs (demo mode).
- `read/index.html` (ReadSpark) uses `CHECKOUT_CONFIG = { creemUrl: 'https://www.creem.io/product/prod_4872VYJ2LH2MmAhryIWp1O' }` — live Creem payment link for the ReadSpark $1.99 Founder Pass (Return URL `https://printspark.site/read/?founder=1`).
- Validation checkout never asks for card details and processes no payment. Submitting an email stores a reservation in the visitor's browser (`localStorage: printspark_leads`), unlocks the 20-page workbook demo for the session, and shows a launch-alert confirmation with a free first-pack coupon code (`PRESPARK-FREE`). The footer's "Pre-launch admin" opens the local lead list with CSV export (`PrintSparkAdmin.exportCsv()`, `PrintSparkAdmin.getLeads()`).

Pricing shown: Founder Pass **$1.99** (one-time, Early-Bird Launch Price · Lifetime Unlimited Template Workbooks · No Subscription).
