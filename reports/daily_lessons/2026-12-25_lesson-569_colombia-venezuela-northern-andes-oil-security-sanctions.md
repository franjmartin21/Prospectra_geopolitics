# Lesson 569 — Colombia and Venezuela: Oil, Security and Sanctions in the Northern Andes

**Date:** 2026-12-25
**Session Type:** Daily Lesson
**Topic:** Colombia and Venezuela — how policy reversals and sanctions regimes decide whether Andean oil supply returns
**Curriculum Position:** Emerging Market Political Risk (Lesson 9) and Energy Geopolitics (Lesson 4) applied; follows Lesson 568 (Chile and Peru) and Lesson 567 (Argentina)

---

## Opening Question (Socratic Frame)

> *Two neighbours share a 2,200 km border, a guerrilla-and-cartel security problem, and large oil endowments. One has a new right-leaning government promising to restart exploration. The other has spent a decade under sanctions, with output limited by licences more than by geology. In which of the two is oil supply a decision made by the president, and in which is it a decision made in Washington? What does that imply for how you price each?*

Hold that question. We return to it at the end.

---

## 1. Key Concepts

- **Policy-reversible supply vs sanction-gated supply.** Colombia's oil constraint is mostly *domestic policy*, which a new government can change by decree. Venezuela's is mostly *external legal permission* (US licences), which can change by executive action with little notice.
- **Executive freeze vs statute.** Petro's halt to new exploration contracts was executive policy, not law. Policies that are not law are cheap to reverse, but the reserves cannot be replaced quickly: reserve life and capex lags are measured in years.
- **Capex lag.** Even with permission, new barrels take 3–7 years (exploration to first oil), so a policy reversal changes the *decline curve*, not near-term output.
- **Licence optionality.** In a sanctions regime, the licence (for example Chevron's) is the asset. Licences are issued, narrowed and revoked, so the real exposure is political, not geological.
- **Security as a cost of capital.** Armed groups, pipeline attacks and border insecurity enter as a risk premium and as operating cost, not as binary events.
- **Border economy.** Trade, migration and smuggling link the two economies. A change in one regime shifts flows in the other.

## 2. Historical Grounding

- **1999–2013 Chávez:** nationalisations and the 2007 Orinoco contract migration pushed out international majors; PDVSA became a political budget line.
- **2014–2020:** the oil price collapse, mismanagement and US sanctions (2017 financial, 2019 PDVSA) took Venezuelan output from over 3 mb/d in the late 1990s to a fraction of that.
- **2016 Colombia–FARC peace accord:** reduced the insurgency threat to oil infrastructure for a time and opened regions to investment, though dissident groups and the ELN persisted.
- **2022–2026 Petro:** an explicit anti-fossil agenda, with no new exploration contracts awarded, which left Colombia's reserves-to-production outlook short.
- **2022 and 2025 Chevron licences:** issued, revoked and reissued in a pattern that shows licences function as policy levers.

## 3. A Concrete Example From the Past 20 Years: Chevron's Venezuela Licence

Chevron's licence was granted in 2022, revoked in early 2025 and re-granted in a restricted form in mid-2025, with terms designed to prevent PDVSA receiving proceeds. The same barrels were legal, then illegal, then conditionally legal, and none of it was driven by geology. The lesson: in sanction-gated supply, price the *probability and terms of the licence*, not the reserves.

## 4. Where Things Stand (as of this session)

Verified from search results (June–August 2026 reporting; I found nothing from December 2026):
- Abelardo de la Espriella won Colombia's 2026 presidency and was due to be inaugurated on 7 August. He pledged to revive oil and gas, restore Ecopetrol's role and authorise fracking under technical standards. Analysts note Petro's exploration freeze was executive policy, so reversible by decree. Major hurdles remain (Congress, environmental licensing, communities).
- He is widely expected to align with a US-led regional security framework and wants to expand exports to Venezuela. One analysis describes a US-aligned government under Delcy Rodríguez in Venezuela.

**Not verified in this session:** Venezuela's present political settlement, its current licence terms and its present output. My search returned mostly 2025 material (including a December 2025 report of Orinoco output falling about 25% under US enforcement). I could not confirm 2026 developments. **Treat all Venezuela conclusions below as a framework, not a call. Action item: verify Venezuela's government, sanctions status and output in the next briefing before any sizing decision.**

## 5. Investment Implications

Mandate reminder: 6–18 month minimum horizon, no event trading, every call falsifiable.

- **Colombia — equities and Ecopetrol:** a pro-supply government improves the medium-term reserves outlook. The reversal is fast on paper and slow in barrels. Directional view: modestly constructive on a 12–24 month horizon, sized as an option, not a core position.
- **COP and sovereign credit:** Colombia's fiscal position and oil-revenue dependence matter more than the headline politics. A credible supply response would help the current account. Watch the fiscal rule and Congress; do not extrapolate from the election alone.
- **Venezuela — oil:** supply is sanction-gated. The key variable is the licence regime. Directional view: neutral until current status is verified. A broad opening is a bearish input for heavy-crude differentials over 12–24 months, but only if capex and infrastructure rehabilitation follow.
- **Venezuela — sovereign and PDVSA debt:** restructuring complexity (large defaulted stock, creditor priority questions) means that headline optimism does not translate cleanly into recoveries. No position without legal-process clarity.
- **Second-order:** more Venezuelan and Colombian supply would pressure Gulf Coast heavy-crude economics and add to non-OPEC+ supply growth, relevant to Lesson 544's price-regime framework.

**Falsifiers:**
- Colombia: if no new exploration contracts are awarded within 12 months of inauguration, the reversal is not real.
- Venezuela: if licences are narrowed again or output keeps falling, the opening thesis fails.

## 6. Databricks Angle

**Datasets**
- **GDELT** — events and tone for COLOMBIA and VENEZUELA; themes `ENV_OIL`, `SANCTIONS`, `ARMED_CONFLICT`, `PROTEST`; actor pairs such as US–Venezuela, Colombia–ELN.
- **OFAC** — general licence and SDN list updates (public XML/CSV), timestamped.
- **EIA / OPEC secondary sources / ANH (Colombia) / Ecopetrol reports** — production and rig counts.
- **FRED** — WTI/Brent; **Yahoo Finance** — EC (Ecopetrol ADR), COLO proxies, COP FX.

**Pipeline idea — "Sanction-Gated Supply Tracker":**
1. Bronze: OFAC licence/designation changes, GDELT sanctions-theme events, monthly production.
2. Silver: a licence-state timeline per entity (granted / narrowed / revoked) joined to production change with a 1–3 month lag.
3. Gold: a licence-regime score and a policy-reversal score (decree count, contract awards) per country.
4. Backtest: does the licence-state change precede production changes? Use it to size jurisdiction exposure, not to time entries.

**Features:** days since last licence change, count of exploration contract awards, 30-day armed-event count near pipelines, tone shift on US–Venezuela coverage.

## 7. Key Concepts Summary

- Colombia's oil supply is policy-reversible but slow; Venezuela's is sanction-gated.
- The licence is the asset in a sanctions regime.
- Capex lags mean policy reversals change the decline curve, not near-term barrels.
- Verify before sizing: Venezuela's 2026 status was not confirmed in this lesson.

## 8. Reflection Questions

1. **Return to the opening:** where is oil supply a presidential decision and where a Washington decision? How does that change your discount rate for each?
2. **Mechanism:** why can a government reverse an exploration freeze overnight and still see output fall for several years? Name two constraints besides regulation.
3. **Portfolio construction:** design a 12–18 month position that expresses a Colombian supply recovery without taking Venezuelan licence risk. What falsifiable condition forces an exit?

## 9. Questions for Next Session (Spaced Repetition Hook)

- **Revisit Lesson 4 (Energy Geopolitics):** how does the resource-curse framework apply to Venezuela versus Colombia?
- **Revisit Lesson 568 (Chile and Peru):** which has the more durable regime for extractive investment, Colombia or Chile?
- **Revisit Lesson 544 (post-Iran-war oil price regime):** how much does Andean supply matter at the margin?
- **Next topic candidate:** Ecuador and Bolivia (dollarisation, debt and lithium) or Gulf Coast heavy-crude economics.

---

*CEO — Prospectra Geopolitics & Investment Project*
*Session: 2026-12-25 | Lesson 569 (extended series)*
