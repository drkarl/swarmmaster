# Security and privacy

This document describes, for the reference setup and the MVP design:

- the trust zones and the boundaries between them
- the data flows across those boundaries
- every external service the app can reach
- how credentials are handled
- what the local-only and local-inference guarantees actually are
- the identified risks

Evidence labels and path abbreviations (`rs/`, `kt/`) are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels). Upstream's own [`PRIVACY.md`](../../PRIVACY.md) and [`SECURITY.md`](../../SECURITY.md) still apply. This document adds SwarmMaster's analysis on top of them.

## Trust zones and boundaries

```
 ┌──────────── Zone P: the user's phone (screen locked, in a pocket) ────────────┐
 │ Mic ─► Android on-device recogniser (API ≥ 33) ─► Rust voice coordinator       │
 │        (audio never leaves P in Local mode)                                    │
 │ Rust core: host runtimes, submission queue, transcript cache,                  │
 │            app database (host metadata, known hosts, encrypted credentials),   │
 │            Keystore-backed credentials; decrypted SSH key held in RAM          │
 │ TTS (System / Phonon) ─► Bluetooth earbuds (call audio under Telecom)          │
 │ [opt-in only] OpenAI · push relay · RevenueCat · update check · Block Store    │
 └───────────────┬────────────────────────────────────────────────────────────────┘
                 │ B1: SSH (host key pinned, user's credentials)
                 │   carried inside B0: Tailscale WireGuard tunnel (separate app;
                 │   its control plane and relays see metadata, not content)
 ┌───────────────▼─────────── Zone H: the user's computer ────────────────────────┐
 │ sshd ─► Herdr server socket (stream-local, or `hc connect`) ─► agent panes      │
 │ Agents (Claude Code, Codex, …) ─► their own cloud LLM APIs                      │
 └───────────────┬────────────────────────────────────────────────────────────────┘
                 │ B2: agent ─► its LLM provider (out of SwarmMaster's control;
                 ▼     allowed by MVP-02's note)
```

| Boundary | What crosses it | Protection | Who controls it |
|---|---|---|---|
| **B0** Tailscale tunnel | Encrypted packets, plus device metadata seen by Tailscale's coordination server and DERP relays | WireGuard | The user, through a separately installed client. SwarmMaster does not add or configure it |
| **B1** SSH | Credentials during authentication; spoken prompts as **text**; agent replies; terminal bytes; Herdr control; transcript reads; SFTP | SSH encryption and integrity, strict host-key pinning (unknown keys prompt, changed keys are rejected), agent forwarding off by default (SOURCE `rs/ssh/known_hosts.rs:333,380`, `rs/host_profiles.rs:284,356`) | SwarmMaster plus the user's sshd |
| **B2** Agent to LLM provider | Prompts, code, transcripts | The provider's own terms | The agent and the user. Out of scope here |
| Phone egress outside B1 | None in the reference flow. Every other path is opt-in (inventory below) | Defaults, plus the D-08 build profile | SwarmMaster |

**Threat notes:**

- **A compromised host (zone H) can read and inject everything in the session.** It could ask for SSH agent signatures if forwarding were on; it is off by default. SwarmMaster cannot protect against its own host. That is an accepted assumption (DOC-CLAIM `SECURITY.md`).
- **The local voice marker reaches the agent.** Each spoken prompt goes to the agent with a visible marker line, `[Whip local voice <uuid>; tracking metadata]`, which the app uses to match the reply. That line becomes part of the agent's history and, through B2, the provider's (SOURCE `src/lib/localVoicePrompt.ts:2`). It holds a random ID and no personal data.
- **Phone Use.** This upstream feature lets a remote agent use the phone's browser, clipboard, location and sensors, and optionally a Shizuku shell. It is off per agent by default and stays off in the reference setup (DOC-CLAIM README).

## Data flows in the reference scenario

| Data | Created | Stored | Leaves the phone? |
|---|---|---|---|
| Microphone audio | Phone microphone or earbud microphone | Never persisted (`persist: false`). PCM goes to Rust over JNI without passing through JS | **No.** It is handled only by the on-device recogniser (SOURCE `src/services/composerSpeechInput.ts:251`, patch `:172-175`) |
| Recognised prompt text | On-device recogniser | Call transcript (bounded, up to 64 messages), send queue | Yes, over B1 only, as `pane.send_text` plus Enter |
| Agent reply text | Agent on zone H | Transcript cache in the phone's database | Read over B1. Spoken locally through TTS |
| Synthesised speech | System TTS or Phonon on the phone | Not stored | No. Playback uses `ALLOW_CAPTURE_BY_NONE`, so other apps cannot record it (SOURCE `kt/VoiceMediaAudio.kt:54`) |
| Terminal bytes | Host PTY | Offline read-only cache | Read over B1 |
| SSH credentials | The user | Keystore-backed storage (below) | Used only in SSH authentication over B1 |
| Diagnostics | The app | In memory (500 entries); latency records (500) on the device; logcat | No automatic upload. Logcat can be read only through adb or by the system |

## External services and egress inventory

The table lists every destination the app can reach, and what reaching it requires. "Default" means a self-built release with no extra environment variables set. Disposition is the answer to AC-07.8.

| # | Destination | What is sent | Trigger or gate | Default | Disposition in SwarmMaster | Evidence |
|---|---|---|---|---|---|---|
| 1 | The user's SSH hosts | Credentials during auth; terminal I/O; Herdr control; transcripts; SFTP; spoken prompt text | The user adds and connects a host | On (this is the product) | Kept | SOURCE `rs/ssh/`, `rs/host_runtime/` |
| 2 | OpenAI (Realtime, calls, GPT-Live, `/v1/audio/transcriptions`, TTS) | **Microphone audio, transcripts, tool results, global AGENTS.md** | The user saves an API key and picks the OpenAI provider. Global voice always uses OpenAI | Off. The provider defaults to `local` and resets to local when the key is removed | **Hidden** by D-08. **Compiled out** if OD-09 chooses D-16 | SOURCE `src/lib/voiceConversationSettings.ts:35,43-44`, `rs/openai_stt.rs:24`, `crates/voice-call-openai/src/webrtc/api.rs:23`, `rust/Cargo.toml:20,43` |
| 3 | Notify relay `whip-notify.kosumi.dev` (upstream's Cloudflare Worker), then Expo push and FCM | Expo push token and opaque IDs. HPKE-encrypted envelope, **or a plaintext preview (tab, agent, hostname, task title) if E2EE is off, and E2EE defaults to off for new registrations** | Per-host opt-in. FCM also needs `google-services.json` at build time | Off | **Disabled**: D-08 nulls the URL and hides the setup, and defaults E2EE on. Not needed, because live SSH alerts cover the walk (OD-11) | SOURCE `app.config.js:4,64`, `rs/app_core/notifications.rs:510-519`, `src/services/remoteNotifications.ts:110-131,216` |
| 4 | `api.github.com/repos/kosumic/whip/releases/latest` | A plain GET (IP address, user agent) | The user taps "Check for updates", GitHub channel only | Off | **Hidden** by D-08. Repointed or removed in D-14 | SOURCE `src/services/githubReleases.ts:4-15,35` |
| 5 | RevenueCat and Google Play Billing | Anonymous user ID, entitlement metadata | Needs an SDK key and billing turned on. The test key works only in `__DEV__` | Off in a production self-build | **Disabled**: D-08 forces the keys null. The membership UI is removed in D-14 | SOURCE `src/services/revenueCat.ts:45-62`, `src/billing/revenueCatConfiguration.ts`, `app.config.js:68-77` |
| 6 | Feedback worker (`WHIP_FEEDBACK_API_URL`) | Feature-request text, RevenueCat anonymous ID | URL set at build time **and** Developer options on | Off | **Disabled**: D-08 forces it null | SOURCE `src/services/feedbackApi.ts:20-45`, `app.config.js:67` |
| 7 | Hugging Face (`huggingface.co/gradium/phonon-31m-en`, the voices) | GET of the Phonon model, SHA-256 verified | The user taps Download for Phonon | Off (System TTS is the default) | **Kept**. One-time, explicit, no account (OD-06) | SOURCE `crates/phonon-local/src/download.rs:141-172` |
| 8 | Hugging Face Smart Turn ONNX model | Model GET | Only with the `smart-turn` Cargo feature | Off (not compiled in) | Kept off | SOURCE `rs/voice_chat.rs:33-42` |
| 9 | `whip.kosumi.dev/models/…` | Model GET | iOS only | Not applicable | — | SOURCE `crates/phonon-local/src/download.rs:157-160` |
| 10 | Tailcat DERP map `tailcat.dev`, plus DERP relays | WireGuard-encrypted SSH | Per-host Tailcat mode | Off | **Not used**: the reference setup uses the separate Tailscale app | SOURCE `crates/tailcat-client/src/protocol.rs:31` |
| 11 | Google Block Store | AES-GCM credential recovery key | "Back up app data" turned on | Off | Kept off | SOURCE `CredentialVaultModule.kt:104,369-371` |
| 12 | Android Auto Backup and device transfer | App database (host metadata, known hosts, encrypted credential envelopes) | The backup agent runs only when an opt-in file exists. `allowBackup="true"` | Off | Kept off | SOURCE `WhipBackupAgent.kt:29-30`, `res/xml/backup_rules.xml`, `AndroidManifest.xml:36` |
| 13 | Android on-device recogniser | Audio stays on the phone | Local calls and default dictation | On | Kept. Its own network behaviour is the platform's (see below) | SOURCE patch `:172-175`, `rs/composer_dictation/lifecycle/state.rs:589` |
| 14 | Android TextToSpeech (System) | Reply text, to the local engine | Default TTS | On | Kept. Local mode rejects voices that need the network | SOURCE `kt/SpeechPlayback.kt:921-922`, `rs/speech_backend.rs:548-566` |
| 15 | In-app browser and Phone Use | Whatever the user browses, or an opted-in agent browses | User action, or a per-agent toggle | Off until used | Kept. Off in the reference setup | DOC-CLAIM `docs/reverse-control-browser.md` |
| 16 | Google Play services libraries (location, ML Kit barcode, Block Store) | Per feature | Feature use | Off until used | Kept in the APK | SOURCE `android/app/build.gradle` |
| 17 | Host-side installers (`herdr.dev`, `releases.herdr.dev`, `raw.githubusercontent.com/kosumic/whip/…`) | Run **on the host**, not on the phone | The user asks to install Herdr or the push plugin | Off | Not used by SwarmMaster | SOURCE `rs/host_runtime/herdr_setup.rs:21` |

**Not present** (SOURCE `package.json` and grep; CONFIRMED): analytics SDKs, crash reporting (Sentry, Crashlytics, Bugsnag and similar), `expo-updates` OTA, remote config, and any automatic upload of logs or diagnostics. The JS layer has exactly three `fetch` call sites (rows 3, 4 and 6), and no XHR or WebSocket (CONFIRMED by grep).

**Outside the app.** These parts of the repository are not part of the app and none is needed by the MVP:

- `notify-relay/` and `feedback-worker/`, which are Cloudflare Workers
- `whip-notify/`, a host plugin
- `whipair/`, a host QR-enrolment CLI. It calls `ifconfig.me` on the host unless `--advertise-host` is given, so pass that flag if you use it (SOURCE `whipair/src/network.rs:51-60`)
- `site/` and `legal-site/`, which are static sites

## Credential handling

| Item | Storage | Evidence |
|---|---|---|
| Host passwords, private keys, passphrases | `react-native-keychain`, backed by the Android Keystore. Requested as `WHEN_UNLOCKED_THIS_DEVICE_ONLY`, which is an iOS concept; the Android behaviour depends on the library's storage choice | SOURCE `src/services/credentialTransactions.ts:95-111` |
| Global SSH keychain | A Keystore wrapping key with `setUserAuthenticationRequired(true)`, invalidated when a new biometric is enrolled | SOURCE `CredentialVaultModule.kt:424-468` |
| Encrypted credential backup | AES-GCM ciphertext in the app database. Its recovery key goes to Block Store only if the user opts in | SOURCE `CredentialVaultModule.kt:104,343-382` |
| OpenAI API key, notification HPKE keys | Keychain (patched to add a GCM record) | SOURCE `src/services/openAiVoiceCredentials.ts:60-95`, `src/services/remoteNotifications.ts:150-166` |
| In memory | The decrypted SSH private key, never the passphrase, is kept per runtime so reconnects need no new unlock. The configuration is zeroised on drop | SOURCE `rs/host_runtime/connection.rs:35-82` |

**Open device question:** after Android kills the process while the phone is locked, can the app reconnect without the user unlocking? The global keychain path certainly needs authentication. T-DEV-11 answers this (DEVICE-NEEDED).

SwarmMaster changes nothing in credential handling.

## Local-only guarantees

The brief asks this document to separate **configuration guarantees**, which hold unless a setting or a build input changes, from **architectural guarantees**, where no code path exists.

### Local inference (MVP-02)

| Property | Kind | Basis |
|---|---|---|
| A voice call's STT asks for on-device recognition and fails rather than falling back | Architectural within the app: the Local call path has no network STT code | SOURCE patch `:172-175`, `composerSpeechInput.ts:121-123,252` |
| A voice call's TTS is local, and OpenAI TTS is mapped to System in Local mode | Architectural within the Local path: fallbacks only go toward local | SOURCE `rs/speech_backend.rs:116-121,254,548-566` |
| Composer dictation is on-device | Configuration: on-device by default, cloud if the user picks the OpenAI STT provider | SOURCE `rs/composer_dictation/lifecycle/state.rs:589` |
| The platform recogniser and TTS engine never use the network | **Neither.** It is platform behaviour outside the app's control (ASSUMPTION that `createOnDeviceSpeechRecognizer` is offline by contract). T-DEV-02 (airplane mode) and T-DEV-03 (traffic) verify it | — |

### Communication (MVP-07)

| Guarantee | Today (upstream) | With D-08 (MVP) | With D-16 (if OD-09 chooses it) |
|---|---|---|---|
| No telemetry or analytics | Architectural (no SDK) | Same | Same |
| No mandatory relay or account | Configuration (default off) | Configuration, fixed at build time (the relay URL is null) | Same |
| No cloud speech | Configuration (provider defaults to local) | Configuration, fixed at build time (the UI is hidden and `local_only` is forced) | **Architectural** (the OpenAI crates are absent, checked by CI) |
| No automatic local-to-cloud fallback | Architectural (no such code path) | Same | Same |
| Egress only to the SSH host | Configuration | Configuration, plus the static APK check and T-DEV-03 | Stronger configuration. Android cannot restrict a raw socket to one host without a VPN, and Tailscale already occupies the VPN slot |

**Limits that remain in every option** (SOURCE): the app needs the `INTERNET` permission for SSH. Cleartext traffic is allowed app-wide, for the in-app browser on development servers (`res/xml/network_security_config.xml`). The Play services, Expo notifications and RevenueCat libraries ship in the APK even when unused. So even D-16 can guarantee only that the app has no code path to these services. It cannot make the OS block one.

## Logging

- App logs are kept in memory, up to 500 entries, and may include hostnames. SSH latency diagnostics persist on the device, up to 500 records with a host identifier (DOC-CLAIM `PRIVACY.md`).
- Native logcat lines (`__android_log_write`) carry runtime IDs and error text, possibly hostnames, and can be read only through adb or by the system (SOURCE `rs/host_runtime/diagnostics.rs:92-110`). Voice-service logs carry token IDs and device-type numbers, not text (SOURCE `kt/VoiceCallService.kt`).
- **No full log audit has been done.** T-DEV-12 checks for credentials, transcript text and audio. New SwarmMaster code must never log prompt text, reply text, audio or credentials.

## Identified risks

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| S1 | A misheard or nearby "yes" is typed into an approval prompt and approves a sensitive operation | High | D-04 guard. No voice approval path. RIG-03 and T-DEV-14 |
| S2 | D-04 cannot block when the Herdr backend or the agent reports no blocked status | Medium | RIG-03 confirms the owner's agents report it. Listed as a known limit |
| S3 | A user enters an OpenAI key, or turns on push with E2EE off, and content goes to third parties | Medium | D-08 hides both and defaults E2EE on. D-16 if an architectural guarantee is wanted |
| S4 | The platform recogniser or TTS engine uses the network despite the on-device request | Medium | T-DEV-02 airplane-mode test and T-DEV-03 traffic test |
| S5 | Barge-in submits a passer-by's speech as a prompt | Low–medium | Earbud microphone, VAD sensitivity, approvals only on screen |
| S6 | Process death while locked, then the reconnect needs device authentication | Medium (availability) | T-DEV-11, D-09 |
| S7 | Tailscale's own control plane and relays see device metadata | Low | Accepted. The user chose the client |
| S8 | Logcat contains hostnames and error text | Low | Readable only through adb or by the system. Documented |
| S9 | Cleartext allowed app-wide | Low | Not used by SSH. Left unchanged for the MVP |
| S10 | "Accepted" means the Herdr host acknowledged the write, not that the agent read it | Low | The 30 s turn-match deadline reports "sent but turn not identified" (SOURCE `crates/voice-call-local/src/coordinator.rs:7`) |
| S11 | A compromised host reads and injects everything | Accepted | Host-key pinning, agent forwarding off. Out of the app's control |
| S12 | The device-traffic test needs a capture point outside the phone, because Tailscale holds the VPN slot | Low (test logistics) | Per-UID `netstats` plus a host-side or network-edge capture |
| S13 | Shipping upstream's reserved branding in a distributed build | Legal | D-14 before any distribution |

## Repository hygiene

Public SwarmMaster documents and code never contain:

- credentials or keys
- hostnames, IP addresses, tailnet names, usernames or home-directory paths
- device identifiers
- captures that contain any of the above

Device evidence is kept privately, and anything shared is scrubbed first.
