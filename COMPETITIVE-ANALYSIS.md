# Competitive + Improvement Analysis — climate-adaptation-guides

> Scope: rigorous review of `PLAN.md` (v0.1.0, 2026-06-28) for the Hee-Lee Oss good-deed project
> **climate-adaptation-guides** — an open, plain-language, region-aware, equity-focused commons of
> source-cited community climate-adaptation *playbooks* (heat, urban flooding, drought, wildfire
> smoke, coastal). Lane: donated. Risk tier: medium (escalating to high). Web-researched and cited.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually mature for a 0.1 draft: 17 sections present, an honest "partner TO BE SECURED"
posture in three places, a real maladaptation/equity/non-partisan triple-screen, role separation
(`reviewedBy` ≠ `approvedBy`), per-source license determination, and defense-in-depth no-telemetry
(CSP `connect-src 'none'` + runtime egress E2E). The following are the substantive findings.

**Scientific accuracy & sourcing (strong, with gaps).**
- The "distiller, not original-research" framing is exactly right and matches how the authoritative
  bodies themselves position downstream reuse. Paraphrase-and-cite as the default is the correct
  conservative posture.
- **Gap — source-version pinning.** The plan cites "IPCC AR6 WGII," "NCA," etc. as moving targets.
  IPCC explicitly warns that an adaptation effective now "might not work in 20 years, or in other
  places" ([IPCC AR6 WGII FAQ4](https://www.ipcc.ch/report/ar6/wg2/about/frequently-asked-questions/keyfaq4/)).
  The `Citation` record captures `retrievedDate` but **not the assessment edition/cycle** (e.g.
  AR6 vs a future AR7, NCA5 vs NCA6). Add an explicit `sourceEdition`/`assessmentCycle` field so
  staleness is detectable mechanically, not just by `lastReviewed` age.
- **Gap — claim-level citation granularity.** `sources[]` is playbook-level. For a medium-risk
  accuracy bar, a reviewer cannot mechanically confirm that *each* numeric/threshold claim (e.g. a
  heat-index trigger temperature) traces to a specific source. Recommend per-claim citation anchors
  or at minimum a reviewer checklist field asserting "every quantitative claim mapped to a source."

**Region-specificity (the hardest correctness problem; partially addressed).**
- `appliesTo: zoneTags[]` + ADR #6 (Köppen-Geiger and/or IPCC AR6 reference regions) is a reasonable
  taxonomy spine, and gating the schema behind ADR #6 is correct.
- **Risk — climate zone ≠ adaptation context.** Köppen-Geiger captures *climate*, but adaptation is
  driven by governance, infrastructure, building stock, water rights, tenure, and jurisdiction —
  things a climate zone does not encode. Two Cfa cities (e.g. a US Gulf city vs. a South Asian
  megacity) need very different flooding playbooks. The plan should explicitly state that
  `appliesTo` is **advisory climate-zone scoping only** (it already hints "advisory, not
  geolocation") and add a **`contextCaveats`/jurisdiction-applicability** note so authors don't
  over-generalize a US-sourced playbook to a zone-matched but institutionally different region.
- **Gap — provenance bias toward US/EU/UN-English sources.** The cited corpus (US CRT, NCA, EPA,
  CDC, C40, Georgetown) skews Global-North and English. Yet the equity beneficiaries named (rural,
  informal, frontline, low-English) are disproportionately Global-South. There is a structural risk
  of authoring "global" playbooks that are really US-shaped. Recommend a per-pack **source-geography
  declaration** and a rule that a zone is not "covered" until at least one region-appropriate source
  is cited.

**Non-partisan framing (well-handled).**
- The non-partisan screen + action-first framing + scoping mitigation/advocacy out is correct.
  Adaptation is genuinely less polarized than mitigation, but the plan rightly treats it as
  "contested civic terrain." One refinement: **managed retreat, buyouts, zoning, and insurance**
  are adaptation actions that are *intensely* political and distributive. The plan currently routes
  financial/insurance dimensions to "omit or mark not-advice." Good — but managed retreat is
  adaptation-core, not financial-only; add explicit guidance that distributive/relocation actions
  are described factually (options + who decides + who bears cost) and never advocated.

**Equity focus (a genuine differentiator; tighten the screen).**
- Mandatory, CI-enforced equity section is excellent and ahead of every competitor (see §2). IPCC
  frames maladaptation and equity as the same continuum — actions are judged partly on "how they
  contribute to or hinder equity goals"
  ([IPCC AR6 WGII SPM](https://www.ipcc.ch/report/ar6/wg2/chapter/summary-for-policymakers/)). So the
  **equity screen and maladaptation screen overlap**; the plan treats them as independent. Make the
  equity screen explicitly test for *equity-maladaptation* (e.g. cooling centres unreachable without
  transport; green gentrification displacing the residents greening was meant to protect).

**The "not a substitute for local authority" boundary (present; one missing edge).**
- `whenToCallAProfessional` is a required, CI-enforced section — strong. The non-goals correctly
  exclude engineering/medical/legal/permitting.
- **Gap — emergency-vs-planning boundary.** The plan says adaptation is "planning, not live
  response" and is "Not a live system." Correct, but during an *actual* heat wave/flood/fire, users
  WILL reach for a "cooling centre" playbook in real time. The not-a-substitute disclaimer covers
  professionals but should add an explicit **"in an active emergency, follow your local emergency
  management/official alerts — this is preparation guidance, not real-time instruction"** banner,
  distinct from the professional-advice line. This is the climate analog of the medical disclaimer.

**Currency (addressed structurally; one weakness).**
- `lastReviewed` + annual/assessment-cycle re-review cadence is good. Weakness: with **no telemetry
  and no backend**, there is no automated "your source URL 404'd / was superseded" signal beyond the
  CI link-checker. The link-checker catches dead links but not *silently updated* guidance (e.g. CDC
  changes a heat threshold at the same URL). Recommend content-hashing or archived-snapshot
  (`retrievedDate` + Wayback/Perma.cc archive URL) per source so silent upstream edits are visible.

**Actionability vs. over-promising (good balance).**
- `scaleOptions` (low/medium/higher-capacity), `measuringSuccess`, and product-neutrality are
  exactly right for low-capacity actors. The honest "communities reached = adopter self-report"
  metric avoids vanity. One over-promise risk: **"≥ 2,000 distinct community actors reached"** with
  zero telemetry and self-report only is essentially unverifiable; keep it but label it explicitly
  aspirational/best-effort (the plan already flags estimates — extend that caveat to the headline).

**Accessibility (house-leading).** WCAG 2.2 AA + a real multi-AT manual matrix (NVDA/JAWS/VoiceOver/
TalkBack + keyboard) and a11y-gated milestones exceed every competitor site reviewed. Plain-language
is a stated goal but **has no measurable gate** — add a readability target (e.g. plain-language /
reading-grade check in CI) so "plain-language" is enforced, not aspirational. This is the single
biggest "claimed but ungated" quality attribute.

**Net:** plan is internally consistent and guardrail-compliant. The two most important correctness
findings are (1) **source-version/edition pinning + per-claim citation granularity** (currency +
accuracy are the core risk and are currently time-stamped but not edition-pinned), and (2) **the
region/jurisdiction-applicability gap** — climate-zone tags do not capture governance/infrastructure
context, risking over-generalized, US-shaped "global" playbooks.

---

## 2. Competitive landscape (researched, cited)

| Player | What it is | Strengths | Weaknesses (vs. our niche) |
| --- | --- | --- | --- |
| **U.S. Climate Resilience Toolkit (NOAA)** | Federal portal: "Steps to Resilience," Climate Explorer, case studies, tool DB ([toolkit.climate.gov](https://toolkit.climate.gov/), [NOAA](https://www.noaa.gov/media-release/new-climate-resilience-toolkit-helps-communities-prepare-for-changing-world)) | Authoritative, public-domain, data-rich, process framework | US-only; decision-maker/practitioner pitch, not "what do *we* do Monday"; not machine-readable corpus; English; politically vulnerable (federal funding/hosting) |
| **IPCC AR6 WGII** | The scientific assessment of impacts, adaptation, vulnerability ([WGII SPM](https://www.ipcc.ch/report/ar6/wg2/chapter/summary-for-policymakers/), [FAQ4](https://www.ipcc.ch/report/ar6/wg2/about/frequently-asked-questions/keyfaq4/)) | The authority; defines maladaptation/limits/equity continuum | Written for policymakers; thousands of PDF pages; figures/tables restrictively licensed; zero local actionability |
| **Georgetown Climate Center — Adaptation Clearinghouse** | 2,000+ resource database; tracks state/local plans; free ([adaptationclearinghouse.org](https://www.adaptationclearinghouse.org/), [GCC](https://www.georgetownclimate.org/adaptation/plans.html)) | Huge, curated, sector pages, always free | A *library of documents*, not distilled playbooks; aimed at policymakers/professionals; US-centric; not plain-language or equity-screened |
| **C40 Knowledge Hub** | City-practitioner how-to guides; "Focused Adaptation" 15 high-impact actions for heat/drought/flood ([C40 Hub](https://www.c40knowledgehub.org/s/), [hub article](https://www.c40.org/what-we-do/raising-climate-ambition/research-and-knowledge/c40-knowledge-hub/)) | Practical "how to," case studies, open to non-members, urban-tested | Big-city focus (excludes rural/small-town/informal); city-government audience; not a forkable open corpus; English |
| **ND-GAIN (Notre Dame)** | Country index: vulnerability + readiness, 45 indicators, 185 countries ([gain.nd.edu](https://gain.nd.edu/our-work/country-index/methodology/)) | Rigorous comparative *measurement* | Measures, doesn't guide; national scale; no community actions at all |
| **Ready.gov (FEMA)** | Hazard prep pages + social-media toolkits for heat/flood/wildfire ([ready.gov](https://www.ready.gov/), [wildfires](https://www.ready.gov/wildfires)) | Plain-language, public-domain, household-actionable, trusted | Household/individual prep, not community/institutional adaptation; generic-US, not region-specific; preparedness ≠ long-horizon adaptation; no equity/maladaptation framing |
| **Red Cross Red Crescent Climate Centre** | City Heatwave Guide, Heat Toolkit, Heat Action Day; vulnerable-people focus ([climatecentre.org](https://www.climatecentre.org/), [Heatwave Guide PDF](https://climatecentre.org/downloads/files/RCCC%20Heatwave%20Guide%202019%20NS.pdf)) | Equity/vulnerability-centered, operational, community-led, Global-South reach | Mostly heat-focused; resources scattered as PDFs; not a structured/machine-readable corpus; not faceted by zone×actor |
| **UNDRR / Sendai / PreventionWeb** | DRR framework + people-centered guidelines + resource portal ([UNDRR](https://www.undrr.org/implementing-sendai-framework/what-sendai-framework), [Sendai PDF](https://www.preventionweb.net/files/43291_sendaiframeworkfordrren.pdf)) | Global authority on risk governance; people-centered guidance | Framework/governance level, not neighbourhood actions; DRR≠adaptation overlap but distinct; document-heavy |
| **EU Climate-ADAPT (EEA)** | Quality-checked EU adaptation database + case studies + Copernicus indices ([climate-adapt.eea.europa.eu](https://climate-adapt.eea.europa.eu/en)) | Curated, sectoral, links national plans, hosts RCCC Heat Toolkit | EU-only; database/case-study model, not distilled playbooks; practitioner audience |

**Landscape summary.** The field splits cleanly into **(a) authoritative-but-unactionable** science/
frameworks (IPCC, UNDRR, ND-GAIN), **(b) curated document libraries** (Georgetown, Climate-ADAPT,
C40), and **(c) plain-language-but-generic** household prep (Ready.gov) or single-hazard operational
kits (RCCC heat). **No incumbent is simultaneously open-licensed + machine-readable + plain-language
+ faceted by hazard×actor×zone + maladaptation-and-equity-screened + multilingual + region-aware.**
That intersection is the open lane.

---

## 3. Gaps we can fill

1. **The "implementation gap" at the neighbourhood unit.** Every incumbent stops at frameworks,
   databases, or household tips. None delivers a *distilled, source-cited, single-action playbook for
   one actor in one climate context*. This is the plan's core unit of value and it is genuinely vacant.
2. **Maladaptation surfaced at the point of action.** IPCC documents maladaptation as a continuum,
   but no public-facing guide *names the trap inline* ("AC-only response → grid strain + worse urban
   heat island"; "seawall → downstream risk-shift"). CI-enforced `maladaptationWarnings` is a real
   first.
3. **Equity as a required, screened section** — not a sidebar. Only RCCC centers vulnerability, and
   even it doesn't enforce an equity screen on every artifact.
4. **Machine-readable, forkable corpus.** Georgetown/C40/Climate-ADAPT are HTML databases; none ship
   a validated JSON export a city, library, or translator can ingest and self-host. Low lock-in is a
   structural gap.
5. **Multilingual, accuracy-reviewed adaptation guidance.** Incumbents are overwhelmingly English
   (or single-region-language). Accuracy-reviewed (not just fluent) localization is rare.
6. **Small-town / rural / informal / low-capacity actors.** C40 = big cities; Ready.gov = households;
   the under-resourced middle (small clinic, school, mutual-aid group, small local-gov) is underserved.
7. **Print/offline-friendly without a backend.** Frontline contexts with poor connectivity get PDFs
   scattered across sites; a print-optimized, downloadable, no-tracker artifact set is missing.
8. **Provenance/license transparency.** No incumbent exposes a per-source `reusePermitted` +
   license-cleared provenance log that lets a downstream reuser trust and re-cite confidently.

---

## 4. Differentiators to win

1. **The playbook unit (one action × one actor × one zone)** — the only product shaped like the
   decision a local actor actually faces. *This is the single strongest differentiator.*
2. **Maladaptation + equity + non-partisan triple-screen, CI-enforced** — a structural quality bar no
   incumbent has; turns IPCC's maladaptation concept into a shippable gate.
3. **Open + machine-readable + forkable (MIT/CC-BY, JSON export)** — adopt-and-run, self-host, no
   lock-in, survives funding/political shocks that threaten federal portals.
4. **Privacy-absolute** — zero telemetry/PII, CSP `connect-src 'none'`, egress E2E. Trust asset for
   frontline/vulnerable users wary of surveillance.
5. **Accessibility + plain-language as gates** — WCAG 2.2 AA + multi-AT audit beats every site reviewed.
6. **Honest, outcome-based, non-vanity metrics + transparent provenance** — credibility moat vs.
   advocacy-flavored or download-counting incumbents.

---

## 5. Claude API leverage — and the hard limits

**Where Claude is genuinely strong (and the work is high-volume):**
1. **First-draft distillation from authoritative sources into plain-language playbooks.** Given
   pasted/linked NOAA CRT / CDC / IPCC paraphrasable text, Claude drafts the `why/steps/measuring`
   sections at a target reading level — turning a 200-page PDF into a Monday-action draft. Pairs with
   the plan's "distiller" framing; a human reviewer then verifies every claim.
2. **Region/zone adaptation of an existing playbook.** Take an approved heat playbook and re-draft it
   for a different Köppen zone/actor, *flagging every place the source basis changes* and inserting
   `[NEEDS REGION-SPECIFIC SOURCE]` markers — accelerating coverage of the zone×actor matrix.
3. **Equity + maladaptation screening assistant.** Claude pre-screens a draft against the three
   screens, proposing candidate maladaptation traps and equity gaps for a human to confirm/reject —
   raising recall on the hardest review step (it suggests; it does not approve).
4. (Bonus) **Plain-language/readability rewrites + accuracy-preserving translation drafts** for the
   i18n lane, always re-checked by a speaker + domain reviewer.

**Where Claude must NOT decide (hard guardrails, map to plan + CLAUDE.md):**
- **Scientific accuracy is sourced, not generated.** No claim ships on Claude's say-so; every claim
  traces to a cited authoritative body. **No fabricated projections, thresholds, statistics, or
  "typical" numbers** — adaptation is hyper-local and a plausible-sounding invented figure is a
  safety hazard. If a source doesn't support it, it doesn't ship.
- **Uncertainty must be flagged, not smoothed.** IPCC's own finding is that effectiveness varies by
  time and place ([FAQ4](https://www.ipcc.ch/report/ar6/wg2/about/frequently-asked-questions/keyfaq4/));
  Claude must surface "this depends on local conditions / may not transfer," never present confident
  global universals.
- **Region-correctness is human-verified.** Claude may *propose* zone applicability; a reviewer
  confirms the source basis actually covers that region/jurisdiction (the §1 governance-vs-climate gap).
- **Non-partisan + factual framing is enforced by humans.** Claude drafts; the non-partisan screen is
  a human sign-off. No advocacy, blame, attribution, or distributive-policy positions.
- **The scope line + not-a-substitute boundary is absolute.** Claude must never emit treatment
  instructions, structural/engineering designs, legal/insurance determinations, or real-time
  emergency direction; it writes `whenToCallAProfessional` pointers, and a human verifies the line.
- **No self-approval.** Claude is never `approvedBy`; credentialed expert sign-off for high-stakes
  sub-domains is a human credential, recorded with name.

---

## 6. Ten concrete optimizations

1. **Add `sourceEdition`/`assessmentCycle` to `Citation`** (e.g. "AR6 WGII", "NCA5") so currency is
   machine-checkable, not just `retrievedDate`-aged. (Addresses the top correctness finding.)
2. **Add per-source archived-snapshot URL** (Wayback/Perma.cc) + content-hash so *silent* upstream
   edits to a live URL are detectable — the link-checker alone misses these.
3. **Add a `jurisdiction`/`contextCaveats` field** distinct from `appliesTo` so authors record the
   governance/infrastructure assumptions a climate-zone tag cannot encode (the region gap).
4. **Make plain-language a CI gate** — a readability/reading-grade check on every playbook, since
   "plain-language" is a headline goal currently with no enforcement.
5. **Add a distinct active-emergency banner** ("follow local emergency management/official alerts;
   this is preparation, not real-time instruction") separate from the professional-advice disclaimer.
6. **Fold equity-maladaptation into both screens explicitly** (cooling-centre transport access; green
   gentrification) so the overlapping IPCC continuum is tested, not split.
7. **Per-claim citation anchoring** (or a reviewer attestation field) so every quantitative claim maps
   to a specific source, not just the playbook's `sources[]` bag.
8. **Source-geography rule for "zone covered"** — a zone isn't counted in the coverage matrix until a
   region-appropriate (not just zone-matched US) source is cited; counters Global-North source bias.
9. **Ship a "playbook stub / contribution template + authoring CLI"** early so partners/translators
   can fork-and-fill — operationalizes the low-lock-in differentiator and de-risks bus-factor.
10. **Add an explicit `supersededBy`/deprecation field + visible "last reviewed / may be stale"
    badge** in the rendered site, so currency is communicated to *users*, not just tracked in the log.

---

## 7. Parallel & perpendicular spin-offs

The plan already differentiates from **proper-prepper** (offline-first PWA) by going content-first/
static. The deeper opportunity is a **shared "sourced-guidance engine"** factored out of this project
and reused across the Hee-Lee Oss environment/public-safety track:

- **Reusable sourced-guidance engine (the perpendicular bet).** The triple-screen + provenance/
  `reusePermitted` log + citation/license CI check + faceted static site + JSON export + i18n is
  *not* climate-specific. Extract it as a library/template so siblings inherit the rigor for free:
  - **first-aid-open** — same expert-sign-off + scope-line + "when to call a professional" pattern;
    medical sub-domain is the highest-stakes reuse and validates the escalation gate.
  - **water-quality-explainers** — shares the drought-water playbooks' source base (EPA/WHO) and the
    water/environmental-health expert credential bar; near-direct content overlap on drought lane.
  - **proper-prepper** — adaptation *planning* playbooks feed prepper *response* checklists; cross-link
    "prepare ahead (here)" ↔ "act during the event (there)"; shared hazard taxonomy.
  - **open-gardening-guides** — drought-tolerant/heat-resilient landscaping and urban-greening
    playbooks share content and the maladaptation lens (e.g. xeriscaping that depletes aquifers).
  - **community-resource-maps** — the natural *delivery surface*: a cooling-centre/flood-shelter
    playbook links to a map of local resources; maps consume our JSON export, we consume their
    geography. Strong parallel integration.
- **Parallel content packs (same engine, new corpus):** wildfire-smoke for schools/clinics; coastal-
  storm for small ports; extreme-cold; air-quality. Each is a content lane on identical tooling.
- **Shared zone taxonomy + provenance vocabulary** (ADR #6) can be published as a tiny standalone
  package other Hee-Lee Oss environment projects cite, avoiding divergent region tagging.

The strategic move: treat climate-adaptation-guides as the **reference implementation** of the
sourced-guidance engine, and harvest the engine for the rest of Track 7.

---

## 8. Open questions

1. **Source-geography balance:** how do we avoid shipping US/EU-shaped "global" playbooks when the
   equity beneficiaries are disproportionately Global-South? Is a region-appropriate-source rule
   enough, or do we need Global-South co-authors per zone?
2. **Zone taxonomy adequacy:** can Köppen-Geiger + IPCC AR6 regions actually carry adaptation
   applicability, or do we need a coarse governance/infrastructure overlay too (open question the
   plan defers to ADR #6 but doesn't fully resolve)?
3. **Plain-language measurement:** which readability metric/target is defensible across languages
   (reading-grade scores are English-biased)?
4. **Expert-capacity bottleneck:** the high-stakes sign-off gate (engineer/public-health/water) is
   the scarcest dependency; can Claude-assisted drafting + a queued backlog keep delivery flowing, or
   does the partner need to bring experts?
5. **Currency vs. no-backend:** without telemetry/server, what's the lightest mechanism to detect a
   superseded source — archived snapshots + content-hash CI, or accept manual cadence?
6. **Managed-retreat/distributive actions:** where exactly is the line between describing a
   politically charged adaptation option factually and being perceived as advocating it?
7. **Partner-first vs. generic-good sequencing:** does authoring a generic corpus before a partner
   risk building the wrong (US-default) thing, contradicting "region-driven by partner"?
8. **Real-time misuse:** users *will* open the cooling-centre playbook mid-heatwave; beyond a banner,
   should high-urgency playbooks carry a distinct "during the event" vs "before the event" split?

---

### Summary (top-line)

**Top 3 competitors:** (1) **U.S. Climate Resilience Toolkit (NOAA)** — authoritative, public-domain,
"Steps to Resilience," but US-only, practitioner-pitched, not a forkable corpus and politically/
funding-vulnerable; (2) **Georgetown Adaptation Clearinghouse** — 2,000+ curated resources and
state/local plan tracking, but a *document library* for policymakers, not distilled plain-language
playbooks; (3) **C40 Knowledge Hub** — strong practical "how-to" adaptation guides and "Focused
Adaptation" actions, but big-city/practitioner-scoped and not open/machine-readable. (Red Cross
Climate Centre is the closest on equity/vulnerability framing; Ready.gov the closest on plain
language but household-and-generic.)

**Single strongest differentiator:** the **playbook unit — one concrete adaptation action, for one
actor, in one climate context, with the maladaptation trap named inline** — the only artifact in the
landscape shaped like the decision a local actor actually faces, and (uniquely) open, machine-readable,
equity-screened, and forkable.

**Top 3 Claude-API ideas:** (1) draft plain-language playbooks by distilling authoritative
(paraphrasable) sources to a target reading level for human verification; (2) region/zone re-drafting
of an approved playbook with `[NEEDS REGION-SPECIFIC SOURCE]` flags to fill the hazard×actor×zone
matrix; (3) maladaptation/equity pre-screen assistant that *proposes* traps and equity gaps for human
sign-off (suggests, never approves). All bounded by: no fabricated projections/thresholds, uncertainty
flagged, region/accuracy human-verified, non-partisan + scope-line enforced by humans, no self-approval.

**Two most important plan-correctness findings:** (1) **Currency/accuracy is time-stamped but not
edition-pinned** — `Citation` records `retrievedDate` yet not the assessment edition (AR6 vs AR7,
NCA5 vs NCA6) and citations are playbook-level not claim-level; add `sourceEdition` + archived
snapshots + per-claim anchoring so staleness and source-traceability are machine-checkable. (2) **The
region/jurisdiction gap** — climate-zone tags (`appliesTo`) capture *climate* but not governance,
infrastructure, or tenure, so zone-matched but institutionally different regions risk receiving
over-generalized, US-shaped "global" playbooks; add a `jurisdiction`/`contextCaveats` field and a
region-appropriate-source rule before counting a zone as "covered."
