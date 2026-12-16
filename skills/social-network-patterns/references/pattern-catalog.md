# Social pattern catalog

Companion to `../SKILL.md`. The approved pattern per surface, in brief.

## Global Wall and Feed

- Discover and Following are distinct experiences; new users get useful
  discovery before following anyone.
- Filters/tabs as agreed: All, Posts, Files, Live, Debates, Libraries,
  Contributions. Filter selection, URL/navigation state, and results agree.
- Cards communicate author, time, content, context, and available actions.
- Cursor pagination; no duplicates or skips when loading more; explicit
  end-of-feed state.
- Distribution respects visibility, permissions, follows, memberships,
  blocks. Social activity is distinct from security audit events.

## Post Composer

- Obvious entry point from the relevant Wall; usable text area with clear
  placeholder and focus behavior; clearly visible, correctly labeled
  **Publish** action.
- Attachment selection per backend capabilities, with previews, metadata,
  removal before publishing, type/size validation, upload progress and
  failure handling.
- Duplicate-submission prevention; submission state managed while in flight;
  drafts/text preserved on recoverable errors where practical.
- Clear success state; the published post appears in the expected Wall/feed
  without an unexplained manual refresh.
- Standalone posts and posts associated with a file or library; audience
  controls only to the extent approved rules and contracts support.
- Verified journey: open composer → write → attach → preview → publish →
  see result; on mobile, desktop, Arabic, and English.

## Posts, comments, reactions

- Create/read/edit/delete per permissions and contracts; author identity and
  timestamps clear; actions discoverable and contextual; report/moderation
  available.
- Related-post logic uses the approved association behavior (explicit
  node association vs. attachment-only posts is a documented question to
  verify, not assume).

## Profiles and social graph

- Public identity, avatar, biography, navigation to public posts/content.
- Follow User / Library / File independent; follower/following info where
  contracts support it; some following lists are current-user-only — do not
  promise more without approval.
- Block/unblock and report flows complete and respected everywhere.

## Live Sessions

- Listing and detail; create/edit/start/close/join/leave per contracts;
  state and availability obvious; presented content/range where supported.
- External join URLs displayed clearly and safely. Not internal streaming.
- Empty, loading, error, closed, unavailable states. Broadcast capability
  enforced on all relevant endpoints.

## Debates

- Listing and detail; creation and participation; optional sides as
  designed; arguments and supported reply depth; reactions; close/reopen.
- Topic, content context, sides, participation rules, and state are clear.
- Debate capability enforced; permissions and blocks respected; reporting
  and moderation available.

## Contributions and provenance

- Sources, Corrections, Translations, Versions, Notes: create/edit/detail
  within supported contracts.
- Attribution, original author, source notes, and provenance preserved.
- Contribution never transfers ownership; a rights declaration is not proof
  of legal ownership.

## Search, discovery, notifications

- Unified search respects permissions and blocks; private content never
  leaks through results, previews, or metadata.
- Notifications reflect real activity the recipient may see; messaging scope
  stays within approved decisions (private messaging is unresolved).
