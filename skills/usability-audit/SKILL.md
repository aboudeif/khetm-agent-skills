---
name: usability-audit
description: Identify confusing controls, unclear terminology, dead ends, unnecessary steps, and failed user journeys in Khetm, with evidence and fixes.
---

# Usability Audit

## Purpose

Features can be implemented and still fail users: a Publish button nobody
finds, a share dialog nobody understands, a journey that dead-ends. This
skill defines how to audit Khetm 𓋩𓅓𓉐 surfaces against real user journeys,
classify findings by severity, and turn them into fixable work — testing
rendered screens and complete journeys, not source code or mocked behavior.

## Trigger conditions

Load and apply this skill when:

- Before a release or after a significant UI change.
- Users or reviewers report confusion, or a journey's completion is in doubt.
- A surface was built from a mockup and needs checking against how it actually renders and behaves.
- Terminology, labels, or iconography changed and consistency must be re-verified.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- A running build with realistic data (multiple users, libraries, sharing modes, memberships), not an empty demo.
- The journeys and acceptance criteria for the surfaces under audit (`product-requirements`).
- Accounts for each actor: owner, member, non-member, anonymous, blocked.
- `product-ux-design` and `information-architecture` as the standards being audited against.

## Workflow

1. **Select journeys, not pages.** Audit complete tasks: publish a post with an attachment from the Wall; share a file with a library and verify who gains access; join a library and find its content; start a debate around a file; follow a file and find its updates.
2. **Walk each journey cold.** As a first-time user, without prior explanation, on desktop and mobile, in English and Arabic (RTL). Note every hesitation, wrong turn, and unexplained term.
3. **Inventory controls.** Every visible control: does it perform its advertised action, with loading/success/error feedback? Flag inert controls, placeholder data, and fake functionality as defects, not cosmetics.
4. **Check terminology.** Labels match the product model (Private/Selected/Public, Read vs. Download, Owner/Responsible, Follow vs. Join) and are consistent across surfaces; flag synonyms that imply different behavior.
5. **Check states.** Force loading, empty, validation, permission-denied, failure, closed, and end-of-collection states; verify each explains itself and offers a next step.
6. **Check per-actor coherence.** Repeat key journeys as non-member, anonymous, and blocked users; verify nothing leaks and nothing strands.
7. **Classify and evidence findings.** Severity by journey impact (blocks task / misleads about permissions or consequences / slows or confuses / cosmetic). Each finding cites the journey step, the rendered evidence (screenshot or recording), and the expected behavior.
8. **Convert findings to work.** Each finding becomes a checklist item with acceptance criteria, or an explicit wontfix decision with rationale. Re-audit after fixes; a finding closes on rendered evidence, not on a code change existing.

## Outputs

- An audit report using `templates/ux-audit.md`: journeys walked, findings with severity and evidence, recommended fixes.
- Checklist items for accepted findings, each with acceptance criteria.

## Constraints

- Audit the rendered product with realistic data; component stories and unit tests are not usability evidence.
- Permission-misleading UI (implying access, download, membership, or streaming that does not exist) is always high severity.
- Do not recommend fixes that violate product invariants or smuggle in unresolved-decision features.
- Findings about missing backend data are contract gaps; never recommend fabricating data in the frontend.

## Anti-patterns

- Auditing screenshots or mockups instead of the running product.
- Reporting "looks fine" for a journey never walked end to end.
- Severity by visual prominence rather than by whether users can complete the task or are misled about access.
- Fixing the label but not the behavior (renaming a dead button instead of making it work or removing it).
- Auditing only the happy path with an admin-like account that sees everything.

## Examples

### Example finding: composer publish action

Journey: publish a post with an attachment from the global Wall. Finding:
the Publish action is visually subordinate to attachment controls and two of
three cold walkers looked for it in the header. Severity: blocks task.
Expected: clearly visible, correctly labeled Publish action; attachment
previews with removal; duplicate-submission prevention; published post
visible in the Wall without manual refresh. Evidence: screen recording of
the cold walk on mobile and desktop, English and Arabic.

### Example finding: Follow implies access

Journey: follow a Selected file as a non-member. Finding: after following,
the Content Page copy suggests updates "and access"; the user reasonably
believes they can now read the file. Severity: misleads about permissions
(high). Expected: copy states following tracks activity and does not grant
Read; capabilities shown remain accurate.

## Acceptance criteria

- Every audited journey was walked end to end on the rendered product, desktop and mobile, English and Arabic.
- Findings carry severity, journey step, evidence, and expected behavior.
- Inert controls, fake functionality, and permission-misleading UI are reported as defects.
- Accepted findings became checklist items with acceptance criteria; wontfix items carry rationale.
- Fixes were re-audited on rendered screens before findings closed.
