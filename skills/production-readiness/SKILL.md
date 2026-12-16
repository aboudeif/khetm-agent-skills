---
name: production-readiness
description: Operational, privacy, release, recovery, and maintenance requirements for shipping Khetm to real users.
---

# Production Readiness

## Purpose

A feature that works on a developer's machine is not a product. This skill
defines what Khetm 𓋩𓅓𓉐 needs to run for real people: correct authorization
under load and failure, privacy honored in logs and backups, releases that
can be rolled back, recovery that has actually been rehearsed, and
maintenance that keeps documentation, dependencies, and data honest over
time.

It is the gate skill: other skills define building correctly; this one
defines being allowed to call it production.

## Trigger conditions

Load and apply this skill when:

- Preparing a release, deployment, or public launch.
- Adding infrastructure: hosting, storage, backups, monitoring, background jobs, email/notifications delivery.
- An incident, data-loss scare, or failed deployment needs a systemic fix.
- Reviewing whether a feature is safe to enable for all users.

Do not load it for work that none of the triggers cover; loading irrelevant
skills dilutes the ones that matter.

## Prerequisites

- The master checklist's production-operations, security/privacy, performance/reliability, and documentation sections.
- Access to deployment configuration, backup/restore procedures, and monitoring as they actually exist — inspected, not assumed.
- `security-and-permissions` sign-off for anything exposing content or personal data.

## Workflow

1. **Verify the definition of complete.** User outcome clear, journeys working, controls functional, states handled, responsive/RTL correct, accessibility met, contracts correct, permissions server-enforced, tests as evidence, documentation updated. Anything less is `IMPLEMENTED`, not `VERIFIED`.
2. **Check data integrity and recovery.** Backups exist, are encrypted/access-controlled, and a restore has been rehearsed end to end with timing recorded. Migrations are reversible or have a documented recovery path. Uploads and media storage survive deploys.
3. **Check privacy in operations.** Logs, analytics, error reports, and backups do not collect or expose private content, credentials, or personal data beyond documented purpose. Private content stays private in every operational artifact, not only in the UI.
4. **Check performance at realistic scale.** Pagination on scalable collections (no unbounded listings; watch known limits such as library listings), media/preview pipelines bounded, feed/search queries indexed and permission-filtered without N+1 blowups, lower-powered mobile devices tested.
5. **Check reliability behavior.** Timeouts, retries with backoff, idempotent submissions, background-job failure handling, and graceful degradation that never falls back to exposing content or skipping authorization.
6. **Prepare the release.** Versioned build, changelog/release notes honest about limitations (for example, Live is external-join, not internal streaming), rollback plan, migration order, and a named human who can execute rollback.
7. **Confirm observability.** Health checks, error alerting, and audit logging sufficient to detect permission failures, data corruption, and abuse — without logging private content itself.
8. **Synchronize documentation.** README, feature status, permissions documentation, and known-limitations lists match the shipped behavior; discrepancies are release blockers, not follow-ups.
9. **Record the gate decision.** What was verified, with evidence; what remains unverified and accepted as risk, by whom. Never claim final verification from CI alone.

## Outputs

- A release-readiness record using `templates/release-readiness.md`.
- Evidence links: test runs, restore rehearsal, performance checks, permission audit.
- An explicit known-limitations list shipped with the release.

## Constraints

- No release claims a capability that does not exist and has not been verified — internal streaming, recording, and private messaging included.
- Authorization is never bypassed for operational convenience (debug endpoints, admin shortcuts, cache fallbacks).
- Backups and logs are held to the same privacy standard as the product surface.
- Unresolved product decisions are not shipped by default under release pressure.
- Rollback must be possible without data loss beyond a stated, accepted window.

## Anti-patterns

- "Backups are configured" with no rehearsed restore.
- Launching with an unbounded listing endpoint that works in testing with twelve libraries and times out with twelve thousand.
- Error tracking that captures request bodies containing private content or tokens.
- Release notes describing external-join Live as "live streaming".
- Marking the release verified because CI is green while human journey checks never ran.
- A migration with no rollback story deployed on a Friday because the feature was ready.

## Examples

### Example: release gate for library pagination

The library listing historically capped at 100 with no scalable pagination.
Readiness review: implement cursor pagination, verify no duplicates/skips
across pages with membership changes mid-scroll, confirm Selected content
still absent from non-member listings at every page, measure response time
with a realistic library count, update documentation, and only then mark the
item `VERIFIED` with the evidence attached.

### Example: honest limitations in release notes

"Live Sessions: create and join sessions around content via external join
links. Internal streaming and recording are not part of this release." —
stated plainly, instead of implying a streaming product that does not
exist.

## Acceptance criteria

- Definition-of-complete criteria evidenced for everything in the release scope.
- Backup restore rehearsed; rollback plan named and executable.
- Privacy reviewed across logs, analytics, error reports, and backups.
- Performance and pagination verified at realistic scale on lower-powered devices.
- Documentation, feature status, and known limitations match shipped behavior.
- Gate decision recorded with evidence and accepted risks named.
