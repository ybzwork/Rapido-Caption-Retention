# 🏍️ Improving Rapido for Drivers (Captains): Product Case Study

> **How might Rapido keep captains earning more and staying longer in tier-2 cities like Nagpur?**

**Author:** Harsh Sanjay Mishra · **Date:** Dec 2026 · **Type:** Independent product case study
**Tools:** Google Sheets · Figma · Notion · Primary research

> ⚠️ **Note:** Market and earnings figures are **assumption-based guesstimates** with the logic shown, not company data. Replace the `[ ]` placeholders with your own research findings.

---

## 📌 TL;DR

| | |
|---|---|
| **Problem** | Captains lose income to **idle time** and **earnings opacity**, which pushes them to churn or multi-home. |
| **Insight** | A captain online for 9 hrs is on a trip only ~3.3 hrs (~37% utilisation). Even a small cut in idle time is a large income jump. |
| **Solution** | **Earn Meter** (earnings transparency), **Smart Zones** (demand-based positioning), **Shift Planner** (flexible work for part-timers). |
| **Impact (hypothesis)** | ~15% less idle time → **~+₹2,000/month (~22%)** net earnings per captain. |
| **North Star** | Weekly active driver hours |

---

## 🧭 Approach

```mermaid
flowchart LR
    A[Driver research] --> B[Segments]
    B --> C[Pain points]
    C --> D[Market sizing]
    D --> E[Competitors & differentiation]
    E --> F[Solutions + RICE]
    F --> G[GTM plan]
    G --> H[Metrics & impact hypothesis]
```

---

## 1. Context & Goal

Rapido's supply side (captains) decides service quality, wait times and growth. In tier-2 cities, supply is thin and captains easily switch between apps.

**Goal:** Increase captain **retention and earnings per hour**, which in turn improves rider wait times and platform GMV.

---

## 2. User Research

**Method:** Interviews with **[X] captains in Nagpur** (bike-taxi, auto, cab) plus analysis of **[X] Play Store reviews**.

**Core questions asked**
1. How many hours are you online vs. actually on a trip?
2. How do you decide where to wait for rides?
3. Do you know what you will earn before you finish a day?
4. What makes you switch to or from another app?
5. What worries you most on the job (safety, cancellations, fuel, support)?

**Key findings** *(replace with your real interview insights)*
- 💬 *"[Quote from captain]"*: [theme]
- 💬 *"[Quote from captain]"*: [theme]
- 💬 *"[Quote from captain]"*: [theme]

### Captain segments

| Segment | Profile | What they want |
|---|---|---|
| **Full-time bike-taxi** | 8-10 hrs/day, main income | Steady rides, high ₹/hr |
| **Part-time / student** | 3-5 hrs, around classes or a job | Flexibility, predictable slots |
| **Auto-rickshaw** | Experienced, owns or rents vehicle | Fair fees, fewer cancellations |
| **Cab owner-driver** | Higher costs (EMI, fuel) | Net profit visibility, long trips |

---

## 3. Pain Points *(hypotheses, validate with interviews)*

| Pain point | Segments hit | Severity |
|---|---|---|
| High **idle time**, unsure where demand is | All | 🔴 High |
| **Earnings opacity**: unclear fee, incentive and net earnings | Full-time, Auto | 🔴 High |
| Rigid hours; hard to plan around classes or work | Part-time | 🟠 Medium |
| Night-time safety concerns | Part-time, Women captains | 🟠 Medium |
| Cancellations and unpaid dead km | Bike-taxi, Auto | 🟠 Medium |
| Slow support resolution | All | 🟡 Low-Med |

---

## 4. Market Sizing (Nagpur, bottom-up guesstimate)

| Step | Assumption | Value |
|---|---|---|
| Urban population | ~3.0M | 3.0M |
| Adults (18+) | 70% | 2.1M |
| Monthly ride-hailing users | 15% of adults | ~315K |
| Rides per user per month | 4 | ~1.26M/month (~42K/day) |
| Average fare (bike/auto/cab mix) | ₹70 | |
| **TAM**: ride-hailing GMV | 42K × ₹70 × 365 | **≈ ₹107 Cr/year** |
| **SAM**: bike-taxi + auto share | 60% of TAM | **≈ ₹64 Cr/year** |
| **SOM**: Rapido target share in 24 months | 20% of SAM | **≈ ₹13 Cr/year** |

**Supply cross-check:** SOM ≈ 5,000 rides/day. At ~12 rides per captain per day, that needs **~420 active captains**.

---

## 5. Competitive Landscape & Differentiation

*(Verify current pricing and model details before publishing.)*

| Player | Captain-side model | Gap / opportunity |
|---|---|---|
| **Rapido** | Bike-taxi led; flexible fee models | Strong supply base; earnings clarity can improve |
| **Ola** | Commission and incentive based | Driver trust and support concerns |
| **Uber** | Commission, strong cab base | Weaker in bike-taxi and tier-2 autos |
| **inDrive** | Fare negotiation | Unpredictable earnings |
| **Namma Yatri** | Low or zero-commission, subscription-style | Limited city coverage |

**Differentiation for Rapido:** the captain app that **helps you earn more per hour**, not just one that finds rides. It combines transparent earnings, demand guidance and flexible shifts, with Hindi/Marathi support.

---

## 6. Driver Unit Economics (illustrative bike-taxi captain)

| Item | Per month |
|---|---|
| Rides (10/day × 25 days) at ₹60 avg fare | ₹15,000 |
| Fuel (60 km/day at ₹105/L, 45 km/L) | − ₹3,500 |
| Maintenance | − ₹1,000 |
| Platform fee (assumed ~10%) | − ₹1,500 |
| **Net earnings** | **≈ ₹9,000** |
| Online hours (9 hrs × 25 days) | 225 hrs |
| **Net ₹/hour** | **≈ ₹40** |

**Utilisation:** 10 rides × ~20 min ≈ 3.3 hrs on trip out of 9 hrs online → **~37% utilised, ~5.7 hrs idle/day**.

---

## 7. Solutions & Prioritisation (RICE)

| Feature | Reach % | Impact (0.25-3) | Confidence | Effort (person-months) | **RICE** |
|---|---|---|---|---|---|
| **1. Earn Meter**: live earnings, daily goal, fee breakdown | 90 | 1 | 80% | 1 | **72** |
| **2. Smart Zones**: demand heatmap and "move here" nudges | 80 | 2 | 60% | 3 | **32** |
| **3. Shift Planner**: preferred slots plus targeted incentives | 40 | 2 | 50% | 2 | **20** |
| 4. Night Safety Mode: share trip, SOS, safe zones | 20 | 1.5 | 70% | 2 | 10.5 |

**Decision:** build 1-3 first; Night Safety Mode is a fast-follow for women and part-time captains.

### Feature spec snapshot

**Earn Meter**
- *As a captain, I want to see today's earnings versus my goal and exactly what was deducted, so I can trust the platform and plan my hours.*
- Shows: gross, fee, net, ₹/hr, hours to reach goal.

**Smart Zones**
- *As a captain, I want to know where rides are likely in the next 30 minutes, so I spend less time idle.*
- Shows: heatmap, "high demand nearby" nudge, expected wait time.

**Shift Planner**
- *As a part-time captain, I want to pick slots that fit my classes and get guaranteed-demand alerts for them.*

📐 **Wireframes:** `[add Figma link or images in /wireframes]`

---

## 8. Go-to-Market (captain onboarding in Nagpur)

| Phase | Actions |
|---|---|
| **Seed (0-30 days)** | Focus on 3 zones (e.g., Sitabuldi, Dharampeth, Wardha Road). Reach captains at auto and bike stands, petrol pumps and tea stalls. |
| **Activate** | Onboarding in Hindi/Marathi, first-ride within 48 hrs, "first 10 rides" bonus. |
| **Referral loop** | Captain-refers-captain reward after 20 completed rides. |
| **Student channel** | Partner with colleges and hostels for part-time Shift Planner onboarding. |
| **Retain** | Earn Meter goals, weekly earnings summary on WhatsApp, quick support resolution. |

---

## 9. Success Metrics

| Type | Metric |
|---|---|
| ⭐ **North Star** | **Weekly active driver hours** |
| Input | Utilisation %, idle time/day, ride acceptance rate |
| Retention | D30 captain retention, monthly churn |
| Earnings | Net ₹/hour, earnings per captain/month |
| 🛡️ Guardrails | Cancellation rate, rider wait time, safety incidents, support resolution time |

---

## 10. Impact Hypothesis: *"If Rapido did X, it would gain Y"*

> **If** Rapido launched **Smart Zones + Earn Meter** for Nagpur captains,
> **then** idle time could fall by ~15%.

| Step | Calculation |
|---|---|
| Idle time per day | 5.7 hrs |
| 15% reduction | ~0.85 hr recovered |
| Rides per busy hour | ~3 |
| Extra rides/day (rounded down for safety) | **+2 rides** |
| Extra gross | 2 × ₹60 × 25 = ₹3,000/month |
| Extra fuel and fee | − ₹700 − ₹300 |
| **Extra net earnings** | **≈ +₹2,000/month (~22%)** |

**Why Rapido gains:** higher captain earnings lead to lower churn and more online hours, which means shorter rider wait times and higher GMV.

---

## 11. Risks & Trade-offs

- Nudges could **over-crowd** hot zones and shift idle time instead of reducing it, so cap nudges per zone.
- Earnings transparency may **raise scrutiny of fees**, a trade-off worth taking for captain trust.
- A heatmap needs **enough ride data** in a new city; start with the 3 seed zones.

---

## 12. Next Steps (what I'd validate)

1. A/B test Earn Meter on a small captain cohort and measure D30 retention.
2. Shadow 5 captains for a full shift to validate the idle-time and utilisation assumptions.
3. Test willingness to adopt Smart Zones nudges through prototype feedback.

---

## 📎 Assumptions & Disclaimer

All market, fare, fuel, fee and utilisation numbers are **my assumptions** for illustration, built to show structured product thinking. They are not Rapido data. Competitor details should be verified against current public information.

---

## 👤 About

**Harsh Sanjay Mishra**: B.Com student, Nagpur · aspiring Product Manager
🔗 [LinkedIn](#) · 📧 [Email](#)
