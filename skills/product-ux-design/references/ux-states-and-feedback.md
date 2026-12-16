# UX states and feedback reference

Companion to `../SKILL.md`.

## State matrix (design all that apply, every surface)

| State | Must communicate | Must offer |
| --- | --- | --- |
| Loading | What is loading; skeleton matching final layout where used | Nothing blocking; no layout jump on arrival |
| Empty (first run) | Why it is empty; what belongs here | The action that creates the first item, or useful discovery |
| Empty (filtered) | That filters caused emptiness | Clear/adjust filters |
| Validation error | Which field, what is wrong, how to fix | Preserved input; focus to first problem |
| Permission denied | That access is restricted, without leaking private content | A legitimate next step (request/join/sign in) where one exists |
| Failure | What failed, in actionable terms | Retry that actually retries |
| Success | What changed, visibly, in place | The natural next action |
| Closed / unavailable | Why (session closed, debate closed, content removed) | Related content or navigation onward |
| End of collection | That everything has been shown | Nothing; no fake "load more" |

## Feedback rules

- Acknowledge every action immediately: pressed state, progress for uploads
  and submissions, disabled-while-in-flight where duplicate submission would
  corrupt state.
- Success is shown where the user is looking (the post appears in the Wall),
  not only in a transient toast.
- Errors name the fixable cause ("File is larger than the limit") rather
  than the system's feelings ("Something went wrong").
- Destructive/governance confirmations state consequences in product terms:
  who loses access, what is removed, what cannot be undone.

## Copy rules for permission and membership states

- Say who can do what: "Members of <library> can read this file. New members
  get access automatically; people who leave lose it."
- Separate Read from Download in words, not only in icons.
- Follow ≠ Join, Follow ≠ Read: label consequences where confusion is likely.
- Live: "Join on <external service>" with the destination visible; never
  "Watch live here" for an external-join implementation.

## Cognitive-load checks

- One primary action per surface; secondary actions grouped, destructive
  actions separated.
- Defaults match approved rules so the common path needs no decisions.
- Advanced options disclosed progressively, not deleted.
- No field the contract cannot save or clear; if a field cannot be cleared,
  the UI says so instead of silently ignoring the attempt.
