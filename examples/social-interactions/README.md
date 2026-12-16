# Worked example: Social Interactions

Applying this repository's skills to: *"Complete comments, reactions,
follows, Live, Debates, and Contributions around content."*

## Skills loaded

`social-network-patterns`, `khetm-product-architecture`,
`security-and-permissions`, `product-requirements`, `product-ux-design`.

## Pattern decisions

- **Posts and comments:** posts are independent entities, standalone or
  associated with a file/library; comments attach to posts with the
  supported reply behavior; comments never become independent posts.
  Reactions are duplicate-safe with consistent counts on every surface.
  Author identity and timestamps are clear; report/moderation available.
- **Follows:** Follow User, Follow Library, and Follow File are independent
  relationships. None grants Read. No Follow Folder without an approved
  decision. Following lists beyond agreed behavior (some are
  current-user-only) are not promised without approval.
- **Live Sessions:** listing/detail; create, edit, start, close, join,
  leave per contracts; state and availability obvious; presented
  content/range where supported; messages displayed and submitted under
  access rules; **external join URLs displayed clearly and safely**; never
  described as internal streaming. Internal streaming, recording,
  real-time message updates, and participant rosters remain unresolved
  decisions — the UI does not imply them.
- **Debates:** listing/detail; creation and participation; optional sides;
  arguments with supported reply depth; reactions; close/reopen; topic,
  content context, sides, participation rules, and state clear; reporting
  and moderation available.
- **Contributions:** Sources, Corrections, Translations, Versions, Notes
  with create/edit/detail in supported contracts; attribution, original
  author, source notes, and provenance preserved; contribution never
  transfers ownership; a rights declaration is not proof of legal
  ownership.
- **Preserved default:** any user who can read content may start a Live or
  Debate around it, including Selected content, unless the product owner
  explicitly changes that decision. Broadcast and Debate capabilities are
  still enforced server-side on every relevant endpoint.

## Permission and safety checks

- Comments, reactions, debates, live messages, and contributions respect
  the underlying content's sharing mode and capabilities.
- Blocking respected by feeds, profiles, search, notifications, and
  interactions; Blocked is the highest-priority restriction.
- Notifications and search never leak private content through titles,
  previews, or counts.
- Limit-only endpoints (messages, arguments, sessions) and missing roster
  endpoints are contract gaps to resolve deliberately — pagination where
  required, rosters only if the approved UX needs them (an unresolved
  decision for first production scope).

## Acceptance criteria (excerpt)

- [ ] Given a reader of Selected content, when they start a Debate, then
      participation is limited to users permitted to read the content, and
      non-readers see nothing of it in feeds, search, or notifications.
- [ ] Given a Live Session, when a permitted user opens it, then the
      external join destination is clear before they click, and no copy
      implies internal streaming or recording.
- [ ] Given duplicate reaction submissions, then exactly one reaction is
      recorded and counts agree on the post, the Wall, and the Content Page.
- [ ] Given a blocked user, then they cannot comment, react, join, or be
      notified through any interaction surface.
- [ ] Given a Translation contribution, then the original author and
      contributor are both attributed and file ownership is unchanged.
