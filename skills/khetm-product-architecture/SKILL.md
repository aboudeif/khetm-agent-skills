---
name: khetm-product-architecture
description: The entities, relationships, sharing model, libraries, social graph, and approved decisions that define Khetm; load before changing any product behavior.
---

# Khetm Product Architecture

## Purpose

Khetm 𓋩𓅓𓉐 is a social network centered on digital content and shared
libraries — not a file drive with social features bolted on, and not a
generic feed with files attached. This skill is the canonical summary of what
the product's entities mean and how they relate, so agents stop re-deriving
(or accidentally redefining) the model on every task.

When this skill and a generic social-network pattern disagree, this skill
wins. When this skill and an explicitly approved, documented product decision
disagree, the decision wins and this skill must be updated in the same
change.

## Trigger conditions

Load and apply this skill when:

- Any task that creates, changes, or deletes product behavior, entities, or relationships.
- Designing or reviewing an API contract, DTO, or database change for Khetm.
- A feature proposal uses words like group, page, channel, workspace, or drive — check what Khetm entity it actually maps to before proceeding.
- Explaining or documenting how walls, libraries, sharing, follows, Live, Debates, or Contributions fit together.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- The current implementation and API contracts inspected first-hand; documentation alone does not prove runtime behavior.
- The unresolved-decisions list, so open questions are not treated as architecture.
- `security-and-permissions` for the enforcement side of the sharing model summarized here.

## Workflow

1. **Locate the task in the entity model.** Identify which entities it touches (see `references/entities-and-relationships.md`) and state the relationships it creates, changes, or removes before writing code.
2. **Check the invariants.** Verify the change against every invariant in the Constraints section. An invariant violation is a product-decision change, not an implementation detail.
3. **Trace the social surfaces.** The same activity can appear on the global Wall, a library Wall, a profile, and a Content Page without duplicating the underlying activity or its interactions. Decide where the change surfaces and confirm distribution respects visibility, permissions, follows, memberships, and blocks.
4. **Distinguish social activity from audit.** Posts, comments, reactions, and contributions are social activity. Security/audit events are a separate timeline and must not be mixed into social surfaces or vice versa.
5. **Verify against the running product.** Distinguish implemented, partially implemented, visual-only, broken, missing, and unverified functionality. Report which one the task actually touches.
6. **Record decision impact.** If the task needs a new decision, write it up with `templates/product-decision.md` and get it approved; do not embed it silently in code, a DTO, or a default value.

## Outputs

- An entity/relationship impact statement for the task.
- Confirmation that each product invariant still holds, or an explicit decision proposal where one would change.
- Documentation updates synchronized with any behavior change.

## Constraints

- Sharing modes are exactly Private, Selected, and Public. Private content is accessible only to its owner/authorized administrators, cannot be associated with libraries, and switching to Private requires removing all library associations.
- Selected content supports direct grants and/or library grants as dynamic groups: current eligible members receive the applicable Read access, new members receive it dynamically, former members lose library-derived access immediately, and direct grants remain independent of library grants.
- Selected content is not shown in library listings to non-members.
- Public content is readable by everyone, including anonymous users; Public does not automatically imply Download permission. Read and Download are separate capabilities.
- Permission precedence: Allow overrides Deny; No Rule is not Deny; Blocked is the highest-priority restriction; Follow does not grant Read access.
- Libraries do not own files. Files keep their owner and can be associated with multiple libraries. Libraries cannot contain other libraries. Sections are organizational structures, not independent ownership units.
- Exactly two library administrative levels exist: Owner and Responsible. Multiple Responsible users may serve the same section where allowed. Do not invent moderator/admin/editor tiers.
- Follow relationships are independent: Follow User, Follow Library, and Follow File. Following a library is not joining it. There is no Follow Folder without an approved product decision.
- Posts are independent entities, standalone or associated with a file or library. Comments attach to posts and are not independent posts.
- Owner, original author, uploader, authorized distributor, and contributors are distinct roles on content; never collapse them into one "owner" label.
- Contributions (Sources, Corrections, Translations, Versions, Notes) preserve attribution and provenance and never transfer ownership of the original file. A rights declaration is not proof of legal ownership.
- Live Sessions use external join URLs. The current implementation is not internal video streaming, and must never be described as such; internal streaming and recording are unresolved decisions.
- Default preserved unless explicitly changed: any user who can read content may start a Live or Debate around it, including Selected content.
- Unresolved decisions stay unresolved until the product owner approves a direction: internal Live streaming architecture/provider, Live recording and storage, real-time updates for Live messages and Debate arguments, participant rosters in first production scope, private messaging, folder-level follow/comments/activity, additional post-visibility controls beyond the approved model, whether other users' public content must be selectable through every attachment picker, and any expansion of library/profile relationship views beyond agreed behavior.

## Anti-patterns

- Modeling a library as a folder that owns its files, so removing a file from a library deletes it or transferring library ownership transfers file ownership.
- Treating Follow as a weak form of membership or read access ("followers can preview Selected content").
- Adding a third administrative tier because generic community products have moderators.
- Duplicating a post per wall it appears on, so comments and reactions diverge between surfaces.
- Calling the external-join Live implementation "streaming" in UI copy, docs, or marketing.
- Implementing private messaging, folder follow, or recording because the schema "already almost supports it".

## Examples

### Example: associating a file with a library

A user adds their Selected file to two libraries.

- The file still has exactly one owner: the user. Neither library owns it.
- Members of either library receive Read access dynamically through the
  library grant; someone who joins tomorrow receives it without the owner
  acting; someone removed today loses library-derived access immediately.
- A direct grant the owner gave a colleague is unaffected by either
  library's membership changes.
- Non-members browsing either library do not see the file in its listing.
- If the owner switches the file to Private, both library associations must
  be removed as part of that change.
- Following the file (Follow File) lets someone track its activity; it
  grants no Read access by itself.

### Example: a debate around Selected content

A library member who can read a Selected file starts a Debate about it. This
is allowed by the preserved default. Non-members cannot read the file and
must not see the debate content through feeds, search, or notifications.
Closing the debate does not change the file's sharing mode.

## Acceptance criteria

- The change is expressed in existing entities, or a new entity is explicitly justified and approved.
- Every invariant in Constraints still holds, verified by tests or inspection evidence — not assumed.
- Social surfaces show one underlying activity consistently; audit events stay separate.
- No unresolved decision has been converted into a commitment by implication.
- Documentation describing the model matches the implemented behavior after the change.
