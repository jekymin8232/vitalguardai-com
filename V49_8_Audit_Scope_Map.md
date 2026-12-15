**Personal Lab: [mcorpai.org](https://mcorpai.org/)**

# VitalGuard AI v4.9.8 — Security Audit Scope Map

### The complete code index is available in [V49_8_Full_Code_index.md](https://github.com/jekymin8232/vitalguardai-com/blob/main/V49_8_Full_Code_index.md).

## Designed from the ground up with robust security.

**The current security audit scope is limited to approximately 5,718 lines of code (Highest and High priority ranges in §1, each line counted once). Should your security team consider a broader assessment necessary, please refer to the complete Code Map for the overall project structure.**

### By reviewing the [full code map](https://github.com/jekymin8232/vitalguardai-com/blob/main/V49_8_Full_Code_index.md), you will be able to begin the security audit much more quickly.

**Like all web applications, it remains subject to browser security policies and potential zero-day vulnerabilities.**

---

## 0. Document Control

| Field | Verified value |
|---|---|
| Target artifact | `VitalGuard_AI_complete_V49_8.html` (displayed version V4.9.8; diagnostic build tag `VG498`) |
| Artifact SHA-256 | `030915947cc2859bcbf78093198ae3f1083b5917c598c6520e18742440157868` |
| Artifact size | 1,140,388 bytes |
| Physical line count | 18,340 lines **(Security Audit Scope: approximately 5,718 lines; Highest priority alone: 3,232 lines)** |
| Verification date | **2026-12-05** (re-checked against the artifact; see §16 for the corrections made in this revision) |
| Previous release | `VitalGuard_AI_complete_V49_7.html`, SHA-256 `9fb5678fc7aa38db2cc31db8495f03811ce6d9d11195ad155a784567efe5aa41`, 1,122,570 bytes, 18,280 lines. No map was published for V4.9.7; the last published map is for V4.9.6 (SHA-256 `c66439e9987f8ebb1066f5e7186391231e2cf577c65b0219afdee2f2bde53b1a`, 18,299 lines). Against that map every line number after 581 differs: V4.9.8 inserts one line at 582, and V4.9.7 and V4.9.8 add and remove blocks further down (see `V49_8_Full_Code_index.md`, “What changed in the layout of this build”). |
| Correspondence rule | Every line reference in this document applies only to the exact artifact identified by the SHA-256 above. Any byte-level modification invalidates the line map. Recalculate the hash and re-anchor with the listed CTRL+F strings and named anchors. |

---

## 1. At-a-Glance — Exact Audit Priority Map

| WP / control | Domain | Exact core line range(s) | Priority |
|---|---|---:|---|
| **WP1** | First-executable zero-egress, frame, RTC, worker, popup, form, prototype-slot, string-timer, unclaimed-surface (three passes), `document.open`, frame-realm, frame-creation, navigation, link-activation, compile-constructor, intrinsic-freeze, binding-pin and `eval` isolation | **45–688** | Highest |
| **WP1 verifiers** | Early guard verifier (assigns nothing) and runtime network verifier | **1,788–1,851**, **12,298–12,332** | High |
| **VG484-01** | Selection of the project `Sanitizer` object over a native `window.Sanitizer` | **1,860–1,870** | High |
| **VG487** | Action-attribute provenance and reserved global ids in the sanitiser, display-name mapping, Rescue Pack allowlist rebuild | **1,860–1,870**, **2,771–2,810**, **14,108–14,120** | High |
| **VG488** | Vault input policy for stored state, escaped rescue-ID and trend-arrow outputs, storage-isolation report | **8,316**, **8,657**, **8,690**, **8,786**, **9,923–9,925**, **13,257–13,332** | High |
| **VG489** | Vault revision counter and older-copy warning, consent before a vault is created under `file://`, dialog identifiers claimed at start-up, doubled and well-known passphrase refusal, neutral environment mode names | **13,333–13,379**, **13,462**, **13,523**, **13,530**, **14,890–14,891**, **5,901**, **13,626**, **5,631** | High |
| **WP2 / WP7** | Action allowlist, two-phase dispatcher and runtime argument contracts | **1,873–2,202** | Highest |
| **WP2 / VG473-03** | Parser-based HTML reconstruction, URL policy, style declaration policy, attribute allowlists, DOM-clobber guard and parser seam | **2,205–3,147** | Highest |
| **VG489U** | Scope line on home and SOS, neutral header and home copy, neutral notification, reserved keys in `Sanitizer.safeId`, passphrase refusals, QR field separators, diagnostic banner flag | **909**, **959–963**, **975**, **1,057**, **1,866–1,867**, **8,786**, **14,829**, **14,889**, **14,900–14,901**, **14,916** | Medium / audit (code lines already counted in the rows above) |
| **VG491** | Import handler sealed non-writable and non-configurable after its final assignment; the settings backup button routed through the export path that asks before a session-only backup | **14,621**, **14,913** | High (code lines already counted in the rows above) |
| **VG491 wording** | Neutral tag wording and icons in seven languages, neutral header label, guide and help narrative that does not describe the interface as a disguise, scan-unavailable reason, residuals (14) to (16), release self-test block | **37**, **1,951**, **3,233**, **7,901–7,903**, **8,155–8,156**, **17,527–17,543** | Medium / audit |
| **VG492** | Import refusal classifier accepting both record labels; field separators removed from each value of the emergency QR payload; home title, notice and pillars without a resistance or deployment claim; about panels stating that real-device testing is pending; release self-test block | **3,490**, **8,570–8,573**, **958–965**, **978**, **990–996**, **17,544–17,560** | Medium / audit |
| **VG493** | Pre-audit status on the home notice, the first help card and the `security-scope` declaration in seven languages; the wording scan also refuses the earlier exclusion phrase | **25**, **964**, **4,476**, **4,556**, **4,636**, **4,715**, **4,793**, **4,871**, **4,948**, **17,558** | Medium / audit |
| **VG494** | Early verifier compares each lock with the core's own stub through `inspectNow()`; on a critical deviation a text-only notice is shown and vault creation, vault unlock and backup import refuse | **666**, **684**, **1,796–1,848**, **13,382–13,390**, **13,519**, **13,528**, **14,588** | High |
| **VG494 labels** | Bidirectional controls, directional marks and invisible characters removed from labels and free text in both `Sanitizer` objects; invisible-only labels fall back to the default | **1,853–1,863**, **10,000–10,014** | High |
| **VG494 self-test** | The two compile probes are repeated once in a page task by `runAllAsync()`; V4.9.4 self-test group; `self-test-scope` states how to start the suite | **35**, **17,610**, **17,631–17,667**, **17,961–17,984**, **18,001**, **18,095** | Medium / audit |
| **VG494 residual (8)** | `disclosed-residuals` item (8) states the measured `rel=prerender` behaviour (arbitrary external host, not only the hosting origin) | **37** | Medium / audit |
| **VG495 import** | One contract for every backup: each record an object, each field the importer reads of its JSON type, ids unique, and the whole import refused with a stated reason otherwise (F4, F5); the v3 envelope header checked before the passphrase prompt (I2); `decryptPassphrase` refuses a call without a stated purpose (I1) | **12,730**, **14,494–14,547**, **14,563**, **14,603**, **14,620** | High |
| **VG495 objects** | Both `Sanitizer` objects frozen; the guard's policy, sink functions and wrapper fixed while its counters stay writable; `VGDom` reads the guard through the script binding; the async generator constructor joins the refused constructor family | **553**, **1,869**, **3,137–3,144**, **3,159**, **10,028** | High |
| **VG495 templates** | Record ids pass `_vgI()` in the home card, both re-register buttons and the QR canvas (I3) | **8,677**, **8,693**, **8,764**, **8,787**, **9,902** | Medium / audit |
| **VG495 self-test and residuals** | V4.9.5 self-test groups (synchronous and asynchronous); `disclosed-residuals` (7) states that history traversal is allowed and why; (8) restates the `rel=prerender` measurement | **37**, **17,611**, **17,618**, **17,668–17,777**, **17,994–17,996**, **18,096–18,097** | Medium / audit |
| **VG496 security text** | One translation table for security dialogs, refusal reasons and the start-up warning in seven languages, applied where the toast, secure prompt, confirmation and choice dialogs write their text; typed English words replaced by a four-digit code from the CSPRNG, typed back in ASCII, Arabic-Indic, extended Arabic-Indic or fullwidth digits (VG-16) | **1,621–1,726**, **1,836–1,840**, **3,797**, **5,677–5,681**, **5,708**, **5,719**, **5,723**, **5,739**, **5,884–5,887**, **10,687–10,694**, **12,776–12,777**, **12,806–12,810**, **14,567**, **14,611** | High |
| **VG496 text table** | English source and six translations (`ROWS`); data only, but a prompt hint reaches `VGDom.setHTML` | **1,381–1,592** | Medium / audit |
| **VG496 dialog release** | A dialog removed from the page (the import-mode choice) now releases the background it made inert (B1) | **14,997** | High |
| **VG496 dialogs** | The dialogs that carry passphrase entry and every destructive or plaintext confirmation, in full: the message patterns run over messages that contain outside data (`RULES`), the secure prompt (passphrase and code entry, submit, Cancel and the cancel on lock), the confirmation dialog, the import-mode choice, and the focus trap and background lock (`ModalA11y`) | **1,593–1,620**, **5,630–5,843**, **5,845–5,899**, **12,797–12,820**, **14,945–15,013** | High |
| **VG496 self-test and residual** | V4.9.6 self-test groups (synchronous and asynchronous); `disclosed-residuals` (17) | **37**, **17,612**, **17,619**, **17,778–17,863**, **17,998–18,000**, **18,098–18,099** | Medium / audit |
| **VG497 context gate** | Start-up check of the browser context (secure context, WebCrypto, `content:` URL); a seven-language notice when encryption is unavailable; every passphrase dialog refused before anything is typed, so vault creation, unlock, encrypted backup and Rescue Pack do not start | **950–954**, **1,728–1,785**, **5,560**, **5,815–5,817**, **9,523** | High |
| **VG497 emergency card on lock** | With the setting off (default), a vault lock clears the personal emergency card from the screen, the QR canvas, the configuration form and `Emergency.data`; the siren and strobe keep running; the profile is read again on unlock (`Emergency.load`), and `Emergency.activate` writes the form values back through `Emergency.save` before the siren starts, so a failed reload followed by activation is in scope; the setting is stored in the vault and its toggle passes the action contract | **1,174–1,178**, **2,057**, **8,392–8,405**, **8,507–8,544**, **8,934**, **10,997**, **11,019–11,020**, **11,045–11,047**, **12,964–13,000**, **13,042**, **13,116**, **13,132**, **13,595** | Highest |
| **VG497 superseded definitions** | Superseded definitions that could never run removed, including both earlier alert routines that put the application and label name into a system notification; one alert routine remains after the base object | **9,742–9,756**, **14,813–14,831**, **37** | High |
| **VG497 / VG498 lexical helpers** | `vg496T`, `vg496ConfirmCode`, `vg474SecureBytes` and `vg474SecureBytesFrom` are `const` bindings, not properties of `window`, so page script cannot weaken the code confirmation or the random source (VG-17) | **1,723–1,725**, **3,280–3,294** | High |
| **VG498 parser** | `DOMParser.prototype` frozen by the core; the pass-through TrustedHTML of the parse-admission policy handed only to the native parser captured at start-up | **582**, **2,901–2,903**, **2,923–2,924** | High |
| **VG497 / VG498 wording and text table** | Home and guide copy in seven languages describe outages and off-grid use; further security and privacy messages (location consent, vault-lock notice, registration refusals, Rescue Pack result, storage-full and permission notices) in the translation table, with two message patterns | **909**, **960–961**, **1,564–1,590**, **1,594–1,595** | Medium / audit |
| **VG497 / VG498 self-test and residuals** | V4.9.7 and V4.9.8 self-test groups; `disclosed-residuals` (3), (14), (17), (18) | **37**, **17,613–17,614**, **17,865–17,959** | Medium / audit |
| **WP2 / VG478** | Explicit sink wrapper `VGDom`, single sanitise pass and observer scrubbing | **2,977–3,171** | Highest |
| **Lifecycle** | Generation tokens, store outcome register, object-URL registry, diagnostics and envelope field list | **3,297–3,529** | High |
| **CSPRNG** | Fail-closed secure bytes and identifier generation | **3,277–3,295**, **3,565–3,586** | High |
| **WP6-a** | PBKDF2 / AES-GCM crypto core, AAD, envelope field list and legacy-envelope handling | **12,645–12,656**, **12,705–12,794** | Highest |
| **WP6-a secondary** | Earlier encrypted-export `CryptoBox` PBKDF2 / AES-GCM path | **10,749–10,809** | High |
| **WP6-b** | Encrypted vault, atomic updates, write epoch, lock and unlock | **13,381–13,611** | Highest |
| **WP6-b / lock** | Vault keyspace guard, idle lock, lock purge, environment mode, idle lifecycle and locked-store refusal | **12,838–13,255**, **13,614–13,763** | Highest |
| **WP6-b / DESTR** | Debounced persistence generation and tombstone guard | **15,042–15,077** | Highest |
| **WP6-c** | Import fallback entry, preliminary validation and effective transactional importer | **9,080–9,094**, **12,565–12,600**, **14,549–14,621** | Highest |
| **VG473-01** | Authoritative BLE clone/ambiguity state machine | **13,785–14,010** | High |
| **BLE identity / BQ** | Identity observation, exact-bound routing and duplicate-binding quarantine | **14,013–14,082**, **14,655–14,867** | High |
| **RP** | Rescue Pack v2 validation, replay ledger, cross-context lock, restricted assist and UI wiring; the effective creation path is `RescueBridge` on the V41 card | **14,101–14,492**, **15,093–15,111** | High |
| **PP** | Passphrase scoring, distinct-word enforcement and prompt wrapping | **14,884–14,913** | High |
| **DESTR** | Full wipe, Reset Center, vault clear and persistence generation guard | **5,904–5,923**, **10,601–10,746**, **13,538**, **15,042–15,077** | Highest |
| **Late guards** | Outermost generation layers on `Detail.render` and `Wizard.save` | **18,184–18,220** | High |
| **VG485-05** | Speech output restricted to a local voice | **7,495–7,557** | High |
| **VG473-04** | Capability-declaration drift guard | **9,112–9,210** | Medium / audit |
| **VG473-05** | Legacy-envelope structural precheck | **12,754–12,773** | Highest |
| **VG473-06** | Non-destructive security self-test | **15,143–18,155** | Medium / audit |
| **Release gate / seal** | Static trusted-layout release gate and export seal | **18,223–18,289**, **18,298–18,337** | Medium / audit |
| Secondary | Signal filtering and distance estimation | **6,107–6,174** | Medium |
| Secondary | On-device KNN, RLS and Isolation Forest pack | **10,221–10,472** | Medium |
| Secondary | BLE filters, permission boundary and scan lifecycle | **7,595–7,799** | High |
| Supply chain | Embedded Project Nayuki QR generator, MIT | **6,526–7,419** | Integrity check |

> **How the scope figure is counted.** The ranges marked Highest or High in the table above are combined and each physical line is counted once: 5,718 lines. The Highest rows alone give 3,232 lines. Role comments and named markers inside these ranges are included.

> **Recommended concentration.** The external audit could spend most effort on WP1, WP2/WP7 together with the style declaration policy, the full WP6 data path including the lock lifecycle, VG473-01 BLE state transitions, duplicate-binding quarantine, the replay ledger, destructive-write coordination, the dialogs that carry destructive confirmations (VG496 dialogs), and from V4.9.7 the browser-context gate and the emergency-card purge on lock.

---

## 2. Threat Model

### 2.1 Protected users

- Individuals operating offline or with intermittent connectivity on low-resource or refurbished devices.
- Users for whom disclosure of locally stored records, contacts or location-related information creates elevated personal risk.
- Users whose device may later be inspected, lost, seized or accessed by another person.

### 2.2 Assets

| Asset | Primary location | Security relevance |
|---|---|---|
| Sensitive application state | Encrypted vault, **13,381–13,611** | Disclosure can expose users, contacts or locally recorded data. |
| Passphrase-derived keys | Session memory; crypto paths at **10,749–10,809** and **12,705–12,794** | Compromise defeats at-rest confidentiality. |
| Plaintext copies held while unlocked | Lock purge and cache clearing, **12,868–13,255** | A lock that leaves plaintext in memory or on screen weakens the post-hoc model. |
| Rescue Pack contents | Rescue Pack v2 path, **14,101–14,492**; creation through `RescueBridge`, **15,093–15,111** | Replay, forgery or unsafe interpretation could mislead a recipient. |
| Artifact integrity | Complete HTML file | A modified file may weaken controls or introduce exfiltration. |
| BLE binding state | Clone-state and exact-bound routing blocks | Incorrect promotion can produce unsafe routing or false confidence. |

### 2.3 Adversaries and conditions considered

| Adversary or condition | Assumed capability | Primary controls |
|---|---|---|
| Network observer or induced exfiltration attempt | Can observe or provoke outbound traffic | WP1 and CSP |
| Malicious string, import or DOM input supplier | Can provide crafted markup, attributes, style declarations, action strings or JSON | WP2/WP7, VG473-03, VG480-01 and WP6-c |
| Local post-hoc attacker | Can inspect storage or attempt offline passphrase guessing | WP6-a, WP6-b, lock lifecycle and PP |
| BLE advertisement spoofer | Can transmit crafted or duplicated advertisements | VG473-01, BLE identity restrictions and BQ |
| Second browsing context | Can open the same Rescue Pack in another tab | Replay ledger and cross-context lock (VG480-02, VG481-03) |
| Writer to this origin's storage | Another page of the same origin, or under `file://` any other local HTML file opened in the same browser profile, can read, delete, replace or plant records in IndexedDB and localStorage | Planted records: vault input policy and escaped outputs (VG488-01, VG488-03). Replacing the envelope with an older copy: revision counter and warning on unlock (V4.8.9), defeated if the same writer also resets the marker. Reading or deleting the envelope: not preventable from inside the file; disclosed, and vault creation under `file://` asks for consent (V4.8.9) |
| Operation overtaken by a lock | An awaited render, write, prompt or import completes after the vault was locked | Lifecycle generation tokens (VG482-01, VG483-03) and late guards |
| Accidental destructive-operation trigger | Can cause stale, delayed or overlapping writes around reset/delete | DESTR and persistence-generation guard |
| Platform name collision | A browser ships a built-in with the same global name as a project object | VG484-01 |
| Code that runs before the first script (browser extension, script injected by the host) | Can pin a native function or prototype member before the core installs its refusing stubs | VG494: the early verifier asks the core to compare identities; on a critical deviation a notice is shown and vault creation, unlock and import refuse. Code that runs first can still act in ways this check does not observe; §2.4 is unchanged. |
| Script already executing in the document that reaches for a second realm or an outbound navigation | Can create elements, set attributes, dispatch events and assign `location` | WP1: VG485-01, VG485-02, VG486-01 to VG486-03 and VG486A-01. This narrows §2.4 for these two conditions only; it does not change it. |
| Person looking at a locked device (inspection, seizure, loss) | Can see what the screen and the page show after the vault has locked | VG497: with the default setting the personal emergency card is cleared from screen and page memory on lock; optional notifications name neither the application nor the label. The application itself is not hidden (§10, Identifiability). |
| Copy opened in a browser context without WebCrypto (plain `http://` on a network address, or an opening the browser does not treat as secure) | The page runs but cannot encrypt | VG497 context gate: a notice explains the restriction and every passphrase dialog is refused before input, so nothing is stored permanently. How Android Chrome treats a `content://` opening is unverified on a device. |

### 2.4 Outside the artifact trust boundary

The browser, operating system, extensions, device firmware and physical device are outside the artifact's control. Once arbitrary script execution or a compromised platform is assumed, in-page JavaScript cannot restore platform integrity. The artifact attempts to bound consequences; it does not claim to defeat a compromised browser or operating system.

---

## 3. Architecture and Integrity Model

The artifact is a single self-contained HTML file. There is no build, bundling or minification transform represented in the supplied artifact; byte-for-byte verification of the distributed file is therefore the reproducibility check.

- Browser-native Web Crypto is used for PBKDF2, SHA-256 and AES-GCM.
- CSP is hash-pinned and sets `default-src 'none'`, `connect-src 'none'`, `worker-src 'none'`, `object-src 'none'`, `frame-src 'none'`, `child-src 'none'`, `form-action 'none'`, `base-uri 'none'`, `script-src-attr 'none'`, `trusted-types vitalguard-html vitalguard-parser` and `require-trusted-types-for 'script'`.
- `style-src-attr 'unsafe-inline'` remains, by decision, because the shipped static markup still carries attribute styles; dynamic style attributes are bounded by the declaration policy at **2,325–2,692**.
- Scope rule from V4.7.8, declared in `scope-rule` at line 36: no built-in global or built-in prototype member is redefined to extend, intercept or wrap behaviour. Two things stand outside it. (1) The first-executable core at **45–688** removes capabilities by installing refusing stubs; this is the exception the rule itself names. (2) From V4.8.6, by the designer's decision recorded as the second exception in `scope-rule` (line 36), four built-in prototype members are replaced by discriminating refusals: `Document.prototype.createElement`, `Document.prototype.createElementNS`, `HTMLElement.prototype.click` and `EventTarget.prototype.dispatchEvent`. Each refuses one named class of call and passes every other call to the platform function with the caller's arguments. This is wrapping and is declared as such; see §4.1. No other built-in is wrapped.
- From V4.8.7 dynamic markup keeps application action attributes (`data-vg-on*`, `data-vg-action`) only when written through `VGDom.setActionHTML` (VG487-01); every other sink drops them.
- From V4.8.8 stored state is treated as outside data: `SecureVaultV455.normalize()`, through which legacy records and a decrypted vault are admitted, holds pet records and known settings to the importer's rule or to their type (**13,257–13,332**) (VG488-01, VG488-03).
- Under `file://` the storage of the document is shared with other local HTML files of the same browser profile; this is reported, not prevented (VG488-02); from V4.8.9 vault creation under `file://` asks for explicit consent first.
- From V4.8.9 the vault state carries a revision counter (`meta.rev`) that is stamped before every encrypted write; the highest revision seen is kept in localStorage, and opening an older copy raises a warning (**13,334–13,379**). Under `file://` vault creation asks for explicit consent first.
- From V4.8.9 the secure input and confirmation dialogs are created when the script loads (**5,901**), so their element ids exist before any dynamic markup.
- The visible copy does not describe the interface as a disguise, the operational-use scope is shown on the home and SOS screens, and optional alert notifications name neither the application nor the label. `Sanitizer.safeId` refuses reserved object keys at the source.
- From V4.9.1 user-facing text in all seven languages speaks of Bluetooth tags; the internal identifiers (`Pet`, the `pets` object store, `pet-*` style classes, `Settings.removePet`) keep their names so stored data and backups stay readable (`disclosed-residuals` (15)).
- From V4.9.1 `window.VitalGuardHardenedImport` is sealed non-writable and non-configurable immediately after its third and final assignment in `patchSessionPersistence` (**14,913**), and the export seal records it under `sealedAfterInit`. The same line points `V40UI.exportEncrypted` at the confirmed `DataManager.exportAll`, so no route reaches the earlier `CryptoBox` path after start-up.
- From V4.9.2 the home title, notice and pillars describe an offline research demonstrator, testable on ordinary Android phones; no screen claims resistance to surveillance or readiness for deployment. From V4.9.3 the home notice, the first help card and the `security-scope` declaration (line 25) state a pre-audit build, not for field use prior to independent review. The self-test case `v492:dictionaries carry no earlier wording` checks the shipped source in all seven languages.
- From V4.9.4 the early verifier (**1,788–1,851**) no longer accepts a lock on descriptor shape alone: it asks the core (`VitalGuardHardening.inspectNow()`, **684**) to compare each lock with the core's own refusing stub. A critical deviation shows a text-only notice and closes vault creation, vault unlock and backup import (`vg494SensitiveAllowed`, **13,382–13,390**). Labels and free text drop bidirectional controls and invisible characters (**1,853–1,859**). `runAllAsync()` repeats the two compile probes once in a page task (**17,961–17,984**), `self-test-scope` (line 35) states how to start the suite, and `disclosed-residuals` item (8) states the measured `rel=prerender` behaviour (line 37).
- From V4.9.5 a backup is imported only as a whole. It is refused, with the record and field named, when any record is not an object, when a field the importer reads has the wrong JSON type, or when two records share an id (`VG495_IMPORT_CONTRACT`, **14,494–14,547**, applied at **14,563** before any record is sanitised). Nothing is converted or silently dropped; `null` stands for an absent value, because JSON writes `NaN` as `null`. The header of a v3 backup is checked before the passphrase prompt (**14,603**), and `V455Crypto.decryptPassphrase` refuses a call that states no purpose (**12,730**). Both `Sanitizer` objects are frozen (**1,869**, **10,028**); the guard's policy, sink functions and wrapper are fixed properties while its counters stay writable (`VG495_GUARD_FIXED_MEMBERS`, **3,137–3,144**); `VGDom` reads the guard through the script binding (**3,159**); the async generator constructor is refused by the core with the rest of its family (**553**); and record ids interpolated into markup templates pass `_vgI()`. `disclosed-residuals` (7) states that history traversal is allowed and why, and (8) states that the `rel=prerender` request was also observed over http(s).
- From V4.9.6 security dialogs, refusal reasons and the start-up warning are shown in the language chosen in the app, from one table of English sources and six translations (`VG496_SECURITY_TEXT`, **1,382–1,726**). The table is applied where the toast (**3,797**), the secure prompt (**5,677–5,739**), the confirmation dialog (**5,884–5,887**) and the import-mode choice (**12,806–12,810**) write their text; the start-up warning reads the stored language choice before the interface has started (**1,836–1,840**). A message not in the table is shown in English. Toast urgency is still decided on the English source. The four confirmations that asked for a typed English word (import replacement **14,567**, plaintext import **14,611**, legacy envelope **12,776**, hard and factory reset **10,687–10,694**) now show a four-digit code from the CSPRNG that must be typed back. Separately, a dialog that is removed from the page rather than hidden, which is how the import-mode choice closes, now releases the background it made inert (**14,997**); before V4.9.6 the interface stayed inert after that choice until the page was reloaded. Because these dialogs now carry every destructive and plaintext confirmation, they are in the review scope in full (§1, VG496 dialogs).
- From V4.9.7 a start-up check (`VG497_CONTEXT_GATE`, **1,728–1,785**) reads the secure-context flag, WebCrypto and the URL scheme. When encryption is unavailable a notice is shown (**950–954**) and `SecurePrompt.askPassphrase` refuses before any dialog opens (**5,816–5,817**), so vault creation, unlock, encrypted backup and Rescue Pack do not start and nothing is stored permanently. The personal emergency card is no longer retained by default after a lock: unless the user turns on keeping it visible (stored in the vault, off by default), the lock purge clears it from the screen, the QR canvas, the configuration form and `Emergency.data` (`VG497_EMERGENCY_LOCK_PURGE`, **12,969–13,000**), while a running siren continues; unlock reads the profile again (**13,595**). Superseded definitions that could never run were removed from the source, among them two earlier alert routines that put the application and label name into a system notification. `vg496T` and `vg496ConfirmCode` became `const` bindings. The home copy in seven languages describes outages and off-grid use.
- From V4.9.8 `DOMParser.prototype` is frozen by the core (**582**), and the sanitiser hands its pass-through TrustedHTML only to the native parser captured at start-up (**2,901–2,903**, **2,923–2,924**). `vg474SecureBytes` and `vg474SecureBytesFrom` became `const` bindings (**3,280–3,294**), so replacing a `window` property no longer affects confirmation codes or identifiers. Location consent, the vault-lock notice, registration refusals, the Rescue Pack result and storage-full and permission notices are in the translation table, the guide tab describes outages and off-grid use, and the core reports build tag `VG498`.
- The file carries current declarations only; comments are one-line English role descriptions and named markers.
- No external script or stylesheet is loaded at runtime.
- Project Nayuki's QR generator is vendored inline under the MIT License.
- Source text contains documentation URLs and self-test payload strings, but there is no external runtime CDN dependency.
- The in-page hash display is diagnostic only; the complete-file SHA-256 must be verified independently.

---

## 4. WP1 — Zero-Egress and First-Executable Isolation

**Exact block:** **lines 45–689**
**Anchor:** `WP1_ZERO_EGRESS_CORE`, start **45**, end marker **689** (after the closing line)
**Complete executable closure:** through **line 688**

| Item | Exact line | CTRL+F string |
|---|---:|---|
| Core anchor | 45 | `ANCHOR_START: WP1_ZERO_EGRESS_CORE` |
| Telemetry counters | 48 | `var T={rtc:0` |
| Framed execution detection | 64 | `framed=window.top!==window.self` |
| RTC constructor replacement | 77 | `R.rtc=throwStub('WebRTC'` |
| Worker replacement | 79 | `R.worker=throwStub('Worker'` |
| Fetch/XHR/WebSocket/EventSource stubs | 83 | `R.fetch=rejectStub('fetch')` |
| Immutable request and popup locks | 85 | `lock(window,'fetch'` |
| `sendBeacon`, share and Service Worker registration locks | 86–88 | `serviceWorker.register` |
| Form submission locks | 89 | `HTMLFormElement.prototype` |
| Prototype-slot capability locks (VG477-01) | 92 | `ANCHOR_START: VG477_PROTOTYPE_CAPABILITY_LOCK` |
| Optional-surface lock predicate (VG479-03) | 94 | `function lockedOpt(target,prop,value)` |
| `document.open` refusal (VG485-01) | 128 | `ANCHOR_START: VG485_DOCUMENT_OPEN_LOCK` |
| String-bodied timer refusal (VG477-02) | 137 | `ANCHOR_START: VG477_STRING_COMPILE_REFUSAL` |
| Unclaimed surfaces, first pass (VG477-03) | 156 | `ANCHOR_START: VG477_UNCLAIMED_SURFACE_LOCK` |
| Unclaimed surfaces, second pass (VG479-02) | 188 | `ANCHOR_START: VG479_UNCLAIMED_SURFACE_LOCK_2` |
| WebAssembly namespace | 215 | `if('WebAssembly' in window)` |
| `document.domain` setter refusal | 234 | `T.domainSet++` |
| Frame window accessors refused (VG485-02) | 253 | `ANCHOR_START: VG485_FRAME_REALM_LOCK` |
| Frame creation refused; declared exception (VG486-01) | 291 | `ANCHOR_START: VG486_FRAME_CREATION_REFUSAL` |
| `createElement` discriminating refusal | 308 | `R.createElement=function(name){` |
| Navigation listener (VG486-02) | 344 | `ANCHOR_START: VG486_NAVIGATION_GUARD` |
| Load-time navigation reference (VG486A-01) | 349 | `var VG486_BOOT_BASE=` |
| Navigation decision function | 356 | `function navDecision(e,here){` |
| Reference rule: same-document, reload and own-URL (VG486A-01) | 365–369 | `if(type==='reload')` |
| Link activation refused; declared exception (VG486-03) | 391 | `ANCHOR_START: VG486_LINK_ACTIVATION_REFUSAL` |
| Hyperlink decision function | 398 | `function vg486LinkRefused(node){` |
| Unclaimed surfaces, third pass (VG485-04) | 454 | `ANCHOR_START: VG485_UNCLAIMED_SURFACE_LOCK_3` |
| `document.cookie` setter refusal | 499 | `T.cookieSet++` |
| Function-constructor family refused (VG485-07) | 539 | `ANCHOR_START: VG485_FUNCTION_CONSTRUCTOR_REFUSAL` |
| Async generator constructor added to the family (VG495) | 553 | `async function*(){}` |
| Built-in prototype freeze | 567 | `Object.freeze(p);T.proto` |
| Intrinsic freeze (VG479-05) | 569 | `ANCHOR_START: VG479_INTRINSIC_FREEZE` |
| `DOMParser.prototype` frozen (VG498) | 582 | `add(window.DOMParser&&DOMParser.prototype)` |
| `eval` replacement | 589 | `R.eval=function(){` |
| Global bindings of the frozen intrinsics pinned (VG485-06) | 591 | `ANCHOR_START: VG485_GLOBAL_BINDING_PIN` |
| Bounded descriptor self-check | 631 | `function inspect(){` |
| Compile-probe console note (VG486A-04) | 541 | `var compileProbeNoted=false;` |
| Compile-refusal probe (VG479-04) | 647 | `'compile.refused'` |
| Extended invariants: every lock family and `lockFail` (VG485-08) | 648 | `['ws.locked'` |
| V4.8.6 invariants | 659–661 | `['nav.guarded'` |
| Inspection kept for synchronous use (VG494) | 666 | `R.inspect=inspect;` |
| Invariant tick | 667 | `function tick(){var inv=inspect()` |
| Diagnostic API construction | 683–685 | `var api=Object.freeze({profile:` |
| Synchronous identity inspection on the API (VG494) | 684 | `inspectNow:function()` |
| Version-neutral core name (VG486A-03) | 687 | `lock(window,'VitalGuardHardening',api);` |

### Audit tests

- Attempt recovery or re-derivation of blocked APIs through prototypes, `Reflect`, same-origin realms, frames or cached references.
- Verify all locks are non-writable and non-configurable where intended, on the instance and on the prototype slot.
- Verify a partially applied lock cannot produce a passing invariant report.
- Test whether a new realm or browser-specific object exposes an unguarded egress or compile primitive not covered by the two surface passes.
- Confirm the `compile.refused` invariant fails when CSP is degraded and passes when it is enforced.
- Confirm the frame guard fails closed before the main application script.
- Pin a native function or prototype member with code that runs before the core (for example `fetch`, `Navigator.prototype.sendBeacon`, `Document.prototype.createElement` or `eval`), and confirm that `VitalGuardEarlyGuardV479.atLoad` reports the critical item, the notice appears, and vault creation, unlock and import refuse before any prompt (VG494).
- Confirm deployment headers cover the meta-CSP limitations described in §11.
- Attempt to obtain a frame element by any route not listed in `VG486_FRAME_CREATION_REFUSAL`, and confirm `window.length` stays 0.
- Attempt a navigation that carries data and is not cancelled by the listener, including one the platform reports as not cancelable.
- Attempt to move the document URL with `history.pushState` or `replaceState` and then reload or navigate to `location.href`; confirm no request carries the changed query or path (VG486A-01), and that `VitalGuardHardening.navReference()` equals the URL the file was loaded from.
- Attempt to activate a hyperlink from script without passing through `HTMLElement.prototype.click` or `EventTarget.prototype.dispatchEvent`.
- Confirm the four wrapped members return the platform result unchanged for every call they do not refuse, including argument count, `this` binding and thrown exceptions.
- Confirm the name passed to `createElement` is converted to a string once, so that an object whose `toString` changes between reads cannot pass.

### 4.1 The declared exception: four wrapped members

Lines **308** and **317** replace `createElement` and `createElementNS`; lines **425** and **433** replace `click` and `dispatchEvent`. These are the only places in the artifact where a built-in is wrapped rather than refused outright. The reason recorded in the file is that the conditions refused cannot be removed by a plain stub, because the application itself uses the same members for every element it creates and every event it dispatches.

For review, the points that matter are: the refusal test reads element and event state through accessor functions captured at lines **350** and **392**, before any other script runs; the platform functions are held in the closure and are not exported; and `Function.prototype` is frozen, so `.call` and `.apply` on them cannot be replaced. Three further routes are refused outright with no wrapping: `DOMImplementation.prototype.createDocument`, `CustomElementRegistry.prototype.define` and the `XSLTProcessor` constructor at **328–330**, and `Element.prototype.attachShadow` (`lockProto(window.Element,'attachShadow'`) at **443**.

---

## 5. WP2 / WP7 — Anti-Injection and Trusted Types

### 5.1 Action allowlist and two-phase dispatcher

**Policy anchor:** **1,873–2,185**
**Dispatcher:** **2,188–2,202**
**VG473 action pipeline:** **1,917–2,176**
**Argument contract:** **1,948–2,090**

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| WP7 policy start | 1,873 | `ANCHOR_START: WP7_ACTION_POLICY` |
| Frozen namespace/method allowlist | 1,875–1,885 | `const allowed = Object.freeze({` |
| VG473 two-phase pipeline start | 1,917 | `ANCHOR_START: VG473_ACTION_PIPELINE` |
| Placeholder token parsing | 1,923–1,945 | `function parseAtomToken(tok)` |
| Argument-contract start | 1,948 | `ANCHOR_START: VG473_ARG_CONTRACT` |
| Complete contract table | 1,990–2,074 | `const VG473_CONTRACTS` |
| Contract evaluation, fail closed | 2,076–2,089 | `function validateResolvedArgumentContract` |
| Argument-contract end | 2,090 | `ANCHOR_END: VG473_ARG_CONTRACT` |
| Dangerous-token rejection | 2,095 | `if(/constructor` |
| Static/runtime parsing | 2,139–2,154 | `function runtimeParse(action, el, ev)` |
| Legacy parser wrapper | 2,155–2,162 | `function parse(action, el, ev)` |
| Invocation path | 2,171–2,175 | `function invoke(action, el, ev)` |
| Pipeline end | 2,176 | `ANCHOR_END: VG473_ACTION_PIPELINE` |
| Policy end | 2,185 | `ANCHOR_END: WP7_ACTION_POLICY` |
| Capturing event dispatcher | 2,188–2,202 | `const VitalGuardActionDispatcher` |

### Audit tests

- Bypass attempts against the `Namespace.method(args)` grammar, including Unicode, whitespace, escaping, malformed quoting and token concatenation.
- Prototype-pollution attempts against namespace and contract lookup.
- Direct invocation with `null` element/event to confirm runtime contracts cannot be bypassed.
- Exhaustive comparison of every allowlisted method against `VG473_CONTRACTS`.
- Argument-to-sink tracing for reset, delete, import, navigation and BLE acknowledgment methods.
- Validate that unresolved placeholders are accepted only during static validation and are resolved or rejected before invocation.

### 5.2 Parser-based HTML reconstruction, URL policy and attribute allowlists

**Full Trusted Types guard:** **2,205–3,147**
**Parser reconstruction core:** **2,214–2,965**
**Fail-closed sanitiser block:** **2,219–2,964**
**URL policy (contains the style policy since V4.8.0):** **2,294–2,723**
**Data/ARIA allowlists:** **2,726–2,745**

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| Trusted Types guard object | 2,205–2,208 | `const VitalGuardTrustedTypesGuard` |
| Parser-based sanitiser anchor | 2,214 | `ANCHOR_START: WP2_HTML_SANITIZER_CORE` |
| Fail-closed anchor (VG474-01) | 2,219 | `ANCHOR_START: VG474_SANITIZER_FAILCLOSED` |
| Regex pre-filter, not an output path | 2,240 | `function neutralizeHTMLRegex(input)` |
| Allowed HTML tags | 2,261–2,272 | `const VG472_TAGS` |
| Entire-subtree drop list | 2,274–2,280 | `const VG472_DROP` |
| General attribute allowlist | 2,282–2,291 | `const VG472_ATTRS` |
| Shared URL policy start | 2,294 | `ANCHOR_START: VG473_URL_POLICY` |
| Blob and download pair (VG476-01) | 2,297–2,309 | `VG476_BLOB_DOWNLOAD_PAIR_GUARD` |
| URL decision | 2,693–2,721 | `function vg473UrlPolicy(raw, attr, element)` |
| Shared URL policy end | 2,723 | `ANCHOR_END: VG473_URL_POLICY` |
| Exact data-/ARIA-attribute allowlists | 2,726–2,745 | `VG473_DATA_ATTR_ALLOWLIST` |
| DOM-clobber guard (VG475-01) | 2,748–2,769 | `VG475_DOM_CLOBBER_GUARD` |
| Action-attribute provenance (VG487-01) | 2,771–2,773 | `VG487_ACTION_ATTRIBUTE_PROVENANCE` |
| Reserved global identifiers (VG487-02) | 2,776–2,810 | `VG487_RESERVED_GLOBAL_IDS` |
| Action attribute dropped unless declared | 2,823 | `if(!vg487KeepActions)` |
| Attribute-copy enforcement | 2,812–2,874 | `function vg472CopyAttrs(from, to)` |
| Style attribute routed to the declaration policy | 2,867 | `vg480SafeStyleAttribute(v)` |
| Rebuild recursion and budget | 2,876–2,899 | `function vg472Copy(from, to, depth, budget)` |
| Parse-admission policy | 2,907 | `createPolicy('vitalguard-parser'` |
| Native parser captured once (VG498) | 2,902 | `VG498_NATIVE_PARSER` |
| Parser seam (VG479-06) | 2,931 | `function neutralizeHTMLWith(input, ParserCtor, ctr)` |
| TrustedHTML only to the native parser (VG498) | 2,923 | `Ctor === VG498_NATIVE_PARSER` |
| DOMParser reconstruction | 2,962 | `function neutralizeHTML(input)` |

### 5.3 Style declaration policy

Dynamic `style` attributes are decided by a declaration parser, not by pattern matching.

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| Layout-escape refusal (VG477-04) | 2,313 | `function vg477SafeLayoutStyle` |
| Declaration policy start (VG480-01) | 2,325 | `ANCHOR_START: VG480_STYLE_DECLARATION_POLICY` |
| Normaliser: comments, escapes, case | 2,373 | `function vg480NormalizeCss` |
| Value validation | 2,436 | `function vg480ValidateValue` |
| Coverage predicate (VG482-06) | 2,477–2,582 | `VG482_CSS_COVERAGE_PREDICATE` |
| Attribute decision | 2,584 | `function vg480SafeStyleAttribute(raw)` |
| Full-container overlay refusal (VG481-04) | 2,619 | `function vg481FullContainerOverlay` |
| Trusted static layout registry | 2,633–2,663 | `VG481_TRUSTED_LAYOUT_REGISTRY` |
| Public policy object | 2,678 | `window.VitalGuardStylePolicyV480` |
| Declaration policy end | 2,692 | `ANCHOR_END: VG480_STYLE_DECLARATION_POLICY` |

### 5.4 Single sanitise pass and explicit sink wrapper

Since V4.7.8 no built-in DOM sink is redefined. The four members wrapped under the V4.8.6 exception (§4.1) are not markup sinks. Dynamic markup reaches the document only through `VGDom`. In this build the sole direct `innerHTML` assignment is at line 3,018, inside the shared write function `vg487Write`. `VGDom.setHTML(` is called at 44 places (one of them in the V4.8.9 self-test) and `VGDom.setActionHTML(` at 16 (V4.9.7 removed superseded definitions that wrote through both); only the second keeps application action attributes (VG487-01).

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| Trusted Types policy creation | 2,970 | `createPolicy('vitalguard-html'` |
| Single sanitize pass | 2,977–3,004 | `VG473_SINGLE_SANITIZE_PASS` |
| Sink entry (fourth argument `keepActions`) | 2,978 | `guard.htmlForSink = function` |
| Self-test action probe (VG487-01) | 2,990 | `guard.htmlWithActions = function` |
| Unusable-parser probe | 2,999 | `guard.probeUnusableParser = function` |
| No prototype interception (VG478-01) | 3,006–3,041 | `VG478_NO_PROTOTYPE_INTERCEPTION` |
| Shared write function (VG487-01) | 3,016 | `function vg487Write` |
| Sole direct `innerHTML` write | 3,018 | `el.innerHTML = safe;` |
| Declared action route (VG487-01) | 3,026 | `setActionHTML: function(el, value)` |
| MutationObserver URL/action scrubber | 3,078 | `guard.scrubNode = function(root)` |
| Scrub termination and frame scrub (VG485-02, VG485-03) | 3,045–3,099 | `VG485_SCRUB_TERMINATION` |
| Frame-capable element removal, bounded | 3,052 | `function vg485ScrubFrame(el, ctr)` |
| Refused URL attribute removed, not rewritten | 3,065 | `function vg485NeutraliseUrlAttr` |
| `document.write` own-property refusal | 3,117 | `const vg477WriteStub` |
| Share lock read-only assertion (VG478-04) | 3,124–3,137 | `VG478_SHARE_ASSERTION_ONLY` |
| Guard members fixed; counters stay writable (VG495) | 3,139–3,143 | `VG495_GUARD_FIXED_MEMBERS` |
| Public sink wrapper | 3,157 | `const VGDom = Object.freeze({` |
| Guard read through the script binding (VG495) | 3,159 | `const g = VitalGuardTrustedTypesGuard;` |

### Audit tests

- Mutation XSS, namespace confusion, nested-tag obfuscation and comment-boundary payloads.
- SVG, MathML, `<template>`, form and parser-repair edge cases.
- URL obfuscation with entities, control characters, Unicode separators and protocol-relative URLs.
- `blob:` and `data:` policy tests by element and attribute.
- CSS comments, escapes, duplicate declarations, `!important`, viewport units and full-container overlays against the declaration policy.
- Completeness comparison of every runtime `setAttribute`, `dataset`, `VGDom.setHTML`, `VGDom.setActionHTML`, `VGDom.insertHTML` and fragment call against the policy.
- Confirm that action attributes reach the document only through `VGDom.setActionHTML`, that every value interpolated by its sixteen call sites is escaped, and that the declaration cannot outlive one synchronous call, including a call that throws (VG487-01).
- Attempt a dynamic `id` that shadows a top-level script name or a platform property (VG487-02).
- Enter `|`, `:` and line breaks in each emergency-card field and confirm the QR payload keeps exactly five fields (`Emergency.getPayload`, **8,570–8,573**, V4.9.2).
- Plant a stored record in which every string field carries markup, follow migration and unlock, and confirm that no screen renders an element or action attribute that the templates do not write (VG488-01). Include the registration wizard and the Rescue Pack screens.
- Search for any direct `innerHTML`, `outerHTML` or `insertAdjacentHTML` use that does not pass through `VGDom`.
- Try to replace a guard function, the guard policy or a `Sanitizer` method from script, and confirm the assignment is refused while the guard counters still count (V4.9.5).
- A prompt hint is written through `VGDom.setHTML` after translation (**5,679**). Confirm that no translation carries markup the English source does not carry, and that a hint containing outside data cannot reach the sink unsanitised (V4.9.6).
- Run each message pattern in `RULES` (**1,593–1,620**) against long messages built from outside data (field names, envelope keys, check names) and confirm the cost stays bounded; a message longer than 2,000 characters skips the patterns (**1,652**) (V4.9.6).
- TOCTOU analysis between node insertion and MutationObserver scrubbing.
- Browser-specific Trusted Types and DOMParser behaviour.

---

## 6. WP6 — Data Sovereignty

### 6.1 WP6-a — Crypto core

#### Primary V455 crypto path

**Configuration:** **12,645–12,656**
**Crypto object:** **12,706–12,793**
**Legacy compatibility block:** **12,738–12,788**
**VG473 legacy precheck:** **12,754–12,773**

| Item | Exact line | CTRL+F string |
|---|---:|---|
| Iteration configuration | 12,649 | `iterations:600000` |
| Crypto core anchor | 12,705 | `ANCHOR_START: WP6A_CRYPTO_CORE` |
| `V455Crypto` object | 12,706 | `const V455Crypto = Object.freeze({` |
| Passphrase byte buffer wiped (VG479-08) | 12,715 | `passBytes.fill(0)` |
| PBKDF2 derive | 12,716 | `crypto.subtle.deriveKey` |
| Purpose-bound AAD | 12,718 | `aad(meta)` |
| Fresh salt and 12-byte IV | 12,720 | `new Uint8Array(12)` |
| Envelope field list in the v3 reader (VG483-01) | 12,728 | `VG483_ENVELOPE_KEYS.indexOf(k)` |
| Stated purpose required (VG495, I1) | 12,730 | `typeof purpose!=='string'` |
| AES-GCM decrypt with AAD | 12,734 | `additionalData:this.aad(env)` |
| Legacy decrypt anchor | 12,738 | `ANCHOR_START: WP6A_LEGACY_DECRYPT` |
| VG473 structural precheck | 12,754–12,773 | `VG473_LEGACY_PRECHECK` |
| Legacy approval by code (VG496) | 12,776 | `vg496ConfirmCode({title:'Legacy` |
| Legacy decrypt execution | 12,779 | `decryptLegacyBackup` |
| Crypto core end marker | 12,795 | `ANCHOR_END: WP6A_CRYPTO_CORE` |

#### Earlier encrypted-export path

**Exact block:** **10,749–10,809**

- PBKDF2 parameters appear at **line 10,771**; the passphrase byte buffer is wiped at **line 10,769**.
- After start-up no route reaches this path: the importer is replaced at **14,621** and both export routes at **14,621** and **14,913** (V4.9.1). The self-test case `v491:the backup button uses the confirmed export path` checks the export route.
- Audit this path separately for parameter agreement, IV generation, envelope validation and decryption failure behaviour, and confirm that nothing reaches it once start-up has finished.

### Review focus

- Fresh IV generation for every encryption path.
- AAD reconstruction and purpose separation, including a call that states no purpose (V4.9.5).
- Strict version, algorithm, KDF, iteration and field-list validation before key derivation.
- Legacy v1/v2 downgrade or confusion attempts.
- Base64 parser behaviour and size bounds before KDF execution.
- Passphrase lifetime and avoidable retention in memory.

### 6.2 WP6-b — At-rest encrypted vault

**Full vault object and exports:** **13,381–13,611**
**Anchored core:** **13,381–13,612** (the end marker follows the export)

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| Vault section comment | 13,380 | `Encrypted at-rest vault` |
| Secure-vault anchor | 13,381 | `ANCHOR_START: WP6B_SECURE_VAULT` |
| Vault object | 13,391 | `const SecureVaultV455={` |
| State normalisation and binding metadata | 13,395 | `normalize(s)` |
| Vault input policy (VG488-01, VG488-03) | 13,257–13,332 | `VG488_VAULT_INPUT_POLICY` |
| Rescue-ID rule shared with the importer | 13,266 | `function vg488RescueId(v)` |
| Pet record held to type on admission | 13,404 | `vg488VaultPet(p);` |
| Known settings held to type on admission | 13,414 | `vg488VaultSettings(vg475VaultMap(` |
| Migration prompt states the record count | 13,531 | `vg488MigrationNotice(this)` |
| Revision stamped before encryption (V4.8.9) | 13,462 | `vg489StampRevision(this,candidate)` |
| Highest revision recorded after the envelope is stored | 13,465 | `vg489NoteRevision(vg489RevisionOf(candidate))` |
| Older copy warning on unlock | 13,523 | `vg489AcceptRevision(this)` |
| Consent before a vault is created under `file://` | 13,530 | `vg489ConfirmSharedStorage()` |
| Revision helpers and export | 13,334–13,379 | `VG489_VAULT_REVISION` |
| Raw envelope read/write/delete | 13,419–13,436 | `rawGetEnvelope` |
| Vault AAD and decryption | 13,437–13,449 | `vaultAad(env)` |
| Fresh 12-byte vault IV | 13,450–13,457 | `async encryptState(candidate)` |
| Atomic persistence with epoch | 13,458 | `async persist(candidate,epoch)` |
| Atomic update queue | 13,471 | `atomicUpdate(mutator)` |
| Write invalidation / epoch advance | 13,485–13,487 | `invalidateWrites` |
| Start-up guard gate (VG494) | 13,382–13,390 | `function vg494SensitiveAllowed` |
| Unlock refused on a failed start-up check (VG494) | 13,519 | `vg494SensitiveAllowed('Unlocking` |
| Vault creation and migration | 13,527 | `createOrMigrate` |
| Creation refused on a failed start-up check (VG494) | 13,528 | `vg494SensitiveAllowed('Creating` |
| Raw full clear | 13,538 | `clearAllRaw` |
| Lock and unlock | 13,575–13,598 | `async lock(reason)` |
| Emergency profile read again on unlock (VG497) | 13,595 | `await Emergency.load(); }catch` |
| Strict atomic update (VG481-02) | 13,599 | `atomicUpdateStrict` |
| Store integration | 13,751–13,763 | `Store.savePet=async function` |
| `Store.clearAll` persistence hook | 13,755 | `Store.clearAll=async function` |

### Audit tests

- Concurrent mutator serialization.
- Stale `writeEpoch` rejection before and after mutation.
- Wipe or lock occurring while a queued update is awaiting encryption or storage.
- `writeBlocked` and `finishInvalidation` correctness on exceptions.
- Full removal of vault fallback, language and replay keys.
- Locked, migration-required, ephemeral and unlocked mode transitions.
- Single-envelope re-encryption behaviour and storage-exhaustion handling.
- Stored state as input: compare `vg488VaultPet` field by field with `v455SanitizePet`, and look for a stored field that reaches a template unescaped or a sink untyped (VG488-01).
- Confirm that a well-formed record and well-typed settings pass through `normalize()` unchanged, and that a wrongly typed value is removed, not converted.
- Delete the envelope, plant legacy records, and confirm what the user is shown before a new vault adopts them.
- Replace the envelope with an older copy, with and without resetting the revision marker `vg41_vault_rev_v489`, and confirm what the unlock shows (V4.8.9).
- Confirm that the revision cannot decrease through a normal write, a migration or an accepted older copy, and that a full wipe removes the marker.

### 6.3 Lock lifecycle

Introduced in V4.8.0 and corrected in V4.8.1 to V4.8.3. The vault can lock on idle or page hide; locking clears keys and plaintext copies, and operations that were already running when the lock happened are discarded rather than allowed to write.

| Item | Exact line(s) | CTRL+F string |
|---|---:|---|
| Generation tokens (VG482-01) | 3,297–3,459 | `VG482_LIFECYCLE_GENERATION` |
| Store outcome register (VG482-04) | 3,391 | `const VitalGuardStoreOutcomeV482` |
| Object-URL registry (VG482-02) | 3,425 | `const VGObjectUrl` |
| Vault keyspace guard (VG475-03) | 12,838–12,866 | `VG475_VAULT_KEYSPACE_GUARD` |
| Idle lock (VG480-03) | 12,868 | `ANCHOR_START: VG480_VAULT_IDLE_LOCK` |
| Plaintext cache clearing (VG481-01) | 12,871 | `function vg480ClearPlaintextCaches` |
| Lock readback | 12,941 | `function vg481LockReadback` |
| Lock purge (VG482-02) | 12,965–13,254 | `VG482_LOCK_PURGE` |
| Emergency card purge unless kept (VG497) | 12,969–13,000 | `VG497_EMERGENCY_LOCK_PURGE` |
| Emergency elements excepted only when kept | 13,042 | `if(!vg497EmergencyKeptOnLock()) return false` |
| Purge step and read-back for the card | 13,116 | `step('emergency.card'` |
| Synchronous lock phase | 13,193 | `function vg482LockSyncPhase` |
| Environment mode (VG480-04) | 13,614–13,696 | `VG480_ENVIRONMENT_MODE` |
| Idle lifecycle wiring | 13,699–13,729 | `VG480_IDLE_LIFECYCLE` |
| Locked-store refusal (VG481-02) | 13,733–13,762 | `VG481_LOCKED_STORE_REFUSAL` |
| Late generation guards | 18,184–18,220 | `VG482_LATE_GENERATION_GUARDS` |

### Audit tests

- Lock during an awaited render, registration, prompt, decryption or import, and confirm nothing is written after the lock.
- Confirm every plaintext mirror listed in the readback is cleared. With the setting “Keep the emergency card visible while the vault is locked” off (default), confirm that a lock, idle or manual, also clears the name, phone, medical note, QR canvas and configuration form from the screen and `Emergency.data`, that a running siren keeps running, and that unlock restores the profile without overwriting it with empty values; with the setting on, confirm the card is kept (V4.9.7).
- Open the file in a context without WebCrypto (for example plain `http://` on a network address) and confirm that the notice appears and that vault creation, unlock, encrypted backup and Rescue Pack refuse before any passphrase dialog opens (V4.9.7).
- Confirm every `Store` write while locked returns a visible refusal rather than `true`.
- Confirm the environment verdicts do not over-state a capability under `file://`.
- Confirm `storageIsolation` and the banner state shared storage under `file://` and only there (VG488-02).

### 6.4 WP6-c — Import boundary

The effective import path is layered. Review all listed locations; the later transactional importer supersedes the earlier implementation.

| Layer | Exact line(s) | Purpose |
|---|---:|---|
| UI fallback dispatch | **9,080–9,094** | Calls `window.VitalGuardHardenedImport` when available (line 9,089). |
| Preliminary limits and parser | **12,565–12,600** | File-size, text-size, depth/node, dangerous-key and early sanitisation boundary; first handler assignment at 12,599. |
| VG473A scope exports | **12,611–12,634** | Makes closure-local helpers reachable by later security paths. |
| Import contract and envelope header (V4.9.5) | **14,494–14,547** | Record shape, JSON type of every field the importer reads, unique ids; the v3 header before the passphrase prompt. A refusal is whole and names the record and field. |
| Effective transactional importer | **14,549–14,621** | Final validation, decryption, plaintext approval by code, merge/replace and atomic update. |
| Import generation gate | **14,579–14,619** | Lifecycle token checked after every await (VG483-03). |
| Persistent-vault import gate | **line 14,913** | Wraps import to reject it while the encrypted vault is inactive. |
| Import handler seal (V4.9.1) | **line 14,913** | Seals `window.VitalGuardHardenedImport` non-writable and non-configurable after its final assignment. |
| Vault bridge | **15,080–15,091** | Ensures vault creation/unlock before import and related persistence operations. |

#### Effective importer key lines

| Item | Exact line | CTRL+F string |
|---|---:|---|
| Import contract (VG495, F4/F5) | 14,506 | `function vg495StrictBackup` |
| Envelope header check (VG495, I2) | 14,541 | `function vg495EnvelopeHeader` |
| Shape / dangerous-key validator | 14,549 | `function v455AssertShape` |
| Imported BLE signature de-binding | 14,551 | `function v455SanitizeSignature` |
| Pet sanitiser | 14,553 | `function v455SanitizePet` |
| Pre-replace recovery backup | 14,559 | `function v455RecoveryBackup` |
| Atomic apply function | 14,561–14,577 | `async function v455ApplyImport` |
| Contract applied before records are sanitised (VG495) | 14,563 | `vg495StrictBackup(data);const pets` |
| Replacement confirmed by code (VG496) | 14,567 | `title:'Confirm replacement'` |
| Import without a persistent vault refused (VG480-06) | 14,570 | `Import needs an unlocked encrypted vault` |
| Final import handler | 14,587–14,618 | `async function v455HandleImport` |
| Import refused on a failed start-up check (VG494) | 14,588 | `vg494SensitiveAllowed('Importing` |
| Legacy precheck before passphrase | 14,596 | `vg473LegacyPrecheck` |
| Envelope field list before passphrase | 14,602 | `VG483_ENVELOPE_KEYS.indexOf(k)` |
| Header checked before passphrase (VG495, I2) | 14,603 | `const vg495Header=` |
| Plaintext import approved by code (VG496) | 14,611 | `title:'Approve plaintext import'` |
| Exported validator applies the same contract (VG495) | 14,620 | `envelopeHeader:vg495EnvelopeHeader` |
| Effective handler assignment | 14,621 | `window.VitalGuardHardenedImport=v455HandleImport` |

### Audit tests

- JSON depth, node, child-count and dangerous-key limits.
- Revalidation after decryption.
- Imported BLE metadata cannot become a trusted local binding.
- Reserved IDs and merge-key handling.
- Merge and replacement atomicity, cancellation and rollback.
- Voice-data URL type and size enforcement.
- The legacy approval step cannot be reached by malformed legacy envelopes before structural checks.
- Import cannot proceed without an active persistent vault.
- A lock during the import ends it silently and leaves the stored state unchanged.
- `window.VitalGuardHardenedImport` cannot be reassigned or redefined once start-up has finished, and no assignment follows the seal (V4.9.1).
- Every validation refusal thrown by `v455ApplyImport` is counted as `validation`, not `other`, in the diagnostics snapshot (`classifyImportError`, **3,490**, V4.9.2).
- Give every field the importer reads each wrong JSON type (text for a number, a list or an object for text, a number for a flag) and confirm the whole import is refused with the record and field named; confirm that `null` is accepted as an absent value (V4.9.5, F4).
- Mix one malformed record (text, `null`, a number, or a repeated id) into an otherwise valid backup and confirm that nothing is imported (V4.9.5, F5).
- Offer a v3 backup with an unexpected iteration count or made for another purpose, and confirm that no passphrase prompt appears (V4.9.5, I2).
- Import backups written by earlier releases and confirm they still pass the contract; the pre-release run covered a V4.9.4 export only.
- At each code confirmation (replacement, plaintext, legacy envelope, hard and factory reset), confirm that a wrong code, the former English word, Escape and Cancel change nothing, and that the shown code typed in ASCII, Arabic-Indic or fullwidth digits proceeds (V4.9.6).
- After choosing Merge, Replace all or Cancel in the import-mode dialog, confirm that the interface and the next prompt accept input (V4.9.6, B1).
- Check what the secure prompt leaves in its input fields after a submit, a Cancel and a lock (`close`, `cancel`, `cancelForLock` and `submit`, **5,762–5,814**), and whether a passphrase can be read from the page between two prompts (V4.9.6).

---

## 7. v4.7.3 Reinforcement Controls

All v4.7.3 controls are described in the artifact as **IMPLEMENTED-PENDING-INDEPENDENT-RETEST**.

| Control | Exact line(s) | Anchor / locator | Review focus |
|---|---:|---|---|
| **VG473-01** authoritative BLE state machine | **13,785–14,010** | `VG473_BLE_STATE_MACHINE` | Centralised transition authority, bounded block deadline, episode counting, quiet-close and acknowledgment limits. |
| BLE identity observation | **14,013–14,070** | `BLE_IDENTITY_OBSERVE` at **14,059–14,067** | All ambiguity paths delegate to the central state machine. |
| Final exact-bound router | **14,654–14,867** | `Routing closure: final exact-bound router` | Duplicate exact bindings, metadata reproduction, multiple matches and flagged raw-only routing. |
| **VG473-02** action pipeline | **1,917–2,176** | `VG473_ACTION_PIPELINE` | Static/runtime phase separation and direct-invocation contract enforcement. |
| **VG473-02** argument contract | **1,948–2,090** | `VG473_ARG_CONTRACT` | Complete allowlist coverage and value-level constraints. |
| **VG473-03** URL policy | **2,294–2,723** | `VG473_URL_POLICY` | Scheme, entity, separator and attribute-specific policy. |
| **VG473-03** data/ARIA allowlists | **2,726–2,745** | `VG473_DATA_ATTR_ALLOWLIST` | Exact allowlist completeness. |
| **VG473-03** single sanitize pass | **2,977–3,004** | `VG473_SINGLE_SANITIZE_PASS` | Exactly one sanitisation pass before sink use. |
| **VG473-04** capability drift | **9,112–9,210** | `VG473_CAPABILITY_DRIFT` | Exact set comparison across machine, human and JS declarations. |
| **VG473-05** legacy precheck | **12,754–12,773** | `VG473_LEGACY_PRECHECK` | Cheap validation before the approval step, passphrase and KDF. |
| **VG473-06** security self-test | **15,143–18,155** | `VG473_SECURITY_SELFTEST` | Non-destructive invariant tests and truthful PASS/FAIL/WARN/UNAVAILABLE/ERROR reporting. |
| **VG473A** scope exports | **12,611–12,634** | `VG473A_SCOPE_EXPORT` | Accessibility, alert-preference helpers and live V41UI forwarders. |

### 7.1 Rescue Pack replay guard

**Rescue Pack validation, replay ledger and restricted-assist core:** **14,101–14,475**
**Rescue Pack UI wiring:** **15,093–15,111** (`RescueBridge`, installed from **15,115** and **15,116**; it clones the buttons of the card that `V41UI.injectSOSRescuePack` builds at 12,006 and attaches its own handlers). `installRescuePackUIV455` at 14,478 is defined but has no caller in this build; earlier versions of this map cited it as the UI wiring, which did not match the running code.
**Replay ledger implementation:** **14,125–14,391**

| Item | Exact line(s) |
|---|---:|
| Rescue Pack validator, allowlist rebuild (VG487-03) | 14,108–14,120 |
| Replay key | 14,123 |
| Ledger bound and mirror key | 14,126–14,127 |
| Ledger factory | 14,130–14,337 |
| Authoritative read, expiry-only pruning and write | 14,137–14,170 |
| Mirror read and match | 14,172–14,188 |
| Serialised check-and-mark | 14,212–14,262 |
| Cross-context lock with bounded wait | 14,264–14,288 |
| Frozen ledger API | 14,379–14,390 |
| Compatibility replay API | 14,394–14,396 |
| Replay enforcement during assist | 14,432–14,434 |

Review the mirror match at **line 14,185**, which still recognises a legacy raw `jti` inside the encrypted mirror while new writes store `{h,e}`. In this build the mirror can only refuse a pack; the authoritative record is the localStorage ledger with read-back. Confirm this compatibility read cannot create replay disagreement between the authoritative ledger and the mirror.

### 7.2 Passphrase policy

**Exact policy block:** **14,884–14,913**

- NFKC normalisation and length/control checks: **14,885–14,888**
- Repeated-pattern and common-pattern checks: **14,890–14,892**
- Distinct normalised-word rule: **14,893–14,896**
- High-variety alternative paths: **14,897** and **14,902–14,905**
- Runs of four or more identical characters refused: **line 14,889**
- Short mixed phrases containing a year refused: **14,900–14,901**
- Frozen evaluation API: **line 14,908**
- Sensitive prompt wrapper: **line 14,912**
- Inherited weak/strong-vector test: **line 15,130**

Test Unicode normalisation, locale casing, punctuation stripping, repeated phrases, common patterns, sequential strings and legacy unlock compatibility.

### 7.3 Duplicate-binding quarantine

**Local binding predicate:** **14,666–14,669**
**Final router:** **14,730–14,753**
**Registration duplicate rejection:** **14,757–14,779**

- More than one exact local binding is quarantined at **line 14,734**.
- Metadata-clone candidates are raised through the central state machine at **14,737–14,740**.
- Multiple qualified local matches are raised centrally at **14,746**.
- FLAGGED and ACKNOWLEDGED_FLAGGED states ingest raw RSSI only and skip zone processing at **14,748–14,749**.
- Registration of a device already bound to another record is refused at **14,764–14,765**.

### 7.4 Destructive coordination

| Component | Exact line(s) |
|---|---:|
| `Security.fullWipe()` | **5,905–5,920** |
| Reset Center | **10,601–10,746** |
| Hard and factory reset confirmed by code (VG496) | **10,687–10,694** |
| Vault `clearAllRaw()` and write invalidation | **13,538**, **13,485–13,487** |
| `Store.clearAll()` persistence hook | **13,755** |
| Full persistence module | **15,042–15,077** |
| `beforeClearAll()` generation guard | **15,064–15,067** |

Test a full wipe while delayed settings, pet writes, threshold changes, vault transitions and a lock are queued. Verify that no stale write can resurrect deleted state and that `afterClearAll()` leaves persistence usable but empty.

---

## 8. Secondary Areas

### 8.1 Signal math

**Exact range:** **6,107–6,174**

- `KalmanRSSI`: **6,107–6,138**
- `DistanceEstimator`: **6,141–6,174**

Review NaN/Infinity handling, extreme RSSI values, path-loss recalculation, division/logarithm edge cases and numerical stability.

### 8.2 On-device AI pack

**Exact range:** **10,221–10,472**

- `KNNLite`: **10,221–10,261**
- `RLSCalibrator`: **10,264–10,311**
- `IsolationForestLite`: **10,314–10,400**
- `AIPackV4`: **10,403–10,472**

Review bounded sample retention, imported model state, random sampling, division-by-zero/degenerate trees and local-only persistence.

### 8.3 BLE scan filters and permission boundary

**Exact BLE engine range:** **7,595–7,799**

- Capability check and support verdict: **7,621–7,630**
- Filter construction: **7,660–7,673**
- Scan request and permission boundary: **7,675–7,749**; `requestLEScan` at **7,722**
- Stop and bounded restart lifecycle: **7,751–7,798**

- Scan-unavailable reason on the registration screen: **7,901–7,903** (V4.9.1); it reads `BLE.supportVerdict().reason`.

Confirm received advertisements remain local and no scan option accidentally widens the intended surface. `requestLEScan` is exposed in current Chrome only behind the Experimental Web Platform features flag (`disclosed-residuals` (14)).

### 8.4 CSPRNG local record IDs

**Exact block:** **3,277–3,295** and **3,565–3,585**

`genLocalIdSuffix()` at **3,573** and `genRescueId()` at **3,565** take bytes only from `vg474SecureBytes` and refuse rather than fall back when no cryptographic source is available (VG474-04). Rejection sampling removes modulo bias. The source seam at **3,280** lets the self-test supply bytes without modifying `window.crypto`. From V4.9.8 `vg474SecureBytes` and `vg474SecureBytesFrom` are `const` bindings (**3,280–3,294**), so a script that replaces `window.vg474SecureBytes` does not change the bytes used for identifiers or confirmation codes.

---

## 9. Supply Chain — Embedded Third-Party Component

### Project Nayuki QR generator

| Item | Exact line(s) |
|---|---:|
| Component and licence notice | **6,526** |
| Vendored `qrcodegen` implementation | **6,526–7,367** |
| Local application wrapper `QRGenerator` | **7,370–7,419** |
| SPDX / third-party meta declaration | **lines 15–16** |

Audit tasks:

- Compare the vendored code with the claimed upstream release or document modifications.
- Confirm the MIT notice remains intact.
- Confirm the generator performs no network I/O.
- Confirm QR payload creation and rendering are reached only through intended local workflows.

The dependency posture is: **no external runtime dependency, with one vendored MIT-licensed QR implementation**.

---

## 10. Disclosed Residual Risks

The artifact states its residuals in one `disclosed-residuals` meta element at line 37. That element is the authoritative statement; the points below summarise it for orientation.

- Meta CSP cannot enforce `frame-ancestors` or `sandbox`; see `security-limitations` at **line 23**.
- Same-origin navigation carrying data (VG486A-01, closed in V4.8.6 build tag VG486A): the reference for reload and own-URL navigation is fixed at load time and same-document URL changes other than the fragment are refused. A traversal to an entry created before this document loaded is the user's history and is still allowed; from V4.9.5 `disclosed-residuals` (7) states this and why.
- Top-level navigation: the `location` object cannot be made immutable by page script. From V4.8.6 the navigation itself is cancelled by a listener on the platform `navigate` event (**344–388**). On an engine without the Navigation API there is no listener, the invariant `nav.guarded` reports false, and the residual stands as before. A navigation the platform marks as not cancelable is counted in `navUncancelable` and reported, not stopped.
- Browser and operating-system compromise are outside the artifact trust boundary.
- `style-src-attr 'unsafe-inline'` remains because the static shipped markup still carries attribute styles; dynamic attributes are bounded by the declaration policy.
- String compilation: from V4.8.5 the `Function`, async-function and generator-function constructors are refused in file (**539–565**) as well as by CSP. From V4.9.5 the async generator constructor is refused in file as well (**553**). The pre-guard script therefore needs an engine that parses `async function*` (ES2018); the main script already needs a later syntax level (`?.` and `??`, ES2020), so no engine that could run the application loses the core. The `compile.refused` invariant at **line 647** observes the CSP refusal through the platform constructor held in the core closure.
- **Self-test started from the DevTools console (V4.9.4).** In Chromium a console evaluation is exempt from the CSP compile check. `runAllAsync()` repeats the two compile probes once in a page task before it reports, and a real policy deviation still fails; `runAll()` typed into the console still reports them as FAIL. `self-test-scope` (line 35) states how to start the suite.
- **Start-up identity check (V4.9.4).** Code that runs before the first script can still act in ways the check does not observe. From V4.9.6 the notice follows the stored language choice in seven languages. Monitoring and the rest of the interface stay available; only vault creation, unlock and import close.
- **Labels (V4.9.4).** ZWNJ and ZWJ are kept because Persian text and emoji sequences need them. Visually confusable letters from different scripts are not addressed.
- **Import contract (V4.9.5).** A backup in which any record is not an object, any field the importer reads has the wrong JSON type, or two records share an id is refused as a whole; there is no repair path inside the application. Fields the importer does not read (for example `aiState`, `alertHistory` and `lostEvents`) are not type-checked, because the import resets them. Backups written by releases earlier than V4.9.4 were not available for the pre-release run.
- **Guard, sanitiser and vault objects (V4.9.5).** The guard's counters and `guard.observer` stay writable, and `SecureVaultV455` is not frozen because its state fields change. This matters only once script is already executing in the document (§2.4); in pre-release testing a replaced `guard.dom` or `guard.policy` still could not write untyped markup, because Trusted Types refused the write.
- **Security text in seven languages (V4.9.6, extended in V4.9.7 and V4.9.8).** The translations were prepared without review by native speakers; the English text is authoritative (`disclosed-residuals` (17)). A message that is not in the table, or a part of a message that comes from outside data (a field name, a check name, an error raised by the browser), stays in English. Location consent, the vault-lock notice, registration refusals, the Rescue Pack result and storage-full and permission notices were added in V4.9.8; other notices, for example the toast after saving the emergency profile, are still English only. Before the interface has started, the start-up warning follows the stored language choice only, as the interface itself does.
- **Code confirmations (V4.9.6).** The four-digit code is shown in the same dialog and guards against an accidental confirmation; it is not an authentication step and does not protect against a person or script already able to operate the page.
- Generic BLE advertisements are not cryptographic identity authentication.
- FLAGGED BLE data remains advisory raw signal only; it must not produce directional guidance, SAFE identity claims or life-safety decisions.
- The vault uses one encrypted state envelope, so small writes re-encrypt the complete sensitive state.
- PBKDF2 at 600,000 iterations is not memory-hard. JavaScript strings holding a passphrase cannot be wiped; only the byte buffer is.
- A WebCrypto operation already running when the vault locks completes inside the engine; its result is discarded rather than cancelled.
- The Rescue Pack replay ledger is browser-profile-local and can be removed by clearing local data. Cross-context single use requires Web Locks, which needs a secure context; under `file://` Rescue Assist is refused instead.
- Diagnostics counters are in memory, reset on reload, and include refusals made by the self-test itself.
- A detached SHA-256 digest authenticates bytes only when obtained through an independent trusted channel; it is not a digital signature.
- The capability machine manifest is at **line 29**, the user-facing notice at **969–977**, and the exact-set drift guard at **9,112–9,210**. Review all three for agreement.
- **Connection hints through a `link` element (open; text corrected in V4.9.4 and V4.9.5).** In Chromium a `link` element with `rel="prerender"` inserted by script already running in the document starts a DNS lookup and can deliver an HTTP request to an arbitrary external host, not only to the hosting origin, both when the file is opened from `file://` and when it is served over http(s). In the V4.9.5 re-measurement the request reached a listener on another port of the loopback address in 24 of 38 headless Chromium runs across the V4.9.4 and V4.9.5 builds, and not in the others; the V4.9.4 statement that only `file://` was affected came from a test environment without outbound network. It is not governed by CSP. In pre-release testing `dns-prefetch`, `preconnect`, `prefetch` and `preload` made no request in headless Chromium, and Firefox and WebKit made none for any of them. The observer removes the refused `href` only after the request has started. Refusing creation of `link` elements would not close it, because the static manifest link at line 42 is an existing element that script can re-point or clone. Closing it would mean removing that element, which removes the install manifest; that is a product decision and was not taken here. The condition requires script already executing in the document.
- A frame inserted by a browser extension from its own script world is removed by the observer at the next microtask, not prevented; the wrappers of §4.1 apply to the page's script world only.
- The frame-route and navigation enumerations in `VG486_FRAME_CREATION_REFUSAL` and `VG486_NAVIGATION_GUARD`, and the unclaimed-surface lists, reflect one Chrome build. A route or surface a later browser adds is not covered until it is listed. The `realm.single` invariant reports a child browsing context if one appears.
- Speech output (VG485-05) relies on the platform's own `localService` statement.
- The four declared built-in wraps (§4.1) and `style-src-attr 'unsafe-inline'` are restated as residuals in `disclosed-residuals` (line 37). From V4.8.7 an allowlisted action attribute survives only a sink called through `VGDom.setActionHTML` (VG487-01); the sixteen templates written that way still depend on every interpolated value being escaped (`disclosed-residuals`, line 37). From V4.9.1 the self-test case `v491:stored text fields are escaped in markup templates` scans the shipped script for a stored text field interpolated unescaped into a markup template; it is a pattern check, not a proof. VG488-01 was such a path, through stored state, and is repaired in V4.8.8 at the outputs and at the vault boundary; the dependency itself remains, and no other path is known.
- `Sanitizer.text` keeps quote, apostrophe and ampersand, because it normalises BLE identity strings that must match the advertised bytes (VG487-04). Its output is escaped at every sink; `Sanitizer.name` no longer returns those characters.
- VG478-05 remains open by decision: internal `Pet` methods form decorator chains rather than duplicate definitions, and the chain is retained.
- **Storage shared between local files (open, structural; VG488-02).** Under `file://` every local HTML file opened in the same browser profile shares this document's IndexedDB and localStorage and is not bound by its CSP. It can read the encrypted envelope and send it elsewhere, delete or replace it, delete the replay record and plant legacy records. A dedicated browser profile, a dedicated origin with no other page, or a wrapper application is the operational answer; the file reports the condition and cannot change it.
- If an envelope is deleted and legacy records are planted, the application offers to create a new vault instead of unlocking. From V4.8.8 the prompt states the number of records it would adopt; nothing more is claimed.
- The vault input policy validates the fields handled by `vg488VaultPet` and `vg488VaultSettings`. Other stored strings are escaped at output and are not rewritten on admission.
- **Older vault copies (V4.8.9).** The revision marker is kept in the same browser storage as the vault. A writer who can replace the envelope and reset the marker rolls the vault back without a warning.
- **Emergency card after a lock (V4.9.7).** By default the personal emergency card (name, phone, medical note and its QR code) is cleared from the screen, the QR canvas and page memory when the vault locks. A user can turn on keeping it visible while locked, like the medical ID on a phone lock screen; that setting is stored inside the encrypted vault. If emergency mode is already running, the siren and strobe continue. Without a vault there is no lock, so in session-only mode the card behaves as before (`disclosed-residuals` (3)).
- **Platform requirements for scanning and encryption (V4.9.1, V4.9.7).** `requestLEScan` is exposed in current Chrome only behind the Experimental Web Platform features flag. Web Bluetooth and WebCrypto need a secure context. From V4.9.7 a document opened where WebCrypto is unavailable shows a notice and refuses every passphrase dialog before input; how Android Chrome treats a `content://` opening from a file manager has not been verified on a device. The supported offline path on Android is `http://127.0.0.1` served by a loopback server on the phone, or `https://`, in Chrome with that flag (`disclosed-residuals` (14)).
- **Layered definitions (V4.9.7).** Several methods are still assembled from wrapper chains, where a later block calls an earlier one (diagnostics, registration, start-up and rendering): 18 methods are assigned more than once. Superseded definitions that could never run were removed in V4.9.7, including both earlier alert routines that named the application and label in a system notification, and the V4.9.7 self-test checks that no notification text in the script names the application (`disclosed-residuals` (18)). Flattening the remaining chains needs real-device testing and was not attempted.
- **Internal identifiers (V4.9.1).** `Pet`, the `pets` object store and diagnostics key, `pet-*` style classes and `Settings.removePet` keep their names for stored-data compatibility; only user-facing wording changed.
- **Function declarations with no caller (V4.9.8).** Seven declarations are not referenced anywhere else in the file: `parseAtom` 1,939, `sleep` 10,030, `b64urlEncodeUtf8` 11,944, `b64urlDecodeUtf8` 11,954, `sanitizePet` 12,594, `sanitizeSettings` 12,596 and `installRescuePackUIV455` 14,478. They do not run, so they add no reachable behaviour, but they can mislead a reader about which path is live. They are left in place so that the published hash and this map continue to correspond; removal may be considered for a later build.
- **Self-test in the delivered file (V4.9.1).** The self-test suite ships inside the artifact so it can be run on the delivered bytes. Of its exposed helpers, `guard.htmlWithActions` returns only the sanitised string that `VGDom.setActionHTML` would write, and the clone-state `mockRecord` is a pure object factory.
- **Identifiability.** The document title and storage names identify the application. Optional system notifications (off by default) name neither the application nor the label. Hiding the use of this tool is not a goal of this build.

---

## 11. Deployment Requirements

When served over HTTP(S), verify these response-level controls because the single HTML file cannot enforce all of them itself:

- `Content-Security-Policy: frame-ancestors 'none'`
- `X-Content-Type-Options: nosniff`
- Restrictive `Permissions-Policy`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`
- A clean dedicated origin without an uncontrolled pre-existing Service Worker
- Independent authenticated delivery of the release SHA-256 or a signed release manifest

The artifact records expected response headers at **line 22** and operator-responsibility controls at **line 34**.

---

## 12. Lower-Priority / Integrity-Only Areas

| Area | Exact location | Rationale |
|---|---:|---|
| Inline stylesheet | **691–888** | Static presentation; integrity is covered by the CSP style hash, unchanged since V4.7.3. |
| Static application shell | **889–1,375** | Mostly fixed markup; action-bearing attributes are validated by WP7. |
| I18N dictionaries and localised HTML | **3,808–5,628** | Static localisation content; review only where strings reach HTML sinks. |
| Security text table (V4.9.6; rows added in V4.9.7 and V4.9.8) | **1,388–1,591** | Static translation data (`ROWS`); the prompt hint reaches `VGDom.setHTML`, every other text reaches a text sink. The message patterns that follow (`RULES`, 1,593–1,620) are in scope under §1. |
| Compatibility patches and v4.1 extensions | **10,975–12,287** | Feature layers; review where they reach a sink, a store or the BLE router. |
| Role comments and named markers | Throughout both scripts | One-line English descriptions and navigation markers; not executable. |

Static content is not automatically harmless when it reaches a sink. Any translated or template HTML that flows through `VGDom` remains in scope for the WP2 sink audit.

---

## 13. Internal Identifier Provenance

Identifiers such as `V455`, `V469`, `VG472` to `VG498` and `VG473A` are preserved across later release labels. Storage keys and function names encode module lineage and compatibility history. They should not be treated as version inconsistency findings unless behaviour or declarations actually conflict. For example, `VitalGuardPassphrasePolicyV469` still reports version `4.6.9`. `VitalGuardSecuritySelfTestV473` and `VitalGuardHardeningV451` are historical names; from VG486A the same objects are also reachable as `VitalGuardSecuritySelfTest` and `VitalGuardHardening`. `release-current` (line 33) names the current release. From V4.9.1 the user-facing wording speaks of tags while the internal identifiers keep the earlier `Pet` names.

Relevant provenance locations:

- Current release declarations: **lines 32–38** (`release-current` 33, `scope-rule` 36, `disclosed-residuals` 37).
- Remediation layer (`Remediation layer:` comment; historically the V4.6 remediation section): begins **line 12,639**
- Routing closure (`Routing closure:` comment; historically the V4.6 final risk-closure addendum): begins **line 14,655**
- Capability scope declaration and quick diagnostic test (historically the V4.6.9 final audit hotfix): begins **line 15,123**
- VG473 self-test: **15,143–18,155**

---

## 14. Reproducibility and Verification

1. Obtain `VitalGuard_AI_complete_V49_8.html` and its expected digest through an independent trusted channel.
2. Compute the SHA-256:

   ```bash
   sha256sum VitalGuard_AI_complete_V49_8.html
   ```

3. Expected result:

   ```text
   030915947cc2859bcbf78093198ae3f1083b5917c598c6520e18742440157868
   ```

4. Confirm the physical line count is **18,340** (`wc -l`) and the size is **1,140,388** bytes.
5. Confirm the marker count:

   ```bash
   grep -c "ANCHOR_START:" VitalGuard_AI_complete_V49_8.html   # expected 96
   ```

6. If the digest differs, do not use this line map. Recalculate every line location and CSP hash.

---

## 15. Highest-Uncertainty Areas for External Review

1. **Recovery of locked egress and compile capabilities** — **45–688**.
2. **Action grammar, method allowlist and argument-contract completeness** — **1,873–2,202**.
3. **Parser reconstruction, style declaration policy, URL policy and attribute allowlists** — **2,205–3,147**.
4. **Completeness of the explicit sink boundary** — **2,977–3,171**, and every `VGDom` call site, including which ones use `setActionHTML` (VG487-01).
5. **Vault atomic-update, lock lifecycle and destructive-write race behaviour** — **12,838–13,763** with **15,042–15,077** and **18,184–18,220**.
6. **Effective transactional import and legacy-envelope ordering** — **14,549–14,621** with **12,754–12,773**.
7. **Authoritative BLE state transitions and final exact-bound routing** — **13,785–14,010** and **14,655–14,867**.
8. **Replay ledger durability, cross-context locking and mirror agreement** — **14,125–14,391**, especially **line 14,185**.
9. **The four wrapped members and the navigation listener** — **291–451**: equivalence with the platform functions for every call not refused, completeness of the frame-route and navigation enumerations, and the fixed load-time reference of VG486A-01 (**349**, **363–369**).
10. **Truthfulness and coverage of the non-destructive security self-test** — **15,143–18,155**.
11. **Stored state as input** — **13,257–13,418**: completeness of the vault input policy against the importer, and every template that writes a stored field (VG488-01).
12. **Vault revision and `file://` consent (V4.8.9)** — **13,334–13,379**, **13,462**, **13,523**, **13,530**: monotonicity of the revision, behaviour when the marker and the envelope are replaced together, and the consent step.
13. **Import handler seal and export routes (V4.9.1)** — **14,621** and **14,913**: that every assignment of `window.VitalGuardHardenedImport` precedes the seal, and that no route reaches `CryptoBox` (**10,749–10,809**) after start-up.
14. **Start-up identity check and sensitive gates (V4.9.4)** — **666**, **684**, **1,796–1,848**, **13,382–13,390**, **13,519**, **13,528**, **14,588**: that a native member pinned before the core cannot produce `atLoad.ok === true`, that each data entry point refuses before any prompt, and that a clean start is unaffected.
15. **Import contract and envelope header (V4.9.5)** — **14,494–14,547**, **14,563**, **14,603**, **12,730**: that no field the importer reads can be coerced, that one malformed record refuses the whole import, that earlier exports still pass, and that no passphrase prompt opens for an envelope the decryptor would refuse.
16. **Security text, code confirmations and the dialogs that carry them (V4.9.6)** — **1,382–1,726**, **5,630–5,899**, **10,687–10,694**, **12,776–12,777**, **12,797–12,820**, **14,567**, **14,611**, **14,945–15,013**: that no translation carries markup the English source does not, that outside data inside a message is passed through and not interpreted, that no message pattern can be driven into unbounded matching, that every replacement, plaintext, legacy and reset step still requires the shown code and changes nothing on a wrong code, Escape or Cancel, and that a dialog removed from the page releases the background.
17. **Browser-context gate and emergency card on lock (V4.9.7)** — **1,728–1,785**, **5,815–5,817**, **8,392–8,405**, **8,507–8,544**, **9,523**, **12,964–13,000**, **13,042**, **13,116**, **13,132**, **13,595**: that no passphrase dialog can open where WebCrypto is unavailable, that the check cannot report a usable context it does not have, that every lock path clears the emergency card unless the user kept it, that the purge cannot leave the card half-cleared, and that unlock cannot write empty values over the stored profile.
18. **Parser binding and lexical helpers (V4.9.8)** — **582**, **2,901–2,903**, **2,923–2,924**, **1,723–1,725**, **3,280–3,294**: that no route hands the pass-through TrustedHTML to anything but the native parser, and that no script-reachable name can replace the random source or the code confirmation.
19. **Effective Rescue Pack creation path** — **15,093–15,111**, with the card at **12,006–12,114**: that `make` (15,100) abandons the pack when the vault is locked during the passphrase prompt or the encoding step, that the code is placed in the field and the QR canvas and offered for copying only, and that cloning the buttons leaves none of the earlier card handlers reachable. This path was outside the High ranges in the V4.9.6 map and is added in this revision.


---

## 16. Corrections in This Revision (2026-12-05)

This revision re-checked the map against the same artifact (SHA-256 unchanged). The HTML file was not modified. The following points did not match the running code and are corrected here.

| Item | Previous text | Correction |
|---|---|---|
| Residual risk, PBKDF2 | “600,0 iterations”, a figure damaged during line renumbering | 600,000 iterations, as in `V455.iterations` |
| Rescue Pack UI wiring (§1 RP row, §2.2, §7.1) | Cited `installRescuePackUIV455` (14,478–14,492). That function has no caller. This error was already present in the V4.9.6 map. | The live path is `RescueBridge`, **15,093–15,111**, now inside the RP High range; new item 19 in §15 |
| VG497 emergency row and §15 item 17 | Asked reviewers to confirm that unlock cannot write empty values over the stored profile, but the code that writes (`Emergency.save`, called from `Emergency.activate`) was outside the ranges | **8,392–8,405** and **8,507–8,544** added to the Highest row and to item 17 |
| Scope figure | 5,647 lines (Highest 3,180) | 5,718 lines (Highest 3,232); the 71 added lines are the two corrections above |
| Function declarations with no caller | Not disclosed | Listed in §10 as a residual note |

These corrections widen the scope slightly; no range was removed.

---

## Appendix A — Exact Security Anchor Index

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

> Every end marker follows the last line of the block it labels, except `DESTR_PERSISTENCE_GUARD`, which marks only the most security-critical sub-block of `Persistence`. The broader module ranges in the main sections are the correct audit scopes. Part numbers refer to `V49_8_Full_Code_index.md`. `VG494_SENSITIVE_GATE` (13,382–13,390) sits inside the `WP6B_SECURE_VAULT` markers, before the vault object; `VG497_EMERGENCY_LOCK_PURGE` (12,969–13,000) sits inside `VG482_LOCK_PURGE`.

---

*Prepared for independent security review of VitalGuard / M-Corp Ethical AI.*
*Artifact licence: Apache-2.0; embedded Project Nayuki QR component: MIT.*
