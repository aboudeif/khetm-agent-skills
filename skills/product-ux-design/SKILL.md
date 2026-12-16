---
name: product-ux-design
description: Information hierarchy, interaction design, discoverability, form behavior, feedback, empty/error states, and cognitive-load reduction for Khetm surfaces.
---

# Product UX Design

## Purpose

Khetm 𓋩𓅓𓉐 must be understandable by real people without explanation.
This skill defines how product surfaces are designed so that the primary
action is obvious, terminology matches the product model, every control does
what it advertises, and every state — loading, empty, error, success —
teaches the user what happened and what to do next.

It governs product-level UX decisions. Visual system mechanics (tokens,
components) live in the frontend-engineering-skills repository; when the two
seem to conflict, Khetm product decisions take precedence.

## Trigger conditions

Load and apply this skill when:

- Designing or redesigning any Khetm screen, flow, dialog, or form.
- A control is reported as confusing, hidden, ambiguous, or dead.
- Adding a new action to an existing surface and deciding its prominence and label.
- Writing UI copy for sharing, permissions, membership, or governance states.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- `khetm-product-architecture` so labels and hierarchy reflect real entities and roles.
- The feature's requirements and acceptance criteria (`product-requirements`).
- Knowledge of which capabilities the viewer actually has; UX must reflect permissions without becoming the enforcement boundary.

## Workflow

1. **State the screen's one job.** Name the primary user outcome and the primary action. If a screen has two competing primary actions, split it or demote one deliberately.
2. **Build the information hierarchy.** Identity and context first (what is this, whose is it, what state is it in), then content, then secondary actions. Sharing mode, membership state, and responsibility must be readable at a glance where they matter.
3. **Label with product vocabulary.** Use the approved terms — Private, Selected, Public; Read, Download; Owner, Responsible; Follow vs. Join — consistently, and never use a familiar word for a different meaning ("share" must not mean three different operations on three screens).
4. **Design every state, not just the populated one.** Loading, empty (with a useful next step), validation error, permission denied (without leaking private content), failure with retry, success with visible result, closed/unavailable where applicable.
5. **Make feedback immediate and honest.** Every visible action shows progress, success, or failure. Submission controls manage their in-flight state; duplicate submissions are prevented; entered data survives recoverable errors.
6. **Reduce cognitive load.** Progressive disclosure for advanced options, sensible defaults that match approved rules, no decisions demanded before they are needed, and no form fields the backend cannot store (or that cannot be cleared if the contract cannot clear them — surface that limitation honestly).
7. **Check discoverability.** A first-time user must find Publish, Join, Follow, Share, and Report without hunting; destructive and governance actions are findable but not accidentally triggered, with confirmation that states consequences (for example, switching to Private removes library associations).
8. **Walk the journey as each actor.** Owner, member, non-member, anonymous, blocked: what each sees, what each is offered, and what each must not see. Frontend hiding reflects permissions; it never replaces server enforcement.

## Outputs

- A UX specification: hierarchy, primary action, labels, state matrix, feedback behavior, per-actor visibility.
- Copy for permission/membership states that a non-technical user understands.
- A list of controls removed or demoted, with reasons — subtraction is a design output.

## Constraints

- No dead ends, inert controls, fake functionality, or placeholder data in production flows.
- The Publish action (and equivalents) must never be missing, hidden, ambiguous, or visually subordinate to unrelated controls.
- Read and Download are presented as separate capabilities; Public must not visually imply downloadable.
- Follow and Join are distinct actions with distinct labels and consequences; never merge them into one ambiguous button.
- Live copy must describe external joining accurately; never imply internal streaming or recording.
- Designs must work mobile, tablet, desktop, RTL, and LTR; a desktop-only design is incomplete.
- Essential information and actions live in semantic, accessible UI — never only inside a canvas.

## Anti-patterns

- A share dialog that mixes sharing mode, direct grants, and library grants into one undifferentiated list, so users cannot tell who will gain or lose access.
- Icon-only primary actions with no label, discoverable only by hover (and undiscoverable on touch).
- Empty states that say "No data" with no explanation and no next step.
- Error toasts that say "Something went wrong" for a validation problem the user could fix, while discarding their input.
- Showing disabled controls for content the viewer must not know exists, leaking its presence.
- Confirmation dialogs that ask "Are you sure?" without stating the consequence.

## Examples

### Example: the share dialog

Hierarchy: current sharing mode (Private / Selected / Public) as an explicit
choice with one-line consequences under each; then, for Selected, two clearly
separated sections — people with direct grants, and libraries whose members
receive access dynamically — each stating that membership changes apply
immediately. Switching to Private warns, before confirming, that all library
associations will be removed. Capabilities (Read, Download, Comment, …) are
shown as what grantees can do, with Download separate from Read. Saving shows
progress, then a success state reflecting the new mode on the Content Page
without a manual refresh.

### Example: library membership states

A visitor sees Join (or Request to join / Invitation only, per the library's
membership policy) and, separately, Follow. A member sees their membership
and, if applicable, their Responsible role for named sections. A non-member
does not see Selected content in the library listing at all — no locked
placeholders leaking titles.

## Acceptance criteria

- A first-time user can identify the primary action and complete the main journey without explanation.
- Every visible control performs its advertised action with loading, success, and error feedback.
- All states (loading, empty, validation, denied, failure/retry, success, closed) are designed and implemented.
- Terminology matches the product model exactly and consistently across surfaces.
- Per-actor views (owner/member/non-member/anonymous/blocked) are specified and verified on rendered screens.
- Mobile, tablet, desktop, RTL, and LTR layouts are correct.
