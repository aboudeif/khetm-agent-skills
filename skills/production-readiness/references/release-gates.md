# Release gates reference

Companion to `../SKILL.md`. A gate is passed on evidence, not intention.

## Gate list

| Gate | Evidence required |
| --- | --- |
| Product completeness | Journeys walked on rendered build; states handled; no fake functionality |
| Permissions | Actor-matrix tests; access-path audit; revocation immediacy |
| Accessibility & i18n | Keyboard/screen-reader checks; Arabic RTL and English LTR journeys |
| Responsive | Mobile, tablet, desktop layouts verified on real viewports |
| Performance | Realistic-scale data; pagination; media pipeline bounds; Core Web Vitals where applicable |
| Reliability | Failure injection or reasoned review: timeouts, retries, idempotency, job failures |
| Data & recovery | Backup restore rehearsal with timing; migration rollback path |
| Privacy & security | Log/analytics/backup review; dependency and secret hygiene; abuse/moderation paths |
| Documentation | README, feature status, permissions docs, limitations synchronized |
| Release mechanics | Versioned build, changelog, rollback owner, deployment order |

## Status discipline

- `IMPLEMENTED` — code exists, final verification not passed.
- `VERIFIED` — acceptance criteria have evidence attached.
- A green build or CI run alone never promotes anything to `VERIFIED`.

## Known-limitations honesty

Every release states what it does not do, in user terms. Standing examples
until decisions change: Live is external-join (no internal streaming, no
recording); private messaging does not exist; folder-level
follow/comments/activity do not exist.

## Incident follow-through

After an incident: timeline, root cause, user/data impact, fix, and the
checklist or gate change that prevents recurrence. Blameless, specific, and
recorded where the next release gate will see it.
