# Checklist: permission review

Use for any change touching sharing, grants, membership, follows, blocks, or
content exposure. Companion to `skills/security-and-permissions`.

## Model fidelity

- [ ] Sharing modes exactly Private / Selected / Public, semantics unchanged
- [ ] Private: owner/authorized administrators only; no library association;
      switching to Private removes all associations
- [ ] Selected: direct and/or library-dynamic grants; new members gain
      access dynamically; former members lose library-derived access
      immediately; direct grants independent; not listed to non-members
- [ ] Public: readable by everyone including anonymous; Download not implied
- [ ] Precedence preserved: Allow overrides Deny; No Rule is not Deny;
      Blocked highest priority; Follow grants no Read
- [ ] Libraries do not own files; Owner/Responsible are the only admin levels

## Enforcement

- [ ] Every access path routes through centralized backend permission logic
- [ ] Capabilities enforced individually: Read, Download, Comment,
      Broadcast, Debate, Share, Print
- [ ] Paths audited: detail, preview, thumbnail, media, download, print,
      attachments, search, feeds/walls, notifications, Live, Debates,
      Contributions, background jobs, exports, shared links, list DTOs
- [ ] No metadata leakage (titles, thumbnails, counts, error bodies) to
      unauthorized viewers
- [ ] Revocation immediate on membership removal and sharing-mode change;
      no stale cache grants access

## Actor matrix tests

- [ ] Owner
- [ ] Direct grantee
- [ ] Current library member
- [ ] Former member, immediately after removal
- [ ] Non-member
- [ ] Anonymous
- [ ] Blocked user
- [ ] Unauthorized user

## Presentation and documentation

- [ ] Frontend controls reflect enforced capabilities; hiding is not the boundary
- [ ] Copy never implies access, download, membership, or streaming that
      does not exist
- [ ] Permissions documentation and enforcement agree; discrepancies fixed
