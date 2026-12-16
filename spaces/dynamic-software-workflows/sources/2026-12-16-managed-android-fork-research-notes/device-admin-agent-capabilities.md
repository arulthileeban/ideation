# What a privileged agent app can do on managed, Google-certified Android (Option B ceiling), as of 16 Dec 2026

Method note: public Android API docs were read from developer.android.com, and platform behaviour was checked against AOSP **release branches** on android.googlesource.com (`android15-release`, `android16-release`, `android16-qpr1-release`, `android16-qpr2-release`, `android17-release`). AOSP `main` on googlesource has not been updated since 26 Mar 2025, so it is stale ([frameworks/base log](https://android.googlesource.com/platform/frameworks/base/+log/refs/heads/main)). OEM claims come from Samsung Knox docs, Zebra TechDocs and the Zebra developer forum, and the remote-support vendors' knowledge bases. Some facts come only from search-result snippets of pages I did not fetch; those are marked "(snippet)".

## 1. Device Owner / DPC powers on Android 15, 16 and 17

### Takeaway
On a fully managed device, a Device Owner (DO), or an app the DO delegates to, can do the following without user taps:
- install, update and uninstall apps
- grant runtime ("dangerous") permissions
- pin apps in lock-task (kiosk) mode
- set HOME, dialer and SMS defaults, plus browser, wallet and call-screening defaults on Android 16+ through Android Device Policy
- set the default input method (keyboard)
- **allowlist** accessibility services

On stock certified Android, a DO **cannot**:
- turn on an accessibility service
- make an app the assistant role holder (`ROLE_ASSISTANT`)
- grant special app-ops (overlay, usage access, notification listener)
- inject input into other apps
- skip the per-session MediaProjection consent

This ceiling did not change materially from Android 15 to 17. Android 16 and 17 added an AppFunctions *off switch* and default-app policies managed through Android Device Policy (AMAPI), but no new grants that would help an agent.

### Cited Findings
**Silent install / uninstall**
- A PackageInstaller session normally needs user intervention to finish, "unless the caller falls into one of the following categories, in which case the installation will complete automatically: the device owner; the affiliated profile owner". The same callers, plus the installer of record, can uninstall without a prompt. — [PackageInstaller reference](https://developer.android.com/reference/android/content/pm/PackageInstaller)
- A DO can keep cached APKs with `setKeepUninstalledPackages()` and install them later with `installExistingPackage()`. — [Dedicated devices cookbook](https://developer.android.com/work/dpc/dedicated-devices/cookbook)

**Runtime permission grants**
- `setPermissionGrantState(admin, pkg, permission, grantState)` sets the grant state of a **runtime** permission and locks it in the UI. Callers: profile owner, device owner, or a delegate holding `DELEGATION_PERMISSION_GRANT`. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- Since Android 12 (S), sensor permissions are restricted: fine/coarse/background location, CAMERA, RECORD_AUDIO, RECORD_BACKGROUND_AUDIO, ACTIVITY_RECOGNITION and BODY_SENSORS. Android 16 (BAKLAVA) adds HealthPermissions to the list. A profile owner may only deny these. A DO "by default, may continue granting these permissions" unless provisioning set `EXTRA_PROVISIONING_SENSORS_PERMISSION_GRANT_OPT_OUT`. For admins with targetSdk ≥ 35 (Android 15), a grant of a blocked permission throws `SecurityException` instead of failing silently. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- Android 17 CDD 9.1 [C-3-1]: DO setup MUST show a disclaimer that the IT admin can let apps control the microphone, camera and location, unless the admin opted out. — [Android 17 CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)
- With the Android Management API (AMAPI), Android Device Policy can delegate scopes to another app: CERT_INSTALL, MANAGED_CONFIGURATIONS, BLOCK_UNINSTALL, PERMISSION_GRANT, PACKAGE_ACCESS, ENABLE_SYSTEM_APP, NETWORK_ACTIVITY_LOGS, SECURITY_LOGS, CERT_SELECTION. No scope covers accessibility, input or screen capture. — [AMAPI policies reference](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)

**Lock-task / kiosk**
- `setLockTaskPackages(admin, packages)` "Sets which packages may enter lock task mode". Callers: DO, an affiliated profile owner, or holders of `MANAGE_DEVICE_POLICY_LOCK_TASK`. Removing a package finishes its locked tasks. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- AMAPI `KIOSK` role: the app "is set as the preferred home intent and allowlisted for lock task mode", and the status bar is disabled automatically. AMAPI also has `COMPANION_APP`, `MOBILE_THREAT_DEFENSE_ENDPOINT_DETECTION_RESPONSE` and `SYSTEM_HEALTH_MONITORING` roles. On Android 14+ these exempt the app from power and background-execution restrictions, suspension and hibernation; on Android 11+ the user cannot control the app. These are AMAPI roles, not Android `RoleManager` roles. — [AMAPI policies reference](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)

**Default apps and roles (incl. the assistant)**
- Public DPC APIs for defaults:
  - `setDefaultDialerApplication(pkg)`: DO, or profile owner of an organization-owned profile.
  - `setDefaultSmsApplication(admin, pkg)`.
  - `addPersistentPreferredActivity(admin, filter, activity)`: any intent filter, e.g. HOME.

  The DPM reference has no method that sets `ROLE_ASSISTANT` or any generic role. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- The Android 17 `DevicePolicyManager.java` source has no public setter for assistant or generic roles. The only role-related public members are provisioning role-holder constants and `getDevicePolicyManagementRoleHolderPackage()`. — [android17-release DevicePolicyManager.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/java/android/app/admin/DevicePolicyManager.java)
- AMAPI `defaultApplicationSettings` supports six types:
  - `DEFAULT_DIALER`: fully managed devices on Android 14–15 (only this type).
  - `DEFAULT_BROWSER`, `DEFAULT_SMS`, `DEFAULT_CALL_REDIRECTION`, `DEFAULT_CALL_SCREENING`, `DEFAULT_WALLET`: Android 16+.

  Once a default is set, "end-users are prevented from changing any default app settings on the specified profile". No assistant type is listed. — [AMAPI default application settings](https://developers.google.com/android/management/default-application-settings)
- How AMAPI does it on Android 16: in `roles.xml` (android17-release), the `android.app.role.DEVICE_POLICY_MANAGEMENT` role gets `MANAGE_DEFAULT_APPLICATIONS` with `minSdkVersion="36"`. That role is `static="true"`, and its holder comes from the OEM resource `config_devicePolicyManagement`. It also grants `WRITE_SECURE_SETTINGS`. — [android17-release roles.xml](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android17-release/PermissionController/res/xml/roles.xml)
- `RoleManager.setDefaultApplication()` is a hidden `@SystemApi` that needs `MANAGE_DEFAULT_APPLICATIONS` (protection `signature|role`). "Only roles describing default applications can be used with this method." — [android17-release RoleManager.java](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android17-release/framework-s/java/android/app/role/RoleManager.java); [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)
- `MANAGE_ROLE_HOLDERS` is `signature|installer|module`, so no third-party app or DPC holds it. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)
- `android.app.role.ASSISTANT` is declared `exclusive="true"` and `requestable="false"`. An app therefore cannot prompt for it with `createRequestRoleIntent`; the user has to pick it in Settings > Default apps. To qualify, an app needs either a `VoiceInteractionService` (bound with `BIND_VOICE_INTERACTION`, `supportsAssist=true`) or an activity handling `ACTION_ASSIST`. — [android17-release roles.xml](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android17-release/PermissionController/res/xml/roles.xml); [RoleManager reference](https://developer.android.com/reference/android/app/role/RoleManager)

**Accessibility**
- `setPermittedAccessibilityServices(admin, packageNames)`: "When zero or more packages have been added, accessibility services that are not in the list and not part of the system can not be enabled by the user." It returns false if the list leaves out a service that is already enabled. This is an allowlist: it restricts what the user may enable and does not turn anything on. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- AMAPI `permittedAccessibilityServices` has the same allowlist-only semantics. It applies to fully managed devices and work profiles. — [AMAPI policies reference](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)

**Secure, global and system settings a DO may write**
- `setSecureSetting`: the docs list `DEFAULT_INPUT_METHOD` and `SKIP_FIRST_USE_HINTS` for PO/DO, plus `LOCATION_MODE` (deprecated) for DO. The method "is mostly deprecated." — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- The Android 17 service enforces this list in code. `SECURE_SETTINGS_ALLOWLIST` = {DEFAULT_INPUT_METHOD, SKIP_FIRST_USE_HINTS, INSTALL_NON_MARKET_APPS}. The DO list adds LOCATION_MODE. Any other key throws `SecurityException`, so `enabled_accessibility_services` cannot be written. — [android17-release DevicePolicyManagerService.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/devicepolicy/java/com/android/server/devicepolicy/DevicePolicyManagerService.java)
- `setGlobalSetting` (DO only) covers settings such as ADB_ENABLED, USB_MASS_STORAGE_ENABLED, STAY_ON_WHILE_PLUGGED_IN and WIFI_DEVICE_OWNER_CONFIGS_LOCKDOWN. `setSystemSetting` covers SCREEN_BRIGHTNESS, SCREEN_BRIGHTNESS_MODE and SCREEN_OFF_TIMEOUT. — [android17-release DevicePolicyManager.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/java/android/app/admin/DevicePolicyManager.java)
- `WRITE_SECURE_SETTINGS` is `signature|privileged|development|role|installer`. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)

**Screen capture and input**
- `setScreenCaptureDisabled` can only *disable* capture. Since Android M it "also blocks assist requests for all activities of the relevant user". No DPM API pre-approves capture. — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- MediaProjection rules:
  - "Your app must request user consent before each media projection session." A token can be used once; on Android 14+ reuse throws `SecurityException`.
  - On Android 15 QPR1+, a status-bar chip shows the capture and lets the user stop it, and capture stops automatically when the screen locks.
  - The guide gives no exception for device owners.

  — [Media projection guide](https://developer.android.com/media/grow/media-projection)
- `MANAGE_MEDIA_PROJECTION` is `signature`; `CAPTURE_VIDEO_OUTPUT` is `signature`. `INJECT_EVENTS` is `signature` and marked "Not for use by third-party applications"; without it an app can only deliver events to its own windows. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)

**New in Android 16/17 for admins**
- `setAppFunctionsPolicy(int)` takes `APP_FUNCTIONS_NOT_CONTROLLED_BY_POLICY`, `APP_FUNCTIONS_DISABLED` or `APP_FUNCTIONS_DISABLED_CROSS_PROFILE`. Callers: DO, PO, or holders of `MANAGE_DEVICE_POLICY_APP_FUNCTIONS`. It is in both the android16-release and android17-release DPM sources. It can only switch app functions off, not grant anything. — [android17-release DevicePolicyManager.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/java/android/app/admin/DevicePolicyManager.java)

### Inferences
- With DO powers, or AMAPI delegation plus a role, an agent app can be installed silently, protected from uninstall and from power/background limits, pinned in kiosk mode, set as the HOME launcher and the default keyboard, and pre-granted runtime permissions. It still cannot read or operate *other* apps' UIs, or capture their pixels, without a person tapping "allow" at least once. Accessibility is a one-time per-device step; MediaProjection asks every session.
- **Keyboard (IME) lever (inference):** `setSecureSetting(DEFAULT_INPUT_METHOD)` lets a DO make the agent's keyboard the default. A keyboard can type into any focused field of any app without accessibility. It cannot tap buttons or read screens beyond the focused field.
- **Bench-staging workaround (inference, not a documented supported path):** `WRITE_SECURE_SETTINGS` carries the `development` flag, so `adb shell pm grant` can grant it during staging. With it, an app could write `enabled_accessibility_services` itself. A DO cannot do this remotely. It may also be undone by restricted-settings checks or by Advanced Protection on Android 17, and it would likely break Play policy if the app is distributed through Play.
- The DPM role holder (`ROLE_DEVICE_POLICY_MANAGEMENT`) holds `MANAGE_DEFAULT_APPLICATIONS` and `WRITE_SECURE_SETTINGS`. It is static and set by the OEM, so a third-party agent can never hold it. Only Google's or the OEM's own DPM app could set further defaults, and AMAPI does not offer an assistant default.

### Gaps
- Not verified: whether `ROLE_ASSISTANT` counts as a "default application" role that a holder of `MANAGE_DEFAULT_APPLICATIONS` could set. Even if it does, AMAPI does not expose it.
- Not confirmed from primary sources: which package holds `ROLE_DEVICE_POLICY_MANAGEMENT` on GMS devices. It is commonly assumed to be Android Device Policy.
- Not verified: whether `DEFAULT_INPUT_METHOD` set through `setSecureSetting` takes effect if the IME is not also enabled.
- I did not do a full API diff of DevicePolicyManager across Android 15, 16 and 17; I checked only the methods named above.

## 2. Accessibility for privately distributed or MDM-sideloaded apps: Play policy, restricted settings, reliability

### Takeaway
- **Play policy:** Private apps distributed through managed Google Play are still bound by the Developer Program Policies, so the autonomous-AI accessibility ban applies to them. APKs pushed by an MDM outside Play are not distributed through Play, so Play policy does not bind that distribution (inference).
- **Restricted settings:** These depend on *how* the app was installed, not on whether the device is managed.
  - Installs from Play (a preinstalled store) are exempt.
  - Apps marked as downloaded or local files are always restricted.
  - Since Android 15, an app installed by a non-preinstalled, non-allowlisted installer can also be restricted.
  - The Android 17 code has no Device Owner exemption.
- **Reliability:** Even when enabled, accessibility control has hard limits. Apps can mark views "data sensitive" so that only `isAccessibilityTool` services see them; screenshots fail on secure windows and are rate-limited; and current agents complete roughly 70–86% of benchmark tasks (self-reported, 2026).

### Cited Findings
**Play policy for private / managed apps**
- The Managed Google Play Addendum applies "in addition to the existing Google Play Developer Distribution Agreement and Google Play Developer Program Policies". "Google reserves the right to review Products made available within managed Google Play." The addendum is dated 30 Dec 2016 and does not mention private apps separately. — [Managed Google Play Addendum](https://play.google/work/developer-distribution-agreement-addendum/)
- I found no Google source that exempts private apps from the Developer Program Policies.
- Already established, confirmed in passing (snippet): from 30 Sep 2026, private apps on *unmanaged* certified devices need a verified developer identity; apps on fully managed devices or in work profiles are exempt. — [Android developer verification for private apps](https://support.google.com/work/android/answer/17266330)

**Restricted settings / Enhanced Confirmation Mode (ECM)**
- Android 17 CDD §9.8 defines "Covered Applications" as apps installed after being downloaded through something other than an "app store" (`PACKAGE_SOURCE_DOWNLOADED_FILE`), or from a local file (`PACKAGE_SOURCE_LOCAL_FILE`).
  - Restricted for them:
    - accessibility (`OPSTR_BIND_ACCESSIBILITY_SERVICE`)
    - notification listener
    - device admin
    - display over other apps
    - usage access
    - the Dialer and SMS roles
    - SMS runtime permissions
  - [9.8/H-0-2]: restricted settings MUST be on by default.
  - [9.8/H-0-4]: the user may lift the restriction only from the app's App Info page, through `EnhancedConfirmationManager`.

  — [Android 17 CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)
- How the Android 17 code (`EnhancedConfirmationService.isPackageEcmGuarded`) decides:
  1. An app is never restricted if it is on the allowlist, is an allowlisted installer, or is preinstalled (`FLAG_SYSTEM`).
  2. It is always restricted if its package source is `LOCAL_FILE` or `DOWNLOADED_FILE`.
  3. Otherwise it is exempt only if the installer that put it there is preinstalled or an allowlisted trusted installer, or if the device configures no trusted installers ("we treat all installers as trusted").

  Other details:
  - The file has no reference to device owner or DevicePolicy.
  - With the flag `unknownCallPackageInstallBlockingEnabled`, enabling accessibility during an untrusted phone call is also blocked for services that are not `isAccessibilityTool`.
  - ECM is skipped on TV (leanback) and automotive devices.

  — [android17-release EnhancedConfirmationService.java](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android17-release/service/java/com/android/ecm/EnhancedConfirmationService.java)
- The same ECM install-source logic is in `android15-release`. — [android15-release EnhancedConfirmationService.java](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android15-release/service/java/com/android/ecm/EnhancedConfirmationService.java)
- Original Android 13 behaviour, secondary source:
  - Apps installed through the session-based PackageInstaller API, as app stores do, were not restricted.
  - Non-session ("user-acquired APK") installs were restricted through the `ACCESS_RESTRICTED_SETTINGS` permission.
  - Installers can call `setPackageSource()` to mark an install as a local or downloaded file.
  - The article says nothing about MDM installs.

  The page is dated 17 Jul 2026 but describes Android 13, so it was probably re-dated. — [Esper blog](https://www.esper.io/blog/android-13-sideloading-restriction-harder-malware-abuse-accessibility-apis)

**Reliability of accessibility-driven UI control**
- `View.setAccessibilityDataSensitive()` (Android 14 / API 34) lets a view "only allow interactions from AccessibilityServices with the isAccessibilityTool() property set to true". In AUTO mode, non-tool services are also locked out of any view that sets `filterTouchesWhenObscured` or sits under a data-sensitive parent. — [View reference](https://developer.android.com/reference/android/view/View)
- `isAccessibilityTool()` "Indicates if the service is used to assist users with disabilities". An agent service should not declare it. — [AccessibilityServiceInfo reference](https://developer.android.com/reference/android/accessibilityservice/AccessibilityServiceInfo)
- `AccessibilityService.takeScreenshot()` (API 30+) needs `canTakeScreenshot`. It fails with `ERROR_TAKE_SCREENSHOT_SECURE_WINDOW` on secure (FLAG_SECURE) content and with `ERROR_TAKE_SCREENSHOT_INTERVAL_TIME_SHORT` when called too often. — [AccessibilityService reference](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)
- `dispatchGesture()` sends a gesture "as if it were performed directly on the screen by a user". It cancels gestures in progress and can be affected by magnification and explore-by-touch. — [AccessibilityService reference](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)
- Benchmarks:
  - AndroidWorld (2024): the best baseline agent, M3A, completed 30.6% of tasks against 80% for humans. — [AndroidWorld paper](https://arxiv.org/abs/2405.14573)
  - An unofficial 2026 community leaderboard lists 70–86% for top entries. Some use screenshots only; others combine screenshots with the accessibility tree. — [AndroidWorld leaderboard sheet (snippet, unofficial)](https://docs.google.com/spreadsheets/d/1cchzP9dlTZ3WXQTfYNhh3avxoLipqHN75v1Tb86uhHo/edit)
  - A February 2026 preprint claims 100% (self-reported). — [Minitap preprint](https://www.arxiv.org/pdf/2602.07787)
- Field limits seen by a remote-support vendor using accessibility:
  - no typing from a PC keyboard during remote control
  - "Swipe to unlock" problems on Android 11
  - some Honeywell and Zebra devices need a restart before they can be controlled
  - if the agent crashes, the user has to enable accessibility again

  — [SOTI KB, Oct 2021](https://pulse.soti.net/kb/remote-control-support-on-android-enterprise-without-requiring-oem-specific-capabilities-or-oem-specific-plugin/)

### Inferences
- An app delivered as a private app through managed Play is installed by the Play Store, a preinstalled installer, so restricted settings will not block it. That route brings the app under the Developer Program Policies and the autonomous-AI accessibility ban.
- An APK hosted by the MDM and installed by a third-party, non-system DPC agent avoids Play policy. On Android 15+ it may be restricted if the OEM configured a trusted-installer allowlist. The worker would then need to tap "Allow restricted settings" in App Info before enabling accessibility. Whether GMS devices ship such an allowlist has to be tested per device.
- An app installed by a preinstalled DPC, or by an OEM tool such as Zebra MX/StageNow (system components), should not be restricted (inference from the code path).
- Frontline line-of-business apps (WMS, POS, picking apps) rarely set data-sensitive flags. Login, payment and MDM/system dialogs are more likely to block a non-tool service, and FLAG_SECURE screens block screenshots. Expect gaps on Flutter, games, canvas and WebView-heavy apps (inference; no primary source checked).

### Gaps
- No Google statement says whether Play actively reviews accessibility use in *private* apps, or how strictly. The addendum only says the policies apply.
- I could not determine from public sources whether production GMS builds enable ECM with a trusted-installer allowlist, which decides whether DPC-sideloaded apps are restricted.
- Android 17 Advanced Protection's limit on accessibility is already established and was not re-researched. Whether admins can force Advanced Protection on or off on managed devices was not checked.
- I found no independent, frontline-app-specific data on how reliable accessibility-driven control is.

## 3. Assistant role (ROLE_ASSISTANT / VoiceInteractionService) and Android's own agent APIs

### Takeaway
A third-party default assistant gets:
- a **read-on-invoke** snapshot: the view structure (`AssistStructure`) and a screenshot of the visible activities when the session starts, unless the user, the app or policy blocks it
- the ability to launch activities and its own overlay
- **DirectActions** that apps choose to expose
- a small set of role-granted permissions

It gets **no input injection**. The "act" APIs Google built for agents are **Computer Control** (`ACCESS_COMPUTER_CONTROL`: background virtual display, screenshots, injected taps and typing) and cross-app **AppFunctions** (`EXECUTE_APP_FUNCTIONS`). Both are limited to OEM-preloaded, privileged or allowlisted system assistants. A Play-installed or MDM-installed agent app cannot hold them on a certified device, while a fork (Option A) could.

### Cited Findings
**What the assistant role gives**
- Permissions the role grants (android17-release):
  - the SMS permission set
  - READ_CALL_LOG
  - ACCESS_BLOBS_ACROSS_USERS (31+)
  - READ_ASSISTANT_APP_SEARCH_DATA (33+)
  - SUBSCRIBE_TO_KEYGUARD_LOCKED_STATE (33+)
  - EXECUTE_APP_ACTION (34+)
  - MANAGE_CONTENT_SUGGESTIONS (35+)
  - EMBED_ANY_APP_IN_UNTRUSTED_MODE (35+)
  - SHOW_POWER_MENU and MANAGE_ASSISTANT_AUDIO (behind feature flags)
  - the SYSTEM_ALERT_WINDOW app-op

  No input-injection permission is included. — [android17-release roles.xml](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/android17-release/PermissionController/res/xml/roles.xml)
- `BIND_VOICE_INTERACTION` is `signature`, so only the system binds the assistant's service. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)

**What a VoiceInteractionSession can see and do**
- `onHandleAssist(AssistState)` receives data "from the application that the user was currently viewing when an assist session is started". It is called once per visible activity, with an index and count. If the show request lacked `SHOW_WITH_ASSIST`, only the ActivityId is provided.
- `onHandleScreenshot(Bitmap)` "May be null if screenshots are disabled by the user, policy, or application."
- The session can call `show(args, SHOW_WITH_ASSIST | SHOW_WITH_SCREENSHOT)` itself to ask for fresh assist data. A flag `SHOW_WITH_ASSIST_STRUCTURE_SCREEN_CONTENT` also exists.
- Ways to act:
  - `startAssistantActivity()`
  - `requestDirectActions()` / `performDirectAction()`: "Asks that an action be performed by the app", for actions the app declares.
  - `registerVisibleActivityCallback()`

  — [VoiceInteractionSession reference](https://developer.android.com/reference/android/service/voice/VoiceInteractionSession)
- A DO's `setScreenCaptureDisabled` also blocks assist requests (Android M+). — [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- Android 17 CDD:
  - Handhelds are strongly recommended to launch "the user-selected assist app" (3.8.4, 7.2.4).
  - 9.8/H-1-9: "MUST NOT allow a user-installable application to provide the hotword detection service".
  - 9.8/H-3-5: the same rule for the visual query detection service.

  — [Android 17 CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)

**Computer Control (Android 16 QPR → 17)**
- The framework "allows OEM-preloaded AI assistants to perform task automation on selected apps".
  - The assistant "must have the privileged `ACCESS_COMPUTER_CONTROL` permission".
  - A session can cover up to six target apps, run one after another; only one session can be active at a time.
  - Starting a session triggers a system consent dialog.
  - Target apps run "in a secure background virtual display". The assistant can "capture screen content, and simulate user input events including taps, swipes, and text input", and can hand control back to the user.
  - The page is marked Preview, with a limited set of target apps for now.

  — [Android Computer Control](https://developer.android.com/ai/computer-control)
- Protection level of `ACCESS_COMPUTER_CONTROL` by release:
  - android16-qpr1-release and android16-qpr2-release: `internal|knownSigner`, with `knownCerts=@array/config_accessComputerControlKnownSigners`.
  - android17-release: `internal|privileged`.

  Both are behind the feature flag `computer_control_access`. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml); [android16-qpr2-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android16-qpr2-release/core/res/AndroidManifest.xml)
- Android 17 CDD 9.1, new in Android 17, applies to devices at API level 37.2+ that support automation through App Functions or include `com.android.extensions.computercontrol`:
  - [C-5-1] They MUST show a "dedicated, platform-rendered runtime consent dialog" for each assistant/target-app pair, unless a grant already exists.
  - [C-5-2] They may pre-grant only preloaded "zero-data local utility" targets, such as Clock or Calculator.
  - [C-5-3] They MUST end sessions on explicit termination, death or uninstall of the assistant app, or after 60 minutes.

  — [Android 17 CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)
- Secondary, from a code teardown (Oct 2025):
  - access is limited to apps signed with allowlisted certificates
  - consent can cover one session or all future sessions
  - the device must be unlocked to start a session
  - "Regular apps won't be able to discreetly launch and control other apps"

  — [Android Authority](https://www.androidauthority.com/android-computer-control-feature-3603862/)
- A search snippet claimed the API reference also requires the app to hold the current ASSISTANT role, and requires a device allowlist and denylist of target apps. I could not verify this on the pages I fetched.

**AppFunctions (Android 16+)**
- Status: "Experimental", on Android 16 or higher. "An app can call AppFunctions declared inside its own package. Discovering and calling other apps' AppFunctions requires the privileged `EXECUTE_APP_FUNCTIONS` permission, which Android grants only to authorized system assistants." Using AppFunctions with Gemini requires the Connected Apps Platform preview. — [AppFunctions overview](https://developer.android.com/ai/appfunctions)
- `EXECUTE_APP_FUNCTIONS` in android17-release has two definitions, depending on a feature flag:
  - With `app_function_access_api_enabled` on, it is `normal`, but "the application must be on a device allowlist, and its ability to execute functions is subject to user approval".
  - With the flag off, it is `internal|privileged`.

  `EXECUTE_APP_FUNCTIONS_SYSTEM` is `internal|recents|role`. — [android17-release AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml)

### Inferences
- In Option B the assistant role helps only for "user invokes, agent reads the screen and answers", plus launching apps, deep links and DirectActions. It does not give a plan-and-act loop over arbitrary apps.
- AppFunctions is the clean structured path for apps the company controls, such as its own LOB apps. On certified Android, though, *cross-app* calling is limited to system or allowlisted assistants, so an Option B agent can only call functions inside its own package.
- Option A's advantage over B is concrete. A fork can preinstall the agent as a privileged app holding `ACCESS_COMPUTER_CONTROL`, `EXECUTE_APP_FUNCTIONS` and `INJECT_EVENTS`, and make it the default assistant. If the fork also wants GMS certification, CDD 9.1 C-5 requires a consent dialog and a 60-minute session cap even for the fork's own agent.
- There is a middle path: an OEM such as Samsung or Zebra could preload or allowlist a partner's agent in its certified builds. This needs a business deal, not a fork. No public program for this was found.

### Gaps
- Not verified: whether a *non-system* app holding ROLE_ASSISTANT actually receives each role-granted permission listed above.
- Unknown: whether Computer Control is switched on in shipping Android 17 GMS builds, and who maintains the target-app allowlist and denylist.
- Unknown: who maintains the `EXECUTE_APP_FUNCTIONS` "device allowlist" on Android 17, and whether enterprises or OEMs can add entries.

## 4. OEM enterprise SDKs: Samsung Knox, Zebra MX, Honeywell

### Takeaway
OEM SDKs are where Option B gets system-level powers without a fork.

**Samsung Knox:**
- **Input injection:** `RemoteInjection` provides it. Since Android 15 / Knox 3.11 it works only for DO/PO apps, or apps inside a DO/PO-managed environment that the IT admin has authorized (Knox Service Plugin scope "REMOTE CONTROL").
- **Screen capture:** the old `RemoteDesktop` path is deprecated.

**Zebra MX (most permissive):** AccessMgr can grant an app the following, without the user, through admin-configured XML or OEMConfig:
- **Accessibility Service** (MX 15.0+)
- display over other apps (System Alert Window)
- usage stats
- notification access and notification listener
- all dangerous permissions

Zebra's private `com.zebra.eventinjectionservice` and `com.zebra.remotedisplayservice`, which can suppress the MediaProjection prompt, are allowlisted by caller signature. Their APIs appear to be documented only to registered partners.

**Honeywell:** I found no public documentation of equivalent APIs.

### Cited Findings
**Samsung Knox SDK**
- Remote control has two parts: viewing the screen in real time, and "injecting finger, keyboard, and mouse events".
  - `RemoteInjection` (`com.samsung.android.knox.remotecontrol`) handles key, touch and trackball events.
  - Remote viewing uses a native C library that reads screen content "through SurfaceFlinger"; it "was deprecated in API level 35 with Knox SDK v3.8".
  - Permission: `com.samsung.android.knox.permission.KNOX_REMOTE_CONTROL`. The page tells developers to get Partner status and a **KPE Premium Development** license.
  - The native libraries run on ARM only. DeX and work-profile support arrived in Knox 3.4.1.

  — [Knox remote control](https://docs.samsungknox.com/dev/knox-sdk/features/mdm-providers/device-management/remote-control/remote-control)
- The license-permissions table ("Prior to Knox 3.7.1") lists `KNOX_REMOTE_CONTROL` under **Standard**: "remote injection of key/motion events and display capture or streaming". `KNOX_APP_MGMT` (install, uninstall, enable, disable) and `KNOX_KIOSK_MODE` are also Standard. This conflicts with the remote-control page's Premium wording. — [Knox license permissions](https://docs.samsungknox.com/dev/knox-sdk/introduction/license-permissions/)
- `KNOX_REMOTE_CONTROL` has signature protection level (snippet). — [RemoteInjection reference](https://docs.samsungknox.com/devref/knox-sdk/reference/com/samsung/android/knox/remotecontrol/RemoteInjection.html)
- Restrictions from Android 15 / Knox 3.11 (page updated 20 Oct 2025):
  - Device-Admin-only apps lose many methods, e.g. ApplicationPolicy install/uninstall, startApp and stopApp, and some Firewall methods.
  - All methods of `RemoteDesktop` and `RemoteInjection` "will only be accessible to apps running as the DO or PO, or apps running within a DO or PO-managed environment, with authorization from the IT admin".

  — [Knox restricted methods](https://docs.samsungknox.com/dev/knox-sdk/api-reference/restricted-api-methods/)
- How the admin authorizes an app (updated 24 Sep 2025):
  1. In Knox Service Plugin, set "Enable device policy controls", "Enable application management controls" and "Enable Add applications for accessing the Knox SDK" to True.
  2. Add the package (optionally its signature) with Scope "REMOTE CONTROL".

  This covers "fully managed devices and work profiles". — [Knox KBA-1674](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/kbas/kba-1674-how-to-authorize-remote-control-permissions-for-android-15-and-higher/)
- Licensing:
  - The Knox licensing FAQ is internally inconsistent: it calls KPE Premium "a free license" and elsewhere "paid".
  - Development keys "do not apply to commercial deployments".
  - Keys come from the Knox Partner Portal or resellers.

  — [Knox licensing FAQ](https://docs.samsungknox.com/dev/knox-sdk/faq/licensing/)
  - Snippet: from 29 Jul 2026 the portal no longer issues new KPE Standard keys, and the free KPE Premium license covers Standard features. — [Knox Developer Portal updates](https://docs.samsungknox.com/dev/fundamentals/knox-developer-portal-updates/)
- Accessibility:
  - I found no Knox SDK API that silently *enables* an accessibility service.
  - Knox Manage has a KBA on letting accessibility services run in Multi-App Kiosk "without user interaction"; its steps could not be retrieved. — [Knox Manage KBA-402](https://docs.samsungknox.com/admin/knox-manage/kbas/kba-402-how-to-allow-accessibility-services-to-run-in-multi-app-kiosk-mode/)
  - Splashtop says that on personally owned Samsung devices on Android 15, accessibility must be granted manually (snippet). — [Splashtop](https://support-splashtopbusiness.splashtop.com/hc/en-us/articles/36971335286299-Enable-remote-control-for-Android-15-Samsung-devices-via-OEMconfig)
- Snippet from an MDM vendor forum: input injection is blocked on Knox devices on Android 15 that are enrolled in the older Device Admin ("Generic") mode. — [Hexnode forum](https://www.hexnode.com/forums/topic/remote-control-not-working-on-knox-devices/)

**Zebra MX / StageNow / OEMConfig**
- AccessMgr "Permission Access" can Allow, Deny, leave to the user, or Verify each of these:

  | Permission | MX version | Android API |
  |---|---|---|
  | Access Notifications | MX 10.0+ | API 27+ |
  | Package Usage Stats | MX 10.0+ | API 27+ |
  | System Alert Window | MX 10.0+ | API 27+ |
  | Get AppOps Stats | MX 10.0+ | API 27+ |
  | Battery Stats | MX 10.0+ | API 27+ |
  | Manage External Storage | MX 10.4+ | API 30+ |
  | Bind Notification Listener | MX 11.5+ | API 30+ |
  | Read Logs (Zebra-signed apps only) | MX 11.9+ | API 30+ |
  | All Dangerous Permissions | MX 13.1+ | API 30+ |
  | Access RxLogger | MX 14.1+ | API 33+ |
  | Schedule Exact Alarm | MX 14.2+ | API 33+ |
  | Write Settings | MX 14.2+ | API 33+ |
  | **Accessibility Service** (needs `ApplicationClassName` of the AccessibilityService) | MX 15.0+ | not stated |

  - Non-DO apps can receive accessibility access only on MX 15.3.0.10+.
  - Pre-granting before the app is installed needs Android 10+. Grants last until revoked, uninstall, or an enterprise or factory reset.
  - `ServiceAccessAction` (MX 8.3+) allows binding and callers per service, checked by caller signature.
  - The page does not mention screen capture.

  — [Zebra AccessMgr](https://techdocs.zebra.com/mx/accessmgr/)
- TeamViewer's unattended remote control on Zebra (page modified 7 Aug 2026):
  - It allows `com.zebra.eventinjectionservice` and `com.zebra.remotedisplayservice` for the TeamViewer package and signature, through AccessMgr XML (`ServiceAccessAction`, `CallerPackageName`, `CallerSignature`) or OEMConfig "Service Access Configuration".
  - Requires MX 10.0+.
  - Control then works "without any interaction with the end-user".

  — [TeamViewer KB: Zebra unattended](https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-classic/mobile/android/allow-the-remote-control-of-zebra-devices-via-unattended-access/)
- In Zebra's forum, a Zebra engineer said the Remote Display Service "provides an API to turn on/off Media projection pop up without needing acknowledgement from the end user". The post is several years old; dates are only relative.
  - The documentation needed registration.
  - About three months ago, a developer reported having no access to the Event Injection Service AIDL interface.

  — [Zebra developer forum 25688](https://developer.zebra.com/forum/25688)
- Snippets from other vendors:
  - LogMeIn Resolve grants SYSTEM_ALERT_WINDOW through MX (Android 8+, MX 8.3+) and uses OEMConfig on Android 11+. — [LogMeIn Resolve](https://support.logmein.com/resolve/help/how-do-i-set-up-zebra-unattended-support)
  - Zebra's blog says MX 13.1 added pre-granting all dangerous permissions for an app. — [Zebra blog](https://developer.zebra.com/blog/auto-grant-android-dangerous-permissions-zebra-devices)

**Honeywell**
- The Honeywell Mobility SDK "supplements the Android SDK to provide run-time control of Honeywell computers" (snippet). I found no public documentation of input injection, screen-capture consent bypass or accessibility grants. — [Honeywell Mobility SDK](https://automation.honeywell.com/us/en/software/productivity-solutions/enabling-software/mobility-sdk-android)
- MDM vendors claim remote control on all Honeywell models when the agent is Device Owner, without describing how (snippet). — [ManageEngine](https://www.manageengine.com/mobile-device-management/articles/honeywell-mdm.html)

### Inferences
- **Zebra fleets come closest to fork-level capability under Option B.** In principle MX can grant an agent accessibility, overlay, usage stats and all runtime permissions with no user step, and allowlist it for event injection and prompt-free remote display. The partner-gated AIDL for the two Zebra services is the main hurdle.
- **Samsung fleets:** On fully managed devices, Knox gives input injection once the IT admin authorizes the app in Knox Service Plugin. Screen-reading would come from MediaProjection (prompt each session) or accessibility (one-time enable), because RemoteDesktop is deprecated.
- **Other OEMs:** Without published APIs, an agent falls back to stock Android, meaning accessibility plus MediaProjection with user taps.
- An Option B agent would need a separate backend per OEM (stock, Knox and MX at least) and partner agreements with each OEM. That fragmentation cost is the price of avoiding a fork.

### Gaps
- Not found: Samsung's current, non-deprecated route for prompt-free screen capture in remote control on Android 15–17.
- Zebra's Event Injection and Remote Display Service API reference is not public. I could not confirm which MX version the MediaProjection-prompt suppression needs, or whether it works on Android 15–17.
- Not explicit: whether AccessMgr "Accessibility Service: Allow" actually binds and turns on the service, or only pre-approves it and hides the restriction.
- No public documentation found for Honeywell, Datalogic, Urovo or other rugged OEMs.
- Knox license tier for `KNOX_REMOTE_CONTROL` (Standard vs Premium), and whether Samsung must approve partners, is inconsistent across Samsung pages.

## 5. Remote-support precedent (TeamViewer, SOTI, Intune Remote Help, etc.): the practical ceiling for Option B

### Takeaway
Commercial remote-control tools on managed Android work at three levels:
1. **OEM-privileged** (Knox RemoteInjection, Zebra Event Injection plus Remote Display, OEM-specific add-ons or plugins): unattended control with no user taps.
2. **Generic Android Enterprise** (no OEM help): the user enables the vendor's accessibility service once per device and accepts a screen-recording prompt every session.
3. **Work profile only:** view-only.

An Option B agent faces the same ceiling as these tools.

### Cited Findings
- **TeamViewer:** the Universal add-on is the fallback when a device has no manufacturer add-on. The user turns on the add-on's accessibility service; Android 7+ is required. Unattended access is not available because the app "always asks the end user for confirmation" (snippet). The standard setup is QuickSupport or Host plus a manufacturer-specific add-on, and "not all Android device manufacturers are/were compatible" (snippet). Page modified 28 Aug 2025. — [TeamViewer Universal add-on](https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-classic/mobile/android/universal-add-on-for-android/)
- **TeamViewer on Zebra:** unattended control works through `com.zebra.eventinjectionservice` and `com.zebra.remotedisplayservice`, enabled by the admin with AccessMgr or OEMConfig (MX 10.0+). — [TeamViewer KB: Zebra unattended](https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-classic/mobile/android/allow-the-remote-control-of-zebra-devices-via-unattended-access/)
- **SOTI MobiControl without an OEM plugin** (Oct 2021):
  - The admin sends `enforce_rcaccessibility 1`, then a "pending action requires device user interaction" to enable accessibility.
  - The "Device User must accept the 'Recording or Casting with MobiControl' prompt for each RC session to begin".
  - Only devices enrolled as Android Enterprise Work Managed are supported.
  - OEM capabilities or plugins give remote control "through special privileges", but not every OEM offers them.

  — [SOTI KB](https://pulse.soti.net/kb/remote-control-support-on-android-enterprise-without-requiring-oem-specific-capabilities-or-oem-specific-plugin/)
- **SOTI plugins and modes** (snippets):
  - The Android Enterprise plugin "allow[s] for advanced capabilities such as remote control, silent granting of most required system permissions…". — [SOTI help: remote control plugin](https://soti.net/mc/help/v15.6/en/console/troubleshooting/remotecontrol/remote_controlling_plugin.html)
  - Zebra devices on Android 8.1+ no longer need the plugin. — [SOTI: AE plugin and Zebra](https://pulse.soti.net/support/soti-mobicontrol/articles/ka2OF0000001s81YAA)
  - Work Profile devices can only be viewed remotely.
- **Microsoft Intune Remote Help (Android):** "Unattended control" lets helpers connect without the user accepting each time, but "requires the Android device to be enrolled in Intune as an Android Enterprise dedicated device". Page updated 17 Nov 2026. — [Intune Remote Help](https://learn.microsoft.com/en-us/mem/intune-service/fundamentals/remote-help-android)
  - Snippet: on Zebra this needs MX 9.3+ and OEMConfig grants, and on Android 11 an allowed service `com.zebra.remotedisplayservice`.
- **Samsung's own position:** "only Samsung Knox devices provide secure, built-in remote control of devices without requiring third-party solutions". — [Knox remote control](https://docs.samsungknox.com/dev/knox-sdk/features/mdm-providers/device-management/remote-control/remote-control)

### Inferences

**Overall ceiling matrix for Option B (synthesis; sources are in sections 1–4):**

| Capability | Agent app alone (Play / private / sideloaded) | + Device Owner / AMAPI (stock certified) | + Samsung Knox (DO/PO, KSP-authorized) | + Zebra MX (AccessMgr / OEMConfig) | Option A fork (contrast) |
|---|---|---|---|---|---|
| Silent install, update, uninstall | No | **Yes** (PackageInstaller, DO) | Yes (KNOX_APP_MGMT) | Yes | Yes |
| Grant runtime permissions | No | **Yes**; sensor grants allowed unless opted out at provisioning | Yes | Yes (MX 13.1 "All Dangerous") | Yes |
| Special app-ops (overlay, usage, notification listener) | User toggles | **No** DPM API | Not found | **Yes** (AccessMgr) | Yes |
| Turn on an accessibility service | User toggle; possibly restricted-settings gate | **No** (allowlist only; secure-settings allowlist excludes it) | No API found | **Yes**, MX 15.0+ (exact behaviour unconfirmed) | Yes (privileged / `WRITE_SECURE_SETTINGS`) |
| Read other apps' UI | Accessibility tree, once enabled (data-sensitive views hidden) | Same | Same | Same | Same, plus full system access |
| Inject taps and typing into other apps | Accessibility gestures and actions only | Same, plus default IME for typing | **Yes** (RemoteInjection) | **Yes** (Event Injection Service, signature-allowlisted, partner docs) | Yes (`INJECT_EVENTS` / Computer Control) |
| Screen pixels without a per-session prompt | Accessibility `takeScreenshot` (not secure windows, rate-limited); MediaProjection prompts every session | Same; no DO bypass | RemoteDesktop deprecated; current path not found | **Yes** (Remote Display Service turns the prompt off) | Yes |
| Hold ROLE_ASSISTANT | User must pick it in Settings (not requestable) | **No** DPM/AMAPI API | Not found | Not found | Yes (preinstalled default) |
| Computer Control / cross-app AppFunctions | **No** (privileged / known-signer / system assistants only) | No | No (unless Samsung preloads the agent) | No (unless Zebra preloads the agent) | Yes; CDD consent rules apply if certified |
| Kiosk / lock task, HOME, defaults | No | **Yes** (lock task, HOME, dialer/SMS; more defaults on Android 16+ via AMAPI) | Yes (KNOX_KIOSK_MODE) | Yes | Yes |
| Exemption from background limits / user control | No | **Yes** (AMAPI roles on Android 14+) | Yes | Yes | Yes |

- Remote-support vendors show the practical ceiling of Option B: fully unattended read-and-act works only where the OEM grants privilege (Zebra, Samsung, maybe others through signed add-ons). On generic certified Android, at least one manual accessibility enable per device is needed, and pixel capture prompts every session. Agents that read the accessibility tree and take accessibility screenshots can avoid the per-session prompt but stay inside accessibility's limits.
- Option B's ceiling is per-OEM. On Zebra it comes close to a fork. On Samsung it reaches input injection plus a one-time accessibility enable. Elsewhere it is "accessibility once, plus the Play-policy question". Google's dedicated agent APIs (Computer Control, cross-app AppFunctions) are closed to Option B by permission design.

### Gaps
- I did not fetch a primary source on how TeamViewer manufacturer add-ons or SOTI OEM plugins get their privileges. They are commonly described as signed with the OEM's platform key or using OEM-granted signature permissions. Treat that as unverified.
- I found no public figures on how many frontline fleets run Zebra or Samsung versus other OEMs, which decides how much of a customer base the privileged paths reach.
- Not checked: whether Android 17 Advanced Protection, if an admin enables it, would also block the Zebra or Knox paths.
