## 1. Implementation

- [x] 1.1 Centralize list-mode key routing in MainContainer.
- [x] 1.2 Resolve activity-specific mapping before the declared fallback for each press type.
- [x] 1.3 Route fallback long presses through ButtonNavigation's existing long-press hook.
- [x] 1.4 Remove competing activity DPAD page-navigation overrides.
- [x] 1.5 Make HOME long press switch modes only when the activity retains hardkey focus.
- [x] 1.6 Keep the tile highlight and activity-bar handlers synchronized with UI-navigation mode.
- [x] 1.7 Update branch documentation and CHANGELOG.md.

## 2. Validation

- [ ] 2.1 Build the Remote Two target with the project's Docker toolchain.
- [ ] 2.2 Verify activity-specific short and long mappings while the activity screen is open.
- [ ] 2.3 Verify fallback short and long mappings after closing the activity screen.
- [ ] 2.4 Verify HOME long press toggles both modes and unmapped keys do not leak into navigation.
- [ ] 2.5 Verify native tile/group/page navigation and tile highlight in UI-navigation mode.
- [ ] 2.6 Verify `#FOCUS_HARDKEYS=0` prevents retained activity control.
