---
name: information-architecture
description: Navigation, routes, page hierarchy, contextual navigation, and content relationships for Khetm.
---

# Information Architecture

## Purpose

Khetm 𓋩𓅓𓉐 has interlocking surfaces — global Wall, library Walls and
homes, Content Pages, profiles, Live and Debate listings, search — over one
underlying set of entities. This skill defines how those surfaces are
organized and linked so users always know where they are, how to get to
related content, and how to get back, and so URLs and navigation state stay
consistent with what is on screen.

## Trigger conditions

Load and apply this skill when:

- Adding a route, page, tab, or navigation entry.
- Deciding where a feature lives (global vs. library vs. profile vs. content context).
- Users report getting lost, dead ends, or inconsistent back behavior.
- Deep-linking, sharing, or bookmarking behavior is being designed or fixed.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- `khetm-product-architecture` for entity relationships the IA must express.
- The current route map and navigation implementation, inspected rather than assumed.
- Permission model: IA must never route a viewer to content they cannot read, or leak its existence through navigation.

## Workflow

1. **Place the surface in the hierarchy.** Global (Wall, Discover, Search, Live/Debate listings), library-scoped (home, Wall, sections, members), content-scoped (Content Page and its related sections), or profile-scoped. A surface with two homes gets one canonical route and contextual links from the other.
2. **Define the route and its state.** Path, parameters, and which view state lives in the URL (filters, tabs, search query) so refresh, back, and shared links reproduce the same view. Filter selection, URL state, and results must agree.
3. **Define contextual navigation.** From any entity, the related entities a user plausibly wants next: file → its libraries ('In Libraries'), related posts, contributions, Live sessions, debates; library → sections, members, Wall; post → author profile, associated file/library. Each link respects the viewer's permissions.
4. **Define entry and exit.** How users arrive (nav, feed card, notification, search, shared link) and where back/cancel/completion returns them, preserving scroll and filter context where practical.
5. **Check for dead ends.** Every page offers a meaningful next step, including empty, closed, and permission-denied states. No page requires the browser back button as its only exit.
6. **Verify naming consistency.** Navigation labels, page titles, breadcrumbs/context headers, and URLs use the same product vocabulary.
7. **Test the map as each actor.** Anonymous, member, non-member, and blocked users each get a coherent map with no links into inaccessible or leaked content.

## Outputs

- Updated route map entry: path, hierarchy level, URL state, entry points, contextual links, exit behavior.
- Navigation changes specified for desktop and mobile, RTL and LTR.

## Constraints

- One canonical route per entity surface (for example `/content/:id`); contextual appearances link to it instead of duplicating pages with diverging behavior.
- Navigation must not expose private or Selected content to viewers without access — no titles, counts, or placeholders that leak existence.
- URL state and rendered state must not contradict each other after refresh, back, or deep link.
- Do not create IA for unresolved features (private messaging inbox, folder follow lists) ahead of an approved decision.
- Library IA reflects governance honestly: Owner and Responsible are the only administrative levels; sections are organizational, not sub-libraries.

## Anti-patterns

- The same library reachable through two different page implementations with different actions.
- Feed filters that reset silently on refresh because state lived only in component memory.
- A Content Page with no path to its libraries, related posts, or author — a dead end with a preview.
- Breadcrumbs that show internal IDs or storage paths instead of product names.
- Mobile navigation that drops sections desktop has, stranding mobile users.

## Examples

### Example: from a feed card to related content

A file card on the global Wall links to `/content/:id`. The Content Page
shows the file, its sharing mode and capabilities, its owner/author/uploader,
"In Libraries" associations (only libraries the viewer may know about),
related posts, contributions, and any Live sessions or debates around it.
Each related item links to its canonical surface. Back returns to the Wall
with the same filter and scroll position. An anonymous visitor following a
shared link to a Public file sees the same page minus authenticated actions;
a link to a Private file yields a permission state that reveals nothing about
the file.

### Example: library hierarchy

Library home → Wall, Sections, Content, Members. A section page is a filtered
view of the library's content with its Responsible users named — not a
separate library with its own membership. Membership state and Join/Follow
actions are visible from the library home, not buried in settings.

## Acceptance criteria

- Every surface has one canonical route, documented in the route map, with URL state defined.
- Contextual links connect related entities in both directions where users expect them.
- No dead ends: empty, closed, and denied states offer a next step.
- Refresh, back, and deep links reproduce the intended view.
- Per-actor navigation leaks nothing and strands no one, on mobile and desktop, RTL and LTR.
