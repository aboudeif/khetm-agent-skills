# Khetm Agent Skills 𓋩𓅓𓉐

Agent skills that preserve Khetm 𓋩𓅓𓉐 product knowledge, requirements,
social-network semantics, and the rules agents must follow when changing the
product.

Khetm is a social network centered on digital content and shared libraries.
Its rules — the Private/Selected/Public sharing model, permission precedence,
libraries that associate with files without owning them, exactly two
administrative levels, Follow that never grants Read, Live Sessions joined
through external URLs rather than internal streaming — are easy to break with
generic social-network assumptions. This repository exists so agents load the
real rules instead of re-deriving or reinventing them.

These skills are reusable engineering knowledge and workflow assets. They are
not a runtime dependency of Khetm.

## Skills

| Skill | What it governs |
| --- | --- |
| [product-requirements](skills/product-requirements/SKILL.md) | Turning ambiguous requests into explicit requirements, journeys, edge cases, dependencies, and acceptance criteria. |
| [khetm-product-architecture](skills/khetm-product-architecture/SKILL.md) | Entities, relationships, sharing model, libraries, social graph, and approved decisions. |
| [social-network-patterns](skills/social-network-patterns/SKILL.md) | Walls, feeds, posts, attachments, reactions, comments, profiles, follows, discovery, notifications, Live, Debates, Contributions. |
| [product-ux-design](skills/product-ux-design/SKILL.md) | Hierarchy, interaction design, discoverability, forms, feedback, empty/error states, cognitive load. |
| [information-architecture](skills/information-architecture/SKILL.md) | Navigation, routes, page hierarchy, contextual navigation, content relationships. |
| [usability-audit](skills/usability-audit/SKILL.md) | Confusing controls, unclear terminology, dead ends, unnecessary steps, failed journeys. |
| [security-and-permissions](skills/security-and-permissions/SKILL.md) | The approved permission model and server-side enforcement on every access path. |
| [production-readiness](skills/production-readiness/SKILL.md) | Operational, privacy, release, recovery, and maintenance requirements. |

Each skill states its purpose, trigger conditions, prerequisites, workflow,
outputs, constraints, anti-patterns, examples, and acceptance criteria.
Reference material lives in each skill's `references/` directory.

## How an implementation agent uses this repository

1. Before starting a Khetm task, identify which skills the task triggers
   (each `SKILL.md` lists its trigger conditions) and load them.
2. Load `khetm-product-architecture` for any behavior change, and
   `security-and-permissions` for anything touching access.
3. Inspect the current implementation and API contracts; do not assume
   documentation describes runtime behavior.
4. Use the templates for specifications, journeys, acceptance criteria,
   product decisions, UX audits, and release readiness.
5. Verify against the checklists before calling work complete. A feature is
   complete only when its user journey works, every visible control performs
   its advertised action, states are handled, permissions are enforced
   server-side, tests provide evidence, and documentation is synchronized.
6. Report status honestly: `NOT_STARTED`, `IN_PROGRESS`, `IMPLEMENTED`,
   `NEEDS_REVIEW`, `VERIFIED`, `BLOCKED`. Never `VERIFIED` on CI alone.

## Templates, checklists, examples

- `templates/` — feature specification, user journey, acceptance criteria,
  product decision, UX audit, release readiness.
- `checklists/` — social feature completion, permission review, production
  readiness.
- `examples/` — worked applications of these skills to representative tasks:
  [Wall and Composer](examples/wall-and-composer/README.md),
  [Content Page](examples/content-page/README.md),
  [Library Management](examples/library-management/README.md),
  [Social Interactions](examples/social-interactions/README.md).

## The three agent-skills repositories

This repository is one of three independent, version-controlled agent-skills
repositories. They are reusable engineering knowledge and workflow assets, not
runtime dependencies of any application.

| Repository | Scope |
| --- | --- |
| [khetm-agent-skills](https://github.com/aboudeif/khetm-agent-skills) | Khetm 𓋩𓅓𓉐 product knowledge: requirements, product architecture, social-network semantics, product UX, information architecture, usability audit, security and permissions, production readiness. |
| [frontend-engineering-skills](https://github.com/aboudeif/frontend-engineering-skills) | Reusable frontend engineering: architecture, React, TypeScript, design systems, components, state, API integration, responsive interfaces, accessibility and i18n, performance, testing, visual QA. |
| [canvas-animation-skills](https://github.com/aboudeif/canvas-animation-skills) | Specialist canvas and animation knowledge: Canvas 2D, rendering architecture, animation loops, interaction, particles, graph visualization, responsive/high-DPI canvas, canvas accessibility and performance, WebGL evaluation. |

### Scope boundaries and precedence

- Product semantics — what a feature means, who may do what, and which
  decisions are approved — belong to `khetm-agent-skills`.
- How a web interface is engineered in general belongs to
  `frontend-engineering-skills`.
- How canvas-based visuals and animation are engineered belongs to
  `canvas-animation-skills`.
- The repositories must not contradict each other. When a generic pattern in
  the frontend or canvas repositories conflicts with an approved Khetm
  product decision, **the Khetm product decision takes precedence**.
- Canvas is never a replacement for semantic HTML controls, text, forms, or
  navigation.

## Versioning

The repository version is in `VERSION` (semantic versioning). Skills are
versioned and changes are reviewed; a change to a product rule in these
skills requires the same approval as the product decision it records. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
