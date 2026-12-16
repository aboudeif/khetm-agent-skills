# Acceptance criteria: <feature>

> Each criterion: actor, precondition, action, observable result, and what
> must not happen. A reviewer must be able to verify each one without asking
> the author.

## Functional criteria

- [ ] Given <actor/precondition>, when <action>, then <observable result>.
- [ ] Given <actor/precondition>, when <action>, then <observable result>,
      and <negative condition>.

## Permission criteria

- [ ] Owner: …
- [ ] Direct grantee: …
- [ ] Library member (current): …
- [ ] Former member (immediately after removal): library-derived access
      ended; direct grants unaffected.
- [ ] Non-member: Selected content absent from listings, feeds, search,
      previews, and metadata.
- [ ] Anonymous: Public readable; Download only if granted.
- [ ] Blocked user: excluded everywhere; Blocked overrides grants.
- [ ] Follow alone grants no Read access.

## State and UX criteria

- [ ] Loading, empty, validation, failure/retry, success, and closed states
      are understandable without explanation.
- [ ] Every visible control performs its advertised action with feedback.
- [ ] Mobile, tablet, desktop, RTL, and LTR verified on rendered screens.

## Contract and data criteria

- [ ] API contracts provide every field the UI displays; nothing fabricated.
- [ ] Pagination does not duplicate or skip items.
- [ ] Documentation and known limitations updated.

## Evidence

> Links to test runs, recordings, or audit notes per criterion. Status uses
> NOT_STARTED / IN_PROGRESS / IMPLEMENTED / NEEDS_REVIEW / VERIFIED /
> BLOCKED; VERIFIED requires evidence, not a green build alone.
