# Checklist: production readiness

Use at every release gate. Companion to `skills/production-readiness` and
`templates/release-readiness.md`.

## Completeness

- [ ] User outcomes clear; journeys work end to end on the rendered build
- [ ] No dead ends, inert controls, fake functionality, placeholder data
- [ ] States handled: loading, empty, validation, success, failure/retry,
      cancellation, closed
- [ ] Mobile, tablet, desktop, RTL, LTR; accessibility verified

## Security and privacy

- [ ] Permission review checklist passed for everything in scope
- [ ] Logs, analytics, error reports, backups free of private content,
      credentials, and excess personal data
- [ ] Dependency and secret hygiene checked; abuse/moderation paths work
- [ ] No authorization bypass for operational convenience

## Performance and reliability

- [ ] Scalable collections paginated; no unbounded listings
- [ ] Realistic-scale data tested; lower-powered mobile tested
- [ ] Timeouts, retries, idempotency, background-job failures handled
- [ ] Degradation never exposes content or skips authorization

## Data and recovery

- [ ] Backups exist, access-controlled, restore rehearsed with timing
- [ ] Migrations reversible or recovery path documented
- [ ] Uploads/media survive deploys

## Release mechanics

- [ ] Versioned build; honest changelog and known limitations
- [ ] Rollback plan with named owner; deployment/migration order defined
- [ ] Observability: health, alerting, audit signals without private content
- [ ] Documentation synchronized with shipped behavior
- [ ] Gate decision recorded with evidence and accepted risks
- [ ] Nothing claimed `VERIFIED` on build/CI alone
