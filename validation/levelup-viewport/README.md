# Level Up viewport fitting

Baseline: `4246357006c3a96fac91a2d84910fcb86549502c` (latest successful iOS build on 16 November 2026).

The auto-sized Level Up VBox can exceed the GUI logical height. Ordinary WindowBase centering then places both ends outside the viewport. UIKit menu fingers already map to the full MyGUI logical viewport, so clamping only the drawing or shrinking global GUI scale would be insufficient or affect unrelated UI.

The opt-in FittingLayer fits its dialog inside a normalized UIKit safe rectangle, shrinks only when needed, and uses the same affine transform for rendering and MyGUI picking. The Level Up footer remains part of the fitted dialog. The ordinary Windows layer, HUD, renderer and gameplay gesture processing are unchanged. Native-size layouts are retained when they fit. Active fitted windows re-evaluate after resize and late UIKit safe-area publication.

`test_viewportfit.cpp` checks content bounds, all eight attribute target round trips, footer reachability, safe bounds, increased GUI scale, narrow screens, tablet and orientation. These are geometry checks, not iPhone UI qualification. Windows actual-dialog testing and iPhone evidence are recorded separately in the final evidence.

The dedicated public-fork GitHub workflow requires `RUNNER_ENVIRONMENT=github-hosted`; it cannot consume a self-hosted Unreal slot. It builds an unsigned arm64 IPA and records source, SDK, Xcode, Mach-O identity and SHA256. The IPA requires a suitable signing/container installation method; no device success is implied by compilation.
