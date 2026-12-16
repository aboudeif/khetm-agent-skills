# Checklist: social feature completion

Use before marking any Khetm social feature `VERIFIED`. Every item needs
evidence, not intention.

## Product fit

- [ ] Expressed in existing entities, or new entity explicitly approved
- [ ] Pattern matches `social-network-patterns` catalog; Khetm deviations explicit
- [ ] No unresolved-decision feature implied (DMs, folder follow, internal
      streaming, recording, extra post-visibility controls)
- [ ] Terminology matches the product model and is consistent across surfaces

## Journey and states

- [ ] Complete journey works from entry point to successful outcome
- [ ] Every visible control performs its advertised action with feedback
- [ ] Loading, empty, validation, success, failure/retry, cancellation, and
      closed/unavailable states handled
- [ ] Duplicate submissions/reactions prevented; counts consistent
- [ ] New users reach useful discovery without following anyone first

## Distribution and permissions

- [ ] Distribution filtered by visibility, permissions, follows, memberships, blocks
- [ ] Private/inaccessible content absent from feeds, search, previews,
      thumbnails, metadata, notifications
- [ ] Same activity consistent across global Wall, library Wall, profile,
      Content Page — one underlying entity
- [ ] Actor matrix verified: owner, grantee, member, former member,
      non-member, anonymous, blocked
- [ ] Server-side enforcement on every access path

## Contracts and scale

- [ ] DTOs provide every displayed field; no fabricated frontend data
- [ ] Cursor pagination where required; no duplicates/skips loading more
- [ ] Limit-only endpoints flagged as contract gaps, not hidden by UI

## Presentation

- [ ] Mobile, tablet, desktop, RTL, LTR verified on rendered screens
- [ ] Accessibility: keyboard, focus, screen reader, labels
- [ ] Author identity, timestamps, and context clear on every card/detail

## Evidence and documentation

- [ ] Automated tests plus manual journey evidence attached
- [ ] Documentation and known limitations updated
- [ ] Status set honestly (`IMPLEMENTED` until verification evidence exists)
