# MVP design

This design covers only the verified gaps in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md#gap-register). Each decision lists the requirement and gap IDs it serves. Anything that already meets a requirement stays as upstream wrote it. Evidence labels and path abbreviations (`rs/`, `kt/`) are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels).

## Design principles

1. **Reuse first.** Keep upstream's STT (the Android on-device recogniser), TTS (System or Phonon), Earshot VAD, the turn coordinator, `TerminalSubmissionQueue`, `HostRuntime` reconnection, the Herdr protocol and the SSH code. No evidence supports replacing any of them.
2. **Configure before coding.** Close a gap with build or runtime configuration where that is possible (D-01).
3. **Small, additive patches.** Upstream moves fast, so prefer new fields, new states and new call sites to rewrites of `voice_chat.rs`, `automatic_speech.rs` or `VoiceCallService.kt`. Keep the Kotlin namespace and the Rust crate names unchanged.
4. **Keep the safety invariants.** These upstream properties hold in every change:
   - An Ambiguous send is never replayed.
   - Undispatched voice prompts are never sent late.
   - Private audio never falls back to the speaker.
   - Voice capture always starts from a user action and is visibly indicated.
5. **Build only what a device shows is needed.** Decisions marked *conditional* have a design ready, but are built only after a device test from [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md) shows the problem.
6. **No orchestrator coupling.** The app delivers and announces. The agent or orchestrator decides what matters.

## Decision summary

| ID | Decision | Gaps | Requirements | Size | Class |
|---|---|---|---|---|---|
| D-01 | Ship the Core-Telecom (GitHub-channel) build profile with no cloud keys | GAP-08 | MVP-04, MVP-07 | Configuration only | Required |
| D-02 | Configurable end-of-turn silence | GAP-01 | MVP-03 | S–M | Required |
| D-03 | Voice call survives reconnects and uncertain delivery | GAP-03 | MVP-06, MVP-10 | M | Required |
| D-04 | Do not send voice turns while the agent is waiting for approval | GAP-02 | MVP-09 | S | Required (safety) |
| D-05 | Audible connection and error cues for Local calls | GAP-04 | MVP-03, MVP-06 | S–M | Required |
| D-06 | Short announcements between turns | GAP-05 | MVP-09 | M | Required; form set by OD-07 |
| D-07 | Wait a bounded time when the earbuds disconnect | GAP-06 | MVP-04, MVP-05 | M | Required if OD-08 chooses it |
| D-08 | Local-only build profile (stage 1: configuration) | GAP-11 | MVP-07 | S | Required |
| D-09 | Battery-optimisation guidance, then an optional settings shortcut | GAP-09 | MVP-05 | Docs only, then S | Conditional (code part) |
| D-10 | Suspend Local calls on transient focus loss | GAP-07 | MVP-04, MVP-05 | M | Conditional |
| D-11 | Wake health probes when the network changes | GAP-10 | MVP-06 | S | Conditional |
| D-12 | Turn off shake-to-stop during calls | GAP-12 | MVP-03, MVP-05 | S | Conditional |
| D-13 | Recover from a replaced turn instead of ending the call | GAP-13 | MVP-09 | S–M | Conditional |
| D-14 | Distribution identity (rebrand assets, `applicationId`, signing) | GAP-14 | Brief §1, §2 | M (mechanical) | Before distribution only |
| D-15 | Keep upstream's behaviour on an incoming cellular call | GAP-15 | MVP-04 | None | Pending OD-16 |
| D-16 | Local-only stage 2: compile out the OpenAI voice code | GAP-11 | MVP-07 | M | Only if OD-09 chooses it |

Sizes: **S** is under a day, **M** is one to three days and **L** is more than three days, each including tests. These are ASSUMPTION estimates.

---

## D-01 Build profile: Telecom on, no cloud keys

**Serves:** GAP-08. MVP-04 (AC-04.1 to 04.3), MVP-07 (AC-07.2, 07.4).

Every SwarmMaster phone build sets:

```
NODE_ENV=production
WHIP_DISTRIBUTION_CHANNEL=github      # Core-Telecom on: Bluetooth microphone routing, BLUETOOTH_CONNECT
-PreactNativeArchitectures=arm64-v8a
# unset: WHIP_GOOGLE_SERVICES_JSON, RevenueCat keys, WHIP_FEEDBACK_API_URL
```

- Under Telecom, the call is registered as a self-managed call. Android Telecom then owns focus, communication mode and endpoint routing, and playback uses `USAGE_VOICE_COMMUNICATION` (SOURCE `android/app/build.gradle:108-109`, `kt/VoiceCallService.kt:99-125`). The app needs no new routing code.
- With no Google services JSON, Firebase and FCM are not applied. With no RevenueCat key, `Purchases.configure` never runs (SOURCE `src/services/revenueCat.ts:45-62`).
- **Trade-off (ASSUMPTION).** The earbuds stay in call mode (HFP or LE call audio) for the whole conversation. TTS therefore sounds like call audio rather than A2DP music quality, and the SCO link costs some earbud battery. That is acceptable for the walk. The alternative is a microphone in a pocket, which is not.
- **Play Store.** Upstream turns Telecom off for store channels because Play may not approve the phone-call service type for an AI conversation (DOC-CLAIM `docs/android-core-telecom.md`). SwarmMaster is therefore sideloaded (OD-13).
- **Verification:** T-DEV-07. If Telecom does not route the earbud microphone on the reference phone, see [contingency C-2](#contingency-designs-not-planned).

## D-02 Configurable end-of-turn silence

**Serves:** GAP-01. MVP-03 (AC-03.4, 03.5).

- Replace the `VAD_PAUSE_SAMPLES` constant (`crates/voice-call-local/src/input.rs:5`) with a field on `voice_call_local::Call`. Use the existing `set_vad_sensitivity` pattern (`lib.rs:175-184`): add a setter that clamps to **500 to 3,000 ms**, with a default of **800 ms**, which is upstream's value, so existing behaviour does not change.
- Pass the value through the UniFFI call configuration, next to `setVadSensitivity` (`src/services/voiceConversation.ts:178`). Persist it with the other voice settings in `src/lib/voiceConversationSettings.ts`.
- Add a Settings control next to VAD sensitivity in `src/components/VoiceSettings.tsx`, plus localised strings.
- The 60 s maximum utterance and the barge-in thresholds stay as they are.
- Apply a changed value at the next turn boundary, never in the middle of a turn.
- **Walk default:** start device testing at **1.2 s** (PROPOSED, see reconciliation R2). The owner signs off the value (OD-14).
- **Tests:** unit tests next to `onset_and_eight_hundred_ms_silence_define_one_utterance` for the clamp, a long pause that does not split a turn, a short pause that does end it, and a change that applies only at the next turn. Then T-DEV-05.
- **Upstream candidate:** yes, this is generic.

## D-03 Voice call survives reconnects and uncertain delivery

**Serves:** GAP-03. MVP-06 (AC-06.1, 06.3, 06.5, 06.7), MVP-10 (AC-10.4).

Today a Local call fails for good after 30 s without a transcript binding, on a non-initial `Unavailable`, and on any Failed or Ambiguous turn (SOURCE; CONFIRMED). The new behaviour:

1. **Binding lost after the call has started** (`Loading`, `Stale` or `Unavailable` during reconnect):
   - Enter a **Recovering** stage. Reuse `Stage::Recovering`, or add an equivalent, in `crates/voice-call-local/src/coordinator.rs`.
   - Speech already queued for playback may finish.
   - **Capture is paused.** No new turn is admitted, so nothing is spoken into a dead link. VAD onsets during Recovering are ignored, and the user hears a cue that the app is reconnecting (D-05).
   - Replace the 30 s `BINDING_TIMEOUT` for this case with an **outage limit**. The PROPOSED limit is 10 min (OD-10), set from T-DEV-09 measurements.
   - When the binding returns for the **same agent and session ID**, go back to Listening with a "Reconnected" cue.
   - If the session ID has changed (agent restarted, or `/new`), end the call with that reason, as upstream does today.
2. **Initial binding.** The 30 s limit for the first bind stays.
3. **Dispatch and match deadlines.** Both 30 s deadlines stay unchanged. They protect against duplicates.
4. **Failed or Ambiguous voice turn** (`rs/voice_chat/coordinator.rs:293-327`):
   - Do **not** end the call.
   - Announce "Your last message may not have arrived. Check the screen."
   - Leave the entry in the send queue as Ambiguous, where the existing UI already explains it. **It is never resent.**
   - Because an Ambiguous entry blocks that terminal's queue (SOURCE), the call enters a **Held** state. Capture stays paused, and a reminder plays every 60 s, until the user resolves the entry on screen. Then the call resumes listening.
   - Resolving it hands-free, for example by a spoken "resend", is deliberately out of scope, because a misheard command could cause exactly the duplicate this rule prevents.
5. **Undispatched voice prompts** are still dropped when the call ends. They are never sent late.
6. **The notification** shows "Reconnecting" for Local calls too, through the existing `VoiceCallService.reconnecting()` (`kt/VoiceCallService.kt:305-310`), which today only `RealtimeVoice` calls.

The touch points are `crates/voice-call-local/src/coordinator.rs` (binding and tick handling), `rs/voice_chat/transcript.rs:124-140`, `rs/voice_chat/coordinator.rs:293-327` and a Kotlin bridge call for the notification state.

**Tests:**
- Turn the scratch test from the study into a permanent one: binding lost mid-call, the call recovers when the binding returns, and the call fails only after the outage limit.
- Ambiguous moves the call to Held and never enqueues a resend.
- A changed session ID still ends the call.
- Then RIG-02 and T-DEV-09.

**Upstream candidate:** yes. Upstream's own docs treat honest failure as the goal. This keeps the failure honest and lets the call survive it.

## D-04 Do not send voice turns while the agent is waiting for approval

**Serves:** GAP-02. MVP-09 (AC-09.6).

- Extend `voice_submission_current` (`rs/host_runtime/local_voice.rs:113-146`). It already runs before dispatch and before each part of a native write, so one check covers both admission and the race at dispatch time.
- The new check: if the pinned pane's agent is **blocked, awaiting approval or permission, or showing an open question or interaction prompt**, refuse the send. The implementer must find the authoritative agent-status or interaction source already in `HostState`, the same one that drives `src/components/AgentInteractionControls.tsx`. That source has not yet been pinned to a field (ASSUMPTION).
- A refused utterance is **not queued**. It stays as visible text in the call transcript, marked "not sent".
- The user hears "The agent is waiting for your approval. Use the screen to answer."
- The call stays in Listening. Further utterances get the same short reply, rate-limited to one every 30 s, until the status clears.
- **No voice approval path.** Approvals happen only through the existing chat controls or the terminal.
- **Unknown status:** if the backend reports no status for the pane, the send is allowed, as today. This exception is listed in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#identified-risks). RIG-03 checks that the owner's agents and Herdr backend report the blocked state.
- **Tests:**
  - Unit: with the agent blocked, the admission closure returns false, and a send in progress is refused at dispatch.
  - RIG-03: a scripted agent raises a permission prompt and a spoken "yes" is not typed into it.
- **Upstream candidate:** yes.

## D-05 Audible connection and error cues

**Serves:** GAP-04. MVP-03 (AC-03.8), MVP-06 (AC-06.5, 06.6). D-03, D-04, D-06 and D-07 depend on it.

- Add short local cues for Local calls, synthesised through the same path as the existing "Muted" and "Unmuted" announcements (`src/services/voiceConversation.ts`), with chimes from `src/services/voiceCallSounds.ts`:
  - "Connection lost. Reconnecting."
  - "Still reconnecting." (every 60 s)
  - "Reconnected."
  - "Your last message may not have arrived. Check the screen."
  - "The agent is waiting for your approval…"
  - "Call ended: <reason>." (before the existing closed chime)
- Cues play only through the call's private output. They are registered as speaker output so that the echo guard (`crates/voice-call-local/src/echo.rs`) never treats them as user speech.
- Cue text is localised alongside the existing strings. It uses only local TTS and never the network.
- Cues are rate-limited and never interrupt a reply that is playing, except "Call ended".
- **Tests:** a unit test that each coordinator transition emits exactly one cue effect, then T-DEV-09.

## D-06 Short announcements between turns

**Serves:** GAP-05. MVP-09 (AC-09.4, 09.5, 09.7). The content and the scope of sources follow OD-07.

- **Pinned session.**
  - When the call's own agent produces assistant output that the call did not prompt, and the call is outside Waiting and Speaking, put a notice on a **bounded notice queue** instead of baselining it silently (`rs/voice_chat.rs:577-583`). Examples: a desktop-typed prompt, an orchestrator ping, a background task finishing.
  - Also queue a notice when the agent's status changes to blocked or needing input, and when it finishes a turn.
  - The turn-correlation baseline for the next user turn is unchanged.
- **Other sessions.** Replace the drop in `baseline_during_call` (`rs/automatic_chat_speech.rs:146-156`) with a bounded notice, but only for sessions where the user has the existing announcements turned on. The default notice is short: "<tab name> is waiting" or "<tab name> finished". The full prose stays in Chat View.
- **Playback rules.**
  - Notices play only in the **Listening** phase, with no user speech in progress (VAD idle).
  - The user can interrupt a notice by speaking, as with any reply.
  - A notice never creates or completes a turn.
  - A notice that arrives during a turn waits until the turn is over.
- **The queue.** At most 3 entries, one per source, merging repeats. On overflow, the oldest entry is dropped and the user hears "More updates on screen".
- **No prioritisation in the app.** Entries play first in, first out. What counts as "relevant" is whatever the agent or orchestrator chooses to write or signal.
- **Native status alerts** that today are deferred until hang-up (`kt/SpeechPlayback.kt:355,363`) follow the same between-turns rule. Within the call they are replaced by the notice. They are not played twice.
- **Tests:**
  - Unit: a notice queued while Waiting plays only after the reply.
  - Unit: overflow and merging of repeats.
  - Unit: no change to the next turn's correlation.
  - RIG-03 and T-DEV-14.
- **Upstream candidate:** maybe, after a GitHub Discussion, because it is a behaviour change (see `CONTRIBUTING.md`).

## D-07 Wait a bounded time when the earbuds disconnect

**Serves:** GAP-06. MVP-04 (AC-04.3, 04.4), MVP-05. Built only if OD-08 chooses "wait". Otherwise upstream's "end the call" behaviour stays. The earbuds are gone by then, so nothing can be heard, and the reason appears in the call notification and the call history instead.

- When the private endpoint is lost, **suspend** instead of terminating: capture is muted, playback is paused, and the notification says "Waiting for headset". The touch points are `kt/VoiceTelecomCall.kt:109-126` and `kt/VoiceCallService.kt:53-59`.
- **Never play on the speaker or the earpiece, and never capture from the phone microphone while suspended**, because the phone is in a pocket. Under Telecom, which may move the route to the earpiece, keep the call muted and request the Bluetooth endpoint again when it reappears (`requestEndpointChange`).
- Wait up to **60 s**, reusing `RECOVERY_TIMEOUT_MS` (SOURCE `kt/VoiceCallService.kt:276`). If the earbuds come back in time, say "Headset reconnected" and resume listening. If not, end the call with upstream's message.
- **Tests:** JVM tests next to `VoiceTelecomCallTest` and `VoiceFocusPolicyTest` covering suspend, resume within the window, and timeout. Then T-DEV-07.

## D-08 Local-only build profile, stage 1 (configuration)

**Serves:** GAP-11. MVP-07 (AC-07.1 to 07.3, 07.7, 07.8).

- Add one build-time flag, `SWARMMASTER_LOCAL_ONLY=1`, read in `app.config.js`. With it set:
  - `notifyRelayUrl` is null, so the push setup is hidden.
  - `feedbackApiUrl` and the RevenueCat keys are forced null.
  - The update check is hidden, since it would query upstream's repository.
  - The OpenAI provider choices, the OpenAI key entry and Global voice are hidden in Settings.
  - Voice calls and dictation are forced to `local_only`, reusing the existing `local_only` configuration in `rs/speech_backend.rs` and `rs/composer_dictation`.
- Default notification end-to-end encryption to **on**, in case push is ever enabled in another profile (OD-11).
- **Static check** (Tier 0): the release APK built with the profile contains neither `whip-notify.kosumi.dev` nor any RevenueCat key. The UI-hiding test runs in Jest.
- **What this guarantees:** a configuration guarantee that is fixed at build time. The OpenAI code is still in the APK. The difference is explained in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#local-only-guarantees).
- **Tests:** Jest for the hidden settings, the static APK string check, then T-DEV-03.

## D-09 Battery optimisation

**Serves:** GAP-09. MVP-05 (AC-05.5).

- **Stage 1 (documentation, no code):** the owner sets the app to "Unrestricted" battery use, takes it out of any OEM "sleeping" or "deep sleeping" list and allows auto-start. [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md) T-DEV-11 records the exact steps for the reference phone.
- **Stage 2 (conditional, if T-DEV-11 or E2E-01 shows the process killed):** a Settings entry that checks `PowerManager.isIgnoringBatteryOptimizations`. It opens the system list with `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`, which needs no new permission, and explains the OEM steps. It uses no `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` permission.

## D-10 Suspend Local calls on transient focus loss (conditional)

**Serves:** GAP-07. MVP-04 (AC-04.5), MVP-05.

Build this only if T-DEV-09's navigation-prompt or focus-probe step ends a Telecom-build call, or if a media build is ever shipped. It reuses the OpenAI suspend and resume contract (`kt/VoiceCallService.kt:157-161`, `docs/voice-audio-interruptions.md`). A Local `SUSPEND` pauses capture and playback through a new Local suspend entry point in Rust (`rs/voice_session.rs`, `rs/voice_chat.rs`), and `RESUME` within `RECOVERY_TIMEOUT_MS` continues the call. The existing `scripts/test-android-voice-focus.sh` probe app tests it.

## D-11 Wake health probes on network change (conditional)

**Serves:** GAP-10. MVP-06 (AC-06.2).

Build this only if T-DEV-09 shows recovery after a Wi-Fi to mobile-data handover takes longer than the threshold. Extend the existing default-network callback (`TailcatNetworkMonitoring.kt:22-44` → `rs/ssh/tailcat/network.rs:42-60`) so that it also wakes the health probe of every live runtime (`rs/host_runtime/monitoring.rs`). The probe runs first, and a reconnect follows only if the probe fails. This is not a blind reconnect, because the TCP session through Tailscale may survive. SSH keepalive values stay unchanged. **Upstream candidate:** yes.

## D-12 Turn off shake-to-stop during calls (conditional)

**Serves:** GAP-12. MVP-03, MVP-05.

If T-DEV-08 records any false trigger, skip registering the accelerometer listener while `VoiceCallService.active` is true (`kt/SpeechPlayback.kt:660-674`). Read-aloud outside calls keeps the feature. This is a one-line gate and the owner may choose to pre-empt the test.

## D-13 Recover from a replaced turn (conditional)

**Serves:** GAP-13. MVP-09 (AC-09.5).

If RIG-03 or E2E-01 shows calls ending with "Another input replaced the matched agent turn", stop correlating the current turn instead of failing the call (`rs/voice_chat.rs`, turn matching). Announce "Another input took over that turn. Check the screen." and return to Listening. Nothing is resent.

## D-14 Distribution identity (before any distributed build)

**Serves:** GAP-14. Brief §1 and §2 (licence and branding obligations). This is not needed for the owner's private MVP testing.

Replace every reserved asset and identity string in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#branding-reservation):
- Change `applicationId`, but keep `namespace` and the Kotlin packages.
- Use the owner's signing key.
- Repoint or hide the update check.
- Remove the Expo and EAS identity.
- Remove or hide the membership UI that uses the Rancher and Cowboy artwork.

Keep `LICENSE`, `THIRD_PARTY_NOTICES.md` and every per-crate notice. This work is mechanical, so it is separate from the behaviour changes and can be done last.

## D-15 Incoming cellular call

**Serves:** GAP-15. Pending OD-16. The recommendation is to keep upstream's behaviour for the MVP. Telecom ends the voice call when a real phone call takes over, because hold is rejected (`kt/VoiceTelecomCall.kt:94-96`), and the user then answers the phone call. Restarting the voice call after it needs the screen, which is acceptable for a rare event. Supporting hold is a separate design that the MVP does not need.

## D-16 Local-only stage 2: compile out OpenAI voice (only if OD-09 chooses it)

**Serves:** GAP-11. MVP-07 (AC-07.7, the architectural guarantee).

- Put `voice-call-openai`, `oai-rt-rs` and the `openai_stt` and `openai_tts` modules behind a Cargo feature, `openai`, that is on by default. Gate their UniFFI exports in `rs/lib.rs` and the realtime modules. SwarmMaster builds with the feature off.
- The JS layer must cope with the missing exports, for example by hiding the provider. D-08 already hides it.
- **CI checks:** `cargo tree` shows no `oai-rt-rs`, and the release APK contains no `api.openai.com` string.
- **Cost:** about M, plus merge friction with every upstream change to the realtime modules.
- **Upstream candidate:** yes, as an "OpenAI-free build" option. Propose it through a Discussion first.

---

## Contingency designs (not planned)

These are recorded so that a failed device test does not stall the work. None is built unless its trigger fires.

| ID | Trigger | Outline | Size |
|---|---|---|---|
| C-1 | T-DEV-02 shows the reference phone has no on-device recogniser that accepts `EXTRA_AUDIO_SOURCE` segmented sessions, or it times out in long silences | An app-bundled streaming offline recogniser, for example a sherpa-onnx streaming transducer (Apache-2.0, tens of MB at int8), fed from the existing `AudioRecord` and PCM ingress. It would be a new native dependency, a model download and new licence notices. Whisper-class batch models are not suitable for streaming turns (ASSUMPTION) | L |
| C-2 | T-DEV-07 shows Telecom does not route the earbud microphone | Select the communication device explicitly with `AudioManager.setCommunicationDevice()` in `MODE_IN_COMMUNICATION` for capture, in `kt/VoiceMediaAudio.kt` and the patched recogniser's `AudioRecord`. `startBluetoothSco()` is deprecated from API 31 and is not used | M |
| C-3 | T-DEV-05 shows that no silence value works for thinking pauses | Re-enable the Smart Turn v3 end-of-turn model, which upstream already has behind the `smart-turn` feature. It costs 32 MB FP32 and a one-time download, and upstream disabled it for performance (SOURCE commit `5213494b`) | M |
| C-4 | E2E-01 shows the recogniser stops while JS is suspended | A native effect executor for recogniser restarts, which upstream already names as the missing piece (DOC-CLAIM `docs/voice-chat.md:163-170`) | L |

## Explicitly not done

Each of these was considered and rejected under brief section 5:

- New STT, TTS or VAD engines.
- Custom noise suppression.
- Manual SCO code.
- Changes to the Herdr protocol, the SSH transport or the keepalive values.
- New transports, relays or session layers.
- Removing `notify-relay/`, `whip-notify/` or `feedback-worker/` from the repository. They are inert, and removing them would make merges harder.
- Restarting a call from the lock screen without a user action.
- Voice-driven approvals.
- Orchestrator-specific logic.
- Emulator support.
- An x86_64 build.
- A comprehensive rebrand before distribution.

## Decision-to-requirement map

| Requirement | Decisions |
|---|---|
| MVP-01 | None. Upstream is kept as it is, and Tier 0 gates guard it |
| MVP-02 | None. Upstream is kept. C-1 is the contingency |
| MVP-03 | D-02, D-05, D-12 |
| MVP-04 | D-01, D-07, D-10, D-15 |
| MVP-05 | D-07, D-09, D-10, D-12 |
| MVP-06 | D-03, D-05, D-11 |
| MVP-07 | D-01, D-08, D-16 |
| MVP-08 | None. Upstream is kept, and code changes only for a reproduced defect |
| MVP-09 | D-04, D-06, D-13 |
| MVP-10 | D-03 (no call-ending outages). Otherwise upstream is kept |
| Distribution (brief §1, §2) | D-14 |
