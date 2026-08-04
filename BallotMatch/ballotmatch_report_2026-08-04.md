# BallotMatch — Research & Build Report
**Date:** 2026-08-04 (Kansas primary day — some matchups finalize tonight)
**Pilot area:** 127th & Black Bob, Olathe KS 66062

---

## The Idea
"Dating app for politicians." Enter your address → app finds your exact districts and everyone on your REAL ballot → swipe on local hot-topic issues (not party labels) → get matched to candidates with a plain-English "here's why" screen. Fun first, clarity second. Nonpartisan by design — scoring never touches party, only issue positions.

---

## Dan's Districts (confidence: HIGH — verified via US Census geocoder + Johnson County's own GIS, both agree)

| Office | District | Incumbent | On Nov 3, 2026 ballot? |
|---|---|---|---|
| US House | KS-3 | Sharice Davids (D) | YES |
| KS Senate | 23 | Adam Thomas (R) | NO (next 2028) |
| KS House | **49** (not 26/15/48/78) | Nikki McDonald (D) | YES |
| JoCo Commission | 5 | Michael Ashcraft | YES |
| JoCo Chair | countywide | Mike Kelly | YES |

## The Nov 3, 2026 Ballot (confidence: MEDIUM-HIGH — sourced from Ballotpedia, JoCo Post, KCUR, Kansas Reflector; primary results tonight finalize several)

- **Governor (OPEN — Kelly term-limited):** GOP: Masterson (Trump-endorsed) vs Schwab, primary tonight. Dem: Holscher (led polls) vs Corson (Kelly-endorsed) vs Skoog, tonight. Rated Lean R / Toss-up.
- **US Senate:** Marshall (R, incumbent) vs Dem winner tonight (frontrunner: Adam Hamilton, Church of the Resurrection pastor). Safe R rating.
- **US House KS-3:** Davids (D) vs GOP winner tonight (Jenkins vs LaPorte).
- **AG:** Kobach (R) vs Mann (D) — 2022 rematch (Mann lost by 1.6%).
- **SOS:** Proctor (R) vs Dem winner tonight (Day/Lane).
- **Treasurer:** Johnson (R) vs Luengo (D).
- **Insurance Comm:** Hawkins (R, House Speaker) vs Sykes (D, Senate Minority Leader) — marquee.
- **KS House 49:** McDonald (D) vs Sinclair (R — thin public record).
- **JoCo Chair:** Kelly vs likely Crnkovich (top-2 primary tonight). Crnkovich = data-center moratorium + anti-apartments; Kelly = anti-moratorium, mill-rate cuts.
- **JoCo Commission D5:** Ashcraft vs Mitchell (both low-info).
- **Amendment:** Citizen-only voting constitutional amendment (the property-tax cap amendment DIED in the House, March 2026 — NOT on the ballot).

## Hot Topics That Made the Swipe Deck (what people are ACTUALLY mad about)
1. **Data centers** — De Soto's $3.1B Beale campus doubled after approval; Gardner 1,000+ signature petition; Edgerton rejected a moratorium; #1 campaign issue in JoCo races.
2. **Property tax cap** — 6% appraisal jumps again; cap passed Senate, died in House, Kelly vetoed the fallback. Homeowners got nothing. Coming back 2027.
3. **License-plate cameras** — Lenexa officer ran a critic's plate ~150 times; KS cops charged with tracking exes; Wichita sued July 30; OP building $22.4M surveillance center for World Cup. (Note: say "license-plate readers," not "Flock" — Lenexa/OP use Axon/Genetec.)
4. **Police + ICE** — Olathe officer broke policy calling ICE on an I-35 stop (Feb 2026); driver deported; school walkouts.
5. **Special-ed lawsuit** — Olathe/Blue Valley/SMSD/De Soto coalition preparing to sue the state (May 2026); state shorted its own 92% law since 2011.
6. **Chiefs STAR bonds** — $1.8B approved Dec 2025; Royals missed deadline.
7. Abortion (status quo vs restrictions), Medicaid expansion (~75% support, blocked), apartments in Olathe, medical marijuana (blocked again 2026), local grocery sales tax, who-pays-the-grid (KCC large-load tariff Nov 2025), citizen-only voting amendment.

## How the App Works (v0.1 prototype)
- 13 swipe cards, each with a "why it's hot" context line sourced from real local news.
- Swipe right = agree, left = disagree, up/skip = no signal. Full drag physics + buttons.
- Every candidate scored on the same 13 issues: **ON RECORD** positions (documented) = full weight; **PARTY LEAN** (inferred) = ~half weight. Match % = weighted alignment. Party is never an input.
- Results: match % per race, "Why we matched you" (top agreements with evidence tags), "Where you differ," runner-up %, and honest "not enough public info" cards for low-data races (e.g., Commission D5).
- Amendment card tells the user how they'd likely vote and why.

## Next Build Steps
1. **Tonight:** primary results land — swap in the real GOP/Dem nominees (governor, Senate, KS-3, SOS, JoCo Chair).
2. Address lookup → district mapping via Census geocoder API (free, already validated).
3. Real candidate database with citations per position (Ballotpedia + VoteSmart + local news scrape via Firecrawl).
4. Share-your-match card (viral loop), then React Native port if it has legs.
5. Legal note: keep it educational/nonpartisan — no "vote for X" language, always "highest issue alignment."

## Key Sources
- Johnson County GIS Districts (maps.jocogov.org) · US Census Geocoder
- Ballotpedia 2026 Kansas pages · Johnson County Post primary guides (6/3, 7/8, 7/12, 7/16, 7/17)
- KCUR (ALPR investigation 6/29/26; De Soto data center 7/9/26; property tax veto 4/29/26)
- Kansas Reflector (Trump/Masterson 5/24/26; KCC tariff 11/6/25; Dem poll 6/24/26)

<!-- related:auto -->
## Related
- [[Projects/BallotMatch/civic-noir_design-philosophy_2026-08-04|CIVIC NOIR]]
- [[Projects/Business Ideas/idea-vault_2026-08-02|💡 IDEA VAULT — every business idea Dan ever raised]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-12|Morning Brief — Sunday, April 12, 2026]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-14|Morning Brief + Mail Brain | Tuesday, April 14, 2026]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-11|Morning Brief + Mail Brain — Saturday, April 11, 2026]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-18|☕ Morning Brief — Saturday, April 18, 2026]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-19|Morning Brief — Sunday, April 19, 2026]]
- [[Projects/The Morning Brief/Morning_Brief_Mail_Brain_2026-04-20|🌅 Morning Brief — Monday, April 20, 2026]]
- [[Projects/Hermes/hermes_soul|HERMES — SOUL FILE]]
- [[Projects/The Morning Brief/Morning_Brief_2026-04-28|🔬 MORNING BRIEF — Tuesday, April 28, 2026]]
<!-- /related:auto -->
