# Entities and relationships reference

Companion to `../SKILL.md`. This is the product-level model; table and DTO
names in code may differ, but meanings must not.

## Core entities

| Entity | Meaning | Key relationships |
| --- | --- | --- |
| User | A person with an account; has a profile, avatar, biography. | Owns content; follows users/libraries/files; member of libraries; can block/be blocked. |
| Post | Independent social entity; standalone or associated with a file or library. | Has comments and reactions; appears on walls/feeds per distribution rules. |
| Comment | Attached to a post; supports the approved reply behavior. Never an independent post. | Author, reactions, report/moderation. |
| Reaction | A user's reaction to a post, comment, or debate argument. | Unique per user/target; counts must stay consistent. |
| File | Digital content with owner, original author, uploader, distributor, contributors distinguished. | Sharing mode; capabilities; library associations; follows; Content Page at `/content/:id`. |
| Folder | Organizational container for files. | Folder-level follow/comments/activity are unresolved — do not assume. |
| Library | A shared collection context with members, sections, a Wall, and governance. Does not own files. | Owner + Responsible(s); members; associated files; followers (distinct from members). |
| Section | Organizational structure inside a library. Not an ownership unit. | May have multiple Responsible users. |
| Follow | Independent relationships: Follow User, Follow Library, Follow File. | Never grants Read; following a library is not joining it. |
| Live Session | A scheduled/live gathering around content, joined via an external URL. Not internal streaming. | Presented content/range, messages, Broadcast capability. |
| Debate | Structured discussion, optionally with sides, around content or a topic. | Arguments, replies to supported depth, reactions, close/reopen, Debate capability. |
| Contribution | Source, Correction, Translation, Version, or Note attached to content. | Preserves attribution/provenance; never transfers ownership. |
| Block | Highest-priority restriction between users. | Respected by feeds, profiles, search, notifications, interactions. |

## Relationship rules that are easy to get wrong

- **Association, not containment:** a file associated with a library remains
  the owner's file and may be associated with several libraries at once.
- **Dynamic groups:** a library grant applies to whoever is an eligible
  member *now*; membership changes take effect immediately in both
  directions.
- **Independent grants:** direct grants and library grants compose under the
  permission engine (Allow overrides Deny; No Rule is not Deny; Blocked
  overrides everything) but are managed independently.
- **One activity, many surfaces:** global Wall, library Wall, profile, and
  Content Page are views over the same posts/interactions, filtered by the
  viewer's permissions, follows, memberships, and blocks.
- **Attribution chain:** original author, uploader, authorized distributor,
  owner, and contributors can all be different people; UI and DTOs must not
  collapse them.

## Surfaces

- **Global Wall / Feed:** Discover and Following experiences; filters for
  All, Posts, Files, Live, Debates, Libraries, Contributions as agreed.
- **Library home and Wall:** discovery, sections navigation, content
  browsing, membership state.
- **Content Page (`/content/:id`):** title, type, owner/uploader/author,
  sharing mode, capabilities (Read and Download shown separately), previews,
  "In Libraries" associations, related posts/contributions/Live/Debates, and
  social activity kept distinct from the security audit timeline.
- **Profile:** public identity, public posts and content, follow state.

## Explicitly not in the model (unresolved decisions)

Internal Live streaming, Live recording, private messaging, folder-level
follow/comments/activity, extra post-visibility controls, guaranteed
participant rosters, and expanded relationship views. See the master
checklist's unresolved-decisions section; do not build these on assumption.
