# MVP design

This design covers only the verified gaps in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md#gap-register). Each decision is mapped to the requirement and gap IDs it serves. Anything that already meets a requirement stays as upstream wrote it. Evidence labels and path abbreviations (`rs/`, `kt/`) are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels).

The design was revised after the owner's review (round 1, 2026-12-18), which endorsed the architecture. The revision tightened six things: the approval guard, test-build signing, delivery semantics, local-only enforcement, thinking-pause handling and barge-in. It also added notification categories and a persistence contract. The [change log](MVP-GAP-ANALYSIS.md#owner-review-round-1-changes) lists each change.

## Design principles

1. **Reuse first.** Keep upstream's STT (Android's on-device recogniser), TTS (System or Phonon), the Earshot VAD, the turn coordinator, `TerminalSubmissionQueue`, `HostRuntime` reconnection, the Herdr protocol and the SSH code. Nothing found so far justifies replacing them.
2. **Configure before coding.** Where a build or runtime setting closes a gap, use it (D-01).
3. **Small, additive patches.** Upstream moves fast. Prefer new fields, states and call sites over rewrites. Keep the Kotlin namespace and the Rust crate names.
4. **Safety invariants are never weakened.**
   - An Ambiguous submission is never replayed.
   - A cancelled or stale submission is never sent.
   - Private audio never falls back to the speaker.
   - Voice capture is always started by the user and always visible.
   - A safety check that cannot decide fails safe.
5. **Feasibility before investment.** The phase 2 feasibility gate ([MVP-IMPLEMENTATION-PLAN.md](MVP-IMPLEMENTATION-PLAN.md)) must pass before gap work starts. Decisions marked *conditional* are built only when a device observation shows they are needed.
6. **Honest guarantees.** If a protocol or the platform cannot guarantee a property, the design says so. It never claims a guarantee it cannot give.
7. **No orchestrator coupling.** The app delivers and announces. The agent or orchestrator decides what matters.

## Decision summary

| ID | Decision | Gaps | Requirements | Size | Class |
|---|---|---|---|---|---|
| D-01 | Ship the Core-Telecom (GitHub-channel) build profile with no cloud keys | GAP-08 | MVP-04, MVP-07 | Configuration | Required |
| D-17 | Owner-controlled signing and a distinct development `applicationId` from the first real-credential install | GAP-19 | MVP-07 (AC-07.12) | S (one build property) | Required, phase 1 |
| D-02 | Configurable end-of-turn silence | GAP-01 | MVP-03 | S–M | Required |
| D-03 | Voice call survives reconnects, with explicit delivery states, invariants, composed suspension reasons and a bounded retention guarantee | GAP-03 | MVP-06, MVP-10 | M | Required |
| D-04 | Approval guard with known-ready, known-blocked, unknown and stale states, checked at three points, two measured race windows, and a coverage allowlist of agent kinds | GAP-02, GAP-18 | MVP-09 | M | Required (safety) |
| D-05 | Audible connection, delivery and error cues for Local calls | GAP-04 | MVP-03, MVP-06 | S–M | Required |
| D-06 | Conversational notifications in four categories, with a defined notice queue | GAP-05 | MVP-09, MVP-10 | M | Required. Form set by OD-07 |
| D-07 | Bounded wait when the earbuds disconnect | GAP-06 | MVP-04, MVP-05 | M | Required if OD-08 chooses it |
| D-08 | Local-only build profile, enforced at service boundaries | GAP-11 | MVP-07 | M | Required |
| D-16 | Compile out the OpenAI voice code (an architectural guarantee) | GAP-11 | MVP-07 | M–L | **Intended MVP objective**, subject to feasibility check F-08 |
| D-09 | Battery-optimisation guidance, then an optional settings shortcut | GAP-09 | MVP-05 | Docs, then S | Conditional (code part) |
| D-10 | Suspend Local calls on transient focus loss | GAP-07 | MVP-04, MVP-05 | M | Conditional |
| D-11 | Wake health probes on network change | GAP-10 | MVP-06 | S | Conditional |
| D-12 | Turn off shake-to-stop during calls | GAP-12 | MVP-03, MVP-05 | S | Conditional |
| D-13 | Recover from a replaced turn instead of ending the call | GAP-13 | MVP-09 | S–M | Conditional |
| D-14 | Distribution identity (rebrand assets, final `applicationId`, store identity) | GAP-14 | Brief §1, §2 | M | Before distribution only |
| D-15 | Keep upstream's behaviour on an incoming cellular call | GAP-15 | MVP-04 | None | Pending OD-16 |

Sizes are ASSUMPTION estimates, tests included: S is under a day, M is one to three days, L is more than three days. Contingencies C-1 to C-5 are [listed below](#contingency-designs). C-3 (intelligent end of turn) and C-5 (barge-in) are **potentially essential**. They are not optional extras.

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

- Under Telecom the call is registered as a self-managed call. Android Telecom then owns focus, communication mode and endpoint routing, and playback uses `USAGE_VOICE_COMMUNICATION` (SOURCE `android/app/build.gradle:108-109`, `kt/VoiceCallService.kt:99-125`). No new routing code is needed.
- With no Google services JSON, Firebase and FCM are not applied. With no RevenueCat key, `Purchases.configure` never runs (SOURCE `src/services/revenueCat.ts:45-62`).
- **Trade-off (ASSUMPTION):** the earbuds stay in call mode (HFP or LE call audio) for the whole conversation. That costs some TTS quality and earbud battery. The alternative, a phone microphone in a pocket, is worse.
- **Play Store:** Play may not approve the phone-call service type for an AI conversation (DOC-CLAIM `docs/android-core-telecom.md`), so the app is sideloaded (OD-13).
- **Verification:** B-03, then T-DEV-07. If Telecom does not route the earbud microphone, see contingency C-2.

## D-17 Test-build identity: owner-controlled signing and a distinct development application ID

**Serves:** GAP-19. MVP-07 (AC-07.12). Must be in place before the first install that holds real credentials (phase 1).

- **Signing.** Android trusts app updates by signing-key identity. A key that anyone can download defeats that trust, and Android's own documentation calls debug certificates insecure by design. So:
  - Builds that will hold real SSH credentials, or that connect to the owner's real hosts, are signed with an **owner-controlled release key**.
  - Upstream's build already reads its signing properties from a file outside the repository. Use `WHIP_UPLOAD_KEYSTORE_PROPERTIES=<path>` or the default `~/.config/whip/upload-keystore.properties`, with `storeFile`, `storePassword`, `keyAlias` and `keyPassword` (SOURCE `android/app/build.gradle:97-101,132,176-179`). This needs no code change.
  - Create the key with `keytool -genkeypair` (RSA 4096, a long validity) in a directory outside the repository with owner-only permissions. Keep the passwords in the owner's password manager. Keep an **offline encrypted backup** of the keystore. Losing the key means the app can no longer be updated in place, and reinstalling erases app data.
  - Signing material never enters the repository. `.gitignore` already excludes `*.keystore`, `*.jks` and `*-keystore.properties`.
  - **Public preview signing** (`-Pwhip.previewSigning=true`) is allowed only for isolated tests, with **disposable credentials and test infrastructure**: a throw-away key pair authorised only on the test rig, never on the owner's hosts.
- **Distinct development application ID.** Add one build property, for example `-Pswarmmaster.applicationId=<owner-chosen dev id>`, defaulting to upstream's ID so upstream builds are unchanged. It sets `defaultConfig.applicationId` in `android/app/build.gradle:155`. The `namespace`, the Kotlin packages and the Rust crates stay unchanged. Provider authorities already use `${applicationId}` (SOURCE `AndroidManifest.xml`), so they follow automatically.
  - With a distinct ID, SwarmMaster installs **beside** an existing upstream Whip (OD-04) without erasing its data.
  - Both apps declare the `whip://` deep-link scheme. A side-by-side install may therefore show a chooser for `whip://` links. ASSUMPTION; checked in B-01.
  - This is not a rebrand. D-14 remains the step before distribution.
- **Verification:** INSP-08 (signing procedure and repository scan), B-01 (side-by-side install).

## D-02 Configurable end-of-turn silence

**Serves:** GAP-01. MVP-03 (AC-03.4, and AC-03.5 for hesitations only). See [thinking pauses](#thinking-pauses-d-02-and-c-3) for the limit of this decision.

- Replace the `VAD_PAUSE_SAMPLES` constant (`crates/voice-call-local/src/input.rs:5`) with a field on `voice_call_local::Call`, following the existing `set_vad_sensitivity` pattern (`lib.rs:175-184`). Clamp it to **500 to 3,000 ms**. The default is **800 ms**, which is upstream's value.
- Pass it through the UniFFI call configuration next to `setVadSensitivity` (`src/services/voiceConversation.ts:178`). Persist it in `src/lib/voiceConversationSettings.ts`. Add a Settings control next to VAD sensitivity in `src/components/VoiceSettings.tsx`.
- A change applies at the next turn boundary, never in the middle of a turn. The 60 s maximum utterance and the barge-in thresholds are unchanged.
- **Tests (AUTO-EOT):** the clamp; a pause shorter than the setting does not end the turn; a pause longer than the setting does; a change applies only at the next turn.
- **Upstream candidate:** yes.

### Thinking pauses: D-02 and C-3

The owner's review identified a contradiction, now reconciled here:

| Item | Value |
|---|---|
| Upstream silence | 0.8 s |
| D-02 range | 0.5 to 3.0 s. The walking start value is PROPOSED at 1.2 s |
| Deliberate thinking pauses the owner expects while discussing architecture | 2 to 10 s (PT-11, PROPOSED) |

**A fixed silence threshold cannot tell "finished" from "thinking".** Setting it to 10 s would add 10 s of latency to every turn, which breaks AC-03.11. So the requirement has two parts:

- **Hesitations** up to the configured silence: D-02 handles these (PT-10).
- **Deliberate thinking pauses** (PT-11): these need a completion-aware end-of-turn decision. **C-3 is therefore potentially essential.**

The decision is made at the **phase 2 feasibility gate**, from measurements of the owner's own speech (B-06):

1. Record 20 think-aloud prompts while walking. Get the distribution of pause lengths from the VAD timeline, which the call diagnostics expose.
2. From that distribution, compute the premature-submission rate and the latency for silence values of 0.8, 1.2, 2.0 and 3.0 s.
3. Measure the same prompts on a **Smart Turn feasibility spike build** (see C-3).
4. Gate outcome:
   - Silence alone meets PT-10, PT-11 and PT-02: D-02 only.
   - Otherwise, if Smart Turn meets them, including the battery limit PT-15: C-3a becomes required in phase 3.
   - Otherwise: C-3b, a configurable spoken end-of-turn phrase. The targets are **not** relaxed (OD-17, decided).

E2E-01 keeps 5 to 10 s thinking pauses, because that is the owner's real use. It passes only with a mechanism that meets PT-11.

## D-03 Voice call survives reconnects

**Serves:** GAP-03. MVP-06 (AC-06.1, 06.3 to 06.10), MVP-10 (AC-10.4, 10.5).

Today a Local call fails for good in three cases (SOURCE; CONFIRMED by a scratch test):
- after 30 s without a transcript binding
- on a non-initial `Unavailable`
- on any Failed or Ambiguous turn

### Call stages added or changed

- **Recovering**: the binding was lost after the call started (`Loading`, `Stale` or `Unavailable` during reconnect).
  - Reuse `Stage::Recovering`, or add an equivalent, in `crates/voice-call-local/src/coordinator.rs`.
  - Speech already received may finish playing.
  - **Capture is closed to new turns.** VAD onsets are ignored, and the user hears the reconnecting cue (D-05).
  - Entering Recovering starts a new **dispatch epoch** (see invariant I4).
  - The 30 s `BINDING_TIMEOUT` is replaced, for this case, by the **outage limit**. PROPOSED 10 min (OD-10).
  - When the binding returns for the **same agent and session ID**, the `connectivity` reason is removed and the "Reconnected" cue plays. The call listens again only if no other suspension reason remains. If the session ID changed, the call ends (row 6 of the table below).
- **Held**: a submission is `uncertain`. Capture is closed and a reminder plays every 60 s. The call resumes Listening only after the user resolves the entry on screen. **Hands-free resolution (for example a spoken "resend") is deliberately not offered**: a misheard command could cause the very duplicate this rule prevents.
- Recovering, Held and the D-07 and D-10 suspensions are **not separate exclusive states**. Each is one suspension reason, and they compose as described in [Composed recovery](#composed-recovery-suspension-reasons).
- **Initial binding:** the 30 s limit for the first bind stays.
- **Dispatch and match deadlines:** both 30 s deadlines stay unchanged.

### Delivery states and invariants

**Acknowledgement is not consumption.** The protocol gives the app two different pieces of evidence, and the design never treats one as the other:

- **Transport acknowledgement:** Herdr returned success for the `pane.send_text` write and the Enter key (upstream's `Accepted` receipt). This proves the bytes reached the pane's input. It does **not** prove the agent read them: the agent can crash, be restarted, or discard input before turning it into a turn.
- **Confirmed consumption:** the submission's marker (`[Whip local voice <uuid>]`) is observed in the agent's own history. This is the only evidence that the agent consumed the text.

Each row maps a submission state to the upstream signal that identifies it, the required behaviour, and the expected **transcript presence** (how many times the marker may appear in the agent's history).

| # | Submission state | Upstream signal | Required behaviour | Outcome recorded | Transcript presence |
|---|---|---|---|---|---|
| 1 | Captured but not dispatched before or during an outage | Queue entry in Queued or Preparing, no write started, when any suspension reason is added | **Cancel.** Remove the call-owned entry (`queue.cancel_voice`, which already exists for call failure, `rs/voice_chat/coordinator.rs:316-327`). Never send it later. Say "Your last message was not sent." | `cancelled` | 0 |
| 2 | Definitely not delivered | `Failed`: nothing reached Herdr, the bounded retry was exhausted, or the target changed | Report the failure. Return to Listening if no other suspension reason holds (nothing is uncertain). No automatic retry beyond upstream's bounded unsent retry while still Connected | `not-delivered` | 0 |
| 3 | Possibly delivered | `Ambiguous`: the write started and the reply was lost, the write was partial, or Enter was rejected | Report the uncertainty. **Never resend automatically.** Add the `unresolved-submission` reason (Held) | `uncertain` | 0 or 1 |
| 4a | Acknowledged and consumed | `Accepted` receipt, then the marker is found in the agent's history (before or after a reconnect) | Speak the reply | `confirmed` | Exactly 1 |
| 4b | Acknowledged, consumption not observed | `Accepted` receipt, but the marker is not found by the match deadline, which counts from the moment of rebinding | Say "Sent, but I couldn't confirm the agent received it. Check the screen." **Never resend.** Return to Listening if no other reason holds. If the marker appears later, the entry is annotated `confirmed (late)` | `acknowledged-unconfirmed` | 0 or 1 |
| 5 | Rejected by the approval guard | D-04 refusal | Not queued. "The agent is waiting…" (D-04) | `rejected` | 0 |
| 6 | Agent session replaced | Pinned session ID changed (existing check, `rs/host_runtime/local_voice.rs`) | End the call. Revoke all undispatched input. **Never** transfer pending input to the new session | `cancelled` (for pending entries) | 0 |
| 7 | User ends the call | Hang-up | Revoke all undispatched input (existing behaviour) | `cancelled` | 0 |

Row 4b is the honest answer to the protocol's limit: an acknowledged write that never became an agent turn (for example because the agent crashed) is reported as unconfirmed, not as delivered. The app never claims more certainty than the evidence gives it.

**Invariants.** Each must hold in every scenario, and each is covered by regression tests:

- **I1 Identity.** Every utterance gets one submission ID, the marker UUID, at capture. The ID travels with it through the local history, the queue, the receipt, the call transcript and the outcome.
- **I2 One outcome.** Every submission ID reaches exactly one terminal outcome from the table above. Outcomes never change once recorded. Exceptions: `uncertain` and `acknowledged-unconfirmed` may later be **annotated** with evidence (the user's resolution, or a late marker match), but the app never resends them.
- **I3 At most one write.** No submission ID is written to the pane more than once, across reconnects, suspension reasons, call end or app restart. A **write** is a `pane.send_text` request that may have reached Herdr. Upstream's bounded retry of an attempt that **definitely** never reached Herdr (the request was not sent, or Herdr rejected it before any effect, which upstream reports as unsent) is therefore not a second write, and does not violate I3. Anything that might have reached Herdr is `uncertain` and is never retried.
- **I4 Epoch fencing.** A submission may be dispatched only in the dispatch epoch in which it was captured. Adding any suspension reason, or ending the call, increments the epoch. The queue refuses to dispatch a call-owned entry from an older epoch.
- **I5 Ownership.** The voice call owns its queue entries. Cancellation by the call removes only its own entries. The queue never dispatches an entry that its owning call has cancelled or that belongs to a call that has ended.
- **I6 Destination pinning.** A submission bound to agent session S is never dispatched to a session other than S. This is upstream's existing check, kept.
- **I7 Reporting.** Every outcome other than `confirmed` is reported to the user: a cue during the call, plus an entry in the local call history.

**Tests (AUTO-OUTCOME, AUTO-SUSPEND, RIG-02).**
- Unit tests for each table row, and for each invariant under these interleavings:
  - outage before dispatch
  - outage during the write
  - outage after Accepted
  - agent killed after Accepted, before it consumes the text (row 4b)
  - session change while connectivity is suspended
  - hang-up while Held
  - app restart while Held
  - a definitely-unsent attempt retried by upstream's bounded retry (one write, no I3 violation)
- **At-most-once is verified independently of the agent's history.** The rig records every write in a **write log**: a logging proxy on the Herdr server socket records each `pane.send_text` request with the marker it carries, and the scripted agent records every byte received on its PTY, before deciding whether to consume it. I3 is asserted on the write log (each ID at most once). The agent's history is used only to check transcript presence against the table. Tests compare **identities**, not totals.

### Composed recovery: suspension reasons

Several mechanisms can stop capture at once: D-03 (connectivity, an unresolved submission), D-07 (headset lost) and D-10 (audio focus lost). They are not modelled as a combined state machine. Each mechanism owns one **independent suspension reason**, and one common invariant decides whether the call may listen.

| Reason | Added by | Removed only when |
|---|---|---|
| `connectivity` | D-03: transcript binding lost after the call started | The binding returns for the same agent session ID |
| `unresolved-submission` | D-03 row 3: a submission is `uncertain` | The user resolves the entry on screen |
| `audio-route` | D-07: the private headset endpoint is lost | The headset endpoint is active again |
| `audio-focus` | D-10: transient focus loss | Focus is regained |
| `user-mute` | The existing mute control | The user unmutes |

Session replacement (row 6) and hang-up are not suspension reasons. They end the call.

**Common invariant (S0).** Capture is open, and a new submission may be admitted or dispatched, only when **all** of the following hold:
- the call is active
- the pinned session is valid
- the set of suspension reasons is empty
- the D-04 guard admits the submission

**Rules.**
- **S1 Independence.** Each mechanism adds and removes only its own reason. Removing one reason never removes another. Returning to Listening is not an action any mechanism takes: Listening is simply the state when the set becomes empty.
- **S2 Fencing.** Adding any reason increments the dispatch epoch (I4), so nothing captured earlier is dispatched later.
- **S3 Deadlines.** Each timed reason keeps its own deadline: the outage limit for `connectivity` (OD-10) and 60 s for `audio-route` (OD-08). The first deadline that expires ends the call, with its reason. `unresolved-submission` has no deadline. It keeps its 60 s reminder.
- **S4 Cues.** The "Reconnected" or "Headset reconnected" cue names what is still outstanding, for example "Reconnected. Still waiting for the headset" or "Reconnected. Your last message may not have arrived. Check the screen." The ready cue plays only when the set becomes empty.
- **S5 Display.** The notification and the orb show the highest-priority reason that remains (`audio-route`, then `connectivity`, then `unresolved-submission`, then `audio-focus`, then `user-mute`). They are derived from the set and never stored separately.

**Owner's sequence (regression test).**

| Step | Event | Reasons after the step | Capture |
|---|---|---|---|
| 1 | The user submits a prompt | ∅ | Closed while the turn is in flight (normal) |
| 2 | Connectivity is lost during dispatch, so delivery is uncertain | `connectivity`, `unresolved-submission` | Closed |
| 3 | The earbuds disconnect | `connectivity`, `unresolved-submission`, `audio-route` | Closed. No speaker, no phone microphone |
| 4 | Connectivity returns | `unresolved-submission`, `audio-route` | **Closed** |
| 5 | The earbuds reconnect | `unresolved-submission` | **Closed.** "Your last message may not have arrived. Check the screen." |
| 6 | The user resolves the entry on screen | ∅ | Open. Ready cue |

**Tests (AUTO-SUSPEND).** A table-driven test over every ordering of adding and removing each pair and each triple of reasons, asserting S0 and S1 after every step. The owner's sequence above is a named regression test. RIG-02 runs the same sequence against the rig, with the headset steps simulated. T-DEV-09 runs it on the device.

**Touch points:** `crates/voice-call-local/src/coordinator.rs` (stages, epoch, reason set), `rs/voice_chat/coordinator.rs:293-327` (receipt handling), `rs/voice_chat/transcript.rs:124-140` (binding), `rs/terminal_submissions.rs` (epoch-fenced cancellation of call-owned entries), and a Kotlin bridge call for the notification text "Reconnecting" (`kt/VoiceCallService.kt:305-310`, which today only `RealtimeVoice` uses).

**Upstream candidate:** yes.

### Persistence contract

Three stores hold conversation text. Each has a defined role. All three are app-private storage, as the [storage policy](SECURITY-PRIVACY.md#storage-policy) permits.

| Store | Where | What it holds | Visible in | Recovery |
|---|---|---|---|---|
| **Agent-side history** | The remote agent's own transcript on the host | Only submissions the agent consumed (`confirmed`, plus any `acknowledged-unconfirmed` or `uncertain` ones that actually arrived), with their replies | Chat View, the desktop terminal | Not applicable |
| **Local voice-call history** | Upstream's bounded call transcript in voice history, on the device ("save a bounded call transcript … in voice history", DOC-CLAIM `docs/voice-chat.md:27-31`) | **Every** utterance with its submission ID and outcome label (`confirmed`, `sent – not confirmed`, `not sent – cancelled`, `not sent – agent was waiting for approval`, `not delivered`, `uncertain`), plus the spoken replies and notices | The call history screen | "Copy to composer" puts the text into the chat composer as a **draft**. Sending it needs an explicit tap. It is never queued automatically |
| **Send queue** | Existing `TerminalSubmissionQueue` UI | `uncertain` entries until the user resolves them | The composer's queue | Upstream's existing "inspect, then restore" flow |

No microphone audio is stored in any of them (unchanged).

**Retention guarantee.** Retention is bounded. The design does not promise unlimited retention. What it does guarantee:

| Situation | Behaviour |
|---|---|
| Recording | Each utterance is written to the local call history, with outcome `pending`, **before** it is dispatched. Its outcome is added when known. If that write fails, the utterance is **not dispatched**, and the user hears "Couldn't save your message, so it wasn't sent." Nothing reaches the agent without a local record |
| Bound | Upstream's bound applies: the call transcript holds 64 messages (DOC-CLAIM `docs/voice-chat.md:49-54`; the exact unit is checked in phase 3). When it is full, entries are evicted in this order: first `confirmed` utterances and their replies, then notices, then `acknowledged-unconfirmed`, `cancelled`, `rejected` and `not-delivered` utterances, oldest first. `uncertain` entries are evicted last, and stay in the send queue until resolved whatever happens to the history |
| Bound reached with only non-`confirmed` entries | The oldest is evicted anyway. The history shows "N older entries removed". The user is not told aloud |
| Process death | Entries already recorded survive. An entry still `pending` at restart is shown as `outcome unknown – app stopped`, treated as `uncertain`, and never resent |
| Storage exhausted | As for a failed write above: the utterance is not dispatched, and the user is told |
| Explicit deletion | Deleting a call's history removes its entries from the device permanently. `uncertain` entries remain in the send queue until resolved. Nothing is deleted from the agent-side history |
| Uninstall or app-data clear | All local stores are removed |

**Tests:** AUTO-OUTCOME (a history entry recorded before dispatch for every outcome; eviction order, including a full history of non-`confirmed` entries; a pending entry at restart; a failed history write blocks dispatch), T-DEV-15 (end the call in each state, then check all three stores).

## D-04 Approval guard

**Serves:** GAP-02, GAP-18. MVP-09 (AC-09.6). D-05 supplies the cues.

### What the protocol provides (SOURCE, verified at baseline)

- Herdr reports a per-pane `agent_status` of `Idle`, `Working`, `Blocked`, `Done` or `Unknown` (`crates/herdr-protocol/src/control_schema.rs:7-14`). It arrives in snapshots and in `pane.agent_status_changed` events. For Herdr Core, `blocked` or `error` maps to `Blocked` (`crates/herdr-protocol/src/hc/attention.rs:43`). The app stores it per pane in `HostState` (`rs/host_state.rs:393,812-821`).
- The app also has a **live interaction-prompt reader**, `agent_interaction_prompt`. It reads the live screen and recognises numbered menus, queued questions and terminal prompts. Transcript records are deliberately never treated as authorising input (`rs/host_runtime/interaction.rs:1-2,365-380`). The reader refuses unless the host is Connected, Synced and Fresh (`interaction.rs:209-231`).
- **`pane.send_text` has no precondition.** Its only parameters are `pane_id` and `text` (`control_schema.rs:484-487`, `control.rs:139-143`). Herdr offers no compare-and-write. Status and screen are both observations, and they can change between a check and a write.

So the protocol is enough to **refuse in every state the app can observe**, but **not enough to guarantee** that a prompt cannot appear between the final check and the write. The design makes that window as small as it can, measures it, and documents it. It does not claim absolute protection.

### Status classes

| Class | Definition | Voice send |
|---|---|---|
| **Known-ready** | Status `Idle` or `Done`, host Connected, Synced and Fresh, the status was observed in the current runtime generation, and the live reader finds no interaction prompt | Allowed |
| **Known-busy** | Status `Working`, with the same freshness conditions and no live prompt | Allowed, because this is how barge-in during agent work is delivered. The race risk is highest here, because a working agent may raise a prompt at any moment, so the final checks below also apply. **Decided by the owner** (OD-19) |
| **Known-blocked** | Status `Blocked`, **or** the live reader finds any menu, question or terminal prompt | **Refused** |
| **Unknown** | Status `Unknown`, no status reported, the live reader returns an error, or the agent kind is not on the coverage allowlist | **Refused (fail closed)** |
| **Stale** | Host not Connected, Synced and Fresh, a status from an earlier runtime generation, or the call is Recovering | **Refused (fail safe)**. Covered by D-03 Recovering |

### Check points

All three run inside `voice_submission_current` and the dispatch path (`rs/host_runtime/local_voice.rs:113-146`, which upstream already re-runs before dispatch and before each part of a native write):

1. **Admission:** status class and live reader.
2. **Before the text is inserted** (`pane.send_text`): the status class is checked again, and the live reader is run again, immediately beforehand.
3. **Before Enter** (`pane.send_keys`): the status class is checked again. If a `pane.agent_status_changed` event or a new live prompt arrived while the text was being written, **Enter is not sent**. The submission becomes `uncertain`, because text may now be sitting in a prompt, and the call goes to Held.

### When the guard refuses

- The utterance is **not queued**. It is recorded as `rejected` in the local call history.
- The user hears "The agent is waiting for your approval. Use the screen to answer", or "I can't confirm the agent is ready. Use the screen" for Unknown or Stale.
- The call stays in Listening. Repeat refusals are limited to one message every 30 s.
- **There is no voice approval path.** Approvals happen only through the existing chat controls or the terminal.

### Documented limitation: two race windows

The checks act on **observed** state. Two delays separate what the app last observed from what the pane actually does with the input:

- **State-propagation delay:** the time from a prompt appearing on the host to the app observing it, as `Blocked` or a live prompt. A prompt that exists but has not yet reached the app is invisible to every check.
- **Check-to-effect delay:** the time from the app's last check to the write taking effect in the pane, about one SSH round trip plus Herdr processing (ASSUMPTION).

Together they leave two windows:

| Window | Between | What can go wrong |
|---|---|---|
| **W1 insertion** | Check 2 and the text arriving in the pane | The prompt receives the **characters themselves**. In many TUIs one typed character, such as `y`, `1` or `a`, selects an option with no Enter at all. So the danger begins at insertion, not only at Enter |
| **W2 Enter** | Check 3 and Enter arriving in the pane | The prompt receives Enter, which may accept its default option |

Each window is the propagation delay plus the check-to-effect delay for that step. Both delays are **measured separately** (PT-19 and PT-20), on the rig and against the owner's agents (RIG-03, B-08), and recorded in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#identified-risks) (S1 and S2).

**Dangerous interleavings are exercised only on disposable, non-destructive test agents.** On the rig, the scripted agent's prompts only record which option the input selected, and nothing else happens. When B-08 and RIG-03 use real agent kinds (Claude Code, Codex), they run in a throw-away container with a scratch repository and no credentials. The prompted action is harmless, for example creating an empty file. The test raises a prompt at a scheduled delay after the app's check, sweeping the delay across W1 and W2, and records how often the inserted characters or the Enter were taken as an answer.

**Owner decision (OD-19, partly decided).** Voice sends while `Working` are allowed, with the checks. Unsupported, unknown and stale states fail closed. The residual risk of W1 and W2 is **not accepted** until it has been measured and its practical consequences are understood. It stays an open owner decision, and acceptance of AC-09.6 waits for it.

### Supported agent kinds and prompt mechanisms

Voice submission is **prohibited** unless coverage has been established:

- The app keeps a **coverage allowlist** of agent kinds. An agent kind is added only when B-08 and RIG-03 show that **every** prompt mechanism it is known to use produces `Blocked` or a live prompt that the reader recognises.
- For a pane whose agent kind is not on the allowlist, or cannot be identified, voice submission is **refused at admission**: "Voice isn't enabled for this agent yet. Use the screen." The refusal is recorded as `rejected`. Chat and the terminal stay available.
- A mechanism found later that the app cannot detect removes its agent kind from the allowlist until it is covered.
- Limitation: within an allowed agent kind, a mechanism nobody has seen yet cannot be detected by definition. That is part of the residual risk under OD-19.

### Upstream proposal: conditional submission in Herdr

Closing W1 and W2 needs Herdr to check the condition **at the point of execution**, against its own authoritative state, rather than relying on the client's possibly stale observation. A proposal for upstream Herdr, useful to every remote and automated client:

- An optional precondition on `pane.send_text` and `pane.send_keys`, for example `expect: { agent_status: ["idle", "done", "working"], no_interaction_prompt: true, screen_generation: <n> }`.
- The Herdr server evaluates it atomically with the write, under its own pane lock, using its own agent-status detection and screen state. If it does not hold, the server writes nothing and returns `precondition_failed` with the current state.
- A combined "insert text and Enter" operation, evaluated once, removes the separate W2.
- Honest limit: this is only as authoritative as Herdr's own detection. A prompt the agent draws after Herdr's evaluation but before the agent reads its input remains a smaller residual.

This is filed as a Herdr issue or Discussion after the phase 2 measurements, with the measured windows as evidence. It is **not** an MVP dependency. If Herdr adopts it, D-04 uses it when the host advertises the capability.

### Coverage

The owner's review notes that passing one Claude Code or Codex permission prompt does not prove that every permission mechanism is protected. So:
- B-08 inventories every prompt mechanism of every agent kind the owner uses: Claude Code tool permission menus, plan approval, Codex approval and sandbox prompts, `AskUserQuestion`-style questions, a shell `read -p` y/n prompt in a pane, and any others the owner's agents show.
- B-08 records whether each one produces `Blocked` or a live prompt.
- A mechanism that produces neither is listed as **unprotected**. Its agent kind stays off the coverage allowlist (below) until a Herdr-side status fix or a reader change covers it.

### Tests

- **AUTO-GUARD:** a matrix of every status class against each of the three check points. Status transitions are injected between admission and insertion, and between insertion and Enter.
- **RIG-03:** scripted prompts of each mechanism type; transitions forced at each stage; prompts swept across W1 and W2; propagation (PT-19) and check-to-effect (PT-20) delays measured separately; agent kinds outside the allowlist refused.
- **T-DEV-14:** the owner's real agents.

**Upstream candidate:** yes.

## D-05 Audible connection, delivery and error cues

**Serves:** GAP-04. MVP-03 (AC-03.8), MVP-06 (AC-06.5 to 06.8). D-03, D-04, D-06 and D-07 depend on it.

- Short local cues for Local calls, spoken through the same synthesis path as the existing "Muted" and "Unmuted" announcements (`src/services/voiceConversation.ts`), with chimes from `src/services/voiceCallSounds.ts`:
  - "Connection lost. Reconnecting."
  - "Still reconnecting." (every 60 s)
  - "Reconnected."
  - "Your last message was not sent."
  - "Your last message may not have arrived. Check the screen."
  - "Sent, but I couldn't confirm the agent received it."
  - "Couldn't save your message, so it wasn't sent."
  - "Voice isn't enabled for this agent yet."
  - "The agent is waiting for your approval…"
  - "Call ended: <reason>."
- Cues play only through the call's private output. They are registered as speaker output, so the echo guard (`crates/voice-call-local/src/echo.rs`) cannot take them for user speech.
- Cues are localised and use local TTS only.
- Cues are rate-limited. Apart from "Call ended", they never interrupt a reply that is already playing.
- **Tests:** AUTO-OUTCOME (one cue effect per transition), T-DEV-09.

## D-06 Conversational notifications

**Serves:** GAP-05. MVP-09 (AC-09.1, 09.4, 09.5, 09.7, 09.8), MVP-10 (AC-10.2). The form of the notices follows OD-07.

### Categories

| Cat. | Event | How the app identifies it | Behaviour |
|---|---|---|---|
| **N1** | Reply to a voice prompt | Turn correlated by the submission marker (upstream) | **Speak the reply** (upstream behaviour) |
| **N2** | Reply to a message the user explicitly typed in **the phone's** chat composer during the call | The composer submission is known to the app (upstream: typed messages during a call are spoken and not resent) | **Speak the reply** |
| **N3** | Unsolicited update in the pinned session: background-task output, an orchestrator message, or the reply to something typed **on the desktop** | Assistant output in the pinned session that is not correlated to N1 or N2. The app **cannot** tell a desktop typist from an orchestrator, so both count as N3 | **Announce briefly**: "<tab> update" plus the first sentence, per OD-07. Full text in Chat View |
| **N4** | Another session needs attention | A status change to `Blocked` or `Done`, or a new assistant message, in a session other than the pinned one | **Announce according to the user's per-session preference**, which is off, short notice, or tone (OD-07) |

- The categories describe **delivery**, not content priority. What is "relevant" stays with the agent or orchestrator: they choose what to write or signal (AC-09.7).
- N1 and N2 are the conversation, so they are never queued behind N3 or N4.

### Notice queue semantics (N3 and N4)

| Situation | Behaviour |
|---|---|
| When notices play | Only in **Listening**, with no user speech in progress (VAD idle). Never during Waiting or Speaking for N1 or N2. A notice never creates or completes a turn, and it does not move the next turn's correlation baseline |
| Several updates from one session | Merged into one entry per `(session, category)`, holding the latest content and a count: "Three updates from <tab>" |
| Announcement interrupted by the user's speech | Stops like any reply. Recorded as heard in part, and **not replayed automatically**. The full text is in Chat View. The user's speech becomes a turn as usual |
| Stale entries after a reconnect | Each entry carries the transcript revision or status-transition ID it came from. After resync, an entry whose condition no longer holds is dropped, for example when the agent is no longer blocked or the message is already shown. Entries older than the maximum age (PROPOSED 5 min) are dropped and summarised once as "Updates on screen" |
| Duplicates through different upstream mechanisms | During a call, the notice queue is the **only** speaker. Rust automatic chat speech (`baseline_during_call`, `rs/automatic_chat_speech.rs:146-156`) and native status alerts (`kt/SpeechPlayback.kt:355,363`) feed the queue instead of speaking or deferring. Herdr `pane.agent_status_changed` and the local notifications also feed it. Entries are de-duplicated by `(session, message ID or status-transition ID)`. An item already announced is not replayed after hang-up |
| Overflow (more than 3 entries) | The oldest entry is dropped, and one overflow entry, "More updates on screen", is kept. There is at most one overflow entry, it follows the same between-turns rule, and it plays last. Overflow that arrives during an active turn waits like any other notice |

**Tests (AUTO-NOTICE, RIG-04):** one test for each table row; the categorisation of N1 to N4, including the case where the desktop types into the pinned pane (N3); a reconnect between enqueue and playback; duplicates from two mechanisms. Then T-DEV-14.

**Upstream candidate:** maybe, after a GitHub Discussion, because it changes behaviour.

## D-07 Bounded wait when the earbuds disconnect

**Serves:** GAP-06. MVP-04 (AC-04.3, 04.4), MVP-05. Built if OD-08 chooses "wait" (owner-recommended default: suspend for 60 s, then end safely). Otherwise upstream's "end the call" stays. The earbuds are gone at that point, so the reason shows in the notification and the call history.

- When the private endpoint is lost, **suspend**: the microphone is muted, playback is paused, and the notification reads "Waiting for headset". Touch points: `kt/VoiceTelecomCall.kt:109-126`, `kt/VoiceCallService.kt:53-59`.
- **Never play on the speaker or the earpiece, and never capture from the phone microphone while suspended.**
  - Under Telecom the route may move to the earpiece, so keep the call muted and request the Bluetooth endpoint again (`requestEndpointChange`).
  - Suspending adds the `audio-route` reason, which starts a new dispatch epoch (D-03, S2).
- Wait up to **60 s**, using `RECOVERY_TIMEOUT_MS` (SOURCE `kt/VoiceCallService.kt:276`).
  - If the earbuds return: remove `audio-route` and say "Headset reconnected". The call listens again only if no other reason remains ([composed recovery](#composed-recovery-suspension-reasons)).
  - If not: end the call with upstream's message.
- **Tests:** JVM tests next to `VoiceTelecomCallTest` and `VoiceFocusPolicyTest`. Then T-DEV-07.

## D-08 Local-only build profile, enforced at service boundaries

**Serves:** GAP-11. MVP-07 (AC-07.1 to 07.3, 07.7, 07.8, 07.10, 07.11). The scope and exceptions are defined in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#local-only-mode-scope).

**One compile-time switch.** A single `SWARMMASTER_LOCAL_ONLY=1` build input is exposed to all three layers:

| Layer | How the switch is exposed |
|---|---|
| JavaScript | `app.config.js` `extra` |
| Kotlin | `BuildConfig` field, as upstream already does for `WHIP_TELECOM_ENABLED`, SOURCE `android/app/build.gradle:163` |
| Rust | Cargo feature `local-only` |

The Rust build script currently passes no features (SOURCE `packages/react-native-whip-ssh/rust/build-android.sh:22-26`), so one feature argument has to be added there. The switch is a **build** property. No runtime setting can turn it off.

**Enforcement at the service boundary, not the UI.** Each disabled feature refuses at the function that would perform the effect. These refusals apply equally to settings persisted by an earlier build, to stored credentials, and to direct calls:

| Feature | Boundary that refuses | Notes |
|---|---|---|
| OpenAI (Realtime, live, STT, TTS, global voice, call provider) | Rust entry points: `openai_stt`, `openai_tts`, `realtime_voice` session start, provider selection in `voice_session.rs` and `speech_backend.rs`. Each returns a "disabled in local-only build" error | Under D-16 the code is absent instead |
| Push relay | `rs/app_core/notifications.rs` refuses enable and registration. The JS push-token fetch in `src/services/remoteNotifications.ts` is never called. The relay URL is null | E2EE also defaults to **on** in every profile |
| Update check | `src/services/githubReleases.ts` service function refuses | — |
| Feedback worker | `src/services/feedbackApi.ts` refuses. The URL is null | — |
| RevenueCat and billing | `src/services/revenueCat.ts` configure refuses. The keys are null | — |
| Tailcat | The host runtime refuses the Tailcat transport for every host profile, including persisted ones, with a clear error | The owner uses the separate Tailscale client |
| Phone Use (reverse control) | Agent launch with Phone Use is refused, and the reverse-control server is not started. Browser control, clipboard, location and the Shizuku shell are unreachable (`rs/reverse_control/`) | — |
| App-data backup and Block Store | `WhipBackupAgent` backs up nothing. `CredentialVaultModule` refuses to upload the recovery key. The opt-in is refused | — |
| QR pairing scanner (ML Kit through Play services) | The camera scanner entry is refused. Manual key setup remains | Not needed for the MVP |

The UI also hides each of these, but only as a convenience.

**Static and behavioural checks:**
- AUTO-STATIC: the profile APK contains neither `whip-notify.kosumi.dev` nor any RevenueCat key.
- AUTO-LOCALONLY: unit tests call every boundary in the table directly with the profile on, and expect a refusal.
- T-DEV-16: install a full build, configure every feature, then upgrade in place to the profile build. Each feature must be refused. T-DEV-03 must show no egress.

**What D-08 alone guarantees:** a configuration guarantee **fixed at build time and enforced in code**. The code for the disabled features is still in the APK. See [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#local-only-guarantees).

## D-16 Compile out the OpenAI voice code

**Serves:** GAP-11. MVP-07 (AC-07.7, the architectural guarantee). **Promoted to an intended MVP objective** at the owner's request, **subject to feasibility check F-08** in phase 2. The owner-recommended default for OD-09 is architectural removal.

- **What is known (CONFIRMED by grep at baseline):**
  - The OpenAI code is not isolated. `oai-rt-rs` and `voice-call-openai` are unconditional dependencies (`rust/Cargo.toml:20,43`).
  - Besides the dedicated `openai_stt`, `openai_tts` and `realtime_voice/` modules, **16 shared files** reference them. Among them are `voice_session.rs`, `speech_backend.rs`, `host_runtime.rs`, `agent_sessions.rs`, `voice_handoff.rs`, `voice_chat/transcript.rs`, `host_runtime/realtime_agent/*` and `reverse_control/voice*.rs`.
- **Plan:**
  - Put the OpenAI code behind a Cargo feature, `openai`, in the default feature set, and gate its UniFFI exports. The JS layer hides the provider when the export is absent. D-08 already hides it.
  - **Feature semantics.** Cargo features are additive, so `local-only` cannot switch `openai` off. The two build variants are therefore defined explicitly:

    | Variant | Cargo invocation | Contents |
    |---|---|---|
    | **Full** | The existing default features (upstream behaviour unchanged) | OpenAI included. `local-only` not set |
    | **Local-only** | `--no-default-features --features local-only`, re-listing any other default feature explicitly | OpenAI excluded. Boundary refusals (D-08) active |

  - **Incompatible combinations.** `local-only` together with `openai` is rejected at compile time with `compile_error!` under `#[cfg(all(feature = "local-only", feature = "openai"))]`, because Cargo cannot express mutual exclusion. Before D-16 exists (or after a no-go), the `openai` feature does not exist and `local-only` only activates D-08's refusals.
  - **Build script.** `build-android.sh` chooses the variant from `SWARMMASTER_LOCAL_ONLY` (D-08), so the APK and the Rust library cannot disagree. Gradle passes the same value to `BuildConfig` and JS.
  - **CI for both variants (AUTO-FEATURES):**
    - build and run the Rust tests for the full variant and for the local-only variant
    - `cargo tree --target aarch64-linux-android --no-default-features --features local-only -e normal` lists neither `oai-rt-rs` nor `voice-call-openai`, and `cargo tree -i oai-rt-rs` with the same flags finds nothing
    - a build with both `local-only` and `openai` is expected to fail
    - the local-only APK contains no `api.openai.com` (AUTO-STATIC)
- **F-08 feasibility check:** a spike of at most 2 days that turns the feature off and makes the crate compile. Record the number of `cfg` sites, the files touched and the tests affected.
  - **Go:** about 30 or fewer gated sites, no change to shared behaviour, and Tier 0 green. D-16 is then built in phase 3.
  - **No-go:** keep D-08's boundary refusal for the MVP, and treat D-16 as a requirement before distribution. The owner confirms this under OD-09.
- **Cost:** M to L, plus ongoing merge friction in the shared files. **Upstream candidate:** an "OpenAI-free build" option, proposed in a Discussion.

## D-09 Battery optimisation

**Serves:** GAP-09. MVP-05 (AC-05.5).

- **Stage 1 (documentation only):** set the app to "Unrestricted" battery use, remove it from any OEM sleeping or deep-sleeping lists, and allow auto-start. On OxygenOS (the OnePlus candidate) the exact menu path is recorded in B-10 and T-DEV-11.
- **Stage 2 (conditional):** if B-05, T-DEV-11 or E2E-01 shows the process being killed, add a Settings entry. It checks `PowerManager.isIgnoringBatteryOptimizations` and opens `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`, which needs no new permission.

## D-10 Suspend Local calls on transient focus loss (conditional)

**Serves:** GAP-07. MVP-04 (AC-04.5), MVP-05.

Built only if a navigation prompt or the focus probe ends a Telecom-build call (B-07 or T-DEV-09). It reuses the OpenAI suspend and resume contract (`kt/VoiceCallService.kt:157-161`, `docs/voice-audio-interruptions.md`) through a new Local suspend entry point (`rs/voice_session.rs`, `rs/voice_chat.rs`). The suspension is the `audio-focus` reason of [composed recovery](#composed-recovery-suspension-reasons): it starts a new dispatch epoch, and regaining focus removes only that reason.

## D-11 Wake health probes on network change (conditional)

**Serves:** GAP-10. MVP-06 (AC-06.2).

Built only if B-07 or T-DEV-09 shows that recovery after a handover exceeds PT-14. Extend the existing default-network callback (`TailcatNetworkMonitoring.kt:22-44` → `rs/ssh/tailcat/network.rs:42-60`) so that it wakes every live runtime's health probe (`rs/host_runtime/monitoring.rs`). The probe runs first, and reconnection happens only if it fails. Keepalive values are unchanged.

## D-12 Turn off shake-to-stop during calls (conditional)

**Serves:** GAP-12. MVP-03, MVP-05.

If B-05 or T-DEV-08 records a false trigger, do not register the accelerometer listener while `VoiceCallService.active` is true (`kt/SpeechPlayback.kt:660-674`).

## D-13 Recover from a replaced turn (conditional)

**Serves:** GAP-13. MVP-09 (AC-09.5).

If RIG-03, RIG-04 or E2E-01 shows calls ending with "Another input replaced the matched agent turn", stop correlating that turn instead of failing the call (`rs/voice_chat.rs`, turn matching). Record the outcome `acknowledged-unconfirmed`, announce it, and return to Listening. Nothing is resent.

## D-14 Distribution identity (before any distribution)

**Serves:** GAP-14. Brief §1, §2. Not needed for the owner's private testing, which uses D-17's distinct development ID and owner key.

- Replace every reserved asset and identity string listed in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#branding-reservation).
- Choose the final `applicationId`.
- Repoint or remove the update check.
- Remove the Expo and EAS identity.
- Remove the membership UI.
- Keep `LICENSE`, `THIRD_PARTY_NOTICES.md` and every per-crate notice.

## D-15 Incoming cellular call

**Serves:** GAP-15. Pending OD-16 (owner-recommended default: accept upstream behaviour).

Telecom ends the voice call when a real phone call takes over, because hold is rejected (`kt/VoiceTelecomCall.kt:94-96`). Undispatched input is revoked (D-03 row 7).

---

## Contingency designs

Each contingency is recorded so that a failed feasibility observation does not stall the work. **Potentially essential** means the MVP is blocked if its trigger fires and the contingency fails.

| ID | Trigger | Outline | Size | Status |
|---|---|---|---|---|
| C-1 | B-02: the reference phone has no on-device recogniser that accepts `EXTRA_AUDIO_SOURCE` segmented sessions, or it times out during long silences | App-bundled streaming offline recogniser, for example a sherpa-onnx streaming transducer (Apache-2.0, tens of MB at int8), fed from the existing `AudioRecord` and PCM ingress. New native dependency, model download and licence notices | L | Potentially essential |
| C-2 | B-03: Telecom does not route the earbud microphone | Explicit `AudioManager.setCommunicationDevice()` in `MODE_IN_COMMUNICATION` for capture (`kt/VoiceMediaAudio.kt` and the patched recogniser's `AudioRecord`). Not `startBluetoothSco()`, which is deprecated | M | Potentially essential |
| C-3a | B-06: silence alone cannot meet PT-10, PT-11 and PT-02 | **Smart Turn v3**, upstream's completion-aware end-of-turn model, which upstream compiled out for performance (SOURCE commit `5213494b`). Enabling it takes the existing `smart-turn` Cargo feature (`rust/Cargo.toml:14`), a feature argument in `build-android.sh`, and restoring the `SmartTurnSetting` entry (DOC-CLAIM `docs/voice-chat.md:242-246`). Model: 32 MB, FP32 on CPU, explicit hash-checked download (exception E1). The **feasibility spike** in phase 2 builds this on a branch that is not merged and measures it on the owner's speech. Whether Smart Turn waits longer when an utterance is incomplete, up to a bound, is ASSUMPTION until the spike measures it | M | **Potentially essential** |
| C-3b | C-3a fails, or is too slow or too costly in power | Silence plus a spoken explicit end: a long maximum silence (for example 10 s), and a short, **configurable** end-of-turn phrase such as "send" that ends the turn at once. The phrase is stripped from the prompt. The fallback chosen by the owner if C-3a misses its targets (OD-17, decided) | M | Fallback |
| C-4 | B-05 or E2E-01: the recogniser stops while JS is suspended | A native effect executor for recogniser restarts, which upstream names as the missing piece (DOC-CLAIM `docs/voice-chat.md:163-170`) | L | Potentially essential |
| C-5 | B-04: hands-free barge-in is unavailable or unreliable on the reference device with earbuds. Today barge-in monitoring is enabled only when `AcousticEchoCanceler.isAvailable()` (SOURCE `src/services/composerSpeechInput.ts:117-120`, patch `:139`). Otherwise only the Skip button works, which breaks hands-free use | Resolution path, smallest first. **C-5a:** when the active route is a Bluetooth call headset, allow barge-in monitoring without the platform canceller. The headset does its own echo cancellation in HFP or LE call mode (ASSUMPTION), and the Rust text echo guard stays on. A small change to the gating and the capture source. **C-5b:** tune the interruption thresholds (`INTERRUPTION_*` in `crates/voice-call-local/src/input.rs:8-10`) if attempts are being missed. **C-5c:** a software echo canceller with the playback reference, for example an existing AEC library. This is custom acoustic echo cancellation and is **not** planned now. It is the path if C-5a and C-5b fail. An earbud tap to stop speech may be offered as an **additional** control, but never as a replacement: the owner has decided that speaking to interrupt is fundamental (OD-18, decided) | a: S–M, b: S, c: L | **Potentially essential.** Tested in phase 2, not at acceptance |

## Explicitly not done

Each of these was considered and rejected under brief section 5:

- new STT, TTS or VAD engines, except through a triggered contingency
- custom noise suppression
- custom echo cancellation (unless C-5c is triggered)
- manual SCO code
- changes to the Herdr protocol, the SSH transport or the keepalive values
- new transports, relays or session layers
- removing `notify-relay/`, `whip-notify/` or `feedback-worker/` from the repository
- restarting a call from the lock screen without user action
- voice-driven approvals, or a voice "resend" command
- orchestrator-specific logic
- emulator support
- an x86_64 build
- a comprehensive rebrand before distribution

## Decision-to-requirement map

| Requirement | Decisions and contingencies |
|---|---|
| MVP-01 | None. Upstream kept, guarded by Tier 0 |
| MVP-02 | None. Upstream kept. C-1 contingency |
| MVP-03 | D-02, D-05, D-12, C-3a/b, C-5 |
| MVP-04 | D-01, D-07, D-10, D-15, C-2 |
| MVP-05 | D-07, D-09, D-10, D-12, C-4 |
| MVP-06 | D-03 (delivery states, composed recovery), D-04 (via S0), D-05, D-07, D-10, D-11 |
| MVP-07 | D-01, D-08, D-16, D-17 |
| MVP-08 | None. Upstream kept, and changed only for a reproduced defect |
| MVP-09 | D-04, D-06, D-13 |
| MVP-10 | D-03 (persistence contract), D-06 (N2) |
| Distribution (brief §1, §2) | D-14 |
