# Worked example: Library Management

Applying this repository's skills to: *"Complete library management —
discovery, membership, sections, and governance."*

## Skills loaded

`khetm-product-architecture`, `product-requirements`, `product-ux-design`,
`information-architecture`, `security-and-permissions`, `usability-audit`.

## Product rules that shape everything

- Libraries do not own files. Files keep their owner and can be associated
  with multiple libraries. Libraries cannot contain other libraries.
- Sections are organizational structures, not independent ownership units;
  multiple Responsible users may serve the same section where allowed.
- Exactly two administrative levels: **Owner** and **Responsible**. No
  moderator/admin/editor tiers, however familiar they are from other
  products.
- Membership-derived permissions are dynamic: joining grants, leaving
  revokes, immediately, for library-granted Selected content.
- Following a library is not joining it; Follow grants no Read.
- Private files cannot be associated with libraries; switching a file to
  Private removes all associations.
- Selected content does not appear in library listings to non-members.

## Surfaces and journeys

- **Discovery and library home:** what the library is, membership policy
  (open, approval, invitation as supported), member/follower information
  where contracts provide it, Join vs. Follow as distinct actions.
- **Library Wall** and its relationship to the global feed: one underlying
  activity, permission-filtered per surface.
- **Sections navigation and content browsing:** sections as filtered views
  with Responsible users named; scalable pagination (the historical
  100-item listing limit is a defect to remove, not a design).
- **Add/remove content association:** owner-controlled; consequences stated
  before confirming (who gains/loses access through dynamic membership).
- **Membership and invitations:** join/request/invite/approve/remove flows
  per policy; membership state, responsibility, and access understandable
  to users at all times.
- **Governance:** Owner and Responsible management; transferring ownership
  does not transfer file ownership.
- **States:** empty, loading, error, and success states throughout;
  LibrarySummary gaps (cover, description, follower count, `is_following`)
  closed in contracts rather than fabricated in UI.

## Acceptance criteria (excerpt)

- [ ] Given a Selected file associated with a library, when a new member
      joins, then they can read it without owner action; when they are
      removed, then library-derived access ends immediately.
- [ ] Given a file associated with two libraries, when it is removed from
      one, then it remains associated with the other and still owned by its
      owner.
- [ ] Given a non-member browsing the library, then Selected content is
      absent from listings, search, and counts.
- [ ] Given a section with two Responsible users, then both are shown and
      can perform Responsible actions; no third admin tier exists anywhere
      in UI or API.
- [ ] Given a follower who is not a member, then they receive follow
      updates but cannot read member-only Selected content.
