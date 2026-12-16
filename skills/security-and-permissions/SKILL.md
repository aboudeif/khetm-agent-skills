---
name: security-and-permissions
description: Preserve Khetm's approved permission model and require server-side enforcement on every access path.
---

# Security and Permissions

## Purpose

Khetm 𓋩𓅓𓉐 holds other people's content under explicit sharing promises.
This skill is the enforcement contract: the approved sharing model, the
permission-engine precedence rules, the capability set, and the requirement
that every access path — not just the obvious one — goes through centralized
backend permission logic. The backend is the authority for authentication,
authorization, and permissions; frontend hiding or showing controls is
presentation, never a security boundary.

## Trigger conditions

Load and apply this skill when:

- Any change touching sharing, grants, membership, follows, blocks, or capabilities.
- Adding or modifying an endpoint, DTO, preview, download, search index, feed, notification, export, or background job that can expose content or metadata.
- Reviewing a feature for permission correctness before release.
- A bug report mentions seeing content that should be inaccessible, or losing access that should exist.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- `khetm-product-architecture` for the model being enforced.
- The centralized backend permission logic and its tests, inspected directly.
- Test accounts/fixtures for owner, direct grantee, library member, former member, non-member, anonymous, blocked, and unauthorized users.

## Workflow

1. **State the rule being implemented in model terms.** Sharing mode, grant type (direct vs. library-dynamic), capability, and precedence — before touching code.
2. **Route through centralized permission logic.** Every access decision calls the shared backend engine. A hand-rolled check in a handler, query, or serializer is a defect even if it currently agrees with the engine.
3. **Enumerate every access path.** Detail views, previews, thumbnails, media streaming, downloads, attachments, search, feeds/walls, notifications, Live, Debates, Contributions, background jobs, exports, and shared links. For each, state how the rule is enforced and test it.
4. **Verify capabilities individually.** Read, Download, Comment, Broadcast, Debate, Share, and Print are enforced separately; Read never implies Download, Public never implies Download, Follow never implies Read.
5. **Test the actor matrix.** Owner, direct grantee, current library member, former member (immediately after removal), non-member, anonymous, blocked, unauthorized. Include revocation timing: membership removal and sharing-mode changes take effect immediately.
6. **Check metadata leakage.** Titles, thumbnails, previews, counts, follower lists, and error messages must not reveal private or Selected content to viewers without access. Selected content does not appear in library listings to non-members.
7. **Align frontend presentation.** Controls reflect the viewer's actual capabilities; absent access means absent or honestly-denied UI, never a working-looking control the API rejects, and never hidden-but-callable functionality treated as protection.
8. **Resolve documentation discrepancies.** If permissions documentation describes a capability as future while feature status reports it implemented (or vice versa), determine the truth from code and tests and fix the wrong document in the same change.

## Outputs

- A permission impact statement: rules touched, access paths audited, actor-matrix test evidence.
- Tests covering grant, revocation, precedence, and leakage cases for the change.
- Documentation corrections where docs and enforcement disagreed.

## Constraints

- Approved sharing model, preserved exactly: Private (owner/authorized administrators only; no library association; switching to Private removes all library associations), Selected (direct grants and/or library grants as dynamic groups; new members gain access dynamically; former members lose library-derived access immediately; direct grants independent; not listed to non-members), Public (readable by everyone including anonymous; does not imply Download).
- Precedence, preserved exactly: **Allow overrides Deny**; **No Rule is not Deny**; **Blocked is the highest-priority restriction**; **Follow does not grant Read**.
- Server-side enforcement on every path; the frontend is never the boundary.
- Libraries do not own files, and governance roles (Owner, Responsible) do not by themselves rewrite content ownership or grants.
- Blocking is respected by feeds, profiles, search, notifications, and interactions.
- Private content must not leak through previews, thumbnails, metadata, search, feeds, or attachments.
- Do not weaken a rule to make a feature easier; propose a documented product-decision change instead.

## Anti-patterns

- Checking permission in the detail endpoint but serving the thumbnail or preview from an unauthenticated static path.
- Treating No Rule as Deny, silently breaking grants that rely on Allow-overrides-Deny composition.
- Caching a member list or permission result so a removed member keeps access until cache expiry.
- Hiding a Download button while the download endpoint accepts any authenticated user.
- Returning 403 with the private file's title in the error body, or 404-vs-403 differences that enumerate private content.
- Granting Read to followers "temporarily" for a launch feature.

## Examples

### Example: former member revocation

A Selected file is granted to a library. A member reads it through
library-derived access and also holds a direct Read grant from the owner.
The member is removed from the library. Immediately: library-derived access
ends (the file leaves their library listing, feed, and search results; cached
previews are no longer served), while the direct grant continues to allow
Read. Both halves are tested; testing only the revocation half would miss
the independence of direct grants.

### Example: Public without Download

A Public file with no Download grant: anonymous visitors read it on its
Content Page; no download action is rendered; a direct call to the download
endpoint is rejected by the backend; the preview pipeline does not expose a
full-resolution original that amounts to a download. Read and Download are
verified as separate capabilities.

## Acceptance criteria

- Every access path for the touched content routes through centralized backend permission logic.
- Actor-matrix tests pass, including former-member revocation immediacy and blocked-user exclusion.
- Capabilities verified individually; Read/Public/Follow imply nothing beyond themselves.
- No metadata, preview, thumbnail, search, feed, notification, export, or shared-link leakage to unauthorized viewers.
- Frontend presentation matches enforced capabilities.
- Documentation and enforcement agree; discrepancies found were fixed, not noted and left.
