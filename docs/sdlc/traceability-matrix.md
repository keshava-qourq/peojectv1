# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Load synthetic FHIR patient records | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-002 | EPIC-001 | Load synthetic claims | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Normalize codes to a common clinical model | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Deduplicate events across records and claims | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-005 | EPIC-001 | Flatten sources into one provenance-tagged event table | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-002 | Enforce the evaluation cutoff through one as-of access function | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-007 | EPIC-002 | Fail the build when a feature reads past the cutoff | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-008 | EPIC-003 | Clinician invites a patient with an expiring link | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Patient opens the invite and connects data | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-010 | EPIC-003 | Completed case appears in the inviting clinician's worklist | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-004 | Complete the guided symptom intake | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-004 | Save intake as a structured, reusable source | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-013 | EPIC-005 | Clinician unified timeline with source tags and drill-to-source | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-014 | EPIC-005 | Patient plain-language timeline with provenance tags | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-006 | Evaluate ASAS and SPARTAN rules with explicit criteria status | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-006 | Cap rules influence at Moderate | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-017 | EPIC-007 | Produce a calibrated risk probability | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-007 | Derive evidence items from SHAP values | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-019 | EPIC-008 | Extract note and imaging findings tied to source sentences | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-020 | EPIC-008 | Reject uncited summary sentences before display | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-021 | EPIC-009 | One-page clinician case summary with suggested workup | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-022 | EPIC-009 | Enforce the full explainability contract on every flag | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-023 | EPIC-009 | Evidence against and leading alternative | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-024 | EPIC-009 | Missing-evidence prompts | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-025 | EPIC-009 | Insufficient-history state with a what-to-collect list | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-026 | EPIC-009 | Flag-date replay to the earliest flag date | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-027 | EPIC-010 | Risk-sorted worklist | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-028 | EPIC-010 | Capture clinician decision feedback | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-029 | EPIC-010 | Auto-rescore on new data with a what-changed note | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-030 | EPIC-010 | Capture workup outcome and re-tier | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-031 | EPIC-011 | Export referral packet as PDF and FHIR | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-032 | EPIC-011 | Rheumatologist opens the full packet view | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-033 | EPIC-012 | Patient visit-prep sheet without diagnosis or risk score | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-034 | EPIC-012 | Share the case with a clinician via an expiring link or QR | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-035 | EPIC-012 | Non-alarming post-workup update for the patient | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-036 | EPIC-013 | Odyssey replay comparing actual vs copilot | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-037 | EPIC-013 | Reproducible evaluation dashboard | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-038 | EPIC-013 | Per-journey evaluation report | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-039 | EPIC-013 | Pass the seven scripted persona journeys | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-040 | EPIC-014 | Demo login with checkable session security | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-041 | EPIC-014 | Role-based access for patient, clinician and admin | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-042 | EPIC-014 | Synthetic-data banner on every screen | — | — | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-043 | EPIC-014 | Record build-scope assumptions and non-goals | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
