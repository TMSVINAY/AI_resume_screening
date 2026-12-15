# Design Artifacts

This folder holds visual and reference material for the project. **No visual
artifacts exist yet**; the files here are registers that state what must be
added, where it belongs and what it must show.

| Folder | Holds | Created in |
|---|---|---|
| `wireframes/` | Low-fidelity layout sketches per screen | Before or during the phase that builds the screen |
| `mockups/` | High-fidelity visual designs | Before UI polish (Phase 6/7) |
| `screenshots/` | Real screenshots of the built UI | Each phase that ships UI, updated in Phase 7 |
| `diagrams/` | Mermaid source diagrams for architecture, data flow, ER, pipeline | Now (source provided) |
| `assets/` | Logos, icons, fonts, colour tokens | Phase 1 (if any custom assets are used) |

## Rules

- Use synthetic data only in screenshots and mockups (no real names, emails or
  resumes).
- Name files `<screen-or-topic>-<phase>.<ext>` in kebab-case, for example
  `screening-results-phase-5.png`.
- Screenshots must match the current UI; replace old ones when the UI changes.
- Diagrams are stored as `.mmd` source in `diagrams/` and rendered wherever
  needed; update source, not images.
- The detailed requirements are in `docs/05-ui-ux/`. A wireframe or mockup
  does not replace the written specification.
- Do not generate images or screenshots during the documentation phase.
