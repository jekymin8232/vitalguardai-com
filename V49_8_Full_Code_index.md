**Personal Lab: [mcorpai.org](https://mcorpai.org/)**

# VitalGuard AI v4.9.8 — Full Code Index

---

## What this document is

This is a navigation aid and nothing else. It tells you what is at which line of the artifact, so that a reader can find a module without scrolling through 18,340 lines of a single file.

It makes no judgement about importance, risk or priority, and it defines no review scope. Every part of the file is listed at the same level of standing, in the order it physically appears.

Scope, threat model and review priorities are held in a separate document, `V49_8_Audit_Scope_Map.md`. Nothing here supersedes, extends or qualifies it.

### How to read the tables

- **Lines** are physical line numbers, 1-based, as reported by `wc -l`.
- **Identifier** is the exact string as it appears in the source, so it can be used directly with Ctrl-F. Names in `code font` are real identifiers; names in plain text are descriptive labels for blocks that have no single identifier.
- **Contents** says what the block is, not what it is worth.
- Entries within a part appear in line order. A one-line role comment directly above a block belongs to that block's entry. Lines not named by any entry are blank separator lines; see Appendix A.

---

## Artifact identification

Line numbers are valid only for the exact build below. Any byte-level change invalidates every number in this document.

| Field | Value |
|---|---|
| File | `VitalGuard_AI_complete_V49_8.html` |
| Build | V4.9.8; diagnostic build tag `VG498` (`VitalGuardHardening.build`). |
| Size | 1,140,388 bytes |
| SHA-256 | `030915947cc2859bcbf78093198ae3f1083b5917c598c6520e18742440157868` |
| Lines | 18,340 |
| Previous release | `VitalGuard_AI_complete_V49_7.html`: 1,122,570 bytes, 18,280 lines, SHA-256 `9fb5678fc7aa38db2cc31db8495f03811ce6d9d11195ad155a784567efe5aa41` (declared in `release-current` at line 33). No index was published for V4.9.7. |
| Earlier index | The last published index is for V4.9.6 (18,299 lines, SHA-256 `c66439e9987f8ebb1066f5e7186391231e2cf577c65b0219afdee2f2bde53b1a`). Every line number after 581 differs from that index. The changes are listed below. |

### What changed in the layout of this build

Measured against V4.9.6 by a line-by-line comparison of the two files. V4.9.7 and V4.9.8 together add 250 lines and remove 209 (net +41), and add four marker pairs.

- The file carries current declarations only, one-line English role comments and the named `ANCHOR_START` / `ANCHOR_END` markers; the vendored Project Nayuki QR generator keeps its upstream comments and MIT notice (Part 9).
- **Added in V4.9.7:**
  - browser-context notice markup, 950–954;
  - emergency-card setting markup, 1,174–1,178;
  - translation rows, 1,564–1,572;
  - `VG497_CONTEXT_GATE`, 1,728–1,785;
  - the context-gate call in `I18N.apply`, 5,560;
  - the passphrase refusal in `askPassphrase`, 5,816–5,817;
  - the `showEmgWhenLocked` default, 8,934;
  - the gate call in `App.init`, 9,523;
  - preference load, toggle and toast, 10,997, 11,019–11,020 and 11,045–11,047;
  - `VG497_EMERGENCY_LOCK_PURGE` inside `VG482_LOCK_PURGE`, 12,966–13,000, with 13,042, 13,116 and 13,132;
  - emergency-profile reload on unlock, 13,595;
  - the V4.9.7 self-test group and its run line, 17,865–17,923 and 17,613.
- **Added in V4.9.8:**
  - `DOMParser.prototype` freeze, 582;
  - translation rows, 1,573–1,590;
  - message rules, 1,594–1,595;
  - native-parser capture, 2,901–2,903;
  - `const` random-source helpers, 3,280–3,294;
  - the V4.9.8 self-test group and its run line, 17,925–17,959 and 17,614.
- **Removed in V4.9.7 (superseded definitions that could never run, V4.9.6 numbering):**
  - the named system notification in the base `App.triggerAlert` (9,642–9,647);
  - `Diag.render` and `Diag.download` overrides (11,118–11,170);
  - `Coach.render` override (11,180–11,217);
  - per-tag alert routing (11,311–11,337);
  - `V41UI.renderRescueAssist` (12,116–12,144);
  - the V4.6 alert-path fix, which also named the application in a notification (12,441–12,472);
  - `Diag.render` sanitised override (12,518–12,540);
  - a `VoiceAnnouncer.zoneMessage` override (14,144).
- **Changed in place:**
  - `release-current` (33) and `disclosed-residuals` (37), items (3), (14), (17) and (18);
  - the release label `4.9.8`, build tag `VG498` (684) and title (41);
  - the home and guide wording in seven languages;
  - `vg496T` and `vg496ConfirmCode` as `const` (1,724–1,725);
  - the parser seam call (2,923–2,924);
  - the static label of `emg-call` (1,367);
  - the comment of the emergency exception (12,966–12,967);
  - one V4.9.6 self-test row naming the previous release.

### Inline element hashes

Measured against the final bytes of this build. Each value appears verbatim in the policy string at line 19.

| Element | Lines | Bytes of content | CSP source expression |
|---|---:|---:|---|
| Script 1 (pre-guard) | 43–690 | 38,838 | `sha256-FauluslnjBGPdMGSTPHuJWAmGkoI5eLCYQqX9Bzv3DY=` |
| Style | 691–888 | 21,605 | `sha256-+pkB0B2QjAbZVAMaarQwxezXaDpMm6peKjqWyPtI7nE=` |
| Script 2 (main) | 1,377–18,338 | 1,036,022 | `sha256-aUEqzSxAE+//wzYUnfrPpmmc+ZJMkHzTur9YtltI4cE=` |

Against V4.9.6 the two script hashes differ (release label, build tag and `DOMParser.prototype` freeze in script 1; V4.9.7 and V4.9.8 changes in script 2); the style hash is unchanged.

---

## Quick map

Twenty-one contiguous parts covering lines 1 to 18,340 with no gap and no overlap.

| Part | Lines | Size | Title |
|---:|---:|---:|---|
| 1 | 1–42 | 42 | Document head, metadata and content policy |
| 2 | 43–690 | 648 | Pre-guard script |
| 3 | 691–888 | 198 | Stylesheet |
| 4 | 889–1,376 | 488 | Static markup |
| 5 | 1,377–2,202 | 826 | Main script — early guards and action policy |
| 6 | 2,203–3,805 | 1,603 | Main script, sanitiser, DOM boundary and foundations |
| 7 | 3,806–5,628 | 1,823 | Internationalisation |
| 8 | 5,629–5,944 | 316 | Dialogs, wipe and storage helpers |
| 9 | 5,945–7,799 | 1,855 | Storage, signal model, QR, voice and BLE |
| 10 | 7,800–9,508 | 1,709 | Screens and feature modules |
| 11 | 9,509–9,995 | 487 | Application core |
| 12 | 9,996–10,598 | 603 | Platform services and on-device AI |
| 13 | 10,599–10,973 | 375 | Reset, encrypted backup and UI injection |
| 14 | 10,974–12,287 | 1,314 | Compatibility patches and v4.1 extensions |
| 15 | 12,288–12,636 | 349 | Final hardening layer |
| 16 | 12,637–14,098 | 1,462 | Crypto, vault, lock lifecycle and BLE identity |
| 17 | 14,099–14,652 | 554 | Rescue Pack v2 and transactional import/export |
| 18 | 14,653–14,867 | 215 | Routing closure |
| 19 | 14,868–15,140 | 273 | Passphrase policy, hold-to-cancel and accessibility |
| 20 | 15,141–18,155 | 3,015 | Security self-test |
| 21 | 18,156–18,340 | 185 | Bootstrap, late guards, export seal and document close |

---

## Part 1 — Document head, metadata and content policy
**Lines 1–42**

| Lines | Identifier | Contents |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Document type. |
| 2–7 | file header comment | Project statement, copyright and the Apache License 2.0 notice. |
| 8 | `<html lang="en" translate="no">` | Document element. |
| 9 | `<head>` | Head open. |
| 10–16 | `<meta>` block | Charset, notranslate, robots, licence, SPDX identifier, SPDX expression `Apache-2.0 AND MIT`, third-party licence declaration. |
| 17–20 | `SECURITY_CSP_GUARD` | Section comment at 17, then the Content Security Policy meta element. Line **19** carries the full policy string, including the three pinned SHA-256 hashes, `trusted-types vitalguard-html vitalguard-parser` and `require-trusted-types-for 'script'`. |
| 21 | `referrer` | `no-referrer`. |
| 22 | `required-response-headers` | Response headers expected when the file is served over HTTP(S). |
| 23 | `security-limitations` | Declared limits of a meta-delivered CSP. |
| 24–26 | `release-integrity`, `security-scope`, `capability-scope` | Digest guidance, research-demonstrator scope (with the pre-audit sentence, V4.9.3) and capability boundary text. |
| 27–30 | `VG473_CAPABILITY_MANIFEST_MACHINE` | Section comment, then the machine-readable capability manifest at line 29. |
| 31–38 | `RELEASE_DECLARATIONS` | Current declarations only (V4.9.8): `release-current` at **33** (names V4.9.7 and its SHA-256 as the previous release), `deployment-dependent-controls` at **34**, `self-test-scope` at **35**, `scope-rule` at **36** (the rule and its two declared exceptions), `disclosed-residuals` at **37**, residuals (1) to (18). From V4.9.7 item (3) states that the personal emergency card is cleared from the screen, the QR canvas and page memory when the vault locks unless the user keeps it visible (off by default); item (14) states the start-up refusal of every passphrase dialog where WebCrypto is unavailable and that the Android `content://` case is unverified on a device; item (18) states that layered definitions remain and that superseded alert routines naming the application were removed. From V4.9.8 item (17) lists the further messages now in the translation table. Earlier items: (7) history traversal (V4.9.5), (8) the measured `rel=prerender` behaviour (V4.9.4, V4.9.5), (15) internal identifiers kept for stored data, (16) the self-test shipped in the file, (17) translations without native-speaker review, English authoritative (V4.9.6). |
| 39–41 | viewport, theme colour, `<title>` | Title carries the displayed release `v4.9.8` and the neutral label “Offline Research Demonstrator”. |
| 42 | `pwa-manifest` | Install manifest link element. |

---

## Part 2 — Pre-guard script
**Lines 43–690** · first inline `<script>`, runs before anything else

| Lines | Identifier | Contents |
|---:|---|---|
| 43 | `<script>` | Opening tag. |
| 44–45 | `WP1_ZERO_EGRESS_CORE` | Start marker. |
| 46–47 | IIFE opening | Wrapper and strict mode. |
| 48 | `T` | Telemetry counters, including `hw`, `protoLock`, `strTimer`, `hw2`, `intrinsicFreeze`, `compileOpen`, and from V4.8.5 and V4.8.6 `realm`, `surface3`, `fnCtor`, `cookieSet`, `bindPin`, `frameCreate`, `navBlocked` and `navUncancelable`. |
| 49 | `R` | Replacement-stub registry, `coreDigest`, `lastInvariant`. |
| 50–61 | `note`, `lock`, `locked`, `rejectStub`, `throwStub` | Helpers for recording and installing non-writable property locks. `lock` 52, `locked` 56, `rejectStub` 60, `throwStub` 61. |
| 63–71 | frame detection | `framed=window.top!==window.self` at **64**, followed by the framed-execution response. |
| 73–75 | opener and name channels | Clears `window.opener` and `window.name`. |
| 77–78 | WebRTC replacement | `R.rtc` at 77; `RTCPeerConnection` and related constructors at 78. |
| 79–81 | Worker replacement | `Worker`, `SharedWorker` at 79–80; `WebTransport`, `WebSocketStream` at 81. |
| 83–84 | network stubs | `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource` at 83; `window.open` stub at 84. |
| 85 | request and popup locks | Non-writable locks over the replaced members and `window.open`. |
| 86–88 | beacon, share and Service Worker locks | `sendBeacon` 86, `navigator.share` 87, `serviceWorker.register` 88. |
| 89 | form locks | `HTMLFormElement.prototype.submit` and `requestSubmit`. |
| 91–126 | `VG477_PROTOTYPE_CAPABILITY_LOCK` | Prototype-slot locks for beacon, share, Service Worker registration and `document.write`; `lockedOpt` at **94**, `lockProto` at **100**. |
| 127–134 | `VG485_DOCUMENT_OPEN_LOCK` | `Document.prototype.open` refused on the prototype slot and on the instance; `R.docOpen` at 130. |
| 136–153 | `VG477_STRING_COMPILE_REFUSAL` | String-bodied `setTimeout` and `setInterval` refused; installation loop at 138. |
| 155–185 | `VG477_UNCLAIMED_SURFACE_LOCK` | WebUSB, Serial, HID, NFC, BroadcastChannel, Presentation and RemotePlayback surfaces. |
| 187–250 | `VG479_UNCLAIMED_SURFACE_LOCK_2` | Second surface pass; `WebAssembly` namespace at 214–226, `document.domain` setter at 227–249. |
| 252–289 | `VG485_FRAME_REALM_LOCK` | Refusing accessors for `contentWindow` and `contentDocument` on the frame, object and embed interfaces; Document Picture-in-Picture; `R.realmOk` at 271. |
| 290–341 | `VG486_FRAME_CREATION_REFUSAL` | `VG486_FRAME_NAMES` 292, `vg486IsFrameName` 294; discriminating refusals `R.createElement` **308** and `R.createElementNS` **317**; plain refusals for `createDocument`, `customElements.define` and `XSLTProcessor` at 328–330; `R.frameCreateOk` 331. |
| 343–388 | `VG486_NAVIGATION_GUARD` | `nativeGetter` 345, `readWith` 348; the load-time reference `VG486_BOOT_BASE` **349**; captured accessors at 350, `navDecision` **356** (reference fixed at load time, same-document URL changes other than the fragment refused, reload allowed only of the reference: 363–369), listener on the platform `navigate` event at 376, decision call at 381. |
| 390–451 | `VG486_LINK_ACTIVATION_REFUSAL` | Captured accessors at 392, `vg486LinkRefused` **398**; discriminating refusals `R.click` **425** and `R.dispatchEvent` **433**; `attachShadow` refused at 443; `R.activationOk` 444. |
| 453–536 | `VG485_UNCLAIMED_SURFACE_LOCK_3` | Third surface pass; lists `VG485_CTORS` 458 to `VG485_PROTO_REJECT` 471; `document.cookie` setter refusal at 499; `R.hwOk3` 508. |
| 538–565 | `VG485_FUNCTION_CONSTRUCTOR_REFUSAL` | `NativeFunction` 540, `compileProbeNoted` 541, `compileRefused` **543**, `R.fnCtor` 547, lock of the `Function` global at 557, `R.fnOk` 558. The async generator prototype joins the refused family at 553 (V4.9.5). |
| 567 | prototype freeze | `Object.freeze` over six built-in prototypes at 567. |
| 568–588 | `VG479_INTRINSIC_FREEZE` | Freeze of further intrinsics and their prototypes. From V4.9.8 `DOMParser.prototype` is frozen with them (line **582**), so `parseFromString` cannot be replaced by page script. |
| 589 | `eval` replacement | `R.eval` and its lock. |
| 590–626 | `VG485_GLOBAL_BINDING_PIN` | `R.bindNames` 592, `bindingPinned` 602, `R.bindOk` 619. |
| 628–669 | bounded self-check | Descriptor inspection; `inspect` at **631**, kept as `R.inspect` at **666** for `inspectNow()` (V4.9.4), invariant `tick` at **667**, including the `compile.refused` probe at 647, the V4.8.5 invariants at 648–658 and the V4.8.6 invariants at 659–661. |
| 671–680 | diagnostic digest | SHA-256 of the hardening-core source, diagnostic only. |
| 682–684 | `api` | Frozen diagnostic object exposing profile, telemetry, status, `compileRefused`, `navDecision`, `navReference` (VG486A-01), `build` (`'VG498'` from V4.9.8), `linkRefused`, `navGuard` and, from V4.9.4, `inspectNow` (line 684), which runs the invariant inspection synchronously and returns a copy. |
| 685–687 | api locks | `VitalGuardHardeningV451` and `VitalGuardHardeningV45` installed non-writable at 685; version-neutral `VitalGuardHardening` at **687**, the same frozen object. |
| 688 | IIFE close | End of the guard. |
| 689 | `WP1_ZERO_EGRESS_CORE` | End marker, after the closing line of the core. |
| 690 | `</script>` | Closing tag. |

---

## Part 3 — Stylesheet
**Lines 691–888** · the only inline `<style>` element

| Lines | Identifier | Contents |
|---:|---|---|
| 691 | `<style>` | Opening tag. |
| 692–794 | base system | Custom properties, reset, typography, layout, header, panels, cards, buttons, pet status, badges, overlays, wizard, SOS and settings styling. |
| 796–844 | v4.1 feature styles | Language control, install banner, scan-health indicator, pet chips, QR frame, voice controls, emergency screen. |
| 846–852 | v4.2 polish | Hero animation and presentation refinements. |
| 854–864 | secure prompt styles | `.sp-backdrop`, `.sp-*` classes for the in-app input dialog. Implementation is in Part 8. |
| 866–868 | accessibility modes | Large text, high contrast, reduced motion. |
| 870–887 | `VG472_STYLES` | Capability notice, capability manifest panel and clone-state acknowledgement control. |
| 888 | `</style>` | Closing tag. |

---

## Part 4 — Static markup
**Lines 889–1,376**

| Lines | Identifier | Contents |
|---:|---|---|
| 889 | `</head>` | Head close. |
| 890 | `<body>` | Body open. |
| 892–929 | application shell and header | Install banner, application identity, mission and disclaimer text, source, help, about and language controls. |
| 931–966 | home panel opening | `panel-home` at 931; project overview and feature badges. The home notice `vg3SecondHook` (958) and the title (978) and pillars (990) make no resistance or deployment claim (V4.9.2); the notice states a pre-audit build, not for field use prior to independent review (964, V4.9.3). From V4.9.7 the browser-context notice `vg-ctx-banner` sits at **950–954** (role comment at 950); it is hidden by default and shown by `VitalGuardContextGate.applyUI()` when WebCrypto is unavailable in a secure context. From V4.9.7 the header disclaimer (909) and the notice paragraphs (960–961) describe outages and off-grid use rather than censorship or surveillance. |
| 968–977 | `CAPABILITY_MANIFEST_NOTICE` | User-facing capability notice; the operational-use scope line `vg-scope-home` at 975. |
| 978–1,047 | home panel body | Tag dashboard (“My Tags”), monitoring controls, coach container. |
| 1,049–1,094 | SOS panel | `panel-sos` at 1,049; local finder, hand-off notice with the scope line `vg-scope-sos` at 1,057, location and message controls, alarm, personal emergency entry. |
| 1,096–1,099 | guide panel | `panel-tips` at 1,096; container for the translated guide and field notes. |
| 1,101–1,203 | settings panel | `panel-settings` at 1,101; alerts, performance, voice and audio, emergency mode, registered tags, backup, import, diagnostics, reset, guides. From V4.9.7 the emergency-mode card carries the “Keep the emergency card visible while the vault is locked” toggle `toggle-showEmgWhenLocked` (**1,174–1,178**; label `vg497-emg-lock-label` 1,175, help text `vg497-emg-lock-help` 1,178). |
| 1,205–1,210 | bottom navigation | `bottom-nav` at 1,205; Home, SOS, Guide, Settings. |
| 1,212–1,284 | registration wizard markup | `wizard-overlay` at 1,212; scan, verification, calibration, icon and name selection, save. |
| 1,286–1,348 | overlay containers | Tag detail, help, legal, language, diagnostics, emergency configuration. |
| 1,350–1,373 | full-screen emergency displays | SOS alarm screen; personal emergency siren, strobe, QR and contact screen. From V4.9.7 the static label of `emg-call` (1,367) reads “Copy Phone”, matching what the button does. |
| 1,375 | shell close | Closes the root application container. |

---

## Part 5 — Main script — early guards and action policy
**Lines 1,377–2,202** · second inline `<script>`, opens at 1,377 and closes at 18,338

| Lines | Identifier | Contents |
|---:|---|---|
| 1,377 | `<script>` | Opening tag. |
| 1,378–1,379 | strict mode and frame check | `'use strict'` and the embedded-frame abort. |
| 1,381–1,726 | `VG496_SECURITY_TEXT` | V4.9.6, extended in V4.9.7 and V4.9.8. Role comment at 1,381, start marker at 1,382; `VitalGuardSecurityTextV496` at **1,383**: `LANGS` 1,385, `COLS` 1,386, `ROWS` **1,388–1,591** (English source, then ko, ar, ja, fr, zh-TW, es; the rows added in V4.9.7 for the context notice and the emergency-card setting are at 1,565–1,572, under a role comment at 1,564 that the V4.9.8 version sweep relabelled “V4.9.8”; the rows added in V4.9.8 for location consent, registration refusals, the Rescue Pack result, storage-full and permission notices are at 1,574–1,590 under the comment at 1,573; every English key appears once), `RULES` **1,593–1,620** (message patterns whose captures are translated again; the vault-lock notice and the location failure patterns were added at 1,594–1,595 in V4.9.8), `TABLE` 1,621, `COMPILED` 1,627, `norm` 1,634, `lang` **1,643** (the app language; before the interface starts, the stored choice; otherwise English), `tr` 1,649, `t` **1,663**, `hint` 1,670, `normalizeDigits` **1,675** (ASCII, Arabic-Indic, extended Arabic-Indic and fullwidth digits), `newCode` **1,690** (four digits from `vg474SecureBytes` with rejection sampling), `confirmCode` **1,698**, published read-only at 1,720. From V4.9.7 `vg496T` at **1,724** and `vg496ConfirmCode` at **1,725** are `const` bindings, not properties of `window` (role comment at 1,723). End marker at 1,726. |
| 1,728–1,785 | `VG497_CONTEXT_GATE` | V4.9.7. Role comment at 1,728–1,730, start marker at 1,731; `VitalGuardContextGate` at **1,732**, a frozen object: `probe` **1,741** (protocol, `isSecureContext`, WebCrypto `deriveKey`/`encrypt`/`getRandomValues`, IndexedDB), `cryptoUsable` 1,755, `restricted` 1,756 (no usable WebCrypto, or a `content:` URL), `tr` 1,757, `refreshText` 1,759 (writes the notice and the emergency-card setting texts in the current language), `applyUI` **1,767** (shows or hides `vg-ctx-banner`), `refuse` **1,777** (toast and `null`, used by the passphrase dialog), `status` 1,781. End marker at 1,785. Called from `App.init` (9,523), `I18N.apply` (5,560) and `askPassphrase` (5,817). |
| 1,787–1,851 | `VG479_EARLY_GUARD_VERIFIER` | `VitalGuardEarlyGuardV479` at **1,789**; `verify` at **1,801** reads the core lock descriptors and assigns nothing. Replaces the earlier re-assigning kill-switch. Contains marker `VG494_EARLY_GUARD_IDENTITY` at **1,796–1,848** (V4.9.4): `CRITICAL` list at 1,798, the identity comparison through `VitalGuardHardening.inspectNow()` at 1,812–1,823, `showDegradedNotice` at **1,830** (text-only `role=alert` notice) and its call at 1,846. `atLoad` gains `coreChecked` and `critical`; `ok` means no critical deviation. From V4.9.6 `showDegradedNotice` at 1,830 writes the warning in the language from `VitalGuardSecurityTextV496.lang()` and sets `lang` and `dir` (1,836–1,840). |
| 1,853–1,859 | `VG494_LABEL_INVISIBLES` | `VG494_INVISIBLE` at **1,857** (bidirectional controls, directional marks, invisible separators, byte-order mark) and `vg494Visible` at **1,858**; used by both `Sanitizer` objects (V4.9.4). |
| 1,860–1,870 | `Sanitizer` | Project sanitiser `name`, `phone`, `text`, `icon`, `escapeHTML`, `safeId`; default label `My Tag` and icon 🔑 (1,861, 1,864); `safeId` (1,866–1,867) returns an empty string for reserved object keys. Line **1,860** reuses an earlier `window.Sanitizer` only when it carries `text()` and `escapeHTML()` (VG484-01); `name` at **1,861** (quote, apostrophe and ampersand mapped to typographic forms; from V4.9.4 it also drops the characters of `VG494_INVISIBLE` and falls back to `My Tag` when nothing visible remains; `text` at 1,863 drops the same characters); line 1,870 publishes it. From V4.9.5 the object is frozen at **1,869**, before it is published. |
| 1,872–1,873 | `WP7_ACTION_POLICY` | Start marker. |
| 1,874 | `VitalGuardActionPolicy` | IIFE containing the whole action system. |
| 1,875–1,885 | `allowed` | Frozen namespace-to-method allowlist. |
| 1,886–1,904 | `rootFor` | Namespace resolution. |
| 1,905–1,915 | `normalize`, `splitArgs` | Action-string normalisation and argument splitting; `splitArgs` at 1,911. |
| 1,916–1,917 | `VG473_ACTION_PIPELINE` | Start marker at 1,917 and the phase description. |
| 1,919–1,945 | `vg473IsPlaceholder`, `parseAtomToken`, `parseAtom` | Token classification and placeholder handling; `vg473IsPlaceholder` 1,921, `parseAtomToken` 1,923, `parseAtom` 1,939. |
| 1,947–1,948 | `VG473_ARG_CONTRACT` | Start marker at 1,948. |
| 1,949–1,988 | validator primitives | `VG473_LANGS` 1,949, `VG473_THRESHOLD_RANGE` 1,952, `vg473Icons` 1,956, `vg473LeashKeys` 1,960, `vEnum` 1,964, `vEnumLazy` 1,965, `vSafeId` 1,966, `vBoundedNum` 1,967, `vBoundedInt` 1,975, `vStrictBool` 1,979, `vChangeEvent` 1,980. |
| 1,990–2,074 | `VG473_CONTRACTS` | Per-method argument contract table. |
| 2,076–2,089 | `validateResolvedArgumentContract` | Contract evaluation; a method without an entry fails closed at 2,078. |
| 2,090 | `VG473_ARG_CONTRACT` | End marker. |
| 2,092–2,105 | `parseActionSyntax` | Grammar parsing; dangerous-token rejection at **2,095**. |
| 2,106–2,108 | `validateMethodAllowlist` | Allowlist lookup. |
| 2,109–2,118 | `validateStaticArgumentTokens` | Phase 1, markup-time validation. |
| 2,119–2,154 | `resolveRuntimeArguments`, `staticParse`, `runtimeParse` | Phase 2, runtime resolution; `resolveRuntimeArguments` 2,119, `staticParse` 2,139, `runtimeParse` 2,147. |
| 2,155–2,162 | `parse` | Legacy signature retained for compatibility. |
| 2,163–2,170 | `isAllowedAction`, `invokeAllowedMethod` | Allowlisted invocation; `invokeAllowedMethod` at 2,164. |
| 2,171–2,175 | `invoke` | Direct invocation entry at 2,171. |
| 2,176 | `VG473_ACTION_PIPELINE` | End marker. |
| 2,177–2,184 | frozen export | Public surface of the policy object; published at 2,184. |
| 2,185 | `WP7_ACTION_POLICY` | End marker. |
| 2,187–2,202 | `VitalGuardActionDispatcher` | Capturing event dispatcher; `handle` at **2,190**; published at 2,202. |

---

## Part 6 — Main script, sanitiser, DOM boundary and foundations
**Lines 2,203–3,805**

| Lines | Identifier | Contents |
|---:|---|---|
| 2,204–2,210 | `VitalGuardTrustedTypesGuard`, `guard` | Guard IIFE opening and counter object, including the VG483-02 truncation counters at 2,208, the VG485 frame and URL-attribute counters at 2,209 and the VG487-01 `blockedActions` counter at 2,210. |
| 2,211–2,216 | regex pre-filters | `rxScriptTag`, `rxBlockedTags`, `rxBadAttrs` 2,215, `rxBadAttrUrl` 2,216. `WP2_HTML_SANITIZER_CORE` start marker at **2,214**. |
| 2,218–2,238 | `VG474_SANITIZER_FAILCLOSED` | Start marker at 2,219; gated pre-filter patterns `VG474_BLOCK_PAIRS` 2,221 to `VG474_rxRisk` 2,227; `vg474EscapeText` at 2,234. |
| 2,240–2,259 | `neutralizeHTMLRegex` | Pre-filter used ahead of the parser path; no longer an output path. |
| 2,261–2,272 | `VG472_TAGS` | Allowed element names. |
| 2,274–2,280 | `VG472_DROP` | Elements dropped with their subtree. |
| 2,282–2,291 | `VG472_ATTRS` | General attribute allowlist. |
| 2,293–2,295 | `VG473_URL_POLICY` | Start marker at 2,294; `VG473_URL_DENY_SCHEMES` at 2,295. |
| 2,296–2,309 | `VG476_BLOB_DOWNLOAD_PAIR_GUARD` | `vg476SafeDownloadValue` 2,298, `vg476HasSafeDownload` 2,302. |
| 2,310–2,323 | `VG477_STYLE_LAYOUT_ESCAPE` | `VG477_VIEWPORT_UNIT` 2,312, `vg477SafeLayoutStyle` 2,313. |
| 2,324–2,474 | `VG480_STYLE_DECLARATION_POLICY` | Start marker at 2,325; limits and value grammar `VG480_STYLE_MAX_LEN` 2,326 to `VG480_PROPS` 2,347; `vg480NormalizeCss` 2,373, `vg480Tokenise` 2,414, `vg480ValidateValue` 2,436. |
| 2,476–2,582 | `VG482_CSS_COVERAGE_PREDICATE` | `vg482CoverageRefusals` 2,480, `vg482Measure` 2,481, `vg482Box` 2,512, `vg482CoverageOverlay` 2,520, `vg482CoverageRefusalCount` 2,566, `vg482ExplainStyle` 2,567. |
| 2,584–2,630 | `vg480SafeStyleAttribute`, `vg481FullContainerOverlay` | Declaration-level style decision at 2,584; full-container combination check at 2,619. |
| 2,632–2,663 | `VG481_TRUSTED_LAYOUT_REGISTRY` | `VG481_TRUSTED_LAYOUT` 2,634, `vg481VerifyTrustedLayout` 2,638, `VitalGuardTrustedLayoutV481` published at 2,656. |
| 2,665–2,692 | style helpers and export | `VG480_ZONE_TOKENS` 2,665, `vg480ZoneToken` 2,666, `vg480CssNumber` 2,670, `VitalGuardStylePolicyV480` 2,678. End marker of `VG480_STYLE_DECLARATION_POLICY` at **2,692**. |
| 2,693–2,723 | `vg473UrlPolicy`, `vg472SafeUrl` | Shared URL decision at 2,693; alias at 2,722. `VG473_URL_POLICY` end marker at **2,723**. |
| 2,725–2,745 | `VG473_DATA_ATTR_ALLOWLIST` | `VG473_DATA_ATTRS` at **2,727**, `VG473_ARIA_ATTRS` at **2,735**. |
| 2,747–2,769 | `VG475_DOM_CLOBBER_GUARD` | `vg475SanitizeContext` 2,749, `vg475SafeIdValue` 2,753, `vg475IdAllowed` 2,757; the check at 2,759 also refuses reserved global names (VG487-02). |
| 2,770–2,773 | `VG487_ACTION_ATTRIBUTE_PROVENANCE` | `vg487KeepActions` at **2,772**, the closure variable that keeps action attributes for one synchronous reconstruction. |
| 2,775–2,810 | `VG487_RESERVED_GLOBAL_IDS` | `VG487_RESERVED_IDS` at **2,777**, `vg487IdShadowsGlobal` at **2,800**. |
| 2,812–2,874 | `vg472CopyAttrs` | Attribute copying under the allowlists, style policy and URL policy. Action attributes are dropped unless declared: the `vg487KeepActions` test for `data-vg-on` attributes at **2,823** and for `data-vg-action` at **2,833** (VG487-01). |
| 2,876–2,899 | `vg472Copy` | Recursive rebuild with a node budget. |
| 2,901–2,912 | `vg474ParserPolicy` | From V4.9.8 the native parser and its `parseFromString` are captured once at 2,901–2,903 (`VG498_NATIVE_PARSER` **2,902**, `VG498_NATIVE_PARSE` **2,903**). Parse-admission policy; `trustedTypes.createPolicy('vitalguard-parser')` at 2,907. |
| 2,914–2,963 | `VG479_PARSER_SEAM` | `vg474ParseInert` 2,916, `neutralizeHTMLWith` 2,931, `vg483Budget` 2,947, `neutralizeHTML` 2,962. From V4.9.8 the pass-through TrustedHTML is handed only to the captured native parser, through `Reflect.apply` at **2,923–2,924**; a substituted constructor receives a plain string, which Trusted Types refuses. |
| 2,964–2,965 | end markers | `VG474_SANITIZER_FAILCLOSED` at 2,964 and `WP2_HTML_SANITIZER_CORE` at 2,965. |
| 2,967–2,975 | policy creation | `trustedTypes.createPolicy('vitalguard-html')` at **2,970**. |
| 2,976–3,004 | `VG473_SINGLE_SANITIZE_PASS` | `guard.htmlForSink` at 2,978 (fourth argument `keepActions`, VG487-01); `guard.htmlWithActions` 2,990 and `guard.vg487ActionState` 2,993; `guard.probeUnusableParser` at 2,999. |
| 3,005–3,041 | `VG478_NO_PROTOTYPE_INTERCEPTION` | No built-in sink is redefined. `vg478SinkFor` 3,009, `vg487Write` **3,016** holding the sole `innerHTML` write at 3,018, `VGDomInternal` 3,021 with `setHTML` 3,023, `setActionHTML` 3,026, `clear` 3,029, `insertHTML` 3,033, `fragment` 3,036. |
| 3,042–3,115 | `isAllowedUrl`, `VG485_SCRUB_TERMINATION` | MutationObserver scrubbing; `isAllowedUrl` at **3,042**; `VG485_SCRUB_TERMINATION` 3,045–3,099 with `VG485_FRAME_TAGS` 3,046, `vg485ScrubFrame` 3,052, `vg485NeutraliseUrlAttr` 3,065 and `guard.scrubNode` at **3,078**; `startObserver` at 3,101. |
| 3,116–3,122 | `document.write` own-property stub | `vg477WriteStub` at 3,117. |
| 3,123–3,137 | `VG478_SHARE_ASSERTION_ONLY` | Reads, and does not write, the core's `navigator.share` lock. |
| 3,138–3,144 | `VG495_GUARD_FIXED_MEMBERS` | Defines the guard's `policy`, sink functions, `dom` wrapper, `scrubNode` and `vg485` as non-writable, non-configurable properties; counters and `observer` stay writable (V4.9.5). |
| 3,145–3,147 | guard close | Publication and end of the IIFE. |
| 3,149–3,153 | `VGHTML` | Shared safe-markup accessor. |
| 3,155–3,171 | `VG478_VGDOM_EXPORT` | `VGDom` at **3,157**, the named boundary for every dynamic-markup write; `setActionHTML` at 3,165 is the only route that keeps action attributes (VG487-01). From V4.9.5 `_g` reads the guard through the script binding `VitalGuardTrustedTypesGuard` at 3,159, not through `window`. |
| 3,173–3,211 | `VitalGuardCopyTextOnly` | Clipboard-only hand-off; `VitalGuardCopyOnly` at 3,211. |
| 3,213–3,265 | configuration | `APP_VERSION` **3,214**, `DB_NAME` 3,217, `DEFAULT_THRESHOLDS` 3,236, `normalizeThresholds` 3,242, `LEASH_PRESETS` 3,252, `PERF_PROFILES` 3,259, `ZONE_ORDER` 3,265. |
| 3,267–3,275 | utilities | `clamp` 3,269, `median` 3,270. |
| 3,276–3,277 | `VG474_CSPRNG_FAILCLOSED` | Start marker at 3,277. |
| 3,278–3,295 | `VG478_CSPRNG_SOURCE_SEAM` | `vg474SecureBytesFrom` 3,280, `vg474SecureBytes` 3,292. From V4.9.8 both are `const` function expressions, not properties of `window` (role comment at 3,291). |
| 3,296–3,459 | `VG482_LIFECYCLE_GENERATION` | `VitalGuardLifecycleV482` **3,299** (channels, `capture` 3,313, `isCurrent` 3,317, `noteStale` 3,322, `bump` 3,335, `defer` 3,349, `snapshot` 3,366); `VitalGuardStoreOutcomeV482` 3,391; `VGObjectUrl` 3,425. |
| 3,460–3,529 | `VG483_DIAGNOSTICS_AND_ENVELOPE_SCHEMA` | `VG483_ENVELOPE_KEYS` **3,463**; `VitalGuardDiagnosticsV483` 3,465 with `noteImport` 3,475, `classifyImportError` 3,480 (accepts both record labels at 3,490, V4.9.2), `snapshot` 3,494. |
| 3,530–3,563 | `VG474_IDENTITY_OBSERVATION_STORE` | `vg474NoteIdentityObservation` at 3,533. |
| 3,564–3,586 | `genRescueId`, `genLocalIdSuffix` | CSPRNG identifiers with rejection sampling; `genLocalIdSuffix` at **3,573**. `VG474_CSPRNG_FAILCLOSED` end marker at 3,586. |
| 3,587–3,599 | utilities | `fmtAgo` 3,588, `safeJson` 3,596, `nowMs` 3,599. |
| 3,601–3,611 | `ETHICAL_MANIFEST` | Frozen licence, purpose and project principles; object at **3,602**. |
| 3,613–3,669 | `EthicalGuard` | Runtime validation of the manifest declarations; object at **3,614**. |
| 3,671–3,672 | shared state | `perfProfile` and `globalLastProcessMs`. |
| 3,674–3,786 | `AudioEngine` | Zone alerts, siren, volume, optional keepalive; object at **3,675**. |
| 3,788–3,805 | `Toast` | Transient status and error messaging; object at **3,789**. From V4.9.6 the text passes `vg496T` at 3,797, after urgency is decided on the English source. |

---

## Part 7 — Internationalisation
**Lines 3,806–5,628** · a single IIFE assigned to `I18N`

| Lines | Identifier | Contents |
|---:|---|---|
| 3,807–3,808 | `I18N` | Module open. |
| 3,809–3,810 | storage keys | `vg_lang_v41`, legacy `vg_lang_v412`. |
| 3,811 | `RTL_LANGS` | Right-to-left language set; currently `ar` only. |
| 3,813 | `STR` | Dictionary root. From V4.9.7 `app_disclaimer`, `hook_html`, `hero_body` and `hero_pillars_html` in all seven languages describe network outages and off-grid use instead of censorship, surveillance or shutdowns; the sentences stating that the app is not disguised and not protected against inspection are unchanged. |
| 3,814–3,845 | `en` | English strings. |
| 3,846–3,877 | `ko` | Korean strings. |
| 3,878–3,909 | `ar` | Arabic strings. |
| 3,910–3,941 | `ja` | Japanese strings. |
| 3,942–3,973 | `fr` | French strings. |
| 3,974–4,005 | `zh-TW` | Traditional Chinese strings. |
| 4,006–4,038 | `es` | Spanish strings. |
| 4,040 | `HTML` | Translated markup root. |
| 4,041–4,465 | `HTML.tips` | Guide and field-notes panels, seven languages; the first card describes the build as a technology demonstration with Bluetooth tags (V4.9.1). From V4.9.8 the “why offline matters” card in all seven languages speaks of outages, off-grid sites and unreliable connectivity (title and first sentence). |
| 4,467–5,018 | `HTML.help` | Help panels, seven languages; the first card states that the interface does not disguise the app (V4.9.1) and that this is a pre-audit build, not for field use prior to independent review (V4.9.3). |
| 5,020–5,415 | `HTML.legal` | Legal and about panels, seven languages; the about item on phones states that real-device testing is pending (V4.9.2). |
| 5,417–5,531 | v4.2 additions | Language menu strings and the first-run notice, merged into the dictionaries. |
| 5,533–5,539 | `currentDict`, `t` | Lookup with English fallback. |
| 5,540–5,547 | `setLang` | Language switch with persistence. |
| 5,548 | `getLang` | Current language. |
| 5,550–5,613 | `apply` | Applies strings to the DOM; `lang` and `dir` set at **5,552–5,554**. From V4.9.7 it also refreshes the context-gate texts through `VitalGuardContextGate.refreshText()` at 5,560. |
| 5,615–5,625 | `init` | Restores the stored language on boot. |
| 5,627–5,628 | module close | Public surface `{ init, apply, t, setLang, getLang, HTML }`. |

---

## Part 8 — Dialogs, wipe and storage helpers
**Lines 5,629–5,944**

| Lines | Identifier | Contents |
|---:|---|---|
| 5,630–5,843 | `SecurePrompt` | In-app input dialog replacing the browser `prompt()`; object at **5,631**. `ensure` 5,635, `open` 5,673, masking toggle 5,721–5,722, `close` 5,762, `cancel` 5,766, `pending` 5,771, `cancelForLock` 5,772, `submit` 5,782, `askPassphrase` 5,815, `askText` 5,831. Public surface `{ open, askPassphrase, askText, pending, cancelForLock, prime }` (`prime` added in V4.8.9) at **5,842**. From V4.9.6 title, message, hint, button labels and placeholders pass `vg496T` (5,677–5,681, 5,708, 5,719, 5,723, 5,739); the hint is translated part by part through `VitalGuardSecurityTextV496.hint` before `VGDom.setHTML`. From V4.9.7 `askPassphrase` (5,815) refuses at **5,816–5,817**, before any dialog opens, when `VitalGuardContextGate.cryptoUsable()` is false; a failure of the check also refuses. |
| 5,845–5,899 | `ConfirmModal` | Dialog replacing the browser `confirm()`; object at **5,846**. Destructive variants place initial focus on Cancel at **5,896**. From V4.9.6 title, message and button labels pass `vg496T` (5,884–5,887). |
| 5,900–5,901 | dialog start-up | `SecurePrompt.prime()` and `ConfirmModal._ensure()` create both dialogs when the script loads, so their element ids exist before any dynamic markup can claim them (V4.8.9). |
| 5,903–5,923 | `Security` | Object at **5,904**. `fullWipe()` **5,905–5,920** clears the store, deletes the IndexedDB database, deletes caches whose key begins with `vitalguard-ai` (**5,913**) and unregisters Service Workers within the current scope (**5,915–5,917**). `maybeAutoWipeOnClose()` at **5,922** returns `false`. |
| 5,925–5,935 | storage wrappers | `safeLocalStorageGet` 5,926, `safeLocalStorageRemove` 5,927, `safeLocalStorageKeys` 5,928, `safeLocalStorageSet` 5,929; the setter returns `false` on quota exhaustion rather than throwing. |
| 5,936–5,944 | encoders | `_vgE` HTML escaping at 5,937, `_vgI` identifier filtering at 5,944. |

---

## Part 9 — Storage, signal model, QR, voice and BLE
**Lines 5,945–7,799**

| Lines | Identifier | Contents |
|---:|---|---|
| 5,946–6,104 | `Store` | IndexedDB with localStorage fallback; object at **5,947**. Members: `init` 5,950, `savePet` 5,971, `getAllPets` 5,984, `_lsPets` 5,995, `deletePet` 6,001, `clearAll` 6,008, `saveSetting` 6,015, `getSetting` 6,027, `saveAI` 6,039, `getAI` 6,051, `saveBlob` 6,063, `getBlob` 6,081. The vault later rebinds these members (Part 16). |
| 6,106–6,138 | `KalmanRSSI` | Signal smoothing; class at **6,107**. |
| 6,140–6,174 | `DistanceEstimator` | Filtered RSSI and calibration to approximate distance; class at **6,141**. |
| 6,176–6,233 | `QLearningLite` | Small on-device reinforcement model; class at 6,177. |
| 6,235–6,266 | `BehavioralFingerprint` | Per-tag signal pattern learning and similarity output; class at 6,236. |
| 6,268–6,277 | `RingBuffer` | Bounded recent-sample storage; class at 6,269. |
| 6,279–6,501 | `Pet` | Tag state, RSSI history, zone transitions, thresholds, alerts, ambiguity state, AI state, serialisation; class at **6,280**. Members: `getMinInterval` 6,322, `ingestRaw` 6,331, `processRssi` 6,351, `markLost` 6,430, `signatureStrength` 6,470, `toJSON` 6,483. |
| 6,503–6,526 | QR component notice | Project Nayuki attribution and MIT licence text. |
| 6,526–7,367 | `qrcodegen` | Vendored QR encoder; namespace bodies at 6,528–7,306, 7,308–7,333 and 7,335–7,367. |
| 7,369–7,419 | `QRGenerator` | Local wrapper that renders a payload to canvas; `generate` at 7,371. |
| 7,421–7,492 | `VoiceRecall` | Records, stores and plays a short local clip; object at **7,422**. |
| 7,494–7,557 | `VoiceAnnouncer` | Local speech output for zone changes. `VG485_LOCAL_VOICE_ONLY` 7,495–7,546; `vg485PickLocalVoice` at 7,497; object at **7,510**; `localVoice` at 7,518. |
| 7,559–7,592 | matching helpers | `_mfgPrefixHexFromEvent` **7,560**, `_matchEvidenceV455Base` **7,576**, `matchScore` **7,585**, `routeAdvertisement` **7,586**. |
| 7,594–7,799 | `BLE` | Scan engine; object at **7,595**. Members: `checkSupport` 7,621, `supportVerdict` 7,625, `_resetCounters` 7,632, `markAdv` 7,640, `congestionLevel` 7,653, `_buildTrackFilters` 7,660, `startScan` 7,675, `stopScan` 7,751, `restartScan` 7,764. |

---

## Part 10 — Screens and feature modules
**Lines 7,800–9,508**

| Lines | Identifier | Contents |
|---:|---|---|
| 7,801–8,243 | `Wizard` | Registration flow; object at **7,802**. Members: `isOpen` 7,818, `open` 7,822, `close` 7,849, `_showStep` 7,861, `_startScan` 7,886 (names the reason when scanning is unavailable, 7,901–7,903), `_startDemoScan` 7,920, `_vg474EvictStalest` 7,942, `handleAdv` 7,956, `_tagLikelihood` 7,999, `_renderCandidates` 8,018, `selectCandidate` 8,058, `_goStep2` 8,089, `skipVerify` 8,135, `goStep3` 8,141, `_buildIconPicker` 8,154 (offers the ten neutral icons, 8,155–8,156), `pickIcon` 8,161, `rescan` 8,166, `_currentCandidateMedian` 8,175, `recordCalib` 8,181, `clearCalib` 8,190, `save` 8,197. Contains marker `VG474_CANDIDATE_TABLE_BOUND` at **7,939–7,997**. |
| 8,245–8,379 | `SOS` | Object at **8,246**. Members: `holdStart` 8,254, `holdEnd` 8,255, `activate` 8,257, `deactivate` 8,267, `_startStrobe` 8,275, `updateHC` 8,282, `updateSnapshot` 8,305, `saveLocation` 8,323, `shareMessage` 8,341, `renderPetSelect` 8,357, `selectPet` 8,368. The rescue-ID line of the snapshot is escaped at 8,316 (VG488-01). |
| 8,381–8,600 | `Emergency` | Personal emergency mode; object at **8,382**. Members: `load` 8,392, `save` 8,399, `open` 8,408, `close` 8,413, `render` 8,417, `saveFromUI` 8,475, `toggleShake` 8,483, `requestMotionPermission` 8,490, `holdStart` 8,504, `holdEnd` 8,505, `activate` 8,507 (writes the form values back through `save` at 8,512 before the siren starts), `deactivate` 8,546, `_startStrobe` 8,562, `getPayload` 8,570 (field separators removed from each value, 8,571–8,573, V4.9.2), `share` 8,576, `handleMotion` 8,581. Motion listener registered at 8,600. From V4.9.7 `Emergency.data` is cleared by the lock purge unless the user keeps the card visible (Part 16, `VG497_EMERGENCY_LOCK_PURGE`) and is read again on unlock (13,595). |
| 8,602–8,886 | `Detail` | Tag detail overlay; object at **8,603**. Members: `open` 8,606, `close` 8,620, `render` 8,625, `setLeash` 8,790, `updateThreshold` 8,802, `toggleAI` 8,817, `suggestAI` 8,824, `applySuggestion` 8,854, `aiFeedback` 8,869, `resetQ` 8,879. Escaped outputs added in V4.8.8 (VG488-01): trend arrow 8,657, rescue ID 8,690; QR payload separator handling 8,786. From V4.9.5 the record id passes `_vgI()` in both re-register buttons (8,677, 8,764), the QR canvas id (8,693) and its lookup (8,787). |
| 8,888–8,920 | `Nav` | Panel switching and tab state; object at **8,889**, `go` at 8,891. |
| 8,922–9,077 | `Settings` | Object at **8,923**. Members: `load` 8,938, `_updateToggles` 8,957, `_updatePerfUI` 8,971, `_updateVolumeUI` 8,977, `toggle` 8,986, `toggleNotif` 9,000, `setPerf` 9,027, `setVolume` 9,037, `renderPetList` 9,044, `removePet` 9,061, `resetApp` 9,071. From V4.9.7 the preference `showEmgWhenLocked` defaults to `false` (8,934). |
| 9,079–9,094 | `DataManager` | Export and import entry points; object at **9,080**. The import call reaches `window.VitalGuardHardenedImport` at **9,089**. |
| 9,096–9,097 | `CAPABILITY_MANIFEST_PANEL` | Start marker. |
| 9,098–9,262 | `VG472CapabilityManifest` | Object at **9,098**. Members: `vg473ParseMachineMeta` 9,127, `vg473Drift` 9,144, `drift` 9,197, `render` 9,211, `mount` 9,252. Contains marker `VG473_CAPABILITY_DRIFT` at **9,112–9,210**. Published as `VitalGuardCapabilityManifest` at 9,262. |
| 9,263 | `CAPABILITY_MANIFEST_PANEL` | End marker. |
| 9,265–9,281 | `Help` | Multilingual help overlay; object at **9,266**. Members: `open` 9,267, `close` 9,274, `_content` 9,277. |
| 9,283–9,298 | `Legal` | Licence, privacy and limitations overlay; object at **9,284**. |
| 9,300–9,328 | `Lang` | Language selection overlay; object at **9,301**. |
| 9,330–9,439 | `Diag` | Diagnostics; object at **9,331**. Members: `open` 9,332, `close` 9,336, `snapshot` 9,338, `render` 9,397, `copy` 9,423, `download` 9,428. |
| 9,441–9,508 | `Coach` | Local suggestions and one-tap actions; object at **9,442**. |

---

## Part 11 — Application core
**Lines 9,509–9,995**

| Lines | Identifier | Contents |
|---:|---|---|
| 9,510–9,995 | `App` | Object at **9,511**. Members: `init` 9,521, `initFirstRunBanner` 9,591, `dismissFirstRun` 9,608, `resetTimers` 9,613, `toggleMonitoring` 9,621, `toggleDemo` 9,650, `_startDemo` 9,666, `_stopDemo` 9,672, `_demoTick` 9,676, `setTrackMode` 9,695, `addPet` 9,711, `onAdvertisement` 9,717, `triggerAlert` 9,742, `_watchdog` 9,758, `renderPetChips` 9,784, `focusFromChip` 9,801, `render` 9,812. PWA support (in-memory manifest, install prompt) sits inside the object: section comment 9,941, `registerPWA` 9,941, `setupInstallBanner` 9,965. In `render`, the trend arrow at 9,923 and the rescue ID at 9,925 are escaped (VG488-01). From V4.9.5 the home card passes the record id through `_vgI()` at 9,902. From V4.9.7 `init` calls `VitalGuardContextGate.applyUI()` at 9,523, and the base `triggerAlert` (9,742) no longer posts a system notification; the effective definition is the single alert gate in Part 18. |

---

## Part 12 — Platform services and on-device AI
**Lines 9,996–10,598** · opens the feature-module IIFE at 9,998, which closes at 12,636

| Lines | Identifier | Contents |
|---:|---|---|
| 9,997–9,998 | IIFE open | Feature modules: reset centre, error shield, on-device AI pack. |
| 9,999–10,028 | `Sanitizer` (secondary) | Closure-local compatibility sanitiser for later modules; object at **10,000**; `name` carries the VG487-04 mapping at 10,004; from V4.9.4 `name` (10,001) and `text` (10,013) drop the characters of `VG494_INVISIBLE`. From V4.9.5 the object is frozen at 10,028. |
| 10,030–10,038 | `sleep`, `downloadText` | `sleep` 10,030, `downloadText` 10,031. |
| 10,040–10,106 | `ErrorShield` | Bounded crash capture; object at **10,041**. Members: `load` 10,047, `_schedulePersist` 10,057, `capture` 10,066, `hook` 10,082, `clear` 10,100. |
| 10,108–10,172 | `Capabilities` | Browser feature detection; object at **10,109**. Members: `battery` 10,110, `computeSync` 10,116, `badgeHTML` 10,137, `renderHTML` 10,141. |
| 10,174–10,185 | `Accessibility` | Applies accessibility preferences to the document root; object at **10,175**. |
| 10,187–10,218 | `WakeLockManager` | Screen wake lock during monitoring; object at **10,188**. |
| 10,220–10,261 | `KNNLite` | Nearest-neighbour classifier; class at **10,221**. |
| 10,263–10,311 | `RLSCalibrator` | Recursive least-squares calibration; class at **10,264**. |
| 10,313–10,400 | `IsolationForestLite` | Anomaly detection; class at **10,314**. |
| 10,402–10,472 | `AIPackV4` | Per-tag orchestration; object at **10,403**. Members: `attachPet` 10,406, `featureVector` 10,415, `onPetProcessed` 10,425, `learnFromFeedback` 10,450, `exportState` 10,455, `explain` 10,465. |
| 10,474–10,568 | `ConductorAI` | Health assessment and remediation suggestions; object at **10,475**. Members: `init` 10,483, `refreshBattery` 10,490, `batteryInfo` 10,501, `compute` 10,510, `tick` 10,561. |
| 10,570–10,598 | `SafeMode` | Reduced-function fallback; object at **10,571**. |

---

## Part 13 — Reset, encrypted backup and UI injection
**Lines 10,599–10,973**

| Lines | Identifier | Contents |
|---:|---|---|
| 10,600–10,601 | `DESTR_RESET_CENTER` | Start marker. |
| 10,602–10,745 | `ResetCenter` | Object at **10,602**. Members: `ensureUI` 10,603, `open` 10,618, `close` 10,623, `render` 10,627, `soft` 10,673, `_confirmHard` 10,687, `hard` 10,697, `factory` 10,713. From V4.9.6 `_confirmHard` asks for the shown four-digit code through `vg496ConfirmCode` (10,688); the typed English word is gone. |
| 10,746 | `DESTR_RESET_CENTER` | End marker. |
| 10,748–10,809 | `CryptoBox` | Earlier encrypted export and import path; object at **10,749**. Members: `supported` 10,750, `_b64` 10,753, `_u8` 10,758, `_deriveKey` 10,764, `_aad` 10,778, `encryptString` 10,783, `decryptToString` 10,801. PBKDF2 parameters at 10,771. After start-up no route reaches it: the importer and both export routes are replaced (14,621, 14,913). |
| 10,811–10,973 | `V40UI` | Injects advanced settings, accessibility, diagnostics, coach and encrypted-export controls; object at **10,812**. Members: `inject` 10,815, `renderSafeBanner` 10,889, `exportEncrypted` 10,917 (replaced at start-up by the confirmed `DataManager.exportAll`, 14,913), `showPitch` 10,966. |

---

## Part 14 — Compatibility patches and v4.1 extensions
**Lines 10,974–12,287**

| Lines | Identifier | Contents |
|---:|---|---|
| 10,975–11,056 | patch: settings | New preferences and toggles; `Settings.resetApp` routed to the reset centre at 11,056. From V4.9.7 `showEmgWhenLocked` is loaded at 10,997, its toggle is drawn at 11,019–11,020 and its confirmation toast is at 11,045–11,047. |
| 11,058–11,062 | patch: BLE filters | Scan-filter toggle. |
| 11,064–11,098 | patch: pet AI attach | AI attachment and sanitisation; `Pet.prototype.toJSON` 11,065, `processRssi` 11,083, `markLost` 11,092. |
| 11,100–11,143 | patch: detail feedback | Feedback routed into KNN learning, extended explanation text. |
| 11,145–11,162 | patch: wizard and emergency | Input sanitisation on save paths. |
| 11,164–11,212 | patch: init and monitoring | Wake lock, conductor and error shield integration. |
| 11,214–11,226 | patch: diagnostics | Capabilities, error log and battery in the snapshot. The earlier `Diag.render` and `Diag.download` overrides that followed here were superseded and removed in V4.9.7; the effective definitions are the redacted ones in Part 15. |
| 11,227–11,236 | patch: coach card | `Coach.compute`. The earlier `Coach.render` override (with its unused `VitalGuardActionRegistry`) was superseded and removed in V4.9.7; the effective definition is the coach action registry in Part 15. |
| 11,238–11,250 | patch: legal and about | Text corrections. |
| 11,252–11,261 | patch: SOS snapshot | Sanitisation of the location snapshot. |
| 11,263–11,284 | alert-preference helpers | `V41_MAX_ACTIVE_PETS` 11,264, `V41_DEFAULT_ALERT_PREFS` 11,266, `V41_ZONE_RANK` 11,273, `v41ZoneRank` 11,275, `v41EnsureAlertPrefs` 11,277. |
| 11,286–11,327 | lost-state correction | Repeated LOST transitions and battery-suspect handling. |
| 11,330–11,347 | active-tag limit | Maximum of ten active monitored tags. |
| 11,349–11,434 | `V41UI` | Object at **11,350**; alert-distance slider converting a 2–15 m setting into thresholds. |
| 11,436–11,470 | Calibration Pro — shims | Compatibility guards for base-wizard methods. |
| 11,472–11,643 | Calibration Pro — logic | Calibration state, model label, reset, and the `Wizard.save` override at 11,559. |
| 11,645–11,723 | Calibration Pro — wizard UI | `V41UI.injectWizardCalibPro` 11,645, `V41UI.renderWizardCalibPro` 11,693. |
| 11,725–11,855 | Calibration Pro — detail UI | `V41UI.injectDetailCalibPro` 11,725. |
| 11,857–11,940 | per-tag alert UI | `V41UI.injectDetailAlertPrefs` 11,857. |
| 11,942–11,962 | Rescue Pack v1 — encoding | `b64urlEncodeUtf8` 11,944, `b64urlDecodeUtf8` 11,954. |
| 11,964–12,004 | Rescue Pack v1 — routing | Pack and assist entry points; `App.onAdvertisement` 11,983 and BLE filter builder 11,990 extended for assist mode. |
| 12,006–12,114 | Rescue Pack v1 — UI | `V41UI.injectSOSRescuePack` 12,006. The earlier `V41UI.renderRescueAssist` was superseded and removed in V4.9.7; the effective definition is in Part 17. |
| 12,116–12,134 | injection bridges | `Detail.render` 12,117–12,124 and `V40UI.inject` 12,127–12,134 extended to include v4.1 blocks. |
| 12,136–12,219 | diagnostics self-test UI | User-triggered local test; `Diag.runQuickTest` 12,148. |
| 12,221–12,287 | extended-field persistence | Saves and restores alert preferences, alert distance, disabled state and lost-event history. |

---

## Part 15 — Final hardening layer
**Lines 12,288–12,636**

| Lines | Identifier | Contents |
|---:|---|---|
| 12,289–12,295 | layer opening | IIFE at 12,290 and helper functions `vgToast` 12,293, `vgEscape` 12,294, `vgSafeZone` 12,295. |
| 12,297–12,332 | `VG478_NETWORK_GUARD_VERIFIER` | `RuntimeNetworkGuard` at **12,299**, a verifier that assigns nothing; published as `VitalGuardRuntimeNetworkGuard` at 12,331. |
| 12,334–12,364 | `ExternalNavigationGuard` | Blocks `http(s)`, `mailto`, `tel` and `sms` navigation from the shell; object at **12,334**. |
| 12,366–12,401 | copy-only sharing | `copyOnly` 12,366; SOS and emergency share become copy-only. |
| 12,404–12,414 | detail render wrapper | Ensures injected v4.1 UI runs after the base DOM is painted. |
| 12,416–12,446 | coach action registry | Replaces function-string injection in `Coach.render`. |
| 12,449–12,470 | Rescue Pack share | Share and SMS paths become copy-only. |
| 12,472–12,485 | emergency call link | Copy-only in zero-egress mode. |
| 12,487–12,508 | decoded pack hardening | Size, expiry, schema and text checks. |
| 12,510–12,521 | label hardening | Source and contact labels remain non-clickable after re-render. |
| 12,523–12,562 | self-test sanity override | Removes undefined locals and navigation side effects from the test path; IIFE close at 12,562. |
| 12,564–12,578 | audit hardening | `AuditHardening` at **12,567**, import limits declared there; encrypted export binding at 12,574–12,578. |
| 12,580–12,596 | `WP6C_IMPORT_BOUNDARY` | Start marker at **12,582**. `assertJsonShape` 12,585 within `VG474_JSON_SHAPE_KEYS` 12,584–12,586; `sanitizeThresholds` 12,590, `sanitizeSignature` 12,591, `sanitizeDistanceCalib` 12,592, `sanitizeAlertPrefs` 12,593, `sanitizePet` 12,594, `sanitizeSettings` 12,596. End marker at **12,597**, after `sanitizeSettings`. |
| 12,597–12,600 | hardened import handler | `doImportData` disabled at 12,598; first assignment of `window.VitalGuardHardenedImport` at **12,599**. |
| 12,602–12,606 | `redactedSnapshot` | Diagnostic redaction; function at **12,602**. |
| 12,608 | boot-once installation | One-time installation of the final wrappers. |
| 12,610–12,634 | `VG473A_SCOPE_EXPORT` | Closure-local accessibility, alert-preference and UI helpers exposed to later modules. |
| 12,636 | IIFE close | Closes the feature-module IIFE opened at 9,998. |

---

## Part 16 — Crypto, vault, lock lifecycle and BLE identity
**Lines 12,637–14,098** · opens the remediation IIFE at 12,639, which closes at 14,652

| Lines | Identifier | Contents |
|---:|---|---|
| 12,638–12,642 | remediation opening | IIFE at 12,639; `V41UI` alias at **12,642**. |
| 12,644–12,656 | `V455` | Frozen configuration. `iterations:600000` **12,649**, `maxImportBytes` **12,650**, `maxTextChars` **12,651**, `maxPets` **12,652**, `maxVoiceChars` **12,653**, `rescueMaxChars` **12,654**, `rescueLifetimeMs` **12,655**. |
| 12,658–12,679 | support helpers | `v455Toast` 12,659, `v455Clone` 12,660, `v455RandomId` 12,664, `v455Download` 12,668, `v455BlobToDataUrl` 12,676. |
| 12,680–12,689 | `VG477_AUDIO_MIME_ROUNDTRIP` | `VG477_AUDIO_DATA_URL` 12,682, `vg477SafeAudioDataUrl` 12,683, `VitalGuardAudioUrlPolicyV477` 12,688. |
| 12,690–12,702 | `v455DataUrlToBlob` | Data-URL decoding under the audio policy. |
| 12,704–12,705 | `WP6A_CRYPTO_CORE` | Start marker. |
| 12,706–12,793 | `V455Crypto` | Object at **12,706**. Members: `b64` 12,708, `u8` 12,709, `b64url` 12,710, `fromB64url` 12,711, `derive` 12,712, `aad` 12,718, `encryptPassphrase` 12,719, `decryptPassphrase` 12,726, `vg472LegacyFieldCheck` 12,739, `vg473LegacyPrecheck` 12,756, `vg472LegacyGate` 12,774, `decryptLegacyBackup` 12,779, `sha256Text` 12,791. Contains markers `WP6A_LEGACY_DECRYPT` **12,738–12,788** and `VG473_LEGACY_PRECHECK` **12,754–12,773**. The object closes at **12,793**. From V4.9.5 `decryptPassphrase` refuses a call that states no purpose at **12,730**. From V4.9.6 `vg472LegacyGate` (12,774) asks for the shown code through `vg496ConfirmCode` at 12,776. |
| 12,794 | crypto export | `window.VitalGuardCryptoV455`. |
| 12,795 | `WP6A_CRYPTO_CORE` | End marker, after the export. |
| 12,797–12,820 | `TriChoiceModalV455` | Merge, replace or cancel dialog; object at **12,798**. Escape resolves to cancel at **12,812**. From V4.9.6 title, message and button labels pass `vg496T` (12,806–12,810). The dialog closes by removing its backdrop, which `ModalA11y` now releases (14,997). |
| 12,822–12,831 | quota-safe write helper | Fails a write visibly rather than removing existing records. |
| 12,833–12,836 | legacy store | `V455LegacyStore` at **12,834**. |
| 12,837–12,866 | `VG475_VAULT_KEYSPACE_GUARD` | `VG475_RESERVED_MAP_KEYS` 12,839, `vg475VaultKey` 12,845, `vg475VaultMap` 12,851, `vg475VaultAssign` 12,862. |
| 12,867–12,963 | `VG480_VAULT_IDLE_LOCK` | Start marker at 12,868; `vg480ClearPlaintextCaches` 12,871, `vg481CacheClearRecord` 12,938, `vg481LockReadback` 12,941. |
| 12,964–13,254 | `VG482_LOCK_PURGE` | `VG482_EMERGENCY_EXCEPTION` 12,968, `vg482BuildPurgeRegistry` 13,019, `vg482PurgeSensitiveDom` 13,084, `vg482DomReadback` 13,126, `vg482LockSyncPhase` 13,193, `vg482LockAsyncTail` 13,219, `vg482FullReadback` 13,243, `vg482LockRecord` 13,253. From V4.9.7 the emergency elements are an exception to the purge only while the user keeps the card visible: sub-block `VG497_EMERGENCY_LOCK_PURGE` at **12,969–13,000** with `vg497EmergencyKeptOnLock` 12,970, `vg497PurgeEmergencyCard` **12,976** (clears `Emergency.data`, the name and note lines, the copy button, the QR canvas and the configuration form; leaves the siren and strobe running) and `vg497EmergencyCardClear` 12,994; `vg482IsException` returns false at 13,042 unless the card is kept; the purge step `emergency.card` at 13,116 and the read-back `emergencyCardCleared` at 13,132. |
| 13,255 | `VG480_VAULT_IDLE_LOCK` | End marker. |
| 13,256–13,332 | `VG488_VAULT_INPUT_POLICY` | `VG488_BOOL_SETTINGS` 13,258, `VG488_TEXT_SETTINGS` 13,261, `VG488_PERF_MODES` 13,262, `vg488Counters` 13,263, `vg488Own` 13,264, `vg488RescueId` **13,266**, `vg488DropUnlessFinite` 13,271, `vg488VaultPet` **13,275**, `vg488VaultSettings` **13,303**, `vg488MigrationNotice` 13,315; `window.VitalGuardVaultInputPolicyV488` at **13,323**. |
| 13,333–13,379 | `VG489_VAULT_REVISION` | V4.8.9. `VG489_REV_KEY` 13,335, `vg489RevisionOf` 13,338, `vg489IsRollback` 13,341, `vg489SeenRevision` 13,342, `vg489NoteRevision` 13,346, `vg489StampRevision` **13,350**, `vg489AcceptRevision` **13,358** (warning before an older vault copy is opened), `vg489ConfirmSharedStorage` **13,371** (consent before a vault is created under `file://`); `window.VitalGuardVaultRevisionV489` at **13,375**. |
| 13,380–13,381 | `WP6B_SECURE_VAULT` | Start marker. |
| 13,382–13,390 | `VG494_SENSITIVE_GATE` | `vg494SensitiveAllowed` at **13,384** (V4.9.4): returns `VitalGuardEarlyGuardV479.atLoad.ok` and shows a refusal message when it is false. Called by `unlockPrompt` (13,519), `createOrMigrate` (13,528) and `v455HandleImport` (14,588). |
| 13,391–13,609 | `SecureVaultV455` | Object at **13,391**. Members: `empty` 13,394, `normalize` 13,395, `rawGetEnvelope` 13,419, `rawPutEnvelope` 13,427, `rawDeleteEnvelope` 13,433, `vaultAad` 13,437, `decryptVault` 13,438, `encryptState` 13,450, `persist` 13,458, `atomicUpdate` 13,471, `invalidateWrites` 13,485, `finishInvalidation` 13,487, `collectLegacy` 13,488, `hasData` 13,500, `clearLegacyPreservingVault` 13,501, `initialize` 13,507, `unlockPrompt` 13,517, `createOrMigrate` 13,527, `clearAllRaw` 13,538, `isLocked` 13,549, `idleMinutes` 13,550, `setIdleMinutes` 13,551, `noteActivity` 13,564, `lock` 13,575, `unlock` 13,581, `atomicUpdateStrict` 13,599, `summary` 13,608. The object closes at **13,609**. From V4.8.8 `normalize` calls `vg488VaultPet` at 13,404 and `vg488VaultSettings` at 13,414, and the `createOrMigrate` prompt carries `vg488MigrationNotice` at 13,531. From V4.8.9 `persist` stamps the revision at 13,462 and records it at 13,465, `unlockPrompt` checks it at 13,523, and `createOrMigrate` asks for consent at 13,530 when opened from `file://`, and records the revision at 13,536. From V4.9.7 `unlock` reads the emergency profile again at 13,595. |
| 13,611 | vault export | `window.VitalGuardSecureVaultV455`. |
| 13,612 | `WP6B_SECURE_VAULT` | End marker, after the export. |
| 13,613–13,696 | `VG480_ENVIRONMENT_MODE` | `EnvironmentModeV480` at **13,615**; published as `VitalGuardEnvironmentModeV480` at 13,695. `storageIsolation` at 13,655 and the banner clause at 13,667 (VG488-02). Mode names are `HOSTED_ORIGIN` (renamed from `PROTECTED_ORIGIN` in V4.8.9) and `OFFLINE_COMPATIBILITY`; the mode decision is at 13,626. |
| 13,698–13,729 | `VG480_IDLE_LIFECYCLE` | Idle and page-hide wiring 13,700–13,714; `VitalGuardVaultLockV480` at **13,715**; purge registry build at 13,728. |
| 13,731 | `Store.init` | Store initialisation rebound onto the vault. |
| 13,732–13,762 | `VG481_LOCKED_STORE_REFUSAL` | `vg481StoreRefusal` at 13,735; `Store.savePet` 13,751 to `Store.saveBlob` 13,761 rebound onto the vault, `Store.saveSettingStrict` at 13,757. |
| 13,763 | `Store.getBlob` | Rebinding at 13,763. |
| 13,765–13,782 | data minimisation | Removes retained histories from persisted state at 13,765–13,774 and disables page-close auto-wipe at 13,776–13,782. |
| 13,784–14,010 | `VG473_BLE_STATE_MACHINE` | `VitalGuardCloneStateV473` at **13,786**: `CFG` 13,788, `STATES` 13,799, `KINDS` 13,805, `normalize` 13,829, `incidentOpen` 13,852, `closeIfQuiet` 13,857, `state` 13,865, `raise` 13,887, `acknowledge` 13,939, `clear` 13,958, `allowsSafe` 13,973, `allowsAlert` 13,974, `allowsDirection` 13,975, `snapshot` 13,978, `mockRecord` 13,999. Contains marker `VG474_EPISODE_ELIGIBILITY` at **13,896–13,937**. |
| 14,012–14,070 | `BLEIdentityV455` | Object at **14,013**. Members: `evaluate` 14,014, `cloneState` 14,035, `raiseClone` 14,039, `acknowledge` 14,043, `isAuthenticated` 14,056, `observe` 14,057. Contains marker `BLE_IDENTITY_OBSERVE` at **14,059–14,067**. Published as `VitalGuardBLEIdentity` at 14,070. |
| 14,072–14,082 | routing rebinding | `matchScore` 14,072 and `routeAdvertisement` 14,073. |
| 14,083–14,088 | final wizard overrides | `Wizard.save` and `Wizard.goStep3` record a registration as advertisement-only, never as confirmed. The earlier `VoiceAnnouncer.zoneMessage` override here was superseded and removed in V4.9.7; the effective definition is in Part 18 (14,831). |
| 14,090–14,098 | `SOS.updateHC` wrapper | Restricted handling of the hot-cold indicator. |

---

## Part 17 — Rescue Pack v2 and transactional import/export
**Lines 14,099–14,652**

| Lines | Identifier | Contents |
|---:|---|---|
| 14,100–14,106 | `v455BuildPack` | Pack construction. |
| 14,107–14,120 | `v455ValidatePack` | allowlist rebuild of a decoded pack, function at **14,108**; `window.VitalGuardRescuePackPolicyV487` at **14,120**. |
| 14,121–14,122 | `RP_REPLAY_GUARD` | Start marker. |
| 14,123 | `V469_REPLAY_KEY` | Storage key of the replay record. |
| 14,124–14,391 | `VG480_REPLAY_LEDGER` | `VG480_LEDGER_CAP` 14,126, `VG480_MIRROR_KEY` 14,127, `vg480MakeReplayLedger` **14,130** (authoritative read and write, mirror, queue, `checkAndMarkInner`, `withCrossContextLock`, `checkAndMark`, `crossContext`, `durability`, `status`), `vg480DescribeLedgerReason` 14,339, `ReplayLedgerV480` 14,352, `VitalGuardReplayLedgerV480` 14,379. |
| 14,393–14,397 | replay API | `v455ReplaySeen` 14,394, `v455MarkReplay` 14,395, `window.VitalGuardReplayGuardV469` 14,396. The `RP_REPLAY_GUARD` end marker follows at **14,397**. |
| 14,399–14,405 | encode and decode | `SOS.buildRescuePack`, `SOS.encodeRescuePack`, `SOS.decodeRescuePack`. |
| 14,406–14,467 | `SOS.startRescueAssist` | Restricted assist entry. Contains marker `VG482_RESCUE_GENERATION_GATE` at **14,408–14,466**; check-and-mark at **14,432**; assist committed at 14,438. |
| 14,468–14,475 | assist handlers | `SOS._handleAssistAdv` and `V41UI.renderRescueAssist`. |
| 14,477–14,492 | `installRescuePackUIV455` | UI wiring; function at **14,478**. Defined but not called in this build: the file contains no call to it. The Rescue Pack card is wired by `RescueBridge` (Part 19, 15,093–15,111). |
| 14,494–14,547 | `VG495_IMPORT_CONTRACT` | V4.9.5. Start marker at 14,495; `vg495IsRecord` 14,496, `vg495Fail` 14,497, `vg495Field` 14,499 (a missing key or `null` stands for an absent value), `vg495StrictBackup` **14,506** (every record an object, every field the importer reads of its JSON type, unique ids; any deviation refuses the whole import with the record and field named), `vg495EnvelopeHeader` **14,541** (v3 header, iteration count and purpose before any prompt). End marker at 14,547. |
| 14,548–14,559 | import sanitisers | `v455AssertShape` 14,549, `v455Num` 14,550, `v455SanitizeSignature` 14,551, `v455SanitizeDistanceCalib` 14,552, `v455SanitizePet` 14,553, `v455SanitizeSettings` 14,554, `v455ParseVoice` 14,555, `v455PortableSettings` 14,556, `v455BackupData` 14,557, `v455ExportEncrypted` 14,558, `v455RecoveryBackup` 14,559. |
| 14,560–14,577 | `v455ApplyImport` | Atomic apply; the import contract runs at 14,563 before any record is sanitised (V4.9.5). From V4.9.6 replacement is confirmed by the shown code at 14,567. |
| 14,578–14,619 | `VG483_IMPORT_GENERATION_GATE` | `vg483ImportStale` 14,580, `vg483StaleError` 14,585; final handler `v455HandleImport` at **14,587**, refusing at 14,588 when the start-up check failed (V4.9.4), with legacy precheck at **14,596**, legacy approval at 14,598, envelope field list at 14,602, passphrase prompt at 14,604, decryption at 14,607 and plaintext approval by code at **14,611**. From V4.9.5 the v3 header is checked at 14,603, before the passphrase prompt. |
| 14,620–14,621 | handler assignment | `VitalGuardImportV455` 14,620; second assignment of `window.VitalGuardHardenedImport` at **14,621**, plus export binding. From V4.9.5 `VitalGuardImportV455` also exports `envelopeHeader`, and its `validate` applies the same contract (14,620). |
| 14,623–14,633 | `V455UI` | User-visible claims, diagnostics and release declarations; object at **14,624**. |
| 14,634–14,652 | late wrappers and release exports | Language, render and diagnostic wrappers; `V455UI.install()` at 14,651; IIFE close at 14,652. |

---

## Part 18 — Routing closure
**Lines 14,653–14,867**

| Lines | Identifier | Contents |
|---:|---|---|
| 14,654–14,663 | addendum opening | IIFE at 14,655 and aliases; `v455Toast` alias at **14,662**. |
| 14,665–14,695 | binding predicates | `localBinding` 14,666, `secondaryEvidenceCount` 14,670, `signalLabel` 14,678, `neutralPhrase` 14,692. |
| 14,697–14,727 | identity overrides | `B.evaluate` 14,699 and `B.metadataCloneCandidate` 14,716. |
| 14,729–14,753 | final router | `matchScore` 14,729; exact-bound `routeAdvertisement` at **14,730**. Duplicate exact binding quarantined at **14,734**; metadata-clone candidates raised at **14,737–14,740**; multiple matches raised at **14,746**; flagged states take raw signal only at **14,748–14,749**. |
| 14,755 | `signatureStrength` | Final single definition (VG479-09). |
| 14,757–14,779 | registration guard | Duplicate rejection at registration **14,764–14,765**; incident reset at **14,773**. |
| 14,781–14,811 | `normalizeBindings` and wrappers | Function at **14,782**; `persistBindingChanges` 14,797; init and hydrate wrappers. |
| 14,813–14,831 | single alert gate | `App.triggerAlert` 14,814; gate at **14,815–14,816**; `VoiceAnnouncer.zoneMessage` 14,831. The notification at 14,829 names neither the application nor the label. |
| 14,833–14,855 | card decoration | Bounded manual override at **14,841**. |
| 14,857–14,867 | detail and diagnostics | Detail render, snapshot and `VitalGuardAuditHardeningV455` export at 14,866; IIFE close at 14,867. |

---

## Part 19 — Passphrase policy, hold-to-cancel and accessibility
**Lines 14,868–15,140**

| Lines | Identifier | Contents |
|---:|---|---|
| 14,869–14,880 | `V46` | Hardening namespace at **14,872**, with `toast` 14,873, `esc` 14,874, `vault` 14,875, `vaultSummary` 14,876, `persistent` 14,877, `sessionOnly` 14,878, `isKo` 14,879, `hardenLabels` 14,880. `hardenLabels` now stamps `APP_VERSION` (VG484-02). |
| 14,881–14,882 | `PP_PASSPHRASE_POLICY` | Start marker. |
| 14,883–14,907 | `passScore` | From V4.8.9: runs of four identical characters refused at 14,889 and short mixed phrases with a year at 14,900–14,901. NFKC normalisation **14,885**, length and control checks 14,887–14,888, repeated-pattern and common-pattern checks 14,890–14,892, distinct-word rule 14,893–14,896, high-variety alternatives 14,897 and 14,902–14,905. From V4.8.9 a doubled phrase is refused at 14,890 and well-known example phrases at 14,891. |
| 14,908 | policy API | `window.VitalGuardPassphrasePolicyV469`. |
| 14,909 | `PP_PASSPHRASE_POLICY` | End marker. |
| 14,911–14,912 | `patchPrompts` | Wraps `SecurePrompt.askPassphrase`. |
| 14,913 | `patchSessionPersistence` | Rebinds `Wizard.save`, `DataManager.handleImport`, `DataManager.exportAll` and `Emergency.save` to require an active vault. Third and final assignment of `window.VitalGuardHardenedImport`, sealed non-writable and non-configurable immediately after it; `V40UI.exportEncrypted` is pointed at the confirmed `DataManager.exportAll` (V4.9.1). |
| 14,914–14,921 | remaining patches | `patchStoreToasts` 14,914, `patchRescueText` 14,915, `patchDiagnostics` 14,916, `installAll` 14,917; `VitalGuardHardeningV46` 14,920. |
| 14,923–14,936 | hold-to-cancel | Hold-to-cancel hardening; `cancelHolds` at **14,927**. |
| 14,938–14,943 | v4.6.9 opening | Accessibility, persistence and UI compatibility; IIFE at 14,939. |
| 14,945–15,013 | `ModalA11y` | Focus trap, background inerting, Escape close, opener restoration; object at **14,946**. Active-modal exception at **14,953**. From V4.9.6 `scan` at **14,997** first releases every dialog that has left the page, so the background it made inert is restored. |
| 15,015–15,039 | `Semantics` | Roles and keyboard activation for custom controls; object at **15,016**. |
| 15,041–15,077 | `Persistence` | Slider feedback with generation-safe encrypted persistence; object at **15,042**. Contains marker `DESTR_PERSISTENCE_GUARD` at **15,064–15,067**; `beforeClearAll` at **15,065**, `afterClearAll` at 15,067. |
| 15,079–15,091 | `VaultBridge` | Ensures vault creation or unlock before import and persistence; object at **15,080**. |
| 15,093–15,111 | `RescueBridge` | Rescue Pack v2 behind the existing card layout; object at **15,094**. This is the effective Rescue Pack creation path: `make` 15,100 captures a lifecycle token, asks for the passphrase through `SecurePrompt.askPassphrase`, builds the pack without location, encodes it with `SOS.encodeRescuePack`, checks the token again after the prompt and after encoding, and offers the code for copying only. Installed from the `App.init` wrapper (15,115) and the `Nav.go` wrapper for the SOS tab (15,116); it clones the buttons of the card built by `V41UI.injectSOSRescuePack` (12,006). |
| 15,113–15,120 | shell compatibility | Keeps the visual shell unchanged while preserving fail-closed routing; `VitalGuardHardeningV468` at 15,119. |
| 15,122–15,140 | v4.6.9 final audit hotfix | `capability` scope object at **15,125**; `Diag.runQuickTest` 15,127–15,137 with passphrase weak/strong vectors at 15,130; `VitalGuardHardeningV469` at 15,139. |

---

## Part 20 — Security self-test
**Lines 15,141–18,155**

| Lines | Identifier | Contents |
|---:|---|---|
| 15,142–15,143 | `VG473_SECURITY_SELFTEST` | Start marker. |
| 15,144–15,146 | harness opening | `window.VitalGuardSecuritySelfTestV473` at **15,144**. |
| 15,148–15,156 | harness helpers | `res` 15,148, `expect` 15,151, `policy` 15,154, `guard` 15,155, `cs` 15,156. |
| 15,158–15,220 | `testActionContracts` | Function at **15,159**. |
| 15,222–15,321 | `testSanitizer` | Function at **15,223**. |
| 15,323–15,443 | `testCloneStateMachine` | Function at **15,324**. |
| 15,445–15,455 | `testCapabilityDrift` | Function at **15,446**. |
| 15,457–15,492 | `testBackupPrecheck` | Function at **15,458**. |
| 15,494–15,530 | `testRuntimeFinalDefinitions` | Function at **15,495**. |
| 15,532–15,575 | `testIdentifierGeneration` | Function at **15,533**. |
| 15,577–15,626 | `testBoundedTables` | Function at **15,578**. |
| 15,628–15,655 | `testV475Boundaries` | Function at **15,629**. |
| 15,657–15,675 | `testV476Boundaries` | Function at **15,658**. |
| 15,677–15,775 | `testV478Boundaries` | Function at **15,678**. |
| 15,777–16,678 | `VG479_SELFTEST_GROUP` | `testV479Boundaries` **15,780**, `testV480Boundaries` **15,951**, `testV480ReplayLedger` **16,185**, `vg481FakeLockManager` 16,367, `testV481Boundaries` **16,380**, `testV481ReplayLedger` **16,539**, `bootCoreProbe479` **16,667**. |
| 16,680–16,861 | `testV477Boundaries` | Function at **16,681**. |
| 16,863–16,963 | `testV482Boundaries` | Function at **16,864**. |
| 16,964–17,012 | `testV483Boundaries` | Function at **16,965**. |
| 17,013–17,039 | `testV483Envelope` | Function at **17,014**. |
| 17,040–17,063 | `testV484Boundaries` | Function at **17,041**: project sanitiser identity and behaviour, and the subtitle stamp. |
| 17,064–17,221 | `testV485Boundaries` | Function at **17,065**: extended invariants, `document.open`, frame accessors and scrub seam, scrub termination, third surface pass, Function constructor, global bindings, speech voice. |
| 17,222–17,349 | `testV486Boundaries` | Function at **17,223**: V4.8.6 invariants, frame creation routes, link activation, navigation decision; VG486A-05 cases `v486a:navigation reference is the load-time URL` at **17,327** and `v486a:version-neutral names` at **17,342**. |
| 17,350–17,409 | `testV487Boundaries` | Function at **17,351**: action attributes need a declared route, reserved global ids, Rescue Pack allowlist, display names, exported groups (VG487-05). |
| 17,410–17,472 | `testV488Boundaries` | Function at **17,411**: vault input policy, migration notice, scan of the shipped script for an unescaped rescue-ID interpolation, environment report, exported group (VG488-04). |
| 17,473–17,573 | `testV489Boundaries` | Function at **17,474**: claims, environment mode names, dialog identifiers, passphrase policy, vault revision, removed toggle and size badge, release head, exported group (V4.8.9); V4.9.1 block `v491:release` at **17,527–17,543** (sealed import handler, backup route, visible wording, default label, scan of the script for unescaped stored text fields in markup templates); V4.9.2 block `v492:release` at **17,544–17,560** (import refusal labels, emergency QR fields, tag wording in every language, no earlier wording in the dictionaries; from V4.9.3 the scan at 17,558 also refuses the earlier exclusion phrase); review follow-up block at **17,561–17,571**. |
| 17,574–17,630 | `summarize`, `runAll` | Result aggregation at **17,575** and **17,580**; the V4.8.7 group is run at 17,607, the V4.8.8 group at 17,608, the V4.8.9 group at 17,609 and the V4.9.4 group at 17,610. From V4.9.5 the V4.9.5 group is run at 17,611, and the asynchronous V4.9.5 group is reported as UNAVAILABLE at 17,618 when `runAll()` is used. From V4.9.6 the V4.9.6 group is run at 17,612, and the asynchronous V4.9.6 group is reported as UNAVAILABLE at 17,619 when `runAll()` is used. From V4.9.7 and V4.9.8 the V4.9.7 and V4.9.8 groups are run at 17,613 and 17,614. |
| 17,631–17,667 | `VG494_SELFTEST_GROUP` | `testV494Boundaries` at **17,633**: early-guard identity check and notice, label characters, release head (residual (8), self-test scope), sensitive gates (V4.9.4). |
| 17,668–17,777 | `VG495_SELFTEST_GROUP` | `testV495Boundaries` at **17,670**: import types (F4), whole-import refusal (F5), envelope header (I2), fixed objects, async generator constructor, id interpolation (I3), release head; `testV495Envelope` at **17,761**: decryption without a stated purpose is refused (I1) (V4.9.5). |
| 17,778–17,863 | `VG496_SELFTEST_GROUP` | `testV496Boundaries` at **17,780**: table completeness and markup, placeholders, nested messages, start-up warning, code digits and CSPRNG, absence of typed English words, choke points, release head; `testV496Dialogs` at **17,845**: a removed dialog releases the background it made inert, checked with a hidden probe (V4.9.6). |
| 17,865–17,923 | `VG497_SELFTEST_GROUP` | Role comment at 17,865; `testV497Boundaries` at **17,867**: context gate present and in agreement with the browser, notice shown exactly when restricted, passphrase dialog refused first, gate texts in the table; keep-visible setting and its action contract, lock purge, exception and read-back, unlock reload; no notification text naming the application, single assignments of `App.triggerAlert` and `VoiceAnnouncer.zoneMessage`; lexical helpers; home wording in seven languages; residuals (3), (14) and (18) (V4.9.7). The Korean search term was corrected in V4.9.8. |
| 17,925–17,959 | `VG498_SELFTEST_GROUP` | Role comment at 17,925; `testV498Boundaries` at **17,927**: lexical random-source helpers, frozen `DOMParser.prototype`, core build tag `VG498`, parser policy bound to the native parser; every English key once; location, lock, registration, Rescue Pack and storage notices translatable; guide-tab wording in seven languages (V4.9.8). |
| 17,960 | `getReport` | Report accessor. |
| 17,961–17,984 | `VG494_COMPILE_REPROBE` | `VG494_COMPILE_PROBES` 17,965, `vg494ReprobeCompile` **17,966**: repeats the two compile probes once in a page task when they report FAIL (V4.9.4). |
| 17,985–18,010 | `runAllAsync` | Function at **17,985**; calls `vg494ReprobeCompile` at 18,001 before it summarises (V4.9.4). From V4.9.5 it runs `testV495Envelope` at 17,995 before the re-probe. From V4.9.6 it runs `testV496Dialogs` at 17,998. |
| 18,011–18,026 | `runBootSubset` | Boot-time subset at **18,012**. |
| 18,027–18,067 | `bootSanitizerProbe` | Function at **18,028**. |
| 18,068–18,107 | frozen public surface | Report accessor and module close. `testV485Boundaries`, `testV486Boundaries` and `testV487Boundaries` are exported from V4.8.7 at 18,090–18,092 (VG487-05). `testV488Boundaries` is exported at 18,093 (VG488-04). `testV489Boundaries` is exported at 18,094 and `testV494Boundaries` at 18,095 (V4.9.4); `testV495Boundaries` and `testV495Envelope` at 18,096–18,097 (V4.9.5). `testV496Boundaries` and `testV496Dialogs` at 18,098–18,099 (V4.9.6). |
| 18,109–18,154 | boot-time capability check | Runs the cheap capability check once and exposes the result through the diagnostics snapshot. |
| 18,155 | `VG473_SECURITY_SELFTEST` | End marker. |

---

## Part 21 — Bootstrap, late guards, export seal and document close
**Lines 18,156–18,340**

| Lines | Identifier | Contents |
|---:|---|---|
| 18,157–18,181 | guarded bootstrap | Restores the saved language at 18,167, then runs `App.init()` once, with frame and duplicate-boot protection. |
| 18,183–18,220 | `VG482_LATE_GENERATION_GUARDS` | Start marker at 18,184; outermost `Detail.render` and `Wizard.save` layers; `purgeDetail` 18,188, `purgeWizard` 18,193. |
| 18,222–18,289 | `VitalGuardReleaseGateV482` | Release gate for the static trusted layout; object at **18,223**, published at 18,288. End marker at 18,289. |
| 18,291–18,295 | `VG486A_NEUTRAL_NAMES` | `window.VitalGuardSecuritySelfTest` **18,293** and `window.VitalGuardSecuritySelfTestV486` **18,294**: references to the same object as `VitalGuardSecuritySelfTestV473` (VG486A-03). |
| 18,297–18,337 | `VG479_SECURITY_EXPORT_SEAL` | Seals the listed security exports as non-writable and non-configurable; `VitalGuardExportSealV479` at **18,331**. Name list at 18,301–18,314, including the two VG486A names at 18,302 and `VitalGuardRescuePackPolicyV487` at 18,308. `VitalGuardVaultInputPolicyV488` at 18,309 and `VitalGuardVaultRevisionV489` at 18,310. `VitalGuardHardenedImport` is sealed after start-up rather than here; the record lists it under `sealedAfterInit` (18,332). |
| 18,338 | `</script>` | Closes the main script. |
| 18,339–18,340 | `</body>`, `</html>` | Document close. |

---

## Appendix A — Coverage

The twenty-one parts are contiguous and cover all 18,340 lines. Within the parts, the entry tables account for 18,100 lines. The 240 lines not named in any entry are blank separators between blocks:

**62 · 72 · 76 · 82 · 90 · 135 · 154 · 186 · 251 · 342 · 389 · 452 · 537 · 566 · 627 · 670 · 681 · 795 · 845 · 853 · 865 · 869 · 891 · 930 · 967 · 1,048 · 1,095 · 1,100 · 1,204 · 1,211 · 1,285 · 1,349 · 1,374 · 1,376 · 1,380 · 1,727 · 1,786 · 1,852 · 1,871 · 1,918 · 1,946 · 1,989 · 2,075 · 2,091 · 2,186 · 2,203 · 2,217 · 2,239 · 2,260 · 2,273 · 2,281 · 2,292 · 2,475 · 2,583 · 2,631 · 2,664 · 2,724 · 2,746 · 2,774 · 2,811 · 2,875 · 2,900 · 2,913 · 2,966 · 3,148 · 3,154 · 3,172 · 3,212 · 3,266 · 3,600 · 3,612 · 3,670 · 3,673 · 3,787 · 3,806 · 3,812 · 4,039 · 4,466 · 5,019 · 5,416 · 5,532 · 5,549 · 5,614 · 5,626 · 5,629 · 5,844 · 5,902 · 5,924 · 5,945 · 6,105 · 6,139 · 6,175 · 6,234 · 6,267 · 6,278 · 6,502 · 7,368 · 7,420 · 7,493 · 7,558 · 7,593 · 7,800 · 8,244 · 8,380 · 8,601 · 8,887 · 8,921 · 9,078 · 9,095 · 9,264 · 9,282 · 9,299 · 9,329 · 9,440 · 9,509 · 9,996 · 10,029 · 10,039 · 10,107 · 10,173 · 10,186 · 10,219 · 10,262 · 10,312 · 10,401 · 10,473 · 10,569 · 10,599 · 10,747 · 10,810 · 10,974 · 11,057 · 11,063 · 11,099 · 11,144 · 11,163 · 11,213 · 11,237 · 11,251 · 11,262 · 11,285 · 11,328 · 11,329 · 11,348 · 11,435 · 11,471 · 11,644 · 11,724 · 11,856 · 11,941 · 11,963 · 12,005 · 12,115 · 12,135 · 12,220 · 12,288 · 12,296 · 12,333 · 12,365 · 12,402 · 12,403 · 12,415 · 12,447 · 12,448 · 12,471 · 12,486 · 12,509 · 12,522 · 12,563 · 12,579 · 12,601 · 12,607 · 12,609 · 12,635 · 12,637 · 12,643 · 12,657 · 12,703 · 12,796 · 12,821 · 12,832 · 13,610 · 13,697 · 13,730 · 13,764 · 13,783 · 14,011 · 14,071 · 14,089 · 14,099 · 14,392 · 14,398 · 14,476 · 14,493 · 14,622 · 14,653 · 14,664 · 14,696 · 14,728 · 14,754 · 14,756 · 14,780 · 14,812 · 14,832 · 14,856 · 14,868 · 14,910 · 14,922 · 14,937 · 14,944 · 15,014 · 15,040 · 15,078 · 15,092 · 15,112 · 15,121 · 15,141 · 15,147 · 15,157 · 15,221 · 15,322 · 15,444 · 15,456 · 15,493 · 15,531 · 15,576 · 15,627 · 15,656 · 15,676 · 15,776 · 16,679 · 16,862 · 17,864 · 17,924 · 18,108 · 18,156 · 18,182 · 18,221 · 18,290 · 18,296**

Confirm they are empty:

```bash
awk 'BEGIN{n=split("62 72 76 82 90 135 154 186 251 342 389 452 537 566 627 670 681 795 845 853 865 869 891 930 967 1048 1095 1100 1204 1211 1285 1349 1374 1376 1380 1727 1786 1852 1871 1918 1946 1989 2075 2091 2186 2203 2217 2239 2260 2273 2281 2292 2475 2583 2631 2664 2724 2746 2774 2811 2875 2900 2913 2966 3148 3154 3172 3212 3266 3600 3612 3670 3673 3787 3806 3812 4039 4466 5019 5416 5532 5549 5614 5626 5629 5844 5902 5924 5945 6105 6139 6175 6234 6267 6278 6502 7368 7420 7493 7558 7593 7800 8244 8380 8601 8887 8921 9078 9095 9264 9282 9299 9329 9440 9509 9996 10029 10039 10107 10173 10186 10219 10262 10312 10401 10473 10569 10599 10747 10810 10974 11057 11063 11099 11144 11163 11213 11237 11251 11262 11285 11328 11329 11348 11435 11471 11644 11724 11856 11941 11963 12005 12115 12135 12220 12288 12296 12333 12365 12402 12403 12415 12447 12448 12471 12486 12509 12522 12563 12579 12601 12607 12609 12635 12637 12643 12657 12703 12796 12821 12832 13610 13697 13730 13764 13783 14011 14071 14089 14099 14392 14398 14476 14493 14622 14653 14664 14696 14728 14754 14756 14780 14812 14832 14856 14868 14910 14922 14937 14944 15014 15040 15078 15092 15112 15121 15141 15147 15157 15221 15322 15444 15456 15493 15531 15576 15627 15656 15676 15776 16679 16862 17864 17924 18108 18156 18182 18221 18290 18296",a," ");for(i=1;i<=n;i++)w[a[i]]=1} (NR in w){print NR": ["$0"]"}' VitalGuard_AI_complete_V49_8.html
```

---

## Appendix B — Named comment markers

The source contains 192 marker comment lines forming 96 matched pairs. They are ordinary comments and are listed here only as navigation points.

```bash
grep -n "ANCHOR_START:\|ANCHOR_END:" VitalGuard_AI_complete_V49_8.html
```

| Marker | Start | End | Part |
|---|---:|---:|---:|
| `SECURITY_CSP_GUARD` | 18 | 20 | 1 |
| `VG473_CAPABILITY_MANIFEST_MACHINE` | 28 | 30 | 1 |
| `RELEASE_DECLARATIONS` | 32 | 38 | 1 |
| `WP1_ZERO_EGRESS_CORE` | 45 | 689 | 2 |
| `VG477_PROTOTYPE_CAPABILITY_LOCK` | 92 | 126 | 2 |
| `VG485_DOCUMENT_OPEN_LOCK` | 128 | 134 | 2 |
| `VG477_STRING_COMPILE_REFUSAL` | 137 | 153 | 2 |
| `VG477_UNCLAIMED_SURFACE_LOCK` | 156 | 185 | 2 |
| `VG479_UNCLAIMED_SURFACE_LOCK_2` | 188 | 250 | 2 |
| `VG485_FRAME_REALM_LOCK` | 253 | 289 | 2 |
| `VG486_FRAME_CREATION_REFUSAL` | 291 | 341 | 2 |
| `VG486_NAVIGATION_GUARD` | 344 | 388 | 2 |
| `VG486_LINK_ACTIVATION_REFUSAL` | 391 | 451 | 2 |
| `VG485_UNCLAIMED_SURFACE_LOCK_3` | 454 | 536 | 2 |
| `VG485_FUNCTION_CONSTRUCTOR_REFUSAL` | 539 | 565 | 2 |
| `VG479_INTRINSIC_FREEZE` | 569 | 588 | 2 |
| `VG485_GLOBAL_BINDING_PIN` | 591 | 626 | 2 |
| `VG472_STYLES` | 871 | 887 | 3 |
| `CAPABILITY_MANIFEST_NOTICE` | 969 | 977 | 4 |
| `VG496_SECURITY_TEXT` | 1,382 | 1,726 | 5 |
| `VG497_CONTEXT_GATE` | 1,731 | 1,785 | 5 |
| `VG479_EARLY_GUARD_VERIFIER` | 1,788 | 1,851 | 5 |
| `VG494_EARLY_GUARD_IDENTITY` | 1,796 | 1,848 | 5 |
| `VG494_LABEL_INVISIBLES` | 1,853 | 1,859 | 5 |
| `WP7_ACTION_POLICY` | 1,873 | 2,185 | 5 |
| `VG473_ACTION_PIPELINE` | 1,917 | 2,176 | 5 |
| `VG473_ARG_CONTRACT` | 1,948 | 2,090 | 5 |
| `WP2_HTML_SANITIZER_CORE` | 2,214 | 2,965 | 6 |
| `VG474_SANITIZER_FAILCLOSED` | 2,219 | 2,964 | 6 |
| `VG473_URL_POLICY` | 2,294 | 2,723 | 6 |
| `VG476_BLOB_DOWNLOAD_PAIR_GUARD` | 2,297 | 2,309 | 6 |
| `VG477_STYLE_LAYOUT_ESCAPE` | 2,311 | 2,323 | 6 |
| `VG480_STYLE_DECLARATION_POLICY` | 2,325 | 2,692 | 6 |
| `VG482_CSS_COVERAGE_PREDICATE` | 2,477 | 2,582 | 6 |
| `VG481_TRUSTED_LAYOUT_REGISTRY` | 2,633 | 2,663 | 6 |
| `VG473_DATA_ATTR_ALLOWLIST` | 2,726 | 2,745 | 6 |
| `VG475_DOM_CLOBBER_GUARD` | 2,748 | 2,769 | 6 |
| `VG487_ACTION_ATTRIBUTE_PROVENANCE` | 2,771 | 2,773 | 6 |
| `VG487_RESERVED_GLOBAL_IDS` | 2,776 | 2,810 | 6 |
| `VG479_PARSER_SEAM` | 2,915 | 2,963 | 6 |
| `VG473_SINGLE_SANITIZE_PASS` | 2,977 | 3,004 | 6 |
| `VG478_NO_PROTOTYPE_INTERCEPTION` | 3,006 | 3,041 | 6 |
| `VG485_SCRUB_TERMINATION` | 3,045 | 3,099 | 6 |
| `VG478_SHARE_ASSERTION_ONLY` | 3,124 | 3,137 | 6 |
| `VG495_GUARD_FIXED_MEMBERS` | 3,139 | 3,144 | 6 |
| `VG478_VGDOM_EXPORT` | 3,156 | 3,171 | 6 |
| `VG474_CSPRNG_FAILCLOSED` | 3,277 | 3,586 | 6 |
| `VG478_CSPRNG_SOURCE_SEAM` | 3,279 | 3,295 | 6 |
| `VG482_LIFECYCLE_GENERATION` | 3,297 | 3,459 | 6 |
| `VG483_DIAGNOSTICS_AND_ENVELOPE_SCHEMA` | 3,461 | 3,529 | 6 |
| `VG474_IDENTITY_OBSERVATION_STORE` | 3,531 | 3,563 | 6 |
| `VG485_LOCAL_VOICE_ONLY` | 7,495 | 7,546 | 9 |
| `VG474_CANDIDATE_TABLE_BOUND` | 7,939 | 7,997 | 10 |
| `CAPABILITY_MANIFEST_PANEL` | 9,097 | 9,263 | 10 |
| `VG473_CAPABILITY_DRIFT` | 9,112 | 9,210 | 10 |
| `DESTR_RESET_CENTER` | 10,601 | 10,746 | 13 |
| `VG478_NETWORK_GUARD_VERIFIER` | 12,298 | 12,332 | 15 |
| `WP6C_IMPORT_BOUNDARY` | 12,582 | 12,597 | 15 |
| `VG474_JSON_SHAPE_KEYS` | 12,584 | 12,586 | 15 |
| `VG473A_SCOPE_EXPORT` | 12,611 | 12,634 | 15 |
| `VG477_AUDIO_MIME_ROUNDTRIP` | 12,681 | 12,689 | 16 |
| `WP6A_CRYPTO_CORE` | 12,705 | 12,795 | 16 |
| `WP6A_LEGACY_DECRYPT` | 12,738 | 12,788 | 16 |
| `VG473_LEGACY_PRECHECK` | 12,754 | 12,773 | 16 |
| `VG475_VAULT_KEYSPACE_GUARD` | 12,838 | 12,866 | 16 |
| `VG480_VAULT_IDLE_LOCK` | 12,868 | 13,255 | 16 |
| `VG482_LOCK_PURGE` | 12,965 | 13,254 | 16 |
| `VG497_EMERGENCY_LOCK_PURGE` | 12,969 | 13,000 | 16 |
| `VG488_VAULT_INPUT_POLICY` | 13,257 | 13,332 | 16 |
| `VG489_VAULT_REVISION` | 13,334 | 13,379 | 16 |
| `WP6B_SECURE_VAULT` | 13,381 | 13,612 | 16 |
| `VG494_SENSITIVE_GATE` | 13,382 | 13,390 | 16 |
| `VG480_ENVIRONMENT_MODE` | 13,614 | 13,696 | 16 |
| `VG480_IDLE_LIFECYCLE` | 13,699 | 13,729 | 16 |
| `VG481_LOCKED_STORE_REFUSAL` | 13,733 | 13,762 | 16 |
| `VG473_BLE_STATE_MACHINE` | 13,785 | 14,010 | 16 |
| `VG474_EPISODE_ELIGIBILITY` | 13,896 | 13,937 | 16 |
| `BLE_IDENTITY_OBSERVE` | 14,059 | 14,067 | 16 |
| `RP_REPLAY_GUARD` | 14,122 | 14,397 | 17 |
| `VG480_REPLAY_LEDGER` | 14,125 | 14,391 | 17 |
| `VG482_RESCUE_GENERATION_GATE` | 14,408 | 14,466 | 17 |
| `VG495_IMPORT_CONTRACT` | 14,495 | 14,547 | 17 |
| `VG483_IMPORT_GENERATION_GATE` | 14,579 | 14,619 | 17 |
| `PP_PASSPHRASE_POLICY` | 14,882 | 14,909 | 19 |
| `DESTR_PERSISTENCE_GUARD` | 15,064 | 15,067 | 19 |
| `VG473_SECURITY_SELFTEST` | 15,143 | 18,155 | 20 |
| `VG479_SELFTEST_GROUP` | 15,778 | 16,678 | 20 |
| `VG494_SELFTEST_GROUP` | 17,631 | 17,667 | 20 |
| `VG495_SELFTEST_GROUP` | 17,669 | 17,777 | 20 |
| `VG496_SELFTEST_GROUP` | 17,779 | 17,863 | 20 |
| `VG497_SELFTEST_GROUP` | 17,866 | 17,923 | 20 |
| `VG498_SELFTEST_GROUP` | 17,926 | 17,959 | 20 |
| `VG494_COMPILE_REPROBE` | 17,961 | 17,984 | 20 |
| `VG482_LATE_GENERATION_GUARDS` | 18,184 | 18,289 | 21 |
| `VG486A_NEUTRAL_NAMES` | 18,292 | 18,295 | 21 |
| `VG479_SECURITY_EXPORT_SEAL` | 18,298 | 18,337 | 21 |

Each end marker follows the last line of the block it labels, with one deliberate exception: `DESTR_PERSISTENCE_GUARD` (15,064–15,067) marks only the generation guard inside the `Persistence` object, which continues to line 15,077.
Four marker pairs were added after V4.9.6: `VG497_CONTEXT_GATE` (Part 5) and `VG497_EMERGENCY_LOCK_PURGE` (inside `VG482_LOCK_PURGE`, Part 16) in V4.9.7; `VG497_SELFTEST_GROUP` and `VG498_SELFTEST_GROUP` (inside `VG473_SECURITY_SELFTEST`, Part 20) in V4.9.7 and V4.9.8. None was retired.

---

## Appendix C — Alphabetical identifier index

Module-level objects, classes and named functions, with the line of declaration. Members of an object are listed in that object's row in the part tables.

| Identifier | Line |
|---|---:|
| `Accessibility` | 10,175 |
| `AIPackV4` | 10,403 |
| `allowed` | 1,875 |
| `api` | 683 |
| `App` | 9,511 |
| `APP_VERSION` | 3,214 |
| `assertJsonShape` | 12,585 |
| `AudioEngine` | 3,675 |
| `AuditHardening` | 12,567 |
| `b64urlDecodeUtf8` | 11,954 |
| `b64urlEncodeUtf8` | 11,944 |
| `BehavioralFingerprint` | 6,236 |
| `bindingPinned` | 602 |
| `BLE` | 7,595 |
| `BLEIdentityV455` | 14,013 |
| `bootCoreProbe479` | 16,667 |
| `bootSanitizerProbe` | 18,028 |
| `cancelHolds` | 14,927 |
| `Capabilities` | 10,109 |
| `capability` | 15,125 |
| `Coach` | 9,442 |
| `compileProbeNoted` | 541 |
| `compileRefused` | 543 |
| `ConductorAI` | 10,475 |
| `ConfirmModal` | 5,846 |
| `copyOnly` | 12,366 |
| `CRITICAL` (early verifier) | 1,798 |
| `CryptoBox` | 10,749 |
| `DataManager` | 9,080 |
| `DEFAULT_THRESHOLDS` | 3,236 |
| `Detail` | 8,603 |
| `Diag` | 9,331 |
| `DistanceEstimator` | 6,141 |
| `downloadText` | 10,031 |
| `Emergency` | 8,382 |
| `EnvironmentModeV480` | 13,615 |
| `ErrorShield` | 10,041 |
| `ETHICAL_MANIFEST` | 3,602 |
| `EthicalGuard` | 3,614 |
| `ExternalNavigationGuard` | 12,334 |
| `fmtAgo` | 3,588 |
| `genLocalIdSuffix` | 3,573 |
| `genRescueId` | 3,565 |
| `Help` | 9,266 |
| `I18N` | 3,808 |
| `installRescuePackUIV455` | 14,478 |
| `invoke` | 2,171 |
| `invokeAllowedMethod` | 2,164 |
| `isAllowedAction` | 2,163 |
| `isAllowedUrl` | 3,042 |
| `IsolationForestLite` | 10,314 |
| `KalmanRSSI` | 6,107 |
| `KNNLite` | 10,221 |
| `Lang` | 9,301 |
| `LEASH_PRESETS` | 3,252 |
| `Legal` | 9,284 |
| `localBinding` | 14,666 |
| `lock` | 52 |
| `locked` | 56 |
| `lockedOpt` | 94 |
| `lockProto` | 100 |
| `_matchEvidenceV455Base` | 7,576 |
| `matchScore` | 7,585 |
| `median` | 3,270 |
| `_mfgPrefixHexFromEvent` | 7,560 |
| `ModalA11y` | 14,946 |
| `NativeFunction` | 540 |
| `nativeGetter` | 345 |
| `Nav` | 8,889 |
| `navDecision` | 356 |
| `neutralizeHTML` | 2,962 |
| `neutralizeHTMLRegex` | 2,240 |
| `neutralizeHTMLWith` | 2,931 |
| `neutralPhrase` | 14,692 |
| `normalizeBindings` | 14,782 |
| `normalizeThresholds` | 3,242 |
| `nowMs` | 3,599 |
| `parse` | 2,155 |
| `parseActionSyntax` | 2,092 |
| `parseAtom` | 1,939 |
| `parseAtomToken` | 1,923 |
| `passScore` | 14,884 |
| `patchDiagnostics` | 14,916 |
| `patchPrompts` | 14,912 |
| `patchRescueText` | 14,915 |
| `patchSessionPersistence` | 14,913 |
| `patchStoreToasts` | 14,914 |
| `PERF_PROFILES` | 3,259 |
| `Persistence` | 15,042 |
| `Pet` | 6,280 |
| `QLearningLite` | 6,177 |
| `qrcodegen` | 6,527 |
| `QRGenerator` | 7,370 |
| `redactedSnapshot` | 12,602 |
| `rejectStub` | 60 |
| `ReplayLedgerV480` | 14,352 |
| `RescueBridge` | 15,094 |
| `ResetCenter` | 10,602 |
| `resolveRuntimeArguments` | 2,119 |
| `RingBuffer` | 6,269 |
| `RLSCalibrator` | 10,264 |
| `rootFor` | 1,886 |
| `routeAdvertisement` | 7,586, 14,073, 14,730 |
| `runAll` | 17,580 |
| `runAllAsync` | 17,985 |
| `runBootSubset` | 18,012 |
| `RuntimeNetworkGuard` | 12,299 |
| `runtimeParse` | 2,147 |
| `safeJson` | 3,596 |
| `safeLocalStorageGet` | 5,926 |
| `safeLocalStorageKeys` | 5,928 |
| `safeLocalStorageRemove` | 5,927 |
| `safeLocalStorageSet` | 5,929 |
| `SafeMode` | 10,571 |
| `Sanitizer` | 1,860, 10,000 |
| `SecurePrompt` | 5,631 |
| `SecureVaultV455` | 13,391 |
| `Security` | 5,904 |
| `Semantics` | 15,016 |
| `Settings` | 8,923 |
| `showDegradedNotice` | 1,830 |
| `signalLabel` | 14,678 |
| `SOS` | 8,246 |
| `splitArgs` | 1,911 |
| `staticParse` | 2,139 |
| `Store` | 5,947 |
| `summarize` | 17,575 |
| `testActionContracts` | 15,159 |
| `testBackupPrecheck` | 15,458 |
| `testBoundedTables` | 15,578 |
| `testCapabilityDrift` | 15,446 |
| `testCloneStateMachine` | 15,324 |
| `testIdentifierGeneration` | 15,533 |
| `testRuntimeFinalDefinitions` | 15,495 |
| `testSanitizer` | 15,223 |
| `testV475Boundaries` | 15,629 |
| `testV476Boundaries` | 15,658 |
| `testV477Boundaries` | 16,681 |
| `testV478Boundaries` | 15,678 |
| `testV479Boundaries` | 15,780 |
| `testV480Boundaries` | 15,951 |
| `testV480ReplayLedger` | 16,185 |
| `testV481Boundaries` | 16,380 |
| `testV481ReplayLedger` | 16,539 |
| `testV482Boundaries` | 16,864 |
| `testV483Boundaries` | 16,965 |
| `testV483Envelope` | 17,014 |
| `testV484Boundaries` | 17,041 |
| `testV485Boundaries` | 17,065 |
| `testV486Boundaries` | 17,223 |
| `testV487Boundaries` | 17,351 |
| `testV488Boundaries` | 17,411 |
| `testV489Boundaries` | 17,474 |
| `testV494Boundaries` | 17,633 |
| `testV495Boundaries` | 17,670 |
| `testV495Envelope` | 17,761 |
| `testV496Boundaries` | 17,780 |
| `testV496Dialogs` | 17,845 |
| `testV497Boundaries` | 17,867 |
| `testV498Boundaries` | 17,927 |
| `throwStub` | 61 |
| `Toast` | 3,789 |
| `TriChoiceModalV455` | 12,798 |
| `V40UI` | 10,812 |
| `V41_DEFAULT_ALERT_PREFS` | 11,266 |
| `V41_MAX_ACTIVE_PETS` | 11,264 |
| `V41_ZONE_RANK` | 11,273 |
| `v41EnsureAlertPrefs` | 11,277 |
| `V41UI` | 11,350, 12,642 |
| `v41ZoneRank` | 11,275 |
| `V455` | 12,645 |
| `v455ApplyImport` | 14,561 |
| `v455AssertShape` | 14,549 |
| `v455BuildPack` | 14,101 |
| `V455Crypto` | 12,706 |
| `v455DataUrlToBlob` | 12,691 |
| `v455HandleImport` | 14,587 |
| `V455LegacyStore` | 12,834 |
| `v455MarkReplay` | 14,395 |
| `v455ReplaySeen` | 14,394 |
| `v455SanitizePet` | 14,553 |
| `V455UI` | 14,624 |
| `v455ValidatePack` | 14,108 |
| `V46` | 14,872 |
| `V469_REPLAY_KEY` | 14,123 |
| `validateMethodAllowlist` | 2,106 |
| `validateResolvedArgumentContract` | 2,076 |
| `validateStaticArgumentTokens` | 2,109 |
| `VaultBridge` | 15,080 |
| `vBoundedInt` | 1,975 |
| `vBoundedNum` | 1,967 |
| `vChangeEvent` | 1,980 |
| `vEnum` | 1,964 |
| `vEnumLazy` | 1,965 |
| `VG472_ATTRS` | 2,282 |
| `VG472_DROP` | 2,274 |
| `VG472_TAGS` | 2,261 |
| `VG472CapabilityManifest` | 9,098 |
| `vg472Copy` | 2,876 |
| `vg472CopyAttrs` | 2,812 |
| `vg472SafeUrl` | 2,722 |
| `VG473_ARIA_ATTRS` | 2,735 |
| `VG473_CONTRACTS` | 1,990 |
| `VG473_DATA_ATTRS` | 2,727 |
| `VG473_THRESHOLD_RANGE` | 1,952 |
| `vg473IsPlaceholder` | 1,921 |
| `vg473UrlPolicy` | 2,693 |
| `vg474NoteIdentityObservation` | 3,533 |
| `vg474SecureBytes` | 3,292 |
| `vg474SecureBytesFrom` | 3,280 |
| `vg475SanitizeContext` | 2,749 |
| `vg476HasSafeDownload` | 2,302 |
| `vg477SafeAudioDataUrl` | 12,683 |
| `vg477SafeLayoutStyle` | 2,313 |
| `vg480ClearPlaintextCaches` | 12,871 |
| `vg480MakeReplayLedger` | 14,130 |
| `vg480NormalizeCss` | 2,373 |
| `vg480SafeStyleAttribute` | 2,584 |
| `vg480ValidateValue` | 2,436 |
| `vg481FullContainerOverlay` | 2,619 |
| `vg481LockReadback` | 12,941 |
| `vg481StoreRefusal` | 13,735 |
| `vg481VerifyTrustedLayout` | 2,638 |
| `vg482BuildPurgeRegistry` | 13,019 |
| `vg482CoverageOverlay` | 2,520 |
| `vg482LockSyncPhase` | 13,193 |
| `vg482PurgeSensitiveDom` | 13,084 |
| `VG483_ENVELOPE_KEYS` | 3,463 |
| `vg483ImportStale` | 14,580 |
| `VG485_FRAME_TAGS` | 3,046 |
| `vg485NeutraliseUrlAttr` | 3,065 |
| `vg485PickLocalVoice` | 7,497 |
| `vg485ScrubFrame` | 3,052 |
| `VG486_BOOT_BASE` | 349 |
| `vg486IsFrameName` | 294 |
| `vg486LinkRefused` | 398 |
| `VG487_RESERVED_IDS` | 2,777 |
| `vg487IdShadowsGlobal` | 2,800 |
| `vg487KeepActions` | 2,772 |
| `vg487Write` | 3,016 |
| `VG488_BOOL_SETTINGS` | 13,258 |
| `vg488MigrationNotice` | 13,315 |
| `vg488RescueId` | 13,266 |
| `vg488VaultPet` | 13,275 |
| `vg488VaultSettings` | 13,303 |
| `vg489AcceptRevision` | 13,358 |
| `vg489ConfirmSharedStorage` | 13,371 |
| `vg489NoteRevision` | 13,346 |
| `vg489RevisionOf` | 13,338 |
| `vg489StampRevision` | 13,350 |
| `VG494_COMPILE_PROBES` | 17,965 |
| `VG494_INVISIBLE` | 1,857 |
| `vg494ReprobeCompile` | 17,966 |
| `vg494SensitiveAllowed` | 13,384 |
| `vg494Visible` | 1,858 |
| `vg495EnvelopeHeader` | 14,541 |
| `vg495Fail` | 14,497 |
| `vg495Field` | 14,499 |
| `vg495IsRecord` | 14,496 |
| `vg495StrictBackup` | 14,506 |
| `vg496ConfirmCode` | 1,725 |
| `vg496T` | 1,724 |
| `vg497EmergencyCardClear` | 12,994 |
| `vg497EmergencyKeptOnLock` | 12,970 |
| `vg497PurgeEmergencyCard` | 12,976 |
| `VG498_NATIVE_PARSE` | 2,903 |
| `VG498_NATIVE_PARSER` | 2,902 |
| `VGDom` | 3,157 |
| `_vgE` | 5,937 |
| `vgEscape` | 12,294 |
| `VGHTML` | 3,150 |
| `_vgI` | 5,944 |
| `VGObjectUrl` | 3,425 |
| `vgSafeZone` | 12,295 |
| `vgToast` | 12,293 |
| `VitalGuardActionDispatcher` | 2,188 |
| `VitalGuardActionPolicy` | 1,874 |
| `VitalGuardCloneStateV473` | 13,786 |
| `VitalGuardContextGate` | 1,732 |
| `VitalGuardCopyTextOnly` | 3,174 |
| `VitalGuardDiagnosticsV483` | 3,465 |
| `VitalGuardEarlyGuardV479` | 1,789 |
| `VitalGuardExportSealV479` | 18,331 |
| `VitalGuardHardening` | 687 |
| `VitalGuardLifecycleV482` | 3,299 |
| `VitalGuardReleaseGateV482` | 18,223 |
| `VitalGuardRescuePackPolicyV487` | 14,120 |
| `VitalGuardSecuritySelfTest` | 18,293 |
| `VitalGuardSecuritySelfTestV473` | 15,144 |
| `VitalGuardSecuritySelfTestV486` | 18,294 |
| `VitalGuardSecurityTextV496` | 1,383 |
| `VitalGuardStoreOutcomeV482` | 3,391 |
| `VitalGuardStylePolicyV480` | 2,678 |
| `VitalGuardTrustedLayoutV481` | 2,656 |
| `VitalGuardTrustedTypesGuard` | 2,205 |
| `VitalGuardVaultInputPolicyV488` | 13,323 |
| `VitalGuardVaultLockV480` | 13,715 |
| `VitalGuardVaultRevisionV489` | 13,375 |
| `VoiceAnnouncer` | 7,510 |
| `VoiceRecall` | 7,422 |
| `vSafeId` | 1,966 |
| `vStrictBool` | 1,979 |
| `WakeLockManager` | 10,188 |
| `Wizard` | 7,802 |
| `ZONE_ORDER` | 3,265 |

---

*Index only. Review scope for this artifact is defined in `V49_8_Audit_Scope_Map.md`.*
*Artifact licence: Apache-2.0; embedded Project Nayuki QR component: MIT.*
