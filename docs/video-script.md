# NirapodRx: 3-minute video script

Follows the rulebook §3.3 time plan exactly. Speak at about 140 words per minute. Record the screen with the live prototype (OBS or Loom), with the presenter's face in a corner.
Rulebook §7.2: if any image or video is made fully by AI, label it on screen.

| Time | Section (rulebook) | On screen | Voice-over |
|---|---|---|---|
| 0:00–0:30 | **Introduction**: team, product, problem | Team on camera, then a real local pharmacy photo (your own) | "We're Team TwinLogic, and this is **NirapodRx**. In Bangladesh, the corner pharmacy is the real doctor. There are about two lakh of them, and they're where most families go first. But a dispenser with no training reads a handwritten prescription against thirty thousand look-alike brand names. And around half of all antibiotics in Dhaka are sold without any prescription at all. That means wrong medicines, wrong doses, and superbugs that no antibiotic can kill." |
| 0:30–1:15 | **How it works** (user flow) | Live prototype: Home → Scan → decoding steps → Result | "NirapodRx is an AI copilot for the pharmacy. The shopkeeper snaps the prescription. Our engine cleans the image, reads each handwritten line in Bangla or English, and matches it to the right Bangladeshi brand and generic. It checks dose and strength and gives each line a confidence score. Here it caught a real danger: two macrolide antibiotics on one prescription. It tells the dispenser to call the doctor first. Then it bills, sends the patient a Bangla dose card by SMS, and updates stock." |
| 1:15–1:45 | How it works (business features) | Stock screen → Insights screen | "Why will shopkeepers use it every day? Because it makes them money. It warns about stock before it expires, forecasts demand and reorders from the distributor in one tap. Shops that sell antibiotics responsibly earn a Safe Pharmacy badge that brings in customers." |
| 1:45–2:25 | **Tech / architecture** | Architecture diagram from slide 5 | "This is not a ChatGPT wrapper. The client is a Next.js app that works offline. The backend is FastAPI on PostgreSQL. Our own pipeline segments the prescription, uses a vision model to read each line, then our fuzzy matcher checks it against the DGDA brand database. A rule engine built on the WHO AWaRe antibiotic classes runs the safety checks, and a forecasting model handles stock. Every scan we confirm grows our own dataset of Bangladeshi handwritten prescriptions. That dataset is our moat." |
| 2:25–2:45 | **UN SDG** | Slide 6 indicator table | "We target **SDG Target 3.d** on health risk reduction, including antimicrobial resistance, and **3.8** on safe, quality medicines. We measure them directly: the share of antibiotics sold with a valid prescription, the Watch-group share, errors caught, and expired stock avoided." |
| 2:45–3:00 | **Future plan** | Slide 7 roadmap | "Shops pay ৳499 a month, and pharma companies and public-health agencies pay for anonymised area insights. We pilot in Savar this December, grow through distributors' sales reps, and aim for ten thousand pharmacies in three years. NirapodRx: safe medicine at every corner pharmacy." |

**Word count check:** about 420 words, so about 3:00 at a steady pace. Rehearse with a timer, and if you run long, cut from 1:15–1:45 first.

## Shot list
1. 5 seconds of a real neighbourhood pharmacy (film your own, with the owner's permission).
2. Close-up of a real handwritten prescription. Blur the patient and doctor names.
3. Screen recording of the prototype on a phone-sized window (Chrome DevTools → iPhone 12).
4. Slides 5, 6 and 7 as full-screen stills.
5. End card: GitHub link and prototype link.

Upload to YouTube as **Unlisted**, titled "NirapodRx | Aethermind 2026 | Medical & Healthcare".
