# SwarmMaster MVP requirements

These requirements come from the owner's project brief of 2026-12-18 and were revised after the owner's review of the design study (round 1, 2026-12-18). The requirement IDs (MVP-01 to MVP-10) and the acceptance-criterion IDs (`AC-nn.m`) are stable, and other documents cite them. Never renumber them. To retire a criterion, mark it "withdrawn" and keep its ID. New criteria take the next free number in their requirement.

## How to read this document

- **Evidence.** A criterion is **met** only when its acceptance verification in the [traceability matrix](MVP-TEST-PLAN.md#traceability-matrix) passes. Neither an upstream README claim nor a reading of the source code counts. Baseline observations (`B-nn`) record evidence about gaps. They never meet a criterion. Current status per requirement is in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md).
- **Thresholds.** Numeric thresholds are defined once, as `PT-nn` in [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#performance-thresholds), and criteria cite them by ID. A criterion passes against the threshold's **Limit**. The Target is reported but does not gate. Every PT value is **PROPOSED, to be confirmed on the device**: phase 2 baseline measurements set them, and the owner signs them off (OD-14).
- **"The reference device"** is the owner's Android phone with the owner's Bluetooth earbuds. The candidate phone is a OnePlus 11 (Snapdragon 8 Gen 2, 16 GB), Android version to be confirmed (OD-01). The earbuds are still to be confirmed (OD-02).
- **"A voice call"** is upstream Whip's Local voice call, the hands-free conversation mode, bound to one Herdr agent pane and one agent session.
- **"A submission"** is one user utterance (or typed message) with its own identity. Upstream uses the `[Whip local voice <uuid>; …]` marker for this. A submission is tracked from capture to a single recorded outcome (see [MVP-DESIGN.md](MVP-DESIGN.md#delivery-states-and-invariants)).

---

## MVP-01 Preserve existing functionality

Keep and verify the upstream capabilities that the initial vision needs. Do not replace a working upstream implementation without a demonstrated reason.

| ID | Acceptance criterion |
|---|---|
| AC-01.1 | The SwarmMaster build connects to the owner's host over SSH with key authentication. An unknown host key prompts the user. A changed host key is rejected |
| AC-01.2 | It connects to the owner's Herdr through the backend the owner uses (Legacy Herdr or Herdr Core) and lists the workspaces, tabs, panes and agents |
| AC-01.3 | It opens Chat View on an existing agent session and shows that session's history |
| AC-01.4 | It opens the interactive terminal on the same pane and accepts input |
| AC-01.5 | Every agent kind the owner uses (at least Claude Code and Codex) shows in Chat View |
| AC-01.6 | Credentials are kept only in Android Keystore-backed storage. No credential appears in plaintext in the app database, other app files, logs or backups (the [storage policy](SECURITY-PRIVACY.md#storage-policy)) |
| AC-01.7 | All upstream automated gates (Tier 0) pass on every SwarmMaster change |

## MVP-02 Fully on-device speech processing

Speech-to-text (STT) and text-to-speech (TTS) run on the phone. Constraint: reuse upstream's speech implementations and models wherever practical. The remote agent may still use cloud AI services. The local-only rule applies to SwarmMaster's own speech processing and communication.

| ID | Acceptance criterion |
|---|---|
| AC-02.1 | During a voice call, no microphone audio and no recognised text goes to any destination other than the user's SSH host. Evidence is destination-level traffic observation on a controlled network, covering every device UID, not just the app's (see T-DEV-03) |
| AC-02.2 | With the speech models already installed, STT and TTS work with no internet access. This is evidence of offline function, which is a separate claim from AC-02.1 |
| AC-02.3 | No speech API key, account, subscription or remote speech server is needed for a voice call |
| AC-02.4 | If on-device recognition is unavailable, the voice call fails visibly and audibly. It never falls back to a network recogniser |
| AC-02.5 | The selected STT and TTS stay within the limits of PT-01 to PT-05 and PT-15 to PT-17 on the reference device |
| AC-02.6 | Recordings are never saved to storage |

## MVP-03 Natural conversational voice mode

Conversation is continuous, not push-to-talk. The user must not have to touch the phone between ordinary turns.

| ID | Acceptance criterion |
|---|---|
| AC-03.1 | Speech is detected automatically, with no tap for each turn |
| AC-03.2 | The end of a turn is detected automatically, and the completed text is submitted once |
| AC-03.3 | The agent's reply is spoken automatically, and the app returns to listening without a tap |
| AC-03.4 | The user can set the silence duration before submission in Settings, at least over 0.5 to 3.0 s, and the setting takes effect at the next turn |
| AC-03.5 | Pauses inside an utterance do not cause a half-formed turn to be submitted. This covers hesitations up to the configured silence (PT-10) and deliberate thinking pauses in the PT-11 range, which is PROPOSED at 2 to 10 s. A fixed silence threshold alone may not meet this. The mechanism is chosen at the phase 2 gate (D-02 and C-3, OD-17). The targets are not relaxed |
| AC-03.6 | On the reference device with the earbuds, the user can interrupt a spoken reply by speech alone, without touching the phone: stop latency within PT-06, missed interruptions within PT-07. The interrupting words become the next prompt |
| AC-03.7 | Synthesised speech is never transcribed as user input (PT-08). Other false barge-ins stay within PT-09 |
| AC-03.8 | Listening, processing, speaking, disconnected and error states are all shown on screen. Disconnected and error can also be heard |
| AC-03.9 | Voice mode starts only by an explicit user action. It stops by an explicit user action: hang-up on screen, the notification action, or the headset call control |
| AC-03.10 | Three or more ordinary turns in a row need no interaction with the phone |
| AC-03.11 | For a completed utterance, the time from end of speech to submission is within PT-02, measured together with AC-03.5 so that the trade-off between latency and premature submission is visible |

## MVP-04 Bluetooth audio

Conversational voice works with Bluetooth headsets and earbuds. At first, rely on Android's own audio processing and the headset's noise suppression.

| ID | Acceptance criterion |
|---|---|
| AC-04.1 | During a voice call, input comes from the earbud microphone. This is confirmed both by the active input device in `dumpsys audio` and by a test with the phone microphone covered |
| AC-04.2 | Synthesised speech plays only through the selected output (the earbuds) |
| AC-04.3 | The app never switches to the phone speaker or the phone microphone without the user asking |
| AC-04.4 | If the earbuds disconnect, the call does not play audio on the speaker or capture from the phone microphone. Behaviour follows OD-08: end the call, or suspend for a bounded time and resume. The outcome shows in the call notification. With the bounded wait, it is also spoken when the earbuds return |
| AC-04.5 | A transient interruption, such as a navigation prompt or another app's short focus request, does not end the call |
| AC-04.6 | All of the above hold for the whole continuous session in E2E-01 |
| AC-04.7 | No custom noise-suppression subsystem is added unless a device test shows it is essential |

## MVP-05 Background and screen-locked operation

The app uses Android's foreground-service, microphone-permission, notification, audio-focus and lifecycle mechanisms, and respects the platform's security and privacy restrictions.

| ID | Acceptance criterion |
|---|---|
| AC-05.1 | A voice call keeps capturing and speaking for 60 minutes with the screen locked and the phone in a pocket, and the OS never terminates it (PT-18) |
| AC-05.2 | The call survives switching to another app and back. It stays the same call, with the same owner |
| AC-05.3 | While the call is active, an ongoing notification shows that the microphone is in use and offers hang-up and mute |
| AC-05.4 | The call cannot start without a user action in the foreground. It can be stopped from the lock screen |
| AC-05.5 | The reference device's manufacturer battery management is checked and the required settings are documented. No OEM kill happens in E2E-01 |

## MVP-06 Connectivity and session continuity

The app uses the existing SSH connectivity, including over an independently installed Tailscale client. Constraint: prefer the existing SSH and Herdr capabilities, and add no new transport protocol in the MVP.

| ID | Acceptance criterion |
|---|---|
| AC-06.1 | After a network outage shorter than the OD-10 limit, the app reconnects to the same Herdr session automatically, and the voice call is still alive. Tested with 20 s, 90 s and 5 min outages, recovering within PT-13 |
| AC-06.2 | A handover from Wi-Fi to mobile data and back, during a voice call, leaves the call usable within PT-14 |
| AC-06.3 | After reconnection, the conversation continues in the same agent session with its context. No new agent session is created |
| AC-06.4 | Every submission has a unique identity and reaches exactly one recorded outcome. **At most once:** no submission is written to the pane more than once, verified from a log of the writes themselves, independently of the agent's history. A retry of an attempt that definitely never reached Herdr is not a write. **Honest outcomes:** the app distinguishes transport acknowledgement (Herdr accepted the write) from confirmed consumption (the submission's marker observed in the agent's history), and never reports more certainty than it has. **Transcript presence** in every reconnect scenario: `confirmed` exactly once; `acknowledged-unconfirmed` and `uncertain` at most once (the agent may never have consumed the text); `cancelled`, `rejected` and `not-delivered` never. See [delivery states](MVP-DESIGN.md#delivery-states-and-invariants) |
| AC-06.5 | When delivery is uncertain, the app says so (on screen, and aloud during a voice call) and never reports success |
| AC-06.6 | During hands-free use, disconnected, reconnecting and reconnected states can be heard |
| AC-06.7 | A short outage does not end the voice call. A call that does end because the limit was exceeded says so aloud |
| AC-06.8 | An utterance captured but not dispatched before or during an outage is cancelled, is never sent after reconnection, and is reported to the user as not sent |
| AC-06.9 | A submission that Herdr acknowledged before an outage, but whose consumption was not yet observed, is recovered after reconnection when its marker is found in the agent's history: it becomes `confirmed` and its reply is spoken. When the marker is not found, the user is told the message was sent but could not be confirmed, and it is never resent |
| AC-06.10 | Listening and submission are allowed only while **every** prerequisite holds: the call is active, the pinned session is valid, connectivity has recovered, the private audio route is available, audio focus permits capture, and no unresolved uncertain submission is pending. Resolving one recovery condition never clears another. Tested with overlapping conditions, including the sequence: submit; connectivity lost during dispatch (delivery uncertain); earbuds disconnect; connectivity returns; earbuds reconnect. Capture stays closed until the uncertain submission is resolved. See [composed recovery](MVP-DESIGN.md#composed-recovery-suspension-reasons) |

## MVP-07 Privacy and local-only mode

Provide a strict local-only mode for speech processing and for SwarmMaster's own communication infrastructure. Its exact scope and exceptions are defined in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#local-only-mode-scope).

| ID | Acceptance criterion |
|---|---|
| AC-07.1 | Local-only mode has no automatic fallback to any cloud speech provider |
| AC-07.2 | No relay, application-specific account or cloud service is needed to use the app |
| AC-07.3 | In local-only mode, a full session sends no microphone audio, transcript or terminal content to any destination outside the local-only scope. Destinations are observed at the network level on a controlled network (T-DEV-03). Only the listed exceptions are allowed |
| AC-07.4 | No telemetry is mandatory, and the build contains no analytics or crash-reporting SDK |
| AC-07.5 | When local speech is unavailable, the app fails clearly and offers no cloud option |
| AC-07.6 | Storage follows the [storage policy](SECURITY-PRIVACY.md#storage-policy): credentials only in Keystore-backed storage; conversation text only in the designated private history, transcript-cache and send-queue stores, never in diagnostic logs and, in the local-only profile, never in backups; no persistent microphone audio |
| AC-07.7 | SECURITY-PRIVACY.md says which local-only properties are configuration guarantees and which are architectural, and the build matches what it says |
| AC-07.8 | Every upstream cloud integration, fallback or telemetry path has a recorded disposition: kept, exception, disabled at the service boundary, or removed |
| AC-07.9 | No paid service is needed beyond the user's own coding-agent subscriptions |
| AC-07.10 | In the local-only profile, every disabled feature is refused at its service boundary, not only hidden in the UI. This also holds for settings persisted by an earlier build, credentials already stored, and direct invocation of the feature's entry points |
| AC-07.11 | The local-only profile disables Phone Use (reverse control), Tailcat, app-data backup and Block Store, and the other privileged integrations listed in SECURITY-PRIVACY.md that the MVP does not need |
| AC-07.12 | Any build that will hold real credentials is signed with an owner-controlled key kept outside the repository. A build signed with the public preview key is used only with disposable credentials and test infrastructure |

## MVP-08 Physical keyboard and visual interaction

Keep touch, software-keyboard and physical-keyboard interaction with the existing chat and terminal interfaces.

| ID | Acceptance criterion |
|---|---|
| AC-08.1 | The touchscreen and the software keyboard work in Chat View and in the terminal |
| AC-08.2 | An external physical keyboard (USB or Bluetooth) works in the terminal and in the chat composer: letters, Enter, Esc, Tab and Shift-Tab, arrows, Backspace and Delete |
| AC-08.3 | Modifier chords work in the terminal: Ctrl-C, Ctrl-D, Ctrl-Z, Ctrl-R, Alt with arrows, Ctrl with arrows, and the function keys |
| AC-08.4 | Physical-keyboard shortcuts still work while a voice call is active |
| AC-08.5 | Keyboard handling changes only for a defect that a test reproduces |

## MVP-09 Agent response and notification handling

Voice mode supports real two-way communication with the connected agent. Constraint: prefer upstream's existing agent event mechanisms.

| ID | Acceptance criterion |
|---|---|
| AC-09.1 | The agent's prose replies to a spoken turn are spoken (category N1) |
| AC-09.2 | Raw terminal escape sequences, tool output, reasoning, large logs and code blocks are never spoken |
| AC-09.3 | The full text of every reply stays available in Chat View |
| AC-09.4 | During a voice call, events in categories N3 and N4 are announced briefly between turns, in the form OD-07 sets. N3 is an unsolicited update in the pinned session. N4 is another session needing attention, announced according to the user's per-session preference |
| AC-09.5 | An event that arrives mid-turn does not corrupt that turn: no prompt is lost, no two prompts merge, and the call does not end |
| AC-09.6 | A spoken utterance is never sent while the pinned agent is known to be blocked or showing a live interaction prompt, or while its status is unknown or stale. The guard is checked at admission, before the text is inserted and before Enter is sent. The residual window between the final check and the write, which the Herdr protocol cannot close, is measured and documented. It is not claimed to be zero. The guard is tested against every permission mechanism of every agent kind the owner uses |
| AC-09.7 | Notification priority and selection stay with the remote agent or orchestrator. The app has no orchestrator-specific logic |
| AC-09.8 | The notice queue behaves as specified for: repeated updates from one session, interrupted announcements, stale entries after reconnect, duplicates arriving through different upstream mechanisms, and overflow during an active turn (see [MVP-DESIGN.md](MVP-DESIGN.md#d-06-conversational-notifications)) |

## MVP-10 Conversation continuity

The user can switch between voice, visual chat and terminal, and between desktop and phone, as far as Herdr and the agent allow.

| ID | Acceptance criterion |
|---|---|
| AC-10.1 | Moving from voice to Chat View to the terminal and back on the phone keeps the same agent session ID. No new session is created |
| AC-10.2 | A message typed in the phone's chat composer during a voice call is sent once, and its reply is spoken (category N2) |
| AC-10.3 | Work started from the desktop terminal in a Herdr pane can be continued from the phone (voice, chat or terminal) in the same session, and the reverse also works |
| AC-10.4 | Ending a voice call, for any reason, loses no conversation text that the retention guarantee covers. Every utterance, including cancelled, rejected and uncertain ones, is recorded in the local voice-call history **before** it is dispatched, and its outcome is added when known. Consumed submissions and their replies are also in the agent's own history and in Chat View. Retention is bounded, not unlimited: the bound, the eviction order, process death, storage exhaustion and explicit deletion behave as stated in the [persistence contract](MVP-DESIGN.md#persistence-contract) |
| AC-10.5 | An undelivered or rejected utterance can be recovered by hand, for example copied into the composer as a draft. It is never sent again without an explicit user send |

---

## MVP definition of done

The MVP is complete when **all** of the following hold. This is the same condition as Gate 6 in [MVP-IMPLEMENTATION-PLAN.md](MVP-IMPLEMENTATION-PLAN.md#gate-6-mvp-complete):

1. The automated gates (Tier 0) are green for the release commit.
2. The server-rig tests RIG-01 to RIG-04 pass.
3. The device acceptance tests T-DEV-01 to T-DEV-16 pass against the signed-off PT limits.
4. The security and privacy inspections INSP-01 to INSP-08 pass.
5. Every acceptance criterion is verified as listed in the [traceability matrix](MVP-TEST-PLAN.md#traceability-matrix), and any residual risk that needs an owner decision (OD-19) has been decided.
6. **E2E-01** ([MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#e2e-01-one-hour-walk)) passes on the reference device.

E2E-01 is the culminating test: a natural, hands-free voice conversation with an existing Herdr-managed agent session, held over Bluetooth earbuds during a one-hour walk with the screen locked. On its own it does not establish every security, storage or delivery property; items 1 to 5 do.

The walk must include:
- several conversational turns
- thinking pauses
- interruptions of spoken replies
- relevant agent notifications
- temporary loss and recovery of connectivity
- switching between voice and visual interaction

It must show:
- no unintended duplicate submissions
- no cloud speech processing and no application-specific relay
- latency, battery use and thermal behaviour within the signed-off PT limits

## Scope constraints (apply to every requirement)

- Android first, for the personal Herdr workflow.
- None of the following: a general-purpose multiplexer client, new transports, enterprise remote access, remote speech inference, custom orchestration, a comprehensive rebrand, speculative abstractions.
- No work-computer connectivity.
- Every architectural change must cite the requirement ID that needs it.
