# Spec: principle-deep-modules

## Behaviors
- **Given** a `how` decision that adds a module other code calls, changes what a module exposes, or moves behavior between modules, **when** an agent reading `principle-deep-modules` drafts options, **then** one option is the deep way and the recommendation favors it.
- **Given** an edit inside one module that changes nothing it exposes, **when** the agent reads the principle, **then** it does not treat it as a Foundation Change.
- **Given** a deep option that makes the user's experience worse, **when** the agent recommends, **then** it recommends the better experience and records nothing about the clash.
- **Given** step 2 (Identify The Delta), **when** the agent writes the delta, **then** the principle does not apply.

## Rules
- Terms match `GLOSSARY.md` exactly: Deep Module, Shallow Module, Seam, Foundation Change.
- The deletion test: delete the module; if complexity spreads to every caller it was deep, if callers barely change it was shallow.
- Skills, playbooks and principles count as modules in skill repos.
- No deepens/shallows tags; a reason mentions depth only when depth decided it.
- Same frontmatter shape as other principles (`name`, `description`, `disable-model-invocation: true`), 3–4 short paragraphs.
- `docs/principles.md` gains one row in the existing format.

## Examples
| Input | Expected output |
|-------|-----------------|
| Add `/best-options`, called by 4 skills | Foundation Change: yes |
| Reword one step inside `/grill-what` | Foundation Change: no |
| Delete `/grill-what-with-docs` | callers barely change → it is shallow |

## Not shown in the demo
- The exact wording of the principle (written during execution).
