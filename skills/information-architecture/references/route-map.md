# Route map reference

Companion to `../SKILL.md`. Keep this map synchronized with the implemented
router; when they disagree, the implementation is inspected and one of them
is corrected in the same change.

## Hierarchy levels

| Level | Surfaces | Notes |
| --- | --- | --- |
| Global | Wall (Discover / Following), Search, Live listing, Debate listing, Library discovery | Entry points for new and returning users; discovery useful before following anyone. |
| Library | Library home, library Wall, sections, content browsing, members, governance | Membership state visible; Join and Follow distinct. |
| Content | Content Page `/content/:id`, related posts, contributions, Live/Debates around the content, "In Libraries" | Read/Download separate; social activity distinct from audit timeline. |
| Profile | Public profile, public posts/content, follow state | Relationship lists only as far as approved behavior and contracts support. |
| Account | Own content, sharing management, settings, notifications | Current-user-only data stays current-user-only. |

## URL state rules

- Filters, tabs, and search queries that change what is listed belong in the
  URL.
- Pagination cursors are not user-facing URL state; scroll restoration is a
  navigation concern, not a link format.
- Shared links must land on a permission-correct view for whoever opens
  them, including anonymous visitors for Public content.

## Contextual link checklist

- Post → author profile; associated file/library; comments.
- File → owner/author/uploader profiles; libraries it is in; related posts,
  contributions, Live sessions, debates.
- Library → sections; members; associated content; its Wall.
- Live/Debate → presented/discussed content; host profile; external join
  destination (Live).
- Contribution → original content; contributor profile; provenance.

Every link is rendered only when the viewer may access the target, or leads
to an honest permission state that leaks nothing.
