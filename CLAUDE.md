# learning-guides

The website of learner guides for Endless Access programs, published with GitHub Pages at https://endlessm.github.io/learning-guides/. Each guide is a self-contained HTML page in its own folder (`<folder>/index.html`). Readers are beginner game designers, generally 13 to 18, with little or no Godot or programming experience.

## Layout

- `index.html` - the Core Threadbare Guide Hub. It lists Core: Threadbare guides only.
- Guide folders at the root (`add-dialogue/`, `teleporter-challenge/`, `fill-barrels-ink-drinkers/` and so on) - Core: Threadbare how-to guides and challenges, linked from the hub.
- `core-threadbare/session-N/` - Core: Threadbare session guides, one page per session. Session-guide rules are in `core-threadbare/CLAUDE.md`.
- `explore-godot/<guide>/` - Explore: Godot guides. Not on the hub. Rules in `explore-godot/CLAUDE.md`.
- `explore-threadbare/<guide>/` - Explore: Threadbare guides. Not on the hub. Rules in `explore-threadbare/CLAUDE.md`.
- `game-design-glossary/` - the bilingual Game Design Glossary. A copy is also kept as a claude.ai artifact, which must match what is published here.
- `Claude outputs/` - gitignored scratch space for drafts, clips and review builds. Never link to it from a published page.

## Two languages on every page

- Each guide is English and Spanish on one page, switched with `?lang=en` and `?lang=es`.
- Use inline paired English/Spanish spans. Never use the positional `data-i18n` dictionary or override-array pattern.
- A change in one language is made in the other in the same edit, including text set by JavaScript (demo text, labels, quiz feedback). The Spanish toggle shows the exact translation of its English companion.
- Spanish Godot UI labels match the Spanish Godot editor (Escena, Señales, Grupos, Crear Nodo Raíz, Sistema de Archivos). Node types, file names and Inspector property names stay in English.

## Adding a Core: Threadbare guide

- Wire it into the hub in its category, and match the setup of the published guides in every way that matters (structure, language toggle, navigation).
- A StoryQuest kit scene or file path shown in a guide gets a subtle copy button beside it.

## Copy and teaching conventions

- Implement supplied wording exactly; propose rewrites for review rather than making them.
- Copy matches what is visible on screen in Godot.
- No em dashes in new or edited copy. No overclaiming ("always", "all", "every") and no filler phrases.
- Invitational tone outside of steps; past-tense action-verb checkpoints; middle-school reading density.
- Never give learners information before they have a reason to need it; concrete examples follow abstractions.
- Pair text and figures: paragraph A, figure A, paragraph B, figure B. Figures show the whole Godot editor, not a cropped strip.
- Screenshots behind underlined terms open as modal pop-outs. Add click-to-enlarge to an image only when asked.
- Attaching a script is shown as: click the node, then the scroll (Attach Script) icon in the Scene dock. Learners never hand-type file paths; show the folder button or file browser instead.
