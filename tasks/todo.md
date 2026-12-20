# Active Todo

## Patch Release 1.0.10 - 2026-12-20

- [x] Fetch `origin/main` and tags, confirm `1.0.9` is the latest package tag, and check the GitHub Releases history.
- [x] Review package dependencies, Apple’s Swift Charts updates, and GitHub’s hosted Xcode inventory.
- [x] Update the CI toolchain and changelog for `1.0.10`.
- [x] Run the warnings-as-errors build, Swift tests, and DocC locally.
- [x] Lint both workflows, exercise issue intake scripts with mock GitHub calls, and check relative documentation links.
- [ ] Verify the hosted build and Codex review, integrate into `main`, and publish the annotated tag and GitHub Release.
- [ ] Compare the remote tag and `main`, confirm the release, and clean up temporary files.

### Review

- `Package.swift` declares no external dependencies. Apple’s Swift Charts updates and Xcode 27.3 release notes identify no wrapper changes for this patch.
- Git tracks `1.0.9`, while GitHub last published a Release for `1.0.5`. The patch increment follows the package tags.
- Track delivery in the pull request because issue intake automatically assigns new issues and adds them to a project.
- GitHub’s hosted Xcode 27.3 alias resolves to build `27C47`, the same build Apple lists as the public release.
- GitHub retired Node.js 20 for Actions. Upgrade the issue intake action to v9 for Node.js 24 and verify its scripts without running the live routing workflow.
- Local Xcode 27.3 passed the warnings-as-errors build, all 78 tests, and DocC. DocC also compiles the legacy tests, which exercise deprecated APIs.
- Actionlint 1.7.12 validated both workflows. Mock GitHub calls covered issue events and manual collection. All 34 relative documentation paths checked resolved.
- Record hosted CI, Codex review, and delivery in the [release pull request](https://github.com/ImpostersLimited/SimpleChart/pulls?q=is%3Apr+head%3Acodex%2Fsimplechart-1.0.10).

## Routine Maintenance Release 1.0.9 - 2026-10-27

- [x] Confirm release tag, clean sibling main, and hosted stable Xcode availability
- [x] Update checkout, stable toolchain selection, unit-test execution, and test path triggers
- [x] Validate workflow syntax and run hosted stable build, tests, and DocC
- [x] Request Codex GitHub review and resolve actionable findings
- [x] Confirm main can fast-forward and annotated release tag 1.0.9 is unused
- [x] Record final verification, update issue #7, and remove temporary artifacts

### Review

- Scope: CI maintenance plus changelog and task evidence. Preserve all library APIs, Swift 5.7 tools minimum, and deployment targets.
- Use the hosted `xcode-27` image with explicit stable Xcode 27.1; local Xcode 27.2 RC is not a stable verification substitute.
- Verify on the feature PR before integrating main and tagging; never force-push or move an existing tag.
- Local verification passed: actionlint 1.7.12 (checksum-verified download; temporary config includes GitHub's documented `xcode-27` label), parsed workflow acceptance checks for both test triggers, stable toolchain, build, tests and DocC, plus `git diff --check`.
- PR: https://github.com/ImpostersLimited/SimpleChart/pull/8. Automated Codex review completed for `5b54012` with no findings.
- Hosted verification passed: https://github.com/ImpostersLimited/SimpleChart/actions/runs/40567680466. Stable Xcode 27.1 build 27A9275 / Swift 6.4 completed the warnings-as-errors library build, all 78 tests (zero failures), and DocC in a successful 5m53s job.
- Delivery: fast-forward the clean sibling main and publish annotated `1.0.9`; record final local/remote commit convergence in issue #7 after publication. No library source, public API, manifest, or deployment baseline changes are needed.

## Routine Maintenance Audit - 2026-10-27

- [x] Check current Apple Swift/Charts documentation and installed toolchain release channel
- [x] Review package compatibility, availability guards, and CI coverage
- [x] Run warnings-as-errors build with the initially selected toolchain (Xcode 27.2 RC)
- [x] Run full tests and DocC with stable Xcode (completed on hosted Xcode 27.1 for release 1.0.9)
- [x] Record necessary updates, optional modernization, and verification limits

### Review

- Tracking: https://github.com/ImpostersLimited/SimpleChart/issues/7. GitHub MCP required reauthentication; authenticated `gh` fallback created the issue without assignees or project placement.
- Official Swift 6.4 release notes and Apple's Swift updates describe availability shorthand, async defer, and noncopyable iteration/collections. No concrete benefit requiring these newer features was found for this synchronous chart wrapper; retain the Swift 5.7 tools minimum and current deployment targets.
- Apple's current Swift Charts updates feed still lists June 2024 vectorized/function plots and June 2025 3D charts. The package already covers these families and conditionally enables Xcode 27 ViewBuilder chart composition. No new chart family requiring a wrapper was identified.
- Current checkout and origin/main both remain at release commit `12508be`. `swift build -Xswiftc -warnings-as-errors` passed on the installed Swift 6.4.2 toolchain (69.87 seconds); no non-private `@State` declarations remain in Sources.
- Toolchain correction: `/Applications/Xcode.app` reports Xcode 27.2 build 27B48, which Apple's current documentation identifies as RC. Command Line Tools receipt is also 27.2. The latest stable Apple release found is Xcode 27.1; do not count the RC build as stable verification or run further prerelease tests under the stable-only policy.
- Recommended CI maintenance: `.github/workflows/docs.yml` still uses `actions/checkout@v4` (upstream latest v7.0.1), has no `swift test` step, and omits `Tests/**` from path triggers. Add stable-toolchain unit-test coverage and refresh checkout in a separate implementation change.
- Fresh stable tests and DocC, simulator/device rendering, and Swift 6 language-mode migration were not verified. No package source, manifest, workflow, or release refs were changed by this audit.

- [x] Read the linked Point-Free post and audit every SwiftUI state declaration
- [x] Replace immutable legacy view inputs with private stored values
- [x] Verify every remaining `@State` declaration is private
- [x] Run stable and Xcode 27 beta package verification
- [x] Record the result and close GitHub issue #6

- [x] Document `SCNativeChart` in the README and composed-chart tutorial
- [x] Re-run stable and Xcode 27 beta verification after the documentation update
- [x] Commit and push the feature branch, then fast-forward and push `main`

- [x] Inventory Swift Charts declarations introduced by the latest Xcode 27 beta SDK
- [x] Add package support for confirmed iOS 27 API gaps
- [x] Update public support documentation and focused tests
- [x] Run beta-toolchain focused/full verification and close GitHub issue #5

- [x] Audit Apple Swift Charts docs for iOS 27 / latest first-party API changes
- [x] Add missing vectorized first-party plot wrappers found in current Apple docs
- [x] Update package docs and changelog for the new plot coverage
- [x] Run focused and full package verification
- [x] Fix Swift 6.3 sendability warnings in function plot handoffs

- [x] Final checkup: verify git/worktree state and package metadata
- [x] Final checkup: run `swift build`
- [x] Final checkup: run full `swift test`
- [x] Final checkup: run DocC/docbuild verification where the local toolchain supports it
- [x] Final checkup: document the final evidence and any blockers

- [x] Fix the docbuild CI regression by matching the 3D test coverage to the source-side compiler guards
- [x] Re-run local docbuild verification, preferring Xcode 16.4 to match GitHub Actions when available
- [x] Re-run full package tests after the docbuild fix

- [x] Fix the review follow-ups for 3D wrapper compiler guards and gesture-configuration Codable compatibility
- [x] Add regression coverage for decoding older `SCChartGestureConfiguration` payloads
- [x] Re-run targeted interaction tests plus full package verification

- [x] Fix the scrollable wrapper review regressions so initializer-driven visible windows remain compatible for indexed and legacy time-series charts
- [x] Add focused regression tests covering the line-chart initial visible-domain contract and the legacy time-series scrollPosition window-length contract
- [x] Re-run targeted zoom/navigation tests plus full `swift test`

## Review Notes

- Reviewed Point-Free's SwiftUI `@State` macro guidance and audited all 26 package declarations.
- Replaced 23 immutable legacy view inputs with `private let`; the three genuine mutable `@State` properties were already private.
- Verified warnings-as-errors builds and all 78 tests on stable Xcode and Xcode 27 beta, then closed GitHub issue #6.

- Added matching conditional first-party mark examples to the README and composed-chart tutorial.
- Re-ran all 78 tests successfully on Xcode 26.6 and Xcode 27 beta 5, then rebuilt DocC successfully with Xcode 27 beta 5.

- Audited Apple Swift Charts with Xcode 27 beta 5 (27A5237l) and the iOS 27 SDK. The new surface is unified SwiftUI `ViewBuilder` composition plus iOS 27 `ChartContent` conformances for empty, conditional, and variadic tuple content; no new mark, plot, scale, or chart types were present.
- Added `SCNativeChart` as the direct first-party `ChartContent` entry point. Swift 6.4 uses `ViewBuilder`; older compilers retain `ChartContentBuilder` compatibility.
- Verified on 2026-08-20 with warnings-as-errors library builds, the focused conditional-content test, and full `swift test` on Xcode 26.6 and Xcode 27 beta 5. Both full runs passed 78 tests with 0 failures.
- Verified the Xcode 27 beta 5 DocC build and `git diff --check`.

- Audited Apple’s live Swift Charts updates JSON on 2026-06-17. The published notable updates are June 2024 vector/function plots and June 2025 `Chart3D` / `SurfacePlot`; no separate iOS 27 Swift Charts API entry was published in that feed at audit time.
- Cross-checked Apple docs and the installed Xcode 26.5 `Charts.swiftinterface`; the missing current first-party plot wrappers were vectorized `RulePlot` and `SectorPlot`.
- Added availability-gated `SCNativeRulePlotChart`, `SCNativeSectorPlotChart`, and `SCNativeDonutPlotChart` on the existing plot/sector helper models.
- Updated README, chart-selection docs, DocC wrapper chooser, and changelog so the new first-party plot coverage is discoverable.
- Verified on 2026-06-17 with `swift test --filter SCNativePlotAnd3DChartTests`: 6 tests passed, 0 failures.
- Verified on 2026-06-17 with full `swift test`: 77 tests passed, 0 failures.
- Verified on 2026-06-17 with `swift build`, `git diff --check`, and CI-shaped `xcodebuild docbuild`.
- Fixed on 2026-06-18: wrapped stored `@Sendable` function plot closures in fresh closure literals before passing them into Apple’s plot APIs, removing the Swift 6.3 conversion warnings without changing the public wrapper signatures.
- Verified on 2026-06-18 with `swift build -Xswiftc -warnings-as-errors`, `swift test --filter SCNativePlotAnd3DChartTests`, full `swift test`, and `git diff --check`.

- Final checkup on 2026-05-02 verified detached worktree `/Users/fung/.codex/worktrees/b143/SimpleChart` at `73fb1d18598640a70a8b4cea27bc9d9057f5232e`, which is also contained by local `main`.
- Verified toolchain: Swift 6.3.1 via Xcode 26.4.1.
- `swift build` passed.
- `swift test` passed: 76 XCTest cases, 0 failures. The only compiler warnings were expected deprecation warnings in `SCLegacyBridgeTests`, which intentionally exercises legacy compatibility APIs.
- `xcodebuild docbuild -scheme SimpleChart -destination 'platform=macOS' -derivedDataPath .build/DerivedData CODE_SIGNING_ALLOWED=NO` passed. Xcode emitted the usual multiple matching macOS destination warning before completing successfully.
- `git diff --check` passed.
- A source/test scan for `TODO`, `FIXME`, `fatalError(`, `try!`, and `as!` found no matches.

- Fixed the docbuild CI regression by moving the 3D test coverage behind the same `#if compiler(>=6.3)` gate as the source wrappers.
- Verified on 2026-04-15 with local `xcodebuild docbuild` and full package tests after the CI-specific fix.
- Fixed the 3D wrapper compiler-guard regression so every `SCComposedChart3D`-dependent wrapper stays behind the Swift 6.3+ gate.
- Added backward-compatible decoding for `SCChartGestureConfiguration` so older payloads infer `allowsZooming` from `allowsScrolling` when that key is absent.
- Added focused regression coverage for legacy gesture-configuration decoding.
- Verified on 2026-04-15 with `swift test --filter SCNativeInteractionAndTimeSeriesTests` and full `swift test`: 76 tests passed after the compatibility fixes.
- Restored the indexed wrapper's initial visible-window precedence so `scrollBehavior` / `visibleDomain` still control first render until viewport-driven navigation takes over.
- Restored the legacy time-series `scrollPosition` path so it preserves the configured window length instead of shrinking wide domains to the data bounds.
- Added focused regression coverage in `SCChartZoomNavigationTests` for both review comments.
- Verified on 2026-04-15 with `swift test --filter SCChartZoomNavigationTests` and full `swift test`: 75 tests passed.

- [x] Audit the remaining exposed public API surface for missing Xcode Quick Help coverage
- [x] Add `///` documentation for all remaining public types and public entry points in the package
- [x] Update changelog and review notes for the full API Quick Help pass
- [x] Re-run `swift build` to verify the documentation pass did not break the package

- [x] Audit the first-discovery public API for missing Xcode Quick Help summaries
- [x] Add focused `///` documentation to the core models, styles, composition entrypoints, and primary wrappers
- [x] Update changelog/review notes for the Quick Help documentation pass
- [x] Re-run `swift build` to verify the documentation pass did not break the package

- [x] Review the existing onboarding docs and identify the missing tutorial-oriented path
- [x] Add a sequenced tutorial set under `docs/tutorials/` with copy-paste examples
- [x] Link the tutorials from README, Getting Started, and the chart-selection guide
- [x] Update changelog and review notes for the tutorials pass
- [x] Verify the new docs entrypoints and tutorial links

- [x] Audit the current inspection, crosshair, and time-series helper surface to identify the next user-facing gap
- [x] Add a dedicated selectable time-series wrapper on top of the shared interaction helper layer
- [x] Add dedicated inspector and crosshair wrappers for line, bar, scatter, and time-series charts
- [x] Add visible-domain and scroll-behavior presets for analytics- and finance-style windows
- [x] Add focused tests for inspection wrappers, time-series selection, and visible-window helper presets
- [x] Re-run `swift build` and `swift test` for the inspection/time-series wrapper slice
- [x] Update README, changelog, and review notes for the inspection/time-series wrapper slice

- [x] Expand the helper kernel with first-class axis-mark policies, legend placement, foreground-style scale helpers, and richer plot-area styling
- [x] Route composed charts and the existing native wrappers through the new helper types where the behavior is shared
- [x] Add focused tests for axis/legend/foreground-scale/plot-style helper state and wrapper integration
- [x] Re-run `swift build` and `swift test` for the helper-kernel completeness slice
- [x] Update README, changelog, and review notes for the helper-kernel completeness slice

- [x] Audit the current package surface against the full first-party Swift Charts framework and write a support matrix
- [x] Define what `100% support` means for `SimpleChart` at the helper layer and the wrapper layer
- [x] Write a full-coverage design doc for all remaining first-party Swift Charts concepts
- [x] Write a phased implementation plan for the remaining unsupported or partially supported first-party surface
- [x] Start the first implementation phase after the design artifacts are approved locally
- [x] Audit the repo for stale task/docs artifacts versus the already-landed native chart surface
- [x] Update task/docs artifacts to reflect the already-landed axis/legend/plot-style and rule/rectangle/band slices
- [x] Add availability-gated vectorized plot helper models, wrappers, and composed-mark support for `LinePlot`, `AreaPlot`, `BarPlot`, `PointPlot`, and `RectanglePlot`
- [x] Add availability-gated function-plot wrappers and 3D chart helpers for `Chart3D` / `SurfacePlot`
- [x] Add focused tests for vectorized plots, function plots, and 3D helper state
- [x] Re-run `swift build` and `swift test` for the vectorized/3D slice
- [x] Update README, changelog, and review notes for the vectorized/3D slice
- [x] Explore package structure, chart APIs, platform targets, and current test coverage
- [x] Confirm whether the native Swift Charts work should be additive or replace existing APIs
- [x] Clarify first-pass wrapper scope and compatibility expectations
- [x] Propose implementation approaches with trade-offs and recommendation
- [x] Present the design and get approval
- [x] Write the design doc and add a short review section
- [x] Write the implementation plan from the approved design
- [x] Raise package minimum deployment targets to Swift Charts baselines
- [x] Add native shared chart models, styles, domain helpers, and wrapper views
- [x] Add legacy bridge adapters for config/data -> native models
- [x] Deprecate legacy manager helpers and legacy config/data/view initializers
- [x] Redirect legacy public chart views to native wrappers while preserving compatibility fallbacks
- [x] Expand tests for bridge behavior and legacy compatibility
- [x] Update README and sample usage to present the native API first
- [x] Run full package verification and add implementation review notes
- [x] Remove deprecated API usage from previews and sample code
- [x] Add stronger native-wrapper state coverage beyond construction smoke tests
- [x] Expand README with chart migration guidance and native replacement examples
- [x] Add release notes in `CHANGELOG.md`
- [x] Re-run `swift build` and `swift test` after the polish pass
- [x] Add native helper builders for primitive arrays, labeled values, ranges, and domain presets
- [x] Add native helper style and axis presets for common chart use cases
- [x] Add convenience initializers on native wrappers that auto-build points and domains
- [x] Add native multi-series line chart support and reference-line helpers
- [x] Update README and changelog for the helper-first API expansion
- [x] Verify with `swift build` and `swift test` after helper expansion
- [x] Explore current native surface and helper gaps for full Swift Charts-style expansion
- [x] Clarify whether the next API expansion should prefer wrappers, a DSL, or both
- [x] Clarify scope boundary for interactions, scrolling, and platform-conditional chart behaviors
- [x] Propose expansion approaches and recommend a package-wide API shape
- [x] Present the full-surface chart expansion design and get approval
- [x] Write the expansion design doc and implementation plan
- [x] User review of the written full-surface expansion spec before implementation
- [x] Land phase-1 foundation helpers and static wrapper families for the full-surface expansion
- [x] Add focused tests for the new phase-1 models, composed chart helpers, and wrapper state
- [x] Re-run `swift build` and `swift test` for the phase-1 full-surface slice
- [x] Update README, changelog, and review notes for the phase-1 full-surface slice
- [x] Add availability-gated interaction helpers and wrappers for chart selection and scrolling
- [x] Add time-series wrappers plus reusable axis/visible-domain formatting helpers
- [x] Add focused tests for interaction/time-series helper state and wrapper configuration
- [x] Re-run `swift build` and `swift test` for the interaction/time-series slice
- [x] Update README, changelog, and review notes for the interaction/time-series slice
- [x] Add public composition helper types for scales, overlays, and annotations
- [x] Expand `SCChartMark` and `SCComposedChart` to support bands, sector marks, and helper-driven annotations/overlays
- [x] Refactor threshold/goal composition to use the shared overlay/annotation layer where it improves reuse
- [x] Add focused tests for composition helpers, scale resolution, and overlay/band behavior
- [x] Re-run `swift build` and `swift test` for the composition-helper slice
- [x] Update README, changelog, and review notes for the composition-helper slice
- [x] Add public interaction helper models for selection, inspection overlays, scroll behavior, and gesture configuration
- [x] Refactor selectable and scrollable wrappers to use the shared interaction helper layer
- [x] Add viewport coordination helpers for clamping and zoom-style window updates
- [x] Add focused tests for interaction helpers, wrapper configuration, and viewport utilities
- [x] Re-run `swift build` and `swift test` for the interaction-helper slice
- [x] Update README, changelog, and review notes for the interaction-helper slice
- [x] Expand annotation helpers with clearer helper-style presets for value labels and badges
- [x] Add availability-gated selectable sector and donut wrappers using shared interaction helpers
- [x] Add focused tests for sector selection wrappers and expanded annotation helper presets
- [x] Re-run `swift build` and `swift test` for the sector-selection slice
- [x] Update README, changelog, and review notes for the sector-selection slice
- [x] Add helper-style hover inspection state and shared hover-callout rendering
- [x] Add availability-gated hoverable line, bar, and scatter wrappers using the shared interaction layer
- [x] Add focused tests for hover wrappers and hover helper models
- [x] Re-run `swift build` and `swift test` for the hover-inspection slice
- [x] Update README, changelog, and review notes for the hover-inspection slice
- [x] Design a first-use documentation path optimized for quick start onboarding
- [x] Add a dedicated quick start guide that gets a new user from install to first chart quickly
- [x] Restructure README so the quick start path is the primary entrypoint and deep API reference is secondary
- [x] Add a compact chart-selection guide for choosing the right wrapper
- [x] Verify the updated documentation flow and update review notes

- [x] Audit the current scrollable wrapper and interaction helper surface for the zoom/navigation extension points
- [x] Add failing tests for indexed and time-series zoom/navigation state, coordinator behavior, and wrapper configuration
- [x] Add a public navigation-state layer for zoomable indexed and time-series windows
- [x] Add a shared interaction coordinator that translates binding and gesture intent into clamped navigation updates
- [x] Extend the existing scrollable wrappers to adopt the new zoom/navigation API without regressing current scroll behavior
- [x] Update README, changelog, and review notes for the zoomable interactive wrapper slice
- [x] Re-run focused and full package verification for the zoom/navigation slice

- [x] Audit the current IDE-native documentation/tooling gap across DocC, Quick Help, and editor support
- [x] Add a `SimpleChart.docc` catalog with a landing page and focused articles for wrapper discovery and interactive charts
- [x] Polish high-value Quick Help on the interaction/navigation surface so symbol docs are more teachable in Xcode
- [x] Add a contributor-facing editor support note for Xcode and sourcekit-lsp usage
- [x] Add a GitHub Actions workflow that verifies the documentation build path
- [x] Re-run package verification, update review notes, and sync the tracking issue for the docs/tooling slice

## Notes

- Native Swift Charts is only available on iOS 16, macOS 13, tvOS 16, and watchOS 9, so the new wrapper must be additive and availability-gated.
- User wants the plan to cover all existing chart families, not just bar/line/range.
- User wants a cleaner new API layer, with the old config/data API bridged onto it and marked deprecated.
- User wants package minimum deployment targets raised to Swift Charts-supported OS versions rather than supporting fallback renderers on older platforms.
- User wants the native layer expanded toward an easier helper-style API, and wants to know where package coverage still stops short of full Swift Charts support.
- User wants the next expansion to use ready-made wrappers as the main API, while also exposing the composable helper layer used internally by those wrappers.
- User wants the package documentation optimized for a short quick start path rather than a broad cookbook-first structure.
- User now wants true `100% support` for every first-party Swift Charts surface, not just the easier/common subset.

## Review

- Started a new full-coverage design pass to define support for every first-party Swift Charts concept rather than only the current broad helper/wrapper subset.
- Recommended architecture selected: new native-first API plus deprecated compatibility bridge.
- Design spec written to `docs/plans/2026-04-09-native-swift-charts-wrapper-design.md`.
- Implementation plan written to `docs/plans/2026-04-09-native-swift-charts-wrapper-implementation-plan.md`.
- Native wrapper layer implemented for line, bar, histogram, quad-curve, and range charts.
- Legacy `SC*Config`, `SC*Data`, chart views, and `SCManager` are now deprecated and bridged onto the native layer.
- Added focused bridge coverage, including reversed range normalization behavior.
- Verified with `swift test` on 2026-04-09: 12 tests passed, 0 failures.
- Preview providers and `SCSample.SampleView` now demonstrate the native `SCNative*` API rather than deprecated legacy entry points.
- Added native wrapper-state assertions for line, bar, range, quad-curve, and histogram charts.
- README now includes a migration section with old-to-new type mappings and concrete replacement guidance.
- Added `CHANGELOG.md` describing the native-first release, platform target bump, and deprecation strategy.
- Verified on 2026-04-09 with `swift build` and `swift test`: package builds cleanly and 14 tests pass.
- Added helper-first native builders, domain presets, style/axes presets, convenience initializers, multi-series line support, and reference-line helpers.
- README now documents the helper-oriented native API and explicitly calls out the current boundary versus full Swift Charts feature parity.
- Verified on 2026-04-09 after helper expansion with `swift build` and `swift test`: package builds cleanly and 23 tests pass.
- Full-surface expansion design written to `docs/plans/2026-04-09-full-swift-chart-surface-design.md`.
- Full-surface expansion implementation plan written to `docs/plans/2026-04-09-full-swift-chart-surface-implementation-plan.md`.
- Started the first implementation slice of the full-surface expansion by adding the shared scatter/sector/grouped/stacked models plus the static wrapper families that sit on top of them.
- Added helper-style convenience initializers for grouped bars, stacked bars, scatter charts, threshold charts, goal charts, and sector/donut charts.
- Added `SCComposedChart` state coverage and focused tests for the expanded wrapper surface.
- Verified on 2026-04-09 after the first full-surface slice with `swift build` and `swift test`: package builds cleanly and 31 tests pass.
- Added time-series helpers and wrappers: `SCChartTimePoint`, `SCChartVisibleDomain`, `SCChartNumericValueFormat`, `SCChartDateValueFormat`, and `SCNativeTimeSeriesChart`.
- Added availability-gated interaction wrappers for selection and scrolling: `SCSelectableLineChart`, `SCSelectableBarChart`, `SCSelectableScatterChart`, `SCScrollableLineChart`, and `SCScrollableTimeSeriesChart`.
- Expanded shared chart support helpers with indexed/date axis formatting and viewport window helpers.
- Added focused interaction/time-series tests covering formatting, viewport helpers, selection wrapper state, and scrollable wrapper configuration.
- Verified on 2026-04-09 after the interaction/time-series slice with `swift build` and `swift test`: package builds cleanly and 37 tests pass.
- Added the public composition helper layer: `SCChartAnnotation`, `SCChartOverlay`, `SCChartScale`, and `SCChartComposition`.
- Expanded `SCComposedChart` with helper-driven overlays for shared reference lines, bands, point labels, and availability-gated sector marks.
- Refactored threshold and goal wrappers to reuse the shared overlay/annotation composition path.
- Added focused composition-helper tests covering scale resolution, overlay inference, and wrapper state.
- Verified on 2026-04-09 after the composition-helper slice with `swift build` and `swift test`: package builds cleanly and 42 tests pass.
- Added public interaction helper models: `SCChartSelectionState`, `SCChartInspectionOverlay`, `SCChartScrollBehavior`, `SCChartGestureConfiguration`, and `SCChartHoverState`.
- Refactored selectable and scrollable wrappers to store and use the shared interaction helper layer while preserving compatibility overloads.
- Added viewport coordination helpers for centered, clamped, and zoomed visible-window updates.
- Added focused interaction-helper tests covering helper state, wrapper configuration, and viewport utilities.
- Verified on 2026-04-09 after the interaction-helper slice with `swift build` and `swift test`: package builds cleanly and 44 tests pass.
- Expanded `SCChartAnnotation` with helper-style caption, badge, and formatted value-label presets backed by shared annotation rendering.
- Added availability-gated `SCSelectableSectorChart` and `SCSelectableDonutChart` wrappers for `SectorMark` angle-selection workflows.
- Added focused tests for selectable sector/donut wrapper state and annotation helper presets.
- Verified on 2026-04-09 after the sector-selection slice with `swift build` and `swift test`: package builds cleanly and 46 tests pass.
- Added shared hover inspection support via `SCChartHoverState(selection:)`, shared inspection callouts, and reusable hover capture overlays.
- Added availability-gated `SCHoverableLineChart`, `SCHoverableBarChart`, and `SCHoverableScatterChart` wrappers on the shared interaction layer.
- Added focused hover tests covering hover-state bridging and hoverable wrapper configuration.
- Verified on 2026-04-09 after the hover-inspection slice with `swift build` and `swift test`: package builds cleanly and 48 tests pass.
- Added availability-gated `SCSelectableTimeSeriesChart` on top of the shared interaction helper layer for date-series selection and inspection.
- Added dedicated `SCInspector*` and `SCCrosshair*` wrappers for line, bar, scatter, and time-series charts so common inspection patterns are directly discoverable as ready-made wrappers.
- Added analytics/finance convenience presets for `SCChartVisibleDomain` and `SCChartScrollBehavior`, plus time-window scroll helpers for minutes/hours/days.
- Added focused tests covering inspection-wrapper configuration, visible-window helper presets, and selectable time-series state.
- Verified on 2026-04-10 after the inspection/time-series wrapper slice with `swift build` and `swift test`: package builds cleanly and 68 tests pass.
- Added a dedicated quick-start entrypoint to `README.md` so new users can install the package and reach the first chart without reading the full reference surface.
- Added `docs/getting-started.md` for first-use onboarding and `docs/chart-selection-guide.md` for choosing the right wrapper by use case and data shape.
- Verified on 2026-04-09 after the documentation onboarding pass that the new docs files and README links resolve correctly.
- Added `docs/tutorials/README.md` plus six sequenced tutorials covering first chart setup, helper-first data construction, interactions, time-series, composed charts, and migration from the legacy API.
- Updated `README.md`, `docs/getting-started.md`, and `docs/chart-selection-guide.md` so the tutorials are a first-class onboarding path instead of a hidden docs subtree.
- Verified on 2026-04-10 after the tutorials pass that the new tutorial files exist and the new entrypoint links resolve consistently.
- Added focused state coverage for the availability-gated vectorized plot wrappers, function plot wrappers, normalized plot helper models, and 3D helper/wrapper surface in `SCNativePlotAnd3DChartTests.swift`.
- Expanded the public wrapper catalog and coverage notes in `README.md` so the vectorized plot and 3D surfaces are discoverable from the main docs entrypoint.
- Verified on 2026-04-10 after the vectorized/3D slice with `swift build` and `swift test`: package builds cleanly and 60 tests pass.
- Added first-class helper state for explicit axis-mark value sources, legend placement, foreground-style scales, and richer plot-area styling.
- Added `SCNativeGroupedAreaChart` and `SCNativeStackedAreaChart` on top of the shared line-series helper layer.
- Refactored composed charts and the shared hover/selection inspection path to use the richer crosshair and inspector helper presets.
- Verified on 2026-04-10 after the helper-kernel completeness slice with `swift test`: package builds cleanly and 65 tests pass.
- Added Xcode Quick Help summaries to the first-discovery public API surface, covering the core point/range/time/reference models, domain/style helpers, composed-chart entrypoints, and the main line/bar/inspection wrappers.
- Verified on 2026-04-11 after the Quick Help documentation pass with `swift build`: package builds cleanly.
- Expanded the Xcode Quick Help pass to cover the full exposed package API surface, including the remaining native wrappers/helpers, shared interaction and viewport properties, `SCChartDomain` overloads, and the deprecated legacy compatibility layer.
- The symbol-level audit for public types, initializers, helper functions, and exposed computed properties now returns zero undocumented symbols across `Sources/SimpleChart` when preview-only declarations are excluded.
- Verified on 2026-04-11 after the full-package Quick Help pass with `swift build` and `swift test`: package builds cleanly and 68 tests pass.
- Added `SCChartTimeViewport`, `SCChartZoomBehavior`, and `SCChartNavigationCoordinator` so indexed and date-based windows share a stable zoom/navigation model.
- Extended `SCScrollableLineChart` and `SCScrollableTimeSeriesChart` with zoom-aware coordination while preserving the pre-existing public `visibleDomain` wrapper state contract.
- Added focused zoom/navigation coverage in `SCChartZoomNavigationTests.swift` and updated the docs/tutorial surface to show viewport-driven zoom usage instead of raw Swift Charts fallback patterns.
- Verified on 2026-04-15 for the zoomable interactive wrapper slice with `swift test --filter SCChartZoomNavigationTests`, `swift test --filter SCNativeInteractionAndTimeSeriesTests`, and full `swift test`: package builds cleanly and 73 tests pass.
- Added a first-party `SimpleChart.docc` catalog with landing and tutorial-style articles for getting started, wrapper selection, interactive charts, and legacy migration.
- Added `docs/editor-support.md` so contributors have one place to look for Xcode Quick Help, local DocC rendering, and `sourcekit-lsp` expectations.
- Added richer Quick Help coverage for the zoom/navigation surface, including `SCChartTimeViewport`, `SCChartScrollBehavior`, `SCChartZoomBehavior`, `SCChartGestureConfiguration`, and the scrollable interactive wrappers.
- Added a GitHub Actions `Documentation` workflow that runs `xcodebuild docbuild` against the SwiftPM scheme on macOS.
- Verified on 2026-04-15 for the docs/tooling slice with `swift build`, `swift test`, and `xcodebuild docbuild -scheme SimpleChart -destination 'platform=macOS' -derivedDataPath .build/DerivedData CODE_SIGNING_ALLOWED=NO`: package builds cleanly, all 73 tests pass, and the DocC build succeeds.
