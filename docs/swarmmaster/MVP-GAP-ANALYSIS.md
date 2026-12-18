# MVP gap analysis

This document compares upstream Whip at baseline `83363c40` against each MVP requirement in [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md). The evidence labels (CONFIRMED, SOURCE, DOC-CLAIM, ASSUMPTION, DEVICE-NEEDED) are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels). The path abbreviations `rs/` and `kt/` are defined there as well.

## Status vocabulary

| Status | Meaning |
|---|---|
| **PRESENT** | Upstream implements this in source. It still needs verification, so it is **not** satisfied yet |
| **PARTIAL** | Upstream covers part of the requirement. A gap remains |
| **GAP** | Missing or contradicted in source |
| **UNKNOWN** | Cannot be decided without a device test or an owner decision |

**No acceptance criterion counts as met today.** No test has run on a phone yet. A criterion moves to met only when its acceptance verification in the [traceability matrix](MVP-TEST-PLAN.md#traceability-matrix) passes. Phase 2 baseline observations (`B-nn`) supply evidence for or against a gap. They never meet a criterion. This analysis was revised after the owner's round-1 review: see [Owner review round 1 changes](#owner-review-round-1-changes).

## Summary

| Req | Status | Main evidence | Gaps |
|---|---|---|---|
| MVP-01 | PRESENT | SSH, Herdr Core and delivery tests pass (CONFIRMED). Nothing tried against the owner's own Herdr yet | none in source. Device check needed |
| MVP-02 | PRESENT | Local STT and TTS only, with no network fallback (SOURCE) | none in source. Recogniser and offline check on the device |
| MVP-03 | PARTIAL | VAD, turn handling and barge-in present and unit-tested (CONFIRMED) | GAP-01 silence fixed at 800 ms; GAP-17 thinking pauses exceed any usable fixed silence; GAP-16 hands-free barge-in depends on the device; GAP-04 no audible error or reconnect cue; GAP-12 shake-to-stop |
| MVP-04 | UNKNOWN / GAP | Bluetooth microphone routing exists only through Telecom (SOURCE) | GAP-08 build channel; GAP-06 earbud drop ends the call; GAP-07 focus loss; GAP-15 incoming call |
| MVP-05 | PRESENT, unverified | Foreground service, wake lock, Headless JS task (SOURCE) | GAP-09 no OEM battery handling. Locked-screen reliability is DEVICE-NEEDED |
| MVP-06 | PARTIAL | Reconnect and delivery safety are strong (CONFIRMED) | GAP-03 call fails after 30 s unbound; GAP-04 cues; GAP-10 no network-change trigger |
| MVP-07 | PARTIAL | Local by default. No telemetry SDK (SOURCE) | GAP-11 local-only is a configuration guarantee only; GAP-19 test-build signing and package identity |
| MVP-08 | PRESENT | Key encoder and IME tests pass (CONFIRMED) | none in source. Physical keyboard check needed |
| MVP-09 | PARTIAL | Speech filtering present (SOURCE, CONFIRMED by tests) | GAP-05 unsolicited output never spoken in a call; GAP-02 no approval guard; GAP-18 the protocol cannot make the guard atomic; GAP-13 concurrent input |
| MVP-10 | PRESENT | One pane and one session ID across voice, chat and terminal (SOURCE) | none in source. Device check needed |

---

## Per-requirement analysis

### MVP-01 Preserve existing functionality: PRESENT

| AC | Finding | Evidence |
|---|---|---|
| AC-01.1 | Russh client with strict host keys. An unknown key prompts the user and a changed key is rejected | SOURCE `rs/ssh/known_hosts.rs:333,380`. The live OpenSSH matrix passes (CONFIRMED) |
| AC-01.2 | Legacy Herdr (protocols 17 to 22) and Herdr Core. New hosts default to Legacy | SOURCE `crates/herdr-protocol`, DOC-CLAIM `docs/herdr-core.md:3-5`. Herdr Core 0.1.16 test passes (CONFIRMED). No hermetic fixture exists for Legacy Herdr (ASSUMPTION). The owner's backend is OD-03 |
| AC-01.3 to 01.5 | Chat View for claude, codex, opencode, pi and agy. Terminal through xterm.js | SOURCE `rs/chat_capabilities.rs:30-34`. Rendering on a phone is DEVICE-NEEDED |
| AC-01.6 | Credentials are Keystore-backed. The global keychain needs device authentication | SOURCE `src/services/credentialTransactions.ts:95-111`, `CredentialVaultModule.kt:424-468` |
| AC-01.7 | Tier 0 gates are all green on the baseline | CONFIRMED (see [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#automated-test-health-at-baseline-confirmed)) |

Nothing needs replacing. `herdr-protocol`, `ssh/` and `host_runtime/` stay untouched apart from the targeted voice hooks in [MVP-DESIGN.md](MVP-DESIGN.md).

### MVP-02 Fully on-device speech processing: PRESENT

| AC | Finding | Evidence |
|---|---|---|
| AC-02.1, 02.6 | The Local call path has no network audio call. Capture is not persisted (`persist: false`). PCM reaches Rust over JNI without going through JS | SOURCE `src/services/composerSpeechInput.ts:251`; DOC-CLAIM `docs/audio-ingress.md:3-8`. Traffic proof is DEVICE-NEEDED |
| AC-02.2 | Offline operation is plausible, but only with an offline language pack for the recogniser and, if Phonon is used, its model already downloaded | DEVICE-NEEDED |
| AC-02.3 | No key, account or server is needed for Local voice | SOURCE `src/lib/voiceConversationSettings.ts:35` (defaults `provider: 'local'`, `sttProvider: 'local'`) |
| AC-02.4 | Local calls always request on-device recognition. Below Android 13 the request throws, and when `supportsOnDeviceRecognition` is false the call refuses to start. There is no network fallback | SOURCE `patches/expo-speech-recognition+58.0.1.patch:172-175`, `composerSpeechInput.ts:121-123,252` |
| AC-02.5 | No measurements exist for the Snapdragon 8 Gen 2. Upstream profiles cover a Pixel 9 Pro only: Phonon first audio in 0.56 to 0.59 s warm, 1.81 to 1.89 times real time, peak PSS about 255 to 278 MB | DOC-CLAIM `docs/speech-playback.md:502-518`; DEVICE-NEEDED |

**Biggest risk:** the reference phone may lack an on-device recogniser that accepts `EXTRA_AUDIO_SOURCE` segmented sessions. Whip depends on those for continuous capture. On non-Pixel phones the recogniser behind `createOnDeviceSpeechRecognizer` is whatever the manufacturer configured. If B-02 shows this, the fallback is an app-bundled streaming recogniser. That would be a large change and is not designed here (see [MVP-DESIGN.md](MVP-DESIGN.md#contingency-designs)).

### MVP-03 Natural conversational voice mode: PARTIAL

| AC | Finding | Evidence |
|---|---|---|
| AC-03.1 | Earshot VAD, 16 ms frames, onset after 4 voiced frames. Sensitivity 0 to 100 | SOURCE `crates/voice-call-local/src/input.rs:3-10,74-113`; CONFIRMED tests |
| AC-03.2 | End of turn after 800 ms of silence. Submission happens only when the recogniser returns non-empty text. Each turn is sent once | SOURCE `input.rs:5`, `lib.rs:206-211,257-279`; CONFIRMED test `onset_and_eight_hundred_ms_silence_define_one_utterance` |
| AC-03.3 | Reply sentences stream to TTS. Listening resumes once both generation and playback have drained | SOURCE `lib.rs:354-370`, `coordinator.rs` |
| **AC-03.4** | **GAP-01.** `VAD_PAUSE_SAMPLES` is a compile-time constant. Settings expose only VAD sensitivity. Only the cloud Realtime mode has `silence_duration_ms` | SOURCE `input.rs:5` (verified at baseline), `src/lib/voiceConversationSettings.ts`; CONFIRMED by grep |
| **AC-03.5, 03.11** | At 800 ms, thinking pauses will often split a turn. The second half then arrives as a barge-in and becomes its own prompt. **GAP-17:** deliberate thinking pauses of 2 to 10 s (PT-11) are longer than D-02's 3 s maximum. A fixed silence long enough to cover them would add the same delay to every turn (PT-02). Only a completion-aware end of turn (Smart Turn, C-3a, compiled out upstream) or an interaction change (C-3b) can cover both | SOURCE `input.rs:5`, `rust/Cargo.toml:14` (`smart-turn` feature); ASSUMPTION on pause lengths; B-06 measures them |
| **AC-03.6** | Barge-in needs 256 ms of strong VAD evidence plus recognised words within 2 s. **GAP-16:** barge-in monitoring is enabled only when `AcousticEchoCanceler.isAvailable()` returns true, whatever the audio route. Otherwise only the Skip button remains, and Skip needs a touch, which breaks hands-free use. Whether the OnePlus candidate reports a canceller, and how reliable barge-in is through earbuds, is unknown. Contingency C-5. Tested in phase 2 (B-04), not at acceptance | SOURCE `input.rs:8-10,83-94`, `src/services/composerSpeechInput.ts:117-120`, patch `:139` (verified in this revision); DEVICE-NEEDED |
| AC-03.7 | `VOICE_COMMUNICATION` capture with `AcousticEchoCanceler`, plus a Rust text echo guard covering the last 4 chunks and a 2 s tail | SOURCE `crates/voice-call-local/src/echo.rs:7-8,64-79`, patch `:51,62-67`; DEVICE-NEEDED |
| **AC-03.8** | Visual states are present. **GAP-04:** a Local call has no audible "reconnecting" or "error" cue. The bundled cues are only a ready chime, a closed chime, fillers and the spoken "Muted" and "Unmuted". The notification's "reconnecting" text is driven only by the OpenAI Realtime path | SOURCE `kt/VoiceCallService.kt:189,305-310`, the only caller being `kt/RealtimeVoice.kt`; `src/services/voiceCallSounds.ts` |
| AC-03.9 | A call starts only from a foreground tap and ends by hang-up, the notification action, or the headset in Telecom mode | SOURCE `kt/VoiceCallService.kt:84-88,183-196,312-327` |
| AC-03.10 | Present by design | DEVICE-NEEDED |

**GAP-12, conditional.** Shake-to-stop stays registered for the whole call. The detector triggers on two impulses above 2.7 g between 120 and 700 ms apart (SOURCE `kt/SpeechShakeDetector.kt:6-9`). It is registered whenever a speech session starts, and is not gated on `VoiceCallService.active` (SOURCE `kt/SpeechPlayback.kt:660-674`). Heel strikes with the phone in a thigh pocket could plausibly trigger it and silently skip replies (ASSUMPTION; T-DEV-08 decides).

### MVP-04 Bluetooth audio: UNKNOWN / GAP. Highest device risk

| AC | Finding | Evidence |
|---|---|---|
| **AC-04.1** | **GAP-08 (build).** Only the Telecom build can route capture to the earbud microphone. There, the phone enters communication mode, capture switches to `VOICE_COMMUNICATION`, and Telecom picks the Bluetooth endpoint. The media fallback has no capture routing at all, so it would record from the phone's own microphone inside a pocket | SOURCE `android/app/build.gradle:108-109`, `kt/VoiceMediaAudio.kt:49-81`; CONFIRMED grep (no `setCommunicationDevice` or `startBluetoothSco`). That Telecom selects the headset microphone is DOC-CLAIM `docs/android-core-telecom.md` and DEVICE-NEEDED |
| AC-04.2 | Output follows the selected endpoint in both builds: A2DP in media mode, HFP or LE call audio under Telecom | SOURCE `kt/VoiceMediaAudio.kt:60-75`, `kt/VoiceCallService.kt:366-384` |
| AC-04.3 | The app never falls back to the speaker silently | SOURCE `kt/VoiceTelecomCall.kt:208`, `kt/VoiceCallService.kt` |
| **AC-04.4** | **GAP-06.** If the earbuds disconnect, the call ends at once in both builds ("The private audio output was disconnected. Start a new call to use the speaker."). Restarting needs the screen. That is safe, but it is not graceful on a walk | SOURCE `kt/VoiceTelecomCall.kt:113-115,122-124,208` |
| **AC-04.5** | **GAP-07, media build only.** A transient or ducking focus loss ends a Local call: `SUSPEND -> … else finish(session, "Voice audio was interrupted. Start a new call.")`. Only OpenAI Realtime suspends and resumes. Under Telecom, focus belongs to Telecom and this path is bypassed. Whether Telecom survives a navigation prompt is DEVICE-NEEDED | SOURCE `kt/VoiceCallService.kt:155-161` (verified at baseline) |
| AC-04.5 | **GAP-15.** Under Telecom, an incoming cellular call ends the voice call, because hold is rejected | SOURCE `kt/VoiceTelecomCall.kt:94-96` |
| AC-04.7 | No custom noise suppression. The platform communication source and the headset's own DSP are used | SOURCE |

Bluetooth profile note (ASSUMPTION; DEVICE-NEEDED): HFP with CVSD carries 8 kHz narrowband audio and noticeably lowers recognition accuracy. mSBC (16 kHz) or LE Audio (LC3) is preferable. For the whole call the earbuds stay in call mode, so TTS sounds like phone-call audio.

### MVP-05 Background and screen-locked operation: PRESENT by design, unverified

| AC | Finding | Evidence |
|---|---|---|
| AC-05.1 | Foreground service (microphone and mediaPlayback, plus phoneCall under Telecom). `PARTIAL_WAKE_LOCK` for the call. A Headless JS task keeps JS timers alive. **Upstream's own warning:** "microphone start/stop/cancel and speech startup effects require JS scheduling. This migration does not establish reliable Expo recognition while JS is suspended." The recogniser restarts through JS on every turn | SOURCE `kt/VoiceCallService.kt:136,194-196,321-322`; DOC-CLAIM `docs/voice-chat.md:163-170` (verified at baseline). **DEVICE-NEEDED. This is the most important single test** |
| AC-05.2 | The call survives tab and app switches | DOC-CLAIM `docs/voice-chat.md:135-137`; DEVICE-NEEDED |
| AC-05.3 | CallStyle ongoing notification with mute and hang-up | SOURCE `kt/VoiceCallService.kt:181-197` |
| AC-05.4 | `start()` checks `RECORD_AUDIO` and API 33+, and is called from the UI. That fits Android 14's while-in-use microphone rule | SOURCE `kt/VoiceCallService.kt:312-327` |
| **AC-05.5** | **GAP-09.** No code or documentation deals with battery optimisation, Doze or OEM app killers | CONFIRMED by grep (no hits for `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` or `isIgnoringBatteryOptimizations`). OEM behaviour is DEVICE-NEEDED (OD-01) |

Other points:

- The call uses `START_NOT_STICKY`. Process death ends it, and an ended call cannot restart hands-free (SOURCE; DOC-CLAIM `docs/voice-chat.md:427-429`).
- `promote()` re-calls `startForeground` on mute and Telecom transitions without a try/catch on the mute path. Low risk while locked on Android 14+ (SOURCE `kt/VoiceCallService.kt:309,352,363`; T-DEV-08).

### MVP-06 Connectivity and session continuity: PARTIAL

| AC | Finding | Evidence |
|---|---|---|
| AC-06.1 | SSH reconnects automatically and indefinitely: a fast phase, then a persistent one. Herdr sessions live on the host and survive phone disconnects | SOURCE `rs/host_runtime.rs:100-104`, `rs/host_runtime/connection.rs:449-530,621-714`; CONFIRMED upstream tests `reconnect_policy_enters_persistent_phase_after_fast_attempts` and others |
| **AC-06.1, 06.7** | **GAP-03.** A Local call fails for good if the agent transcript stays Loading or Stale for 30 s (`BINDING_TIMEOUT`). It also fails at once on a non-initial `Unavailable`, and on any Failed or Ambiguous voice turn ("The voice message could not be delivered reliably…"). A later reconnect does not revive the call | SOURCE `crates/voice-call-local/src/coordinator.rs:5` (verified at baseline), `rs/voice_chat/transcript.rs:124-140`, `rs/voice_chat/coordinator.rs:293-327`. **CONFIRMED** by a scratch test on a copy of the crate: after exactly 30,000 ms the call reaches `Stage::Failed` and rebinding does not recover it |
| **AC-06.2** | **GAP-10, conditional.** The only `ConnectivityManager` network callback belongs to Tailcat mode. Plain SSH, including SSH through the separate Tailscale app, notices a dead link only through health probes (3 × 15 s, so about 30 to 45 s) or keepalive (45 to 60 s). Inside Tailscale the tunnel address stays the same across Wi-Fi and mobile data, so the TCP session may survive the switch with only a stall | SOURCE `packages/react-native-whip-ssh/android/src/main/java/com/whipssh/TailcatNetworkMonitoring.kt:22-44`, `rs/ssh/tailcat/network.rs:42-60`, `rs/host_runtime/monitoring.rs`. Whether the session survives roaming is ASSUMPTION; T-DEV-09 decides |
| AC-06.3 | A call is pinned to the pane and the agent session ID. It refuses to send if the session changes | SOURCE `rs/host_runtime/local_voice.rs:113-146` |
| AC-06.5 | **Upstream base is sound.** Unsent sends retry a bounded number of times. Ambiguous sends are never replayed and tell the user to inspect the terminal. State-changing Herdr requests use `HerdrRequestReplay::Never`. Undispatched voice prompts are dropped when a call fails. Dispatch, match and playback each have their own deadline (30 s, 30 s, 60 s) and their own honest error | SOURCE `rs/terminal_submissions.rs`, `rs/host_runtime/submissions.rs:126-133`, `connection.rs:840-869,1006-1056`; CONFIRMED by 106 upstream delivery and reconnect tests. The audible part of AC-06.5 falls under GAP-04 |
| AC-06.4, 06.8 to 06.10 | **New design obligation, not an upstream gap.** Upstream drops undispatched prompts only when the call **ends**. Once D-03 keeps the call alive through an outage, a stale undispatched prompt could be sent after reconnecting unless the design cancels it. D-03 therefore defines a delivery-state table, dispatch epochs and invariants I1 to I7. Upstream's `Accepted` receipt is a transport acknowledgement, not proof that the agent consumed the text, so D-03 separates `confirmed` from `acknowledged-unconfirmed`. Keeping the call alive also means several recovery conditions can overlap (connectivity, an uncertain submission, the headset, audio focus). D-03 composes them as independent suspension reasons. Tests compare per-submission identities, not counts, and check at-most-once on a write log | SOURCE `rs/voice_chat/coordinator.rs:316-327` (`cancel_voice` on call error) |
| AC-06.6 | **GAP-04** (see MVP-03) | SOURCE |

### MVP-07 Privacy and local-only mode: PARTIAL

The inventory of every egress path is in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#external-services-and-egress-inventory).

| AC | Finding | Evidence |
|---|---|---|
| AC-07.1 | Fallbacks only go from cloud to local (OpenAI to System), never from local to cloud | SOURCE `rs/speech_backend.rs:116-121,254,548-566` |
| AC-07.2 | No relay or account is needed. Push is per-host opt-in | SOURCE `rs/app_core/notifications.rs:510-519` |
| AC-07.3 | Nothing leaves the device without the user turning on an optional feature | SOURCE; DEVICE-NEEDED for the traffic proof |
| AC-07.4 | No analytics, crash-reporting, OTA or remote-config SDK | SOURCE `package.json`; CONFIRMED by grep |
| AC-07.5 | Local voice fails visibly with no cloud fallback | SOURCE |
| AC-07.6 | Credentials are Keystore-backed. App logs are in memory (500 entries) and may contain hostnames. Logcat lines carry runtime IDs and error text | SOURCE `rs/host_runtime/diagnostics.rs:92-110`; DOC-CLAIM `PRIVACY.md`. A full log audit has not been done (T-DEV-12). Conversation text is intentionally stored in the history and cache stores, so the requirement is a permitted/prohibited storage policy, not "no text anywhere" |
| **AC-07.7, 07.8, 07.10, 07.11** | **GAP-11.** Local-only is a **configuration** guarantee only. The OpenAI clients are unconditional dependencies of the core crate. Global voice is OpenAI-only and reachable from the UI. The push relay URL defaults to upstream's server. Notification end-to-end encryption defaults to off for new registrations. The update check queries `kosumic/whip`. INTERNET is granted and cleartext traffic is allowed app-wide. Hiding settings in the UI would not stop features already configured or invoked directly. Hence D-08 enforces refusal at the service boundaries, and D-16 is promoted subject to F-08. Coupling is CONFIRMED by grep: 16 shared files outside the dedicated OpenAI modules reference them | SOURCE `packages/react-native-whip-ssh/rust/Cargo.toml:20,43` (verified at baseline), `app.config.js:4` (verified), `rs/app_core/notifications.rs`, `res/xml/network_security_config.xml` |

**Reconciled: composer dictation outside a call.** Workstream A recorded this as UNKNOWN. Workstream D cited `docs/voice-input.md:28` ("platform speech service, which may use the network"). The source settles it. Dictation requests on-device recognition whenever `local_only` is set or the STT provider is Local, and Local is the default (SOURCE `rs/composer_dictation/lifecycle/state.rs:589`, verified at baseline; `voiceConversationSettings.ts:35,44`). The doc sentence describes the platform service in general. What the platform recogniser itself does on the network is outside the app's control (ASSUMPTION). T-DEV-03 measures it.

### MVP-08 Physical keyboard and visual interaction: PRESENT

| AC | Finding | Evidence |
|---|---|---|
| AC-08.1 to 08.3 | One encoder handles Enter, Tab, Shift-Tab, Esc, Backspace, Delete and arrows with Shift, Alt and Ctrl masks, Ctrl-C to `\u0003`, the Alt prefix and Kitty keyboard mode. There is a modifier rail with one-shot and locked Ctrl and Alt | SOURCE `TerminalKeyEncoder.kt:6-29`; CONFIRMED 37 + 59 JVM tests, including `TerminalKeyEncoderTest` |
| AC-08.4 | Under Telecom, volume keys go to the call stream during a call. Physical-keyboard shortcuts should be unaffected | DOC-CLAIM `docs/android-core-telecom.md:105-106`; DEVICE-NEEDED |
| AC-08.5 | No change is proposed | — |

### MVP-09 Agent response and notification handling: PARTIAL

| AC | Finding | Evidence |
|---|---|---|
| AC-09.1 to 09.3 | Speech reads structured prose from agent transcripts, never terminal bytes. Code blocks and URLs are stripped. Tool output and reasoning are skipped. Structured questions are read aloud. The full text stays in Chat View | SOURCE `rs/chat_speech.rs:14-46,402-447`; CONFIRMED test `strips_markdown_and_code_but_keeps_link_labels` |
| **AC-09.4** | **GAP-05.** Unsolicited agent output is never spoken during a Local call. (1) Chat announcements: while `voice_calls > 0`, transcript updates take the `baseline_during_call` path, which removes queued items and silently advances the baseline. They are **dropped**, not queued. (2) Native status alerts: they wait (`playback.defer`) for the call's playback slot, which is held until hang-up, so they play only after the call ends. (3) In the call's own session, only the reply matching the submitted turn is spoken. Output outside the Waiting and Speaking phases is baselined silently | SOURCE `rs/automatic_speech.rs:167,326,350-352`, `rs/automatic_chat_speech.rs:146-156`, `kt/SpeechPlayback.kt:355,363`, `rs/voice_chat.rs:577-583` (all verified at baseline); DOC-CLAIM `docs/voice-chat.md:180-184` |
| AC-09.5 | Out-of-turn output does not corrupt the call, but **GAP-13, conditional**: when other input replaces the matched agent turn, the call fails with a hard error ("Another input replaced the matched agent turn"). That can happen when an orchestrator types into the same pane | SOURCE `rs/voice_chat.rs` (turn matching, around `:600-650`); frequency is DEVICE-NEEDED or RIG-03 |
| **AC-09.6** | **GAP-02.** Voice admission (`voice_submission_current`) checks the runtime incarnation, the Connected state, the pane-to-terminal mapping and the agent session ID. It does **not** check whether the agent is blocked on an approval, permission or question. Voice text goes out as `pane.send_text` plus Enter. Upstream's advice to handle permissions in chat is guidance, not enforcement | SOURCE `rs/host_runtime/local_voice.rs:113-146` (verified at baseline), `rs/host_runtime/agents.rs:400-440`; DOC-CLAIM `docs/voice-chat.md:139-141`. Whether "yes" plus Enter selects an option is agent-specific (ASSUMPTION; RIG-03) |
| AC-09.6 (cont.) | **GAP-18:** what the protocol allows. Herdr reports `agent_status` (`Idle`, `Working`, `Blocked`, `Done`, `Unknown`) for each pane, and the app has a live interaction-prompt reader. But `pane.send_text` takes only `pane_id` and `text`. There is no compare-and-write, so a prompt that appears between the final check and the write cannot be excluded. D-04 refuses on known-blocked, unknown, stale and unsupported states, checks at three points, measures both race windows (insertion and Enter) as propagation delay (PT-19) plus check-to-effect delay (PT-20), and documents them | SOURCE `crates/herdr-protocol/src/control_schema.rs:7-14,484-487`, `control.rs:139-143`, `hc/attention.rs:43`, `rs/host_runtime/interaction.rs:1-2,209-231,365-380` (verified in this revision) |
| AC-09.7 | No orchestrator coupling anywhere | SOURCE |
| AC-09.8 | No notice queue exists. Announcements during a call are dropped or deferred (GAP-05) | SOURCE |

### MVP-10 Conversation continuity: PRESENT

| AC | Finding | Evidence |
|---|---|---|
| AC-10.1, 10.2 | Voice, chat and terminal use the same Herdr pane and PTY. The call survives tab switches. A message typed during a call is spoken and not re-sent | DOC-CLAIM `docs/voice-chat.md:27-28,129-138`; SOURCE pane and session pinning in `local_voice.rs` |
| AC-10.3 | Herdr sessions are owned by the server, so a desktop and a phone attach to the same pane | DOC-CLAIM `ARCHITECTURE.md`; DEVICE-NEEDED |
| AC-10.4, 10.5 | Call transcripts are stored separately (a bounded call transcript in voice history), and the agent's own history keeps the delivered turns. An agent restart or `/new` ends the call on purpose. **Design obligation:** rejected, cancelled and uncertain utterances never reach the agent, so they cannot appear in its history. D-03's persistence contract keeps them in the local call history with their outcome, and allows manual recovery as a draft only | SOURCE test `queued_voice_writes_are_revoked_when_the_agent_session_changes_in_the_same_terminal`; DOC-CLAIM `docs/voice-chat.md:27-31` |

---

## Gap register

The single list that [MVP-DESIGN.md](MVP-DESIGN.md) addresses. "Confirmed" means the gap is visible in source. "Conditional" means a design is ready but should be built only if a device test shows the gap matters (brief section 5: no speculative changes).

| Gap | Req / AC | Description | Basis | Class |
|---|---|---|---|---|
| GAP-01 | MVP-03 / AC-03.4, 03.5 | End-of-turn silence fixed at 800 ms | SOURCE `input.rs:5` | Confirmed |
| GAP-02 | MVP-09 / AC-09.6 | No guard against speaking into an approval prompt | SOURCE `local_voice.rs:113-146` | Confirmed (safety) |
| GAP-03 | MVP-06 / AC-06.1, 06.7 | A Local call fails for good after 30 s unbound, or on an Ambiguous turn | SOURCE; CONFIRMED scratch test | Confirmed |
| GAP-04 | MVP-03, MVP-06 / AC-03.8, 06.5, 06.6 | No audible connection or error cues for Local calls, and no "reconnecting" notification text | SOURCE | Confirmed |
| GAP-05 | MVP-09 / AC-09.4, 09.5 | Unsolicited output is dropped or deferred during a call | SOURCE | Confirmed (needs OD-07) |
| GAP-06 | MVP-04 / AC-04.4 | An earbud disconnect ends the call at once | SOURCE | Confirmed (needs OD-08) |
| GAP-07 | MVP-04 / AC-04.5 | Transient focus loss ends a Local call (media build) | SOURCE | Conditional (the Telecom build bypasses it) |
| GAP-08 | MVP-04 / AC-04.1 | No Bluetooth microphone routing outside the Telecom build | SOURCE | Confirmed. Closed by build configuration |
| GAP-09 | MVP-05 / AC-05.5 | No handling of OEM battery management | CONFIRMED by grep | Conditional |
| GAP-10 | MVP-06 / AC-06.2 | No network-change trigger for plain SSH | SOURCE | Conditional (on B-07) |
| GAP-11 | MVP-07 / AC-07.7, 07.8 | Local-only is a configuration guarantee only | SOURCE | Confirmed (strength per OD-09) |
| GAP-12 | MVP-03, MVP-05 | Shake-to-stop active during a call | SOURCE; ASSUMPTION it triggers while walking | Conditional |
| GAP-13 | MVP-09 / AC-09.5 | Concurrent pane input aborts the pending voice turn | SOURCE | Conditional |
| GAP-14 | Brief §2, §5 | Reserved Whip branding in the app | SOURCE `BRANDING.md` | Needed before distribution only, not for the MVP |
| GAP-15 | MVP-04 / AC-04.5 | An incoming cellular call ends the voice call (Telecom rejects hold) | SOURCE | Accept or decide (OD-16) |
| GAP-16 | MVP-03 / AC-03.6 | Hands-free barge-in is available only when the platform reports an echo canceller. Otherwise only Skip works, which needs a touch | SOURCE `composerSpeechInput.ts:117-120` | Device-dependent. **Potentially blocking** (C-5, B-04) |
| GAP-17 | MVP-03 / AC-03.5, 03.11 | Deliberate thinking pauses (2 to 10 s) exceed any fixed silence that keeps latency acceptable | SOURCE; ASSUMPTION on pause lengths | Confirmed in principle. **Potentially blocking** (C-3, B-06) |
| GAP-18 | MVP-09 / AC-09.6 | Herdr's `pane.send_text` has no precondition, so the approval guard cannot be atomic | SOURCE `control_schema.rs:484-487` | Protocol limitation. Minimise, measure and document it (D-04, OD-19) |
| GAP-19 | MVP-07 / AC-07.12 | Test builds would use the public preview key and upstream's package ID | SOURCE `android/app/build.gradle:103,155` | Confirmed. Closed in phase 1 (D-17) |

---

## Reconciliation of workstream conflicts

Where the workstream reports disagreed or were vague, the claim was checked against source at the baseline. The table records each outcome.

| # | Topic | Conflicting statements | Resolution | Evidence |
|---|---|---|---|---|
| R1 | Unsolicited notifications during a call | A: dropped. B: deferred until the call ends | **Both are right, at different layers.** Rust chat announcements are dropped (`baseline_during_call` removes them from the queue). Native status alerts are deferred until the call releases the playback slot at hang-up. Either way nothing is spoken during the call | SOURCE `rs/automatic_chat_speech.rs:146-156`, `kt/SpeechPlayback.kt:355,363` |
| R2 | Silence default and range | A: default 800 ms, range 400 to 2,500 ms. B: range 0.5 to 3.0 s, default about 1.2 s for walking | Keep upstream's default of **800 ms** so behaviour stays the same for existing users and the change can go upstream. Expose a **range of 0.5 to 3.0 s**. Start SwarmMaster walk testing at **1.2 s** (PROPOSED). The owner signs off the value after T-DEV-05 (OD-14) | — |
| R3 | Voice into approval prompts | B: upstream's "use chat for permissions" is the right default, keep it. D: the baseline probably already refuses voice approval (ASSUMPTION). A and C: nothing enforces it | **Nothing enforces it.** `voice_submission_current` has no agent-status check. A guard is needed (D-04) | SOURCE `rs/host_runtime/local_voice.rs:113-146` |
| R4 | Composer dictation network use | A: UNKNOWN. D: the doc says "may use the network". C: on-device by default | **On-device by default** whenever the provider is Local or `local_only` is set. The platform recogniser's own behaviour is still outside the app's control | SOURCE `rs/composer_dictation/lifecycle/state.rs:589` |
| R5 | Does Local voice use Telecom? | `docs/voice-chat.md:172-176`: Android voice chat "does not register with Telecom". B: GitHub builds register every mode | **The source wins.** Every voice mode registers when `WHIP_TELECOM_ENABLED` is set. The doc text is out of date (an upstream doc-fix candidate) | SOURCE `kt/VoiceCallService.kt:99` |
| R6 | Dead-link detection time | A: about 45 to 60 s (keepalive). C: 30 to 45 s through health probes, or 45 to 60 s through keepalive | Use C's figure: **about 30 to 60 s**, whichever fires first. It assumes the foreground service keeps probes running while locked. T-DEV-09 measures it | SOURCE `rs/host_runtime/monitoring.rs:16,19,173-211`, `rs/ssh/mod.rs:1192-1195` |
| R7 | Test inventory | A counted 304 Jest files, 12 JVM test files and 17 instrumented files. D ran 307 suites (4,282 tests) and 96 JVM tests, and counted 15 instrumented files | Use D's **run results**. The instrumented-test count is **17 source files** at the baseline | CONFIRMED (D's run; `find android/app/src/androidTest`) |
| R8 | Bluetooth microphone fix | A: G2, add microphone selection to the media fallback if needed. B: no new routing code, because Telecom covers it | **Build with Telecom** (D-01). Microphone selection in the media fallback is a contingency only, used if Telecom fails T-DEV-07 | SOURCE `android/app/build.gradle:108-109` |
| R9 | Local-only strength | A: a setting or a build flag, owner's choice. C: a build-time profile plus a Cargo feature that removes the OpenAI crates | Do it in stages. **Stage 1** (MVP): a build-time configuration profile (D-08). **Stage 2**: a Cargo feature that removes the OpenAI code, which is an owner decision (OD-09) | — |
| R10 | Transcript outage during a call | B (change 5) and C (C1) describe the same fix. C adds that Ambiguous turns must never be resent | Merged into D-03 with C's safety rules | SOURCE |
| R11 | Network-change trigger | A (G9) and C (C2) describe the same fix | Merged into D-11. Build it only if B-07 or T-DEV-09 shows slow recovery | SOURCE |
| R12 | Emulator | D: do not invest in one (the app is arm64-only, and an emulator gives no Bluetooth headset microphone). A and B: silent | Adopted: **no emulator work** for the MVP | SOURCE `build-android.sh:7` |
| R13 | Shake-to-stop | Raised only by B | Kept as conditional GAP-12. The gate is cheap, but build it only if B-05 or T-DEV-08 shows false triggers, or if the owner prefers to pre-empt it | SOURCE `kt/SpeechPlayback.kt:660-674` |
| R14 | Doc drift elsewhere | D: `DEBUG.md:3` says Expo SDK 57, but `package.json` says 58. `docs/voice-chat.md` refers to an `AGENTS.md` that does not exist | Noted only. No change to upstream docs in this pass | CONFIRMED |

## Owner review round 1 changes

The owner reviewed the first version of these documents (PR review, 2026-12-18). The verdict was "request changes": architecture endorsed, no redesign needed. Each finding and its resolution:

| # | Finding | Resolution | Where |
|---|---|---|---|
| R15 | P1: the approval guard failed open on unknown status and ignored the race between check and write | Four status classes (known-ready, known-busy, known-blocked, unknown or stale). Unknown and stale fail safe. Checks at admission, before insertion and before Enter. The protocol authority was investigated: `pane.send_text` has no precondition (GAP-18). The residual window is measured (PT-19) and documented rather than claimed to be zero. Every prompt mechanism of every agent kind is inventoried (B-08) | D-04, AC-09.6, SECURITY-PRIVACY S1 and S2, OD-19 |
| R16 | P1: public preview signing with real credentials | An owner-controlled key from the first real-credential install, kept outside the repository with an offline backup. Preview signing only with disposable credentials. A distinct development `applicationId` early, for side-by-side install | D-17, AC-07.12, INSP-08, phase 1 E-01 to E-03 |
| R17 | P1: reconnection semantics under-specified, and the count-based AC-06.4 was invalid | A seven-row delivery-state table, dispatch epochs, invariants I1 to I7, tests by submission identity. AC-06.4 replaced. AC-06.8 and AC-06.9 added | D-03, AC-06.4, 06.8, 06.9, AUTO-OUTCOME, RIG-02 |
| R18 | P1: the local-only guarantee was stronger than its enforcement and verification | Precise scope with exceptions E1 to E3. Refusal at service boundaries that holds for persisted settings and direct calls. Phone Use, Tailcat, backup, Block Store and the QR scanner disabled in the profile. T-DEV-03 strengthened to cover all UIDs, a controlled network and observation by destination. Offline function (T-DEV-02) separated from no-egress (T-DEV-03). T-DEV-16 added. D-16 promoted to an MVP objective subject to F-08 | D-08, D-16, SECURITY-PRIVACY, AC-07.3, 07.10, 07.11 |
| R19 | P1: thinking-pause tests were incompatible with D-02 | Hesitations (D-02) are separated from deliberate thinking pauses (PT-11). C-3 is now potentially essential. The decision moves to the phase 2 gate, based on the owner's measured pauses and a Smart Turn spike (OD-17). AC-03.11 added for the latency trade-off | D-02, C-3a and C-3b, AC-03.5, 03.11, B-06, T-DEV-05, E2E-01 |
| R20 | P1: no contingency for unsupported hands-free barge-in | GAP-16 and contingency C-5 (route-aware gating, tuning, then software AEC as a re-plan). Tested in phase 2 (B-04). An earbud-tap fallback needs an explicit waiver (OD-18) | GAP-16, C-5, AC-03.6, B-04 |
| R21 | P2: notifications conflicted with conversation continuity | Four categories, N1 to N4. Phone-composer messages (N2) get their replies spoken. A defined notice-queue semantics. AC-09.8 added | D-06, AC-09.4, 09.8, 10.2, RIG-04 |
| R22 | P2: no persistence contract for unsent text | Three stores (agent history, local call history, send queue) with defined contents, visibility and manual recovery as a draft only. AC-10.4 revised, AC-10.5 added | D-03 persistence contract |
| R23 | P2: weak phase gates and traceability | Six phases in the owner's order, with phase 2 feasibility as the critical gate. Baseline observations (B-nn) separated from acceptance (T-DEV-nn). Thresholds defined once (PT-nn). AUTO-STATIC is not claimed for the baseline. The consolidated Containerfile is marked unverified until E-04. A rig work item (E-05) comes before the PRs that depend on it. T-DEV-12 covers the database, backup and credential storage. A traceability matrix covers all 75 criteria | MVP-IMPLEMENTATION-PLAN, MVP-TEST-PLAN |
| R24 | Owner's recommendations for the outstanding decisions | Recorded as "owner-recommended default (not yet decided)". The reference-device candidate is a OnePlus 11 (Snapdragon 8 Gen 2, 16 GB), Android version to confirm. OD-02 and OD-03 stay open. OD-17 to OD-19 added | MVP-IMPLEMENTATION-PLAN |

### Owner review round 2 changes

The owner re-reviewed revision 2 (2026-12-18): architecture endorsed, minor targeted changes requested. The owner also decided OD-17 and OD-18 and partly decided OD-19.

| # | Finding | Resolution | Where |
|---|---|---|---|
| R25 | P1: transport acknowledgement was conflated with agent consumption | `Accepted` is a transport acknowledgement only. New outcomes `confirmed` (marker observed in the agent's history) and `acknowledged-unconfirmed`. Transcript presence defined for every outcome (unconfirmed: at most once). At-most-once verified on the rig's write log (a Herdr socket proxy plus the agent's PTY input log), independently of the transcript. I3 defines a write and states that a retry of a definitely-unsent attempt is not a second write | D-03, AC-06.4, AC-06.9, RIG-02, SECURITY-PRIVACY S10 |
| R26 | P1: recovery states did not compose safely | A common invariant (S0): capture and submission only when the call is active, the session is valid, the D-04 guard admits, and **no suspension reason** is set. Independent reasons (`connectivity`, `unresolved-submission`, `audio-route`, `audio-focus`, `user-mute`) instead of a combined state machine. Removing one never removes another. The owner's five-step sequence is a named regression test. AC-06.10 added | D-03 composed recovery, D-07, D-10, AUTO-SUSPEND, RIG-02, T-DEV-09 |
| R27 | P1: storage acceptance contradicted the persistence contract, and AC-10.4 promised unlimited retention | The owner's permitted/prohibited storage table is the storage policy. T-DEV-12 is judged against it. The retention guarantee covers recording before dispatch, the 64-message bound with an eviction order (including a history of only undelivered entries), process death, storage exhaustion and explicit deletion. No unlimited-retention promise | SECURITY-PRIVACY storage policy, D-03 persistence contract, AC-01.6, AC-07.6, AC-10.4, T-DEV-12, T-DEV-15 |
| R28 | P1: the approval-guard risk boundary was unclear | Two race windows, insertion (W1) and Enter (W2). State-propagation delay (PT-19) measured separately from check-to-effect delay (PT-20). Dangerous interleavings only on disposable, non-destructive test agents. Voice submission prohibited for agent kinds outside a coverage allowlist. An upstream Herdr conditional submission, evaluated at execution against authoritative state, is proposed | D-04, RIG-03, B-08, T-DEV-14, SECURITY-PRIVACY S1 and S2 |
| R29 | P2: Cargo feature semantics for the local-only build | Full and local-only variants defined explicitly (`--no-default-features --features local-only`). A `compile_error!` rejects incompatible combinations. CI covers both variants, with a dependency-tree check for `aarch64-linux-android` (AUTO-FEATURES) | D-16, Tier 0 |
| R30 | P2: the definition of done stopped at E2E-01 | MVP completion is the automated gates, the rig tests, the device acceptance tests, the security and privacy inspections, every criterion in the traceability matrix, and E2E-01. This is identical to Gate 6 | MVP-REQUIREMENTS definition of done, MVP-IMPLEMENTATION-PLAN Gate 6 |
| R31 | Owner decisions on OD-17 to OD-19 | OD-17 decided (Smart Turn if it meets the targets, otherwise a configurable spoken end-of-turn phrase; targets not relaxed). OD-18 decided (no waiver; an earbud tap only as an additional control; re-plan around software AEC if needed). OD-19 partly decided (`Working` allowed with checks; fail closed for unsupported, unknown or stale; the residual windows not accepted until measured) | MVP-IMPLEMENTATION-PLAN, D-02, C-3b, C-5, D-04 |

