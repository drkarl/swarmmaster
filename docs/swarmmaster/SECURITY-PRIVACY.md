# Security and privacy

This document describes, for the reference setup and the MVP design:

- the trust zones and the boundaries between them
- the data flows across those boundaries
- every external service the app can reach
- the scope and enforcement of local-only mode
- how credentials and signing keys are handled
- the identified risks

It was revised after the owner's round-1 review. Evidence labels and path abbreviations (`rs/`, `kt/`) are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels). Upstream's [`PRIVACY.md`](../../PRIVACY.md) and [`SECURITY.md`](../../SECURITY.md) still apply. This document adds SwarmMaster's analysis on top of them.

## Trust zones and boundaries

```
 ┌──────────── Zone P: the user's phone (screen locked, in a pocket) ────────────┐
 │ Mic ─► Android on-device recogniser (API ≥ 33; platform service, own UID)      │
 │        ─► Rust voice coordinator (audio never leaves P in Local mode)          │
 │ Rust core: host runtimes, submission queue, transcript cache,                  │
 │            app database (host metadata, known hosts, encrypted credentials),   │
 │            Keystore-backed credentials; decrypted SSH key held in RAM          │
 │ TTS (System engine, own UID / Phonon in-app) ─► Bluetooth earbuds              │
 │ [disabled in the local-only profile] OpenAI · push relay · RevenueCat ·        │
 │   update check · feedback · Tailcat · Phone Use · backup/Block Store · QR scan │
 └───────────────┬────────────────────────────────────────────────────────────────┘
                 │ B1: SSH (host key pinned, user's credentials)
                 │   carried inside B0: Tailscale WireGuard tunnel (separate app;
                 │   its control plane and relays see metadata, not content)
 ┌───────────────▼─────────── Zone H: the user's computer ────────────────────────┐
 │ sshd ─► Herdr server socket (stream-local, or `hc connect`) ─► agent panes      │
 │ Agents (Claude Code, Codex, …) ─► their own cloud LLM APIs                      │
 └───────────────┬────────────────────────────────────────────────────────────────┘
                 │ B2: agent ─► its LLM provider (outside SwarmMaster's control;
                 ▼     allowed by MVP-02's note)
```

| Boundary | What crosses it | Protection | Who controls it |
|---|---|---|---|
| **B0** Tailscale tunnel | Encrypted packets. Device metadata is visible to Tailscale's coordination server and DERP relays | WireGuard | The user, through a separately installed client |
| **B1** SSH | Credentials during authentication, spoken prompts as **text**, agent replies, terminal bytes, Herdr control, transcript reads, SFTP | SSH encryption and integrity. Strict host-key pinning: an unknown key prompts the user, a changed key is rejected. Agent forwarding is off by default (SOURCE `rs/ssh/known_hosts.rs:333,380`, `rs/host_profiles.rs:284,356`) | SwarmMaster and the user's sshd |
| **B2** Agent to LLM provider | Prompts, code, transcripts | The provider's terms | The agent and the user. Out of scope |
| Phone egress outside B1 | Only the listed [exceptions](#local-only-mode-scope) | The D-08 profile with service-boundary enforcement, and D-16 if feasible | SwarmMaster |

Threat notes:

- **A compromised host (zone H) can read and inject everything in its sessions.** SwarmMaster cannot defend against its own host. This is accepted (DOC-CLAIM `SECURITY.md`).
- **The voice marker is visible to the agent and its provider.** Each spoken prompt carries a visible marker, `[Whip local voice <uuid>; tracking metadata]`, used for correlation and submission identity. The marker becomes part of the agent's history and, through B2, the provider's (SOURCE `src/lib/localVoicePrompt.ts:2`). It holds a random ID and no personal data.
- **Phone Use is disabled in the local-only profile** (D-08). In other builds it gives a remote agent the phone's browser, clipboard, location and sensors, plus an optional Shizuku shell. There it is off by default for each agent.

## Data flows in the reference scenario

| Data | Created | Stored | Leaves the phone? |
|---|---|---|---|
| Microphone audio | Earbud microphone | Never persisted (`persist: false`). PCM goes to Rust over JNI and never passes through JS | **No.** It is processed only by the on-device recogniser. This is evidenced by T-DEV-03, not by content inspection |
| Recognised prompt text | On-device recogniser | Local voice-call history (with outcome), send queue | Over B1 only, as `pane.send_text` plus Enter, when the submission is admitted |
| Rejected or cancelled utterances | Recogniser | Local voice-call history only (D-03 persistence contract) | **No** |
| Agent reply text | Agent (zone H) | Transcript cache | Read over B1. Spoken locally |
| Synthesised speech | System TTS or Phonon | Not stored | No. Playback uses `ALLOW_CAPTURE_BY_NONE` (SOURCE `kt/VoiceMediaAudio.kt:54`) |
| Terminal bytes | Host PTY | Offline read-only cache | Read over B1 |
| SSH credentials | The user | Keystore-backed storage | Used only for SSH authentication over B1 |
| Diagnostics | The app | In memory (500 entries), on-device latency records (500), logcat | No automatic upload |

## Local-only mode scope

The local-only profile is selected at build time with `SWARMMASTER_LOCAL_ONLY=1` (D-08). No runtime setting can turn it off.

**In scope.** The profile guarantees all of the following, within the limits [stated below](#local-only-guarantees):

1. **Speech processing.** No microphone audio, recognised text or TTS input text goes to any speech service, local or remote, other than the on-device recogniser and the on-device TTS.
2. **SwarmMaster's own communication infrastructure.** It uses none of the following: a relay, push, billing, feedback, an update check, telemetry, Tailcat relays, backup upload or Block Store.
3. **Content.** No transcript, prompt or terminal content goes to any destination except the user's own SSH hosts.

**Explicit exceptions.** These are allowed, and each one is a deliberate act by the user:

| ID | Exception | Why it is allowed | Bounds |
|---|---|---|---|
| E1 | User-started, one-time, hash-verified **model downloads**: Phonon from Hugging Face, Smart Turn if C-3a is used, and OS language packs the user installs in system settings | Models must reach the phone once (OD-06) | Explicit tap only. No content is sent. SHA-256 is verified (SOURCE `crates/phonon-local/src/download.rs:141-172`) |
| E2 | The user's **SSH connections** to hosts they configured, over their independently installed Tailscale client | This is the product | Host-key pinned |
| E3 | **Intentional browsing** in the in-app browser to a URL the user enters | A user action, like any browser | No automatic loads. Phone Use's agent-driven browsing is disabled |

**Outside the app's control.** These are stated openly, not guaranteed. T-DEV-03 tests them:

- The platform speech recogniser and the TTS engine run under their own UIDs. `createOnDeviceSpeechRecognizer` is offline by contract (ASSUMPTION).
- Google Play services and the OS make their own background connections.
- The agent's own traffic from the host (B2).

## External services and egress inventory

"Default" means a self-built release with no extra environment variables. The **disposition** is what happens in the local-only profile (AC-07.8). "Boundary" names the function that refuses (D-08).

| # | Destination | What is sent | Trigger in a full build | Default | Local-only disposition | Evidence |
|---|---|---|---|---|---|---|
| 1 | The user's SSH hosts | Auth, terminal I/O, Herdr control, transcripts, SFTP, prompt text | The user adds a host | On | **Kept** (E2) | SOURCE `rs/ssh/`, `rs/host_runtime/` |
| 2 | OpenAI (Realtime, calls, GPT-Live, STT, TTS, global voice) | **Microphone audio, transcripts, tool results, global AGENTS.md** | A saved key plus the OpenAI provider. Global voice always uses OpenAI | Off | **Removed** if D-16 goes ahead (F-08). Otherwise **disabled at the boundary**: the Rust entry points `openai_stt`, `openai_tts`, `realtime_voice` start, and provider selection in `voice_session.rs` and `speech_backend.rs` | SOURCE `rust/Cargo.toml:20,43`, `rs/openai_stt.rs:24`, `crates/voice-call-openai/src/webrtc/api.rs:23` |
| 3 | Notify relay `whip-notify.kosumi.dev`, then Expo push and FCM | Push token, opaque IDs, an encrypted envelope, or a **plaintext preview if E2EE is off (the default for new registrations)** | Per-host opt-in | Off | **Disabled at the boundary**: `rs/app_core/notifications.rs` refuses registration, the JS token fetch is never called, and the URL is null. E2EE defaults to on in every profile | SOURCE `app.config.js:4,64`, `rs/app_core/notifications.rs:510-519`, `src/services/remoteNotifications.ts:110-131,216` |
| 4 | `api.github.com/repos/kosumic/whip/releases/latest` | A GET (IP, user agent) | "Check for updates" | Off | **Disabled at the boundary**: `src/services/githubReleases.ts` | SOURCE `src/services/githubReleases.ts:4-15,35` |
| 5 | RevenueCat and Play Billing | Anonymous ID, entitlements | An SDK key plus billing on | Off in production | **Disabled at the boundary**: `src/services/revenueCat.ts`. Keys are null | SOURCE `src/services/revenueCat.ts:45-62`, `app.config.js:68-77` |
| 6 | Feedback worker | Request text, anonymous ID | URL set at build time and Developer options on | Off | **Disabled at the boundary**: `src/services/feedbackApi.ts`. URL is null | SOURCE `src/services/feedbackApi.ts:20-45` |
| 7 | Hugging Face (Phonon) | A model GET | The user taps Download | Off | **Exception E1** | SOURCE `crates/phonon-local/src/download.rs:141-172` |
| 8 | Hugging Face (Smart Turn ONNX) | A model GET | `smart-turn` feature | Not compiled | **Exception E1**, only if C-3a is built | SOURCE `rs/voice_chat.rs:33-42` |
| 9 | `whip.kosumi.dev/models/…` | A model GET | iOS only | n/a | — | SOURCE `crates/phonon-local/src/download.rs:157-160` |
| 10 | Tailcat DERP map and relays | WireGuard-encrypted SSH | Per-host Tailcat mode | Off | **Disabled at the boundary**: the host runtime refuses the Tailcat transport, including for persisted host profiles | SOURCE `crates/tailcat-client/src/protocol.rs:31` |
| 11 | Google Block Store | Credential recovery key | "Back up app data" | Off | **Disabled at the boundary**: `CredentialVaultModule` refuses the upload | SOURCE `CredentialVaultModule.kt:104,369-371` |
| 12 | Android Auto Backup and device transfer | App database (metadata, known hosts, encrypted envelopes) | Opt-in file exists. `allowBackup="true"` | Off | **Disabled at the boundary**: `WhipBackupAgent` backs up nothing, and the opt-in is refused | SOURCE `WhipBackupAgent.kt:29-30`, `AndroidManifest.xml:36` |
| 13 | On-device recogniser | Audio stays on the phone | Local calls and default dictation | On | **Kept.** Platform-owned; tested by T-DEV-03 | SOURCE patch `:172-175`, `rs/composer_dictation/lifecycle/state.rs:589` |
| 14 | Android TextToSpeech (System) | Reply text, to the local engine | Default TTS | On | **Kept.** Local mode rejects voices that need the network. Platform-owned; tested by T-DEV-03 | SOURCE `kt/SpeechPlayback.kt:921-922`, `rs/speech_backend.rs:548-566` |
| 15 | Phone Use (reverse control: browser control, clipboard, location, sensors, Shizuku) | Whatever the agent requests | Per-agent toggle | Off | **Disabled at the boundary**: the agent launch is refused and the reverse-control server never starts (`rs/reverse_control/`) | DOC-CLAIM README |
| 16 | In-app browser, user-driven | Whatever the user browses | A user action | Off until used | **Exception E3** | DOC-CLAIM `docs/reverse-control-browser.md` |
| 17 | Play services: ML Kit barcode (QR pairing), location | Per feature | Feature use | Off until used | **Disabled at the boundary**: the QR scanner entry is refused (manual key setup remains), and location is reachable only through Phone Use. Play services' own background traffic is outside the app's control | SOURCE `android/app/build.gradle` |
| 18 | Host-side installers (`herdr.dev`, `releases.herdr.dev`, `raw.githubusercontent.com/kosumic/whip/…`) | Run **on the host** | The user asks to install | Off | Not used | SOURCE `rs/host_runtime/herdr_setup.rs:21` |

**Not present** (SOURCE `package.json` and grep; CONFIRMED):

- no analytics SDK
- no crash reporting
- no OTA update mechanism
- no remote config
- no automatic log upload

In JavaScript there are exactly three `fetch` call sites (rows 3, 4 and 6) and no XHR or WebSocket use. INSP-06 re-runs this search for every change.

**Outside the app.** `notify-relay/`, `feedback-worker/`, `whip-notify/`, `whipair/`, `site/` and `legal-site/` are not app code, and the MVP needs none of them. If you use `whipair`, pass `--advertise-host`: without it, the tool calls `ifconfig.me` from the host (SOURCE `whipair/src/network.rs:51-60`).

## Credential handling

| Item | Storage | Evidence |
|---|---|---|
| Host passwords, private keys, passphrases | `react-native-keychain`, backed by the Android Keystore. It requests `WHEN_UNLOCKED_THIS_DEVICE_ONLY`, an iOS concept; on Android the behaviour depends on the library | SOURCE `src/services/credentialTransactions.ts:95-111` |
| Global SSH keychain | Keystore wrapping key with `setUserAuthenticationRequired(true)`, invalidated when a new biometric is enrolled | SOURCE `CredentialVaultModule.kt:424-468` |
| Encrypted credential backup | AES-GCM ciphertext in the app database. The recovery key goes to Block Store only if the user opts in, and the local-only profile refuses that | SOURCE `CredentialVaultModule.kt:104,343-382` |
| OpenAI key, notification HPKE keys | Keychain. Not used in the local-only profile | SOURCE `src/services/openAiVoiceCredentials.ts:60-95` |
| In memory | The decrypted SSH key is kept per runtime so reconnects work. The config is zeroised on drop | SOURCE `rs/host_runtime/connection.rs:35-82` |

**Test credentials** (phase 1, E-03):

- The phone gets a **dedicated SSH key pair**, authorised only for the account the tests use. It can be revoked on the host and is never reused elsewhere.
- Builds signed with the public preview key get a **separate throw-away key**, authorised only on the test rig.

**Open device question:** after the process dies while the phone is locked, can the app reconnect without the user unlocking? The global keychain path needs authentication. T-DEV-11 answers this.

## Storage policy

Storing conversation text is intended: the local voice-call history, the transcript cache and the send queue exist so that the user can see and recover the conversation (D-03 [persistence contract](MVP-DESIGN.md#persistence-contract)). The policy therefore separates **permitted** from **prohibited** storage, rather than forbidding text everywhere. It applies to every SwarmMaster build, and the backup rows apply to the local-only profile.

| Data | Permitted | Prohibited | Verified by |
|---|---|---|---|
| SSH credentials (passwords, private keys, passphrases) | Keystore-backed protected storage only | Plaintext anywhere: app database, other app files, shared preferences, logs, diagnostics exports, backups | T-DEV-12, AC-01.6 |
| Conversation text (prompts, replies, notices, terminal text) | The designated app-private stores: local voice-call history, transcript cache, offline terminal cache, send queue | Diagnostic logs: the in-memory app log, logcat, exported diagnostics. Any other file. **Backups in the local-only profile** (backup is disabled there, D-08) | T-DEV-12, AC-07.6 |
| Microphone audio | Transient memory buffers during capture | Any persistent file or cache | INSP-02, T-DEV-12, AC-02.6 |
| Hostnames, ports, runtime IDs, error text | App database, logs (documented under [Logging](#logging)) | Exported off the device automatically | INSP-06 |

**At rest.** The designated stores are app-private files. They are protected by Android's sandbox and file-based encryption while the device is locked, not by a SwarmMaster-specific encryption layer (platform behaviour, ASSUMPTION for the OEM build). Encrypting transcripts with a separate key is not part of the MVP.

## Signing keys

Android trusts app updates by signing-key identity. A key anyone can download lets anyone ship an "update" that inherits the app's data, including stored credentials. Android's documentation describes debug certificates as insecure by design. So (D-17, AC-07.12):

- Any build that will hold real credentials, or connect to the owner's real hosts, is signed with an **owner-controlled key**:
  - Generate it with `keytool`.
  - Keep it outside the repository, with owner-only file permissions.
  - Keep the passwords in the owner's password manager.
  - Keep an offline encrypted backup.
- The build reads the key through `WHIP_UPLOAD_KEYSTORE_PROPERTIES` or the default properties file in the user's config directory (SOURCE `android/app/build.gradle:97-101`). `.gitignore` already excludes keystores and properties files.
- **Losing the key** means the app cannot be updated in place. A reinstall erases its data. That is why the backup matters.
- **Public preview signing** is only for isolated tests, with disposable credentials and test infrastructure.
- INSP-08 checks that the installed certificate is the owner's, and that no signing material is in the repository.

## Local-only guarantees

The brief asks to keep **configuration guarantees** apart from **architectural guarantees**:

- A configuration guarantee holds unless a setting or a build input changes.
- An architectural guarantee means no code path exists.

This revision adds a middle level, **enforced build-time configuration**: the code still exists, but every service boundary refuses unless the build was made without the profile.

### Local inference (MVP-02)

| Property | Kind | Basis |
|---|---|---|
| Voice-call STT asks for on-device recognition and fails rather than falling back | Architectural within the app: no network STT code exists on the Local call path | SOURCE patch `:172-175`, `composerSpeechInput.ts:121-123,252` |
| Voice-call TTS is local. OpenAI TTS is mapped to System in Local mode | Architectural within the Local path | SOURCE `rs/speech_backend.rs:116-121,254,548-566` |
| Composer dictation is on-device | Default configuration in a full build. **Enforced** in the profile, because OpenAI STT refuses at the boundary, and **architectural** with D-16 | SOURCE `rs/composer_dictation/lifecycle/state.rs:589` |
| The platform recogniser and TTS engine do not use the network | **Neither.** Platform-owned. T-DEV-02 shows offline function. T-DEV-03 shows no egress by destination and timing. These are **separate claims** | — |

### Communication (MVP-07)

| Guarantee | Upstream today | D-08 profile (MVP) | Plus D-16 (MVP objective, if F-08 goes ahead) |
|---|---|---|---|
| No telemetry or analytics | Architectural (no SDK) | Same | Same |
| No mandatory relay or account | Configuration (default off) | **Enforced**: boundary refusal, null URL | Same |
| No cloud speech | Configuration (provider default) | **Enforced**: boundary refusal, including with persisted keys | **Architectural**: crates absent, checked by `cargo tree` and an APK string check |
| No automatic local-to-cloud fallback | Architectural | Same | Same |
| No Tailcat relay, no Phone Use, no backup or Block Store, no QR scanner | Configuration (opt-in) | **Enforced** | Same |
| Egress only to the SSH host and the exceptions E1 to E3 | Configuration | Enforced, then verified by T-DEV-03 and T-DEV-16 | Stronger. Still not OS-enforced |

**Limits common to every option** (SOURCE):

- `INTERNET` is required for SSH.
- Cleartext traffic is allowed app-wide (`res/xml/network_security_config.xml`).
- The Play services and Expo notification libraries ship in the APK.
- Android cannot restrict an app's sockets to one host without a VPN, and Tailscale occupies the VPN slot.

So even D-16 can only guarantee that there is no code path. The OS does not block anything.

## Logging

- App logs live in memory (500 entries) and may contain hostnames. SSH latency diagnostics are kept on the device (500 records) (DOC-CLAIM `PRIVACY.md`).
- Native logcat lines carry runtime IDs and error text, possibly hostnames. Only adb or the system can read them (SOURCE `rs/host_runtime/diagnostics.rs:92-110`). Voice-service logs carry token IDs and device-type numbers, not text (SOURCE `kt/VoiceCallService.kt`).
- New SwarmMaster code never logs prompt text, reply text, audio or credentials, as the [storage policy](#storage-policy) prohibits. T-DEV-12 checks this with canary strings.

## Identified risks

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| S1 | A misheard or nearby "yes" is typed into an approval prompt | High | D-04 refuses on known-blocked, unknown and stale status and when a live prompt is visible, checked at admission, before insertion and before Enter. There is no voice approval path. **Residual:** two race windows remain, because `pane.send_text` has no precondition (SOURCE `crates/herdr-protocol/src/control_schema.rs:484-487`). In W1, a prompt that appears before the text arrives receives the characters, and a single character can select an option. In W2, a prompt that appears before Enter arrives receives the Enter. Each window is the state-propagation delay (PT-19) plus the check-to-effect delay (PT-20), measured separately on disposable, non-destructive test agents. The residual risk is **not accepted** until it has been measured (OD-19). A full fix needs a conditional submission in Herdr, evaluated at execution ([D-04 proposal](MVP-DESIGN.md#upstream-proposal-conditional-submission-in-herdr)) |
| S2 | A prompt mechanism that reports neither `Blocked` nor a recognisable live prompt | Medium–high | B-08 inventories every mechanism the owner uses. Voice submission is **prohibited** for any agent kind not on the coverage allowlist, and an agent kind with an unprotected mechanism stays off it. Unknown and stale states fail closed. A mechanism nobody has seen yet, in an allowed agent kind, is part of the OD-19 residual |
| S3 | Content reaches third parties through optional cloud features | Medium today, low with the profile | D-08 enforces refusal at the boundaries, including for persisted settings (T-DEV-16). D-16 removes the cloud code |
| S4 | The platform recogniser or TTS engine uses the network | Medium | T-DEV-03, with all UIDs and a controlled network. Outside the app's control. Stated openly |
| S5 | Barge-in submits a passer-by's speech | Low–medium | Earbud microphone, VAD sensitivity, PT-09. Approvals happen only on screen |
| S6 | The process dies while locked and the reconnect needs device authentication | Medium (availability) | T-DEV-11, D-09 |
| S7 | Tailscale sees device metadata | Low | Accepted. The user chose the client |
| S8 | Logcat contains hostnames and error text | Low | Readable only through adb or the system. Documented |
| S9 | Cleartext traffic allowed app-wide | Low | SSH does not use it. Unchanged for the MVP |
| S10 | Transport acknowledgement (`Accepted`) means Herdr accepted the write, not that the agent consumed the text. The agent may crash or discard the input | Low | D-03 separates the two: `confirmed` only when the marker is observed in the agent's history, otherwise `acknowledged-unconfirmed`, reported and never resent. AC-06.4 requires transcript presence of at most one for unconfirmed submissions, and checks at-most-once dispatch from the rig's write log, not from the transcript |
| S11 | A compromised host | Accepted | Host-key pinning. Agent forwarding off |
| S12 | The egress test cannot inspect TLS content | Low (method) | Proof by destination and timing across all UIDs on a controlled network, with the limitation stated |
| S13 | Upstream's reserved branding shipped in a distributed build | Legal | D-14 before any distribution |
| S14 | A test build signed with a public key holds real credentials, so a malicious "update" could take them over | High, removed by design | D-17, AC-07.12, INSP-08. Disposable credentials only with preview builds |
| S15 | Loss of the owner's signing key | Medium (availability) | Offline encrypted backup of the keystore (D-17) |

## Repository hygiene

Public SwarmMaster documents and code never contain:

- credentials, keys or signing material
- hostnames, IP addresses, tailnet names, usernames or home-directory paths
- device identifiers
- captures that contain any of the above

Device evidence is kept privately and scrubbed before it is shared.
