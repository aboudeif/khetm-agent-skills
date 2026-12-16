---
name: product-requirements
description: Turn ambiguous Khetm requests into explicit requirements, user journeys, edge cases, dependencies, and acceptance criteria before any code is written.
---

# Product Requirements Engineering

## Purpose

Khetm 𓋩𓅓𓉐 is a social network centered on digital content and shared
libraries. Requests about it often arrive as one sentence ("make sharing
better", "add a wall to libraries") that hides decisions about visibility,
permissions, ownership, and scope. This skill converts such requests into
requirements precise enough that two engineers — or two agents — would build
the same feature, and that a reviewer can verify without asking the author
what was meant.

The output of this skill is a specification, not code. Implementation starts
only after the specification separates what is approved, what is assumed, and
what is still an open decision.

## Trigger conditions

Load and apply this skill when:

- A new feature, change, or fix is requested for Khetm in ambiguous or one-sentence form.
- An existing feature behaves differently from what anyone can document, and the intended behavior must be pinned down.
- A checklist item needs acceptance criteria before an implementation agent picks it up.
- Two documents, or a document and the running product, disagree about intended behavior.
- A request touches sharing, permissions, libraries, follows, Live, or Debates — areas where a vague requirement silently becomes a wrong product decision.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- Access to the current product documentation and the master checklist, including the list of unresolved decisions.
- The `khetm-product-architecture` skill, so requirements use the real entities and relationships instead of inventing new ones.
- The `security-and-permissions` skill whenever the request can change who sees or does anything.
- Knowledge of what is actually implemented today: inspect the repository and API contracts; do not assume documentation describes runtime behavior.

## Workflow

1. **Restate the request in user terms.** Write who the user is, what they are trying to accomplish, and what success looks like from their side of the screen. If you cannot, that is the first open question — record it, do not guess.
2. **Classify the request.** New capability, change to existing behavior, defect fix, or documentation correction. Each class has different evidence requirements: a defect needs a reproduction, a behavior change needs the old and new behavior side by side.
3. **Map it onto existing entities.** Name the entities involved (user, post, file, folder, library, section, comment, reaction, follow, live session, debate, contribution) and the relationships the request creates, changes, or deletes. If the request seems to need a new entity, say so explicitly and justify why existing ones cannot express it.
4. **Write the user journey end to end.** Entry point, each step, each decision the user makes, and the successful end state. Then write the failure journeys: empty state, validation error, permission denied, network/API failure, and cancellation. A journey that only describes the happy path is not a requirement.
5. **Interrogate permissions explicitly.** For every action in the journey, state which sharing mode (Private, Selected, Public) and which capability (Read, Download, Comment, Broadcast, Debate, Share, Print) governs it, and what owner, direct grantee, library member, former member, non-member, anonymous user, and blocked user each experience.
6. **Enumerate edge cases.** Boundary values, duplicate submissions, concurrent edits, deleted or moved targets, membership changes mid-flow, content whose sharing mode changes while someone is viewing it, and large collections that need pagination.
7. **List dependencies and contract changes.** Backend endpoints or DTO fields that must exist, data migrations, other features that must change first, and documentation that must be updated in the same change.
8. **Separate approved, assumed, and unresolved.** Approved decisions are cited. Assumptions are labeled as assumptions with an owner who can confirm them. Anything on the unresolved-decisions list (internal Live streaming, recording, private messaging, folder-level follow/comments/activity, extra post-visibility controls, and the rest) stays a decision — never silently convert it into an implementation commitment.
9. **Write acceptance criteria as observable statements.** Each criterion names an actor, an action, and a checkable result, including negative criteria ("a non-member does not see Selected content in the library listing"). Use `templates/acceptance-criteria.md`.
10. **Define "complete" for this feature.** Apply the product definition: clear user outcome, working journey, every visible control functional, loading/empty/validation/success/failure/retry states handled, mobile/tablet/desktop and RTL/LTR correct, accessibility met, API contracts correct, permissions enforced server-side, tests as evidence, documentation updated. A route, component, button, endpoint, or test existing is not completeness.

## Outputs

- A feature specification using `templates/feature-specification.md`, with journeys from `templates/user-journey.md`.
- Acceptance criteria that a reviewer can verify one by one, including permission and negative cases.
- An explicit list of assumptions and open decisions, each with an owner.
- A dependency and contract-change list the implementation agent can sequence.

## Constraints

- Never invent product behavior to fill a gap; mark the gap as an open decision instead.
- Never contradict an approved product decision. If a request conflicts with one, surface the conflict and require an explicit, documented, approved change.
- Requirements must preserve the sharing model and permission rules exactly as documented in `security-and-permissions`; a requirement that needs them changed is a product-decision proposal, not a feature spec.
- Do not specify fake functionality, placeholder data, or inert controls as acceptable interim states in production flows.
- Frontend behavior in a requirement never substitutes for server-side enforcement.

## Anti-patterns

- "Users can share content" with no sharing mode, no capability, and no statement of who loses access when membership changes.
- Copying a generic social-network feature description (groups, pages, stories) onto Khetm entities that do not mean the same thing — a library is not a group that owns files.
- Writing acceptance criteria as implementation tasks ("add a button", "create an endpoint") instead of observable user outcomes.
- Treating a mockup or a screenshot as the requirement when it shows controls the product rules exclude.
- Marking a requirement verified because the build or CI passed.

## Examples

### Example: "Let people discuss a file" becomes a requirement

Ambiguous request: "Users should be able to discuss files."

Worked through this skill:

- **User outcome:** a reader of a file can start or join a structured
  discussion about that file without leaving its Content Page.
- **Entity mapping:** this is the existing Debate entity associated with a
  file, not a new "discussion" entity and not comments (comments attach to
  posts; debates are their own entity with optional sides).
- **Permission interrogation:** starting a Debate requires the Debate
  capability; the documented default is that any user who can read the
  content may start a Live or Debate around it, including Selected content.
  Blocked users are excluded everywhere; Blocked is the highest-priority
  restriction.
- **Edge cases:** the file's sharing mode changes to Private while a debate
  is open; a participant is blocked mid-debate; the debate is closed and
  reopened.
- **Unresolved, not assumed:** whether debate arguments need real-time
  updates is an open decision and is recorded as such, not built by default.
- **Acceptance criteria (excerpt):** "Given a Selected file shared with a
  library, when a current library member opens the Content Page, then they
  can start a debate; when their membership is removed, then they can no
  longer read the file or the debate through library-derived access."

The full worked examples in `examples/` (Wall and Composer, Content Page,
Library Management, Social Interactions) show this skill applied to real
Khetm surfaces.

## Acceptance criteria

- Every requirement names an actor, an action, and an observable result; none is phrased only as an implementation task.
- Journeys cover entry, success, empty, validation, permission-denied, failure/retry, and cancellation states where applicable.
- Permission behavior is stated for owner, direct grantee, library member, former member, non-member, anonymous, and blocked users wherever access is involved.
- Assumptions and unresolved decisions are listed explicitly; nothing from the unresolved list appears as a commitment.
- Dependencies and required API/contract changes are enumerated.
- A reviewer who did not write the spec can verify each acceptance criterion without asking the author.
