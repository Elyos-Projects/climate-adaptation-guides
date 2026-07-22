# TASKS — climate-adaptation-guides (open community climate-resilience playbooks)

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-29 · Owner: TBD (maintainer) · Lane: donated

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against
`packages/schema/src/schemas.ts`. Field mapping:

- `id` — stable slug ID, e.g. `climate-adaptation-guides-arch-001`.
- `title` — the task title from the table.
- `project` — `"climate-adaptation-guides"`.
- `type` — one of `code | research | writing | data | design-spec | maintenance` (the "Type" column).
- `lane` — `"donated"` for all tasks here (no escrow/API spend). A `funded` task would require
  `fundedBudgetUsd`.
- `priority` — `high | medium | low`.
- `domain` — array, e.g. `["climate-adaptation","environment","public-safety","civic","software"]`.
- `riskTier` — `low | medium | high` (the "Risk" column). Content playbooks are **medium**, and
  **escalate to `high`** when they touch a high-stakes sub-domain (structural/coastal works,
  health, drinking-water safety) requiring credentialed expert sign-off.
- `urgent` — boolean (default `false`; adaptation is planning, not live response).
- `deliverable` — `pr | dataset | document | translation` (the "Deliverable" column).
- `tokenEstimate` — `small | medium | large` (the "Size" column).
- `status` — `open | in-progress | review | delivered | done` (all start `open`).
- `context`, `objective`, `acceptanceCriteria[]`, `output` — task narrative + checkable criteria.
- `resources[]` — source/reference URLs or repo paths.
- `requestor` — partner/requestor (**TO BE SECURED**; use `"TBD"` until a partner is named).
- `verifiedNeed` — **`false` until a named partner confirms need in writing** (honest default).
- `outputLicense` — `"MIT"` for code, `"CC-BY-4.0"` for content/translations.

**Reviewer column legend:** `maintainer` (code review), `a11y` (accessibility reviewer),
`content` (climate-adaptation domain reviewer), `content+expert` (domain reviewer **plus**
credentialed expert sign-off for high-stakes sub-domains), `translation+content` (competent speaker
paired with domain accuracy re-check).

**Content review rule (all `content*` tasks):** the author may **not** approve their own work —
`reviewedBy` (author) and `approvedBy` must be distinct people. Every playbook must record the
results of the **three mandatory screens** (maladaptation, equity, non-partisan) and, where the
sub-domain is high-stakes, a **credentialed expert sign-off** (with named credential). Each approval
writes a **PR-tied, append-only review-log entry** (PR #, commit SHA, `contentVersion`, reviewer +
approver + any expert, sources checked + license determinations, three screen results). This is the
auditable record the Definition of Shipped checks against.

**Sequencing rule (M0):** **ADR #1 (content format)**, **ADR #6 (zone taxonomy + jurisdiction
overlay)**, and **ADR #7 (plain-language readability metric)** are decided in `arch-001` **before**
the playbook schema (`data-002`) is finalized; until then the schema is provisional. `data-002`
therefore depends on `arch-001`.

---

## Milestone M0 — Foundation & cold-start

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-arch-001 | ADRs: content format (decide first), site generator, export shape, hosting, print, **zone taxonomy + jurisdiction overlay**, **plain-language readability metric** | design-spec | small | low | document | — | maintainer |
| climate-adaptation-guides-data-002 | Playbook content schema + provenance/review-log + three-screen format | data | small | low | dataset | arch-001 | maintainer, content |
| climate-adaptation-guides-ci-003 | CI gates: lint, typecheck, unit, schema validation, citation/license check, **source-edition + archived-snapshot presence check**, **plain-language readability gate**, link check, axe a11y, no-telemetry audit (CSP `connect-src 'none'` + runtime network-interception E2E) | code | medium | low | pr | data-002 | maintainer |
| climate-adaptation-guides-site-004 | Static site skeleton + machine-readable JSON export + faceted (hazard × actor × zone) navigation | code | medium | low | pr | arch-001 | maintainer, a11y |
| climate-adaptation-guides-content-005 | Sample playbook: "Run a community cooling centre in an extreme-heat event", source-cited + all three screens + heat-health expert sign-off | writing | small | high | document | data-002 | content+expert |

**Acceptance criteria — key tasks**

- **climate-adaptation-guides-arch-001 (ADRs):**
  - Records a decision for content format (#1) **first**, then site generator, export shape (with a
    JSON Schema + stable-ID convention), hosting, print/offline output, the **climate-zone
    taxonomy (#6)** with its openly-licensed source recorded **plus the `contextCaveats`/jurisdiction
    overlay** that records the governance/infrastructure context a climate zone cannot encode, and a
    **plain-language readability metric + target (#7)** and how it is checked in CI across languages.
  - Each ADR states the decision, options weighed (a11y, zero/minimal client runtime, i18n, license),
    and consequences; the schema and content tasks are explicitly gated behind ADR #1, #6, and #7.
- **climate-adaptation-guides-data-002 (playbook schema):**
  - Schema captures: `id`, localized `title`, `hazard`, `actor`, `appliesTo` (climate-zone tags,
    advisory only), **`contextCaveats`** (jurisdiction + assumptions + transferability note — the
    region/jurisdiction gap), `scaleOptions`, the required sections (incl. `equityConsiderations`,
    `maladaptationWarnings`, `whenToCallAProfessional`, **`activeEmergencyNote`**, `measuringSuccess`),
    **`claims[]`** (per-claim source anchoring for every quantitative/threshold claim), `sources[]`
    as `Citation` (org/title/url/retrievedDate/**`sourceEdition`**/**`archivedSnapshotUrl`**/
    **`contentHash`**/sourceLicense/**reusePermitted**), `reviewStatus`, `reviewedBy` (author),
    `approvedBy` (distinct), optional `expertSignOff` (domain/credential/name/date), `screens`
    (maladaptation/equity/nonPartisan results — all required, equity screen testing
    equity-maladaptation), `reviewLogRef`, `lastReviewed`, **`supersededBy`** + **`staleFlag`** (visible
    badge), `lang`, `contentLicense`, `contentVersion`.
  - Format follows the content-format ADR (arch-001), which lands first; schema is provisional until
    then.
  - Build-time validation rejects a playbook missing required citation/screen fields, missing
    `whenToCallAProfessional` or `activeEmergencyNote`, missing `contextCaveats`, any source missing
    `sourceEdition` or `archivedSnapshotUrl`, any quantitative claim not anchored in `claims[]`, where
    `approvedBy == reviewedBy`, or (when flagged high-stakes) missing `expertSignOff`.
- **climate-adaptation-guides-ci-003 (CI gates):**
  - CI fails on lint/type/unit errors, schema-validation failure, any **unrecorded or
    unverified-license source** (citation/license check), any **source missing `sourceEdition` or an
    archived snapshot**, any playbook **failing the plain-language readability target**, any **dead
    link**, any critical axe violation, and any unexpected outbound request.
  - The no-telemetry/no-PII check is defense in depth: static audit **plus** a runtime
    network-interception E2E that fails on any egress; CSP `connect-src 'none'` asserted. A static
    grep alone does not pass.
- **climate-adaptation-guides-content-005 (cooling-centre sample, high risk):**
  - Every claim is traceable to a cited authoritative source (US Climate Resilience Toolkit / CDC /
    NCA / WHO heat-health, etc.) with retrieval date, **`sourceEdition`** (e.g. "NCA5"), **archived
    snapshot URL**, license, and `reusePermitted` recorded; every quantitative/threshold claim
    (e.g. a heat-index trigger) anchored in `claims[]`; no verbatim copying of restricted text; no
    reproduced figures/logos.
  - `contextCaveats` records the jurisdiction/governance assumptions and a transferability note (the
    sample is not silently generalized to a zone-matched but institutionally different region).
  - All three screens completed and recorded: **maladaptation** (e.g. avoids AC-only lock-in /
    grid-strain framing), **equity** including **equity-maladaptation** (centres elderly, disabled,
    unhoused, low-income, isolated residents; addresses cooling-centre access for those without
    transport), **non-partisan** (action-first, no blame/advocacy).
  - `whenToCallAProfessional` present (heat-illness symptoms → emergency medical services / clinician;
    not treatment instructions) **and** a distinct `activeEmergencyNote` banner ("in an active heat
    emergency follow local emergency management / official alerts — this is preparation, not real-time
    instruction"); meets the plain-language readability target.
  - **Heat-health expert sign-off** recorded (qualified public-health/medical professional), by an
    approver distinct from the author; PR-tied review-log entry written.

**Definition of Done (M0):** ADRs recorded (content format + zone taxonomy/jurisdiction overlay +
plain-language metric first); playbook schema (incl. `contextCaveats`, `claims[]`, `activeEmergencyNote`,
edition-pinned + archived-snapshot `Citation`, `supersededBy`/stale badge) + provenance/review-log +
three-screen format defined and CI-validated; CI enforces
lint/type/unit/schema/citation+license/source-edition+snapshot/plain-language/link/a11y/no-telemetry
gates; static site skeleton renders a playbook from the schema (with active-emergency banner + stale
badge) and produces a valid JSON export; one source-cited, fully-screened, expert-signed-off sample
playbook ships.

---

## Milestone M1 — Pipeline & first region/hazard pack

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-tool-006 | Authoring + validation tooling: **playbook stub / contribution template + authoring CLI** (local validate, scaffold new playbook, review-log writer) so partners/translators fork-and-fill | code | medium | low | pr | data-002, ci-003 | maintainer |
| climate-adaptation-guides-site-007 | Print/offline-friendly per-playbook output + faceted browse/search polish | code | medium | low | pr | site-004 | maintainer, a11y |
| climate-adaptation-guides-content-008 | Playbook pack: urban-flooding for one climate zone (neighbourhood + local-gov actors) | writing | medium | high | document | content-005 | content+expert |
| climate-adaptation-guides-content-009 | Playbook pack: drought-water resilience for the same zone (community-org + household) | writing | medium | medium | document | content-005 | content |
| climate-adaptation-guides-a11y-010 | WCAG 2.2 AA hardening + manual assistive-tech audit | code | medium | low | pr | site-007 | a11y |

**Acceptance criteria — key tasks**

- **climate-adaptation-guides-tool-006 (authoring tooling):**
  - A **stub/contribution template + authoring CLI** lets a contributor scaffold a new playbook
    conforming to the schema (incl. `contextCaveats`, `claims[]`, `activeEmergencyNote`,
    edition-pinned citations), validate it locally (same checks as CI), and generate a
    correctly-formatted PR-tied review-log entry — shipped early to operationalize fork-and-fill.
  - Tooling refuses to mark a playbook `approved` without the three screens and (if flagged)
    expert sign-off recorded.
- **climate-adaptation-guides-content-008 (urban-flooding pack, high risk):**
  - Source-cited to authoritative guidance; **maladaptation screen explicitly addresses
    risk-shifting** (e.g. barriers/seawalls that displace flooding) and lock-in; equity + non-partisan
    screens recorded.
  - Any structural/coastal-works content carries **licensed civil/coastal-engineer sign-off** or is
    cut to planning-only with `whenToCallAProfessional` pointing to a licensed engineer.
  - Zone applicability (`appliesTo`) set from the ADR-#6 taxonomy; `contextCaveats` records the
    jurisdiction/infrastructure assumptions; the pack carries a **source-geography declaration** and
    the zone counts as "covered" only once **≥ 1 region-appropriate source** (not just a zone-matched
    US/EU source) is cited.
- **climate-adaptation-guides-a11y-010 (AA hardening):**
  - Automated axe/pa11y pass with 0 critical issues across all pages.
  - Documented manual audit across the support matrix (NVDA+Firefox/Win, JAWS+Chrome/Win,
    VoiceOver+Safari/macOS·iOS, TalkBack+Chrome/Android, plus keyboard-only per desktop browser),
    signed off by the qualified accessibility reviewer; cadence before milestone exit / release.

**Definition of Done (M1):** authoring + validation tooling usable by contributors; static site with
faceted navigation, search, and print/offline per-playbook output; machine-readable JSON export
validates; ≥ 3 reviewed + screened playbooks for one climate zone (expert sign-off where escalated);
WCAG 2.2 AA pass (automated + manual).

---

## Milestone M2 — Expert-review & non-partisan gating hardened

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-gov-011 | Expert-sign-off process + credential bar per sub-domain (recruit + document) | research | medium | medium | document | content-005 | maintainer, content |
| climate-adaptation-guides-ci-012 | Enforce maladaptation/equity/non-partisan screens + expert-sign-off presence in CI | code | small | medium | pr | data-002, ci-003 | maintainer, content |
| climate-adaptation-guides-content-013 | Add ≥ 3 more reviewed playbooks (wildfire-smoke for school/clinic; heat for household) to reach ≥ 6 | writing | large | high | document | content-005, ci-012 | content+expert |
| climate-adaptation-guides-content-014 | "Not advice" + when-to-call-a-pro + distinct active-emergency banner + plain-language pass across all existing playbooks | writing | small | medium | document | content-013 | content |

**Acceptance criteria — key tasks**

- **climate-adaptation-guides-gov-011 (expert process):**
  - Documents the credential bar per sub-domain (civil/coastal engineer; public-health/medical;
    water/environmental-health) and how sign-offs are recorded and verified.
  - At least one real credentialed expert is engaged and has signed off ≥ 1 playbook beyond the M0
    sample.
- **climate-adaptation-guides-ci-012 (screen enforcement):**
  - A playbook **cannot merge** unless `screens.maladaptation`, `screens.equity` (testing
    equity-maladaptation), and `screens.nonPartisan` are present with recorded outcomes, and unless
    the distinct `activeEmergencyNote` and the plain-language readability target are met.
  - A playbook flagged high-stakes **cannot merge** without a recorded `expertSignOff` (named
    credential); `approvedBy != reviewedBy` is enforced.
- **climate-adaptation-guides-content-013 (corpus to ≥ 6, high risk):**
  - Wildfire-smoke (school/clinic) content carries **public-health sign-off**; no medical treatment
    instructions (link out); equity centres respiratory-vulnerable populations.

**Definition of Done (M2):** expert-sign-off process + credential bar operational with ≥ 1 real
sign-off beyond M0; the three screens + expert-sign-off presence enforced in CI; "not advice" /
when-to-call-a-pro framing on every playbook; ≥ 6 reviewed playbooks in the corpus.

---

## Milestone M3 — i18n & regional/hazard expansion

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-i18n-015 | i18n framework (message extraction, locale negotiation + safe fallback, build-time completeness check) | code | medium | low | pr | site-007 | maintainer, a11y |
| climate-adaptation-guides-content-016 | Expand coverage: ≥ 3 hazards each for ≥ 2 climate zones | writing | large | high | document | content-013 | content+expert |
| climate-adaptation-guides-l10n-017 | First non-English locale (UI + ≥ 1 playbook), accuracy-reviewed | translation | medium | medium | translation | i18n-015, content-016 | translation+content |

**Acceptance criteria — key tasks**

- **climate-adaptation-guides-i18n-015 (i18n framework):**
  - Strings externalized; locale negotiation falls back safely to English (no blank/broken guidance);
    build-time completeness check in CI; framework works without a client runtime where possible.
- **climate-adaptation-guides-content-016 (multi-zone coverage, high risk):**
  - Coverage matrix shows ≥ 3 hazards each covered for ≥ 2 distinct climate zones; each playbook's
    `appliesTo` is zone-correct and `contextCaveats` records jurisdiction assumptions; **a zone counts
    as "covered" only once a region-appropriate source is cited** (per-pack source-geography
    declaration), countering US/EU source bias; escalated playbooks carry expert sign-off.
- **climate-adaptation-guides-l10n-017 (first locale):**
  - Translation is **accuracy-reviewed for meaning** (not just fluency) against the source playbook;
    derivative-content license/attribution respected; `contentLicense` = CC-BY-4.0; UI completeness
    check green.

**Definition of Done (M3):** i18n framework with build-time completeness check; ≥ 1 non-English
locale complete for UI + ≥ 1 playbook (accuracy-reviewed, safe fallback verified); ≥ 3 hazards each
covered for ≥ 2 climate zones.

---

## Milestone M4 — Partner adoption, deployment & sustainability

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-partner-018 | Secure named partner (community/local-gov/adaptation org): need, hazards, regions, actors, languages, endorsement | research | medium | medium | document | — | maintainer, steward |
| climate-adaptation-guides-content-019 | Expand to ≥ 12 reviewed playbooks (partner-prioritized once secured) | writing | large | high | document | content-016 | content+expert |
| climate-adaptation-guides-deploy-020 | Production deployment + content-versioning + "not official / not advice" disclaimer + attribution | code | medium | low | pr | a11y-010, i18n-015 | maintainer, steward |
| climate-adaptation-guides-ops-021 | Outcomes-tracking process (adopter self-report) + content re-review cadence | maintenance | small | low | document | partner-018 | maintainer, steward |

**Acceptance criteria — key tasks**

- **climate-adaptation-guides-partner-018 (secure partner):**
  - A named community/local-gov/adaptation org confirms the need in writing (letter of support or
    MOU) and identifies priority hazards, regions, actors, and languages.
  - On success, `verifiedNeed` flips to `true` and `requestor` is set to the named org across tasks.
- **climate-adaptation-guides-deploy-020 (production deploy):**
  - Static production build deployed over HTTPS; content-versioning so corrections propagate;
    machine-readable export published alongside the site.
  - Visible disclaimer: not an official government/agency product, **not professional advice**;
    CC-BY attribution + trademark terms present; no cited-body logos/marks reused.
- **climate-adaptation-guides-ops-021 (outcomes + freshness):**
  - Documented, privacy-preserving outcomes process (adopter self-report; no telemetry) using the
    standard template (adopter, period, channels, region(s)/language(s), **distinct actors reached
    (confirmed)**, flagged estimates, de-dup notes, outcomes note) over a rolling 12-month window;
    counts distinct actors (not page views/downloads), once per period, de-duplicated at roll-up.
  - Re-review cadence defined (annually and after a major assessment/guidance update, e.g. new
    NCA/IPCC cycle); stale-content flagging based on `lastReviewed`.

**Definition of Done (M4):** ≥ 12 reviewed playbooks; **named partner endorsement/adoption on file**
(verifiedNeed = true); production deployment with content-versioning; outcomes tracking + re-review
cadence operational. This satisfies the project-level *Definition of Shipped (partner-adopted)*.

**Decision point (so a finished corpus isn't stranded):** if no partner is secured by **6 months
after the M4 production build is ready**, the steward + Hee-Lee Oss governance declare **"Publicly Shipped
(generic public good)"** — criteria (1)–(5) met, deployed and distributed via
adaptation/mutual-aid/community channels, outcomes tracked by best-effort self-report. A later
partner endorsement upgrades the status rather than re-opening launch.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| climate-adaptation-guides-content-022 | Coastal / sea-level-rise playbook pack | writing | large | high | document | Requires coastal-engineer sign-off |
| climate-adaptation-guides-content-023 | Extreme-storm / wind playbook pack | writing | medium | high | document | Engineer/public-health sign-off as applicable |
| climate-adaptation-guides-content-024 | Low-literacy / easy-read playbook variants | writing | medium | medium | document | a11y + content review |
| climate-adaptation-guides-design-025 | License-clean pictogram/icon set for playbooks (multilingual, low-literacy) | design-spec | medium | low | document | Open-licensed assets only |
| climate-adaptation-guides-l10n-026 | Reach ≥ 3 fully localized languages (UI + key playbooks) | translation | large | medium | translation | translation+content review |
| climate-adaptation-guides-data-027 | "Maladaptation traps" reference dataset (cross-playbook, cited) | data | medium | medium | dataset | Reusable open dataset |
| climate-adaptation-guides-ops-028 | Annual re-validation pass against updated assessments/guidance | maintenance | medium | medium | document | Recurring |
| climate-adaptation-guides-sec-029 | Dependency / supply-chain audit + SRI hardening | maintenance | small | low | pr | Recurring |

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task. `verifiedNeed` is `false` and `requestor`
is `"TBD"` because **no partner is secured yet** (honest default per the plan). This is a `donated`
task, so `fundedBudgetUsd` is correctly omitted.

```json
{
  "id": "climate-adaptation-guides-arch-001",
  "title": "ADRs: content format (decide first), site generator, export shape, hosting, print, zone taxonomy + jurisdiction overlay, plain-language readability metric",
  "project": "climate-adaptation-guides",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["climate-adaptation", "environment", "civic", "software"],
  "riskTier": "low",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "small",
  "status": "open",
  "context": "climate-adaptation-guides is an open commons of practical, region-specific, evidence-based climate-resilience playbooks distilled from authoritative sources, reviewed for accuracy, screened for maladaptation and equity, and published under an open license. The playbook schema and authoring pipeline depend on two foundational decisions, so they are settled first: the content format and the climate-zone/region taxonomy used to make playbooks findable by situation.",
  "objective": "Record the foundational architecture decisions as ADRs: (1) content format FIRST (e.g. Markdown/MDX with typed frontmatter vs. structured JSON) including how citations/review/screen status are enforced in CI; (2) static site generator; (3) machine-readable export shape with a JSON Schema and stable-ID convention; (4) hosting target + content-versioning; (5) print/offline output approach; (6) the openly-licensed climate-zone taxonomy (Koppen-Geiger and/or IPCC AR6 reference regions) for the appliesTo field PLUS the contextCaveats/jurisdiction overlay that records governance/infrastructure context a climate zone cannot encode; and (7) the plain-language readability metric + target and how it is checked in CI across languages.",
  "acceptanceCriteria": [
    "ADR for content format (#1) is recorded FIRST and explicitly gates the playbook schema and content authoring",
    "ADR for the climate-zone taxonomy (#6) names an openly-licensed source, records its license/provenance, and defines the contextCaveats/jurisdiction overlay",
    "ADR for the plain-language readability metric + target (#7) is recorded and defines the CI readability gate (incl. cross-language handling)",
    "ADRs for site generator, machine-readable export shape (with JSON Schema + stable IDs), hosting + content-versioning, and print/offline output are recorded, each stating decision, options weighed (a11y, minimal client runtime, i18n, license), and consequences",
    "Each ADR is committed in-repo and is consistent with PLAN.md decision-ordering (schema and content tasks depend on ADR #1, #6, and #7)",
    "No secrets, tokens, or API keys appear in any ADR or committed file"
  ],
  "resources": [
    "C:\\code\\hee-lee-oss\\planning\\projects\\climate-adaptation-guides\\PLAN.md",
    "C:\\code\\hee-lee-oss\\docs\\good-deed-definition.md",
    "C:\\code\\hee-lee-oss\\packages\\schema\\src\\schemas.ts",
    "https://toolkit.climate.gov/"
  ],
  "output": "A pull request adding the foundational ADRs (content format first, site generator, export shape, hosting, print/offline, and climate-zone taxonomy) that gate the playbook schema and authoring pipeline.",
  "requestor": "TBD",
  "verifiedNeed": false,
  "outputLicense": "MIT"
}
```

---

## Generated task index

Every backlog row above now has a machine-readable, schema-valid `tasks/<id>.json` (validated
against the Hee-Lee Oss taskSchema). All tasks are `lane: donated`, `status: open`, `verifiedNeed: false`,
`requestor: "TBD"` (honest defaults: no partner secured yet). `outputLicense` is `MIT` for
code/`pr` deliverables and `CC-BY-4.0` for content/dataset/document/translation deliverables.
`riskTier` follows this file's policy (content playbooks `medium`, escalated to `high` where a
high-stakes sub-domain requires credentialed expert sign-off; tooling/infra `low`;
provenance/eval/governance `medium`).

**Fan-out:** none. The plan does not enumerate a concrete language set, zone set, or per-item list to
fan out across — languages and partner-prioritized hazards/regions are explicitly **TO BE SECURED**.
Each backlog row is therefore emitted as **one representative task**. The localization tasks
(`l10n-017`, `l10n-026`) and partner-driven content expansion (`content-019`) note that concrete
locales/items expand once a partner or community confirms scope. No languages, datasets, documents,
or beneficiaries were fabricated.

**Guardrails preserved (per CLAUDE.md refusal policy):** high-stakes content tasks (`content-005`,
`content-008`, `content-013`, `content-016`, `content-019`, `content-022`, `content-023`) carry the
credentialed-expert sign-off requirement, the three mandatory screens, `approvedBy != reviewedBy`,
and a "no medical/eligibility/treatment determinations — refer out via `whenToCallAProfessional`"
constraint in their `context`/`acceptanceCriteria`. No task authors refused content.

| Milestone | Task IDs |
| --- | --- |
| M0 | `arch-001` (seed), `data-002`, `ci-003`, `site-004`, `content-005` |
| M1 | `tool-006`, `site-007`, `content-008`, `content-009`, `a11y-010` |
| M2 | `gov-011`, `ci-012`, `content-013`, `content-014` |
| M3 | `i18n-015`, `content-016`, `l10n-017` |
| M4 | `partner-018`, `content-019`, `deploy-020`, `ops-021` |
| Backlog | `content-022`, `content-023`, `content-024`, `design-025`, `l10n-026`, `data-027`, `ops-028`, `sec-029` |

Total: 29 task files (`climate-adaptation-guides-<id>.json`), all schema-valid.
