# Jinsb 2.1.1 integration audit — iPhone 18 Pro Max

Date: 2026-12-31. Source: [34306/jinsb](https://github.com/34306/jinsb). Scope: research only. No code injection, OS updates, merges, or device modifications authorized.

## Verified upstream
- `jinsb` README claims iOS 27.0–27.2.1, plus 27.0 beta 3 through 27.2 betas. It says LiveContainer alters the binary to arm64 and is unsupported; an arm64e-preserving direct signing method is needed.
- Latest verified release: [2.1.1](https://github.com/34306/jinsb/releases/tag/2.1.1), published 2026-12-31 10:31:55Z. This release fixes ClipLog interactions on iPhone Duo iOS 27.1, not validated for iPhone 18 Pro Max.
- Build command: `TEAM=<team> BID=<bundle> ./build.sh`, using `xcodebuild` with `ARCHS=arm64e`.
- Available features: NetHUD, 2nd, MilkyWay, Atria, Dock5, DuoMirror, Cylinder, RealActionButton, ClipLog, Themes; source entries ClearDock, LabelFade, NoPageDots.
- **Dock5 is explicitly Duo-only.** The [source](https://github.com/34306/jinsb/blob/main/tweak_sources/Dock5/Tweak.xm) changes `SBFloatingDockIconListView` / `SBFloatingDockPlatterView` grid capacities and model `_gridSize`; these are floating dock types not verified for regular iPhone dock. No tested compatible iPhone19,7 adapter established.
- Source licensing: Terminus GPL-3.0; Cylinder AGPL-3.0; additional third-party licenses. Review attribution and distribution obligations before copying source.

## Existing Cyanide overlap
- Current `README.md` already advertises SBCustomizer (dock/grid/layout) and Home Layout Extras (dock padding and icon scaling); do not duplicate.
- Cylinder and themes are already present in Cyanide release notes. Do code-level diff before any port.
- `SUPPORT-MATRIX.md` lists **iPhone19,7 / iOS 27.0 build 24A437**, **not tested**. The owner's exact build **24A8428** is not established as equivalent. Explicitly do **not** reuse offsets without kernel and device checks.
- Cyanide beta docs warn live tweaks may crash/restart and that some settings persist.

## Work packages
1. Feature-by-feature comparison of jinsb and Cyanide, including license provenance and exact implementation overlap.
2. Read-only runtime discovery on iPhone19,7 (24A8428): ordinary SpringBoard dock class, current capacity, grid/layout API contracts and compatibility with existing SBCustomizer; use authorized device diagnostics only.
3. Develop independent, opt-in five-icon dock adapter **only if** evidence supports it; feature OFF by default, exact-build gate, rollback strategy and no persistent unintended writes.
4. Static tests, integration CI and arm64e signing validation; hardware testing requires user approval, backup and rollback.
5. Provide report, evidence ledger, CI logs and implementation SHA. Submit draft PR only after functional validation; do not merge automatically.

## Acceptance gates
- No made-up build compatibility.
- No blind floating-dock patch to regular SpringBoard dock.
- No silent OTA edits, OS upgrades, user-data changes or unrelated STRAP changes.
- No unlicensed code copying.
- Failure must be reported as blocked rather than marked passed.

## Status
**Research assigned / not implemented.** Repository branch contains only this audit note. No IPA produced, no on-device success claimed.
