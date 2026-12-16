# Enterprise costs and breakage of a custom AOSP ("AI-open") Android fork for managed frontline fleets (as of 2026-12-16)

Scope: what it costs and what breaks if you ship and maintain an AOSP-based fork (company AI agent as the privileged system assistant) on rugged handhelds, scanners and kiosks, compared with a privileged agent app on certified GMS Android. Technical agent capabilities are covered by other researchers. Source legend: **[fetched]** means I read the page itself on 2026-12-16. **[search summary]** means I only saw a search-engine summary or snippet, so check it before quoting. "Severity" ratings are my own assessment for enterprise fleets, not sourced facts.

## 1. App and service compatibility on uncertified / non-GMS builds (Play Integrity, Play services, managed Google Play, MDM/EMM, Microsoft 365 Conditional Access)

### Takeaway
A non-GMS fork gets no useful Play Integrity verdict, cannot use Android Enterprise or managed Google Play, and drops out of Intune's normal Android Enterprise compliance path. It can still be managed. Intune has an "Android (AOSP)" mode that supports Conditional Access through "require compliant device". Workspace ONE, Esper and others also have AOSP or closed-network modes. But Intune's AOSP mode only covers a short, Microsoft-validated, OEM-by-OEM device list, has weaker compliance signals and few remote actions, and Microsoft documents no route for a new OS vendor to join it. For dedicated frontline devices running mostly line-of-business apps, this is workable. Where security teams require Play Integrity or attestation-based compliance, or where third-party apps check integrity, it is a deal-breaker.

### Cited Findings
**Play Integrity verdicts (Google, developer.android.com)** [fetched]
- `MEETS_DEVICE_INTEGRITY` (the default label) means "a genuine and certified Android device". On Android 13+ it needs hardware-backed proof that the bootloader is locked and that the loaded OS is a certified device-manufacturer image. Google's troubleshooting advice is to reinstall the factory ROM and lock the bootloader. — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)
- `MEETS_BASIC_INTEGRITY` is an opt-in label. The device "may not be certified", and the bootloader can be locked or unlocked. On Android 13+ it "requires only that the attestation root of trust is provided by Google". — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)
- `MEETS_STRONG_INTEGRITY` is opt-in and requires `MEETS_DEVICE_INTEGRITY` plus, on Android 13+, "security updates in the last year for all partitions", including both an OS partition patch and a vendor partition patch. — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)
- On Android 13+, the optional basic and strong labels are returned only if the calling app is licensed, meaning installed or updated by Google Play. The account licensing verdict is `UNEVALUATED` if the user isn't signed in to Play or "the device is not trustworthy enough". — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)
- The app-access-risk and Play Protect verdicts also depend on Play: they need a Play licence, a current Play Store, and a phone, tablet or foldable form factor. — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)

**Intune on GMS Android Enterprise, the baseline a fork loses** [fetched, page updated 2026-07-01]
- Intune Android Enterprise compliance has a "Play Integrity Verdict" setting (basic, or basic plus device integrity) and an optional "Check strong integrity" setting. "Not all devices support this type of check. Intune marks such devices as noncompliant." — [Intune Android Enterprise compliance settings](https://learn.microsoft.com/en-us/intune/intune-service/protect/compliance-policy-create-android-for-work)
- "Devices operating in regions or countries where Google Mobile Services isn't available will fail Google Play Protect compliance policy setting evaluations." Android Management API enrollment requires Google Play Services. — [same page](https://learn.microsoft.com/en-us/intune/intune-service/protect/compliance-policy-create-android-for-work)
- Frontline caveat even on GMS: users on Android Enterprise *dedicated* devices that aren't enrolled with Microsoft Entra shared device mode "can't sign in to resources protected by Conditional Access policies, even if the device is compliant". — [same page](https://learn.microsoft.com/en-us/intune/intune-service/protect/compliance-policy-create-android-for-work)

**Intune "Android (AOSP)" management, the path for non-GMS devices** [fetched]
- The mode is for corporate-owned devices that are "Not integrated with Google Mobile Services", single-user and work-only. Enrollment is by QR code and auto-installs the Intune app, Company Portal and Microsoft Authenticator. The only remote actions are Wipe and Delete. Some password types can't be enforced, compliance reporting isn't available, and the mode "isn't supported with Intune operated by 21Vianet" (Intune's China cloud). Page updated 2026-11-11. — [Intune AOSP user-associated setup](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/android-aosp-corporate-owned-user-associated-enroll)
- AOSP compliance settings are limited to: rooted-device block, minimum and maximum OS, minimum security patch level, password (only numeric types work), and encryption. There is no Play Integrity or attestation setting, and "Compliance reports are currently not available for Android (AOSP) devices". Updated 2026-07-01. — [Intune AOSP compliance settings](https://learn.microsoft.com/en-us/intune/intune-service/protect/compliance-policy-create-android-aosp)
- Supported AOSP devices are a fixed list of OEM, model and minimum firmware: DigiLens ARGO, HMD Terra M (phone), HTC Vive headsets, Lenovo ThinkReality VRX, Meta Quest 2/3/3s/Pro, PICO, RealWear HMT-1/Navigator 500, Vuzix, and Zebra WS50 (wearable scanner). There are no general rugged handhelds besides the WS50. Updated 2026-07-01. — [Intune AOSP supported devices](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/android-os-project-supported-devices)
- Microsoft's own Teams Android devices (Rooms, phones, panels) are enrolled with "AOSP Device Management". On them, Conditional Access supports "Require device to be marked as compliant", "Require multifactor authentication", device filters and more, and compliance supports rooted, OS-version, patch-level and encryption checks. Updated 2026-10-20. — [Teams supported CA and compliance policies](https://learn.microsoft.com/en-us/microsoftteams/rooms/supported-ca-and-compliance-policies)

**Older Microsoft guidance for regions without GMS** [fetched; posted 2020-09-02, last updated 2023-12-19, so older]
- Features unavailable without GMS include Google Play Protect, SafetyNet attestation, "Require threat scan on apps", Play Store app deployment and some Mobile Threat Defense vendors. Push notifications are unavailable, so Intune waits for the next check-in ("generally about every 8 hours") and remote wipe is delayed. The recommended approaches were device administrator for corporate devices and app protection policies for BYOD in regions such as China, with Company Portal distributed from alternative stores. — [Intune Customer Success: managing Android where GMS isn't available](https://techcommunity.microsoft.com/t5/intune-customer-success/intune-customer-success-managing-android-devices-where-google/ba-p/1628793)

**Other EMMs**
- Omnissa Workspace ONE "AOSP/Closed Network" enrollment is for devices without GMS and creates no Google account. Public app management through managed Google Play is "not available", and AOSP is supported in Work Managed mode only. The Hub agent can be downloaded from an internal URL. [search summary of docs versions V2302–VSaaS] — [Omnissa Android docs](https://docs.omnissa.com/android-device-management-VSaaS/AWT-AFWINTRODUCTION); [Omnissa closed network QR](https://docs.omnissa.com/closednetworkandroid-VSaaS/closednetworkQR); [Workspace ONE tutorial](https://techzone.omnissa.com/managing-android-devices-workspace-one-operational-tutorial)
- Ivanti also documents "closed network / AOSP" device management. [search result title only] — [Ivanti help](https://help.ivanti.com/mi/help/en_us/CORE/12.x/dmga/DMGfiles/AOSP_Managing_closednetwork_devs.htm)
- Esper (vendor blog with a 2026-10-04 byline) says many mainstream apps depend on SafetyNet, FCM or Crashlytics. It lists managed Play Store and Android Enterprise support as GMS advantages, and says non-GMS suits kiosks, single-purpose devices, signage and closed networks. [fetched] — [Esper: GMS vs non-GMS](https://www.esper.io/blog/gms-vs-non-gms-for-android)
- Honeywell and SOTI announced a partnership in Dec 2023 covering "one million industrial mobile devices". [search result title only] — [Honeywell press](https://www.honeywell.com/us/en/press/2023/12/honeywell-and-soti-partnership-brings-security-remote-management-to-one-million-industrial-mobile-devices)

**Google developer verification (new in 2026, affects the "certified Android + agent app" path)** [search summary]
- Enforcement begins 2026-09-30 in Brazil, Indonesia, Singapore and Thailand, and goes global "for all apps on certified Android devices in 2027". Private apps sent to managed Android Enterprise devices are described as "currently exempt". Private apps on unmanaged certified devices must be registered to a verified developer. — [Google: Understanding Android developer verification](https://support.google.com/android-developer-console/answer/16561738); [Google: developer verification for private apps](https://support.google.com/work/android/answer/17266330); [Android Developers Blog, 2026-03](https://android-developers.googleblog.com/2026/03/android-developer-verification.html)
- A third-party Android Enterprise FAQ calls the EMM/DPC exemption indefinite, while Google's wording says "currently". These conflict. — [Bayton FAQ](https://bayton.org/android/android-enterprise-faq/google-play-developer-verification-enterprise/)

### Inferences
- **Play Integrity on a fork (severity: high for mixed-use or BYOD-like fleets, medium for dedicated LOB-only fleets).** An uncertified fork can't earn `MEETS_DEVICE_INTEGRITY`, which needs a certified manufacturer image. Without a GMS licence it also can't ship Play Store or Play services, so in practice it gets no verdict at all. Any app or policy that gates on device integrity will fail. That includes Intune AE compliance, any third-party app using Play Integrity, and anything needing a Play-licensed app.
- **Intune is the main M365 blocker (severity: high).** M365 Conditional Access can work on a fork only if Intune's AOSP mode manages it, and Intune's list is OEM- and firmware-specific. So a fork vendor would likely need Microsoft to validate each device and firmware combination. The Teams-device precedent shows Microsoft does this for partners, but I found no public process. The alternatives are weaker: device administrator mode (legacy), or a non-Microsoft MDM that reports compliance to Entra (not verified).
- **Compliance signal quality (severity: medium).** Even when it is supported, AOSP compliance relies on self-reported checks (root detection, patch level, OS version) rather than hardware-backed Google attestation. Security reviewers at large customers may treat that as a downgrade.
- **App distribution (severity: medium).** With no managed Google Play, every public app (Microsoft apps, scanning SDK apps, partner apps) must be sideloaded or hosted by the MDM or the fork's own store and updated without Play. The Microsoft and Zebra docs both describe manual update paths.
- **Push and real-time control (severity: medium).** Without FCM, MDM commands fall back to polling unless the fork or MDM ships its own push channel. Microsoft cited about 8-hour check-ins (2023 guidance).
- **The other path's tailwind.** Google's developer verification for certified devices is a new friction point for the "agent app on certified Android" path. For managed devices it is currently waived, so for enterprise fleets it is a monitoring item, not a blocker.

### Gaps
- I did not verify which named enterprise apps enforce Play Integrity: Microsoft Authenticator/MAM conditional launch, Google Workspace, payment SDKs (e.g., Tap to Pay), banking, or major field-service and WMS apps. Treat this as unknown, not low.
- I did not fetch Google's Play Integrity overview page confirming the API needs Play Store and Play services. The "no verdict at all without GMS" point is an inference from the verdict page's licensing notes.
- I found no Microsoft document on how an OEM or OS vendor gets added to the Intune AOSP supported list, or how long that takes.
- I did not fetch SOTI MobiControl or Esper's AOSP management docs. I did not check whether non-Microsoft MDMs can feed compliance into Entra Conditional Access for AOSP devices.

## 2. GMS licensing requirements, assistant restrictions, and regional changes

### Takeaway
GMS requires signing the Android Compatibility Commitment, passing CDD/CTS/GTS through a months-long process, and paying per-device fees under MADA (EMADA in Europe/UK). Fee amounts are not public. Rugged devices marketed as Android Enterprise Recommended also commit to 90-day patches for 5 years. Public evidence shows Gemini and Assistant promotion is paid for through optional revenue-share and Gemini agreements rather than mandated by the licence. Since Sept/Dec 2025, the US remedies judgment bars Google from making any app licence conditional on preloading Gemini or Assistant, or from stopping partners distributing rival GenAI products. So a non-Google default assistant on certified Android looks contractually more feasible than in the past. A GMS licence can't cover an incompatible fork: compatibility is the precondition.

### Cited Findings
- To use the Android brand, OEMs must agree to the Android Compatibility Commitment (ACC) "under which OEMs agree to maintain compatibility with a baseline version of Android as set out in the CDD". To license Google apps in the UK an OEM must sign the EMADA, and "to enter into the EMADA, an OEM must have first agreed to the ACC". — [UK CMA, Appendix C: Google's agreements with OEMs (2025 SMS decision annex)](https://assets.publishing.service.gov.uk/media/68f8b869ec6267c615ed8f7a/Annex_C_-_Google_OEMs_agreements.pdf) [fetched via PDF text]
- Under the EMADA, OEMs must preinstall and place on the home screen the Play icon and a "Google" folder with Gmail, Maps and YouTube. They pay a per-device licence fee that "varies depending on device type, certain device characteristics and activation location". Google Play Services are "included on all Google supported Android devices". — [CMA Appendix C](https://assets.publishing.service.gov.uk/media/68f8b869ec6267c615ed8f7a/Annex_C_-_Google_OEMs_agreements.pdf)
- After the European Commission's 2018 Android decision, Google Search and Chrome are licensed separately with "no placement or default requirements" and "no fees". Separate Placement Agreements pay per-device "activation payments" for placing the Search widget and the Search/Chrome apps. — [CMA Appendix C](https://assets.publishing.service.gov.uk/media/68f8b869ec6267c615ed8f7a/Annex_C_-_Google_OEMs_agreements.pdf)
- Revenue-share agreements typically carry promotional requirements covering apps including "Google Assistant" and have "default" clauses, such as Chrome as default browser to qualify for higher tiers. OEMs "may also license the Gemini Assistant through the EMADA", and Samsung's Gemini agreement gives Samsung financial benefits for promoting Gemini, which it may do "on a device-by-device basis". — [CMA Appendix C](https://assets.publishing.service.gov.uk/media/68f8b869ec6267c615ed8f7a/Annex_C_-_Google_OEMs_agreements.pdf)
- MADA covers most of the world and EMADA covers Europe. Certification requires CDD compliance plus CTS, CTS Verifier, CAT and GTS, run through Google-authorised third-party labs. [secondary, vendor explainer, search summary] — [eInfochips](https://www.einfochips.com/blog/how-to-obtain-googles-gms-license-for-android-devices); [Wikipedia: GMS](https://en.wikipedia.org/wiki/Google_Mobile_Services)
- Esper says certification "typically takes months", the device must run the current or next-most-current Android release, firmware changes require recertification, and "shipping non-certified devices with GMS components is not allowed". It gives no cost figures. [fetched; vendor] — [Esper: GMS vs non-GMS](https://www.esper.io/blog/gms-vs-non-gms-for-android)
- Google has not disclosed EEA app licence fees (2018 reporting). [search summary] — [ITPro](https://www.itpro.com/mobile/32140/google-will-charge-phone-makers-to-access-its-apps-on-android-within-eu)
- **Android Enterprise Recommended (AER)** [fetched; page shows only ©2026]
  - Rugged requirements: security updates every "90 days for 5 years from the initial ship date". OEMs must publish 90-day update info, linked to Google bulletins, with a guaranteed end date. OS upgrades are "current and 1 letter upgrade, upgrades within 18 months of board support package (BSP) drop" or "current and 1 major upgrade". Devices need IP54, a MIL-STD-810G or IEC drop test, encryption by default, Play Store preinstalled, and no low-RAM devices under Android 16.
  - Knowledge-worker devices need 6 GB RAM from Android 16.
  - Source: [Google: Android Enterprise Recommended devices](https://support.google.com/work/android/answer/16751490); [android.com AER requirements](https://www.android.com/enterprise/recommended/requirements/)
- **US v. Google search remedies (DOJ press release, 2025-09-02)** [fetched]
  - Google may not hold exclusive contracts for Search, Chrome, Google Assistant or the Gemini app, or "condition licensing of any Google app" on distributing, preloading or placing those products. It also can't stop partners from simultaneously distributing "any other GSE, browser, or GenAI product".
  - The final judgment was entered 2025-12-05 [search summary]. Reports put its term at six years, and Google is appealing [search summary].
  - Sources: [DOJ press release](https://www.justice.gov/opa/pr/department-justice-wins-significant-remedies-against-google); [DOJ final judgment PDF](https://www.justice.gov/atr/media/1421546/dl); [TechCrunch 2025-09-02](https://techcrunch.com/2025/09/02/google-avoids-break-up-faces-new-oversight-in-search-antitrust-trial/); [Winston & Strawn analysis](https://www.winston.com/en/blogs-and-podcasts/competition-corner/antitrust-remedies-in-united-states-v-google-ai-and-the-evolving-search-market)

### Inferences
- **"Fork + GMS" is not a real option.** GMS needs the ACC plus a CTS/GTS pass. A build that keeps compatibility and adds a privileged, preloaded agent is a "certified custom build", not an incompatible fork. That middle path needs an OEM licensee to carry it, and every firmware change means recertification.
- **Assistant restrictions (severity: low to medium on certified Android, by inference).** I found no public evidence that MADA/EMADA *mandate* Gemini or Assistant as default. Promotion is paid for through optional revenue-share and Gemini agreements, and since Sept/Dec 2025 the US judgment bars making licences conditional on it. An OEM giving up some revenue-share tiers could likely set a third-party agent as default assistant on a GMS device. Whether the CDD or CTS limits what a privileged assistant can do is a technical question for the other researchers.
- **Licensing cost of the fork path (severity: low directly, high indirectly).** The fork pays no Google fees but loses every GMS dependency covered in section 1. For rugged fleets that already avoid consumer Google apps, the direct loss is small. The indirect losses (Android Enterprise, managed Play, Play Integrity, AER badge) are what enterprise buyers check in RFPs.
- **AER is out of reach for a fork.** AER requires Play Store preinstalled, so a fork can't claim it. That matters because rugged buyers often use AER as a shortlist filter. This is my inference; I have no evidence on how often buyers do this.

### Gaps
- No public MADA/EMADA text or fee figures; much of the CMA annex is redacted.
- I could not confirm whether the ACC still bars GMS licensees from also shipping incompatible forks on other devices outside the EEA. The European Commission 2018 press release failed to load. This matters if a GMS OEM such as Zebra or Honeywell co-builds a fork.
- Not researched: EU DMA obligations on Google for Android defaults, and Japan's Mobile Software Competition Act (in force Dec 2025). Both may affect assistant-choice rules.
- I could not confirm the final judgment's exact GenAI definition or effective date from the judgment text.

## 3. AOSP status changes 2025–2026 and their effect on custom builds

### Takeaway
Four changes in 2025–2026 cut how quickly public AOSP code is available:
- **March 2025:** all development moved to Google's internal branches.
- **June 2025:** Android 16 shipped without Pixel device trees or driver binaries.
- **September 2025 (reported, not announced):** security fixes moved to a mostly-quarterly "risk-based" bulletin model, with OEM partners getting months of advance notice.
- **January 2026:** source drops cut to twice a year (Q2 and Q4).

A fork vendor that isn't an Android partner now works from older public code and quarterly security source, while GMS OEMs get earlier access. That is a built-in timing disadvantage, though less severe for rugged hardware, which never relied on Pixel trees.

### Cited Findings
- **2025-03-26:** Google confirmed "all Android development will occur within Google's internal branches". Source is published only when Google releases a branch, release cadence is unchanged, and Google recommends `android-latest-release` over `aosp-main`. [search summary] — [9to5Google](https://9to5google.com/2025/03/26/google-android-aosp-developement-private/); [Android Authority](https://www.androidauthority.com/google-streamlining-android-development-3538503/); [source.android.com release lifecycle](https://source.android.com/docs/setup/contribute/release-lifecycle)
- **June 2025:** Android 16 AOSP was released without Pixel device trees or driver binaries, and kernel prebuilt repos were removed from the manifest. Per reporting, a Google maintainer said AOSP needs a reference target that is "flexible, configurable and affordable" and independent of any specific hardware. CalyxOS said AOSP 16 "cannot currently be built or run on any recent Pixel device easily just using official source". [search summary] — [Android Authority: Google not killing AOSP](https://www.androidauthority.com/google-not-killing-aosp-3566882/); [CalyxOS 2025-06-11](https://calyxos.org/news/2025/06/11/android-16-plans/); [android-building group](https://groups.google.com/g/android-building/c/c4_W34xH55I)
- **2025-09-13, "Risk-Based Update System" (reported, not officially announced; based on unnamed sources)** [fetched]
  - Monthly bulletins now mostly carry "high-risk" (actively exploited) issues, and most fixes move to quarterly bulletins (Mar/Jun/Sep/Dec). The July 2025 bulletin listed 0 CVEs; September 2025 listed 119.
  - OEMs now get "several months" of notice, against about 30 days before. The private bulletin reaches "tens of thousands of engineers across dozens of companies".
  - Google releases AOSP source only for quarterly security updates.
  - Google's only on-record statement was that bulletins "are published monthly" and that the highest-risk issues are fixed first.
  - Source: [Android Authority](https://www.androidauthority.com/android-risk-based-security-updates-3597466/)
- **Conflict:** the October 2025 bulletin page still says source patches are released to AOSP "within 48 hours" of publication. [search summary] — [Android Security Bulletin 2025-10](https://source.android.com/docs/security/bulletin/2025-10-01)
- **2026-01-06:** a source.android.com banner reads "Effective in 2026 … we will publish source code to AOSP in Q2 and Q4". Google told Android Authority the security patch process is unchanged, with monthly patches published to a security-only branch. [fetched] — [Android Authority](https://www.androidauthority.com/aosp-source-code-schedule-3630018/); also [The Register 2026-01-08](https://www.theregister.com/2026/01/08/google_aosp_changes/)
- **CalyxOS, 2026-04-01:**
  - QPR1 and QPR3 releases are limited to stock Pixels, and proprietary blobs will "always be newer than the available AOSP sources", which "will often create conflicts". Timely integration of security updates from QPR1/QPR3 is "severely limited".
  - All AOSP-based teams spend "an immense amount of extra time and resources" tracking and syncing code.
  - The same post says Google moved security patches "from quarterly to monthly". This looks reversed compared with the reporting above.
  - Source: [CalyxOS progress update](https://calyxos.org/news/2026/04/01/calyxos-progress-update-3/) [fetched]
- Zebra says Google's AOSP is patched in public bulletins for 3.5 years from an OS version's first public release. Page updated 2026-07-20. [fetched] — [Zebra LifeGuard FAQ](https://techdocs.zebra.com/lifeguard/faq/)

### Inferences
- **Pixel device trees (severity: low for rugged fleets).** Rugged and kiosk hardware runs on Qualcomm or MediaTek BSPs supplied through the OEM, not Pixel trees. The loss mainly removes a cheap reference phone for development and demos.
- **Twice-yearly source (severity: medium to high for a standalone OS vendor).** Without partner access, a fork's framework base lags Google's internal and partner code by up to about six months. Any agent-related platform APIs Google adds mid-cycle reach the fork late or never: QPR1 and QPR3 are Pixel-only binaries.
- **Security source timing (severity: high for a standalone fork, lower with an OEM partner).** If non-critical fixes appear publicly only quarterly while partners get months of notice, a non-partner fork can't credibly claim monthly patching. Its patch dates will trail GMS devices. Customer patch-level compliance rules (e.g., Intune minimum patch level) and 90-day RFP expectations are reachable but with little slack.
- **Partner status is the main lever.** Building with an OEM that is already an Android partner (it gets private bulletins and BSP drops) reduces most of this. That is a structural argument for the "co-build with a device maker" model over "our own OS on third-party hardware".

### Gaps
- I could not confirm whether companies shipping only non-GMS AOSP builds can get partner pre-release security bulletins, or on what terms.
- I did not check Android 17's AOSP source release status as of Dec 2026, or whether any of these changes were reversed after April 2026.
- There is no primary Google confirmation of the quarterly security-source cadence; it is reported only.

## 4. Maintenance burden: patching, upgrades, kernels/BSPs, and what other projects report

### Takeaway
Keeping an AOSP fork current is a permanent engineering programme, not a one-off port:
- a rebase twice a year (plus annual major versions),
- monthly or quarterly security integration,
- per-SoC kernel and BSP work done with the chip vendor and OEM,
- OTA infrastructure and signing,
- integration with each MDM.

Public evidence on effort is thin but sobering. GrapheneOS ran with about 10 paid developers (some part-time) in March 2025. CalyxOS stopped for most of a year in 2025–26 after two key people left. Even Zebra guarantees only 24 months of updates per Android version, with paid extensions. Rugged customers expect 5 years of 90-day patches (the AER rugged requirement).

### Cited Findings
- GrapheneOS's official account (March 2025) said there are "currently 10 developers paid to work on GrapheneOS (some full time, others part time)" plus one being hired. It is funded by donations, and an undated forum statement says recurring expenses exceed regular donations. [search summary of forum] — [GrapheneOS forum (Wired fact-check thread)](https://discuss.grapheneos.org/d/34369-original-grapheneos-responses-to-wired-fact-checker/5); [GrapheneOS donate](https://grapheneos.org/donate)
- GrapheneOS says it has worked with "a major Android OEM" since June 2025, and Motorola was named at MWC 2026. The first device slipped from 2026 to 2027 because the OEM "wasn't able to fulfill all the hardware requirements". [secondary reporting, search summary] — [Android Authority](https://www.androidauthority.com/grapheneos-motorola-partnership-announced-3645710/); [TechRepublic](https://www.techrepublic.com/article/news-motorola-grapheneos-partnership-2027/); [PiunikaWeb 2026-02-02](https://piunikaweb.com/2026/02/02/grapheneos-non-pixel-hardware-announcement/)
- **CalyxOS**
  - Development paused 2025-08-01 after the founder and the tech lead left, and users were advised to uninstall because of missing security updates. Sources conflict on when it resumed: Wikipedia says 2026-07-01, LinuxFr says September 2026. [search summary] — [CalyxOS letter 2025-08-01](https://calyxos.org/news/2025/08/01/a-letter-to-our-community/); [LWN](https://lwn.net/Articles/1033042); [Wikipedia: CalyxOS](https://en.wikipedia.org/wiki/CalyxOS); [LinuxFr](https://linuxfr.org/news/calyxos-est-de-retour)
  - Since June 2025, CalyxOS and LineageOS share developers and tooling and jointly maintain base Pixel device trees. A Gerrit server failure and "IT staffing shortages" set development back "a few weeks". [fetched, 2026-04-01] — [CalyxOS progress update](https://calyxos.org/news/2026/04/01/calyxos-progress-update-3/)
- **Zebra, the commercial benchmark** [fetched, updated 2026-07-20]
  - Updates come from AOSP and SoC vendors for "a minimum of 24 months from the launch date" per Android version, and the previous version stays supported for 12 months after a new release.
  - Support levels: L1-Monthly, L1-Quarterly, L2-Quarterly (critical CVEs only, after Google ends support), and L3 best-effort. Extensions are purchased.
  - Custom locked-down images via "custom product request" are not eligible for LifeGuard patches, and staying on a specific BSP "may incur additional charges".
  - Zebra "typically does not provide GMS security patches"; Play delivers those.
  - Source: [Zebra LifeGuard FAQ](https://techdocs.zebra.com/lifeguard/faq/)
- AER rugged requires 90-day patches for 5 years from first ship and OS upgrades "within 18 months of BSP drop". — [Google AER devices](https://support.google.com/work/android/answer/16751490) [fetched]
- **Esper Foundation (Esper's commercial AOSP OS)**
  - It "must be built specifically for the silicon and hardware platform it will run on" (vendor-stated). [search summary] — [Esper ARM devices](https://esper.io/products/esper-foundation/arm-devices); [Esper deep cuts](https://esper.io/blog/esper-deep-cuts-esper-foundation-for-android)
  - An Intel partner briefing lists Foundation on Android 15 with kernel 6.12 on Intel N-series, "Android 16 still in development". That is about a year behind Google's June 2025 Android 16 release, though the briefing's date is unknown. [search summary] — [Intel/Esper BrightTALK PDF](https://www.brighttalk.com/resource/core/511124/android-on-intel-x86_-enterprise-android-built-for-control-longevity-and-scale-ver-a_1081967.pdf)

### Inferences
- **Cost centres for an enterprise fork**, which my own estimate puts at roughly 10–25 engineers for 1–3 device families plus QA and release staff (no source gives a commercial headcount):
  1. Framework rebase twice a year, plus carrying the agent-privilege patches forward.
  2. Security integration on a monthly or quarterly cadence.
  3. Per-SoC kernel and BSP work and vendor-blob integration, which needs OEM and SoC cooperation.
  4. A CTS-like regression suite and your own compatibility testing for customer apps.
  5. OTA infrastructure, signing keys and staged rollout.
  6. Integration and validation with each MDM (Intune AOSP, SOTI, Workspace ONE, Esper).
- **Burden scales with device families, not fleet size.** Each new SoC or OEM model adds BSP work. Rugged devices' long lifecycles (5 years) mean carrying several OS versions in parallel, which is what Zebra charges for.
- **Continuity risk (severity: high).** CalyxOS shows how fragile a small team is. Enterprise buyers will ask for patch SLAs, escrow or exit plans in contracts. This is my inference about procurement behaviour.

### Gaps
- No sourced effort data from LineageOS (volunteer project), /e/OS (e Foundation/Murena) or Esper (headcount, cost per device family).
- No data on Qualcomm/MediaTek BSP licensing terms, support windows, or what a non-OEM pays for BSP access.
- No sourced cost of running a CTS/GTS-equivalent validation lab.

## 5. Hardware access: which enterprise device makers allow non-GMS or custom images, bootloader locking, and partnership models

### Takeaway
Rugged OEMs don't let third parties flash their own OS. Custom or non-GMS images come through commercial arrangements:
- OEM-built non-GMS SKUs (Zebra ships non-GMS variants, mostly for China),
- custom product requests (Zebra),
- OS-vendor partnerships (Esper Foundation with Lenovo and others, which Esper says include Zebra and Honeywell),
- ODMs that sell custom OS images (Winmate; Juniper Systems ships AOSP).

A fork that wants locked bootloaders, verified boot and attestation (the things enterprise security teams check) needs the OEM to sign and support the image. So "our own OS" in practice means "co-built with an OEM or ODM".

### Cited Findings
- **Zebra**
  - Publishes an "EC50 & EC55 Operating System For Non-GMS Devices (China Only)", e.g. LifeGuard Update 142, 2023-12-22, Android 11 (older). Its Chinese LifeGuard page lists GMS and non-GMS variants for many models, with some non-GMS-only (e.g., TN28, WS301), and WS50 and WT6000 listed as non-GMS. [search summary] — [Zebra EC50/EC55 non-GMS OS](https://www.zebra.com/us/en/support-downloads/software/operating-system/ec50-ec55-operating-system-non-gms.html); [Zebra CN LifeGuard](https://www.zebra.com/cn/zh/support-downloads/lifeguard-security.html)
  - Without Google Play Services (non-GMS devices or "GMS Restricted Mode"), updates go through StageNow or an EMM's FileSync rather than Play-based FOTA. [search summary] — [Zebra LifeGuard update docs](https://techdocs.zebra.com/lifeguard/update)
  - Custom locked-down images are available by "custom product request" but get no LifeGuard patches, and hot-fix or custom builds must be installed via adb, SD card or StageNow. [fetched] — [Zebra LifeGuard FAQ](https://techdocs.zebra.com/lifeguard/faq/)
  - The Zebra WS50 wearable scanner is on Intune's AOSP-supported list. [fetched] — [Intune AOSP devices](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/android-os-project-supported-devices)
- **Honeywell** markets Mobility Edge as a common platform and as Android Enterprise Recommended, and partners with SOTI. I found no public non-GMS or AOSP SKU information. [search summary, mostly older marketing] — [Honeywell Mobility Edge blog](https://sps.honeywell.com/us/en/support/blog/productivity/four-reasons-to-use-honeywell-mobility-edge-part2)
- **Esper Foundation** partners: Esper names Lenovo, Zebra and Honeywell (vendor-stated). Lenovo's ThinkCentre 3rd Gen desktops are the first of four to ship with Foundation. Esper also partners with Hatch (custom Android hardware). [search summary] — [Esper x Lenovo](https://www.esper.io/blog/lenovo-esper-foundation-family); [ITPro on Lenovo–Esper](https://www.itpro.com/uk/hardware/lenovo-strikes-deal-with-esper-to-distribute-enterprise-devices-running-on-android); [Esper x Hatch](https://esper.io/blog/esper-x-hatch-custom-devices-simplified)
- **Juniper Systems** (rugged) ships the Mesa 2 on AOSP. It says GMS "authorized" status means complying with Google restrictions, "notably a lack of ability to customize devices", and that AOSP keeps the Play Store off company devices. Post dated 2017-08-29 (old). [fetched] — [Juniper Systems blog](https://blog.junipersys.com/android-aosp-need-know/)
- **Winmate** (rugged ODM) lists "Custom OS Images / Software Configuration" among its ODM/OEM services. [search summary] — [Winmate ODM-OEM services](https://www.winmate.com/en/StaticPages/Newsletter/Winmate_ODM-OEM_Services_Winmate-HQ_Global-EN.html)
- **Urovo** RT40S is listed as Android 13, "AER Validated", on a third-party EMM marketplace. I found no Urovo statement on non-GMS options. [search summary] — [42Gears device listing](https://42gears.com/ecosystem/device/urovo-rt40s/)
- **Wearables and XR** (RealWear, Vuzix, DigiLens, PICO, HTC, Meta Quest) ship their own AOSP firmware that Microsoft validates for Intune AOSP management, which is a precedent for OEM-specific AOSP enterprise builds. [fetched] — [Intune AOSP devices](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/android-os-project-supported-devices)
- Play Integrity device integrity requires a locked bootloader and a certified manufacturer image. Basic integrity on Android 13+ requires a Google-provided attestation root of trust. [fetched] — [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts)

### Inferences
- **"Own OS on someone else's rugged hardware" (severity: very high).** No public route exists. You'd need an OEM to sign images, enroll your verified-boot keys and hand over or maintain the BSP. Unlocking the bootloader to flash your OS would itself fail Intune's root checks and any attestation, so DIY is unworkable for managed fleets.
- **"Built with a device maker" (severity: medium).** Zebra's custom-product channel, China non-GMS SKUs and Esper-style partnerships show OEMs will do non-GMS or custom images commercially. The likely costs are NRE, per-device fees and the loss of the OEM's standard patch programme for custom builds (Zebra excludes them from LifeGuard). The OEM also has to stay ACC-compliant on its GMS lines (see Gap in section 2).
- **ODM or white-label hardware (severity: medium).** This is the most control (your own keys and update channel), but you then own BSP maintenance and the 5-year patch expectation yourself.

### Gaps
- Not researched or found: Samsung (Knox; custom OS almost certainly not allowed), Lenovo rugged or handheld lines, Datalogic, Honeywell non-GMS SKUs, Urovo/iData/Chainway/Newland export SKU policies.
- No public data on OEM bootloader policies for rugged lines.
- No pricing or NRE data for OEM or ODM custom-OS programmes.

## 6. Regional factor: markets where non-GMS enterprise Android is normal

### Takeaway
In China, non-GMS Android is the norm. Zebra ships China-only non-GMS builds, and Microsoft's own guidance says Play Protect compliance fails where GMS is unavailable. Closed-network deployments elsewhere (warehouses, secure sites) are a second pocket where AOSP management modes exist. This makes a fork's GMS-related losses smaller in those markets. But Western M365/Intune tooling is weakest exactly there: Intune AOSP management is not supported on Intune's China cloud (21Vianet).

### Cited Findings
- Zebra publishes China-only non-GMS OS builds and lists many non-GMS variants on its Chinese LifeGuard page. [search summary] — [Zebra EC50/EC55 non-GMS (China only)](https://www.zebra.com/us/en/support-downloads/software/operating-system/ec50-ec55-operating-system-non-gms.html); [Zebra CN LifeGuard](https://www.zebra.com/cn/zh/support-downloads/lifeguard-security.html)
- Microsoft: Google Play Protect works only where GMS is available, and devices in regions without GMS fail Play Protect compliance (updated 2026-07-01). Its older guidance (2020, updated 2023) named China and recommended device administrator plus app protection policies there. [fetched] — [Intune AE compliance](https://learn.microsoft.com/en-us/intune/intune-service/protect/compliance-policy-create-android-for-work); [Intune Customer Success blog](https://techcommunity.microsoft.com/t5/intune-customer-success/intune-customer-success-managing-android-devices-where-google/ba-p/1628793)
- "Android (AOSP) management isn't supported with Intune operated by 21Vianet." [fetched, updated 2026-11-11] — [Intune AOSP user-associated setup](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/android-aosp-corporate-owned-user-associated-enroll)
- Workspace ONE "AOSP/Closed Network" mode targets environments "with no access to Google". [search summary] — [Omnissa Android docs](https://docs.omnissa.com/android-device-management-VSaaS/AWT-AFWINTRODUCTION)
- Esper names closed-network deployments as an AOSP strength. [fetched] — [Esper: GMS vs non-GMS](https://www.esper.io/blog/gms-vs-non-gms-for-android)

### Inferences
- **China.** A non-GMS fork loses little there relative to local rivals, because nobody has GMS. The question becomes competition with Chinese OEM AOSP builds and local MDMs, plus Chinese rules on AI services and data. I did not research those; they are likely material.
- **Closed networks anywhere.** Sites that already run AOSP/closed-network modes (Workspace ONE, Ivanti, Esper) are the easiest first market for a fork outside China, because the GMS-dependency losses are already accepted there.
- **Western multinationals.** Mixed GMS and non-GMS fleets already exist (China SKUs). A fork adds a third management profile unless Intune or the MDM treats it as standard AOSP.

### Gaps
- No market-size data on non-GMS enterprise Android in China or elsewhere.
- Huawei HarmonyOS's effect on enterprise rugged devices not researched.
- No data on Russia, Iran or other sanctioned markets, or India.
- No data on Chinese MDM vendors or Chinese AI-assistant regulation affecting a privileged on-device agent.
