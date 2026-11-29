# ADR Review Manifest

## ADR Review Completed

- Date: 2026-11-29
- Reviewer: OpenAI coding assistant
- Change: activity-hardkey-routing

## In-Force ADR Context Reviewed

- `docs/adr/0005-core-api-over-websocket-ui-holds-no-business-logic.md`: the UI reads the existing
  activity directives and mappings and sends their configured commands; no business logic is added
  to the core.
- `docs/adr/0007-one-input-idiom-per-screen.md`: the activity list continues to use
  ButtonNavigation; the change does not add a competing focus-chain navigation path.
- `docs/adr/0008-remote-two-and-remote-3-with-feature-parity.md`: both remotes use the same QML
  routing, with no hardware-specific branch.
- `docs/adr/0009-unit-tests-for-new-logic-and-bug-fixes.md`: no C++ logic is added. QML/device
  verification is listed as outstanding in tasks.

Reviewed and not affected: 0001 (workflow), 0002 (Qt 5.15), 0003 (static build), 0004 (third-party
code), 0006 (translations), 0010 (icon font).

## Repository-Level ADRs Created

- None. The change uses the existing ButtonNavigation ownership and long-press contracts; it does
  not establish a new cross-project architecture decision.
