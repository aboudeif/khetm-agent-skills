---
name: social-network-patterns
description: Apply Khetm-correct patterns for walls, feeds, posts, attachments, reactions, comments, profiles, follows, discovery, notifications, live sessions, debates, and contributions.
---

# Social Network Patterns

## Purpose

Social products share a vocabulary — wall, feed, post, follow — but
Khetm 𓋩𓅓𓉐 gives those words specific meanings tied to content and shared
libraries. This skill catalogs the approved pattern for each social surface
so features feel like one coherent network instead of a collection of
management screens, and so generic patterns from other networks are adapted
to Khetm's rules rather than imported wholesale.

Read `references/pattern-catalog.md` for the per-surface pattern details;
this file defines how to choose and apply them.

## Trigger conditions

Load and apply this skill when:

- Building or changing a wall, feed, post, comment, reaction, profile, follow, discovery, notification, Live, Debate, or Contribution surface.
- Reviewing whether a social feature behaves like the rest of the network.
- A design borrows a pattern from another social product and needs checking against Khetm semantics.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- `khetm-product-architecture` for entity meanings and invariants.
- `security-and-permissions` for distribution and capability rules — every pattern here is permission-filtered.
- Current API contracts for the surface; patterns must not fabricate data the backend does not provide.

## Workflow

1. **Name the pattern and its Khetm variant.** State which catalog pattern applies and where Khetm deliberately differs from the generic version (for example: following a file exists; following a folder does not).
2. **Define distribution.** Who sees this activity, on which surfaces (global Wall, library Wall, profile, Content Page, notifications, search), filtered by visibility, permissions, follows, memberships, and blocks. Private and inaccessible content never appears in feeds, search, previews, thumbnails, metadata, or attachments.
3. **Define the interaction set.** Exactly which actions exist (react, comment, reply, share, follow, join, report, block), which capability governs each, and how state updates without duplicate reactions, duplicate submissions, or inconsistent counts.
4. **Define identity and time presentation.** Author identity, avatar, timestamp, and context (standalone, or associated file/library) are clear on every card and detail view; owner/author/uploader/distributor are not conflated.
5. **Cover the state matrix.** Loading/skeleton, empty (including new users seeing useful discovery before following anyone), error with retry, end-of-feed, closed/unavailable for Live and Debates.
6. **Paginate honestly.** Cursor pagination where supported/required; loading more must not duplicate or skip items; limit-only endpoints are flagged as contract gaps, not papered over in the UI.
7. **Check cross-surface consistency.** The same post shows the same comments, reactions, and counts everywhere it appears; editing or deleting it respects permissions everywhere at once.

## Outputs

- A pattern application note: pattern chosen, Khetm-specific deviations, distribution rules, interaction set, state matrix.
- Contract gaps identified (missing DTO fields, limit-only endpoints) as backend work items, not frontend fabrications.

## Constraints

- Follow never grants Read. Follow User, Follow Library, and Follow File are independent; following a library is not joining it; no Follow Folder without an approved decision.
- Comments attach to posts; posts are independent entities. Do not turn comments into posts or file discussions into comment threads when a Debate is the approved pattern.
- Live Sessions present an external join URL clearly and safely; never describe the implementation as internal streaming or imply recording exists.
- Any reader of content may start a Live or Debate around it, including Selected content, unless that default is explicitly changed; Broadcast and Debate capabilities are still enforced server-side.
- Blocking is respected by feeds, profiles, search, notifications, and interactions — every pattern, no exceptions.
- Private messaging is an unresolved decision; do not add DM patterns, inboxes, or chat affordances on assumption.
- Notifications must not leak private content through titles, previews, or counts.

## Anti-patterns

- Importing a generic "group" pattern where the group owns content and has moderator tiers — Khetm libraries do neither.
- A feed that shows Selected content titles to non-members as a teaser.
- Reaction buttons that toggle optimistically with no server reconciliation, producing duplicate reactions or drifting counts.
- A composer whose Publish action is hidden, ambiguous, or visually subordinate to unrelated controls.
- Discovery that is empty until the user follows someone, dead-ending new users.
- Notification or search results that reveal private file names, thumbnails, or metadata.

## Examples

### Example: library Wall vs. global Wall

A post associated with a library appears on that library's Wall for members
and eligible viewers, and in the global Wall's Following experience for users
who follow the author or the library — if they are permitted to read it. It
is one post: comments and reactions are shared across both surfaces. A
non-member who does not follow anyone may see it in Discover only if its
visibility allows; Selected content restricted to the library never appears
for them, not even as a locked placeholder with a title.

### Example: Follow File on a Content Page

The Content Page shows Follow/Unfollow for the file, its sharing mode, and
Read and Download as separate capabilities. Following updates the user's
Following feed and notifications for that file's activity; it does not change
what the user can read. If the file is Selected and the user has no grant,
following it must not reveal its contents, preview, or metadata.

## Acceptance criteria

- The pattern matches the catalog, with Khetm deviations explicit.
- Distribution is permission-, membership-, follow-, and block-filtered on every surface, verified for member, non-member, anonymous, and blocked viewers.
- Interactions are duplicate-safe and counts stay consistent across surfaces.
- Loading, empty, error/retry, and end-of-collection states exist and are understandable without explanation.
- No unresolved-decision feature (DMs, folder follow, internal streaming, recording) is implied by the UI or copy.
