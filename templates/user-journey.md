# User journey: <name>

> One journey per file. Write from the user's side of the screen.

## Actor and precondition

> Who is acting (owner, member, non-member, anonymous, …) and what is true
> before they start (account state, memberships, sharing modes).

## Goal

> What the user wants to accomplish, in their words.

## Steps

| # | User action | System response | Notes |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2 |  |  |  |

> Include the entry point (which Wall, page, notification, or link) and the
> successful end state, visible where the user is looking.

## Alternative and failure paths

- **Empty state:** what the user sees when there is nothing yet, and the
  next step offered.
- **Validation error:** what is rejected, how it is explained, what input is
  preserved.
- **Permission denied:** what is shown without leaking private content, and
  the legitimate next step if one exists.
- **API/network failure:** actionable message and retry behavior.
- **Cancellation/abandonment:** what happens to drafts and partial work.

## Permission checkpoints

> At which steps access is decided, by which capability and sharing mode,
> and what changes if membership or sharing mode changes mid-journey.

## Success evidence

> How a reviewer verifies this journey on the rendered product (accounts,
> data, viewports, languages).
