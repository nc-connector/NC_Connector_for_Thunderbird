# Development Guide — NC Connector for Thunderbird

This document is the **main developer reference** for maintaining or extending **NC Connector for Thunderbird**.

It complements:
- `docs/ADDON_DESCRIPTION.md` (architecture overview)
- `docs/ATN_REVIEW_CHECKLIST_INTERNAL.md` (internal review constraints you must not violate)
- `docs/ATN_REVIEW_NOTES.md` (reviewer-facing release-specific notes)

---

## Table of Contents

- [1. Scope & goals](#1-scope--goals)
- [2. Supported versions](#2-supported-versions)
- [3. Repository layout](#3-repository-layout)
- [4. Running & debugging](#4-running--debugging)
  - [4.1 Install (XPI)](#41-install-xpi)
  - [4.2 Developer tools & consoles](#42-developer-tools--consoles)
  - [4.3 Debug logging](#43-debug-logging)
- [5. Internationalization (i18n)](#5-internationalization-i18n)
  - [5.1 How i18n works in this add-on](#51-how-i18n-works-in-this-add-on)
  - [5.2 Adding a new language](#52-adding-a-new-language)
  - [5.3 Language overrides](#53-language-overrides)
- [6. Options & storage keys](#6-options--storage-keys)
  - [6.1 Where options live](#61-where-options-live)
  - [6.2 Storage schema (key list)](#62-storage-schema-key-list)
  - [6.3 Migration notes](#63-migration-notes)
- [7. Calendar integration (Talk button in event editor)](#7-calendar-integration-talk-button-in-event-editor)
  - [7.1 Why a custom toolbar experiment exists](#71-why-a-custom-toolbar-experiment-exists)
  - [7.1.1 Why the Talk popup is assigned with `setPopup()`](#711-why-the-talk-popup-is-assigned-with-setpopup)
  - [7.2 Editor variants: dialog vs tab](#72-editor-variants-dialog-vs-tab)
  - [7.2.1 Why manual tab/window correlation exists today](#721-why-manual-tabwindow-correlation-exists-today)
  - [7.3 `ncCalToolbar` API surface (editor-targeted)](#73-nccaltoolbar-api-surface-editor-targeted)
  - [7.4 Click snapshot & editor references](#74-click-snapshot--editor-references)
  - [7.5 Room cleanup signals](#75-room-cleanup-signals)
- [8. Talk wizard (end-to-end flow)](#8-talk-wizard-end-to-end-flow)
  - [8.1 Wizard open → snapshot](#81-wizard-open--snapshot)
  - [8.2 Create room](#82-create-room)
  - [8.3 Write-back to the currently edited event](#83-write-back-to-the-currently-edited-event)
  - [8.4 Users vs guests (invitee sync)](#84-users-vs-guests-invitee-sync)
  - [8.5 Room types](#85-room-types)
  - [8.6 Moderator delegation](#86-moderator-delegation)
- [9. Calendar monitoring & server sync](#9-calendar-monitoring--server-sync)
  - [9.1 Official calendar experiment API (as-is)](#91-official-calendar-experiment-api-as-is)
  - [9.2 What we do on create/update/remove](#92-what-we-do-on-createupdateremove)
  - [9.3 Orphan-room prevention](#93-orphan-room-prevention)
- [10. Sharing wizard (compose window)](#10-sharing-wizard-compose-window)
  - [10.1 Flow & responsibilities](#101-flow--responsibilities)
  - [10.2 Inserting share blocks into compose (mode-aware)](#102-inserting-share-blocks-into-compose-mode-aware)
  - [10.3 Share block language override](#103-share-block-language-override)
  - [10.4 FileLink upload engine (Nextcloud 32+)](#104-filelink-upload-engine-nextcloud-32)
  - [10.5 VFS provider, client, and mixed-source materialization](#105-vfs-provider-client-and-mixed-source-materialization)
- [11. Data model](#11-data-model)
  - [11.1 `X-NCTALK-*` iCalendar properties](#111-x-nctalk--icalendar-properties)
  - [11.2 Internal persistence (`storage.local`)](#112-internal-persistence-storagelocal)
- [12. Runtime messaging contracts](#12-runtime-messaging-contracts)
  - [12.1 Background message types](#121-background-message-types)
  - [12.2 Common response shape](#122-common-response-shape)
- [13. Network endpoints used](#13-network-endpoints-used)
- [14. Packaging & release checklist](#14-packaging--release-checklist)
- [15. Troubleshooting](#15-troubleshooting)
- [16. Reviewer constraints (must-read)](#16-reviewer-constraints-must-read)

---

## 1. Scope & goals

Goals for this project:
- Provide **Nextcloud Talk** room creation directly from the **calendar event editor** (dialog + tab).
- Provide **Nextcloud sharing** directly from the **compose window** (sharing wizard).
- Let the Sharing wizard combine local files, the configured Nextcloud, and compatible Thunderbird VFS providers without duplicating Nextcloud credentials or upload policy.
- Maintain **no feature loss** across reviewer-driven changes.
- Keep custom experiments **minimal and easy to review**.
- Keep all user-facing text **localized** via WebExtension i18n (`_locales/**/messages.json`).

Non-goals:
- We do not aim to implement our own calendar backend or duplicate Thunderbird’s calendar logic.
- We do not modify the official calendar experiment (`experiments/calendar/**`) used by the add-on.

---

## 2. Supported versions

Thunderbird:
- Target: **Thunderbird ESR 140 through ESR 153**
  The manifest permits installation on Thunderbird releases through 157:
  - `strict_min_version: "140.0"`
  - `strict_max_version: "157.*"`

Nextcloud:
- Requires Nextcloud 32 or newer with:
  - OCS endpoints enabled
  - Files sharing (DAV + OCS) enabled
  - Nextcloud Talk installed for calendar and Talk features
  - optional `nc_connector` backend app for centralized seat/policy runtime

---

## 3. Repository layout

Top-level:
- `manifest.json` — add-on manifest (MV2) + experiment registrations
- `modules/` — shared logic (background + reusable modules)
- `ui/` — HTML/JS/CSS for options and wizards
- `experiments/`
  - `experiments/calendar/` — official calendar experiment API (kept **as-is**) for persisted item monitoring
  - `experiments/ncCalToolbar/` — minimal custom experiment for stable editor toolbar integration (dialog + tab)
  - `experiments/ncComposePrefs/` — read-only experiment exposing Thunderbird compose big-attachment prefs for conflict locking
- `_locales/` — translations (`messages.json` per locale)
- `docs/` — developer & reviewer documentation

Key files you’ll touch most:
- `modules/bgState.js` — shared runtime state, startup initialization, and `[NCBG]` log helper
- `modules/bgComposeAttachments.js` — compose attachment automation, threshold prompts, and the shared compose/wizard queue session
- `modules/bgShareCleanupStore.js` — versioned, secret-free persistence and bounded retry for wizard/compose cleanup ownership
- `modules/bgComposeShareCleanup.js` — compose-tab and wizard-window remote cleanup lifecycle
- `modules/bgComposeShareInsert.js` — mode-aware share-block insertion (HTML vs plain-text compose)
- `modules/bgComposeFinalize.js` — background-owned atomic finalize transaction and rollback
- `modules/bgComposePasswordRecipients.js` — recipient parsing, envelope comparison, and sender identity resolution for password follow-up mail
- `modules/bgComposePasswordMail.js` — follow-up compose construction, readiness checks, manual fallback, and notifications
- `modules/bgComposePasswordDelivery.js` — Secrets expansion, recipient splitting, delivery flow, and recovery
- `modules/bgComposePasswordDispatch.js` — pending password-dispatch queue and its state transitions
- `modules/bgFileLinkUpload.js` — background-owned FileLink upload sessions, cancellation, and cleanup handoff
- `modules/fileLinkUploadPolicy.js` — upload-mode thresholds, batching, concurrency, and retry limits
- `modules/nextcloudDav.js` — shared DAV request, retry, path, XML, quota, and server-side copy helpers
- `modules/fileLinkUploadProgress.js` — aggregate and per-item progress throttling
- `modules/fileLinkBulkUpload.js` — Nextcloud DAV bulk multipart construction, MD5 calculation, and response handling
- `modules/fileLinkTransfer.js` — shared Direct/Chunked transfer and staged-file MOVE recovery
- `modules/fileLinkRootReservation.js` — create-only share-root reservation and collision recovery
- `modules/fileLinkUpload.js` — upload-plan, progress, directory, and mixed-source orchestration
- `modules/fileLinkShare.js` — public-share creation and ambiguous-response recovery
- `modules/fileLinkSources.js` — mixed-source normalization and materialization into the reserved share root
- `modules/nextcloudVfsStorage.js` — full read/write VFS storage adapter over the configured Nextcloud account
- `modules/vfsProviderRuntime.js` — provider grants, account binding, and Toolkit request bridge
- `modules/vfsClientRuntime.js` — self/external provider discovery, picker sessions, and sequential reads
- `modules/fileQueuePathConflicts.js` — linear-time exact/prefix conflict detection for upload queues
- `ui/sharingQueueEntries.js` — queue entry descriptors, display/target paths, collision inputs, grouped renames, and retry-state reset
- `modules/passwordPolicyRuntime.js` — background password-policy fetch/generate helper for wizard requests
- `modules/bgCompose.js` — compose/window/tab listener wiring
- `modules/bgSignature.js` — central backend email-signature policy orchestration for compose windows
- `ui/signatureCompose.js` — compose-script DOM bridge for managed signature cleanup/insertion
- `modules/bgCalendarLifecycle.js` — calendar wizard context and editor-close cleanup lifecycle helpers
- `modules/bgCalendarState.js` — serialized, storage-first room metadata and event-token mapping
- `modules/bgCalendarDeparture.js` — persistent post-delegation departure retry state
- `modules/bgCalendar.js` — `ncCalToolbar` integration, room metadata mapping, and persisted calendar monitoring sync
- `modules/bgRouter.js` — `runtime.onMessage` dispatcher for Talk/Sharing/Options/UI bridge contracts
- `modules/policyState.js` — shared helpers for normalized backend policy status objects
- `modules/policyRuntime.js` — centralized backend seat/policy status fetch + normalization (`/apps/ncc_backend_4mc/api/v1/status`)
- `modules/hostPermissions.js` — single host-permission gate used by core/talk/sharing runtime modules
- `modules/managedSetup.js` — reads managed URL, defaults-source, and sign-in settings from Thunderbird Enterprise Policy (`storage.managed`)
- `modules/shareTemplateContract.js` — shared share-template marker rules used by render + insert modules
- `modules/nccore.js` — Nextcloud auth/login-flow helpers and shared DAV account data
- `modules/talkAddressbook.js` — system-addressbook CardDAV fetch/cache/search/status helpers
- `modules/talkcore.js` — Nextcloud Talk API helpers (OCS, room lifecycle, capabilities)
- `modules/shareBlockRenderer.js` — localized HTML/plain-text share-block rendering, templates, badges, and header asset presentation
- `modules/ncSharing.js` — Nextcloud path, DAV/OCS, and FileLink service used by the sharing wizard; its public render methods delegate to `shareBlockRenderer.js`
- `modules/icalContract.js` — shared iCal/vCard parser rules (powered by vendored `vendor/ical.js`)
- `experiments/ncComposePrefs/parent.js` — read-only compose preference bridge (`mail.compose.big_attachments.*`)
- `ui/talkDialog.html` + `ui/talkDialog.js` — Talk wizard UI
- `ui/nextcloudSharingWizard.html` + `ui/nextcloudSharingWizard.js` — Sharing wizard UI
- `ui/optionsVfs.js` — VFS provider/client settings, grants, and external connection setup
- `ui/vfsProviderSetup.html` + `ui/vfsProviderSetup.js` — explicit full read/write grant confirmation
- `vendor/vfs-toolkit/**` — pinned Thunderbird VFS Toolkit API 1.3 runtime and local assets
- `ui/debugForwarder.js` — shared runtime debug forwarding/helper layer for Talk, Sharing, and attachment prompt UIs
- `ui/addressbookUi.js` — shared system-addressbook tooltip lock helper used by Talk wizard + options
- `ui/passwordPolicyClient.js` — shared password-policy fetch/generate helper for both wizards
- `ui/wizardPolicyUi.js` — shared policy warning, lock, default, and password-policy UI helpers for Talk/Sharing/resources/options
- `options.html` + `options.js` — settings UI

Compose lifecycle state stays with its focused owner module. Attachment prompts
belong to `bgComposeAttachments.js`, password dispatch queues belong to
`bgComposePasswordDispatch.js`, and wizard/compose cleanup belongs to
`bgComposeShareCleanup.js`. Listener and finalization modules use named query and
transition functions instead of reading or changing those maps directly.

The current MV2 background exposes these functions through ordered scripts and a
shared global scope. A later MV3 migration must replace that loading mechanism
with explicit module imports while retaining the same state ownership. This
refactor does not change the manifest version or background lifetime.

---

## 4. Running & debugging

### 4.1 Install (XPI)

Typical workflow (also used for manual testing):
1. Create an `.xpi` (it is just a ZIP with the add-on files at the root).
2. In Thunderbird: Add-ons Manager → Gear icon → **Install Add-on From File…**
3. Restart Thunderbird if required.

Important for packaging:
- `manifest.json` must be at the **root** of the XPI (not inside a nested folder).
- Avoid including previous `.xpi` files inside the new XPI.

### 4.2 Developer tools & consoles

To debug, you’ll typically use:
- The Thunderbird **Developer Console / Error Console** (for `[NCBG]`, `[NCUI][Talk]`, `[NCUI][Sharing]`, `[NCUI][Options]`, `[NCUI][ConnectionRequired]`, `[NCUI][OpenUrlFallback]`, and `[ncCalToolbar]` logs).
- The add-on debug view (background + extension pages).

What to look for:
- `[NCBG]` — background logic (calendar monitoring, Talk operations, cleanup)
- `[NCUI][Talk]` — Talk wizard UI flow
- `[NCUI][Sharing]` — Sharing wizard UI flow
- `[NCUI][Options]` — settings/options page flow
- `[NCUI][ConnectionRequired]` — missing-account setup notice
- `[NCUI][OpenUrlFallback]` — browser-open fallback dialog
- `[ncCalToolbar]` — custom editor integration logs (button/context/read-write lifecycle)
- The bundled `experiments/calendar/**` package remains upstream/as-is; any console output coming from it is outside the add-on debug-channel rules above.

### 4.3 Debug logging

Debug output is controlled by the option:
- `debugEnabled` in `browser.storage.local`

With the Debug tab active, the options Save button writes only `debugEnabled`.
It does not require credentials, host permission, a managed-policy read, or
backend/Seat access, and does not save drafts from other tabs or make requests.
Saving from another tab and the verified managed LoginFlow save retain the
normal credential-save path.

Implementation:
- Background uses `L(...)` in `modules/bgState.js` and logs as `[NCBG] …` when enabled.
- `ui/debugForwarder.js` mirrors `debugEnabled` live into the Talk dialog, Sharing wizard, and attachment prompt UIs.
- Those UIs use the shared forwarder/logger helpers instead of maintaining separate local debug-console variants:
  - `installDebugEnabledMirror()` keeps the page-local flag in sync with `browser.storage.local`
  - `createUiDebugLogger()` forwards structured UI debug lines through `debug:log`
- Shared helper modules resolve their visible error/debug prefixes through `modules/logContext.js`, so active extension pages stay inside the `[NCUI][…]` family and background stays on `[NCBG]`.
- Error logging follows one rule: use `NCLogContext.safeConsoleError(...)` for shared helpers and UI pages. Keep a local `log...Error()` wrapper only when it adds runtime-prefix logic, callback shape, or logger-adapter behavior.
- Direct `console.error(...)` stays limited to logging internals, early bootstrap, and background event handlers that already own their `[NCBG]` prefix.
- Attachment automation adds debug traces for:
  - threshold evaluation and prompt decisions in `[NCBG]`
  - attachment-mode wizard/prompt flow in `[NCUI][Sharing]`
- `modules/htmlSanitizer.js` adds compact debug summaries for backend Talk/share/email-signature HTML sanitization when `debugEnabled` is on:
  - input/sanitized/normalized lengths
  - input/output element + attribute counts
  - removed tag/attribute deltas
  - anchor `rel` adjustments added during post-sanitize normalization
  - summaries stay on the existing channels instead of introducing a separate log path:
    - UI sanitization appears through `[NCUI][Talk]` / `[NCUI][Sharing]`
    - background sanitization appears through `[NCBG]`
  - email signatures deliberately reuse the existing Share/Talk sanitizer rules; no separate HTML allowlist is introduced
- `ui/debugForwarder.js` also centralizes debug-flag/runtime behavior for all add-on popup UIs:
  - live `debugEnabled` updates while the popup stays open
  - one shared forwarding path for Talk/Sharing/attachment prompt UI logs
  - no extra `[NCBG] msg debug:log` meta noise for forwarded UI debug lines
- `ui/debugForwarder.js` exposes explicit teardown hooks for the popup UIs:
  - `markRuntimeContextUnloading()` stops new forwarded logs before close
  - `flushPendingDebugLogs()` gives already-started `debug:log` sends a short chance to settle before `window.close()`

Keep in mind:
- Debug logs can contain URLs, tokens, and metadata. Treat logs as sensitive.

---

## 5. Internationalization (i18n)

### 5.1 How i18n works in this add-on

Translations live in:
- `_locales/<locale>/messages.json`

UI translation in HTML:
- HTML uses `data-i18n="some_key"`
- `ui/domI18n.js` applies translations on page load.

JS translation:
- `modules/i18n.js` exposes a translate function used by UI and background.

Rule of thumb:
- Do not hardcode user-visible strings. Add a new i18n key instead.

### 5.2 Adding a new language

Checklist:
1. Add folder `_locales/<new_locale>/messages.json` (copy from `en` and translate the `message` fields).
2. Ensure **all keys exist** (missing keys show up as “Unknown localization message …”).
3. Add the locale to `Translations.md`.
4. Update `modules/i18nOverride.js`:
   - Add the locale to `SUPPORTED_LOCALES`
   - Add mapping to `SUPPORTED_BY_LOWER` if needed (for region/script normalization)
5. Verify JSON validity (no trailing commas).

<a id="53-language-overrides-advanced-settings"></a>

### 5.3 Language overrides

The options UI provides **language override selects** for generated text blocks:
- Sharing HTML block language (`shareBlockLang`) on the **Sharing** tab
- Talk event description language (`eventDescriptionLang`) on the **Talk Link** tab

Implementation pieces:
- `options.html` + `options.js` populate selects from `NCI18nOverride.supportedLocales`.
- `modules/i18nOverride.js` loads `_locales/<locale>/messages.json` and provides:
  - `NCI18nOverride.tInLang(lang, key, substitutions)`

Design intent:
- The add-on UI follows the Thunderbird UI language (normal WebExtension i18n).
- Generated blocks inserted into mails/events can be forced to a specific language (useful in multi-language environments).
- Backend policy may additionally return `event_description_type = html | plain_text`; when `html` is active, Thunderbird writes the Talk block into the rich event-description editor as HTML and relies on the editor snapshot/iCal serialization to persist the matching plain-text representation.

---

## 6. Options & storage keys

### 6.1 Where options live

Options UI:
- `options.html`
- `options.js`

Storage backend:
- `browser.storage.local`
- `browser.storage.managed` for read-only administrator-provided setup values

The manual compose Sharing action and the calendar Talk action check the same
effective account returned by `NCCore.getOpts()` before preparing a wizard.
Missing credentials in any managed installation open the General options tab
through `openAuthenticationRequiredOptions()` in `bgRouter.js`. Its
`authenticationRequired=1` query parameter enables the inline first-sign-in
notice. `openInNormalThunderbirdTab()` targets a normal Thunderbird window,
not the compose or calendar dialog. Unmanaged actions retain
`ui/connectionRequired.html` with explicit Settings navigation through
`connection:openOptions`.

Configured manual actions use `NCPolicyState.getActionAccessState()` before
opening functional UI. Share reads it through `NCPolicyRuntime.getActionAccess()`;
the calendar menu receives the same result for Talk and seat-required resources.
A refusal opens the existing `connectionRequired.html` notice in readable red,
with the localized reason and OK. Its query text is display-only and never
resumes an action. Authentication refusal alone offers explicit sign-in.
Unmanaged Share/Talk retain local use without an additional backend request.
Automatic attachment flows retain their noninteractive guards. Entry checks do
not replace the checks before upload, Talk mutations, or resource list/apply.

`NCManagedSetup` tracks `AuthMode` presence and validity separately. Strings are
trimmed and compared case-insensitively against `LoginFlow` and `Manual`. Any
present value locks both authentication choices and activates managed-installation
checks. Invalid input resolves to locked `loginFlow`, uses
`managed_auth_mode_invalid`, and grants neither automatic login nor automatic
save. Valid locks reuse `policy_admin_controlled_tooltip`. `NCCore.getOpts()`
exposes the effective mode while the stored `authMode` remains the raw local
choice. Options do not persist a managed overlay as a local preference; removing
the override restores the saved choice, with `manual` as the existing default.

The existing options LoginFlow button requests optional host permission from its
click handler and uses the existing `NCCore` Login Flow messages. Loading options
never starts LoginFlow. For first sign-in with a valid managed
`AuthMode=LoginFlow`, successful connection verification calls the existing
options save path automatically. Manual sign-in retains its Test/Save controls.
Normal credential saves require an explicit successful connection test before
writing local settings or flushing VFS edits. Authentication failures use the
same localized message as the Test button. Rejected or unreadable test results
leave the saved account, local preferences, and form draft unchanged; they do
not complete managed setup. Backend or Seat availability is evaluated separately
and does not prevent storing an otherwise verified connection.
After the credential storage write, `connection:commitVerified` accepts only the
same saved account with a recent successful credential-test proof. It clears the
persistent authentication pause and notifies owner-bound cleanup listeners.
Testing draft credentials alone never unlocks the saved account.
The options page stays open and shows `options_setup_saved` after saving;
the user starts Sharing or Talk again from the desired message or appointment.
No original action ID, continuation record, or resume handler is retained.
Backend and Seat checks run when the user starts the action again.
This adds no Experiment API or manifest permission. The current ordered MV2
scripts and background reload for Toolkit discovery remain dependencies for a
later MV3 migration.

The General tab explains directly below the Nextcloud URL that credentials stay
in the Thunderbird profile and are sent only to the configured server. The VFS
tab reuses `vfs:findProviderAddons` for its **Find VFS providers** action, so the
same backend, valid active Seat, and effective Share-policy gate applies in options and
in the Sharing wizard.

Backend policy precedence for every add-on-editable default:
1. Inactive/unavailable policy domain: use the stored local value or the add-on fallback.
2. Active policy with `policy_editable=true`: with source `local`, prefer an explicit local value; with source `backend`, prefer the backend value. A missing backend value falls back to the local or built-in value.
3. Active policy with `policy_editable=false`: use the backend value and lock the corresponding control.

The same resolution must be used by options, wizards, and background consumers. Template and derived output fields remain backend-controlled.

`NCPolicyState.getDefaultsSourceState()` resolves source selection only after a successful backend response confirms valid access and an active assigned Seat. An explicit backend `defaults_source=local|backend` overrides managed storage; a saved user choice overrides it only when `defaults_source_editable` is the JSON boolean `true`. Missing, `inherit`, or invalid metadata leaves managed `DefaultsSource` in charge, followed by a saved local choice and finally `local`. A present invalid managed value locks selection to `local` and reports a configuration warning unless an explicit backend source overrides it. No confirmed entitlement means effective `local` with selection unavailable.

`policyRuntime` keeps raw backend metadata separate from the local `defaultsSource` preference and `managedSetup`. Options retain a raw local draft and save only explicit edits, never policy overlays. Backend-source tabs remain focusable for their explanatory tooltip but cannot be activated. Per-action wizard fields still use individual policy editability. VFS switches follow source selection separately from management permissions; source saves refresh the short-lived VFS policy cache. Pending VFS edits are saved before switching away from local defaults, or after switching to local defaults.

Backend 1.4.2 supplies share expiry defaults from 1 through 3650 days. At the
status-response boundary, `policyRuntime` converts an explicit legacy
`share_expire_days=0` to 1. Options, wizard defaults, and background upload
validation consume that same normalized value. Missing values remain missing;
the local seven-day fallback is unchanged. An active locked expiry remains
mandatory, while an editable policy preserves the user's local choice.

### 6.2 Storage schema (key list)

Managed setup:
- `NextcloudUrl` — optional administrator-provided Nextcloud base URL via Enterprise Policy
- `NextcloudUrlLocked` — locks the URL field and forces the managed URL
- `DefaultsSource` — `local|backend`; present values lock selection unless explicit backend metadata overrides them
- `AuthMode` — `LoginFlow|Manual`; present values lock authentication selection independently of backend defaults
- aliases: `nextcloudUrl`, `nextcloudUrlLocked`, `baseUrl`, `baseUrlLocked`

Core:
- `baseUrl` — Nextcloud base URL
- `user` — Nextcloud username
- `appPass` — app password (or generated via Login Flow)
- `authMode` — raw local `manual|loginFlow` choice; managed values apply only at runtime
- `debugEnabled` — enable verbose logging
- `defaultsSource` — explicit local `local|backend` selection; absence is preserved, with no install-time migration
- `ncConnectionStateV1` — rejected-connection base URL plus authentication-pause flag and server-origin rate-limit deadline; contains no username, password, authorization header, or credential fingerprint

Talk defaults:
- `talkDefaultTitle`
- `talkDefaultLobby`
- `talkDefaultListable`
- `talkDefaultRoomType` (`"event"` or `"normal"`)
- `talkPasswordDefaultEnabled` — enable password protection and fill an initial generated password for a new Talk room
- `talkDeleteRoomOnEventDelete`
- `talkAddUsersDefaultEnabled`
- `talkAddGuestsDefaultEnabled`
- `talkAddParticipantsDefaultEnabled` (legacy; kept for backward compatibility as `addUsers || addGuests`)

Sharing defaults (managed by `modules/sharingStorage.js`):
- `sharingBasePath` (base path)
- `sharingDefaultShareName`
- `sharingDefaultPermCreate`
- `sharingDefaultPermWrite`
- `sharingDefaultPermDelete`
- `sharingDefaultPassword`
- `sharingDefaultPasswordSeparate`
- `sharingDefaultPasswordDeliveryMode` (`"plain"` or `"secrets"`)
- `sharingDefaultExpireDays`
- `sharingAttachmentsLinkTarget` (`"zip_download"` or `"share_page"`; an invalid local value counts as unset, so a usable editable backend default may seed it; a locked missing or invalid backend value forces `"zip_download"` instead of a stored local value)
- `sharingAttachmentsAlwaysConnector`
- `sharingAttachmentsOfferAboveEnabled`
- `sharingAttachmentsOfferAboveMb`

VFS:
- `ncVfsProviderStateV1` (`storage.local`) — provider enable flag, canonical account binding, and opaque self-storage ID
- `vfs-toolkit-connections` (`storage.local`) — Toolkit provider grants keyed by consumer add-on ID and opaque storage ID
- `ncVfsExternalProvidersEnabled` (`storage.local`) — explicit external-provider discovery switch
- `ncVfsClientProvidersV1` (`storage.session`) — providers and connections discovered for the current Thunderbird session

These records contain no Nextcloud password, authorization header, file content, or rendered message data. The configured `baseUrl`, `user`, and `appPass` remain the only Nextcloud credential source.

Generated-text language overrides:
- `shareBlockLang` (`"default"` or a supported locale folder name like `de`, `pt_BR`, `zh_TW`, …)
- `eventDescriptionLang` (`"default"` or supported locale)

### 6.3 Migration notes

Talk “participants” split (as of 2.2.7):
- Previously: one toggle `X-NCTALK-ADD-PARTICIPANTS`
- Now: two toggles
  - `X-NCTALK-ADD-USERS`
  - `X-NCTALK-ADD-GUESTS`

Backward compatibility:
- If both new properties are missing, we interpret legacy `ADD-PARTICIPANTS` as “users + guests”.
- When writing, we still write legacy `ADD-PARTICIPANTS` as `ADD-USERS || ADD-GUESTS`.

The attachment-link target has no install/update migration. Profiles without a valid local value first use normal backend-default resolution. Without a usable editable backend value, the `zip_download` fallback keeps the previous ZIP-download behavior. A locked missing or invalid backend value also forces `zip_download`, regardless of a stored local value.

---

## 7. Calendar integration (Talk button in event editor)

### 7.1 Why a custom toolbar experiment exists

Reviewer goal:
- Prefer the official calendar experiment API (`experiments/calendar/**`) and avoid custom injection.

Reality in Thunderbird ESR 140:
- We need stable editor-targeted rules for **dialog + tab** editors, including **new/unsaved** items.
- We must not modify `experiments/calendar/**` (reviewer rule), so editor UI integration cannot be solved there.

Current implementation:
- `experiments/ncCalToolbar/**` provides only editor integration:
  - stable click/context bridge for the official `calendar_item_action` button in both editor variants
  - stable editor identity (`editorId`)
  - editor-targeted snapshot/write-back (`getCurrent` / `updateCurrent`)
  - tracked close lifecycle (`onTrackedEditorClosed`)
- `experiments/calendar/**` remains untouched and is used only for persisted item monitoring.
- Business logic remains in background runtime modules (`modules/bgState.js`, `modules/bgComposeAttachments.js`, `modules/bgComposeShareCleanup.js`, `modules/bgComposeShareInsert.js`, `modules/bgComposePasswordRecipients.js`, `modules/bgComposePasswordMail.js`, `modules/bgComposePasswordDelivery.js`, `modules/bgComposePasswordDispatch.js`, `modules/passwordPolicyRuntime.js`, `modules/bgCompose.js`, `modules/bgCalendarLifecycle.js`, `modules/bgCalendar.js`, `modules/bgRouter.js`, `modules/talkAddressbook.js`, `modules/talkcore.js`).

### 7.1.1 Why the calendar popup is assigned with `setPopup()`

The **NC Connector** action menu uses the native `calendar_item_action` popup so Thunderbird owns the foreground popup behavior in event editors. Its two actions open the existing Talk wizard or the room/resource picker within that popup.

The popup is assigned at runtime with `browser.calendarItemAction.setPopup({ popup: "ui/calendarAction.html" })` instead of `calendar_item_action.default_popup` in `manifest.json`.

Reason:
- The bundled upstream calendar experiment processes manifest popup paths itself.
- In packaged Thunderbird builds, the manifest value can already be expanded to a `moz-extension://...` URL before that code runs.
- Resolving that value again can produce a broken nested URL like `moz-extension://.../moz-extension://.../ui/talkDialog.html`.

If upstream fixes the popup path handling so already expanded URLs are not resolved again, move the action popup back to `calendar_item_action.default_popup` in `manifest.json` and remove the runtime `setPopup()` setup.

The editor context is prepared by `ncCalToolbar.onClicked` and claimed through `calendar:claimPopupContext`. Navigation passes its ID to the selected wizard. The Talk wizard still accepts `talk:claimPopupContext` for its existing entry path. Talk address-book loading happens in Talk, not when opening the shared menu.

Equal refusal reasons for both actions open one notice instead of duplicated
disabled cards. Mixed access keeps both entries invocable: permitted actions
open their wizard, refused actions explain the block. Unusable resource editor
contexts remain disabled. The notice retains a 420px intrinsic native-panel
width; no window resize or editor mutation is involved.

The action menu and resource picker use intrinsic CSS widths (420px / 780px).
Do not cap their bodies with `max-width:100vw`: the native `ViewPopup` measures
preferred content size from an initially narrow viewport, so a viewport-relative
cap can collapse the popup to a thin strip. Thunderbird applies its own 800px by
600px popup limits. Do not use the standalone-window `popupSizing.js` helper here;
its window resizing calls can target the parent editor instead of the panel.
The UI regression check guards this sizing rule in addition to interactions.

Share, Talk, the calendar action menu, and the resource picker use the same
48px `.nc-brand-header` from `ui/tbTheme.css`. Keep header and logo geometry there,
not in page-specific styles. The resource details determine the two-column row
height; size containment keeps a long catalog independently scrollable. Details
have no height cap or nested scrollbar. Unusually long metadata or enlarged text
can scroll the main content within the native panel limit, with actions outside it.

### 7.1.2 Room and resource picker (`ifb-pro`)

`modules/calendarResourceDirectory.js` performs fresh, authenticated Depth-1
PROPFINDs against `principals/calendar-rooms/` and `principals/calendar-resources/`,
matching Calendar 6.6.2's `fetchRoomAndResourcePrincipals()` and cdav-library 2.7.0's
`findPrincipalsInCollection()` with `enableCalDAVResourceBooking: true`. The requested
principal properties match that upstream list; there is no email search predicate or
second discovery path. Nextcloud and its resource provider decide which principals
the account can see. Collection-root responses are excluded after URL validation.
Vehicles retain the ROOM/RESOURCE classification returned by their collection.
Parsing accepts successful DAV propstats, validates collection-local principal hrefs,
and bounds response size. Failed optional propstats are ignored, and the last
successfully parsed response for a principal path replaces earlier responses.
Malformed or untrusted individual principals are skipped with a data-free debug
reason; malformed root XML, transport, and authentication failures still reject the
read. A missing or unusable Sabre `email-address` does not hide a trusted principal.
It uses the existing connection, host-permission,
version, timeout, and authentication-pause mechanisms. There is no new credential store.

Protocol references: [Calendar 6.6.2 principal store](https://github.com/nextcloud/calendar/blob/v6.6.2/src/store/principals.js),
[cdav-library 2.7.0 collection lookup](https://github.com/nextcloud/cdav-library/blob/v2.7.0/src/index.js),
and [principal properties](https://github.com/nextcloud/cdav-library/blob/v2.7.0/src/models/principal.js).

`modules/bgCalendarResources.js` owns access and selection. Both list and apply use
the existing managed-access and valid active Seat checks, without a license-mode
filter. The catalog and opaque selection token are short-lived UI state, bound to
the editor and account revision in a WeakMap. A background restart invalidates
the picker; no remote mutation needs recovery. The runtime router accepts these
messages only from the extension's action and resource pages.

The catalog uses principal paths for UI row/detail identity and carries a
`selectable` flag. Missing/invalid addresses and all aliases of a duplicate email
remain visible with Unknown availability, but cannot be selected or queried. The
existing session map contains only usable, unique scheduling addresses; forged
apply/day requests cannot select the other rows or remove their existing attendees.
There is no synthesized address or fallback to `calendar-user-address-set` for
resource recipients. Scheduling-originator discovery still uses that address set.

The list response carries the already-checked policy status to the picker.
`wizardPolicyUi` renders its warning with the same texts and banner styles as
Share and Talk. Grace and license-sync warnings do not disable permitted actions;
list/apply checks still decide access. Reloads and failures hide the previous
warning. The banner flows above search without adding a scrollbar to the details.

The picker allows one catalog room plus multiple resources. It displays all
supplied room/building metadata and copies a selected room's location. The
background parses ATTENDEE properties with vendored ICAL, preserves unrelated
participants and response parameters, and adds `CUTYPE=ROOM` or `RESOURCE`.
The bridge compares the original attendees, location, and calendar before writing
the live draft and rolls back all requested fields together on failure. Native
attendee UI rendering provides resource icons. Read-only calendars, tasks, and
received invitations cannot be edited through this picker.

The picker does not save/send, book remotely, change invitation notification
preferences, or read booking organizers. Thunderbird's native calendar provider
still owns scheduling and the editor's Free/Busy integration.

The picker reads availability directly through CalDAV scheduling. The existing
editor bridge supplies a read-only `availabilityInterval` in UTC milliseconds
with the event time zone; all-day end dates are exclusive. The background validates
the picker token, account, editor, and Seat before and after availability requests.
Before validating that zone with `Intl`, the picker reuses Talk's
`NCIcalContract.resolveRuntimeTimeZone()` Windows-to-IANA mapping. Native UTC
start/end values stay unchanged. The normalized zone is shared by interval
display, polling, and day queries (including DST boundaries). Unsupported custom
zones remain unknown; there is no machine-zone fallback or editor write.
`calendarResourceAvailability.js` discovers the configured account's scheduling
outbox and sends batched `VFREEBUSY` requests, with at most two requests in flight.
Only successful, complete responses become free/busy; missing or invalid responses
stay unknown. A malformed or duplicate scheduling-recipient envelope makes only
its identifiable affected addresses unknown; healthy recipients in the same batch
retain their results. Unidentified/foreign envelopes are ignored without expanding
the requested recipient set. Same-origin DAV URLs, bounded XML, explicit authentication, and the
existing timeout/connection gates apply. No event title or organizer is retained.
Successful anonymous intervals are cached for two minutes within the picker session.

Search, building, floor, minimum capacity, all-selected equipment, and available-only
filters intersect without clearing selection. Reset clears those filters only.
Search shares the grouping row, between the grouping selector and expand-all
button, instead of occupying a full-width row above the filters.
Grouping uses DAV metadata and never changes ROOM/RESOURCE types. Building grouping
nests floors; other modes retain the room/resource sections. The grouping choice and
expand-all state are saved in `storage.local` as `calendarResourceGrouping` and
`calendarResourceGroupsExpanded`; individual group toggles are session-local.
The calendar button and keyboard-accessible context menu open a single-resource
day view inside the same native popup, not another window. Day queries use the
event time zone. Its date button opens an in-document month grid anchored below
the button; no native `input[type=date]` panel can fall behind the parent popup.
Month browsing does not request availability until a date is selected. Arrow keys,
Home/End and Page Up/Down navigate dates; Escape closes the month grid first and
returns focus to the button. Focus changes within the calendar use `relatedTarget`;
the transient `body` focus during a pointer click must not dismiss the selected day.
The same day-query path handles date selection and
day navigation, including 23/25-hour days. Results display only anonymous occupied
periods and the current appointment outline. Independent interval/day cancellation
lanes and UI revisions reject outdated results. Closing or expiring the picker
disposes requests and cache; no persistent workflow needs recovery.

Runtime, directory, availability, editor, and UI regressions run through
`npm run test:review`; live CalDAV scheduling and native-popup behavior on the
supported Thunderbird versions still require verification before release.

Resource-picker API and dependency review:

| Interface | Parameters / result used | Permission |
| --- | --- | --- |
| `messengerUtilities.parseMailboxString` | One string; Promise of mailbox objects, read `email` / `name` | None; no mailing-list expansion |
| `runtime.sendMessage` / `onMessage` | Serializable message and response; validate `sender.id` and page URL | None |
| `runtime.getURL` / `runtime.id` | Local page URL and own extension ID | None |
| `storage.onChanged` | Changes object and area name; invalidate account-bound selections | Existing `storage` |
| `storage.local.get` / `set` | Two picker layout preferences; Promise-based reads/writes | Existing `storage` |
| `i18n.getMessage` | Locale key and substitutions; string | None |
| `calendarItemAction.setPopup` | `{popup}` through the bundled upstream schema | Existing experiment |
| `ncCalToolbar.getCurrent` / `updateCurrent` | Editor-ID snapshot and stale-checked draft update; local schema | Existing editor bridge |
| ICAL 2.2.1, `vendor/ical.js` | Existing UMD `ICAL` global through ordered background scripts; component parser and property writer | No new dependency |

Standard API references: [runtime](https://webextension-api.thunderbird.net/en/mv3/runtime.html),
[storage](https://webextension-api.thunderbird.net/en/mv3/storage.html),
[i18n](https://webextension-api.thunderbird.net/en/mv3/i18n.html), and
[mailbox parsing](https://webextension-api.thunderbird.net/en/mv3/messengerUtilities.html).
The native attendee integration was checked against installed ESR 153.4 source
(`attendees`, `organizer`, `getCurrentCalendar`, `updateAttendeeInterface`,
`CalAttendee`, calendar ACL and invitation checks). Live compatibility checks on
the supported ESR versions remain part of the release checklist.

### 7.2 Editor variants: dialog vs tab

Event editors can open as:
- Dialog: `chrome://calendar/content/calendar-event-dialog.xhtml`
- Tab: inside `chrome://messenger/content/messenger.xhtml` with a `calendarEvent` tab + iframe

We must support both, without duplicating logic or increasing experiment scope.

### 7.2.1 Why manual tab/window correlation exists today

Current constraint:
- Thunderbird ESR 140 does not yet provide a stable upstream API surface to resolve the active event-editor iframe context purely via API IDs in all dialog/tab permutations we need.

Current implementation in `ncCalToolbar`:
- We correlate the editor iframe to its `tabInfo` in a scoped way to produce a stable opaque `editorId`.
- This is intentionally limited to calendar editor surfaces only (`ExtensionSupport.registerWindowListener` with editor chrome URLs), not generic window scanning.
- Reviewer/ATN implementation detail:
  - `ExtensionSupport` is consumed as a global experiment symbol (no `ChromeUtils.importESModule(...)` re-import in `parent.js`).
  - This matches `docs/ATN_REVIEW_CHECKLIST_INTERNAL.md` ("globals must be used directly in Experiment scripts").
  - Startup listener registration includes a deferred retry when `ExtensionSupport` is temporarily unavailable in the first startup tick, preventing intermittent bootstrap failures.
- Historical context:
  - Add-on 2.2.7 already contained manual editor mapping (`windowId`/`dialogOuterId`).
  - In 2.2.7 tab mode, `windowId` identified the 3-pane host window only; follow-up
    editor operations could resolve via selected `currentTabInfo`, which can drift
    after tab switches or with multiple open editor tabs.
  - In 3.0.0 this is based on an opaque `editorId` bridge so targeting stays stable and API-oriented.

Upstream direction:
- We track this as a temporary bridge until upstream APIs expose the same stable rules.
- Reference: PR #65 (stable editor context rules proposal): https://github.com/thunderbird/webext-experiments/pull/65

### 7.3 `ncCalToolbar` API surface (editor-targeted)

Entry / UI:
- `browser.ncCalToolbar.onClicked(snapshot)` with `snapshot.editorId` (bridge bound to the official `calendarItemAction` button)

Snapshot:
- `browser.ncCalToolbar.getCurrent({ editorId, returnFormat: "ical" })`

Write-back:
- `browser.ncCalToolbar.updateCurrent({ editorId, fields, properties, attendees, returnFormat: "ical" })`
- Resource snapshots expose serialized live `attendees` and `canEditAttendees`.
- Attendee updates carry `before`/`after` arrays plus `beforeLocation` and
  `beforeCalendarId` for stale-selection detection.

Lifecycle:
- `browser.ncCalToolbar.onTrackedEditorClosed` with action payload (`discarded`, `superseded`)
- Successful persistence is reported separately by `browser.calendar.items.onCreated/onUpdated`.

### 7.4 Click snapshot & editor references

On click, background receives:
- `browser.ncCalToolbar.onClicked(snapshot)` as entrypoint (forwarded from `calendar_item_action`)
- snapshot payload includes:
- an iCal snapshot of the **currently edited** item (`format: "ical"`, `item: "BEGIN:VCALENDAR..."`)
- `calendarId` and `id` (note: `id` can be empty for new/unsaved items)
- an `editorId` (opaque identifier for one specific open editor)
  - rule: add-ons must treat `editorId` as opaque and must not parse it
  - lifetime: valid only while that editor remains open in the current Thunderbird session

For fresh reads before write-back, background can call:
- `browser.ncCalToolbar.getCurrent({ editorId, returnFormat: "ical" })`

Why we rely on the iCal snapshot:
- New/unsaved items may not have a stable `itemId` yet.
- The snapshot allows the wizard to work **before the event is saved**.

### 7.5 Room cleanup signals

Problem:
- A user can create a Talk room, then close the editor without saving → we must prevent orphan rooms.

Solution:
- Background stores cleanup tracking via `talk:registerCleanup` using `editorId`.
- `browser.ncCalToolbar.onTrackedEditorClosed` (tracked editors only, after `getCurrent`/`updateCurrent`) emits:
  - `action: "discarded"` (closed/canceled) / `"superseded"`
  - `reason`: `dialogcancel`, `dialogextra2`, `unload`, `re-bound`
  - ordering relative to other calendar item events is intentionally not guaranteed
- Save-button signals are not treated as persistence proof because Thunderbird can reject the save during later validation.

Background behavior:
- If discarded: schedule deletion of the room after a short grace period.
- A real `calendar.items.onCreated/onUpdated` event containing the matching `X-NCTALK-TOKEN` cancels the cleanup entry and keeps the room.
- A rejected save does not clear cleanup tracking; canceling or closing that editor still deletes its pending room.

---

## 8. Talk wizard (end-to-end flow)

### 8.1 Wizard open → snapshot

Entry point:
- `browser.ncCalToolbar.onClicked` listener in `modules/bgCalendar.js`

What happens:
1. Create a `contextId` (calendar wizard context)
2. Store:
   - `editorId`
   - `item` (iCal when Thunderbird exposes it)
   - live editor fields (`title`, `location`, `description`, `startTimestamp`, `endTimestamp`) when iCal is not available yet
   - derived `event` + `metadata` snapshot
3. Open `ui/talkDialog.html?contextId=...` as a **real popup window** via `browser.windows.create({ type: "popup" })`
4. Run a best-effort popup focus request (`browser.windows.update({ focused: true })`) with short retries.
   - focus requests are intentionally non-fatal
   - desktop/window-manager focus-stealing policies can still keep the previous window focused

Wizard initialization:
- `ui/talkDialog.js` reads `contextId`
- calls `talk:initDialog` and `talk:getEventSnapshot` to populate defaults from the snapshot

### 8.2 Create room

User clicks “Talk-Raum erstellen”:
- Wizard sends `talk:createRoom` to background.

When the effective `talkPasswordDefaultEnabled` / `talk_set_password` value enables password protection, the wizard fills the password field immediately. The manual Generate button remains available for replacing that password.

Background:
- uses `modules/talkcore.js` + `modules/ocs.js` + `modules/nccore.js`
- creates the room, applies lobby/listable/password, etc.
- If the user selected an event conversation, runtime performs exactly one event-bound create request.
- Runtime does not fall back from event conversation to standard room and does not fabricate pseudo object ids. Event conversations require a real start timestamp from the opened editor.

### 8.3 Write-back to the currently edited event

After create success, the wizard:
1. Sends `talk:applyMetadata` → write `X-NCTALK-*` properties into the open editor
2. Sends `talk:trackRoom` and `talk:registerCleanup` → enable room cleanup before further editor writes
3. Sends `talk:applyEventFields` → write:
   - title (from wizard)
   - location = Talk URL
   - description = generated block (localized, may include password + help URL)
4. Sends `talk:applyMetadata` again so `X-NCTALK-*` properties stay current after field writes
5. Sends `talk:releaseContext` after successful write-back

If cleanup registration cannot be written after room creation, the wizard sends `talk:deleteRoom`
for the created token before it reports the write-back error.

Persistence model:
- The editor is updated immediately (in-memory).
- The data becomes persistent when the user clicks **Save** in the editor.

### 8.4 Users vs guests (invitee sync)

The Talk options include two independent toggles:
- **Users**: internal Nextcloud users (added via username)
- **Guests**: external e-mail addresses (added as guests)

Where it is stored:
- `X-NCTALK-ADD-USERS` (`TRUE` / `FALSE`)
- `X-NCTALK-ADD-GUESTS` (`TRUE` / `FALSE`)
- legacy: `X-NCTALK-ADD-PARTICIPANTS`

When syncing happens:
- Invitee sync is triggered on **calendar item upsert** (after the item is saved/persisted),
  not immediately on wizard click.

Why:
- Persisted calendar updates are the stable “truth” and drive delegation/invitee workflows.

Guest e-mail behavior note:
- Whether guests receive a separate invitation e-mail and/or a “personal access link” can depend on
  Nextcloud server configuration and Talk version.

System address-book responses:
- `talkAddressbook.js` validates the complete export with the bundled `ical.js` parser through `icalContract.js`. Only top-level vCards with a user UID are accepted; malformed, mixed, or nested components fail the whole read. A contact without an e-mail address remains valid for user and moderator selection.
- A valid non-empty export is accepted even with HTTP 404 or an incorrect/missing Content-Type. This accommodates servers that return the actual CardDAV body with an incorrect status. Other non-success statuses, including 401/403, remain errors regardless of their body.
- An empty export is accepted only with a successful HTTP status and a vCard media type (`text/directory`, `text/vcard`, or `text/x-vcard`). Empty HTTP 404 responses are never successful reads.
- Invalid responses preserve the last good contacts and successful-read timestamp, but mark the refresh as failed. Subsequent lookups retry instead of silently returning that cache. Participant classification stops on read failure rather than treating internal users as guests.
- Confirmed empty exports use the same five-minute cache and ten-second forced-refresh throttle as populated exports. Diagnostics contain status, media type, and size, not response bodies or parser messages containing contact data.

### 8.5 Room types

We expose two room types:
- **Event-Unterhaltung** (`eventConversation = true`)
  - created with event-object metadata (`objectType`, `objectId`)
- **Gruppenunterhaltung** (`eventConversation = false`)
  - standard public room

In iCal:
- `X-NCTALK-EVENT` is stored as `"event"` or `"standard"`

### 8.6 Moderator delegation

The wizard allows choosing a moderator.

Important design choice:
- Delegation is **deferred** to the calendar monitoring flow after the event is persisted.

Reason:
- Delegation and participant sync must be robust across editor close/reopen and across machines,
  so it is driven by persisted calendar updates.

Properties used:
- `X-NCTALK-DELEGATE` (ID)
- `X-NCTALK-DELEGATE-NAME` (label)
- `X-NCTALK-DELEGATED` (`TRUE`/`FALSE`)
- `X-NCTALK-DELEGATE-READY` (`TRUE` while pending)

---

## 9. Calendar monitoring & server sync

### 9.1 Official calendar experiment API (as-is)

`experiments/calendar/**` comes from [Thunderbird's Calendar API draft at `b094c859`](https://github.com/thunderbird/webext-experiments/tree/b094c859b1588e2ae92a374fc226e669bda79d98/calendar/experiments/calendar). Keep the upstream files unchanged.

We subscribe to:
- `browser.calendar.items.onCreated`
- `browser.calendar.items.onUpdated`
- `browser.calendar.items.onRemoved`

We request `returnFormat: "ical"` when reading or updating items and when subscribing to events that carry item data. The draft defaults to jCal otherwise. `onUpdated` now also passes the previous item; our listener uses only the first argument.

### 9.2 What we do on create/update/remove

On create/update (`handleCalendarItemUpsert` in `modules/bgCalendar.js`):
- Cancel pending unsaved-editor cleanup when the stored event contains the matching `X-NCTALK-TOKEN`.
- Serialize and coalesce work per event so a newer calendar revision cannot be
  overwritten by an older asynchronous handler.
- Assign one monotonic generation across the event lifecycle. Delayed upserts,
  retries, moves, removals, and moderator-departure work must still own that
  generation immediately before mutating local or remote state.
- Persist room metadata and event-token mappings through serialized, storage-first
  mutation queues. A rejected `storage.local.set()` is propagated and does not
  commit a divergent in-memory value.
- Keep room meta in sync:
  - lobby timer updates when event time changes
  - store token ↔ event mapping
- Trigger invitee sync if enabled (`ADD-USERS` and/or `ADD-GUESTS`)
- Trigger delegation flow if pending (`DELEGATE-READY`)
- If `X-NCTALK-TOKEN` is missing in the event payload, processing is skipped fail-closed (no token recovery from cached mapping).
- Resolve the canonical Nextcloud user ID before ownership decisions. The
  configured login may be an email alias and is not used as a room-ownership ID.
- A system-addressbook lookup failure is not interpreted as "unknown guest".
  Guest/user synchronization stops fail-closed and a bounded, deduplicated
  in-memory retry is scheduled for explicitly transient failures. A newer event
  revision supersedes an older retry; event removal cancels it.
- An event that is already linked through `X-NCTALK-TOKEN` cannot create a
  second room from the editor. The existing room remains authoritative.
- Moderator delegation is a two-phase transition: promote the target first,
  persist a departure-prepared marker and the canonical delegated state into the
  calendar item, and only then let the previous moderator leave the room.
  Self-delegation never leaves the room. The prepared/pending departure state is
  persistent and restartable; transient failures use the bounded 2/5/10/30/60
  second schedule, while an older generation cannot overwrite a newer event.

The `X-NCTALK-*` properties are intentionally portable synchronization metadata,
not a device-local authenticity marker. A user may operate several Thunderbird
installations with the same Nextcloud account; every such installation must be
able to update or delete the linked meeting. Consequently, a locally generated
secret or installation marker must not gate this flow. Nextcloud remains the
authorization boundary for every room mutation, while canonical user IDs and
the stored delegate state determine whether this client should perform the
operation.

On remove:
- Existing saved-event room deletion follows the resolved `talkDeleteRoomOnEventDelete` default: local when present and editable, otherwise the active backend default; a locked backend value always wins.
- The removed event must have a trusted token mapping created from NC Connector `X-NCTALK-*` properties. Tokens derived from generic `LOCATION` or `URL` fields are never accepted as ownership proof.
- Deletion waits briefly for calendar move events to settle. If another event
  mapping still references the same room, the room is retained.
- A new reference aborts an in-flight room delete. Immediately before deletion
  and local mapping removal, runtime rechecks the current generation and all
  remaining token references; mapping removal is token-conditional.
- Transient room-delete failures retain a bounded persistent retry record
  (2/5/10/30/60 seconds). Retry mutations are serialized and storage-first.
  A definitive authorization failure such as `403` ends network retries but
  retains an exhausted evidence record plus room metadata; this is expected
  after moderator delegation and must not be reported as a successful delete.

### 9.3 Orphan-room prevention

Orphan prevention is handled by:
- `browser.ncCalToolbar.onTrackedEditorClosed` (editor discarded or superseded)
- `browser.calendar.items.onCreated/onUpdated` with matching `X-NCTALK-TOKEN` as the persistence signal
- background cleanup maps keyed by room token + editor reference
- revision-safe hydration of persisted room metadata, event-token mappings,
  departure records, and cleanup state before calendar listeners mutate them

`experiments/ncCalToolbar/parent.js` treats registration as a transaction.
Partially applied window properties are rolled back if a later setter fails.
Shutdown marks the bridge inactive before listeners and observers are removed,
guards late callbacks, and invalidates Thunderbird's startup cache after
experiment teardown so stale privileged modules are not reused.

---

## 10. Sharing wizard (compose window)

### 10.1 Flow & responsibilities

Entry point:
- `compose_action` button opens the sharing wizard (popup window).
- `compose.onAttachmentAdded` can auto-open the sharing wizard in attachment mode
  based on sharing options (`always` or threshold-based).
- Native `windows.create()` can remain pending until the first window focus.
  The authenticated queue Port can bind the window earlier using its sender tab's
  window ID, checked against the ready message and the session-specific URL.
  Both notifications use one binding function; late native completion cannot
  revive a cancelled session. Opening settles as soon as the window is bound.
  Best-effort focus retries run separately and never gate attachment intake.

Responsibilities:
- The sharing wizard collects files and starts a named `runtime.connect()` Port.
- The compose queue announces readiness after local initialization, without waiting for optional VFS source discovery or a focus/resize event. Focus events do not start a second initialization while the queue is still starting.
- Before manual mode leaves step 1, it asks background to `PROPFIND` the exact share root and remains on step 1 when that root already exists.
- `modules/bgFileLinkUpload.js` owns the upload, abort controller, share-folder cleanup handoff, and result delivery for the lifetime of that Port.
- Shared FileLink modules perform DAV/OCS work in the background context.
- Public-link share creation sends `label` and the initial `note`. A changed note is updated during background finalization with the base URL and authorization captured by that upload; an unchanged note causes no second OCS request.
- The background is used for **compose insertion**, because the compose APIs are executed from the background.
- Manual opening and attachment automation reserve the same per-compose session before opening a popup. Repeated entry focuses that window. An existing share draft marker or cleanup owner blocks a second share.
- The `nc-sharing-compose` Port binds the wizard URL, compose tab, and window. It adopts existing and later normal attachments in every wizard step: offer files, receive `accepted`, detach originals, send `committed`, receive `applied`. Originals remain journaled until the last acknowledgement; a failed handoff restores them and ends the UI session. Closing after adoption deliberately does not restore files.
- A queue revision blocks stale finalization. New attachments arriving during finalization roll the insertion back before commit. Sending is blocked while either manual or automatic Sharing owns the compose tab.
- The existing before-send routing guard rechecks the native attachment list even after the evaluation timer settles or a share marker exists. Effective always-share rules and exceeded locked size thresholds block ordinary file attachments; optional thresholds do not. The marker prevents another wizard, not policy enforcement. `compose.listAttachments` reads Thunderbird's attachment bucket, so embedded body/signature images stay outside this file check. No HTML image filtering, attachment removal, or second upload path is added.
- Later local files use the same upload planner and transfer engine against the existing owned root, with create-only writes and no second share. Completed entry IDs are retained for retries; conflicts are rejected or renamed before transfer. Uploaded entries and share settings are frozen; only pending entries can be removed. Remote source selections are collected before the first upload.
- The UI session and its File objects are volatile. Disconnect closes the wizard; existing persisted remote cleanup ownership remains responsible for recovery. Ordered MV2 background globals still require explicit imports when migrating to MV3; no additional experiment or permission is used.

Key files:
- `ui/nextcloudSharingWizard.html`
- `ui/nextcloudSharingWizard.js`
- `ui/sharingQueueEntries.js`
- `ui/sharingPortRequest.js`
- `ui/composeAttachmentPrompt.html`
- `ui/composeAttachmentPrompt.js`
- `modules/shareBlockRenderer.js`
- `modules/ncSharing.js`
- `modules/bgFileLinkUpload.js`
- `modules/fileLinkUploadPolicy.js`
- `modules/nextcloudDav.js`
- `modules/fileLinkUploadProgress.js`
- `modules/fileLinkBulkUpload.js`
- `modules/fileLinkTransfer.js`
- `modules/fileLinkRootReservation.js`
- `modules/fileLinkUpload.js`
- `modules/fileLinkShare.js`
- `modules/fileLinkSources.js`
- `modules/nextcloudVfsStorage.js`
- `modules/vfsProviderRuntime.js`
- `modules/vfsClientRuntime.js`
- `modules/ocs.js`
- `modules/nccore.js`
- `modules/sharingStorage.js`

Attachment mode specifics:
- Wizard starts in step 3 (files queue), without note step.
- Share label is fixed at create time. A note changed after upload is pushed by background finalization; attachment mode always keeps it disabled.
- Share name base is fixed to `email_attachment` with fixed `_1`, `_2`, ... suffix handling.
- The effective attachment-link target comes from `sharingAttachmentsLinkTarget` and backend policy key `policy.share.attachment_link_target` (`zip_download` or `share_page`). An invalid local value counts as unset, allowing a usable editable backend default to seed it. A locked valid backend value always wins; a locked missing or invalid backend value forces `zip_download` instead of falling back to stored local state.
- The target changes only the inserted URL plus `{LINK_INTRO}` / `{LINK_LABEL}` wording. Attachment-mode read-only permissions, hidden permission row, and cleanup behavior stay unchanged.
- `zip_download` inserts `/s/<token>/download`; `share_page` keeps the canonical `/s/<token>` URL. Manual wizard shares always keep the share-page URL.
- ZIP derivation accepts only an absolute HTTP(S) URL whose path ends in `/s/<token>`; a trailing slash, query, or fragment is accepted and removed. When the OCS create-share response contains a token, the decoded path token must match it. Any invalid shape or mismatch makes finalize show an error and insert neither the original URL nor a share block.
- Recipient permissions are enforced as read-only in this mode (`read=true`, `create/write/delete=false`), independent of sharing defaults.
- Queue UI behavior:
  - entries are grouped by source and rendered as a recursive file/folder tree; top-level folders start expanded and every populated folder can be expanded or collapsed
  - external VFS group headings use the provider-reported add-on icon; the generic external-source symbol is only a fallback, while Local and My Nextcloud keep their existing symbols
  - rows show the best available path or name, source context, item type, known file size, transfer status, and an item action
  - the remove action applies to a standalone entry or a selected root/transfer group; removing individual children of a selected folder is not implemented yet
  - the summary bar shows queue entries, distinct sources, and the known total size; a separate destination summary shows finite free/total space, unlimited storage, or an unavailable quota result
  - upload is blocked when the known queued bytes exceed a finite reported destination capacity
  - currently uploading rows are highlighted in accent blue; per-item progress and completed state use the queue status controls
  - aggregate progress shows completed files, total files, transferred bytes, total bytes, percentage, and current transfer rate
  - UI progress delivery is limited to 10 updates per second and batches changed queue rows
- `ui/sharingQueueEntries.js` owns the queue descriptor and path model. The
  wizard retains DOM rendering, picker/Port handling, upload flow, attachment
  lifecycle, and finalization.
- The queue helper is currently loaded before the wizard as an ordered MV2
  script. A later MV3 move must replace that shared global with an explicit
  import while keeping the same model/orchestration boundary.
- Upload uniqueness behavior:
  - local duplicate target paths are resolved before upload (rename prompt)
  - no per-file remote preflight checks are executed for queue entries in a newly reserved share folder
  - manual mode probes its exact share root before leaving step 1 and stops there on an existing folder
  - upload still reserves the root atomically because the target can appear after the preflight
  - attachment mode tries its fixed numbered folder-name candidates
- Share cleanup rules:
  - every created share first has background-owned wizard cleanup; finalize transfers that exact ownership to the compose draft
  - one `sharing:finalizeRenderedShare` call runs a background transaction: resolve draft group, stage cleanup ownership, update a changed note with the upload account, stage the optional password dispatch, apply the body/header mutation, then commit
  - send is blocked while this transaction is active
  - a stage failure or popup/tab close rolls back the exact insertion and password registration and restores the previous cleanup owner; incomplete rollback taints the lifecycle and remains fail-closed
  - cleanup for the complete set is cleared after successful `compose.onAfterSend`; a missing `headerMessageId` is diagnostic only and does not turn a successful `sendNow` or `sendLater` event into failure
  - if an unsaved compose tab closes without successful send, background deletes every tracked share folder on the server
  - when send is still pending at tab-close time, cleanup delete is delayed by a short grace timer to avoid send/close races
  - wizard-side cleanup is armed by window id in background; if the sharing wizard closes before finalize, background deletes the remote folder on `windows.onRemoved`
  - an upload Port disconnect or wizard-window removal aborts active requests before cleanup starts
  - cleanup entries carry a generation ID so a delayed retry cannot delete a newer share registered for the same wizard window
  - failed deletes are retried after 2, 5, 10, 30, and 60 seconds; roots already removed from a multi-share draft are dropped from the retry set
  - versioned cleanup records survive background/Thunderbird restart. They contain only the exact Nextcloud base URL, canonical user ID, and remote cleanup paths; credentials, passwords, recipients, and rendered message bodies are never persisted in this store
  - a retry rehydrates current credentials only after the configured base URL and canonical user ID match the stored owner. Exhausted records remain retained for diagnostics and are not silently reset
  - `onBeforeSend` persists a conservative `send_pending` state before allowing
    Thunderbird to continue. A restart in this uncertain transport window
    retains the share; only confirmed `onAfterSend` removes the cleanup record
- Saved drafts:
  - finalize adds an opaque `X-NC-Connector-Share-Draft` group header. The header is only a reference; the versioned local cleanup record remains the authority
  - `compose.onAfterSave` is serialized with any active finalize transaction. A save observed before insertion or after rollback is ignored; a save observed after insertion is committed only if finalize commits
  - reopening a draft is allowed only when exactly one valid marker resolves to a saved local record in the same Thunderbird profile. Missing, conflicting, tainted, or incomplete state blocks send
  - saved drafts retain their remote shares when the compose tab closes. Because the add-on has no message-deletion permission/event, deleting a saved draft outside compose cannot trigger immediate remote cleanup; administrators may need to remove an orphan after verifying it is unused
  - new share insertion into a marked draft is blocked. Cleanup still understands legacy multi-share drafts and retains their saved baseline on discard or crash
  - Thunderbird templates containing an NC Connector share are unsupported. Saving as template records that state and blocks both the template and messages instantiated from it
  - password-dispatch payloads are deliberately not persisted. Before a password-protected share draft can close, background captures the current envelope and opens explicit manual password drafts. Failed or incomplete handoff remains queued and blocks sending the main draft
- Password separation:
  - The background implementation is split by responsibility: recipient and identity resolution, compose-mail handling, delivery and recovery, and pending queue transitions. In MV2 these files share the ordered background-script scope; a later MV3 conversion must replace that link with explicit imports.
  - Option + wizard toggle can send the password in a dedicated follow-up mail.
  - This toggle is only active when password protection is enabled.
  - Password delivery defaults to plain text. With backend policy, `share_send_password_mode=secrets` switches follow-up mails to Nextcloud Secrets links.
  - If the backend reports Secrets as unavailable (`share_send_password_mode=null`) or link creation fails, the add-on falls back to plain text and warns the user.
  - Main compose block omits the inline password and shows a dedicated hint when enabled.
  - Background tracks live sender switches on `compose.onIdentityChanged`, captures the final main-mail envelope on `compose.onBeforeSend`, and reacts to the confirmed result on `compose.onAfterSend`.
  - If Thunderbird closes the compose tab while send is still pending, the password-dispatch queue stays alive for the same grace timer as share cleanup. A later successful `onAfterSend` still sends the follow-up; without send confirmation the queue is cleared after the timer.
  - The primary-mail sender is resolved via Thunderbird compose details plus `accountsRead` identity lookup; the password follow-up must use the same Thunderbird identity as the main mail.
  - Plain-text follow-up mails use the captured `To`/`Cc`/`Bcc` envelope from the primary mail. Canonical recipient deduplication is global across the envelope with precedence `To`, then `Cc`, then `Bcc`.
  - Before auto-send, background parses string recipients with `messengerUtilities.parseMailboxString(...)` and compares `To`, `Cc`, and `Bcc` separately. Contact and mailing-list references keep their opaque IDs.
  - Secrets mode creates one one-time Secrets link per recipient and preserves `Bcc` separation.
  - Secrets are titled `NCC <share label>` when a label exists, otherwise `NCC share password`.
  - HTML follow-up mails render Secrets URLs as localized link text; plain-text follow-up mails keep the full URL visible.
  - Backend custom password templates (`language_share_html_block=custom` + `share_password_template`) are sanitized in the render path before follow-up registration; rich HTML uses `NCSharing.buildHtmlBlock(...)`, plain text uses `NCSharing.buildPlainTextBlock(...)`, both facade calls delegate to `modules/shareBlockRenderer.js`, and missing sanitizer or empty sanitized output aborts finalize (fail-closed).
  - Follow-up mail delivery mode mirrors the source compose mode (`isPlainText` / `deliveryFormat`) captured from compose details and refreshed on `compose.onBeforeSend`.
  - Follow-up registration now requires both pre-rendered HTML and pre-rendered plain text; when follow-up is plain text, background uses the provided plain-text block and frames it with a fixed 50-character `#` border.
  - For confirmed `sendNow`, the dispatch path first warms the freshly created password compose tab until Thunderbird exposes the complete expected recipient envelope, waits for the applicable backend signature, repeats the identity/recipient/subject comparison after a short settle tick, and then sends with `sendNow`.
  - For `sendLater`, Thunderbird confirms only that the main mail reached the Outbox, not that it has actually left it. NC Connector therefore never queues or sends the password automatically. It opens an explicitly marked password draft that the user sends manually only after the main mail was delivered. The primary share is committed as soon as Thunderbird confirms Outbox queueing.
  - An empty or mismatching envelope and any readiness timeout stop auto-send. As with unresolved sender identity or send failure, background keeps or opens a single prefilled compose draft as explicit manual fallback.
  - If a send request times out while Thunderbird's original Promise is still unresolved, its state remains pending. NC Connector continues observing that same compose operation and does not open a second, potentially duplicate password draft.
  - After confirmed primary send, unexpected password-dispatch errors also open manual fallback drafts from the queued payload instead of only notifying.
  - If a manual fallback draft was opened, a dedicated desktop notification tells the user to send the password mail manually.
  - Once the primary mail was sent, password-follow-up problems must never delete the committed remote share.
- If Thunderbird's own big-attachment upload setting is enabled, add-on attachment automation settings are locked and a guidance block is shown in options.
- The same lock is enforced live in background before evaluate/start/prompt-action and again at attachment-mode wizard finish.
- On cancel, attachments are not restored to compose (explicit product decision).

### 10.2 Inserting share blocks into compose (mode-aware)

The sharing wizard sends one transaction request:
- `browser.runtime.sendMessage({ type: "sharing:finalizeRenderedShare", payload: { tabId, wizardWindowId, cleanup, shareNote, passwordDispatch, html, plainText } })`

Background:
- stages/commits cleanup and optional password dispatch through `modules/bgComposeFinalize.js`
- routes the reversible body/header mutation through `modules/bgComposeShareInsert.js`
- receives pre-rendered share HTML from `NCSharing.buildHtmlBlock(...)`.
- receives pre-rendered share plain text from `NCSharing.buildPlainTextBlock(...)`.
- keeps those public `NCSharing` calls stable while `modules/shareBlockRenderer.js` owns presentation and `modules/ncSharing.js` owns Nextcloud path and network work.
- requires both render variants as part of the runtime message rules.
- backend custom templates are sanitized in both rendering paths before use; local built-in templates stay on the trusted local render path and are not passed through the backend HTML sanitizer.
- backend custom templates prune empty optional placeholders (`{RIGHTS}`, `{PASSWORD}`, `{EXPIRATIONDATE}`, `{NOTE}`) before replacement to reduce orphaned labels/wrappers in arbitrary layouts.
- the trusted local HTML embeds `header-transparent-164x48.png` over the single blue header-cell background. Field labels and expiration dates use visible no-break tokens; permissions use the same nested presentation-table and fixed 14 px status-cell contract as Outlook.
- resolves compose mode from `isPlainText` + `deliveryFormat`:
  - HTML compose mode: inserts source HTML near `<body>`.
  - Plain-text compose mode: prefers the pre-rendered `plainText` block, normalizes permission markers (`[x]` / `[ ]`), compacts permission rows inside explicit add-on-generated rights segments, and frames the block with a fixed 60-character `#` border.
- For HTML editors with plain-text delivery format, inserts an escaped plain-text rendering to preserve stable plain-text output.

The renderer and sharing service currently connect through ordered MV2 scripts
and a shared global object. A later MV3 move must replace that loading mechanism
with explicit imports while keeping the same presentation/network boundary.

### 10.3 Share block language override

The language for the generated sharing block can be overridden via:
- options → Sharing → `shareBlockLang`

Implementation uses:
- `modules/i18nOverride.js` to translate in a forced locale.

Runtime rules:
- `custom` is only offered in the settings UI when the backend endpoint exists.
- `custom` stays disabled unless the effective backend policy for the respective domain is actually `custom` and provides a template.
- Backend templates are only used when the effective language override is `custom`.
- If `custom` is selected but the backend template is empty or unavailable, runtime falls back to the local UI-default text block.
- Share templates may use `{LINK_INTRO}` and `{LINK_LABEL}` in addition to the existing placeholders. Thunderbird resolves both from the effective link target: manual shares and `share_page` attachment shares describe the Nextcloud share page, while `zip_download` attachment shares describe and label the `/download` URL as a ZIP download.
- For custom Share templates, Thunderbird prefers `policy.share.share_html_block_template_v2` and falls back to `policy.share.share_html_block_template`. The fallback keeps current clients compatible with older backend versions, while the V2 key lets newer backends keep the original key safe for clients that do not understand the mode-aware variables.
- With current backends, `policy.share.share_html_block_effective_language` supplies the actual language of a custom template. Thunderbird uses it for all client-generated template text, including link wording, field labels, permission names, and the separate-password hint. Older backends without this output-only field retain the previous fallback behavior.
- Templates that do not contain the new placeholders keep their previous rendering; the client does not rewrite backend-provided template HTML.
- Generic custom-template replacement values stay context-neutral because placeholders can occur in visible text or attributes. No-break markup is therefore supplied only by known visible template positions.
- Backend-provided rich HTML templates are sanitized client-side with bundled `DOMPurify` before use.
- Backend custom templates use the sanitizer in both rich-HTML rendering and plain-text rendering; local built-in share blocks remain trusted local render output.
- Privileged calendar-editor code does not parse backend HTML via `innerHTML`; sanitized markup is imported via `DOMParser` + DOM fragment replacement.
- Active UI/runtime paths should avoid legacy `innerHTML` and `execCommand(...)` write APIs where ESR-140-compatible DOM/clipboard alternatives exist.
- Separate password follow-up dispatch is seat-restricted and only available with backend endpoint + usable active assigned seat. Global `overlicensed=true` does not deny an active Seat; only personal suspension or invalid access closes the Seat gate. Community and Pro use the same check.
- `policyRuntime` reads the optional `license_status`, `access_status`, `can_manage_license`, `license_activation.state`, `license_connection_error`, `license_last_sync_at_iso` and `license_offline_until_iso` fields. `policyState` owns the shared notice selection and text formatting for settings, Share/Talk warnings, feature tooltips, VFS actions and password-dispatch refusals. `wizardPolicyUi` only applies the result to the UI. VFS status carries the same plain notice descriptor. Display fields do not replace the validity, personal Seat or policy-domain gates, and dates are used only for display.
- Notice precedence separates full administrators from ordinary users without a seat, then distinguishes invalid entitlement and genuinely suspended seats before grace/synchronization notices. Old payloads retain generic access wording. Only `suspended_overlimit` uses suspended-seat wording. Blocking `access_status` takes precedence over commercial `license_status`; a commercial grace period never hides an activation/offline refusal.
- Managed missing-seat notices reuse `enterprise_rollout_seat_required` unchanged. Assigned but paused or invalid Seats retain their specific existing cause. Missing backend, failed verification, authentication pause, and rate limiting remain separate. Core status fields require JSON booleans for `seat_assigned`/`is_valid` and a non-empty string for `seat_state`; malformed responses are failed verification, including otherwise accepted HTTP-404 bodies. Optional policy domains and license metadata remain optional.
- The general no-seat banner uses `policy_warning_no_seat` to explain local Sharing and Talk availability. Feature hints retain `sharing_password_separate_no_seat_tooltip`; the shared formatter selects the text for its display context without changing entitlement checks.
- License administration links require `can_manage_license === true` and use the locally constructed HTTPS `endpointUrl`, preserving the configured Nextcloud subdirectory. No URL from the backend payload is used. Missing role metadata hides the link; neither mail client activates licenses or contacts the license server directly.
- Backend attachment-threshold policy uses `attachments_min_size_mb` as both value and enable-state: a positive integer enables threshold mode, `null` disables it.
- Backend 1.4.2 accepts active thresholds from 1 through 10240 MB. Older backends may still return 0, which retains the existing 5 MB compatibility value. Missing keys preserve local settings; an editable policy seeds only absent local choices. The normal policy regression check runs the real status parser and compose-automation resolver for both Community and Pro, including paused and unassigned Seats.
- Backend attachment-link policy uses `attachment_link_target` with values `zip_download` and `share_page`; `policy_editable.share.attachment_link_target=false` locks the options control. If a locked value is missing or invalid, the effective value is `zip_download`.
- Locked backend attachment-automation policy is enforced in compose runtime, not only in the settings surface.
- Backend email signatures are applied only when `policy.email_signature.email_signature_on_compose=true`, a rendered `email_signature_template` exists, and `policy.email_signature.user_email` matches the active Thunderbird sender identity email.
- Identity changes are queued per compose tab. Immediately before a signature write, background reads the current `identityId` again and resolves its current email against `policy.email_signature.user_email`; a changed identity starts a new pass instead of applying stale state.
- For the matching sender identity, enabled compose signature policy also owns the signature slot in replies and forwards: if reply/forward insertion is disabled, Thunderbird/Signature Switch signatures are removed but no backend signature is inserted.
- The compose bridge imports sanitized signature HTML with `DOMParser` + `document.importNode(...)` instead of assigning `innerHTML`, because ESR 140 does not expose `setHTML()`.
- Signature cleanup is limited to the author area before Thunderbird's quoted-message block; quoted sender signatures are left untouched.
- The compose bridge adds one managed blank line after the backend signature and restores the initial cursor to the author area when Thunderbird has not marked the draft as modified.
- After initial insertion, the compose bridge watches the author area for two seconds and reuses the same replacement path only if Thunderbird appends a file-based or Signature Switch signature late. The observer disconnects after that short settling window instead of remaining active for the lifetime of the compose window.
- Opening a saved draft without an NC Connector signature marker never inserts a
  backend signature implicitly. An explicit non-matching-to-matching identity
  change may insert it once in the author area before quoted content. Existing
  managed markers can still be updated or removed according to current policy.
- The background does not clear Thunderbird's `isModified` flag after signature
  work. Separate password compose windows wait for a signature acknowledgement
  before their final pre-send verification.
- Non-matching sender identities are left untouched so Thunderbird identity signatures or Signature Switch can continue to manage those identities.
- Share, Talk, and email-signature policies are evaluated per backend policy domain. A backend payload without `policy.email_signature` disables only central email signatures and shows the backend-update hint; Share/Talk policy remains active when their domains are present.
- The signature settings surface stays disabled until the backend endpoint is available, the current user has an active assigned seat, and the `email_signature` policy domain exists. Backend/seat hint text reuses the existing policy messages.

### 10.4 FileLink upload engine (Nextcloud 32+)

#### Capability gate and cache

`modules/nccore.js` reads `/ocs/v2.php/cloud/capabilities?format=json` before any FileLink mutation.

The response is accepted only when:

- HTTP succeeds
- OCS meta contains an explicit successful result
- OCS data is an object
- the server version can be parsed and has major version 32 or newer

The capability snapshot is cached for five minutes per normalized base URL and configured login. Concurrent non-abortable reads for the same account share one in-flight request. A request with its own abort signal stays independent so canceling one wizard cannot cancel another caller's capability read.

DAV bulk upload is enabled only for the exact string capability:

```text
capabilities.dav.bulkupload = "1.0"
```

Missing, numeric, or different values keep DAV bulk disabled. Direct and chunked upload remain available after the Nextcloud 32 gate passes.

#### Upload planning

`modules/fileLinkUploadPolicy.js` builds an immutable plan:

- Direct: files up to and including 20 MiB
- Chunked v2: files above 20 MiB
- default chunk size: 20 MiB
- supported chunk size range: 5 MiB through 5 GiB
- maximum: 10,000 chunks per file
- Bulk candidate: file up to and including 8 MiB
- Bulk batch: at most 100 files and at most 20 MiB
- Bulk requires at least 20 candidate files
- Bulk is chosen only when its calculated request count is at least 20 percent lower

Direct and chunked files run in a pool of at most three workers. Chunks belonging to one file are sent in order. Bulk batches are sent one at a time before the Direct/Chunked pool starts.

`NCFileLinkUpload.uploadFile()` is the only Direct-versus-Chunked selector. The normal FileLink plan, external VFS files, and VFS-provider writes all enter that function. Provider `writeFile()` builds a one-file plan, so it receives the same retry, progress, cancellation, and completion behavior; Bulk remains a queue optimization and is not synthesized across independent provider calls.

Directory planning creates:

- every directory needed by chunked or Bulk destinations
- only shared parent paths for Direct files

Normal FileLink Direct PUT sends `X-NC-WebDAV-Auto-Mkcol: 1`, matching the header checked by Nextcloud's `UploadAutoMkcolPlugin`. This lets Nextcloud create a missing path for an individual Direct destination without one `MKCOL` per unique single-file directory. The Nextcloud 32 developer manual currently omits the hyphen before `Mkcol`; client code follows the server implementation. VFS-provider writes keep this header disabled and create missing parent directories with ordered `PROPFIND` and `MKCOL` requests before either Direct or chunked transfer.

#### Root reservation and collision handling

Manual wizard mode sends `sharing:checkFolderExists` before leaving step 1. Background resolves the configured login to the canonical Nextcloud UID, builds the target through the same `modules/ncSharing.js` path/date/name rules used by upload, and probes that target with a depth-zero DAV `PROPFIND`. A present target keeps the wizard on step 1 with the localized collision message. Attachment automation skips this preflight because numbered target selection belongs to its upload flow.

`modules/fileLinkRootReservation.js` reserves the share root in two steps:

1. create a unique staging collection below the configured FileLink base path
2. `MOVE` it to a candidate target with `Overwrite: F`

The transfer, root-reservation, and orchestration modules currently exchange
their public objects through ordered MV2 background scripts. A later MV3 move
must replace that loading mechanism with explicit imports while keeping the
same responsibilities.

The MOVE is the server-side collision decision. A `412` means that candidate is already present. Manual mode has one candidate and stops with the localized collision message. Attachment automation can try its numbered candidates.

An unclear MOVE result is not repeated blindly. The code probes staging and target:

- staging absent plus target collection present: reservation succeeded
- staging collection present plus target present: collision
- any other combination: fail and retain the technical detail in debug logging

If the server cannot answer either probe, cleanup retains both the unique staging URL and candidate target URL. A later bounded cleanup attempt probes staging first. A present staging collection is removed without touching the candidate target; only a missing staging collection plus an existing target collection resolves to the moved target.

An unused staging collection is removed in `finally`. Once the target exists, background cleanup receives an immutable URL/auth/path snapshot, so later option changes cannot redirect deletion.

#### Direct, Chunked, and Bulk protocols

Normal FileLink Direct upload uses an authenticated DAV `PUT` to the final file URL. A create-only VFS-provider Direct write instead uploads to a unique `.ncc-upload-*` sibling in the selected parent and moves that stage to the requested target with `Overwrite: F`. The stage gives retries one operation-owned URL and prevents an unclear successful PUT response from becoming a false collision on the final target. Failed or canceled staged writes remove that stage on a best-effort path.

Chunked upload v2 uses:

1. a unique collection below `/remote.php/dav/uploads/<uid>/`
2. numbered chunk PUTs with `Destination` and `OC-Total-Length`
3. one MOVE from `<upload-folder>/.file` to the final file URL

The final Direct-stage or chunk MOVE is not repeated after an unclear transport or gateway result. Completion is accepted only when the operation-owned stage or upload collection is absent and the target `PROPFIND` reports a non-collection with the expected content length. For a create-only write, a retained source plus an existing target remains a collision even when both files have the same size. Failed or canceled stages and chunk sessions are deleted on a best-effort path. Nextcloud expires an upload collection after 24 hours without activity if the client-side delete cannot reach the server.

Bulk upload posts `multipart/related` to `/remote.php/dav/bulk`. Every part contains:

- `Content-Length`
- `Content-Type`
- `X-File-MD5`
- `X-File-Mtime`
- `X-File-Path`

MD5 values are calculated incrementally from 2 MiB slices with the vendored `SparkMD5` component. The multipart boundary and byte ranges stay fixed across retries; each retry creates a fresh `Blob` from the same descriptor. The JSON response is checked for every destination path, including a per-file `507`.

Sequential checksum preparation reports completed and total Bulk files as its own wizard phase before the first server change. Intermediate updates are limited to at most ten per second, with the initial and final counts always shown.

There is no mode switch after a failed Direct, Chunked, or Bulk operation.

#### Retry and error rules

Replay-safe DAV requests use at most three attempts. Retry status codes are:

```text
408, 423, 502, 503, 504
```

For these transient retries, `Retry-After` supports seconds and HTTP dates and is capped at 30 seconds. Without a valid server value, the delay is 500 ms after the first failed attempt and 1,000 ms after the second. HTTP `429` is handled before this retry loop by the shared connection guard: its server delay is not shortened to 30 seconds and it does not trigger immediate upload retries.

DAV and OCS control requests, including response-body reads, stop after 60 seconds per attempt. Upload XHR requests stop after five minutes. Cleanup requests stop after 10 seconds per attempt. A control-request timeout is treated as a transport failure only for a replay-safe operation.

State-changing final MOVE and share-create decisions have separate recovery rules instead of generic retry. HTTP `507` maps to the localized insufficient-storage message; other technical details stay in debug output while the UI receives the normal localized upload error.

#### Public-share creation

`modules/fileLinkShare.js` sends the initial public-share create payload without `publicUpload`. It includes the final path, share type, permissions, and the selected password, expiry, label, and note values. Background finalization updates the note only when it changed after upload. For permission handling, both paths send only the exact `permissions` mask because Nextcloud treats the legacy `publicUpload` field as an override. Read plus Edit is sent as `READ | UPDATE` (`3`); Create and Delete stay independent.

Both create and metadata update require an explicit successful OCS meta result. HTTP success with an OCS failure status is rejected.

When a create response is unclear:

1. query public shares for the exact path
2. accept one valid matching public share
3. retry create once only after a successful lookup reports no match
4. stop when lookup fails, returns multiple matches, or cannot establish a known empty result

The remembered recovery state stores a salted SHA-256 fingerprint of account and payload, not the password text. A later request for the same path with different share settings is rejected while the earlier result remains unclear.

#### Background lifetime, progress, and cleanup

The wizard opens:

```js
browser.runtime.connect({ name: "nc-filelink-upload" })
```

The Port transfers the start request, batched progress events, final result, cancel request, and serialized error. File values cross the WebExtension boundary through the platform's structured-clone support. `ui/sharingPortRequest.js` owns listener disposal, one-time settlement, client disconnect, and unload cancellation for both Sharing wizard Ports. `modules/bgFileLinkUpload.js` owns one abort controller per session.

Cancellation starts when:

- the wizard sends `cancel`
- the Port disconnects
- Thunderbird reports the wizard window removed
- a newer upload replaces the same wizard session

The background waits for active workers to settle before root cleanup. A result that can no longer be delivered to the wizard triggers immediate remote cleanup. Cleanup records have a generation ID, so a delayed delete retry applies only to the record that scheduled it. Failed deletes are retried after 2, 5, 10, 30, and 60 seconds. Compose cleanup tracks every share block inserted into the same draft, deletes all of them when an unsaved draft closes, retains them for a successfully saved draft, and clears the complete set only after Thunderbird confirms a successful send.

`modules/fileLinkUploadProgress.js` sends UI summaries at most every 100 ms and debug summaries at most every five seconds. Per-file changes are grouped into one `items` event. A summary contains completed/total files, loaded/total bytes, and bytes per second. This avoids progress-message and console growth proportional to raw XHR progress callbacks.

Nextcloud protocol references:

- [WebDAV basics for Nextcloud 32](https://docs.nextcloud.com/server/32/developer_manual/client_apis/WebDAV/basic.html)
- [Chunked upload v2 for Nextcloud 32](https://docs.nextcloud.com/server/32/developer_manual/client_apis/WebDAV/chunking.html)
- [DAV bulk upload](https://docs.nextcloud.com/server/latest/developer_manual/client_apis/WebDAV/bulkupload.html)

Thunderbird platform references:

- [Thunderbird runtime API](https://webextension-api.thunderbird.net/en/esr-mv2/runtime.html)
- [Thunderbird windows API](https://webextension-api.thunderbird.net/en/mv2/windows.html)
- [Structured clone algorithm](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)

### 10.5 VFS provider, client, and mixed-source materialization

NC Connector uses the vendored Thunderbird VFS Toolkit in two roles:

- As a provider, it starts enabled and exposes the already configured Nextcloud account with full read/write file and folder capabilities only after an explicit grant.
- As a client, it uses its own provider for **+ My Nextcloud** and can discover separately installed providers only when `vfs_external_providers_enabled` is effective and the backend confirms valid access with an active assigned Seat in Community or Pro. The required `management` permission is granted at installation.

There is no second Nextcloud login. `modules/nccore.js` resolves the canonical Nextcloud UID and constructs the authenticated File, Upload, and Bulk DAV targets shared by FileLink, VFS, and persistent cleanup. Basic Auth continues to use the configured login alias and app password. A provider storage ID is bound to the normalized server plus canonical UID. Changing either rotates that ID and removes every previous grant; an app-password or login-alias change for the same canonical account does not.

The provider implements live list, quota, read, add, move, copy, and delete operations through the common DAV module. `writeFile()` validates the same Nextcloud 32 capability rules as FileLink and delegates to the existing one-file upload plan instead of issuing a separate PUT. Files up to 20 MiB therefore use the shared Direct path; larger files use the shared chunked-v2 path. With `overwrite: false`, Direct writes use a unique sibling stage followed by `MOVE` with `Overwrite: F`; chunked writes apply `Overwrite: F` to their final MOVE. With `overwrite: true`, Direct writes PUT the target and chunked writes move with `Overwrite: T`. Before either upload mode starts, `writeFile()` discovers the nearest existing ancestor and creates every missing parent from that point downward. `addFolder()` uses the same parent handling and still raises `E:EXIST` when the requested folder itself exists. If the final write or folder creation fails, any parents already created are included in the Toolkit storage-change report. Existing upload log messages are retained and receive `origin: vfs_provider` metadata. Toolkit ports are authorized by the runtime-supplied sender ID and the exact consumer/storage pair. Setup uses a one-time token tied to the requesting port. Each active request has its own abort controller, and every operation rechecks the captured account binding before DAV access.

The Sharing wizard first builds one immutable queue of descriptors. Each row carries a source kind (`local`, `nextcloud`, or `external-vfs`), provider label, source path, target path, item kind, size, and transfer-group metadata. Folder enumeration includes empty directories. Exact and prefix conflicts are resolved before any remote share mutation; removing a selected folder removes its complete transfer group.

The wizard exposes exactly three source menus: **+ Local**, **+ My Nextcloud**, and **+ Other source**. **+ My Nextcloud** stays unavailable until the configured account can be exposed through the local provider. **+ Other source** is disabled with a reason tooltip when the backend is missing, the assigned seat is unusable, or a locked policy turns the function off. When entitled, its menu remains open even without a connection and explains whether discovery is disabled, no compatible provider is installed, or a provider still needs a connection. It offers direct actions for the VFS settings tab and the Thunderbird Add-ons search for VFS providers. Discovery refreshes automatically when the wizard opens or regains focus. Changing discovery restarts only the persistent MV2 background document because the pinned upstream Toolkit configures external discovery once during `init()`; the separate options tab remains open. Opening the settings from a populated queue still requires confirmation because restarting the background runtime invalidates an active queue session. If several external connections are available, NC Connector shows an intermediate connection list with the provider-reported add-on icon before opening a picker locked to that exact storage reference. External connections are removed through the Toolkit's `deleteProviderConnection()` flow, not by editing Toolkit session records directly, and a closed entitlement gate does not delete saved connections.

The VFS options state is refreshed after credential saves, whenever the VFS tab is opened, when the options document becomes visible again, and when the Toolkit reports a provider change. Revision checks prevent an older asynchronous response from overwriting a checkbox edit made while that request was running. **Refresh connections** always requests the latest background state, so a provider discovered after returning from the Thunderbird Add-ons tab appears without reopening the options page.

`modules/vfsPolicyRuntime.js` resolves `vfs_provider_enabled` and `vfs_external_providers_enabled` against the Share policy and defaults source with a short-lived backend-status cache. Missing keys from an older backend preserve an existing local value. Provider requests check the provider switch and managed-installation access, including the self-storage path. External discovery, setup, selection, reads, and the pre-upload boundary always require valid access with an active assigned Seat. The pre-upload check runs before root reservation, so a queued external item cannot begin a Nextcloud mutation after its entitlement has changed. Without managed setup, a missing backend leaves non-external source paths in local mode. Status reads do not delete grants or saved connections; revocation, disconnect, explicit local provider disable, and account changes retain their existing cleanup behavior.

The queue step shows the planned relative target folder from `NCSharing.buildShareFolderInfo()`. After upload it uses the folder returned by root reservation, including an attachment suffix such as `_1`. Finite quota displays free and total space. Nextcloud's unlimited-quota marker displays current usage instead of claiming unlimited physical capacity; missing quota data remains visible as unavailable and does not invent a limit.

Materialization begins only after queue collection is complete and the share root is reserved:

1. local `File` objects use the established Direct, Chunked, or Bulk planner;
2. roots selected from the same configured Nextcloud use one server-side WebDAV `COPY` each, with `Overwrite: F`; sources are never moved or deleted;
3. external provider files are read sequentially as complete Toolkit `File` objects and immediately passed to the same `uploadFile()` selector as local FileLink files; no extension storage, IndexedDB, or disk staging path is used.

The complete-`File` contract means one large external file can temporarily require similar Thunderbird memory. Sequential read/upload bounds this to one external file at a time. There is deliberately no fallback that downloads a same-Nextcloud source or silently switches transfer protocols. Cancellation closes the exact picker/request, waits for active transfer work to settle, and then uses the existing background-owned share-root cleanup.

The upload-plan log combines local files with external VFS metadata before transfer. External files are classified as Direct or Chunked but stay outside DAV Bulk, while same-Nextcloud COPY roots are reported separately. The completion log is emitted only after every source transfer has finished.

The Toolkit is pinned to API 1.3 and loaded only from `vendor/vfs-toolkit/**` as local `.mjs` modules. `VENDOR.md` records the upstream base, the exact commits from PRs #96, #97, and #98, the license, and matching source/package hashes. The vendored files contain no NC Connector-specific functional or CSS changes. The VFS descriptor uses the storage-facing name **Nextcloud** while the extension manifest keeps the product name **NC Connector for Thunderbird**. The provider descriptor is refreshed before opening an own-Nextcloud picker; its local loopback port enters the same authenticated Toolkit handler as an external port. Toolkit-owned runtime messages remain with the Toolkit listeners, so the NC Connector background router returns `undefined` for those types. NC Connector passes `showToolbarActions: false` and `showContextMenu: false` to both source pickers. This removes management actions and context menus while retaining search, type filters, directory navigation, and selection. No remote code is loaded.

---

## 11. Data model

### 11.1 `X-NCTALK-*` iCalendar properties

Core:
- `X-NCTALK-TOKEN` — Talk room token
- `X-NCTALK-URL` — full Talk URL

Room settings:
- `X-NCTALK-LOBBY` — `TRUE`/`FALSE`
- `X-NCTALK-START` — Unix seconds (string)
- `X-NCTALK-EVENT` — `"event"` or `"standard"`

Lobby timer rules:
- `X-NCTALK-START` is the single source value for lobby timer updates.
- On calendar upserts, `DTSTART` is parsed through the shared iCal rules and synchronized into `X-NCTALK-START` when the value changed.
- If `DTSTART` parsing fails, runtime keeps the current `X-NCTALK-START` value (if present) and logs a parser error.
- Lobby update is skipped only when no valid `X-NCTALK-START` is available after metadata merge.

Invitee sync:
- `X-NCTALK-ADD-USERS` — `TRUE`/`FALSE`
- `X-NCTALK-ADD-GUESTS` — `TRUE`/`FALSE`
- `X-NCTALK-ADD-PARTICIPANTS` — legacy combined flag (`TRUE` if either is enabled)

Event conversation binding:
- `X-NCTALK-OBJECTID` — event object identifier used when binding rooms to events

Delegation:
- `X-NCTALK-DELEGATE` — user ID
- `X-NCTALK-DELEGATE-NAME` — display label
- `X-NCTALK-DELEGATED` — `TRUE`/`FALSE`
- `X-NCTALK-DELEGATE-READY` — `TRUE` while pending

### 11.2 Internal persistence (`storage.local`)

Room runtime metadata:
- Key: `nctalkRoomMeta`
- Used to track lobby start times, delegation status, and other runtime decisions.

Event ↔ token mapping:
- Key: `nctalkEventTokenMap`
- Used for trusted ownership checks on event deletion and for diagnostics.
- Deletion uses only mappings marked as `source: "x-nctalk"`. Legacy mappings without a source are ignored fail-closed because older builds could also store tokens from ordinary `LOCATION`/`URL` fields.

Delegation departure state:
- Stored as generation-bound prepared/pending fields inside `nctalkRoomMeta`.
- Contains the leave operation required to finish a moderator handoff after
  calendar write-back or restart, without introducing a second source of truth.

Share cleanup groups:
- Key: `nccShareCleanupGroupsV1`
- Versioned wizard/compose ownership records with remote cleanup descriptors,
  save/template/password-handoff flags, and retry state.
- The schema rejects credential, password, HTML, plain-text, and body fields.

---

## 12. Runtime messaging contracts

### 12.1 Background message types

Common utility:
- `debug:log` — structured log forwarding (debug-controlled)
- `connection:openOptions` — opens the authentication-required General options tab from a missing-account action or its notice
- `policy:getStatus` — backend seat/policy status for options and wizards
- `passwordPolicy:fetch` — returns active password policy endpoints + min length
- `passwordPolicy:generate` — server-side password generation

Options:
- `options:testConnection`
- `options:loginFlowStart`
- `options:loginFlowComplete`

Talk wizard:
- `talk:initDialog`
- `talk:getEventSnapshot`
- `talk:getSystemAddressbookStatus`
- `talk:createRoom`
- `talk:deleteRoom`
- `talk:searchUsers`
- `talk:applyMetadata`
- `talk:applyEventFields`
- `talk:trackRoom`
- `talk:registerCleanup`
- `talk:releaseContext`

Sharing wizard:
- `sharing:checkFolderExists`
- `sharing:resolveAttachmentPrompt`
- `sharing:checkAttachmentAutomationAllowed`
- `sharing:finalizeRenderedShare`

VFS options/provider:
- `vfs:getStatus`
- `vfs:getExternalStatus`
- `vfs:grantConsumer`
- `vfs:listExternalConnections`
- `vfs:openOptions`
- `vfs:findProviderAddons`
- `vfs:options:getState`
- `vfs:options:updateSettings`
- `vfs:options:refreshConnections`
- `vfs:options:connectProvider`
- `vfs:options:revokeGrant`

FileLink upload uses the named runtime Port `nc-filelink-upload` instead of one long-lived `runtime.sendMessage()` call:

- wizard → background: `start`, `cancel`
- background → wizard: `progress`, `result`, `error`

VFS source selection uses a separate named Port, `nc-vfs-source-selection`, so picker/folder traversal can be canceled independently before an upload session starts:

- wizard → background: `start`, `cancel`
- background → wizard: `progress`, `result`, `error`

Note:
- Talk-related runtime messaging uses the `talk:*` namespace only.

### 12.2 Common response shape

Most messages return one of:
- `{ ok: true, ... }`
- `{ ok: false, error: string, ... }`

Always ensure errors are logged (reviewer requirement: no silent failures).

---

## 13. Network endpoints used

This add-on uses Nextcloud APIs such as:
- Core capabilities:
  - `/ocs/v2.php/cloud/capabilities`
- Current canonical user ID:
  - `/ocs/v2.php/cloud/user?format=json`
- Backend policy status:
  - `/apps/ncc_backend_4mc/api/v1/status`
  - fallback: `/index.php/apps/ncc_backend_4mc/api/v1/status` when a server has broken pretty URL rewrites
- Talk capabilities and room operations:
  - `/ocs/v2.php/apps/spreed/api/v4/...`
- Password policy:
  - `/ocs/v2.php/apps/password_policy/api/v1/generate`
  - an authenticated generator URL is accepted only when its origin matches the normalized Nextcloud base URL; any other origin is rejected before the request and local generation is used
- Files sharing:
  - `/ocs/v2.php/apps/files_sharing/api/v1/shares`
- Secrets:
  - `/ocs/v2.php/apps/secrets/api/v1/secrets`
- DAV:
  - Direct/final files: `/remote.php/dav/files/<canonical-uid>/...`
  - Chunked upload v2: `/remote.php/dav/uploads/<canonical-uid>/<upload-id>/...`
  - DAV bulk upload: `/remote.php/dav/bulk`
  - VFS browsing and mutations stay below `/remote.php/dav/files/<canonical-uid>/...` and use `PROPFIND`, `GET`, `PUT`, `MKCOL`, `COPY`, `MOVE`, and `DELETE` as required
- Addressbook (system addressbook export):
  - `remote.php/dav/addressbooks/.../?export`

`getSystemAddressbookStatus()` returns `configured: false`, `checked: false`,
and `available: false` without a network request when credentials are incomplete.
Options do not show an address-book warning or lock local Talk defaults for this
unconfigured state. Executing address-book-dependent wizard actions still
requires a successful check. Checked retrieval failures preserve their actual
error message rather than claiming the administrator must activate the address
book.

Authentication aliases and DAV identities are intentionally kept separate. Basic Auth uses the configured login (which may be an email address), while `modules/nccore.js` resolves and caches `ocs.data.id` for the current background session. User-scoped FileLink, chunk-upload, and CardDAV paths use only that canonical UID; a missing UID fails explicitly instead of substituting the login.

Nextcloud fetch requests use `credentials: "omit"` so an existing Thunderbird
web session or HTTP-authentication cache cannot substitute another account.
Upload XHR uses Firefox's documented `mozAnon` constructor option for the same
isolation. Both transports retain the explicitly constructed Basic header.
Credential checks force fresh capability and user requests with `cache: "no-store"`;
debug output records success or the failure code, never credentials or response
bodies. Neither sign-in nor uninstall needs to clear Thunderbird's cookies.

`NCCore.runAuthenticatedRequest` gates authenticated fetch and anonymous upload
XHR before network access. A confirmed HTTP `401` invalidates only the currently
saved connection, clears capability metadata, and retains a persistent pause
across background and Thunderbird restarts. A failed test of different draft
credentials does not change that saved connection's state; `403` is an operation
permission failure, not a password invalidation. Delayed requests cannot replay
credentials replaced or removed in Settings.

HTTP `429` retains a separate server-origin cooldown and honors seconds or HTTP
dates in `Retry-After`; without a usable value, it waits one minute. Authentication
recovery requires fresh successful Test plus Save, not a cache hit or merely
editing the form. Paused cleanup keeps its records and attempt count; verified
recovery re-arms only records owned by the same normalized server and canonical
user. The common policy UI offers explicit reauthentication without resuming an
original message or appointment action.
`connection:removeCredentials` removes only `user` and `appPass`, invalidates
in-memory identity/capability/proof data, and preserves rate-limit and remote
cleanup records. The Advanced button requires explicit confirmation; removal is
refused while an upload is active. It neither clears all extension storage nor
revokes the server token.

All endpoint interaction lives in shared modules, including `modules/ocs.js`, `modules/nccore.js`, `modules/nextcloudDav.js`, `modules/nextcloudVfsStorage.js`, `modules/policyRuntime.js`, `modules/talkcore.js`, `modules/talkAddressbook.js`, `modules/ncSharing.js`, and `modules/ncSecrets.js`.

Login Flow start/poll, backend-policy fetches, Talk/CardDAV control requests,
and their response-body reads use bounded deadlines. Login Flow polling also has
an overall deadline. Timeout errors are explicit and raw credential response
bodies are never returned or logged. The central log context redacts credentials,
authorization values, cookies, tokens, password-like fields, recipient/email
identifiers, and user-scoped DAV/Talk paths before output. Background debug
logging has no raw fallback when the redactor is unavailable.

Managed setup reads distinguish absence from failure. Firefox and
Thunderbird reject `storage.managed.get()` with `Managed storage manifest not
found` when no native manifest or `3rdparty` policy exists; this documented
unmanaged state resolves to an empty policy. Other read failures remain
fail-closed: options hydrate existing local credentials for visibility but block
connection Save, Test, and Login Flow for that run, while background routing refuses to
fall back to a local URL. A successful managed-policy result already obtained in
the same run is not overwritten by a later failure. The local Debug-tab save
remains available for diagnosing that failure.

Presence of any supported URL, URL-lock alias, `DefaultsSource`, or `AuthMode` key activates managed installation checks, including false or invalid values. The `adminSettings` wrapper alone and unrelated managed keys do not. `NCPolicyRuntime.assertManagedAccess()` uses the common `getManagedAccessState()` result for Share preparation/upload, Talk creation and updates, attachment automation, and VFS access. Missing backend, missing/invalid Seat, and failed verification have separate localized messages. Community and Pro use the same valid assigned Seat rules. Unmanaged actions do not gain an extra policy request from this guard. Missing credentials still lead to connection setup before operational checks.

Cleanup, grant revocation, disconnect, and already prepared Talk delegation departure remain possible when access closes. Ordinary message sending is not blocked solely because attachment automation loses managed access, and already inserted content is not retroactively removed. Signatures retain their existing confirmed-Seat requirement. These changes add no browser permissions, vendor patches, or Experiment APIs; the existing persistent MV2 background and Toolkit restart dependency remain.

---

## 14. Packaging & release checklist

Before you ship:
1. Bump `manifest.json` version.
2. Update `docs/ATN_REVIEW_NOTES.md` and every affected README, admin, and developer section.
3. Run the manual tests (Talk dialog + tab editor, sharing wizard, event move/delete, delegation, invitee sync).
4. Run local review checks:
   - `npm ci`
   - `npm test`
5. Package the XPI with correct root structure.
6. Run Thunderbird's review linter against a clean add-on folder payload:
   - `npm run test:webext-linter`
   - the script installs only the current `main` package from `thunderbird/webext-linter` before each run; no pinned or legacy linter is used as a fallback.
   - use the upstream dependency versions without local npm overrides or patches
     to linter rules. The local runner only prepares the add-on payload and calls
     upstream `verify.js`; GitHub Actions uses the same update and review commands.
   - the linter already covers generic review rules such as unsafe dynamic HTML writes, manifest/path issues, permissions, vendor files, and Thunderbird API version checks.
   - the installed upstream package is `@thunderbirdops/webext-linter`, which
     requires Node.js 24.15.0 or newer. The CI linter job uses Node.js 24 LTS.
     The wrapper always adds
     `--allow-experiments` and `--eslint`; JavaScript code-sanity checks are
     mandatory in local tests and CI. Check selection and report format retain
     upstream defaults. The direct `webext-linter` command also enables ESLint.
   - a successful exit code is not a completed review. Read every finding,
     including Info notices, and all extended/standard review sections. Inspect
     findings hidden by the console's display limit as well. Record verified
     issues separately from harmless patterns and uncompleted live/listing checks.
   - `npm run webext-linter -- <candidate.xpi> --allow-experiments --llm-review`
     starts upstream's native LLM review against an actual package. Continue with
     `npm run webext-linter -- --llm-verdict <review-file>` using the file named
     in its prompt. Keep the XPI, extracted sources, and installed linter unchanged
     until the final report. Do not use the temporary-folder check wrapper for
     this multi-pass review, or combine LLM mode with JSON or `--report-out`.
     Producing the initial prompt does not complete the review.
7. GitHub Actions runs two jobs on pushes, pull requests, and manual workflow runs:
   - the complete `npm run test:review` aggregate, so every check registered in
     `tools/check-review-clean.js` is covered automatically, including FileLink,
     calendar, compose/password, policy, documentation-link, localization, and
     release-consistency checks
   - the Thunderbird webext-linter after installing the current upstream `main`
     package
   Do not duplicate the aggregate's individual scripts in the workflow. Keeping
   one central check list prevents newly added review checks from being
   omitted in CI.
8. Sanity check:
   - add-on installs on Thunderbird ESR 140 through ESR 153
   - button is present in dialog + tab editor by default
   - no console spam in non-debug mode

---

## 15. Troubleshooting

Common symptoms:

- **Button missing in dialog editor**
  - Verify `experiments/ncCalToolbar` is registered in `manifest.json`.
  - Verify `calendar_item_action` + `calendarItemAction` are registered in `manifest.json`.
  - Check `[ncCalToolbar]` logs for calendarItemAction binding/context errors.

- **Wizard opens but writes nothing**
  - Verify `contextId` is present in the wizard URL.
  - Verify `browser.ncCalToolbar.updateCurrent` is available and receives a valid `editorId`.

- **Invitees not added**
  - Invitee sync happens after the event is saved (calendar upsert), not immediately.
  - Check that `X-NCTALK-ADD-USERS` / `X-NCTALK-ADD-GUESTS` are set and persisted.

- **Room deletion fails with 403**
  - Can happen after delegation (moderation transferred). Handle gracefully.

- **FileLink stops before creating a folder**
  - Check the localized minimum-version error and the capabilities request.
  - Nextcloud 32 or newer plus an explicit successful OCS meta result is required.

- **FileLink remains in scanning, checksum calculation, or folder preparation**
  - Bulk candidates are hashed before upload; large sets of small files can spend measurable time in the checksum phase.
  - Check the phase summary and matching Nextcloud DAV requests instead of relying only on byte percentage.

- **FileLink fails with 507**
  - The UI maps server-level and Bulk-part `507` responses to the localized insufficient-storage message.
  - Check user quota, storage capacity, and proxy temporary space.

- **Upload result is lost when the wizard closes**
  - The Port disconnect aborts active work.
  - If the root or share already exists, background cleanup uses the captured cleanup target and generation ID.

- **No external VFS provider appears**
  - Check the tooltip on **Other source** or the disabled VFS settings section. External providers require the backend, valid access with an active assigned Seat in Community or Pro, and an effective `vfs_external_providers_enabled` policy. After enabling discovery, keep the settings open and use **Refresh connections** if the detected provider has not appeared yet, then use **Connect**.
  - Only established, reachable Toolkit connections appear in the Sharing wizard.

- **A VFS connection stops working after changing the Nextcloud account**
  - This is intentional: changing server or canonical user invalidates old grants. Re-authorize the consuming add-on for the new account.

---

## 16. Reviewer constraints (must-read)

Before changing experiments or calendar integration, read:
- `docs/ATN_REVIEW_CHECKLIST_INTERNAL.md`

Key rules:
- Do not modify `experiments/calendar/**`.
- Keep experiments minimal and easy to review.
- No trial-and-error code paths.
- No broad window/tab monitoring; target only required windows via window listeners.
