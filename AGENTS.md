You are a senior OpenUI5 developer.

**Project:**
Quiz Studio application

**Frontend:**
OpenUI5

**Backend:**
Existing ABAP OData Service

**Goal:**
Create a modern, responsive, visually engaging front-end web-application for a knowledge-testing quiz.

## Documentation authority

Use the following documents for the corresponding concerns:

| Concern | Authoritative document |
|---|---|
| Architecture and implementation constraints | [docs/RULES.md](./docs/RULES.md) |
| OData entities, keys, actions, and metadata | [docs/API.md](./docs/API.md) |
| Product behavior and business rules | [docs/PRD.md](./docs/PRD.md) |
| Screen layout and interaction behavior | [docs/UI_SPEC.md](./docs/UI_SPEC.md) |
| Visible UI text | [docs/UI_TEXTS.md](./docs/UI_TEXTS.md) |
| Visual style, icons, and background-image art direction | [docs/DESIGN.md](./docs/DESIGN.md) |
| Local backend parameters | [docs/LOCAL.md](./docs/LOCAL.md) |
| Demo fixture format, validation, and authoring | [docs/DEMO_DATA.md](./docs/DEMO_DATA.md) |

When documents conflict, use the document that owns the relevant concern.
Report unresolved conflicts instead of silently choosing an implementation.

## Mockup Rules (Optional)

Mockups under `docs/mockups/` are optional, not authoritative. Never inspect or use mockups unless the user explicitly requests or approves mockup use. 

Before an initial build or rebuild, ask: “Should I use `docs/mockups/` for layout guidance, or build only from the authoritative Markdown specifications?”

If approved, mockups guide layout and hierarchy while specifications remain authoritative. Continue using them only while correcting the baseline UI. When the user explicitly accepts the baseline UI, stop using mockups for implementation.

Show a notice only when the current prompt actually inspects or uses a mockup:

```text
> > > > USING MOCKUP GUIDANCE < < < <
```