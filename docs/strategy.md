# NirapodRx: strategy, research and build plan

## 1. Why this problem
- **Hardest category:** Medical & Healthcare. It is regulated, mistakes can be life-or-death, and the data is messy. Judges see this category as the hardest to do well.
- **Hard, still-unsolved problem:** reading *handwritten* Bangladeshi prescriptions reliably, and stopping antibiotic misuse at the pharmacy counter. Nobody in Bangladesh does either at scale, and AMR has been called a "silent pandemic".
- **Business:** the paying customer (the pharmacy) gets a selfish benefit: speed, less expiry, more stock and customers. The social impact (safe dispensing, AMR data) comes as a side effect, so adoption doesn't depend on goodwill.
- **What's new:** the combination of handwritten-Rx reading, WHO AWaRe antibiotic stewardship and pharmacy operations, plus an area-level antibiotic-use map. E-pharmacies serve consumers; we serve the 2 lakh shops.
- **Marketable:** a visible "NirapodRx Safe Pharmacy" badge, an easy story for the media ("AI that reads doctors' handwriting"), and distributor reps as a free sales channel.

The rulebook's own Healthcare example, "disconnected pharmacies / live stock", is covered too, so we stay squarely in scope.

## 2. Evidence (cite these; recheck before submission)
| Claim | Source |
|---|---|
| ~1.07 lakh licensed retail drug shops + similar number unlicensed (est.); ~2/3 of health spending is out-of-pocket, ~65% of it at drug shops | Saha & Hossain, *J Pharm Policy Pract* 2017, https://doi.org/10.1186/s40545-017-0108-8 |
| ~45% of antibiotics dispensed without Rx, +19% on dispenser "consultation"; only 36% with a registered physician's Rx (246 Dhaka pharmacies) | https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12744235/ |
| 50.9% of antibiotics bought without a registered physician's Rx (128 pharmacies, icddr,b) | https://link.springer.com/doi/10.1186/s40545-021-00342-7 |
| The National Drug Policy bans antibiotic sales without an Rx (so the law exists, but nobody enforces it) | Daily Star, https://www.thedailystar.net/frontpage/antibiotics-use-and-sale-in-bangladesh-without-prescription-continues-1853359 |
| 1.27M deaths globally linked to bacterial AMR (2019) | GRAM study, *The Lancet* 2022 |
| BD pharma market ≈ BDT 39.5–40.9k crore (~US$3.3B) MAT 2026 (IQVIA, via industry posts) | verify with an IQVIA or industry report |

Don't use the "70% of ICU deaths are from AMR" figure. It is an expert estimate, not a measured statistic, and a judge may challenge it.

## 3. Field validation: do this before 5 Dec (it carries 25% of the Round 1 score)
Visit **15–20 pharmacies** (split among teammates, 2 areas each). Ask for 10 minutes. Record answers in a Google Sheet.

1. How many prescriptions do you handle a day? How many are handwritten?
2. In the last month, did you have trouble reading one? What did you do?
3. How often do customers ask for antibiotics without a prescription? What do you do?
4. How do you track stock and expiry today? How much did you lose to expiry last year (rough ৳)?
5. Do you use any software or app now? Do you pay for it?
6. (Show the prototype.) Would this help? Which screen matters most?
7. Would you pay ৳499/month for it? If not, what price would you pay?
8. May we quote you or take a photo? (Get consent.)

Also collect **30–50 real prescription photos** with the owner's consent and names blurred. They become your Day 3–4 test set.
Put the results into slide 3's yellow box: counts, percentages and one strong quote.

## 4. Business model details
- **Shop SaaS:** Free (billing, stock) → Pro ৳499/mo. Annual plan ৳4,999.
- **Distributor commission:** 1–2% on reorders.
- **Pharma insights:** anonymised, aggregated, area-level sell-out by molecule and brand. Never patient-level data, and never shop-identifiable without consent. Minimum aggregation of 10 shops.
- **Public health:** AMR dashboards for health agencies, NGOs and donors (contracts or grants).
- **Later:** shop working-capital credit scoring with MFIs, based on digital sales history.

**Unit economics (assumptions):** ARPU ৳650/mo, serving cost ৳150/mo, CAC ৳1,200, so payback is about 2.4 months.
**Year 3:** 10,000 Pro shops ≈ ৳7.8 cr ARR SaaS, plus ৳3–5 cr data.

## 5. Risks and judge Q&A prep
| Likely question | Answer |
|---|---|
| "Isn't this just GPT-4V reading an image?" | The VLM is one step. Our value is in preprocessing, the BD brand/generic fuzzy matcher with dose-pattern parsing, confidence gating with human confirmation, the AWaRe/interaction rule engine, forecasting, and the growing labelled dataset. |
| "What if it misreads?" | Every line gets a confidence score. Low-confidence lines must be confirmed by the dispenser. We report accuracy honestly on a held-out set. It assists the dispenser and never replaces their judgement. |
| "Why would a shop refuse an antibiotic sale and lose money?" | We don't force a refusal. We show a counselling script, refer the customer, and reward good practice with the Safe badge, more customers and priority listing. Behaviour shifts through incentives, not policing. |
| "Unlicensed shops?" | Start with licensed shops. The badge and distributor channel pull unlicensed shops toward licensing over time. |
| "Data privacy?" | Patient names are dropped on the device by default. Only aggregated, anonymised data leaves the shop. Consent comes first, in line with Bangladesh's data protection rules. |
| "Medical liability / regulation?" | It is decision support, not prescribing. Medium term, align with DGDA's Model Pharmacy programme. |
| "Competition from e-pharmacies?" | They are consumer delivery businesses. We are the operating system of the shop they compete with, and we could also supply them with data. |

## 6. 10-day build plan (Dec 11–20, at least 8 commit days, every coder commits from their own account)
| Day | Deliverable |
|---|---|
| 1 | Repo structure, FastAPI + Postgres schema, auth, import the DGDA brand/generic list |
| 2 | PWA shell in Next.js (port the mockup), offline cache |
| 3 | Image preprocessing (OpenCV: deskew, denoise, crop), line segmentation |
| 4 | VLM line reader + fuzzy matcher (rapidfuzz on brand + strength + form) + dose-pattern parser ("1+0+1", "× 7d") |
| 5 | Safety engine: AWaRe table, duplicate class, max dose, top-50 interactions; Bangla counselling text |
| 6 | Billing, stock deduction, SMS dose card (sandbox SMS gateway) |
| 7 | Expiry alerts + demand forecast (LightGBM on synthetic + pilot data) |
| 8 | Area dashboard with anonymised aggregation |
| 9 | Pilot in 3 real shops; measure accuracy on 100+ held-out prescriptions |
| 10 | Bug fixes, demo script, deploy, README with accuracy table |

Demo Day slot (20 min): 8 min live demo, 5 min business, 5 min Q&A. Rehearse the 8-minute demo with a *real paper prescription* scanned live.

## 7. Submission checklist (due 5 Dec)
- [ ] Register the team by 4 Dec (2–4 undergrads, at least 1 STEM)
- [ ] Create a public GitHub repo (it must be created on or after 25 Nov 2026), MIT license, push this folder
- [ ] Enable GitHub Pages (Settings → Pages → main / root) so the prototype link is live
- [ ] Fill team names, interview numbers and links into `docs/pitch-deck.html` → export PDF → upload to Google Drive → "Anyone with the link can view"
- [ ] Record the video from `docs/video-script.md` (max 3:00) → YouTube Unlisted
- [ ] Check all 4 links in a private/incognito window
- [ ] Do **not** push any backend, database or AI code before 11 Dec, 12:00 PM
