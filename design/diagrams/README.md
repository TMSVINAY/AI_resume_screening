# Diagrams

Mermaid source diagrams. Render with GitHub, VS Code (Markdown Preview Mermaid)
or any Mermaid renderer. Update the source here and the copy embedded in the
related doc together.

| File | Shows | Related doc |
|---|---|---|
| `system-architecture.mmd` | Components and connections | `docs/02-architecture/system-architecture.md` |
| `data-flow.mmd` | Upload → extraction → matching → review flow | `docs/02-architecture/data-flow.md` |
| `processing-pipeline.mmd` | Resume pipeline stages and states | `docs/02-architecture/resume-processing-pipeline.md` |
| `er-diagram.mmd` | Database entities and relations | `docs/03-database/entity-relationship-diagram.md` |
| `module-dependencies.mmd` | Backend module dependencies | `docs/02-architecture/component-architecture.md` |

Rules:
- One diagram per file; file name = topic.
- Use plain Mermaid syntax that works on GitHub.
- When the architecture changes, update both the `.mmd` and the doc.
- Do not add rendered PNGs to this folder unless a document needs one.
