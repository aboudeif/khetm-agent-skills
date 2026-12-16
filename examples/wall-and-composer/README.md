# Worked example: Wall and Composer

Applying this repository's skills to a representative task: *"Make sure
publishing from the Wall works properly."* This is the shape of work an
implementation agent should produce before and during implementation.

## Skills loaded

`product-requirements`, `khetm-product-architecture`,
`social-network-patterns`, `product-ux-design`, `information-architecture`,
`security-and-permissions`. Frontend mechanics additionally load
`frontend-engineering-skills` (composer component, state, API integration);
Khetm product decisions take precedence over generic patterns.

## Requirements distilled (product-requirements)

- **Outcome:** a user on the global Wall (or a library Wall) writes a post,
  optionally attaches content, publishes, and sees the post in that Wall.
- **Entities:** Post (independent; standalone or associated with a file or
  library), attachments per backend capabilities, Wall as a distribution
  surface — not a container that owns posts.
- **Open decisions kept open:** additional post-visibility controls beyond
  the approved model are unresolved; whether other users' public content
  must be selectable through every attachment picker is unresolved. The
  composer implements only approved audience behavior and supported
  attachment selection, and records both questions instead of guessing.

## Pattern application (social-network-patterns)

- Obvious composer entry point from the relevant Wall; usable text area with
  clear placeholder and focus behavior.
- Clearly visible, correctly labeled **Publish** action — never missing,
  hidden, ambiguous, or subordinate to attachment controls.
- Attachment previews with metadata; removal before publishing; type/size
  validation; upload progress and failure states.
- Duplicate-submission prevention; in-flight state managed; draft/text
  preserved on recoverable errors where practical.
- Success visible in place: the published post appears in the expected
  Wall/feed without an unexplained manual refresh.
- Feed side: Discover/Following, agreed filters, filter/URL/result
  consistency, cursor pagination without duplicates or skips, skeleton,
  empty, error/retry, and end-of-feed states; new users see useful
  discovery before following anyone.

## Permission checks (security-and-permissions)

- Distribution respects visibility, permissions, follows, memberships, and
  blocks; private and inaccessible content never appears in the feed.
- Attaching content does not widen its audience: a Selected file attached to
  a post remains readable only by its grantees; the post must not leak its
  title, preview, or metadata to others.
- Posting into a library context respects membership and governance; Follow
  alone grants neither membership nor Read.

## Acceptance criteria (excerpt)

- [ ] Given a signed-in user on the global Wall, when they open the
      composer, write text, attach a supported file, see its preview, and
      press Publish, then the post appears in the Wall with correct author,
      time, and attachment, without manual refresh.
- [ ] Given an upload failure, when publishing is attempted, then an
      actionable error is shown and the entered text and attachments are
      preserved for retry.
- [ ] Given a double-click on Publish, then exactly one post is created.
- [ ] Given a Selected attachment, when a non-grantee views the post, then
      the attachment's content and metadata are not exposed.
- [ ] Journey verified on mobile and desktop, in Arabic and English.

## Verification

Cold-walk the journey (`usability-audit`) on the rendered product with
realistic data; run `checklists/social-feature-completion.md`; attach
evidence before marking anything `VERIFIED`.
