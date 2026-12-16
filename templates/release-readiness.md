# Release readiness: <version>

- **Release scope:** <features and fixes included>
- **Build/version:** <…>
- **Rollback owner:** <named human>
- **Gate decision:** Ship / Ship with accepted risks / Do not ship

## Gate evidence

| Gate | Status | Evidence |
| --- | --- | --- |
| Product completeness (journeys, states, no fake functionality) |  |  |
| Permissions (actor matrix, access paths, revocation) |  |  |
| Accessibility and i18n (keyboard, screen reader, RTL/LTR) |  |  |
| Responsive (mobile, tablet, desktop) |  |  |
| Performance at realistic scale (pagination, media bounds) |  |  |
| Reliability (timeouts, retries, idempotency, job failures) |  |  |
| Data and recovery (backup restore rehearsed, migration rollback) |  |  |
| Privacy and security (logs, analytics, backups, secrets, abuse paths) |  |  |
| Documentation synchronized (README, feature status, limitations) |  |  |
| Release mechanics (changelog, deployment order, rollback plan) |  |  |

## Known limitations shipped

> In user terms. Standing honesty rules: Live is external-join, not internal
> streaming; no recording; no private messaging; no folder-level
> follow/comments/activity — until approved decisions change them.

## Accepted risks and unverified items

> Each with an owner and a follow-up. Nothing here may be described to users
> as verified.

## Post-release checks

> Health, error rates, permission-failure signals, and the time window in
> which rollback remains the default response to a serious defect.
