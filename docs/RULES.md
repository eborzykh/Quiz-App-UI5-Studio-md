# Development Rules

## Framework

Use:

- OpenUI5 
- MVC Pattern 
- XML Views
- Component.js
- Manifest Routing
- OData V2 Model

## Architecture

Controllers must remain thin.

View-specific filter and sorter construction belongs in a model helper. 
Controllers may apply the resulting filters and sorters to view bindings but must not define their selection logic.

Controllers may contain:

- Event handling
- Navigation
- View state updates

Controllers must not contain:

- OData calls
- Business logic
- Data transformations
- Filtering logic
- Sorting logic

Flow:

Controller
-> Service layer
-> Live OData services or, only in explicitly selected demo mode, local fixture provider

## User Interface

General principles:

- Follow SAP Fiori design guidelines.
- Keep the UI clean and uncluttered.
- Prioritise readability over visual density.
- Prefer standard OpenUI5 controls over custom CSS.
- Use responsive layouts that work on desktop, tablet, and mobile.

Preferred controls:

- sap.m.Page
- sap.m.List
- sap.m.Panel
- sap.m.FeedListItem
- sap.m.ObjectListItem
- sap.m.Button
- sap.m.GenericTile
- sap.m.ProgressIndicator
- sap.m.RadioButtonGroup
- sap.m.CheckBox
- sap.m.MessageStrip
- sap.f.DynamicPage
- sap.f.GridContainer
- sap.f.Card

Avoid:

- Floating layouts
- Overlapping elements
- Custom widgets
- Excessive CSS

## Development Rules

Check existing elements:

- Analyse existing project structure.
- Reuse existing services.
- Check manifest.json.

Before generating code:

- Read OData metadata.
- Identify Entity Sets.
- Identify Keys.
- Identify Associations.
- Identify Navigation Properties.
- Identify Actions.
- Generate UI based on actual service structure.

Always derive implementation from $metadata.

## Code Quality

Generate production-ready code.
Reuse existing code.
Avoid duplication.
Follow Clean Code principles.
Always generate complete files.
Never generate snippets.

## Internationalization

All visible texts must use i18n.
Never hardcode user-facing text.

## Scope Control

Implement only functionality explicitly described in the authoritative document set and supported by the documented backend services, entities, properties, navigation properties, relationships, and rules, except for the explicitly documented demo-mode behavior below.

Do not expose actions solely because they exist in the backend metadata.

If required functionality is not available in metadata:
- report the missing backend capability.
- do not generate fake implementations.

Do not assume, invent, or generate:
- Features
- Business processes
- UI screens
- Workflows
- Entities
- Actions
- Properties
- Calculations
- Integrations
- Backend capabilities

When information is missing, report the gap instead of making assumptions.

### Demo Mode Exception

Demo mode is an explicitly selected, front-end-only option. It is not a backend capability and must not change the live OData contract.

- Live mode remains the default. Never fall back to demo data after a live backend failure.
- In demo mode, do not send requests to the Quiz or Usage OData services.
- Validate the demo fixture according to [DEMO_DATA.md](./DEMO_DATA.md).
- Demo-only behavior is permitted only when defined in `PRD.md` and `UI_SPEC.md`.
- Keep data selection, transformations, and local state changes in the service layer, not controllers.
- Clearly identify demo data in the UI. Do not imply that local changes were saved to the backend.
- Actions not supported by the demo fixture must be disabled and explained to the user.
