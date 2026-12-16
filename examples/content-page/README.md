# Worked example: Content Page

Applying this repository's skills to: *"Complete the `/content/:id`
experience."*

## Skills loaded

`product-requirements`, `khetm-product-architecture`, `product-ux-design`,
`information-architecture`, `security-and-permissions`,
`social-network-patterns`.

## Requirements distilled

- **Outcome:** anyone opening a content link understands what the content
  is, whose it is, how it is shared, what they may do with it, and what
  related activity exists — within their permissions.
- **Identity:** title, type, owner, uploader, original author, and
  attribution where known; owner, original author, uploader, authorized
  distributor, and contributors distinguished, never collapsed.
- **Capabilities:** sharing mode displayed accurately; Read and Download
  shown as separate capabilities; Public does not imply Download.
- **Follow File:** complete follow/unfollow without implying that following
  grants read access.
- **Previews:** meaningful previews from real metadata (MIME type/category,
  size, thumbnail, page count), with loading, unsupported-format,
  unavailable, and error states; no generic or misleading placeholders.
- **Associations:** "In Libraries" shown where appropriate, from an
  authorization-aware endpoint (`GET /nodes/{kind}/{id}/libraries` was
  identified as absent — a contract gap to close in the backend, not to
  fake in the frontend).
- **Related activity:** related posts, contributions, live sessions, and
  debates; the content's social activity distinguished from its security
  audit timeline.
- **Scope guard:** file-only comments/activity sufficiency is reviewed;
  folder comments/activity are not expanded without an explicit product
  decision (folder-level follow/comments/activity are unresolved).

## Permission checks

- Private content leaks through nothing: preview, thumbnail, metadata,
  search, feed, attachments, related sections, or error responses.
- Selected content: grantees and current library members see it; former
  members lose library-derived access immediately; non-members do not find
  it in library listings.
- Anonymous visitors read Public content; Download only if granted;
  Broadcast/Debate defaults preserved for readers, capabilities enforced
  server-side.
- Blocked users excluded from interactions; Blocked overrides grants.

## Information architecture

Canonical route `/content/:id`; contextual links to owner/author profiles,
libraries, related posts/contributions/Live/Debates; back returns to the
originating Wall/feed/search with context preserved; shared links land on a
permission-correct view for whoever opens them.

## Acceptance criteria (excerpt)

- [ ] Given a Public file without Download permission, when an anonymous
      visitor opens the page, then they can read it, no download action is
      offered, and the download endpoint rejects direct calls.
- [ ] Given a Selected file, when a former library member opens a saved
      link after removal, then access is denied without leaking title or
      metadata, unless a direct grant independently allows Read.
- [ ] Given a file in two libraries, when a permitted viewer opens the
      page, then both associations are shown; libraries the viewer may not
      know about are absent.
- [ ] Given an unsupported format, then an honest unsupported-preview state
      is shown with metadata and permitted actions, not a broken viewer.
