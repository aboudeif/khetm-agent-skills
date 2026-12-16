# Permission matrix reference

Companion to `../SKILL.md`.

## Sharing modes

| Mode | Who can read | Library association | Notes |
| --- | --- | --- | --- |
| Private | Owner / authorized administrators only | Forbidden; switching to Private removes all associations | Invisible to everyone else everywhere, including metadata |
| Selected | Direct grantees and/or current eligible members of granted libraries | Allowed; library grant is a dynamic group | Not shown in library listings to non-members; former members lose library-derived access immediately; direct grants independent |
| Public | Everyone, including anonymous | Allowed | Does not imply Download |

## Capabilities (enforced separately, server-side)

Read · Download · Comment · Broadcast · Debate · Share · Print

- Read does not imply Download. Public does not imply Download.
- Follow (User/Library/File) grants no capability; it is a subscription
  relationship only.
- Broadcast gates Live participation actions; Debate gates debate actions.
  Preserved default: a user who can read content may start a Live/Debate
  around it, including Selected content, unless explicitly changed.

## Precedence

1. **Blocked** — highest-priority restriction; overrides grants.
2. **Allow overrides Deny** — an applicable Allow wins over Deny.
3. **No Rule is not Deny** — absence of a rule is not a denial; do not
   implement default-deny where the model says no-rule.

## Access-path audit list

Detail/content page · preview · thumbnail · media delivery · download ·
print · attachments · search (including suggestions/counts) · feeds and
walls (global, library, profile) · notifications · Live listing/detail/
messages · Debates · Contributions · background jobs · exports · shared
links · API list endpoints and their DTO fields (owner identity, follow
state, counts).

For each path: which centralized check runs, what an unauthorized viewer
receives, and what metadata could leak.

## Actor test matrix

Owner · direct grantee · current library member · former member (immediately
after removal) · non-member · anonymous · blocked user · unauthorized user.
Cross with: each sharing mode, each capability, grant and revocation timing,
and sharing-mode transitions (especially → Private removing associations).
