# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Load the synthetic dataset v0.1 into the store, normalize codes, deduplicate cross-source events, and flatten everything into one provenance-tagged event table that the timeline, rules and model all read from.

Upload and external connector features are off in this build. Assumption: the runtime store (DuckDB and/or Postgres, pgvector if Postgres) is an engineering default correctable on the stack screen.

**Related:** US-001, US-002, US-003, US-004, US-005

### EPIC-002 · approved · source: planning:EPIC-002

A single as-of data-access function enforces the evaluation cutoff so no feature, rule or summary can see events dated on or after the cutoff, and hides the axSpA diagnosis code from scoring.

Raw table reads elsewhere are forbidden; this is the core correctness guard against time leakage.

**Related:** US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

The onboarding loop starts with a clinician inviting a patient via an expiring link; the patient connects data (demo: selects one of six hero personas) and completes intake, after which the case appears in the inviting clinician's worklist.

There is no patient self-registration.

**Related:** US-008, US-009, US-010

### EPIC-004 · approved · source: planning:EPIC-004

A guided ~10-minute symptom intake collects IBP questions, NSAID response, family history, a body map and onset age, then re-enters the pipeline as a patient-reported source.

Onset age is required because claims history often begins after the ASAS age-45 cutoff, so the rules depend on patient-reported onset. Intake answers are saved as a FHIR QuestionnaireResponse.

**Related:** US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

One provenance-tagged timeline is presented two ways: a filterable clinician view with one-click drill to source, and a plain-language patient view tagged by source type.

Every event is traceable to its source; patient view targets reading grade 8 or lower.

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

A transparent, versioned, unit-tested rules layer encodes ASAS referral criteria and SPARTAN points, reporting met/unmet/unknown-because-missing.

A rules hit can raise a patient to Moderate but never straight to High. Rules read only through the as-of function.

**Related:** US-015, US-016

### EPIC-007 · approved · source: planning:EPIC-007

A calibrated gradient-boosted-tree model over longitudinal event features produces a calibrated probability plus SHAP-derived evidence items.

Trained and evaluated on held-out synthetic splits, reading only through the as-of function. Assumption: load testing is out of scope.

**Related:** US-017, US-018

### EPIC-008 · approved · source: planning:EPIC-008

A hosted frontier LLM (e.g. Claude) with structured outputs extracts findings from synthetic notes/imaging tied to exact source sentences, and writes the clinician summary and patient visit-prep sheet from retrieved events, gated by a citation verifier.

Assumption: the LLM needs an API key (env var ANTHROPIC_API_KEY, placeholder <your-llm-api-key>) and receives synthetic data only; a self-hosted open model remains an option left open.

**Related:** US-019, US-020

### EPIC-009 · approved · source: planning:EPIC-009

A one-page clinician case summary states risk tier, linked evidence, criteria status and suggested workup; every flag must carry the complete explainability contract or it is not shown.

Includes missing-evidence prompts, the Insufficient-history state, evidence-against/alternative, and flag-date replay. The risk score is clinician-side only.

**Related:** US-021, US-022, US-023, US-024, US-025, US-026

### EPIC-010 · approved · source: planning:EPIC-010

A risk-sorted clinician worklist, decision-feedback capture tied to model version, automatic re-scoring with a what-changed note, and workup-outcome capture that updates tier and patient view.

This covers journey 7 on the clinician side.

**Related:** US-027, US-028, US-029, US-030

### EPIC-011 · approved · source: planning:EPIC-011

Export a referral packet as both PDF and FHIR, from which the rheumatologist opens the same summary plus the full timeline, labs and imaging.

This is the handoff at the core of the two-sided product.

**Related:** US-031, US-032

### EPIC-012 · approved · source: planning:EPIC-012

The patient side organizes and explains the patient's own data and suggests questions, never a diagnosis and never a risk score, keeping FDA non-device-CDS positioning.

Provides a plain-language visit-prep sheet, an expiring share link/QR, and a non-alarming post-workup 'what was ruled out' update that closes journey 7 for the patient.

**Related:** US-033, US-034, US-035

### EPIC-013 · approved · source: planning:EPIC-013

Demo replay comparing the actual odyssey with the copilot timeline, a reproducible evaluation dashboard from a fixed seed, a per-journey report, and passing all seven scripted persona journeys.

Results are reported per journey and labeled mechanical, not clinical, proof.

**Related:** US-036, US-037, US-038, US-039

### EPIC-014 · approved · source: planning:EPIC-014

Cross-cutting platform concerns for the simplified solo MVP: one responsive web app, demo login only, role-based access structure, the synthetic-data banner on every screen, and stated non-goals.

Assumptions surfaced: no payment/billing/subscription (internal demo tool); production security certification, full audit log and condition-pack interface are out of this build; the data-access layer stays swappable for a future FHIR server and connectors; clinical advisor sign-off is deferred.

**Related:** US-040, US-041, US-042, US-043
<!-- sdlc:auto:end narrative -->
