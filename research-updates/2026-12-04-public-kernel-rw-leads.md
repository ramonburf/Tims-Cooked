# Public kernel R/W leads and scope — 2026-12-04

Updated 2026-12-05 with the CVE-2026-112516/112517 IOSurface attribution check below.

## Scope

A read-only review of public project documentation, release notes, X posts, and Apple's iOS 26.7.2 and 27.2 security advisories. No device was contacted; no exploit or PoC was downloaded or run.

## Findings

- **Liter8** is publicly available and its maintainer documents kernel R/W on build `24A446`, but the claimed tested device is an iPhone 11 (`iPhone12,1`). The project's README says it is tethered, needs a Mac for every boot, and that its restore step erases the phone. It does not claim support for iPhone 13 Pro or iPhone 17 Pro. This is prior art, not a safe or supported test for this project.
  - Upstream README: https://raw.githubusercontent.com/Xplo8E/Liter8/main/README.md
  - Maintainer's iPhone 11 / `24A446` report: https://github.com/Xplo8E/Liter8/blob/main/docs/runs/IOS_27_24A446_TFP0.md
  - Release notes: https://github.com/Xplo8E/Liter8/releases/tag/v0.4.0

- **A separate public IOSurface write-up claims a target-matched UAF, but not kernel R/W.** `RussPalms/Tims-Cooked_dev` says its IOSurface notifier finding was statically mapped and empirically reproduced on iPhone 17 Pro / iOS 27.0.1 / `24A446`; it also lists iPhone 13 Pro on iOS 27.0 / `24A5390f`, a different build. The report's stated ceiling is a PAC-constrained controlled kernel read or panic, not read/write. Its README separately says a socket-buffer race was observed on hardware but conversion to controlled R/W had not started. These remain the authors' claims; they were not independently reproduced here.
  - IOSurface report: https://github.com/RussPalms/Tims-Cooked_dev/blob/main/analysis/iosurface-notify-uaf-CVE-2026-112477.md
  - Repository README/status: https://github.com/RussPalms/Tims-Cooked_dev/blob/main/README.md

- **The IOSurface reports conflict on whether the UAF was reproduced.** The current `ramonburf/Tims-Cooked` analysis, updated Nov. 19, says the latest run showed registration state persisting after surface release and public-ID reuse, but did not prove a stale-client dereference; it marks the runtime UAF and primitive unverified. Thus the other repository's “empirically reproduced” claim is not corroborated by this project's later assessment. No reproduction was performed for this review.
  - Current project analysis: https://github.com/ramonburf/Tims-Cooked/blob/main/analysis/iosurface-notify-uaf-CVE-2026-112477.md

- **CVE-2026-112514 is a real Apple Kernel UAF advisory, but its socket-buffer mapping is not established here.** Apple says the issue was fixed in iOS 27.2 and may cause system termination or kernel-memory corruption; the advisory does not disclose the underlying socket-buffer path. The current project note marks the CVE mapping and trigger unverified and says earlier peer-delivery observations were confounded by ordinary file-descriptor reuse. The exact-build kernelcache comparison reports the BSD socket core semantically unchanged and refutes the prior de-inlining explanation. This weighs against the socket-CVE mapping as documented but does not locate Apple's fix. See the [socket-mapping reassessment](2026-12-04-cve-112514-socket-mapping-reassessment.md). None establishes controlled kernel R/W.
  - Apple advisory: https://support.apple.com/en-us/149230
  - CVE record: https://cveawg.mitre.org/api/cve/CVE-2026-112514
  - Current project assessment: https://github.com/ramonburf/Tims-Cooked/blob/main/analysis/socket-uaf-CVE-2026-112514.md
  - Separate repository README: https://github.com/RussPalms/Tims-Cooked_dev/blob/main/README.md

- **The Apple CVE mapping for the public IOSurface UAF candidate remains unresolved.** Apple lists CVE-2026-112477 under IOSurface as a race and CVE-2026-112516 and CVE-2026-112517 under Kernel as UAFs in the iOS 26.7.2 and 27.2 advisories. A public status page labels its IOSurface register-after-teardown UAF only as “one of 112517/516/514,” without selecting a CVE. These component and release notes do not identify the local candidate or its exact-build patch site; see the [CVE-2026-112516 and CVE-2026-112517 mapping check](2026-12-05-cve-112517-iosurface-mapping.md).
  - Apple advisory: https://support.apple.com/en-us/149230
  - Earlier Apple advisory: https://support.apple.com/en-us/149227
  - CVE-2026-112516 record: https://cveawg.mitre.org/api/cve/CVE-2026-112516
  - CVE record: https://cveawg.mitre.org/api/cve/CVE-2026-112517
  - Public status: https://github.com/AzozzALFiras/iOS-Research/blob/main/STATUS.md

- **CVE-2026-112507 is an official kernel out-of-bounds-write fix, but its public subsystem mapping and reachability are unresolved.** Apple's advisory says an app may be able to write kernel memory and that improved bounds checking addresses the issue, but does not name the subsystem.[1] This project's IOHIDFamily diff note identifies four changed accessors but finds no static entry/caller and establishes no app reachability.[2] A separate project labels an IPC port-request-table OOB path as CVE-2026-112507 and reports that candidate dead under its own tests; its status names `iPhone17,2`, not this project's `iPhone18,1` target.[3] The public mappings conflict, and neither report establishes a controlled kernel write on the user's target.[2][3] The advisory's broad “write kernel memory” impact is not proof of arbitrary R/W.[1]
  - Apple advisory: https://support.apple.com/en-us/149230
  - IOHIDFamily diff/reachability note: https://github.com/ramonburf/Tims-Cooked/blob/main/research-updates/2026-11-21-iohid-oob-fix-sites.md
  - Separate project's self-reported status: https://github.com/AzozzALFiras/iOS-Research/blob/main/STATUS.md
  - Cited cross-check: [CVE-2026-112507 mapping](2026-12-04-cve-112507-mapping.md)

- **CVE-2026-112474 has an exact-target public claim, but the stated result is not arbitrary R/W.** A public repo says it tested `iPhone18,1` on build `24A446` and records an IPC-entry UAF/stale-entry write, explicitly with no arbitrary read/write and no standalone PoC. Treat this as the author's report, not independent reproduction; see the [target-match cross-check](2026-12-04-cve-112474-target-match.md).

- **CVE-2026-84495 is another Kernel UAF lead, not a verified R/W release.** Apple records kernel-memory-write impact; a public status page says the component and zone are unknown, requires a kernelcache diff, and leaves the lead unconfirmed. No target-specific PoC or controlled R/W was verified; see the [triage](2026-12-04-cve-84495-triage.md).

- **Other iOS 27 kernel R/W claims remain unverified as public releases in this review.** A Calif-linked X announcement was followed by a delay post; another researcher claimed stable R/W but explicitly said there was no PoC. No target-compatible release was found.
  - X announcement: https://x.com/pwnlambda/status/2117668187873448013
  - X delay post: https://x.com/pwnlambda/status/2121293499371008183
  - X claim with no PoC: https://x.com/kirby_swiftios/status/2116786194247790847

- A public iPhone 17 Pro research repository lists PoCs for selected issues, but its current README describes the AVEVideoEncoder PoC as a panic/denial-of-service result, not controlled kernel R/W or a jailbreak. Do not run its crash-triggering PoCs.
  - README: https://github.com/SKVLENT/iOS27-Research-Exploits/blob/main/README.md

- Apple's iOS 27.2 advisory lists CVE-2026-112477 under IOSurface: an app may cause system termination or corrupt kernel memory; Apple says a race condition was addressed with improved locking. The advisory does not identify the affected build range or establish that the issue is identical to this repository's candidate. It lists CVE-2026-112705 under AVEVideoEncoder as an out-of-bounds write addressed with bounds checking, with impact limited in the advisory to unexpected system termination.
  - Official advisory: https://support.apple.com/en-us/149230

## Assessment

No public controlled kernel R/W release with verified support for this project's iPhone 13 Pro or iPhone 17 Pro targets was found. The separate IOSurface write-up is directly relevant to the 17 Pro build but conflicts with this project's later assessment and explicitly stops short of R/W; the 13 Pro build it lists is `24A5390f`, not `24A446`. Apple confirms Kernel CVEs 112514 and 112507, but the socket mapping for 112514 and the public subsystem/reachability claims for 112507 remain unverified or conflicting. The public Liter8 report is device-specific and its documented restore workflow is destructive. No local finding, kernel R/W primitive, exploit, or jailbreak is claimed.

## Safety

Do not test or port Liter8 or the external crash PoCs. No device testing is authorized until the user explicitly says the MacBook is connected and ready for IPA testing on the iPhone 13 Pro, and the existing safety gates are met. Preserve device data.

## Sources

[1] https://support.apple.com/en-us/149230 — Apple security releases: iOS 27.2
[2] https://github.com/ramonburf/Tims-Cooked/blob/main/research-updates/2026-11-21-iohid-oob-fix-sites.md — IOHIDFamily fix sites and reachability assessment
[3] https://github.com/AzozzALFiras/iOS-Research/blob/main/STATUS.md — Azozz iOS research status
