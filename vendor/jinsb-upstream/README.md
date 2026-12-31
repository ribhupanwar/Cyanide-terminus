# Jinsb upstream integration (source import plan)

Upstream: https://github.com/34306/jinsb
Upstream commit (verified): `5238458f5c3dd2e5e8352040de577e16588d4cf4` (2026-12-31)
Original Git tree: `5238458f5c3dd2e5e8352040de577e16588d4cf4`
Upstream source: GPL-3.0 for Terminus and Atria, AGPL-3.0 for Cylinder, additional third-party licences. Preserve copyright and all licence texts upon redistribution.

**Integration status:** isolated source manifest only. Do not treat an upstream link as copied source. Do not integrate production injection code without arm64e builds and device validation.

Source layout: `jinsb/`, `tweak_sources/`, `source/`, `source_template/`, `tools/`, `jinsb.xcodeproj/`, `docs/`.

Upstream claims iOS 27.0 through 27.2.1. Tested release 2.1.1 specifically reported Duo 27.1. For iPhone 18 Pro Max iPhone19,7 on 24A8428 device validation is **not established**. Dock5 implementation explicitly targets Duo-specific floating dock. Cyanide already has SBCustomizer: deduplicate before adaptation.

Next engineering gates: import licensed source files as isolated vendor snapshot; audit license/implementation duplicates; implement build exclusion by default; verify a valid arm64e toolchain and CI; hardware validation prior to enabling any tweak.

No OS updates or persistent tweaks.

## Import state (2026-12-31)

Pinned upstream files imported in this research branch: `build.sh`, `tweak_sources/Dock5/{Tweak.xm,Dock5.plist,Makefile}` and `tweak_sources/Atria/LICENSE`. These are **source references only**, deliberately not linked into the Cyanide build or enabled at runtime. The complete upstream repository has **not** been copied. Refer to upstream commit for other files.
