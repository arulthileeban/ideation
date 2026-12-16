# System-only Android agent hooks: what owning the OS image unlocks (as of 16 Dec 2026)

Scope: the delta between (a) an AI agent shipped as the privileged, platform-signed system assistant in a custom AOSP build and (b) any installable app on certified Android, including a user-chosen assistant. Device Owner, accessibility and OEM SDKs are covered by another researcher.

Version basis, read before using any protection level below:
- Protection levels come from the `AndroidManifest.xml` of the `android` package on LineageOS branch `lineage-23.2`, an Android 16 QPR2 code base (late 2025). LineageOS can carry small changes. This is the newest full manifest that could be read in this session. The googlesource gitiles view of AOSP `main` truncates at about 150k characters, so it could not be read.
- Android 17 (API 37, codename "CINNAMON_BUN" in the docs) behaviour comes only from the public developer reference pages. Hidden (non-SDK) permissions added in Android 17 could not be checked in Android 17 source.
- "Verified" means seen on a fetched primary page. Anything else is labelled.

## Q1. Master list: system-only agent hooks (permission, protection level, can an OS builder grant it, usefulness)

### Takeaway
About 20 framework permissions useful to an agent cannot be held by any store-installed app. They cover background UI automation on virtual displays, raw input injection, consent-free and FLAG_SECURE-bypassing screen capture, task and display control, keyguard control, always-on hotword, continuous screen-content capture and on-device intelligence services. Whoever owns the platform key, the priv-app allowlists and the framework resource overlays can grant every one of them to their own agent. On a certified GMS build, the two newest agent APIs (Computer Control and cross-app AppFunctions) also depend on allowlists that, from the documentation, the device maker may only tighten, not widen.

### Cited Findings

Protection-level meanings:
- `signature`: granted only if the requester is signed with the same certificate as the app that declared the permission. For framework permissions that is the declaring `android` package, signed with the platform key; that last point is an inference, since the page defines the term generically. `knownSigner`: granted only if the requester's certificate is in an allowed-certificate list. Both are granted "without notifying the user or asking for the user's explicit approval." `signatureOrSystem` is the old synonym for `signature|privileged`. — [permission element doc](https://developer.android.com/guide/topics/manifest/permission-element)
- `privileged` grants require the app to be "preinstalled in the privileged path(s) of the system image" and "within the subset of the explicitly whitelisted permissions for each app" (CDD 9.1 [C-0-2]). — [CDD 9.1 Permissions (main branch)](https://android.googlesource.com/platform/compatibility/cdd/+/refs/heads/main/9_security-model/9_1_permissions.md)

Hook table. Unless another source is given, the protection levels come from the [LineageOS 23.2 / Android 16 QPR2 framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml). The "OS builder can grant?" and "Usefulness" columns are this researcher's assessment, not a source statement.

| Hook / permission | Protection level (source) | What it gives an agent | OS builder can grant to own agent? | Usefulness for frontline LOB apps (opinion) |
|---|---|---|---|---|
| `ACCESS_COMPUTER_CONTROL` (Computer Control / UI automation) | `internal|knownSigner`, `knownCerts="@array/config_accessComputerControlKnownSigners"`, feature flag `android.companion.virtualdevice.flags.computer_control_access`; `@hide` | Runs target apps on a trusted background virtual display; the agent gets screen frames and injects taps, swipes and text ([Computer Control guide](https://developer.android.com/ai/computer-control)) | Yes on a custom build: the cert list is a framework resource array. Also requires ASSISTANT role, the "agent allowlist" and per-app user consent ([VirtualDeviceManager](https://developer.android.com/reference/android/companion/virtual/VirtualDeviceManager)) | Very high. Automates LOB apps with zero app changes, in the background, with a hand-off to the user |
| `EXECUTE_APP_FUNCTIONS` (call other apps' AppFunctions) | `normal` + device allowlist + user approval when flag `android.permission.flags.app_function_access_api_enabled` is on; `internal|privileged` ("only granted to privileged system apps") when the flag is off | Structured, schema-typed calls into other apps' declared functions | Yes: as a privileged app on the allowlist (flag off), or by controlling the device allowlist (flag on) | High for in-house apps the company can instrument; low for third-party LOB apps with no AppFunctions |
| `EXECUTE_APP_FUNCTIONS_SYSTEM`, `DISCOVER_APP_FUNCTIONS` (Android 17, API 37) | Hidden; level not verified ([AppFunctionManager ref](https://developer.android.com/reference/android/app/appfunctions/AppFunctionManager)) | Execute or discover other apps' functions (system variant) | Probably yes (inference: hidden `_SYSTEM` permissions are normally signature/privileged) | High (same as above) |
| `MANAGE_APP_FUNCTION_ACCESS` | `signature|installer` (flag `app_function_access_api_enabled`) | Manage which agents may call which apps' functions | Yes (platform-signed) | Medium (policy plane for the agent) |
| `EXECUTE_APP_ACTION` | `internal|role`: "only granted to the Assistant application selected by the user" ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)) | Act inside apps on the user's behalf | Not system-only: follows the ASSISTANT role | Unknown (API surface not documented) |
| `INJECT_EVENTS` | `signature`; `@SystemApi @hide` | Inject key, touch and trackball events into any window system-wide | Yes: sign the agent (or a small broker) with the platform key | High: fast, deterministic input without accessibility gestures |
| `READ_FRAME_BUFFER` | `signature|recents` (legacy, `@removed`); `signature|recents|role` behind flag `com.android.graphics.surfaceflinger.flags.readback_screenshot` | Screenshots of the whole display with no MediaProjection consent | Yes (platform key, or make the agent the recents component; the recents route is an inference) | High: continuous perception without a consent prompt or the cast indicator |
| `CAPTURE_BLACKOUT_CONTENT` | `signature` | Capture secure layers normally blacked out in screenshots (FLAG_SECURE content) | Yes (platform key) | Medium. Some LOB apps set FLAG_SECURE, but this hook carries high risk |
| `CAPTURE_VIDEO_OUTPUT` / `CAPTURE_SECURE_VIDEO_OUTPUT` | `signature` / `signature|role`; both `@hide @removed` | Mirror the display, including secure content, to a virtual display or surface | Yes | Medium (legacy; superseded by virtual-display routes) |
| `MANAGE_MEDIA_PROJECTION` | `signature` | Manage screen-projection sessions (system side of the consent flow) | Yes | Medium |
| `MANAGE_ACTIVITY_TASKS` | `signature|recents`; `@SystemApi @hide` ("create/manage/remove tasks") | Start, move and remove tasks and stacks across displays; orchestrate the app being driven | Yes | High for multi-app workflows |
| `REAL_GET_TASKS`, `INTERACT_ACROSS_USERS_FULL` | Not verified this session (see Gaps) | Full recent-task list; act across users and profiles | Presumably yes | Medium |
| `CREATE_VIRTUAL_DEVICE` | `internal|role`; `@SystemApi @hide` | Create virtual devices and displays and virtual input on them (the substrate under Computer Control) | Yes, by assigning the role (inference: role definitions live in the PermissionController the builder ships) | High (build your own background-automation display) |
| `ADD_TRUSTED_DISPLAY` | `signature|role` | Create trusted virtual displays (system decorations, IME, focus) | Yes | Medium–high |
| `STATUS_BAR_SERVICE` | `signature|recents` (SystemUI only); `STATUS_BAR` "Not for use by third-party applications" ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)) | Be or control the status bar; disable the shade | Yes | Low–medium (kiosk-style UX) |
| `CONTROL_KEYGUARD` | `signature` | Control the lock screen | Yes | Medium (unattended workflows; high risk) |
| `WRITE_SECURE_SETTINGS` | "Not for use by third-party applications" ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)) | Change secure settings, e.g. enable accessibility services or default components | Yes | Medium |
| `BIND_CONTENT_CAPTURE_SERVICE` / `MANAGE_CONTENT_CAPTURE` | `signature` / `signature`; "This is not a third-party API (intended for OEMs and system apps)" | Be the system ContentCaptureService: an ongoing feed of on-screen view content from apps | Yes (builder picks the service) | High for passive context ("what is the worker looking at"); privacy-heavy |
| `USE_ON_DEVICE_INTELLIGENCE` | `signature|privileged`; `@SystemApi @hide` | Use the platform on-device intelligence (model-hosting) service | Yes | Medium (local inference plumbing) |
| `CAPTURE_AUDIO_HOTWORD` | `signature|privileged|role` | Capture audio for hotword detection | Yes | Medium–high (hands-free "hey agent" for gloved or busy workers) |
| `MANAGE_HOTWORD_DETECTION` | `internal|preinstalled` | Manage the sandboxed hotword and visual-query detection services | Yes (any preinstalled app) | Medium–high (same) |
| `MANAGE_VOICE_KEYPHRASES` | `signature|privileged` ("Intended for OEM and system apps") | Enrol always-on keyphrases | Yes | Medium |
| `ACCESS_VOICE_INTERACTION_SERVICE` | `signature` | Talk to the active VoiceInteractionService | Yes | Low |
| `CAPTURE_AUDIO_OUTPUT` / `CAPTURE_MEDIA_OUTPUT` | `signature|privileged|role` | Capture other apps' audio output | Yes | Low–medium |
| `MANAGE_ASSISTANT_AUDIO` | `signature|preinstalled|role|appop` ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)) | Routing, mode and volume of the Assistant audio stream (new Android 17 Assistant stream, see [Android 17 features](https://developer.android.com/about/versions/17/features)) | Yes | Low–medium |
| System roles (`SYSTEM_UI_INTELLIGENCE`, `SYSTEM_TEXT_INTELLIGENCE`, `SYSTEM_VISUAL_INTELLIGENCE`, `SYSTEM_NOTIFICATION_INTELLIGENCE`, `SYSTEM_AUDIO_INTELLIGENCE`, `SYSTEM_SETTINGS_INTELLIGENCE`, …) | Roles; several are "Only OEMs can grant this role"; SYSTEM_UI_INTELLIGENCE requires "a preinstalled service" ([Android roles](https://source.android.com/docs/core/permissions/android-roles)) | Bundles of the permissions above, wired into SystemUI and notification surfaces | Yes (builder sets default holders) | High (OS-level "intelligence" slots) |

Other public-reference facts:
- `BIND_VOICE_INTERACTION`, `BIND_ACCESSIBILITY_SERVICE` and `BIND_APP_FUNCTION_SERVICE` are `signature`. They exist so that only the system can bind to the service; they are not caller privileges. — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- `MANAGE_DEVICE_POLICY_APP_FUNCTIONS` ("manage policy related to AppFunctions") and `MANAGE_DEVICE_POLICY_ASSIST_CONTENT` ("sending assist content to a privileged app such as the Assistant app") are `internal|role`, for the DEVICE_POLICY_MANAGEMENT role. A Device Owner can therefore govern AppFunctions and assist content, but cannot call them. — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)

### Inferences
- The table splits into two tiers. Tier 1 needs only the system image: the platform key, priv-app placement and allowlists, and framework overlays (`INJECT_EVENTS`, `READ_FRAME_BUFFER`, `CAPTURE_BLACKOUT_CONTENT`, `MANAGE_ACTIVITY_TASKS`, content capture, hotword). Tier 2 also needs a policy allowlist that, on certified devices, appears to sit outside the OEM's sole control (Computer Control's "agent allowlist" and target-app allowlist; the AppFunctions "device allowlist"). An AI-open fork unlocks Tier 1 completely. It unlocks Tier 2 only because a non-certified build is not bound by the CDD-style rules that forbid widening those allowlists (see Q3).
- For frontline LOB apps the most valuable hooks are, in order: Computer Control or a home-built equivalent (`CREATE_VIRTUAL_DEVICE` + `INJECT_EVENTS` + `READ_FRAME_BUFFER` + `MANAGE_ACTIVITY_TASKS`), content capture for passive context, then hotword. AppFunctions matters mainly for the operator's own apps.

### Gaps
- `REAL_GET_TASKS` and `INTERACT_ACROSS_USERS_FULL` were not in the manifest chunks read (the 0–200k region was not read). Commonly cited as `signature|privileged` and `signature|installer|role`, but unverified here.
- The Android 17 / 17 QPR2 framework manifest was not read. Levels for `EXECUTE_APP_FUNCTIONS_SYSTEM`, `DISCOVER_APP_FUNCTIONS` and any Android 17 change to `ACCESS_COMPUTER_CONTROL` are unverified.
- The default ContentCaptureService config key and where the agent allowlists are stored were not checked in source.

## Q2. AppFunctions: caller permission, protection level, status, grantability on a custom AOSP build, adoption

### Takeaway
Confirmed with nuance. Calling other apps' AppFunctions needs `android.permission.EXECUTE_APP_FUNCTIONS`. Google's docs call it a "privileged" permission that "Android grants only to authorized system assistants". In current code it is declared two ways. With the access-API flag on, it is `normal` but gated by a device allowlist and per-caller user approval. With the flag off (original Android 16 behaviour), it is `internal|privileged`. Android 17 (API 37) adds `EXECUTE_APP_FUNCTIONS_SYSTEM` and `DISCOVER_APP_FUNCTIONS`. AppFunctions is still labelled an "experimental preview", and no public count of apps that expose AppFunctions exists.

### Cited Findings
- "**Experimental:** AppFunctions is in an experimental preview as we refine the API surface, and is subject to change." AppFunctions is "an Android platform API with an accompanying Jetpack library" and is "available on devices running Android 16 or higher." — [AppFunctions overview](https://developer.android.com/ai/appfunctions)
- "Callers must have the `EXECUTE_APP_FUNCTIONS` permission to discover and execute AppFunctions." FAQ: "An app can call AppFunctions declared inside its own package. Discovering and calling other apps' AppFunctions requires the privileged `EXECUTE_APP_FUNCTIONS` permission, which Android grants only to authorized system assistants." — [AppFunctions overview](https://developer.android.com/ai/appfunctions)
- To use AppFunctions with Gemini, developers must register in Google Connected Console via the "Connected Apps Platform developer preview". Until published, "only the testers on your connected app's tester list can use it." — [AppFunctions overview](https://developer.android.com/ai/appfunctions)
- Current public reference for `EXECUTE_APP_FUNCTIONS`: "Note that allowlist checks for AppFunctions API access are enforced at runtime. Depending on the metadata in the allowlist, further requirements may apply." Protection level: normal. — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- Framework manifest (Android 16 QPR2 base), first declaration (flag `android.permission.flags.app_function_access_api_enabled` on): "the application must be on a device allowlist, and its ability to execute functions is subject to user approval or disapproval," `protectionLevel="normal"`. Second declaration (flag off): "This permission is currently only granted to privileged system apps," `protectionLevel="internal|privileged"`. `MANAGE_APP_FUNCTION_ACCESS` is `signature|installer`. — [LineageOS 23.2 framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- `executeAppFunction`: "To execute functions defined in another component, the caller must have the `Manifest.permission.EXECUTE_APP_FUNCTIONS` or `android.permission.EXECUTE_APP_FUNCTIONS_SYSTEM` permissions." `searchAppFunctions` allows cross-package search "when holding either the `android.permission.EXECUTE_APP_FUNCTIONS_SYSTEM` or `android.permission.DISCOVER_APP_FUNCTIONS` permission on API level 37 and above." — [AppFunctionManager reference](https://developer.android.com/reference/android/app/appfunctions/AppFunctionManager)
- User control: under `PROPERTY_SUPPORT_APP_FUNCTION_USER_CONTROL`, if an app opts in, "the system will no longer automatically grant 'always allow' access to the caller at package installation time". If it doesn't, the system grants "always allow" by default, but "users can still manually adjust the permission in system settings". The property "will stop being respected in a future Android release." — [AppFunctionManager reference](https://developer.android.com/reference/android/app/appfunctions/AppFunctionManager)
- Newer API surface includes `AppInteractionSession`-scoped execution, runtime `registerAppFunction` from Activity or Service contexts, and `observeAppFunctions`. — [AppFunctionManager reference](https://developer.android.com/reference/android/app/appfunctions/AppFunctionManager)
- Developer-visible permission `EXECUTE_APP_ACTION` is `internal|role`: "For now, this permission is only granted to the Assistant application selected by the user." — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- An earlier Android 16 development commit reportedly granted `EXECUTE_APP_FUNCTIONS` to "system / preloaded apps in the Assistant role" and `EXECUTE_APP_FUNCTIONS_TRUSTED` to "System UI Intelligence apps (non opt-out able)". Seen only in a search-result summary of an /e/OS mirror commit, not fetched. — [/e/OS framework commit (search summary)](https://gitlab.e.foundation/e/os/android_frameworks_base/-/commit/81f6afd3911254d3c2ce6f86e32c6c24b856b8cb)
- Adoption: Google says "Through AppFunctions, Gemini can already automate tasks across app categories like Calendar, Notes, and Tasks, on devices from multiple manufacturers," with a Samsung Gallery integration on the Galaxy S26 series. The post calls these "early stage developer capabilities" in "early, beta stages." — [Android Developers Blog, 25 Feb 2026](https://android-developers.googleblog.com/2026/02/the-intelligent-os-making-ai-agents.html)

### Inferences
- On a custom AOSP build the OS owner can make its agent an AppFunctions caller either way. With the flag off: preinstall as priv-app and allowlist `EXECUTE_APP_FUNCTIONS`. With the flag on: control the "device allowlist" and the default user-approval state. On certified GMS devices the allowlist is evidently curated, and Google's FAQ wording ("authorized system assistants") suggests Google decides the authorization. The mechanism is not documented publicly.
- For frontline deployments AppFunctions matters chiefly for first-party LOB apps that the customer or vendor can add `@AppFunctionDeclaration`s to. Third-party LOB vendors (WMS, POS, field service) have no evidence of exposing AppFunctions as of Dec 2026.

### Gaps
- No public count of apps exposing AppFunctions was found. Google gives only categories (Calendar, Notes, Tasks; Samsung Gallery).
- Where the "device allowlist" lives (DeviceConfig, Play services or a mainline module) and who signs it was not found.
- Exact protection levels of `EXECUTE_APP_FUNCTIONS_SYSTEM` and `DISCOVER_APP_FUNCTIONS` (Android 17) are unverified.

## Q3. Google's UI-automation framework: AOSP platform API, Google-only component, or both? Can a third-party system assistant on an AOSP build use it?

### Takeaway
Both. The automation substrate is a platform feature named "Android Computer Control", built into VirtualDeviceManager. It is gated by `ACCESS_COMPUTER_CONTROL` (`internal|knownSigner`), ASSISTANT-role holding, an agent allowlist, a target-app allowlist and denylist, and per-app user consent. The intelligence that reads screens and decides actions is Gemini's and is Google-only. The docs restrict it to "OEM-preloaded" assistants. CDD-style rules let a compatible device only shrink the allowlists. So on certified Android a non-Google OEM-preloaded agent could in principle qualify, but cannot add arbitrary LOB target apps. A non-certified AOSP fork can configure the cert list itself; whether all required pieces ship in AOSP is unverified.

### Cited Findings
- Blog (confirms the established point): Google is "developing a UI automation framework for AI agents and assistants to intelligently execute generic tasks on users' installed apps." Developers "get agentic reach with zero code." "This is the platform doing the heavy lifting," yet it is "Launching as a beta feature in the Gemini app" as "an early preview on the Galaxy S26 series and select Pixel 10 devices," initially for a "curated selection of apps in the food delivery, grocery, and rideshare categories in the US and Korea." "In Android 17, we're looking to broaden these capabilities to reach even more users, developers, and device manufacturers." Author: Matthew McCullough, 25 Feb 2026. — [Android Developers Blog](https://android-developers.googleblog.com/2026/02/the-intelligent-os-making-ai-agents.html)
- "The Android Computer Control framework allows OEM-preloaded AI assistants to perform task automation on selected apps installed on the device." It is a "**Preview**" that "can interact with a limited set of target apps." — [Computer Control guide](https://developer.android.com/ai/computer-control)
- Flow: "An assistant app must have the privileged `ACCESS_COMPUTER_CONTROL` permission." It may request a session "for a set of up to six target apps for sequential execution"; "The system allows one active session at a given time." A system dialog asks for user permission. Then the "system runs target apps on a virtual device, similar to casting," and the assistant can "launch the target app, capture screen content, and simulate user input events including taps, swipes, and text input." The assistant can "hand over control to the user", e.g. "for transaction confirmation". Target apps need no code changes; the assistant navigates "by analyzing screenshots of the target app's UI." — [Computer Control guide](https://developer.android.com/ai/computer-control)
- Device requirements: feature `android.software.activities_on_secondary_displays`, `config_enableVirtualDeviceManager`, "Preload the ComputerControl extensions library `com.android.extensions.computercontrol`", and "Preload the platform application `VirtualDeviceManager`." Devices "MUST only allow applications to use the Computer Controls API if it is listed in the latest version of the agent allowlist." They "MUST NOT allow a Computer Controls Agent to automate any target applications that are not included in the latest version of the allowlist OR are included in the latest version of the Computer Controls denylist OR do not have explicit opt-in user consent." They "MAY remove applications from the Computer Controls allowlist, or MAY add applications to the Computer Controls denylist, provided it results in a more restrictive set of automatable applications." "Only the current ASSISTANT role holder can use ComputerControl." — [VirtualDeviceManager reference](https://developer.android.com/reference/android/companion/virtual/VirtualDeviceManager)
- Framework manifest: `ACCESS_COMPUTER_CONTROL` has `protectionLevel="internal|knownSigner"`, `knownCerts="@array/config_accessComputerControlKnownSigners"`, `featureFlag="android.companion.virtualdevice.flags.computer_control_access"`, `@hide`. — [LineageOS 23.2 framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- Code was first spotted in Android 16 QPR2 Beta 2. "This permission can only be held by apps signed with a digital certificate that has been explicitly allowlisted in the OS," and "only select apps trusted by Google or your device's manufacturer will have access." "Each session involves a single trusted virtual display that hosts the app being automated," with "virtual input devices for sending touch and key events". Consent can cover one session or all future ones, and "the device must first be unlocked for an automation session to be initiated." Secondary source (Mishaal Rahman, 4 Oct 2025, pre-release code). — [Android Authority](https://www.androidauthority.com/android-computer-control-feature-3603862/)
- The Android 17 developer features page lists no Computer Control or AppFunctions items; it covers e.g. a dedicated Assistant volume stream. — [Android 17 features](https://developer.android.com/about/versions/17/features)

### Inferences
- Split of components:
  - Platform: VirtualDeviceManager plus the `computercontrol` extension and the `ACCESS_COMPUTER_CONTROL` permission. All carry `android`/`com.android` namespaces and the framework pieces appear in AOSP-derived trees (LineageOS 23.2).
  - Google-only: Gemini's screen-understanding agent, Google's curated agent and target allowlists, and the Connected Apps console.
- Implication for a fork:
  - An OS builder can overlay `config_accessComputerControlKnownSigners` with its own cert and make its agent the ASSISTANT role holder.
  - If the allowlists are local config, it can also list its customers' LOB apps as targets. That is something a certified OEM cannot do under the "only more restrictive" clause.
  - If the extension library or allowlist plumbing is not in AOSP, the builder can reimplement the same pattern with `CREATE_VIRTUAL_DEVICE`, `ADD_TRUSTED_DISPLAY`, `INJECT_EVENTS` and `MANAGE_ACTIVITY_TASKS`, all grantable on its own image.
- Frontline relevance: the GMS allowlist targets consumer categories (food, grocery, rideshare) in US/Korea. Enterprise LOB apps (scanning, picking, inspections) are unlikely to be on Google's target allowlist soon. That is the clearest capability gap a fork closes.

### Gaps
- Whether `com.android.extensions.computercontrol` and the `VirtualDeviceManager` platform app are published in AOSP source, as opposed to GMS/partner-only, is unverified.
- Who publishes "the latest version of the agent allowlist" and the denylist, and how they reach devices (Play services, mainline, DeviceConfig), was not found.
- Whether Computer Control's screen capture includes FLAG_SECURE windows is not documented on the pages read.
- No CDD (Android 16/17) text on Computer Control was located. The MUST/MAY language above comes from the VirtualDeviceManager API reference.

## Q4. Input and screen: what signature/privileged input and capture permissions give beyond accessibility

### Takeaway
Platform-signed hooks give an agent:
- input injection (`INJECT_EVENTS`, signature);
- consent-free full-screen capture (`READ_FRAME_BUFFER`, signature|recents[|role]);
- capture of secure layers that screenshots normally black out (`CAPTURE_BLACKOUT_CONTENT`, signature);
- task and display orchestration (`MANAGE_ACTIVITY_TASKS`, signature|recents; `CREATE_VIRTUAL_DEVICE`, internal|role; `ADD_TRUSTED_DISPLAY`, signature|role);
- keyguard control (`CONTROL_KEYGUARD`, signature).

Together they allow background, off-screen, consent-prompt-free automation that accessibility does not provide.

### Cited Findings
- `INJECT_EVENTS`: "@SystemApi Allows an application to inject user events (keys, touch, trackball)…", `protectionLevel="signature"`. — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- `READ_FRAME_BUFFER`: "Allows an application to take screen shots and more generally…". Declared as `signature|recents` (legacy, `@removed`), and as `signature|recents|role` behind `com.android.graphics.surfaceflinger.flags.readback_screenshot` (`@SystemApi`). — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- `CAPTURE_BLACKOUT_CONTENT` (`signature`) captures secure layers normally blacked out in screenshots. `MANAGE_MEDIA_PROJECTION` (`signature`) manages media projection sessions. `CONTROL_KEYGUARD` (`signature`) controls the keyguard. `CAPTURE_VIDEO_OUTPUT` is `signature` and `CAPTURE_SECURE_VIDEO_OUTPUT` is `signature|role` (both `@removed`). — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- `MANAGE_ACTIVITY_TASKS`: "@SystemApi @hide Allows an application to create/manage/remove tasks", `signature|recents`. `STATUS_BAR_SERVICE`: `signature|recents`, "Currently used only by SystemUI.apk". — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- `CREATE_VIRTUAL_DEVICE` is `internal|role`; `ADD_TRUSTED_DISPLAY` is `signature|role`. — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- The public API has `DETECT_SCREEN_CAPTURE` (normal), which lets apps "get notified when a screen capture of its windows is attempted". — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- Computer Control runs target apps "in a secure background virtual display", so automation happens off the user's visible screen. — [Computer Control guide](https://developer.android.com/ai/computer-control)
- An earlier Google prototype used "the MediaProjection API for screen recording and the Accessibility API for screen input"; Computer Control replaces that with a trusted virtual display and virtual input devices (secondary). — [Android Authority](https://www.androidauthority.com/android-computer-control-feature-3603862/)

### Inferences
These comparisons are opinion, not sourced in this session; cross-check with the accessibility researcher's notes.
- Speed and reliability: injecting events through the input system avoids the gesture-dispatch model accessibility services use. Consent-free framebuffer reads avoid MediaProjection prompts and session tear-downs. Both reduce latency and flakiness in long LOB workflows.
- Background operation: with virtual devices and displays plus `MANAGE_ACTIVITY_TASKS`, an agent can drive an app on a hidden display while the worker uses the phone. Accessibility acts on what is on the visible screen.
- Secure windows: `CAPTURE_BLACKOUT_CONTENT` is the only listed route to FLAG_SECURE pixels. Holding it defeats app-chosen protections; a containment design should not ship it to the agent process.
- Lock screen: `CONTROL_KEYGUARD` would allow unattended operation through the keyguard. Google's own Computer Control requires the device to be unlocked (per Android Authority). That is a signal that Google treats lock-screen automation as out of bounds.
- Detection: target apps can use `DETECT_SCREEN_CAPTURE`, and possibly virtual-display or input-source checks, to notice automation. Whether system-level capture triggers this callback was not verified.

### Gaps
- The FLAG_SECURE and lock-screen behaviour of AccessibilityService (screenshots, node trees) was not re-verified here; it belongs to the accessibility researcher.
- Whether `READ_FRAME_BUFFER` captures trigger `DETECT_SCREEN_CAPTURE` callbacks in target apps is unknown.
- No primary benchmark of injection latency compared with accessibility gestures was found.

## Q5. Assistant role internals: what a system-image assistant gets beyond a user-chosen third-party assistant

### Takeaway
A user-chosen assistant (ASSISTANT role, VoiceInteractionService) gets assist invocation, `AssistStructure` and a screenshot when invoked, plus role-granted permissions such as `EXECUTE_APP_ACTION`. In Android 17 it also needs `READ_ASSIST_STRUCTURE_SCREEN_CONTENT` (normal) for screen content when invoked by hotword or the system. A preinstalled, privileged ASSISTANT gets more:
- always-on hotword (`CAPTURE_AUDIO_HOTWORD`, `MANAGE_HOTWORD_DETECTION`, `MANAGE_VOICE_KEYPHRASES`);
- Computer Control eligibility ("OEM-preloaded");
- cross-app AppFunctions ("authorized system assistants");
- Assistant audio control;
- the option of also holding system intelligence roles and content capture.

### Cited Findings
- ASSISTANT role requirements: an assist activity, or "an always-on voice interaction service gated by BIND_VOICE_INTERACTION". System intelligence roles exist, e.g. SYSTEM_UI_INTELLIGENCE (requires "a preinstalled service"), and several roles say "Only OEMs can grant this role to the app." The page references Android 17 QPR2 behaviour. — [Android roles](https://source.android.com/docs/core/permissions/android-roles)
- `READ_ASSIST_STRUCTURE_SCREEN_CONTENT` (normal). Beginning with Android C / CINNAMON_BUN (Android 17), "This permission is required by any VoiceInteractionService that wishes to receive screen content in the AssistStructure when the assistant's VoiceInteractionService is invoked either via hotword detection or from the system. If this permission is not held, the AssistStructure will only obtain window data and will omit any screen content." — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- `EXECUTE_APP_ACTION` is `internal|role`, "only granted to the Assistant application selected by the user." `MANAGE_ASSISTANT_AUDIO` is `signature|preinstalled|role|appop`. — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- Hotword stack: `CAPTURE_AUDIO_HOTWORD` is `signature|privileged|role`; `MANAGE_HOTWORD_DETECTION` is `internal|preinstalled` ("manage hotword detection and visual query detection"); `MANAGE_VOICE_KEYPHRASES` is `signature|privileged` ("Intended for OEM and system apps"). — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- "Only the current ASSISTANT role holder can use ComputerControl", and only if the agent is on the allowlist. — [VirtualDeviceManager reference](https://developer.android.com/reference/android/companion/virtual/VirtualDeviceManager)
- Android 17 adds a dedicated Assistant volume stream (`USAGE_ASSISTANT`) and `MODE_ASSISTANT_CONVERSATION`. — [Android 17 features](https://developer.android.com/about/versions/17/features)

### Inferences
- "Being the assistant" (the role) is user-grantable on certified Android. "Being the system assistant" (role plus privileged and preinstalled permissions plus allowlists) is not. The privileged extras that matter for frontline work are hands-free hotword, background UI automation, and cross-app function calls.
- On a fork the builder can also lock the role, stopping the user (worker) from switching assistants, by setting the default holder and hiding the picker. This is plausible via role config but not verified in source.

### Gaps
- The exact permission list the ASSISTANT role grants (PermissionController `roles.xml` for Android 17) was not read.
- How SYSTEM_UI_INTELLIGENCE and other system roles map to concrete permissions (e.g. any `EXECUTE_APP_FUNCTIONS_TRUSTED` grant) in Android 17 is unverified.

## Q6. Mechanics: priv-app allowlists, platform signing, knownSigner, roles; how OEMs and custom builds grant these; GMS/CTS limits on partner apps

### Takeaway
There are four levers, and an OS builder controls all of them:
1. Platform-key signing, for `signature` permissions of the `android` package.
2. Preinstalling in a priv-app path plus `privapp-permissions-*.xml`, for `privileged`. The device refuses to boot on Android 9+ if a priv-app's privileged permissions are not explicitly allowed or denied.
3. Framework resource overlays, for `knownSigner` cert arrays and default component and role holders.
4. Role assignment.

On certified GMS builds an OEM can legally preinstall and privilege a partner's app; CDD [C-0-2] only requires the privileged path and an allowlist. The new agent APIs add Google-documented allowlists that compatible devices may only narrow. GMS licence terms are not public. The US remedies judgment bars Google from tying Play licensing to Gemini placement.

### Cited Findings
- Allowlists are XML in `/etc/permissions`, e.g. `privapp-permissions-OEM_NAME.xml`. Android 9+: partitions `/system`, `/product`, `/vendor`. "The `privapp-permissions.xml` file can only grant or deny permissions for privileged apps on the same partition." Enforcement: set `ro.control_privapp_permissions=enforce`; `log` is a transitional mode. On Android 9+, "violations of privileged permissions prevent the device from starting." "Manufacturer-defined privileged permissions are automatically granted." Privileged apps on `/vendor` can only hold `vendorPrivileged` permissions. — [Privileged permission allowlisting](https://source.android.com/docs/core/permissions/perms-allowlist)
- CDD 9.1 [C-0-2]: privileged permissions "MUST only be granted to apps preinstalled in the privileged path(s) of the system image" and "within the subset of the explicitly whitelisted permissions for each app." [C-0-5]: "MUST NOT grant any runtime permissions to preinstalled apps unless" user consent can be obtained or the app is the default handler. [C-0-10] governs `hardRestricted` permissions. — [CDD 9.1](https://android.googlesource.com/platform/compatibility/cdd/+/refs/heads/main/9_security-model/9_1_permissions.md)
- `knownSigner`: granted "only if the requesting application is signed with an allowed certificate… without notifying the user." — [permission element doc](https://developer.android.com/guide/topics/manifest/permission-element). For Computer Control the list is `@array/config_accessComputerControlKnownSigners`. — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- Computer Control devices "MAY remove applications from the Computer Controls allowlist, or MAY add applications to the Computer Controls denylist, provided it results in a more restrictive set of automatable applications." — [VirtualDeviceManager reference](https://developer.android.com/reference/android/companion/virtual/VirtualDeviceManager)
- GrapheneOS shows the opposite choice: "Google Play receives absolutely no special access or privileges on GrapheneOS". It is "simply regular apps", and "Some functionality is inherently privileged and can't be provided as part of the compatibility layer". Android Auto is the exception, with opt-in privileged toggles. — [GrapheneOS usage guide](https://grapheneos.org/usage)
- US v. Google remedies (secondary sources): Judge Mehta's 2 Sep 2025 opinion bars Google from exclusive deals tying distribution of Search, Chrome, Google Assistant or the Gemini app. — [TechCrunch](https://techcrunch.com/2025/09/02/google-avoids-breakup-but-has-to-give-up-exclusive-search-deals-in-antitrust-trial). A final judgment followed in December 2025 (reported as 5 Dec 2025). Quoted text says Google "shall not enter or maintain any agreement that conditions the licensing of the Play Store or any other Google application on the distribution, preloading, or placement of … Google Assistant, or the Gemini app". Seen only in a search-result summary that did not say which result the quote came from. The candidates included a [Winston & Strawn analysis](https://www.winston.com/print/v2/content/1105213/antitrust-remedies-in-united-states-v-google-ai-and-the-evolving-search-market.pdf) and [Google's proposed final judgment brief](https://www.courthousenews.com/wp-content/uploads/2025/10/google-proposed-final-remedy-judgment-brief.pdf). The primary judgment was not fetched; treat this as unverified.

### Inferences
- Custom-build recipe, standard AOSP practice rather than a single cited doc:
  - Ship the agent, or better a small "agent broker", in `/system_ext/priv-app` or `/product/priv-app` with a `privapp-permissions` XML.
  - Sign the broker with the platform key for `signature` permissions.
  - Overlay `config_accessComputerControlKnownSigners` and the default assistant and system-intelligence role holders.
  - Set any DeviceConfig flags (`computer_control_access`, `app_function_access_api_enabled`).
  - Commercial AOSP vendors (e.g. Esper-style managed-AOSP offerings) and LineageOS builds use the same levers; this was not verified per vendor.
- On certified GMS builds:
  - A preinstalled partner app with an OEM-allowlisted privileged permission is CDD-compatible.
  - Granting platform-`signature` permissions to a partner requires the OEM to sign the partner's APK with the OEM platform key, a large trust and security transfer. Whether CTS or GMS approval blocks this is not public.
  - The newest agent hooks add Google-controlled allowlists that the OEM can only narrow, which effectively reserves Tier-2 agent capabilities for Google-approved agents and target apps.
  - The remedies judgment (US only, appeal status unverified) limits Google's ability to require Gemini placement. It does not oblige Google to put third-party agents on its Computer Control or AppFunctions allowlists.

### Gaps
- No public source was found on whether GMS/MADA or EDLA terms, or CTS/GTS tests, restrict OEMs from granting privileged or platform-signature permissions to partner AI apps. These agreements are confidential.
- Esper's and LineageOS's specific documentation on privileged-app provisioning was not fetched.
- The primary final-judgment text (Dec 2025) and any appeal status were not verified.

## Q7. Security: what Android's documentation says about these permissions, and how a design could contain an agent holding them

### Takeaway
Android's own documentation treats these as non-third-party capabilities: "Not for use by third-party applications", "not a third-party API (intended for OEMs and system apps)", granted "without notifying the user". Android enforces them with boot-blocking allowlists and CDD rules. Google's own agent design shows the containment pattern Google considers acceptable: a separate trusted virtual display, agent and target allowlists with a denylist, per-target-app user consent, one session at a time, a hand-back to the user for confirmations, and an unlocked device.

### Cited Findings
- `signature` and `knownSigner` permissions are granted "without notifying the user or asking for the user's explicit approval"; `dangerous` permissions are those giving "control over the device that can negatively impact the user." — [permission element doc](https://developer.android.com/guide/topics/manifest/permission-element)
- `WRITE_SECURE_SETTINGS`, `STATUS_BAR` and `CAPTURE_AUDIO_OUTPUT` are marked "Not for use by third-party applications." — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)
- `BIND_CONTENT_CAPTURE_SERVICE`: "This is not a third-party API (intended for OEMs and system apps)." `MANAGE_VOICE_KEYPHRASES`: "Intended for OEM and system apps." — [framework manifest](https://raw.githubusercontent.com/LineageOS/android_frameworks_base/lineage-23.2/core/res/AndroidManifest.xml)
- Allowlist enforcement: on Android 9+ "violations of privileged permissions prevent the device from starting." — [Privileged permission allowlisting](https://source.android.com/docs/core/permissions/perms-allowlist)
- Computer Control guardrails:
  - agent allowlist, target allowlist and denylist, and "explicit opt-in user consent" per target app per agent;
  - "MUST support the per-app consent dialog UI and consent settings UI";
  - one active session, up to six target apps;
  - hand-over "for transaction confirmation";
  - apps run "in a secure background virtual display".
  — [VirtualDeviceManager reference](https://developer.android.com/reference/android/companion/virtual/VirtualDeviceManager); [Computer Control guide](https://developer.android.com/ai/computer-control)
- The device must be unlocked before a session starts, and consent can be per-session or ongoing (secondary). — [Android Authority](https://www.androidauthority.com/android-computer-control-feature-3603862/)
- Gemini "is also designed to alert users before completing sensitive tasks, such as making a purchase"; users "can switch to manual control at any point." — [Android Developers Blog](https://android-developers.googleblog.com/2026/02/the-intelligent-os-making-ai-agents.html)
- AppFunctions adds runtime user control: "always allow" by default only for apps that have not opted into runtime user control, adjustable in settings. — [AppFunctionManager reference](https://developer.android.com/reference/android/app/appfunctions/AppFunctionManager)
- A Device Owner gets policy hooks over AppFunctions and assist content (`MANAGE_DEVICE_POLICY_APP_FUNCTIONS`, `MANAGE_DEVICE_POLICY_ASSIST_CONTENT`, both `internal|role`). — [Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)

### Inferences
Containment design for an AI-open fork. These are recommendations and opinion, not sourced practice.
- Split privilege. Keep the LLM and agent app unprivileged, or privileged only for low-risk permissions. Put `INJECT_EVENTS`, `READ_FRAME_BUFFER`, `CREATE_VIRTUAL_DEVICE` and `MANAGE_ACTIVITY_TASKS` in a small platform-signed broker service that exposes a narrow, audited binder API: launch app X on a virtual display, screenshot that display, inject into that display.
- Mirror Google's Computer Control policy model:
  - an MDM-managed target-app allowlist per fleet;
  - automation only on an isolated virtual display;
  - per-app consent replaced by admin consent plus a visible worker indicator;
  - mandatory hand-back for payments, deletions and safety-critical confirmations;
  - no automation on a locked device.
- Do not grant `CAPTURE_BLACKOUT_CONTENT` or `CONTROL_KEYGUARD` to the agent. Respect FLAG_SECURE unless the app owner opts in.
- Log every injected action and screenshot hash to a tamper-evident audit trail the agent cannot disable.
- Gate content capture and hotword on the fleet policy, since the CDD and permission docs treat these as OEM-only, privacy-sensitive surfaces.
- Main residual risk: a compromised agent holding platform-signature permissions has full device control and can bypass app-level protections. The platform key also becomes a high-value secret for the fork vendor.

### Gaps
- No Android document was found that spells out the threat model for `INJECT_EVENTS` or `READ_FRAME_BUFFER` beyond the protection levels and "not for third-party" labels.
- The Android Security Bulletin or CDD language on Computer Control abuse and auditing was not located.
