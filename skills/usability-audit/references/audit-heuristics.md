# Audit heuristics reference

Companion to `../SKILL.md`. Apply each heuristic per journey step; a failure
is a finding with evidence.

## Heuristics

1. **Primary action obviousness** — can a cold user find Publish / Join /
   Share / Follow within seconds, on touch as well as desktop?
2. **Vocabulary fidelity** — do labels use product terms with product
   meanings, consistently? (Private/Selected/Public, Read/Download,
   Owner/Responsible, Follow/Join, Live external join.)
3. **Consequence transparency** — before confirming, does the user know who
   gains/loses access, what is removed, what is irreversible?
4. **Feedback completeness** — does every action acknowledge, progress, and
   conclude visibly where the user is looking?
5. **State honesty** — loading, empty, error, closed, denied states explain
   themselves and offer a next step; nothing spins forever or fails silently.
6. **No dead ends** — every page, including denied/closed/empty, offers a
   meaningful next step.
7. **No fake functionality** — every control works; no placeholder data in
   production flows.
8. **Permission truthfulness** — UI never implies access, download,
   membership, or streaming that the backend would not grant.
9. **Consistency** — same entity, same card, same actions, same counts on
   every surface.
10. **Recovery** — mistakes are recoverable: drafts preserved, attachments
    removable pre-publish, retry actually retries.
11. **Step economy** — no step that asks for information the system already
    has or does not need yet.
12. **Locale parity** — Arabic/RTL journeys are as complete and clear as
    English/LTR ones; no truncated labels or mirrored-wrong icons.

## Severity guide

| Severity | Meaning | Examples |
| --- | --- | --- |
| Blocks task | Journey cannot be completed | Missing Publish action; dead control on the only path |
| Misleads | User forms a wrong belief about access, consequences, or state | Follow copy implying Read; Public implying Download; Live implying internal streaming |
| Hinders | Completes with confusion, extra steps, or errors | Buried Join; inconsistent terminology; lost input on error |
| Cosmetic | No task impact | Spacing, alignment, minor copy polish |

## Evidence standard

Screenshot or recording of the rendered product at the failing step, actor
and data conditions noted, viewport and language noted. "Code inspection
suggests" is a lead, not a finding.
