# Contributing to Khetm Agent Skills 𓋩𓅓𓉐

These skills record approved Khetm product decisions. Contributing here is
therefore closer to amending a specification than to editing documentation:
accuracy and approval matter more than speed.

## Ground rules

- **Product decisions need product-owner approval.** A pull request that
  changes a rule (sharing model, permission precedence, governance levels,
  Follow semantics, Live behavior, the unresolved-decisions list) must cite
  the approved decision it records. Without that, it is a proposal — label
  it as one and do not merge it as fact.
- **Unresolved decisions stay unresolved.** Do not write skills, templates,
  or examples that treat internal Live streaming, recording, private
  messaging, folder-level follow/comments/activity, extra post-visibility
  controls, or other open items as commitments.
- **Preserve the model exactly.** Private/Selected/Public; Allow overrides
  Deny; No Rule is not Deny; Blocked is highest priority; Follow does not
  grant Read; libraries do not own files; Owner and Responsible are the only
  administrative levels; Live is external-join, not internal streaming.
- **English only, with the hieroglyphic spelling** 𓋩𓅓𓉐 where Khetm is
  named in branding contexts. Do not add alternative spellings or glosses of
  the name.
- **No contradictions across repositories.** If a change here conflicts with
  `frontend-engineering-skills` or `canvas-animation-skills`, resolve it in
  favor of the Khetm product decision and update the other repository.

## Skill structure

Every `SKILL.md` contains, in order: front matter (`name`, `description`),
Purpose, Trigger conditions, Prerequisites, Workflow, Outputs, Constraints,
Anti-patterns, Examples, Acceptance criteria. Workflows are actionable
procedures, not general advice. Examples preserve actual product rules.

## Making a change

1. Open an issue describing the inaccuracy, gap, or approved decision to
   record, with evidence (implementation inspection, test, or decision
   record).
2. Edit the skill and its `references/` together; check templates,
   checklists, and examples that repeat the rule.
3. Test the changed skill against a representative task (Wall Composer,
   Content Page, Library Management, social interactions) and note the
   result in the pull request.
4. Bump `VERSION`: patch for corrections, minor for new skills/sections,
   major for rule changes that alter agent behavior incompatibly.
5. A reviewer verifies: structure complete, rules accurate, no unresolved
   decision converted into a commitment, cross-repository consistency.

## Style

Plain, precise English. Name actors and observable results. Prefer "a
former member loses library-derived access immediately" over "access is
revoked appropriately".
