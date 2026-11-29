# RISA Growth APM — Attendee Growth

**Owner:** Divyansh Sharma  
**Chosen city:** Mumbai, Maharashtra  
**Chosen challenge:** A — maximize verified attendee growth.

## Deliverables
- `RISA_Growth_Strategy_Divyansh_Sharma.pdf` — exactly three strategy slides.
- `growth_center.html` — self-contained, interactive growth command center.
- `campaign_data.json` — editable seed data used by the dashboard.
- `README.md` — assumptions, calculations, prioritization, setup and limitations.

## Why Mumbai
Mumbai offers a large student and young-professional catchment, dense college networks, and strong creator/community ecosystems. This is a strategic rationale, not a quantified market-size claim; no external city-market study was supplied or used.

## What is sourced vs assumed
The supplied attendee workbook describes a **fictional CampusFest 2025**, with records from 15 January to 20 April 2025 and event dates 12–13 April 2025. The historical data is used as a directional operating baseline, not as a claim about a real festival.

### Source-derived baseline
- External people identified: **3,625** (People table filtered to `person_type = external`).
- External registrations: **2,800** (Registrations joined to People and filtered to external).
- Verified admitted external attendees: **2,050 unique people** (Check-ins filtered to `result = admitted`, `verification = verified`, joined to external People, deduplicated by `person_id`).
- Historical identified→registration: 2,800 / 3,625 = **77.2%**.
- Historical registration→verified attendance: 2,050 / 2,800 = **73.2%**.
- Marketing spend recorded: **₹2,74,000** across daily campaign records.
- Revised historical target in workbook: 3,600 identified external people, 3,200 registrations, 2,200 unique external visitors, ₹3,00,000 marketing budget.

Campaign rows in the dashboard use campaign-level external people, external registrations and verified admitted external attendees. Attribution is first-touch campaign in the source tables. It is not causal incrementality.

### Planning assumptions
- Base target: **3,200** verified external attendees.
- Stretch target: **4,000**, with an operational capacity guardrail of **4,200**. Capacity must be validated with venue/fire-safety and ticketing teams before launch.
- Budget: **₹4,50,000**, an assumed future campaign budget.
- Base funnel: 1,20,000 qualified reach × 5% identified = 6,000; 6,000 × 70% registration = 4,200; 4,200 × 76.2% show = ~3,200.
- Stretch funnel: 1,40,000 × 5% = 7,000 identified; 7,000 × 75% = 5,250 registrations; 5,250 × 76.2% = ~4,000 verified attendees.
- The base funnel assumes identified→registration slightly below the historical 77.2%, and improves attendance conversion from 73.2% to 76.2% through group commitments, reminders and check-in operations.
- The five strategy contributions are directional estimates, not additive guarantees. Overlapping audiences must be deduplicated by person/referral ID before claiming incremental attendance.

## Prioritization framework
ICE-style: expected Impact × Confidence ÷ Effort. Qualitative ranking is supported by the historical conversion signal:
- College Partnerships: 385 / 500 = **77%** attendance per identified person.
- Campus Ambassadors: 390 / 600 = **65%**.
- Student Referrals: 275 / 410 = **67%**.
- Organic Search: 195 / 290 = **67%**.
- Paid Social: 340 / 960 = **35%**.
- Creator Partners: 175 / 490 = **36%**.
- Community Groups: 165 / 250 = **66%**.

These ratios are campaign-attributed observed outcomes, not controlled lift. The plan prioritizes college partnerships, ambassadors and referral loops; uses paid social mainly for retargeting; and requires creators to demonstrate tracked registrations and show-up quality.

## Measurement definitions
- **Reach:** reported campaign reach in Daily Marketing; note this may overlap across campaigns.
- **Identified:** unique external `person_id` by first-touch campaign.
- **Registration:** unique external `person_id` in Registrations, attributed to campaign.
- **Verified attendance:** unique external `person_id` with an admitted, verified check-in.
- **Cost per verified attendee:** campaign spend / verified attendees. This is an attributed blended cost, not incremental CAC.
- Funnel rates use the appropriate upstream denominator. Dashboard metrics update when campaign values are edited.

## Experiments and operating thresholds
1. College captain network: pilot 5 colleges; scale at ≥78% registration-to-show; investigate below 65%; stop expansion below 60% for two cohorts.
2. Ambassador loops: scale if cost/verified attendee ≤₹180 and attendance rate ≥65%.
3. Referral pass: scale at ≥0.35 incremental registrations per inviter and fraud <3%; stop incentive if fraud ≥3% or CAC >₹200.
4. Paid social: scale at ≤₹350 per verified attendee and ≥70% show rate; pause an ad set after 2× target CAC with no verified conversion.
5. Creator/community conversion: renew only if tracked attendee CAC beats paid social or unlocks a new college cluster.

## Growth Center setup
1. Open `growth_center.html` in a modern desktop browser. No install, account, server or API key is required.
2. The dashboard loads `campaign_data.json` only as the seed snapshot embedded in the HTML, so keep the HTML and JSON together if you modify the seed file. (The HTML is fully self-contained for normal use.)
3. Use **Edit** to change campaign data. Changes persist in browser `localStorage` and update KPIs, campaign table and chatbot answers.
4. Use **Tasks** to add/update execution tasks. Task changes persist in `localStorage`.
5. Use **Growth Analyst** to ask about totals, conversion rates, campaign comparisons, spend, attendance and recommendations. The demo computes answers from the current browser data, not a hardcoded answer library. It can acknowledge unsupported questions.
6. Use **Reset demo data** to restore the seed dataset.

## AI/chatbot implementation note
The embedded Growth Analyst is a deterministic, data-grounded analytical copilot, not a hosted LLM. It parses common metric questions, calculates from the live in-browser campaign dataset, cites the relevant campaign figures in its answer, and flags questions it cannot support. This avoids inventing results and works without external credentials. A production version should add an LLM with tool/function calling over a validated database, role-based permissions, audit logs, and explicit confirmation before task creation.

## Tools and data sources
- Python / pandas: inspected and aggregated the supplied XLSX dataset.
- ReportLab: generated the three-slide PDF.
- HTML, CSS and vanilla JavaScript: dashboard, local persistence and data-backed chat.
- Source: user-provided `Attendee Dataset.xlsx` contained in the uploaded ZIP; assignment brief PDF supplied by the user.

## Known limitations
- Dataset is synthetic and event is historical; future campaign performance is uncertain.
- First-touch attribution does not prove incrementality; campaign audiences overlap.
- Reported reach is not deduplicated across channels.
- Attendance is based on unique verified admitted check-ins; manual check-ins and duplicate/invalid scans require operational QA.
- No venue capacity, city TAM, ticket price, organic baseline, or actual paid media platform invoices were supplied. Mumbai rationale and all future budgets, thresholds and projections are assumptions.
- Dashboard persistence is browser-local (`localStorage`), not shared multi-user/cloud persistence. Chat is a deterministic demo, not a generative LLM. This is a functional prototype, not a deployed public SaaS app.
