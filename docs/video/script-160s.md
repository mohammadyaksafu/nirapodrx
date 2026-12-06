# NirapodRx · Round 1 video (2:40) · Team TwinLogic

The final file is `NirapodRx_Aethermind2026_TwinLogic.mp4`: 1920×1080, 25 fps, **160 seconds**. That is under the 3:00 limit.

The narration is the team's own recording. We removed long pauses and sped it up evenly (×1.29) so it fits in 160 seconds, and burned English subtitles into the video.
The graphics come from `video.html`. Open `video.html?play` with `voice.m4a` next to it and click to preview with sound.

| Time | Rulebook part | Scene and on-screen data | Narration (subtitles) |
|---|---|---|---|
| 0:00–0:04 | Intro | Title card: NirapodRx, Team TwinLogic, AM26-0044, Category 2.2 | We're Team TwinLogic, and this is NirapodRx. |
| 0:04–0:11 | Intro / problem | Illustrated pharmacy, counter rising to **2,00,000+ drug shops** | In Bangladesh, the corner pharmacy is the real doctor. There are about 2 lakh of them, and they're where most families go first. |
| 0:11–0:17 | Problem | Handwritten prescription (names blurred), **30,000+ look-alike brands**, look-alike drug pairs | But an untrained dispenser reads a handwritten prescription against 30,000 look-alike brand names. |
| 0:17–0:23 | Problem | Donut chart filling to **~50%** of antibiotics sold without a prescription (45–51%; PMC12744235, icddr,b) | Around half of all antibiotics in Dhaka are sold without any prescription at all. |
| 0:23–0:28 | Problem | Wrong medicine, wrong dose, superbugs: **1.27M AMR deaths a year** (Lancet GRAM 2022) | That means wrong medicines, wrong doses, and superbugs no antibiotic can kill. |
| 0:28–0:31 | Solution | Reveal: an AI copilot for the pharmacy counter | NirapodRx is an AI copilot for the pharmacy. |
| 0:31–0:48 | How it works | Real prototype screens: scan animation, 5-step pipeline, **96% confidence** bar | The shopkeeper snaps the prescription. Our engine cleans the image, reads each line in Bangla or English, matches the brand and generic, checks dose and strength, and gives a confidence score. |
| 0:48–0:57 | How it works | **Safety alert**: two macrolides (WHO Watch), "Call the doctor first" | Here it caught a real danger: two macrolide antibiotics on one prescription. It tells the dispenser to call the doctor first. |
| 0:57–1:03 | How it works | Bill, Bangla SMS dose card, stock update | Then it bills, sends the patient a Bangla dose card by SMS, and updates stock. |
| 1:03–1:19 | Why shops use it | Stock and Insights screens: expiry warnings, forecast chart, one-tap reorder, Safe Pharmacy badge | Why will shopkeepers use it every day? Because it makes them money… |
| 1:19–1:22 | Tech | "Not a ~~ChatGPT wrapper~~" | This is not a ChatGPT wrapper. |
| 1:22–1:48 | Tech | Architecture builds step by step: Next.js PWA, FastAPI, PostgreSQL, then segmentation, vision model, fuzzy match against the DGDA database, WHO AWaRe rule engine, forecasting | The client is a Next.js app that works offline… a forecasting model handles stock. |
| 1:48–1:56 | Tech | Data flywheel: scan, confirm, labelled data, better model; **5,000 labelled Rx** pilot target | Every scan we confirm grows our own dataset… That dataset is our moat. |
| 1:56–2:06 | SDG | **Target 3.d** (primary) and **3.8** (secondary) cards | We target SDG Target 3.d… and 3.8 on safe, quality medicines. |
| 2:06–2:17 | SDG | KPIs: **≥70%** antibiotics sold with a valid Rx, **−15%** Watch-group share, errors caught per 1,000 Rx, **−50%** expired stock | We measure them directly… |
| 2:17–2:25 | Future / business | **৳499/month** SaaS, **৳10–30 lakh/yr** data contracts, ARPU ৳650, 77% margin, 2.4-month payback, 10× LTV:CAC | Shops pay ৳499 a month, and pharma and public-health agencies pay for anonymised area insights. |
| 2:25–2:34 | Future plan | Roadmap: Savar pilot (Jan 2027), distributor reps (1,000 shops), **10,000 pharmacies** in 3 years | We pilot in Savar in January, grow through distributors' sales reps, and aim for 10,000 pharmacies in three years. |
| 2:34–2:40 | Close | End card: tagline, prototype and GitHub links, AI-assistance label | NirapodRx: safe medicine at every corner pharmacy. |

## YouTube upload
- **Title:** `NirapodRx | Aethermind 2026 | Medical & Healthcare | Team TwinLogic`
- **Visibility:** Unlisted
- **Description:**
  NirapodRx is an AI copilot for Bangladesh's corner pharmacies. It reads handwritten prescriptions, catches dangerous antibiotic errors, and runs stock and expiry. Built for SDG 3.d (AMR) and 3.8 (safe medicines).
  Prototype: https://mohammadyaksafu.github.io/nirapodrx/
  Code: https://github.com/mohammadyaksafu/nirapodrx
  Motion graphics were created with AI assistance (Claude). Narration is by the team. The prescription and shop shown are illustrations.
