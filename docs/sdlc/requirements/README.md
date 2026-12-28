# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK-001 · approved · source: requirements:stack

Product owner approved an all-Python, single-process stack (FastAPI, PostgreSQL, React) plus AWS, chosen to keep the risk engine, as-of guard, LLM extraction and verifier in one language for a solo ~6-week build.

- Backend: FastAPI 0.115 — keeps the unit-tested ASAS/SPARTAN rules, LightGBM+SHAP model, as-of data-access guard, and LLM extraction/verifier in one Python process with no cross-language handoff; biggest schedule saver for a solo AI-assisted build.
- Cloud: AWS — covers 'one small cloud deployment for demos' (single container + managed Postgres) on top of local Docker Compose; breadth of HIPAA-eligible services matters once a later phase uses real data.
- Database: PostgreSQL 16 — one event table read via the as-of function for timeline, rules and model; relational store suits date filtering; pgvector extension co-locates the LLM retrieval index with the event store; keeps data-access layer swappable for a future FHIR server.
- Frontend: React 19 — single codebase serving both mobile-style patient views and clinician desktop views with shared timeline/evidence components.

### REQ-SVC-001 · approved · source: requirements:services

Five approved runtime services support LLM extraction/summarization, evidence retrieval, background processing and invite/share email delivery.

- AI provider: Anthropic (Claude), SaaS, env ANTHROPIC_API_KEY — extracts findings from synthetic notes/imaging (tied to source sentence) and writes cited clinician summary + patient visit-prep sheet; receives synthetic data only.
- Vector store: pgvector (in PostgreSQL), known — retrieval index for cited-summary evidence lives inside the same event store; nothing extra to run.
- Embeddings: local model on the server, known — populates pgvector for evidence retrieval without sending text to a second outside vendor; key-free, self-contained.
- Queue: Redis (container redis:7-alpine) — background queue for slow LLM extraction and auto-rescore (E-9) so they don't block requests, supporting the under-60-second ingest-to-summary target.
- Email: SMTP server, SaaS, env SMTP_HOST/SMTP_PORT/SMTP_USER/SMTP_PASSWORD — sends clinician-invite (C-6) and patient share-link (P-3) emails; demo can also show the link on screen.
API keys/env needed: ANTHROPIC_API_KEY, REDIS_URL, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER (use placeholders such as <anthropic-api-key> and <smtp-password> when configuring; never real credentials).

### REQ-SCOPE-001 · approved · source: requirements:scope

Delivery scope is a lightweight, demo-only proof of concept on a fixed synthetic dataset, with upload/connectors, self-registration and billing explicitly excluded.

In scope: synthetic patient record and claims load (FHIR R4 + CSV); code normalization (ICD-10, LOINC, RxNorm); event deduplication; provenance-tagged unified event timeline; as-of cutoff/time-leakage guard; transparent ASAS referral + SPARTAN points rules engine; clinician timeline with source tags and drill-to-source; rules-based risk tiering (Insufficient history/Moderate/Low); Insufficient-history what-to-collect list; missing-evidence prompts; explainability contract (evidence for/against, alternative, criteria); one-page clinician case summary with suggested workup; flag-date replay; 'Synthetic data — not for clinical use' banner on every screen; demo login.
Out of scope / constrained: demo login only — no real identity provider or self-registration; synthetic dataset v0.1 only — upload and external connectors disabled; no payment, billing or subscription (internal demo tool).

### REQ-FEAT-001 · approved · source: requirements:feature:Sign-in & access

Covers demo-only authentication, role-based visibility differences between patient and clinician, and a mandatory synthetic-data banner.

- Demo sign-in and sessions: demo login only, no real identity provider or self-registration; sign-out ends session; idle sessions beyond lifetime expire and force re-login.
- Role-based access: patient, clinician and admin roles; patients see only organized data and suggested questions; clinicians see risk tier and score hidden from patients.
- Synthetic-data banner: visible 'Synthetic data — not for clinical use' banner on every screen in both patient and clinician views.

### REQ-FEAT-002 · approved · source: requirements:feature:Data ingestion

Covers loading synthetic records and claims, normalizing codes, deduplicating events, flattening into one event table, and enforcing the as-of time-leakage guard.

- Load synthetic patient records: load encounters, conditions, observations, medications, procedures, diagnostic reports and documents, each carrying and linked to its patient identifier.
- Load synthetic claims: link each claim to patient and encounter by identifier/date; retain provider specialty, place of service, pharmacy-fill fields.
- Normalize codes: map to ICD-10, SNOMED, LOINC, RxNorm, CPT; unmappable codes kept with original code and flagged unmapped, not dropped.
- Deduplicate events: collapse events appearing in both records and claims into one event while still citing both sources.
- Unified event table: flatten all sources into one provenance-tagged table (patient, time, type, code system/code, value/unit, provider specialty, source type, source reference, confidence); upload/external connectors disabled so no non-synthetic record can enter.
- As-of data access and leakage guard: all reads pass through one as-of function returning only events strictly before cutoff and excluding the axSpA diagnosis code; automated guard test fails and names the offending access if a feature reads on/after cutoff or bypasses the as-of function.

### REQ-FEAT-003 · approved · source: requirements:feature:Patient onboarding

Covers the clinician-invite-to-worklist loop: expiring invites, persona-based data connection, guided intake, and saving intake as a structured source.

- Clinician patient invite: signed-in clinician creates an expiring invite link associated with them; expired links refuse access and block intake start.
- Open invite and connect data: patient opens a valid unexpired invite and connects data, which in the demo means selecting one of six synthetic hero personas.
- Case appears in worklist: on completed intake, the case appears in the inviting clinician's worklist, attributed to that invite, with risk tier and one-line reason.
- Guided symptom intake: one question per screen with 'why we ask' notes, covering inflammatory-back-pain questions, NSAID response, family history, body map and onset age; onset age required to complete.
- Save intake as a source: completed intake saved as a structured FHIR QuestionnaireResponse and added to the event table tagged patient-reported.

### REQ-FEAT-004 · approved · source: requirements:feature:Patient timeline & visit prep

Covers the patient-facing plain-language timeline, visit-prep sheet, sharing, and post-workup update — all diagnosis- and risk-score-free.

- Patient health story timeline: records and claims merged into one plain-language timeline, items tagged Record/Insurance claim/You told us, gaps shown where a source has no data.
- Patient visit-prep sheet: plain-language sheet with patterns worth raising and suggested questions; no diagnosis, no likely-disease name, no risk score.
- Share case via link or QR: expiring link or QR code lets a clinician open the case without the patient retelling history; access denied after expiry.
- Post-workup patient update: after a ruled-out workup outcome, patient sees a plain, non-alarming update of what was checked and ruled out, without diagnosis or risk score.

### REQ-FEAT-005 · approved · source: requirements:feature:Clinician worklist & timeline

Covers the clinician's filterable, drill-down timeline and the risk-sorted worklist.

- Clinician unified timeline: filterable by source, specialty and body system, each event tagged by source; clicking an event opens its underlying source record in one click.
- Risk-sorted worklist: patients sorted by risk tier, each with a one-line reason and reachable-history indicator; filterable by tier; open a case in one click.

### REQ-FEAT-006 · approved · source: requirements:feature:Risk engine

Covers the transparent rules layer, the calibrated ML score with SHAP evidence, LLM-based finding extraction, and the pre-display citation verifier.

- ASAS and SPARTAN rules: transparent, versioned, unit-tested layer reporting criteria met/unmet/unknown-because-missing, reproducing published results; a rules hit can raise a patient only to Moderate, never straight to High.
- Calibrated risk score: model produces a calibrated probability from longitudinal event features; each score carries model and data versions.
- Evidence from model features: top features driving a score surfaced as evidence items tied to underlying events.
- Extract note and imaging findings: hosted LLM extracts findings from synthetic notes/imaging reports, stored as derived events with a pointer to the exact source sentence span; extraction service receives synthetic data only.
- Citation verifier: runs before the summary is shown and checks every sentence cites one or more pre-cutoff events; any uncited sentence is rejected.

### REQ-FEAT-007 · approved · source: requirements:feature:Case summary & referral

Covers the one-page clinician case summary and its explainability contract, missing-evidence and insufficient-history handling, flag-date replay, clinician feedback, auto-rescore, outcome capture, and packet export/view.

- One-page case summary: risk tier, top evidence linked to source, criteria met/unmet/unknown, suggested workup (e.g. CRP, ESR, HLA-B27, SI-joint MRI, rheumatology referral) with reasoning.
- Explainability contract: no flag shown unless it carries tier, evidence for, evidence against, leading alternative where one fits, criteria status, what is missing, and model/data versions; negative/normal results worded as 'lowers the likelihood' never 'rules out'; isolated positive HLA-B27 never sufficient for High.
- Evidence against and alternative: every summary lists counter-evidence and names a leading alternative when one fits.
- Missing-evidence prompts: gaps (e.g. no HLA-B27 on record) shown as both a gap and a suggested test.
- Insufficient-history state: thin/missing data (less than ~2 years reachable records with no completed intake, or missing onset age/symptom pattern) produces explicit 'Insufficient history' with a what-to-collect list; Low never shown in that case.
- Flag-date replay: replay engine as of past dates using only then-available data; reports earliest flag date.
- Clinician decision feedback: clinician records agree/disagree/need-more-info with a reason, stored with the model version used.
- Auto-rescore on new data: tier re-scores automatically on new intake/record, with a note on what changed and why.
- Workup outcome capture: clinician records confirmed/ruled out/alternative diagnosis; ruled-out lowers tier and updates patient view.
- Referral packet export: case exported as PDF and FHIR packet, each carrying summary, criteria status, cited evidence.
- Rheumatologist packet view: rheumatologist opens the same case summary plus full timeline, labs and imaging from the exported packet.

### REQ-FEAT-008 · approved · source: requirements:feature:Demo & evaluation

Covers the odyssey replay demo, the reproducible evaluation dashboard, per-journey reporting, and the seven scripted persona journey tests.

- Odyssey replay: side-by-side actual vs copilot timeline showing lead time and the facts nobody connected, labelled mechanical not clinical proof.
- Evaluation dashboard: reports lead time, sensitivity, PPV and calibration, reproducible from the fixed random seed; PPV shown at cohort prevalence and re-weighted to ~5% primary-care prevalence.
- Per-journey report: single command regenerates per-archetype sensitivity, false-High rate and lead time so hard-journey failure isn't hidden by an aggregate number.
- Persona journey tests: all seven scripted persona journeys meet defined pass tests using hero personas as fixtures, including the strong case flagged at least two years before diagnosis and the look-alike/fibromyalgia personas not reaching High.

### NFR-001 · approved · source: requirements:NFR-001

Security: sessions must end cleanly and credentials must never be stored in plain text.

Signing out ends the session; a session idle beyond its lifetime expires and forces re-login; any stored credential is held hashed, not plain text.

### NFR-002 · approved · source: requirements:NFR-002

Security: invite and share links must be time-limited.

Clinician invite links and patient share links are time-limited; once expiry has passed the link no longer grants access to start intake or open the case.

### NFR-003 · approved · source: requirements:NFR-003

Privacy: the product must run entirely on synthetic data with no path for real patient data to enter.

No real patient record can be entered; upload and external connector features stay disabled in the build; the hosted LLM receives only synthetic data.

### NFR-004 · approved · source: requirements:NFR-004

Privacy: risk tier/score and any diagnosis must never reach the patient side.

Clinician-only risk tier and score, and any diagnosis, are never exposed on the patient side; patients see only their organized data and suggested questions.

### NFR-005 · approved · source: requirements:NFR-005

Compliance: patient-facing content must stay free of diagnosis or risk language to keep FDA non-device CDS positioning.

The visit-prep sheet and post-workup update contain no diagnosis, no likely-disease name and no risk score.

### NFR-006 · approved · source: requirements:NFR-006

Performance: ingest-to-summary must complete under 60 seconds per patient in the demo.

Slow LLM extraction and auto-rescoring run off the request path on a background queue so a patient goes from ingest to summary in under 60 seconds. Target: under 60 seconds per patient.

### NFR-007 · approved · source: requirements:NFR-007

Performance: scripted demo flows must each complete within 5 minutes.

The scripted invite-to-case flow and the odyssey replay each run end to end in under 5 minutes. Target: under 5 minutes per scripted flow.

### NFR-008 · approved · source: requirements:NFR-008

Usability: the guided symptom intake must be completable in under 10 minutes.

Target: under 10 minutes for the guided symptom intake.

### NFR-009 · approved · source: requirements:NFR-009

Usability: the clinician case summary must be reviewable within a short visit.

The one-page clinician case summary is concise enough to review in under 2 minutes. Target: under 2 minutes.

### NFR-010 · approved · source: requirements:NFR-010

Accessibility: patient-facing content must be written at reading grade 8 or lower.

Patient-facing timeline and story content is written in plain language at reading grade 8 or lower. Target: reading grade 8 or lower.

### NFR-011 · approved · source: requirements:NFR-011

Compatibility: one responsive web app must serve both patient and clinician views cleanly.

A single responsive web app serves both mobile-style patient views and clinician desktop views, rendering cleanly on a phone and a clinic desktop alike.

### NFR-012 · approved · source: requirements:NFR-012

Maintainability: evaluation results must be reproducible from a fixed seed and recorded model version.

Evaluation figures regenerate from the fixed random seed and a recorded model version so reruns reproduce the same numbers; each score carries the model and data versions used. Target: reruns reproduce the same figures from the fixed seed.

### NFR-013 · approved · source: requirements:NFR-013

Maintainability: the data-access layer must stay swappable for a future FHIR server and real-data connectors.

The data-access layer is kept swappable so a FHIR server and real-data connectors can be added later without a rebuild.

### NFR-014 · approved · source: requirements:NFR-014

Compliance (accepted risk): production security certification is deliberately out of scope for this build.

Production security certification such as SOC 2 or HITRUST is deliberately excluded from this build; the design must not block it but it is not pursued for the proof of concept.

### NFR-015 · approved · source: requirements:NFR-015

Security (accepted risk): a full append-only audit log is deliberately out of scope for this build.

Role-based access structure is designed in, but comprehensive auditing of every data access and model output is deferred.

### NFR-016 · approved · source: requirements:NFR-016

Scalability (accepted risk): load testing is out of scope for this proof of concept.

Concurrent-user, throughput and large-volume performance are not validated for this proof-of-concept demo build.

### NFR-017 · approved · source: requirements:NFR-017

Compliance (accepted risk): clinical advisor sign-off is deferred and not on the critical path.

Rheumatologist review of the signal map, persona summaries and wording is deferred and not on the critical path for this build, so clinical correctness is not independently signed off in the proof of concept.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-28

**Capabilities in scope:** Synthetic patient record and claims load (FHIR R4 + CSV), Code normalization to a common clinical model (ICD-10, LOINC, RxNorm), Event deduplication across records and claims, Provenance-tagged unified patient event timeline, As-of data-access cutoff enforcing the time-leakage guard, Transparent ASAS referral + SPARTAN points rules engine, Clinician timeline with source tags and one-click drill to source, Rules-based risk tiering (Insufficient history / Moderate / Low), "Insufficient history" state with a "what to collect" list, Missing-evidence prompts (e.g. no HLA-B27 on record), Explainability contract: evidence for/against, alternative, criteria, One-page clinician case summary with suggested workup, Flag-date replay showing the earliest flag date, "Synthetic data — not for clinical use" banner on every screen, Demo login, Demo login only — no real identity provider or self-registration, Synthetic dataset v0.1 only — upload and connectors disabled, No payment, billing or subscription (internal demo tool)

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | Your risk engine is Python end to end — the unit-tested ASAS/SPARTAN rules, the LightGBM model with SHAP, the as-of data-access guard, and the LLM extraction and citation verifier. FastAPI keeps the API in the same language as that work, so the as-of function, the verifier and the model all live in one process with no cross-language handoff. For a solo, AI-assisted build on a ~6-week clock, keeping everything in one Python service is the single biggest schedule saver. |
| cloud | AWS | The PRD only needs 'one small cloud deployment for demos' on top of local Docker Compose — a single container for the web app and backend plus a managed Postgres. AWS covers that with room to grow toward the later real-data phase, where its breadth of HIPAA-eligible services matters once you move off synthetic data. For now it is a modest, standard target the team can stand up quickly. |
| database | PostgreSQL | Everything flattens into one event table that the timeline, rules and model all read through the as-of function — a relational store with strong indexing and date filtering is exactly the shape of that workload. PostgreSQL also carries the pgvector extension for the LLM retrieval the cited summaries depend on, so the event store and the retrieval index are the same database. It keeps the data-access layer swappable, as the PRD requires, for a later FHIR server. |
| frontend | React | The PRD calls for one responsive web app that serves both the mobile-style patient views (health story, symptom check, visit prep) and the clinician web views (worklist, case summary, odyssey replay) from a single codebase. React — the foundation under the Next.js/TypeScript stack the team already assumed — lets you build those two faces of the product once, with shared timeline and evidence components, and renders cleanly on a phone and a clinic desktop alike. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Synthetic Data Ingestion & Normalization

Load the existing synthetic dataset v0.1 (FHIR R4 NDJSON records and CSV/FHIR claims, seed 42, all IDs prefixed synth-) into the chosen store, normalize codes to a common clinical model, deduplicate events that appear in more than one source, and flatten everything into a single provenance-tagged event table that the timeline, rules and model all read from. Upload and external connector features are off in this build. Assumption: the runtime store (DuckDB and/or Postgres, pgvector if Postgres) is an engineering default correctable on the stack screen.

### US-001: Load synthetic FHIR patient records

**Priority:** critical

> As a engine operator, I want to load the synthetic FHIR R4 patient resources (Patient, Encounter, Condition, Observation, MedicationRequest, Procedure, DiagnosticReport, DocumentReference) into the data store, so that each patient's structured history is available to the timeline and engine.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | the synthetic dataset v0.1 NDJSON files are available | the load process runs against the patient bundles | the supported FHIR resource types are ingested with zero schema errors and every resulting record carries its synth- prefixed patient ID |
| AC-002 | a loaded patient | I inspect their ingested resources | encounters, conditions, observations, medications, procedures, diagnostic reports and documents are all linked to that patient by ID |

### US-002: Load synthetic claims

**Priority:** critical

> As a engine operator, I want to load the synthetic claims (ExplanationOfBenefit / CARIN Blue Button format) into the data store, so that claims-based signals such as back-pain visits and pharmacy fills are captured.

| ID | Given | When | Then |
|---|---|---|---|
| AC-003 | the synthetic claims files are available | the load process runs | each claim links to the correct patient and encounter by ID and date |
| AC-004 | a loaded claim with provider specialty, place of service and pharmacy fill data | I inspect it | those fields are retained and associated with the patient's event history |

### US-003: Normalize codes to a common clinical model

**Priority:** critical

> As a engine operator, I want coded items normalized to a common model (ICD-10, SNOMED, LOINC, RxNorm, CPT), so that rules and features reference one consistent set of concepts regardless of source.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | ingested records and claims containing coded items | normalization runs | at least 95% of coded items map to a concept in the common model |
| AC-006 | a coded item that cannot be mapped | normalization runs | it is retained with its original code and flagged as unmapped rather than silently dropped |

### US-004: Deduplicate events across records and claims

**Priority:** high

> As a engine operator, I want events that appear in both records and claims collapsed into one, so that a single real visit is not double-counted in the timeline or the features.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | the same encounter is present in both an EHR record and a claim | deduplication runs | the timeline shows the event once while citing both contributing sources |

### US-005: Flatten sources into one provenance-tagged event table

**Priority:** critical

> As a engine operator, I want all sources flattened into a single event table with source provenance, so that timeline, rules and model share one source of truth.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | records, claims, intake answers and extracted note findings for a patient | flattening runs | each row records patient_id, event_time, event_type, code_system/code, value/unit, provider_specialty, source_type (ehr, claim, patient, derived), source_ref (resource ID plus character span for text) and confidence |
| AC-009 | upload and external connector features exist in the codebase | the demo build runs | those features are disabled and no non-synthetic record can be entered |

## EPIC-002: As-of Data Access & Time-Leakage Guard

A single as-of data-access function enforces the evaluation cutoff so no feature, rule or summary can read an event dated on or after the cutoff, and the axSpA diagnosis code itself is hidden from scoring. Raw table reads elsewhere are forbidden. This is the core correctness guard against time leakage.

### US-006: Enforce the evaluation cutoff through one as-of access function

**Priority:** critical

> As a engine developer, I want all event reads to pass through a single as-of data-access function, so that no computation can see data from on or after the evaluation cutoff.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a patient with events both before and on/after a chosen cutoff date | the engine requests that patient's data as of the cutoff | only events dated strictly before the cutoff are returned and the axSpA diagnosis code is excluded |

### US-007: Fail the build when a feature reads past the cutoff

**Priority:** critical

> As a engine developer, I want an automated guard that fails if any feature uses an event on or after the cutoff, so that time leakage is caught before results are trusted.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | the test suite is run | any feature or query reads an event dated on or after the active cutoff, or bypasses the as-of function with a raw table read | the guard test fails and names the offending access |

## EPIC-003: Patient Onboarding via Clinician Invite

The two-sided loop starts with a clinician inviting a patient through an expiring link (C-6). The patient opens the link, connects data (in the demo: picks one of six synthetic hero personas), completes the intake, and the case then appears in the inviting clinician's risk-sorted worklist. There is no patient self-registration.

### US-008: Clinician invites a patient with an expiring link

**Priority:** critical

> As a clinician, I want to send a patient an invite as an expiring link, so that the patient can start organizing their data for our visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I am a signed-in clinician | I create an invite for a patient | an expiring link is generated and associated with me as the inviting clinician |
| AC-013 | an invite link whose expiry has passed | someone opens it | access is refused and the patient cannot start intake from that link |

### US-009: Patient opens the invite and connects data

**Priority:** critical

> As a invited patient, I want to open the invite and connect my data, so that my health story can be organized before I complete intake.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | a valid, unexpired invite link | the patient opens it | they can proceed to connect data, which in the demo build means selecting one of the six synthetic hero personas |

### US-010: Completed case appears in the inviting clinician's worklist

**Priority:** critical

> As a clinician, I want a patient who finishes onboarding to appear in my worklist, so that the invite-to-case loop closes without manual steps.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | a patient who opened my invite, connected data and completed the intake | I open my worklist | their case appears, attributed to my invite, with a risk tier and a one-line reason |
| AC-016 | the scripted demo | the invite-to-case flow is run end to end | it completes from invite through intake to a case in the worklist without errors |

## EPIC-004: Patient Symptom Intake

A guided ~10-minute symptom intake collecting inflammatory-back-pain (IBP) questions, NSAID response, family history, a body map and onset age. Onset age is required because claims history often begins after the ASAS age-45 cutoff, so the rules depend on patient-reported onset. Intake answers are saved as a FHIR QuestionnaireResponse and re-enter the pipeline as a patient-reported source.

### US-011: Complete the guided symptom intake

**Priority:** critical

> As a patient, I want to answer a short set of symptom questions one at a time with a 'why we ask' explanation, so that I can share details the records miss without retelling my whole history.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | a patient who has connected data | they work through the intake | it collects IBP questions, NSAID response, family history, a body map and onset age, presenting one question per screen with a 'why we ask' note |
| AC-018 | a patient who has not provided onset age | they try to finish the intake | completion is blocked until onset age is supplied, because the rules require it |

### US-012: Save intake as a structured, reusable source

**Priority:** high

> As a engine operator, I want completed intake answers saved as a FHIR QuestionnaireResponse and added to the event table, so that patient-reported facts feed the timeline, rules and model like any other source.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | a patient completes the intake | it is saved | the answers are stored as a FHIR QuestionnaireResponse and appear in the event table tagged source_type patient |

## EPIC-005: Unified Provenance Timeline

One provenance-tagged timeline, presented two ways: a clinician view filterable by source, specialty and body system with one-click drill to the source record, and a patient view in plain language (reading grade 8 or lower) with each item tagged Record, Insurance claim or You told us. Every event is traceable to its source.

### US-013: Clinician unified timeline with source tags and drill-to-source

**Priority:** critical

> As a clinician, I want a unified timeline I can filter and open to the underlying source in one click, so that I can verify any item behind a flag quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | a patient's merged timeline | I filter by source, specialty or body system | the timeline shows only matching events, each tagged with its source |
| AC-021 | any event on the clinician timeline | I click it | its underlying source record opens in one click |

### US-014: Patient plain-language timeline with provenance tags

**Priority:** high

> As a patient, I want to see my records and claims merged into one plain-language timeline that shows what is connected and what is missing, so that I understand my own health story at a glance.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | a patient with merged data | they open their health story | events are shown in plain language at reading grade 8 or lower, each tagged Record, Insurance claim or You told us |
| AC-023 | a source that has no data for the patient | they view the timeline | the gap is shown so missing information is obvious |

## EPIC-006: Rules Engine: ASAS Referral & SPARTAN Points

A transparent, versioned, unit-tested rules layer encoding ASAS referral criteria and SPARTAN points. It outputs criteria met, unmet, and unknown-because-missing. A rules hit can raise a patient to Moderate but never straight to High. Rules read only through the as-of function.

### US-015: Evaluate ASAS and SPARTAN rules with explicit criteria status

**Priority:** critical

> As a clinician, I want the rules engine to report which referral criteria are met, unmet or unknown, so that I can see the trusted, transparent baseline behind a flag.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | hand-built test cases with known criteria outcomes | the rules engine runs | unit tests reproduce the published ASAS referral and SPARTAN points results |
| AC-025 | a patient missing a fact a rule needs (e.g. onset age not provided) | the rules run | that criterion is reported as unknown-because-missing rather than unmet |

### US-016: Cap rules influence at Moderate

**Priority:** critical

> As a clinician, I want a rules hit to be able to raise a patient only to Moderate, never straight to High, so that look-alikes that satisfy the rules (e.g. postpartum osteitis condensans) are not over-flagged.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | a patient who meets ASAS/SPARTAN rules but has no qualifying ML High score | the tier is assigned | the resulting tier is at most Moderate |

## EPIC-007: ML Risk Model with SHAP Evidence

A calibrated gradient-boosted-tree model over longitudinal event features (visit counts and spacing by specialty, age at first back-pain event, extra-articular codes, NSAID fill persistence, repeat imaging, CRP/ESR values, patient-reported IBP items and family history) producing a calibrated probability plus SHAP values that become evidence items. Trained and evaluated on the held-out synthetic splits, reading only through the as-of function. Assumption: load testing is out of scope.

### US-017: Produce a calibrated risk probability

**Priority:** high

> As a engine developer, I want the model to output a calibrated probability from longitudinal features, so that risk tiers rest on a quantified, comparable score.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | the held-out synthetic test split | the model scores it | it beats the rules baseline on PPV at equal sensitivity |
| AC-028 | a scored patient | the probability is produced | it is accompanied by the model and data versions used to produce it |

### US-018: Derive evidence items from SHAP values

**Priority:** high

> As a clinician, I want the features driving a patient's score surfaced as SHAP-derived evidence items, so that the score is explainable rather than a black box.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | a scored patient | the explainability contract is assembled | the top contributing features are expressed as evidence items, each tied to the underlying events |

## EPIC-008: LLM Finding Extraction & Cited Summary Generation

A hosted frontier LLM (e.g. Claude) with structured outputs is used only to (1) extract findings from synthetic notes and imaging reports, each tied to its exact source sentence, and (2) write the clinician summary and patient visit-prep sheet from retrieved events. A citation verifier runs before the summary UI and rejects any sentence not backed by an existing pre-cutoff event. Assumption: the LLM needs an API key (e.g. ANTHROPIC_API_KEY placeholder <your-llm-api-key>) and receives synthetic data only; a self-hosted open model remains an option left open.

### US-019: Extract note and imaging findings tied to source sentences

**Priority:** high

> As a engine operator, I want findings extracted from clinical notes and imaging reports with a pointer to the exact source sentence, so that buried clues like 'morning stiffness >1hr' or 'sacroiliitis' become citable events.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | a synthetic note or imaging report | extraction runs | each extracted finding is stored as an event with source_type derived and a source_ref pointing to the exact source sentence span |
| AC-031 | the extraction service is configured | it is called | it receives only synthetic data and uses a configured API key placeholder <your-llm-api-key> |

### US-020: Reject uncited summary sentences before display

**Priority:** critical

> As a clinician, I want a verifier that rejects any summary sentence not backed by a cited event, so that I never read invented evidence.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | a generated summary | the citation verifier runs before the summary UI | every sentence cites one or more existing events dated before the cutoff, and any uncited sentence is rejected so the summary is not shown until it passes |

## EPIC-009: Clinician Case Summary & Explainability Contract

A one-page clinician case summary stating the risk tier, top evidence each linked to its source, criteria met/unmet/unknown and a suggested workup. Every flag ships the full explainability contract (tier, evidence for, evidence against, leading alternative, criteria status, what's missing, model+data versions) or it is not shown. Includes missing-evidence prompts, the Insufficient-history state, evidence-against/alternative, and flag-date replay. The risk score is clinician-side only.

### US-021: One-page clinician case summary with suggested workup

**Priority:** critical

> As a clinician, I want a one-page summary with the risk tier, top linked evidence, criteria status and a suggested workup, so that I can decide whether to test or refer within a short visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | a scored patient | I open the case summary | it shows the risk tier, the top evidence each linked to its source, criteria met/unmet/unknown and a suggested workup (e.g. CRP, ESR, HLA-B27, SI-joint MRI, rheumatology referral) with the reasoning for each |

### US-022: Enforce the full explainability contract on every flag

**Priority:** critical

> As a clinician, I want no flag shown unless it carries the complete explainability contract, so that I can independently review the basis of every recommendation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | a flag whose explainability contract is missing any element (tier, evidence for, evidence against, leading alternative where one fits, criteria met/unmet/unknown, what's missing, model+data versions) | the summary is assembled | the flag is not shown |
| AC-035 | a negative HLA-B27 or normal CRP, or an isolated positive HLA-B27 | the summary describes it | a negative/normal result is worded as 'lowers the likelihood' never 'rules out', and a positive HLA-B27 alone is never sufficient for High |

### US-023: Evidence against and leading alternative

**Priority:** high

> As a clinician, I want every summary to show evidence against and name the leading alternative when one fits, so that the tool can say 'looks like it, probably isn't' for look-alikes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | the osteitis-condensans look-alike (hero-03) and the fibromyalgia persona (hero-06) | their summaries are generated | each lists counter-evidence and names the leading alternative explanation, and the final tier is not High |

### US-024: Missing-evidence prompts

**Priority:** high

> As a clinician, I want gaps in the decisive evidence surfaced as prompts and suggested tests, so that I know what to collect to resolve the case.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | a patient with no HLA-B27 result on record | I view the summary | the missing HLA-B27 is shown both as a gap and as a suggested test |

### US-025: Insufficient-history state with a what-to-collect list

**Priority:** critical

> As a clinician, I want thin or missing data to produce an explicit 'Insufficient history' state, never Low, so that patients with unreachable history are not falsely reassured.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | a patient with less than ~2 years of reachable records and no completed intake, or missing key facts such as onset age or symptom pattern | the tier is assigned | the state is 'Insufficient history' with a clear 'what to collect' list, and Low is never shown |
| AC-039 | the sparse-history persona (hero-05) | their case is assessed | it shows Insufficient history rather than Low |

### US-026: Flag-date replay to the earliest flag date

**Priority:** high

> As a clinician, I want to replay the engine as of any past date and see the earliest date the patient would have been flagged, so that I can see how much earlier the odyssey could have ended.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | a flagged patient | I run the flag-date replay | it runs the engine as of past dates using only data available then and reports the earliest date the patient would have been flagged |

## EPIC-010: Clinician Worklist, Feedback, Re-score & Outcome Capture

A risk-sorted clinician worklist, decision feedback capture stored with model version, automatic re-scoring when new data arrives with a what-changed note, and workup-outcome capture (confirmed, ruled out, alternative diagnosis) that updates the tier and the patient view. This covers journey 7 on the clinician side.

### US-027: Risk-sorted worklist

**Priority:** high

> As a clinician, I want my patients sorted by risk with a one-line reason and how much history is reachable, so that I work the highest-risk cases first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | several cases in my worklist | I open it | cases are sorted by risk tier, each with a one-line reason and reachable-history indicator, and I can filter by tier and open a case in one click |

### US-028: Capture clinician decision feedback

**Priority:** medium

> As a clinician, I want to record agree, disagree or need-more-info with a reason, so that my judgement is captured to tune the engine later.

| ID | Given | When | Then |
|---|---|---|---|
| AC-042 | an open case | I record a decision with a reason | it is stored together with the model version used for that case |

### US-029: Auto-rescore on new data with a what-changed note

**Priority:** medium

> As a clinician, I want the tier to re-score automatically when new data arrives and show what changed, so that the case stays current as intake or records are added.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | a scored case | an intake or a new record is added | the tier re-scores and a note records what changed and why since the last score |

### US-030: Capture workup outcome and re-tier

**Priority:** high

> As a clinician, I want to record the workup outcome (confirmed, ruled out, alternative diagnosis), so that the tier and the patient view reflect what the tests showed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | a flagged case whose workup returned negative | I record the outcome as ruled out | the tier is lowered and the patient view is updated accordingly |

## EPIC-011: Referral Packet Export

Export a referral packet as both PDF and FHIR, from which the rheumatologist opens the same summary plus the full timeline, labs and imaging. This is the handoff at the core of the two-sided product.

### US-031: Export referral packet as PDF and FHIR

**Priority:** critical

> As a clinician, I want to export the case as a PDF and a FHIR packet, so that the referral travels in both a readable and a standard structured form.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | a case summary | I export the referral packet | both a PDF and a FHIR representation are produced carrying the summary, criteria status and cited evidence |

### US-032: Rheumatologist opens the full packet view

**Priority:** high

> As a rheumatologist, I want to open the same summary plus the full timeline, labs and imaging from the packet, so that the first visit starts from the evidence, not from zero.

| ID | Given | When | Then |
|---|---|---|---|
| AC-046 | an exported referral packet | the rheumatologist opens it | they see the same case summary together with the full timeline, labs and imaging |

## EPIC-012: Patient Visit Prep, Share & Post-Workup Update

The patient side organizes and explains the patient's own data and suggests questions, never a diagnosis and never a risk score (FDA non-device-CDS positioning). It provides a plain-language visit-prep sheet, an expiring share link/QR, and a non-alarming post-workup 'what was ruled out' update that closes journey 7 for the patient.

### US-033: Patient visit-prep sheet without diagnosis or risk score

**Priority:** critical

> As a patient, I want a plain-language visit-prep sheet with patterns worth raising and questions to ask, so that I can have a focused conversation with my clinician.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | a patient with a merged timeline and completed intake | they open the visit-prep sheet | it presents their story in plain language with patterns worth raising and suggested questions, and contains no diagnosis, no likely-disease name and no risk score |

### US-034: Share the case with a clinician via an expiring link or QR

**Priority:** high

> As a patient, I want to share my case through an expiring link or QR code, so that a clinician can open it without me retelling my history.

| ID | Given | When | Then |
|---|---|---|---|
| AC-048 | a patient's case | they create a share | an expiring link or QR is produced, and once it expires it no longer grants access |

### US-035: Non-alarming post-workup update for the patient

**Priority:** high

> As a patient, I want a plain, non-alarming update telling me what was checked and ruled out, so that a negative workup does not leave me anxious or confused.

| ID | Given | When | Then |
|---|---|---|---|
| AC-049 | a clinician has recorded a ruled-out workup outcome | the patient opens their update | it plainly and non-alarmingly states what was checked and ruled out, without a diagnosis or a risk score |

## EPIC-013: Demo Mode, Evaluation & Persona Journeys

Demo replay comparing the actual odyssey with the copilot timeline and lead time, a reproducible evaluation dashboard (lead time, sensitivity, PPV, calibration) from a fixed seed, a per-journey report, and passing all seven scripted persona journeys. Results are reported per journey and labeled mechanical, not clinical, proof.

### US-036: Odyssey replay comparing actual vs copilot

**Priority:** high

> As a demo viewer, I want a side-by-side replay of what happened versus what would have happened with the copilot, so that I can see the diagnostic odyssey shortened convincingly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-050 | a chosen hero persona (e.g. Marcus, hero-01) | I run the demo replay | it shows the actual timeline beside the copilot timeline with the lead time and the facts nobody connected, and labels the result as mechanical, not clinical, proof |

### US-037: Reproducible evaluation dashboard

**Priority:** high

> As a evaluator, I want an evaluation dashboard of lead time, sensitivity, PPV and calibration reproducible from a fixed seed, so that the headline numbers can be regenerated and trusted.

| ID | Given | When | Then |
|---|---|---|---|
| AC-051 | the fixed random seed (42) and a model version | the evaluation is run | the dashboard reports lead time, sensitivity, PPV and calibration, and reruns reproduce the same figures |
| AC-052 | PPV is reported | the dashboard is generated | it is shown both at cohort prevalence and re-weighted toward the ~5% primary-care prevalence |

### US-038: Per-journey evaluation report

**Priority:** high

> As a evaluator, I want one command to regenerate a per-archetype report of sensitivity, false-High rate and lead time, so that failure on the hardest journeys is not hidden by an aggregate number.

| ID | Given | When | Then |
|---|---|---|---|
| AC-053 | the dataset and a model version | I run the single report command | it regenerates sensitivity, false-High rate and lead time per archetype |

### US-039: Pass the seven scripted persona journeys

**Priority:** critical

> As a product owner, I want all seven scripted persona journeys to pass their defined tests, so that the product is credible on the hard cases, not just the textbook one.

| ID | Given | When | Then |
|---|---|---|---|
| AC-054 | the strong (hero-01), weak/atypical (hero-02), look-alike OCI (hero-03), side-door (hero-04), insufficient-history (hero-05), fibromyalgia (hero-06) and flagged-then-ruled-out journeys | the acceptance tests run against the hero personas as fixtures | each journey meets its pass test, including hero-01 flagged at least 2 years before his diagnosis and hero-03/hero-06 not reaching High |
| AC-055 | journey 7 (flagged, workup negative) | it is run end to end in the demo | the outcome is captured, the tier lowered, and the patient sees a clear non-alarming 'what was ruled out' update |

## EPIC-014: Platform, Access & Build Constraints

Cross-cutting platform concerns for the simplified solo MVP: one responsive web app serving patient and clinician views, demo login only (no real identity provider or self-registration), role-based access structure (patient, clinician, admin), the 'Synthetic data — not for clinical use' banner on every screen, and the stated non-goals. Assumptions surfaced here: no payment/billing/subscription (internal demo tool); production security certification, full audit log and condition-pack interface are out of this build; the data-access layer stays swappable for a future FHIR server and connectors; clinical advisor sign-off is deferred.

### US-040: Demo login with checkable session security

**Priority:** high

> As a user, I want to sign in with demo login and have my session end securely, so that access behaves predictably without a real identity provider.

| ID | Given | When | Then |
|---|---|---|---|
| AC-056 | the demo-login-only build with no real identity provider or self-registration | a user signs in and later signs out | signing out ends the session and any stored credential is held hashed, not in plain text |
| AC-057 | a signed-in session | it has been idle beyond its lifetime | the session expires and the user must sign in again |

### US-041: Role-based access for patient, clinician and admin

**Priority:** high

> As a product owner, I want role-based access structure for patient, clinician and admin, so that the patient side never exposes the clinician-only risk score and real-data roles slot in later.

| ID | Given | When | Then |
|---|---|---|---|
| AC-058 | a signed-in patient | they use the patient views | they see no risk score and no diagnosis, only organized data and suggested questions |
| AC-059 | a clinician role | they open a case | they can see the risk tier and score that are hidden from the patient side |

### US-042: Synthetic-data banner on every screen

**Priority:** critical

> As a user, I want a 'Synthetic data — not for clinical use' banner on every screen, so that no one mistakes the demo for a clinical tool.

| ID | Given | When | Then |
|---|---|---|---|
| AC-060 | any screen in either the patient or clinician view | it is displayed | the 'Synthetic data — not for clinical use' banner is visible |

### US-043: Record build-scope assumptions and non-goals

**Priority:** low

> As a product owner, I want the agreed assumptions and non-goals recorded against the build, so that excluded scope is explicit rather than silently assumed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-061 | the delivered build | its scope is reviewed | it includes no payment, billing or subscription functionality, no production security certification, no full audit log (S-3) and no condition-pack interface (S-4), consistent with an internal PoC/demo tool |
| AC-062 | the simplified solo MVP (no FHIR server; NDJSON/CSV loaded into DuckDB/Postgres; one responsive web app) | the data-access layer is reviewed | it is kept swappable so a FHIR server and real-data connectors can be added later without a rebuild, and clinical advisor sign-off is noted as deferred and not on the critical path |
<!-- sdlc:auto:end epics -->
