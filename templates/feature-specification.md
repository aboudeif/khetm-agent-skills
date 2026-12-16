# Feature specification: <name>

> Copy this template per feature. Delete guidance blockquotes before review.

## User problem and intended outcome

> Who is the user, what are they trying to accomplish, what does success look
> like from their side? One paragraph, no implementation terms.

## Classification

> New capability / behavior change / defect fix / documentation correction.
> For a behavior change, state old and new behavior side by side. For a
> defect, link the reproduction.

## Entities and relationships

> Which existing entities are involved, and which relationships are created,
> changed, or deleted. If a new entity is proposed, justify why existing
> ones cannot express the feature.

## User journeys

> Link journey documents (`user-journey.md`): happy path plus empty,
> validation, permission-denied, failure/retry, and cancellation journeys.

## Sharing and permissions

> Sharing modes involved; capabilities (Read, Download, Comment, Broadcast,
> Debate, Share, Print) per action; behavior for owner, direct grantee,
> library member, former member, non-member, anonymous, blocked users.
> Confirm precedence: Allow overrides Deny; No Rule is not Deny; Blocked
> highest; Follow does not grant Read.

## Edge cases

> Boundaries, duplicates, concurrency, deleted/moved targets, membership or
> sharing-mode changes mid-flow, large collections and pagination.

## Dependencies and contract changes

> Endpoints/DTO fields to add or change, migrations, prerequisite features,
> documentation to update in the same change.

## Assumptions and open decisions

> Each assumption labeled with an owner who can confirm it. Anything on the
> unresolved-decisions list stays a decision, recorded here — never an
> implicit commitment.

## Acceptance criteria

> Link `acceptance-criteria.md` instance. Observable statements, including
> negative criteria.

## Definition of complete for this feature

- [ ] User problem and outcome clear
- [ ] Complete journey works entry to outcome
- [ ] Every visible control performs its advertised action
- [ ] Loading / empty / validation / success / failure / retry / cancellation states handled
- [ ] Mobile, tablet, desktop, RTL, LTR correct
- [ ] Accessibility requirements met
- [ ] API contracts correct; no fabricated frontend data
- [ ] Permissions enforced server-side on every access path
- [ ] Tests and manual review provide evidence
- [ ] Documentation and known limitations updated
