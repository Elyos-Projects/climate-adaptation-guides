# PLAN — climate-adaptation-guides (open community climate-resilience playbooks)

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-29 · Owner: TBD (maintainer) · Lane: donated

## Executive summary

**climate-adaptation-guides** is an open commons of **practical, region-specific,
evidence-based climate-adaptation and resilience playbooks** — step-by-step "how a community
actually does this" guides distilled from authoritative climate science and adaptation
guidance, reviewed for accuracy, and published under an open license for anyone to use, adapt,
and translate.

The unit of value is the **playbook**: a self-contained, source-cited guide to *one concrete
adaptation action for one actor in one climate context* — e.g. "Run a community cooling centre
during an extreme-heat event," "Stand up a neighbourhood urban-flooding resilience plan,"
"Reduce wildfire-smoke exposure in a small clinic or school," "Set up household and
neighbourhood water resilience in a drought-prone region." Playbooks are tagged by **hazard ×
actor × climate zone/region** so a user finds the guidance that fits *their* situation, not a
generic global average.

Two coupled lanes of work: (1) **content** — the reviewed, source-cited playbook corpus, the
project's primary public good; and (2) **lightweight delivery engineering** — a structured
content schema, a CI-enforced authoring/validation pipeline, a static browsable site, a
machine-readable export so others can reuse the corpus, and print/offline-friendly outputs. No
backend, no accounts, no telemetry, no PII.

This is a **medium risk-tier** project. Adaptation guidance that is wrong, or that recommends
**maladaptation** (an action that *increases* vulnerability — e.g. seawalls that displace
flooding downstream, AC-only heat responses that strain the grid and worsen the urban heat
island, "drought-proof" landscaping that depletes aquifers), can waste scarce community
resources or create false safety. Every playbook is therefore reviewed against named
authoritative sources *and* screened for maladaptation and equity harm before it ships. Three
hard guardrails define the project: **(a) non-partisan, action-first framing** — climate
adaptation is contested civic terrain, so playbooks focus on *what a community can do* and the
evidence for it, never on attribution debates, blame, or partisan policy advocacy;
**(b) a strict scope line** at high-stakes engineering, medical, legal, and financial advice —
we explain *when and whom to call* and link official guidance rather than improvise; and
**(c) equity by default** — climate impacts fall hardest on the most vulnerable, so every
playbook surfaces who is most at risk and how not to leave them behind.

**Honesty note on the partner:** the portfolio entry describes this as a community
climate-adaptation effort, but **no named partner organization, community, or MOU exists yet**.
Until one is secured, the partner and verified-need status are **TO BE SECURED**, and the
project ships only as a generic public good. See *Problem & beneficiaries* and *Open questions*.

> **Positioning:** the open, non-partisan, expert-reviewed *playbook commons* for community
> climate adaptation — authoritative guidance turned into actions a real community can take,
> for its actual climate, with the maladaptation traps named. Not a climate-policy platform,
> not an advocacy site, not a consultancy.

### What this project is — and is not

- **It is a commons, not a platform.** The deliverable is an openly-licensed, machine-readable,
  forkable *corpus* of reviewed playbooks plus the tooling to maintain it — not a hosted service
  anyone depends on us to keep running. Low lock-in is a feature: a city, NGO, or translator can
  take the whole corpus and run.
- **It is a distiller, not an original-research project.** We do not produce new climate
  projections, model regional impacts, or issue forecasts. We translate *existing authoritative
  guidance* into actionable, cited playbooks — and link back to the source for the science.
- **It is action guidance, not advice.** Playbooks help a community plan and act; they are not a
  substitute for a licensed engineer, clinician, lawyer, or financial professional, and they say
  so at every point where that line is crossed.

## Competitive landscape & differentiation

The adaptation-knowledge field is mature but splits cleanly into three groups, **none of which
occupies our lane**. (Sources are read-only references, license-checked per use.)

| Player | What it is | Strength | Gap vs. our niche |
| --- | --- | --- | --- |
| **U.S. Climate Resilience Toolkit (NOAA)** | Federal portal: "Steps to Resilience," Climate Explorer, case studies, tool DB | Authoritative, public-domain, data-rich, process framework | US-only; practitioner/decision-maker pitch, not "what do *we* do Monday"; not a forkable machine-readable corpus; English; politically/funding-vulnerable (federal hosting) |
| **Georgetown Climate Center — Adaptation Clearinghouse** | 2,000+ curated resource database; tracks state/local plans; free | Huge, curated, sector pages, always free | A *library of documents*, not distilled playbooks; policymaker/professional audience; US-centric; not plain-language or equity-screened |
| **C40 Knowledge Hub** | City-practitioner how-to guides; "Focused Adaptation" high-impact actions | Practical "how to," case studies, urban-tested, open to non-members | Big-city focus (excludes rural/small-town/informal); city-government audience; not a forkable open corpus; English |
| **IPCC AR6 WGII** | The scientific assessment of impacts, adaptation, vulnerability | The authority; defines the maladaptation/limits/equity continuum | Written for policymakers; thousands of PDF pages; figures/tables restrictively licensed; zero local actionability |
| **Red Cross Red Crescent Climate Centre** | City Heatwave Guide, Heat Toolkit, Heat Action Day | Equity/vulnerability-centered, operational, Global-South reach | Mostly heat-focused; scattered PDFs; not a structured/machine-readable corpus; not faceted by zone × actor |
| **Ready.gov (FEMA)** | Hazard-prep pages + social-media toolkits (heat/flood/wildfire) | Plain-language, public-domain, household-actionable, trusted | Household/individual prep, not community/institutional adaptation; generic-US, not region-specific; no equity/maladaptation framing |
| **UNDRR / Sendai / PreventionWeb**; **EU Climate-ADAPT (EEA)**; **ND-GAIN** | DRR framework + portal; curated EU adaptation DB; country vulnerability/readiness index | Global/region authorities; rigorous | Framework/governance/measurement level, not neighbourhood actions; document-heavy; region-bounded |

**Landscape summary.** The field is **(a) authoritative-but-unactionable** science/frameworks
(IPCC, UNDRR, ND-GAIN), **(b) curated document libraries** (Georgetown, Climate-ADAPT, C40), and
**(c) plain-language-but-generic** household prep (Ready.gov) or single-hazard operational kits
(Red Cross heat). **No incumbent is simultaneously open-licensed + machine-readable + plain-language
+ faceted by hazard × actor × zone + maladaptation-and-equity-screened + multilingual + region-aware.**
That intersection is the open lane.

**Our differentiator — the playbook unit.** The single strongest differentiator is the **playbook
unit: one concrete adaptation action × one actor × one climate zone, with the maladaptation trap
named inline** — the only artifact in the landscape shaped like the decision a local actor actually
faces, and (uniquely) **open, forkable, machine-readable, equity- and maladaptation-screened, and
multilingual**. Reinforcing differentiators:

- **Maladaptation + equity + non-partisan triple-screen, CI-enforced** — a structural quality bar no
  incumbent has; turns IPCC's maladaptation *concept* into a shippable *gate* with the trap named at
  the point of action ("AC-only response → grid strain + worse urban heat island"; "seawall →
  downstream risk-shift").
- **Open + machine-readable + forkable (MIT / CC-BY-4.0, validated JSON export)** — adopt-and-run,
  self-host, no lock-in; survives the funding/political shocks that threaten federal portals.
- **Privacy-absolute** — zero telemetry/PII, CSP `connect-src 'none'`, egress E2E — a trust asset for
  frontline/vulnerable users wary of surveillance.
- **Accessibility + plain-language as gates** — WCAG 2.2 AA + multi-AT manual audit, plus a CI
  readability gate, beats every incumbent site reviewed.
- **Honest, outcome-based, non-vanity metrics + transparent per-source `reusePermitted` provenance** —
  a credibility moat vs. advocacy-flavoured or download-counting incumbents, and a trust signal that
  lets a downstream reuser re-cite confidently.
- **The under-served middle** — small clinics, schools, mutual-aid groups, small local-gov: too small
  for C40's big-city framing, too institutional for Ready.gov's household tips.

## Problem & beneficiaries

**The problem.** The authoritative knowledge base for climate adaptation — IPCC AR6 WGII, the US
National Climate Assessment and Climate Resilience Toolkit, UNDRR's Sendai guidance, national
adaptation plans, and a large grey literature of city and NGO toolkits — is *vast, fragmented,
and largely unactionable for the people who must act locally*. It is written for policymakers and
specialists, scattered across hundreds of PDFs, frequently paywalled or restrictively licensed,
overwhelmingly English-only, and pitched at national/global scale rather than "what do *we*, this
neighbourhood / small town / school / clinic / mutual-aid group, do on Monday." Communities that
most need adaptation — lower-income, rural, informal, and frontline communities — have the least
access to consultants who would otherwise bridge that gap. Meanwhile, well-meaning action
sometimes makes things worse (maladaptation), because the traps are documented in the literature
but not surfaced at the point of action.

**Who is helped (beneficiaries).**
- **Local actors who must adapt with limited capacity:** small-town and local-government staff,
  community-based organizations, mutual-aid and neighbourhood groups, schools, small clinics,
  faith and civic groups, and resilience volunteers — people implementing adaptation without a
  consultant on retainer.
- **Frontline and vulnerable communities** disproportionately exposed to heat, flooding,
  drought, wildfire smoke, and coastal hazards, including elderly, disabled, low-income, and
  low-English-proficiency residents — the equity focus is explicit, not incidental.
- **Adaptation intermediaries** — extension services, resilience networks, libraries, and NGOs —
  who need a free, accurate, brandable, translatable body of playbooks to hand to communities
  instead of rebuilding it.

**Verified need / partner org: TO BE SECURED.** The general need is well-evidenced by the
authoritative literature itself (every major assessment names the "adaptation implementation
gap"). But a *specific* verified need — which hazards, which regions, which actors, in which
languages — must come from a named partner. No community, local government, or adaptation network
is named and no agreement is on file. We treat the need as **well-supported in general but
unverified in specifics** until at least one named partner confirms it in writing (letter of
support or lightweight MOU) and identifies priority hazard(s), region(s), actor(s), and
language(s). Foundation and pipeline work (M0–M1) proceeds on the general need; partner-specific
endorsement is required before the *Definition of Shipped* is met.

## Goals and non-goals

**Goals.**
- Build an **openly-licensed, source-cited, reviewed playbook corpus** for community climate
  adaptation, each playbook traceable to named authoritative sources.
- Make playbooks **findable by situation** — indexed by hazard × actor × climate zone/region —
  so users get guidance relevant to *their* context, not a global average.
- Enforce **accuracy + maladaptation + equity review** on every playbook as a hard gate, with
  **credentialed expert sign-off** wherever a playbook touches a high-stakes sub-domain.
- Make **currency machine-checkable**: every source is **edition-pinned** (assessment cycle, e.g.
  AR6 vs AR7, NCA5 vs NCA6), archived (snapshot URL + content-hash), and every quantitative claim is
  anchored to a specific source — so staleness and traceability are detectable mechanically.
- Make **plain language a hard, gated quality attribute** (a CI readability/reading-grade check),
  not just an aspiration — the corpus exists to be usable by low-capacity, low-English-proficiency
  actors.
- Keep the project rigorously **non-partisan and action-first**: evidence-based, no-regrets /
  low-regret actions; no blame, attribution debate, or partisan policy advocacy.
- Ship the corpus as both a **human-readable static site** and a **machine-readable export**, with
  print/offline-friendly outputs, under MIT (code) / CC-BY-4.0 (content).
- Be genuinely **free and private**: no accounts, ads, telemetry, paywall, or PII.
- Support **internationalization** with at least one non-English localization, accuracy-reviewed.
- Be **adoptable** by a named partner community/organization in their region and languages.

**Non-goals (constraints that define the project).**
- **Not original climate science.** No new projections, regional modelling, forecasts, or
  attribution claims — we distil and cite existing authoritative guidance.
- **Not advice, and not a substitute for professionals.** No high-stakes structural/civil
  engineering designs, no medical treatment instructions (e.g. treating heat stroke), no legal or
  insurance/financial advice, no zoning/permitting determinations. We say *when to call a
  professional* and link official guidance.
- **Not advocacy or partisan.** Not a campaign tool, not a policy-position platform, not a place
  for emissions/mitigation-politics debate. (Adaptation actions with mitigation co-benefits may be
  noted factually, but mitigation is out of primary scope.)
- **Not a live system.** Not real-time alerts, forecasts, hazard maps, or sensor integration; not
  a two-way comms or coordination tool.
- **Not a data-collection product.** No user accounts, profiles, analytics, or server-side PII.
- **Not greenwashing or vendor lead-gen.** No product endorsements; no content that primarily
  serves a for-profit (no "buy this brand of …"). Product-neutral throughout.
- **Not content we cannot source-verify, license-clear, and review.** If we can't cite it,
  clear its license, screen it for maladaptation, and have it reviewed, we don't ship it.

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. Baselines are zero at project start unless noted. Because
we collect **no telemetry**, reach is measured by partner/adopter self-report, an honest
privacy/measurement trade-off.

| Outcome | Baseline | Target (first 12 months post-launch) | How measured (privacy-preserving) |
| --- | --- | --- | --- |
| Reviewed playbooks shipped (accuracy + maladaptation + equity reviewed) | 0 | ≥ 12 playbooks across ≥ 3 hazards, each source-cited + signed off | In-repo review log |
| Hazards × climate-zone coverage | 0 | ≥ 3 hazards each covered for ≥ 2 distinct climate zones/regions — a zone counts as "covered" only when **≥ 1 region-appropriate source** is cited (not merely a zone-matched US/EU source) | Coverage matrix + per-pack source-geography declaration in repo |
| Plain-language readability | n/a | 100% of playbooks meet the agreed readability/reading-grade target (per the plain-language ADR) | CI readability gate + review log |
| Expert sign-offs on escalated sub-domains | 0 | 100% of high-stakes-touching playbooks carry a credentialed expert sign-off | Review log (named credential) |
| Partner communities/orgs adopting or endorsing | 0 | ≥ 1 named partner adopts; goal 3 | Signed letters of support / MOUs (manual record) |
| Languages fully localized (UI + ≥ 1 playbook) | 1 (en) | ≥ 2 languages, translations accuracy-reviewed | Translation completeness check in CI + review log |
| Maladaptation-screen coverage | 0 | 100% of playbooks carry a completed maladaptation + equity screen | Review log field, CI-enforced presence |
| Source license clearance | n/a | 100% of cited sources have a recorded, verified license/terms; 0 verbatim reuse of restricted text/figures | Provenance log + CI citation/license check |
| Communities reached (adopter-reported, opt-in) | 0 | **Aspirational / best-effort:** ≥ 2,000 distinct community actors/users reached (denominator: distinct actors, not page views or downloads) over a rolling 12-month window. With zero telemetry and self-report only, this figure is explicitly best-effort and unverifiable in the strict sense — it is a directional goal, not a hard gate | Adopter self-report via standard template (no in-app tracking) |
| Privacy posture | n/a | 0 telemetry endpoints, 0 third-party trackers, 0 PII fields | Static CI audit + runtime network-interception E2E (CSP `connect-src 'none'`) |

We deliberately avoid vanity metrics (page views, stars, downloads alone). "Communities reached"
counts **distinct community actors/users** over a rolling 12-month window starting at production
launch; an adopter counts a community **once per reporting period** across touchpoints, overlaps
between adopters are de-duplicated best-effort at roll-up by the steward, and estimates are
recorded **as estimates**, separate from confirmed counts. **Adopter self-report template fields:**
adopter name; reporting period; channel(s); region(s)/language(s) served; **distinct actors
reached (confirmed)**; estimated additional reach (flagged); de-dup notes; and a free-text
outcomes note (what was actually implemented, if known — the closest proxy we have to "adaptation
delivered").

## Scope

**In scope.**
- A **playbook content schema** (hazard, actor, climate-zone/region applicability, **jurisdiction /
  context caveats**, language, action steps, options-by-scale/budget, equity considerations,
  maladaptation warnings, success-measures, **claim-anchored** source citations with **edition
  pinning** + **archived snapshots**, review + expert-sign-off status, license).
- An **authoring + validation pipeline**: structured Markdown/MDX + frontmatter, CI checks for
  schema validity, required citations, license clearance, dead links, review/sign-off completeness,
  presence of maladaptation + equity + non-partisan screens, a **plain-language readability gate**,
  and a **source-edition / archived-snapshot presence** check.
- A **static browsable site** with hazard × actor × climate-zone faceted navigation; a
  **machine-readable export** (JSON) of the whole corpus; **print/offline-friendly** outputs.
- **Provenance + review log** for every playbook (sources, retrieval dates, reviewers, expert
  sign-offs, maladaptation/equity/non-partisan screen results).
- **i18n framework** + message extraction + at least one non-English locale (UI + ≥ 1 playbook).
- A reviewed initial corpus across priority hazards/zones (heat, urban flooding, drought-water,
  wildfire smoke, coastal/storms — sequenced).

**Out of scope (explicit).**
- Original climate modelling, projections, forecasts, attribution, or hazard mapping.
- High-stakes engineering designs, medical treatment instructions, legal/insurance/financial
  advice, permitting/zoning determinations (link out + "when to call a professional").
- Mitigation/emissions-policy content, advocacy, campaigning, or partisan policy positions.
- Real-time alerting, sensor/IoT, two-way coordination, or any live system.
- User accounts, cloud sync, social features, analytics, telemetry, ads, or monetization.
- Any content we cannot source-verify, license-clear, maladaptation-screen, and review.

## Solution approach & architecture

**Overview.** A **content-first, static-first** project. The corpus is authored as structured
files, validated in CI, and rendered to (a) a static browsable site and (b) a machine-readable
JSON export. No backend or database is required; the only network need is the initial page load.
This is deliberately *not* the offline-first PWA pattern of `proper-prepper` — adaptation
playbooks are planning documents consulted ahead of time, so the priority is rigor, citeability,
reusability, and print-friendliness rather than runtime offline emergency use. (Print + a simple
"download this playbook" path covers offline reading without a service-worker dependency.)

**Components.**
- **Content corpus:** one file per playbook (structured Markdown/MDX with typed frontmatter),
  organized by hazard/actor/zone. The corpus *is* the product.
- **Schema + validation layer (TypeScript/ESM):** a typed playbook schema; a validator that runs
  in CI and locally, rejecting any playbook missing required fields (citations, license,
  review/sign-off status, maladaptation/equity/non-partisan screens).
- **Static site generator:** renders the corpus into a faceted, accessible browsable site
  (hazard × actor × climate-zone navigation, search). Generator chosen by ADR in M0
  (candidates: Astro / Eleventy / similar — weighted on accessibility, build simplicity, no
  client runtime, i18n support).
- **Machine-readable export:** the whole corpus serialized to validated JSON (and a small JSON
  index) so cities, NGOs, and translators can ingest it programmatically — reuse is a goal.
- **Print/offline outputs:** print-optimized CSS and per-playbook downloadable file (PDF or
  self-contained HTML) generated at build time, no server round-trip.
- **i18n layer:** UI message catalogs per locale; playbooks keyed by `(playbookId, lang)`;
  build-time completeness validation; safe fallback to English.
- **CI/build:** pnpm workspace; lint, typecheck, unit, schema validation, citation/license check,
  link check, a11y, a **plain-language readability gate**, a **source-edition + archived-snapshot
  presence** check, and a no-telemetry/no-PII audit.

**Authoring assistance (Claude API leverage — donated-lane drafting aid, human-gated).** Claude is
used as a *drafting accelerator only*, never as a decider, mapping directly onto the project's
guardrails and `CLAUDE.md`. The corpus is high-volume distillation work where this leverage is real:

1. **First-draft distillation.** Given pasted/linked *paraphrasable* authoritative text (NOAA CRT /
   CDC / IPCC), Claude drafts the `why/steps/measuringSuccess` sections at a target reading level —
   turning a long PDF into a Monday-action draft for a human to verify claim-by-claim.
2. **Region/zone re-drafting.** Take an approved playbook and re-draft it for a different zone/actor,
   **inserting `[NEEDS REGION-SPECIFIC SOURCE]` markers** everywhere the source basis changes — to
   fill the hazard × actor × zone matrix without over-generalizing a US-shaped source.
3. **Maladaptation / equity pre-screen assistant.** Claude *proposes* candidate maladaptation traps
   and equity gaps against the three screens for a human to confirm or reject (it raises recall on
   the hardest review step; **it suggests, it never approves**).
4. **Plain-language + accuracy-preserving translation drafts** for the i18n lane, always re-checked by
   a speaker + domain reviewer.

**Hard limits on the assistant (enforced by humans, not the model):** scientific accuracy is
**sourced, not generated** — **no fabricated projections, thresholds, statistics, or "typical"
numbers**; if a source doesn't support it, it doesn't ship. **Uncertainty is flagged, not smoothed**
(IPCC's own finding is that effectiveness varies by time and place — never present confident global
universals). **Region-correctness is human-verified** (Claude may *propose* zone applicability; a
reviewer confirms the source basis actually covers that jurisdiction). **Non-partisan + factual
framing is a human sign-off.** The **scope line is absolute** — Claude never emits treatment
instructions, structural/engineering designs, legal/insurance determinations, or real-time emergency
direction; it writes `whenToCallAProfessional` pointers a human verifies. **No self-approval** —
Claude is never `approvedBy`; credentialed expert sign-off is a human credential recorded with a name.

**Tech stack.** TypeScript, ESM, pnpm workspaces; static site generator (TBD by ADR); static
hosting (GitHub Pages / Netlify / Cloudflare Pages — no app server). Testing: unit (Vitest),
a11y (axe-core/pa11y), link checking, schema validation. License: MIT (code) / CC-BY-4.0
(content).

**Data model (playbook unit).**
```
Playbook {
  id: string                  // e.g. "extreme-heat-community-cooling-centre"
  title: localized string
  hazard: enum                // heat | urban-flooding | coastal-storm | drought-water | wildfire-smoke | ...
  actor: enum                 // local-gov | community-org | school | clinic | neighbourhood | household | ...
  appliesTo: zoneTags[]       // climate-zone scoping ONLY — advisory, not geolocation, not jurisdiction
  contextCaveats: {           // the region/jurisdiction gap: what a climate zone does NOT encode  (REQUIRED)
    jurisdiction,             // governance / legal context the playbook assumes (e.g. "US local-gov")
    assumptions,              // infrastructure, building stock, water rights, tenure assumptions
    transferabilityNote       // explicit "may not transfer to a zone-matched but institutionally different region"
  }
  scaleOptions: { lowCost, mediumCost, higherCapacity }   // options by budget/capacity, no products named
  sections: {
    why,                      // the risk this addresses (cited)
    whoItsFor, prerequisites,
    steps[],                  // the actionable playbook
    equityConsiderations,     // who is most at risk; how not to leave them behind; tests equity-MALADAPTATION
                              //   (e.g. cooling centre unreachable without transport; green gentrification)  (REQUIRED)
    maladaptationWarnings,    // documented traps that make things worse, named inline                 (REQUIRED)
    whenToCallAProfessional,  // the scope line: engineer/clinician/lawyer/finance                     (REQUIRED)
    activeEmergencyNote,      // distinct from the pro-advice line: "in an active emergency follow your
                              //   local emergency management / official alerts — this is preparation,
                              //   not real-time instruction"                                          (REQUIRED)
    measuringSuccess          // how a community knows it worked
  }
  claims: Claim[]             // per-claim anchoring: each quantitative/threshold claim -> sourceRef    (REQUIRED)
                              //   { text, sourceRef, quantitative: bool }  — reviewer attests every numeric claim maps to a source
  sources: Citation[]         // see Citation below
  reviewStatus: "draft" | "in-review" | "approved"
  reviewedBy: string          // domain reviewer (author of record)
  approvedBy: string          // distinct approver; MUST differ from reviewedBy (no self-approval)
  expertSignOff?: {           // REQUIRED if the playbook touches a high-stakes sub-domain
    domain, credential, name, date
  }
  screens: {                  // all three REQUIRED, recorded with outcome
    maladaptation: ScreenResult,
    equity: ScreenResult,
    nonPartisan: ScreenResult
  }
  reviewLogRef: string        // PR-tied, append-only review-log entry
  lastReviewed: date
  supersededBy?: string       // deprecation pointer: id of the playbook that replaces this one
  staleFlag?: boolean         // surfaced to USERS as a visible "last reviewed / may be stale" badge
  lang: string
  contentLicense: "CC-BY-4.0"
  contentVersion: string
}

Citation {
  org, title, url
  retrievedDate                // when we last fetched it
  sourceEdition: string        // REQUIRED — assessment cycle / edition (e.g. "AR6 WGII", "NCA5") so
                               //   staleness is detectable mechanically, not only by lastReviewed age
  archivedSnapshotUrl: string  // REQUIRED — Wayback / Perma.cc archive of the cited version
  contentHash: string          // hash of the retrieved text, so SILENT upstream edits to a live URL
                               //   (e.g. a CDC heat threshold changed at the same URL) are detectable
  sourceLicense, reusePermitted
}
```

**Key decisions (to be recorded as ADRs in M0).**
1. **Content format** (MDX vs. Markdown-with-frontmatter vs. structured JSON) and how
   citations/review/screen status are enforced in CI. *Decided first* — schema + tooling depend on it.
2. Static site generator + faceted-navigation approach (a11y + zero/minimal client runtime + i18n).
3. Machine-readable export shape (JSON Schema for the corpus) and stable IDs for external reuse.
4. Hosting target and content-versioning strategy.
5. Print/offline output approach (print CSS vs. build-time PDF).
6. Climate-zone/region taxonomy (e.g. Köppen-Geiger zones and/or IPCC AR6 reference regions) used
   for `appliesTo` — picked from an authoritative, openly-licensed classification — **plus the
   `contextCaveats`/jurisdiction overlay** that records the governance/infrastructure context a
   climate zone cannot encode.
7. **Plain-language readability metric + target** (and how it is checked in CI across languages,
   given reading-grade scores are English-biased) — so "plain-language" is a measurable gate.

**Decision ordering.** ADR #1 (content format) and ADR #6 (zone taxonomy) are decided **before**
the playbook schema is finalized and before content is authored at scale — both are inputs to the
schema. Until they land, the schema above is **provisional**. TASKS.md sequences this explicitly.

## Data, licensing & compliance

**This section is load-bearing for a medium-risk, license-sensitive project. Be conservative.**

**Content sources (authoritative, license-checked per use).** Playbooks derive from:
- **US federal (generally public domain):** US Climate Resilience Toolkit, National Climate
  Assessment (NCA), NOAA, EPA, CDC (heat-health), USDA (extension/drought) — US-government works
  are generally not copyrighted, but **verify each** and watch for third-party material embedded in
  them.
- **IPCC (AR6, esp. WGII Adaptation):** text may be **quoted/cited with attribution**, but
  **figures, tables, and substantial verbatim text require IPCC permission** and have specific
  reuse terms. Default: **paraphrase and cite; do not reproduce figures/tables**; obtain permission
  before any figure reuse.
- **UN bodies (UNDRR/Sendai, UNEP, UN-Habitat, WMO):** much UN material is **CC BY 3.0 IGO**, but
  terms vary by document and some carry **NC** restrictions — **verify per document**.
- **WHO (heat-health, climate-health):** often **CC BY-NC-SA** — **non-commercial / share-alike**
  may conflict with our CC-BY-4.0 outputs, so we **paraphrase and cite, do not embed**, and verify.
- **National/sub-national plans (e.g. UK under OGL, EU, Australia, Canada):** licenses vary widely
  (Crown copyright/OGL, etc.); **verify each**; default to link + paraphrase.
- **City/NGO toolkits (C40, ICLEI, Global Covenant of Mayors, Red Cross Climate Centre):** often
  **all-rights-reserved or restricted** — **cite and link, do not copy**; never reuse logos/marks.

**Default reuse stance (conservative).** **Paraphrase and cite; do not copy verbatim; do not
reproduce figures, tables, maps, or logos; link to the source for anything we cannot license-clear.**
Every source is recorded with org, title, URL, retrieval date, license/terms, and a
`reusePermitted` determination. A source whose license is unclear or incompatible (NC/SA against
our CC-BY) is **linked, not embedded**. This is enforced by a CI citation/license check (a
playbook cannot ship with an unrecorded or unverified source).

**Our outputs:** code under **MIT**; content under **CC-BY-4.0**. Because CC-BY-4.0 permits
commercial reuse, we must not incorporate **NC** or incompatible-**SA** source text into our
content — hence the paraphrase-and-cite default.

**Climate-zone taxonomy provenance.** The `appliesTo` zone taxonomy (ADR #6) must itself come from
an openly-licensed, authoritative classification (e.g. Köppen-Geiger maps published under an open
license, and/or IPCC AR6 reference regions) — recorded with its own license/provenance.

**Climate zone ≠ adaptation context (region/jurisdiction rule).** `appliesTo` is **advisory
climate-zone scoping only**. Köppen-Geiger captures *climate*, but adaptation is driven by
governance, infrastructure, building stock, water rights, tenure, and jurisdiction — which a climate
zone does not encode. Two Cfa cities (a US Gulf city vs. a South Asian megacity) need very different
flooding playbooks. Every playbook therefore records `contextCaveats` (jurisdiction + assumptions +
transferability note), and a zone is **not counted as "covered"** in the coverage matrix until at
least one **region-appropriate** source is cited — not merely a zone-matched US/EU source. Each pack
carries a **source-geography declaration**, an explicit counter to the structural bias toward
US/EU/UN-English sources versus the disproportionately Global-South equity beneficiaries.

**Source currency & integrity (edition-pinned, archived, claim-anchored).** Because IPCC's own
finding is that an adaptation effective now "might not work in 20 years, or in other places," currency
is the core risk. Every `Citation` records a **`sourceEdition`** (assessment cycle — AR6 vs a future
AR7, NCA5 vs NCA6) so staleness is mechanically detectable, an **archived-snapshot URL**
(Wayback/Perma.cc) plus a **content-hash** so *silently updated* guidance at a live URL is visible
(the link-checker catches dead links but not same-URL edits), and **per-claim anchoring** so every
quantitative/threshold claim traces to a specific source rather than the playbook's `sources[]` bag.
CI asserts presence of `sourceEdition` + archived snapshot; the reviewer attests every numeric claim
is mapped.

**Privacy / PII stance.** **Zero PII.** No accounts, analytics, telemetry, third-party scripts, or
cookies beyond what static hosting requires. The site asks users to self-select hazard/actor/region
client-side; this selection is **never transmitted or stored server-side** (no geolocation, no
tracking). Enforced and audited in CI.

**Non-partisan / civic provenance.** Because adaptation is politically contested, each playbook
carries a **non-partisan screen**: actions must be supported by the cited authoritative evidence
base, framed as practical no-/low-regret measures, and free of blame, attribution argument, or
partisan policy advocacy. The screen result is recorded in the review log.

**Distributive / relocation actions (managed retreat, buyouts, zoning).** Some adaptation actions —
managed retreat, buyouts, zoning, insurance — are *intensely* distributive and political. Financial
and insurance dimensions remain out of scope (omit or mark "not advice" + link official guidance), but
managed retreat is **adaptation-core, not financial-only**: it is described **factually only**
(the options, who decides, who bears the cost) and **never advocated**, and it is a non-partisan-screen
focus item.

**Attribution & endorsement.** Source agencies are credited per playbook and in a credits page. We
do **not** imply endorsement by any cited body. A prominent disclaimer states the corpus is not an
official government/agency product and is **not professional advice**.

**Two distinct disclaimers.** The professional-advice line ("not a substitute for a licensed
engineer/clinician/lawyer/financial professional") is separate from a distinct **active-emergency
banner**: *"In an active emergency, follow your local emergency management and official alerts — this
is preparation guidance, not real-time instruction."* Because users will reach for a cooling-centre or
flood playbook *mid-event*, this banner (the climate analog of a medical disclaimer) is a required,
CI-checked playbook element, surfaced visibly in the rendered site, not folded into the
professional-advice line.

## Quality, review & risk gates

**Risk tier: medium**, with **mandatory escalation to high (credentialed expert sign-off before
merge)** for any playbook that touches a high-stakes sub-domain. Mis-stated or maladaptive guidance
can waste resources or create false safety.

**Required reviews before a deed is "done":**
- **Code/site tasks:** maintainer code review + CI green (lint, typecheck, unit, schema validation,
  citation/license check, link check, a11y, **plain-language readability gate**, **source-edition +
  archived-snapshot presence check**, no-telemetry/no-PII audit).
- **Content tasks (medium risk):** a domain reviewer verifies every claim against the cited
  authoritative sources (**every quantitative/threshold claim mapped to a specific source via the
  `claims[]` anchors**, against the **edition-pinned** citation), confirms the source basis actually
  covers the claimed jurisdiction (not just the climate zone), and the playbook passes **three
  mandatory screens**:
  1. **Maladaptation screen** — does any recommended action plausibly increase vulnerability
     (shifting risk in space/time, lock-in, equity harm, environmental harm, grid/water strain)?
     Documented traps must be named in the playbook itself.
  2. **Equity screen** — who is most at risk; could the action leave them behind or harm them; is
     the equity section present and substantive? Because IPCC frames maladaptation and equity as the
     same continuum, this screen explicitly tests for **equity-maladaptation** (e.g. cooling centres
     unreachable without transport; green gentrification displacing the residents the greening was
     meant to protect) rather than treating equity and maladaptation as independent.
  3. **Non-partisan screen** — action-first, evidence-based, no blame/attribution/advocacy; any
     distributive/relocation action (managed retreat, buyout, zoning) described factually, never
     advocated.
  - **Role separation & no self-approval.** Author (`reviewedBy`) and approver (`approvedBy`) must
    be **distinct people**. The domain-reviewer bar: demonstrable climate-adaptation/resilience
    competence.
  - **Scope-line enforcement.** No high-stakes engineering designs, medical treatment, or
    legal/financial advice — the `whenToCallAProfessional` section must be present and correct; we
    link out rather than improvise. The distinct **`activeEmergencyNote`** ("follow local emergency
    management / official alerts in an active event — this is preparation, not real-time instruction")
    must also be present and correct.
  - **Plain-language gate.** Every playbook must meet the agreed readability/reading-grade target
    (ADR #7), checked in CI — "plain-language" is enforced, not aspirational.
- **Expert sign-off (escalates to high risk):** a playbook touching a high-stakes sub-domain
  requires a **credentialed expert** sign-off recorded with their credential, e.g.:
  - structural/flood/coastal works → **licensed civil/structural/coastal engineer**;
  - heat-, smoke-, or water-health content → **qualified public-health / medical professional**;
  - drinking-water safety/treatment → **water/environmental-health professional**;
  - any insurance/buyout/financial dimension → **omit or mark "not advice" and link official
    guidance** (default: out of scope).
- **Tamper-evident review log.** Every approval writes a **PR-tied, append-only review-log entry**
  (PR #, commit SHA, `contentVersion`, reviewer + approver + any expert, sources checked + license
  determinations, and the three screen results). This is the auditable record the *Definition of
  Shipped* checks against.
- **Accessibility:** UI-affecting changes pass automated checks **and** a manual assistive-tech
  audit (NVDA+Firefox/Win, JAWS+Chrome/Win, VoiceOver+Safari/macOS·iOS, TalkBack+Chrome/Android,
  plus keyboard-only), signed off by a qualified accessibility reviewer, before each milestone exit
  and production release.

**Definition of Shipped (project-level).** A deployed, accessible, openly-licensed playbook commons
that: (1) contains only source-cited, accuracy-reviewed playbooks that pass the maladaptation,
equity, and non-partisan screens; (2) carries credentialed expert sign-off on every
high-stakes-touching playbook; (3) is browsable, machine-readable (open export), and
print/offline-friendly; (4) collects no telemetry/PII; (5) meets WCAG 2.2 AA; and (6) is
**adopted/endorsed by a named partner community/organization and available in that community's
priority region(s) and language(s).** Until a partner is secured, criterion (6) is **outstanding**
and the project is "publicly usable" but not yet "shipped" by Hee-Lee Oss's *delivered, not merged* bar.

**"Publicly Shipped (generic public good)" success state.** Criteria (1)–(5) can be met without a
partner. If, by a **decision point 6 months after the M4 production build is ready**, no partner is
secured, the steward + Hee-Lee Oss governance may declare **"Publicly Shipped (generic public good)"** —
deployed, announced, and distributed via adaptation/mutual-aid/community channels, outcomes tracked
by best-effort self-report. A later partner endorsement upgrades the status rather than gating
launch.

## Roadmap & milestones

Phased; each phase has measurable exit criteria. M0 is a thin cold-start foundation.

- **M0 — Foundation & cold-start (thin slice).**
  Goal: the schema, pipeline, and one fully-reviewed sample playbook.
  Exit criteria: **content-format ADR (#1), zone-taxonomy + jurisdiction-overlay ADR (#6), and
  plain-language readability ADR (#7) recorded before** the playbook schema + provenance/review-log +
  three-screen format are finalized; site-generator, export-shape, hosting, and print ADRs recorded;
  the schema includes `contextCaveats`/jurisdiction, per-claim `claims[]` anchoring, the distinct
  `activeEmergencyNote`, and a `Citation` with `sourceEdition` + `archivedSnapshotUrl` + `contentHash`,
  plus a `supersededBy`/stale-flag deprecation path; repo builds via pnpm; CI runs lint/typecheck/
  unit/schema-validation/citation+license-check/**source-edition+archived-snapshot presence**/
  **plain-language readability**/link-check/axe and a no-telemetry audit (CSP `connect-src 'none'` +
  runtime network-interception E2E); **one sample playbook** ("extreme-heat community cooling centre")
  renders from the schema, fully source-cited (edition-pinned, claim-anchored), with the active-emergency
  banner and a visible "last reviewed / may be stale" badge, all three screens completed (equity screen
  testing equity-maladaptation), and domain + (heat-health) expert sign-off recorded.

- **M1 — Pipeline & first region/hazard pack.**
  Goal: the real authoring/delivery loop and a first coherent pack for one climate zone.
  Exit criteria: authoring + validation tooling usable by contributors, shipped early as a
  **playbook stub / contribution template + authoring CLI** so partners/translators can fork-and-fill
  (operationalizes low-lock-in, de-risks bus-factor); static site with hazard × actor × zone faceted
  navigation; machine-readable JSON export validates; print/offline output per playbook; ≥ 3 playbooks
  for **one** climate zone, each reviewed + screened (expert sign-off where escalated), each carrying a
  **per-pack source-geography declaration** and ≥ 1 region-appropriate source so the zone genuinely
  counts as "covered"; WCAG 2.2 AA pass with manual AT audit.

- **M2 — Expert-review & non-partisan gating hardened.**
  Goal: make the high-risk gates real and repeatable.
  Exit criteria: documented expert-sign-off process + credential bar per sub-domain operational
  (≥ 1 real expert sign-off on file beyond M0); maladaptation/equity/non-partisan screens enforced
  in CI (a playbook cannot merge without all three recorded — the equity screen testing
  equity-maladaptation); "not advice" + when-to-call-a-pro framing **and** the distinct
  active-emergency banner present on every playbook; plain-language + edition/archived-snapshot gates
  enforced on every playbook; corpus expanded to ≥ 6 reviewed playbooks.

- **M3 — i18n & regional/hazard expansion.**
  Goal: cover more hazards × zones and at least one non-English locale.
  Exit criteria: i18n framework with build-time completeness check; ≥ 1 non-English locale complete
  for UI + ≥ 1 playbook (accuracy-reviewed); ≥ 3 hazards each covered for ≥ 2 climate zones, where
  each zone is "covered" only once a **region-appropriate source** (not a zone-matched US/EU source) is
  cited; safe locale fallback verified.

- **M4 — Partner adoption, deployment & sustainability.**
  Goal: secure a partner, deploy, and meet the full Definition of Shipped.
  Exit criteria: ≥ 12 reviewed playbooks; **named partner endorsement/adoption on file**
  (verifiedNeed = true); production deployment with content-versioning; outcomes-tracking process
  (adopter self-report) + re-review cadence operational.

Dependencies: M1 depends on M0 (schema + sample). M2 depends on M1 (corpus + tooling). M3 depends
on M2 (stable, gated content to localize). M4 depends on M3 and on the **partner being secured**
(partner outreach starts in parallel from M1).

## Work breakdown

The itemized, schema-mapped backlog lives in **TASKS.md**, organized by the M0–M4 milestones above.
Each task maps to a Hee-Lee Oss Task JSON (see schema), is sized (small/medium/large), risk-tagged, and
names a reviewer. TASKS.md also includes acceptance criteria for the most important tasks per
milestone, milestone Definitions of Done, a backlog, and a complete example Task JSON.

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns the repo, roadmap, releases, schema, and review standards.
- **Code reviewers:** rotation of TS-competent contributors; one approval + CI green to merge.
- **Content/domain reviewers:** contributors with climate-adaptation/resilience competence; verify
  claims against sources and run the three screens.
- **Expert reviewers (risk-tier escalation):** credentialed professionals (civil/coastal engineer,
  public-health/medical, water/environmental-health) who sign off high-stakes-touching playbooks.
- **Accessibility reviewer:** contributor competent with assistive tech; performs manual audits.
- **Translation reviewers:** competent speakers per locale, paired with an accuracy re-check.
- **Steward (last-mile owner): TBD** — owns deployment, partner relationship, and getting playbooks
  into communities' hands.
- **Partner / requestor: TO BE SECURED** — a named community/local-gov/adaptation org confirming
  need (hazards, regions, actors, languages) and ultimately endorsing/adopting.
- **Hee-Lee Oss governance/board:** arbitrates edge cases, risk-tier and non-partisan decisions per the
  good-deed definition and conflict-of-interest checklist.

## Dependencies & integrations

- **External content sources:** IPCC AR6 WGII, US Climate Resilience Toolkit / NCA / NOAA / EPA /
  CDC / USDA, UNDRR/Sendai, WHO, UN-Habitat/UNEP/WMO, national/sub-national adaptation plans,
  city/NGO toolkits (all read-only references; license-checked per use).
- **Zone taxonomy:** an openly-licensed climate classification (Köppen-Geiger and/or IPCC AR6
  reference regions).
- **Tooling/libraries:** static site generator (TBD ADR), schema/validation (e.g. Zod/Ajv), test
  stack (Vitest, axe-core/pa11y), link checker, print/PDF tooling.
- **Hosting:** static host (GitHub Pages / Netlify / Cloudflare Pages) — no app server.
- **Hee-Lee Oss pieces:** Task schema (`packages/schema`), CLI workspace prep / PR flow (donated lane),
  good-deed definition & risk-tier governance, review/sign-off process.
- **Human/expert dependency:** domain reviewers, credentialed experts, and a partner org — the
  gating non-software dependencies.

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Recommending **maladaptation** (action that increases vulnerability) | Medium | High | Mandatory maladaptation screen per playbook; documented traps named in-content; expert sign-off for high-stakes sub-domains | Content reviewer |
| Inaccurate/outdated adaptation guidance causes wasted resources or false safety | Medium | High | Source-cited accuracy review against named authorities; expert sign-off where escalated; `lastReviewed` + re-review cadence | Content reviewer |
| Copyright/license misuse (IPCC figures, WHO NC, C40/ICLEI restricted, agency logos) | Medium | High | Paraphrase + cite default; never reproduce figures/tables/logos; per-source license determination + CI citation/license check; link-don't-embed for NC/SA/unclear | Maintainer |
| Politicization / perceived partisanship undermines trust | Medium | High | Non-partisan screen on every playbook; action-first, evidence-based framing; no blame/advocacy; governance arbitration | Maintainer |
| Crossing the scope line into pro engineering/medical/legal/financial advice | Medium | High | Explicit non-goals; mandatory `whenToCallAProfessional` section; "not advice" framing; expert-sign-off gate | Content reviewer / expert |
| Equity blind spots (guidance that ignores or harms vulnerable groups) | Medium | High | Mandatory equity screen + substantive equity section; reviewer checklist | Content reviewer |
| No partner secured (verified need unconfirmed) | Medium | High | Pursue named partner early in parallel; 6-month-post-M4 "Publicly Shipped (generic public good)" decision point so a finished corpus isn't stranded | Steward |
| Credentialed expert capacity is scarce | Medium | Medium | Recruit experts early; queue high-stakes playbooks; ship non-escalated playbooks first; backlog escalated ones until sign-off available | Maintainer |
| Content goes stale vs. updated assessments/guidance | High | Medium | `lastReviewed` dates + periodic re-review cadence; provenance log flags age; maintenance tasks | Content reviewer |
| Translation introduces accuracy errors | Medium | High | Translations accuracy-reviewed for meaning, not just fluency; speaker + domain pair | Translation reviewer |
| Scope creep into mitigation/advocacy/live systems | Medium | Medium | Explicit non-goals; backlog gate; governance review | Maintainer |
| Hostile fork implying official/agency endorsement | Low | Medium | Clear "not an official product / not advice" disclaimer; trademark notice; CC-BY attribution terms | Maintainer |
| Maintainer bandwidth / bus factor | Medium | Medium | Reviewer rotation, documented process, MIT/CC-BY low lock-in, machine-readable corpus | Maintainer |

## Security & privacy

**Threat surface.** A static, no-backend, no-PII content site has a small attack surface. Principal
concerns: (1) supply-chain risk in build dependencies, (2) third-party script/tracker creep,
(3) content integrity / misinformation, (4) hostile forks implying official endorsement.

**Controls.**
- **No secrets** in the project; nothing to leak. No API keys/tokens/credentials in code, logs, or
  receipts (per Hee-Lee Oss rule). Static hosting only.
- **No telemetry / no PII:** defense in depth — (1) strict CSP with **`connect-src 'none'`** and
  locked-down `script-src`/`img-src`/`font-src 'self'`; (2) a **runtime network-interception E2E**
  that fails the build on any unexpected outbound request; (3) a static CI audit for
  trackers/analytics/PII fields. User hazard/actor/region selection stays client-side.
- **Supply chain:** pinned/locked deps (pnpm lockfile), dependency review, minimal deps,
  Subresource Integrity where applicable, CI dependency audit.
- **Content integrity:** every playbook source-cited, review-gated, screened, and (where escalated)
  expert-signed; tamper-evident PR-tied review log; content-versioning so corrections propagate.
- **Abuse/misuse:** prominent "not an official product, not professional advice" disclaimer;
  trademark/branding terms; CC-BY attribution requirement; no logos/marks of cited bodies reused.

## Sustainability & maintenance

- **Ownership after delivery:** the **maintainer** owns schema/code/releases; the **steward** owns
  deployment and the partner relationship. Both **TBD** and must be named before M4.
- **Content freshness:** playbooks carry `lastReviewed`; a **periodic re-review cadence**
  (recommended annually and after any major assessment/guidance update, e.g. a new NCA or IPCC
  cycle) is enforced via maintenance tasks; stale units are flagged.
- **Outcomes tracking:** no telemetry, so adoption/reach is tracked via **adopter self-report** and
  a manual record of endorsements/MOUs — an explicit privacy/measurement trade-off.
- **Low lock-in:** MIT/CC-BY, static hosting, standard web tech, and a machine-readable open export
  keep the corpus forkable, ingestible, and cheap to run — improving long-term survivability and
  letting partners self-host.

## Adjacent opportunities

The plan already differentiates from **proper-prepper** (offline-first PWA) by going
content-first/static. The deeper, perpendicular bet is a **reusable "sourced-guidance engine"**
factored out of this project: the triple-screen + provenance/`reusePermitted` log + citation/license
+ edition/snapshot + plain-language CI checks + faceted static site + JSON export + i18n are **not
climate-specific**. Extracting them as a shared library/template lets sibling Track-7 deeds inherit
the rigor for free, with **climate-adaptation-guides as the reference implementation**:

- **first-aid-open** — same expert-sign-off + scope-line + "when to call a professional" pattern; the
  medical sub-domain is the highest-stakes reuse and validates the escalation gate.
- **water-quality-explainers** — shares the drought-water playbooks' source base (EPA/WHO) and the
  water/environmental-health credential bar; near-direct content overlap on the drought lane.
- **proper-prepper** — adaptation *planning* playbooks feed prepper *response* checklists; cross-link
  "prepare ahead (here)" ↔ "act during the event (there)"; shared hazard taxonomy.
- **open-gardening-guides** — drought-tolerant/heat-resilient landscaping shares content and the
  maladaptation lens (e.g. xeriscaping that depletes aquifers).
- **community-resource-maps** — the natural *delivery surface*: a cooling-centre/flood-shelter playbook
  links to a local-resource map; maps consume our JSON export, we consume their geography.

Lower-cost adjacencies on the **same engine, new corpus**: wildfire-smoke for schools/clinics,
coastal-storm for small ports, extreme-cold, and air-quality content packs; and a tiny standalone
**shared zone-taxonomy + provenance-vocabulary package** (ADR #6) other Hee-Lee Oss environment projects
cite, avoiding divergent region tagging.

## Open questions

1. **Partner org:** Who is the named partner community/organization? The portfolio implies a
   community effort but names none — a human decision is needed before *Definition of Shipped*.
2. **Priority hazards × regions × actors:** Which combinations are first (should be partner-driven)?
   Provisional first slice: **extreme heat** for **local-gov/community-org** actors.
3. **Priority languages:** First non-English locale is **TBD**, partner-driven once secured.
4. **Expert recruitment:** How do we source credentialed civil/coastal engineers, public-health,
   and water professionals for sign-off, and at what cadence/capacity?
5. **IPCC figure reuse:** Do we ever need IPCC permission for a figure, or is paraphrase-and-cite
   always sufficient (default: always sufficient; avoid figures)?
6. **NC/SA source handling:** Confirm the link-don't-embed stance for WHO (CC BY-NC-SA) and similar
   is sufficient to keep our CC-BY-4.0 outputs clean.
7. **Zone taxonomy:** Köppen-Geiger vs. IPCC AR6 reference regions vs. both — and the openly-licensed
   source for it (ADR #6). Can that taxonomy actually carry adaptation applicability, or do we need a
   coarse governance/infrastructure overlay (the `contextCaveats` field) to make it sound?
8. **Site generator, hosting, and print approach:** final ADR decisions (M0).
9. **Legal review:** is a one-time legal check of the paraphrase/citation/figure stance warranted?
10. **Source-geography balance:** how do we avoid shipping US/EU-shaped "global" playbooks when the
    equity beneficiaries are disproportionately Global-South — is a region-appropriate-source rule
    enough, or do we need Global-South co-authors per zone?
11. **Plain-language measurement:** which readability metric/target is defensible across languages,
    given reading-grade scores are English-biased (ADR #7)?
12. **Currency vs. no-backend:** what is the lightest mechanism to detect a *superseded* source —
    archived snapshots + content-hash CI, or accept a manual cadence?
13. **Managed-retreat / distributive actions:** where exactly is the line between describing a
    politically charged adaptation option factually and being perceived as advocating it?
14. **Real-time misuse:** users *will* open the cooling-centre playbook mid-heatwave; beyond the
    active-emergency banner, should high-urgency playbooks carry a distinct "during the event" vs
    "before the event" split?
15. **Partner-first vs. generic-good sequencing:** does authoring a generic corpus before a partner
    risk building the wrong (US-default) thing, contradicting "region-driven by partner"?

## References

- Hee-Lee Oss work rules — `C:\code\hee-lee-oss\CLAUDE.md`
- Good-deed definition & risk tiers — `C:\code\hee-lee-oss\docs\good-deed-definition.md`
- Task schema — `C:\code\hee-lee-oss\packages\schema\src\schemas.ts`
- Portfolio roadmap — `C:\code\hee-lee-oss\planning\ROADMAP.md` (Track 7 — Environment)
- Sibling plan (style reference) — `C:\code\hee-lee-oss\planning\projects\proper-prepper\PLAN.md`
- Authoritative content sources (license-checked per use): IPCC AR6 WGII; US Climate Resilience
  Toolkit / National Climate Assessment / NOAA / EPA / CDC / USDA; UNDRR (Sendai); WHO; UN-Habitat /
  UNEP / WMO; national/sub-national adaptation plans; city/NGO toolkits (C40, ICLEI, Global Covenant
  of Mayors, Red Cross Climate Centre).
- Climate-zone classification (openly-licensed): Köppen-Geiger and/or IPCC AR6 reference regions.
- WCAG 2.2 AA (W3C Web Content Accessibility Guidelines).

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified against the first draft and **applied** to
this PLAN.md and the companion TASKS.md.

1. **Differentiated the architecture from `proper-prepper`.** Made it content-first/static-site +
   machine-readable export rather than reflexively cloning the offline-first PWA pattern, with an
   explicit rationale (playbooks are consulted ahead of time; print covers offline reading).
2. **Made "maladaptation" a first-class, named risk and a mandatory review screen** (not just a
   line in the risk table) — with concrete examples (seawall risk-shifting, AC-only heat lock-in).
3. **Added an equity screen as a required, CI-enforced playbook section**, reflecting that climate
   impacts fall hardest on the most vulnerable.
4. **Added a non-partisan screen** with action-first framing, since climate is contested civic
   terrain — recorded in the review log and enforced in CI.
5. **Built risk-tier escalation into the gate** (medium → high with credentialed expert sign-off
   when a sub-domain is high-stakes), instead of a flat "medium."
6. **Specified the credential bar per sub-domain** (civil/coastal engineer; public-health/medical;
   water/environmental-health) rather than a vague "expert."
7. **Defined a hard scope line** with a mandatory `whenToCallAProfessional` section in the schema,
   so the "not advice" boundary is structural, not just prose.
8. **Sharpened the licensing section per-source**, calling out IPCC figure restrictions, WHO
   CC BY-NC-SA conflicts with our CC-BY-4.0, and restricted city/NGO toolkits — with a
   link-don't-embed default and a `reusePermitted` determination field.
9. **Added a CI citation/license check** so a playbook cannot ship with an unrecorded/unverified
   source — making provenance a build gate, not a convention.
10. **Added a climate-zone taxonomy ADR (#6) with its own provenance**, since `appliesTo` is
    load-bearing and must use an openly-licensed classification.
11. **Sequenced the schema behind two ADRs (content format #1, zone taxonomy #6)** and marked the
    schema "provisional" until they land, mirroring the proper-prepper decision-ordering discipline.
12. **Replaced vanity metrics with outcome metrics** keyed to *playbooks reviewed*, *expert
    sign-offs*, *maladaptation-screen coverage*, and *communities reached* (distinct actors).
13. **Defined reach honestly** — distinct community actors over a rolling 12-month window, once per
    period, de-duplicated at roll-up, estimates flagged — with an adopter self-report template.
14. **Made "verifiedNeed = false / requestor = TBD" the honest default** across all tasks and stated
    the partner as TO BE SECURED in three places (summary, beneficiaries, governance).
15. **Added a "Publicly Shipped (generic public good)" success state** with a concrete 6-month
    post-M4 decision point so a finished corpus isn't stranded waiting on a partner.
16. **Added a machine-readable open export as a first-class deliverable** (not an afterthought),
    reinforcing reuse/low-lock-in and letting partners self-host.
17. **Added options-by-scale/budget to the schema** (`scaleOptions`) so playbooks serve low-capacity
    actors, with an explicit "no products named / product-neutral" constraint.
18. **Specified a measurable a11y support matrix and cadence** (NVDA/JAWS/VoiceOver/TalkBack +
    keyboard) consistent with the house standard.
19. **Hardened privacy to defense-in-depth** (CSP `connect-src 'none'` + runtime
    network-interception E2E + static audit), not a static grep alone.
20. **Added role separation / no-self-approval** (`reviewedBy` ≠ `approvedBy`) and a tamper-evident,
    PR-tied, append-only review log recording all three screen results and any expert sign-off.
21. **Scoped out mitigation/advocacy explicitly** while allowing factual mention of co-benefits, so
    the project stays adaptation-focused and non-partisan.
22. **Added an "experts are scarce" risk + mitigation** (recruit early; ship non-escalated playbooks
    first; queue escalated ones) so the high-risk gate doesn't stall delivery.
23. **Added a content-freshness cadence tied to assessment cycles** (new NCA/IPCC) rather than a
    generic "review sometimes."
24. **Added stable IDs + JSON Schema for the export (ADR #3)** so external reusers get a contract,
    not a moving target.
25. **Tightened the example Task JSON** to be schema-valid against `packages/schema` (every required
    field present; honest `verifiedNeed: false`; CC-BY-4.0 for content / MIT for code).

## Review sign-off

**Reviewer:** senior staff engineer + TPM (drafting author, self-review pass). **Date:** 2026-06-28.

**Completeness check.** All 17 required PLAN sections present and ordered per the spec. TASKS.md
present with schema-field mapping, five milestone tables (M0–M4), per-task acceptance criteria,
milestone Definitions of Done, a backlog, and one complete schema-valid example Task JSON.

**Correctness check.**
- **Schema validity:** the example Task JSON was checked field-by-field against
  `packages/schema/src/schemas.ts` — all `required` fields present; all enums
  (`type`/`lane`/`priority`/`riskTier`/`deliverable`/`tokenEstimate`/`status`) use legal values;
  `acceptanceCriteria` non-empty; `output`/`id`/`title`/`project` non-empty strings;
  `verifiedNeed` boolean (false). No `funded` tasks, so `fundedBudgetUsd` is correctly omitted.
- **Guardrails:** license/provenance (open/PD/CC only, paraphrase-and-cite default,
  per-source `reusePermitted`); privacy/PII (zero PII, defense-in-depth); non-partisan screen;
  expert sign-off + "not advice" framing for high-stakes sub-domains — all present and consistent
  between PLAN and TASKS.
- **Honesty:** partner and verified need marked **TO BE SECURED**; `verifiedNeed: false` and
  `requestor: TBD` are the default across tasks; success metrics are outcome-based, not vanity.

**Issues found and fixed during review.**
- Ensured the **maladaptation/equity/non-partisan screens are CI-enforced** (M2 task) and present in
  the schema, not merely described — fixed by adding `screens` to the data model and a CI task.
- Ensured **ADR ordering** (content-format #1 + zone-taxonomy #6 before schema) is reflected in
  TASKS dependencies, not only in prose — fixed in the M0 dependency column.
- Aligned **risk-tier escalation** language between PLAN gates and the per-task Risk column (escalated
  playbooks tagged `high` in TASKS).

**Outstanding (require a human decision, not a doc fix):** named partner/community; priority
hazard×region×actor and language; recruitment of credentialed experts; final ADRs (content format,
generator, hosting, print, export shape, zone taxonomy); optional one-time legal review of the
reuse stance. See *Open questions*.

**Sign-off:** Plan is internally consistent, guardrail-compliant, and ready for maintainer review.
A second, independent reviewer (and a credentialed domain expert) should review before M0 work
begins, per the no-self-approval rule.

## Changelog — v0.2 (analysis merged)

This version merges the findings of **COMPETITIVE-ANALYSIS.md** (the source of truth) into the plan.
All changes are additive/surgical; no guardrail was weakened and no facts or projections were invented.

**Correctness fixes applied:**
1. **Currency edition-pinning.** Added `sourceEdition`/assessment-cycle (AR6 vs AR7, NCA5 vs NCA6) to
   the `Citation` record so staleness is machine-checkable, not just `lastReviewed`-aged.
2. **Archived snapshots + content-hash.** Added `archivedSnapshotUrl` (Wayback/Perma.cc) + `contentHash`
   per source so *silent* upstream edits to a live URL are detectable; a CI presence check enforces it.
3. **Per-claim citation anchoring.** Added a required `claims[]` array mapping every quantitative/threshold
   claim to a specific source, plus a reviewer attestation — moving beyond a playbook-level `sources[]` bag.
4. **Region/jurisdiction gap.** Added a required `contextCaveats` (jurisdiction + assumptions +
   transferability) field distinct from `appliesTo`, made `appliesTo` explicitly climate-scope-only, and
   added a **region-appropriate-source rule** (+ per-pack source-geography declaration) before a zone
   counts as "covered" — countering US/EU/Global-North source bias.
5. **Plain-language CI gate.** Added ADR #7 (readability metric/target), a CI readability gate, a goal,
   a success-metric row, and a quality-gate clause — "plain-language" is now enforced, not aspirational.
6. **Active-emergency disclaimer.** Added a required `activeEmergencyNote` element and a distinct visible
   banner ("follow local emergency management in an active event — preparation, not real-time instruction"),
   separate from the professional-advice line.
7. **Equity-maladaptation overlap.** The equity screen now explicitly tests for equity-maladaptation
   (cooling centres unreachable without transport; green gentrification), per IPCC's single continuum.
8. **Managed-retreat / distributive actions.** Added explicit guidance that relocation/buyout/zoning are
   described factually (options + who decides + who bears cost) and never advocated.
9. **Aspirational reach metric.** The "≥ 2,000 reached" headline is now labelled best-effort/unverifiable
   (telemetry-free self-report), a directional goal not a hard gate.
10. **Deprecation/staleness UX.** Added `supersededBy` + a visible "last reviewed / may be stale" badge so
    currency is communicated to users, not only tracked in the log.

**Strategy integrated:**
- New **"Competitive landscape & differentiation"** section (US Climate Resilience Toolkit/NOAA,
  Georgetown Adaptation Clearinghouse, C40 Knowledge Hub, IPCC, Red Cross Climate Centre, Ready.gov,
  UNDRR/Climate-ADAPT/ND-GAIN) with the playbook unit as the single strongest differentiator.
- **Claude API leverage folded into architecture** as a human-gated drafting aid (distillation;
  region re-draft with `[NEEDS REGION-SPECIFIC SOURCE]` flags; maladaptation/equity pre-screen that
  proposes for human sign-off) with hard limits: no fabricated projections, uncertainty flagged,
  region/accuracy human-verified, non-partisan + scope-line human-enforced, no self-approval.
- **Ten optimizations folded into the Roadmap** (M0–M3 exit criteria) including the early authoring
  stub/contribution-template + CLI.
- New **"Adjacent opportunities"** section (reusable sourced-guidance engine shared with first-aid-open,
  water-quality-explainers, proper-prepper, open-gardening-guides, community-resource-maps).
- **Open questions merged** (source-geography balance, plain-language measurement, currency vs.
  no-backend, managed-retreat line, real-time misuse, partner-first sequencing).

**Preserved unchanged:** all existing guardrails (sourced to IPCC/NOAA/authoritative bodies;
non-partisan/factual; region-specific; not-a-substitute-for-local-authority; paraphrase-and-cite
currency; zero PII/telemetry; no self-approval; expert sign-off), the 17-section structure, the
vision, and Appendix A's record of the original 25 improvements. v0.1.0 → v0.2.0.
