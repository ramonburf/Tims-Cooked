# Public kernel R/W leads and scope — 2026-12-04

## Scope

A read-only review of public project documentation, release notes, X posts, and Apple's iOS 27.2 security advisory. No device was contacted; no exploit or PoC was downloaded or run.

## Findings

- **Liter8** is publicly available and its maintainer documents kernel R/W on build `24A446`, but the claimed tested device is an iPhone 11 (`iPhone12,1`). The project's README says it is tethered, needs a Mac for every boot, and that its restore step erases the phone. It does not claim support for iPhone 13 Pro or iPhone 17 Pro. This is prior art, not a safe or supported test for this project.
  - Upstream README: https://raw.githubusercontent.com/Xplo8E/Liter8/main/README.md
  - Maintainer's iPhone 11 / `24A446` report: https://github.com/Xplo8E/Liter8/blob/main/docs/runs/IOS_27_24A446_TFP0.md
  - Release notes: https://github.com/Xplo8E/Liter8/releases/tag/v0.4.0

- **Other iOS 27 kernel R/W claims remain unverified as public releases in this review.** A Calif-linked X announcement was followed by a delay post; another researcher claimed stable R/W but explicitly said there was no PoC. No target-compatible release was found.
  - X announcement: https://x.com/pwnlambda/status/2117668187873448013
  - X delay post: https://x.com/pwnlambda/status/2121293499371008183
  - X claim with no PoC: https://x.com/kirby_swiftios/status/2116786194247790847

- A public iPhone 17 Pro research repository lists PoCs for selected issues, but its current README describes the AVEVideoEncoder PoC as a panic/denial-of-service result, not controlled kernel R/W or a jailbreak. Do not run its crash-triggering PoCs.
  - README: https://github.com/SKVLENT/iOS27-Research-Exploits/blob/main/README.md

- Apple's iOS 27.2 advisory lists CVE-2026-112477 under IOSurface: an app may cause system termination or corrupt kernel memory; Apple says a race condition was addressed with improved locking. The advisory does not identify the affected build range or establish that the issue is identical to this repository's candidate. It lists CVE-2026-112705 under AVEVideoEncoder as an out-of-bounds write addressed with bounds checking, with impact limited in the advisory to unexpected system termination.
  - Official advisory: https://support.apple.com/en-us/149230

## Assessment

No public kernel R/W release with verified support for this project's iPhone 13 Pro or iPhone 17 Pro targets was found. The public Liter8 report is device-specific and its documented restore workflow is destructive. The Apple advisory is prior art only; a shared component, CVE, or race label does not establish identity with a local candidate. No local finding, kernel R/W primitive, exploit, or jailbreak is claimed.

## Safety

Do not test or port Liter8 or the external crash PoCs. No device testing is authorized until the user explicitly says the MacBook is connected and ready for IPA testing on the iPhone 13 Pro, and the existing safety gates are met. Preserve device data.
