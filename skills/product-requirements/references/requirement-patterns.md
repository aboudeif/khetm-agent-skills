# Requirement patterns reference

Reusable phrasing and checklists for writing Khetm requirements. Companion to
`../SKILL.md`.

## Requirement sentence pattern

> Given <actor and precondition>, when <action>, then <observable result>,
> and <what must not happen>.

The negative clause is mandatory for anything permission-related. Examples:

- Given a Private file, when its owner opens the share dialog, then library
  association is unavailable, and the file does not appear in any library
  listing, feed, search result, or preview for anyone else.
- Given Selected content granted to a library, when a member is removed from
  that library, then their library-derived Read access ends immediately, and
  any direct grant they separately hold is unaffected.
- Given a Public file without Download permission, when an anonymous visitor
  opens its Content Page, then they can read it, and no download action is
  offered or accepted by the API.

## Actor matrix to consider for every access-related requirement

| Actor | Questions to answer |
| --- | --- |
| Owner | Full control? Which actions remain restricted (e.g. blocked counterparties)? |
| Direct grantee | Which capabilities were granted directly, independent of libraries? |
| Library member (current) | What does membership derive right now? |
| Former member | What ended immediately on removal? What direct grants survive? |
| Non-member | What is invisible, not merely disabled? |
| Anonymous | What does Public actually expose without an account? |
| Blocked user | Blocked is the highest-priority restriction — where is it checked? |
| Responsible / library Owner | Governance actions vs. content access — these are different axes. |

## State checklist for every journey

- Loading (including skeleton where the surface uses one)
- Empty (first-run and filtered-to-empty are different states)
- Validation error (field-level, actionable, preserves entered data)
- Permission denied (explains without leaking private content)
- API/network failure with retry
- Success (visible result without an unexplained manual refresh)
- Cancellation / abandonment (drafts preserved where practical)
- End of collection (pagination exhausted)

## Status vocabulary

Use these statuses in checklists and reports; do not invent synonyms:

- `NOT_STARTED`
- `IN_PROGRESS`
- `IMPLEMENTED` — code exists, final verification not passed
- `NEEDS_REVIEW`
- `VERIFIED` — acceptance criteria have evidence
- `BLOCKED`

A task is never `VERIFIED` on the strength of a build or CI run alone.

## Smells that a requirement is not ready

- It names a screen but not a user outcome.
- It says "manage", "handle", or "support" without enumerating actions.
- It describes what members see but not what non-members must not see.
- It assumes a backend field exists without checking the contract.
- It resolves an unresolved product decision by implication.
