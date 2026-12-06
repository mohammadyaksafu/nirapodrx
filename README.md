# NirapodRx

**Safe medicine at every corner pharmacy.** (নিরাপদ ওষুধ, প্রতিটি ফার্মেসিতে)

An AI copilot for Bangladesh's ~2 lakh retail pharmacies. It reads handwritten prescriptions, matches them to the right Bangladeshi brand and generic, flags unsafe antibiotic sales and dosing errors, and runs the shop's stock, expiry and reorders.

- **Category:** Medical & Healthcare, Aethermind 2026 (BUCC)
- **UN SDG:** Target **3.d** (health-risk reduction, incl. antimicrobial resistance, indicator 3.d.2). Secondary: **3.8** (access to safe, quality medicines)
- **Live prototype:** https://mohammadyaksafu.github.io/nirapodrx/
- **Pitch deck:** https://drive.google.com/file/d/1n9OsFcBJjxloUA0xAcbjgpiVcbLZ-XLn/view?usp=sharing
- **Video:** https://youtu.be/YkAUTBQivPc

## Round 1 status
This repository currently contains **only the static frontend mockup and documentation**, as required by rulebook §5.3. All on-screen data is simulated. Backend, database and AI code will be written during the official build window (11–20 Dec 2026).

| Path | What |
|---|---|
| `index.html` | Static clickable prototype (Home, Scan Rx, Result, Stock, Insights; English/Bangla toggle) |
| `docs/pitch-deck.html` / `.pdf` | 7-slide pitch deck / Lean Canvas |
| `docs/video-script.md` | 3-minute video script that follows the rulebook time plan |
| `docs/strategy.md` | Research, business model, Q&A prep, 10-day build plan |

## Planned architecture (build phase)
`Next.js PWA` → `FastAPI` → `PostgreSQL`
Rx engine: OpenCV preprocessing → line segmentation → vision-language line reading → fuzzy matching against the DGDA brand/generic database → confidence gating
Safety engine: WHO AWaRe antibiotic classes, duplicate-class detection, dose limits, interactions
Forecasting: gradient-boosted demand model for reorder and expiry

## Run locally
Open `index.html` in a browser. No build step is needed.

## AI and third-party tool disclosure (rulebook §7.2)
- Prototype HTML/CSS/JS, the deck and the docs were drafted with the help of **Claude (Anthropic)** and reviewed and edited by the team.
- Fonts: Google Fonts (Inter, Hind Siliguri).
- The prescription shown in the mockup is a typed sample, not a real patient record.
- Any AI-generated image or video in our submission will be labelled.

## License
MIT (see `LICENSE`). The team keeps full ownership of the product.
