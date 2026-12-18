# SwarmMaster MVP requirements

These requirements come from the owner's project brief of 2026-12-18. The ten requirement IDs (MVP-01 to MVP-10) and the acceptance-criterion IDs (`AC-nn.m`) are stable. Other documents cite them, so never renumber them. To retire a criterion, mark it "withdrawn" and leave its ID in place.

## How to read this document

- **Evidence.** A criterion is **met** only when the test named in its "Verified by" column passes. Test IDs are defined in [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md). Neither an upstream README claim nor a source-code reading counts as meeting a criterion. Current status per requirement is in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md).
- **Thresholds.** Numeric thresholds marked **PROPOSED** are starting targets from the design study (see [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#performance-thresholds)). Each one must be confirmed or adjusted by a baseline measurement on the reference device before it can gate the MVP. The owner signs them off (decision OD-14).
- **"The reference device"** is the owner's Snapdragon 8 Gen 2 Android phone with the owner's Bluetooth earbuds (decisions OD-01 and OD-02).
- **"A voice call"** is upstream Whip's Local voice call, the hands-free conversation mode, bound to one Herdr agent pane.

---

## MVP-01 Preserve existing functionality

Keep and verify the upstream capabilities that the initial vision needs. Do not replace a working upstream implementation unless there is a demonstrated reason.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-01.1 | The SwarmMaster build connects to the owner's host over SSH with key authentication. An unknown host key prompts the user. A changed host key is rejected | AUTO-SSH, T-DEV-01 |
| AC-01.2 | It connects to the owner's Herdr through the backend the owner uses (Legacy Herdr or Herdr Core), and lists the workspaces, tabs, panes and agents | AUTO-HERDR, T-DEV-01 |
| AC-01.3 | It opens Chat View on an existing agent session and shows that session's history | T-DEV-01 |
| AC-01.4 | It opens the interactive terminal on the same pane and accepts input | T-DEV-01 |
| AC-01.5 | Every agent kind the owner uses (at least Claude Code and Codex) shows in Chat View | T-DEV-01 |
| AC-01.6 | Credentials stay in Android Keystore-backed storage. No credential appears in plaintext in the app database, logs or backups | AUTO-UNIT, T-DEV-12 |
| AC-01.7 | All upstream automated gates (Tier 0) pass on every SwarmMaster change | AUTO-ALL |

## MVP-02 Fully on-device speech processing

Speech-to-text (STT) and text-to-speech (TTS) run on the phone. Constraint: reuse upstream's speech implementations and models wherever practical. The remote agent may still use cloud AI services. The local-only rule applies to SwarmMaster's own speech processing and communication.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-02.1 | During a voice call, the app sends no microphone audio off the device. A traffic measurement during a 10-minute call shows only SSH (and Tailscale's own) traffic, at a volume consistent with text only | T-DEV-03 |
| AC-02.2 | With the speech models already installed, STT and TTS work with no internet access. The test runs in airplane mode, with only a local network path to the host | T-DEV-02 |
| AC-02.3 | No speech API key, account, subscription or remote speech server is needed for a voice call | Inspection of the setup procedure, T-DEV-02 |
| AC-02.4 | When on-device recognition is not available, the voice call fails visibly and audibly. It never falls back to a network recogniser | AUTO-UNIT, T-DEV-02 |
| AC-02.5 | The chosen STT and TTS meet the latency, memory, battery and thermal thresholds in MVP-TEST-PLAN.md (PROPOSED, confirm on device) | T-DEV-10, E2E-01 |
| AC-02.6 | Recordings are never saved to storage | AUTO-UNIT, inspection |

## MVP-03 Natural conversational voice mode

The voice mode is a continuous conversation, not push-to-talk.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-03.1 | Speech is detected automatically. Each turn needs no tap | AUTO-VOICE, T-DEV-04 |
| AC-03.2 | The end of a turn is detected automatically after a silence, and the completed text is submitted once | AUTO-VOICE, T-DEV-04 |
| AC-03.3 | The agent's reply is spoken automatically, and the app goes back to listening without a tap | T-DEV-04 |
| AC-03.4 | The user can set the silence duration before submission in Settings, at least over 0.5 to 3.0 s, and the setting takes effect | AUTO-VOICE (new test), T-DEV-05 |
| AC-03.5 | With the chosen silence setting, a thinking pause shorter than that setting does not split a turn. Premature end-of-turn rate is at most 1 in 20 turns (PROPOSED) | T-DEV-05 |
| AC-03.6 | Speaking over a reply stops playback within 600 ms at p50 and 1,000 ms at p95 (PROPOSED). The interrupting words become the next prompt | AUTO-VOICE, T-DEV-06 |
| AC-03.7 | Synthesised speech is never transcribed as user input: 0 self-triggered prompts in 10 long replies, on earbuds and on the phone speaker (PROPOSED) | AUTO-VOICE, T-DEV-06 |
| AC-03.8 | Listening, processing, speaking, disconnected and error states are shown visually, and the disconnected and error states can also be heard | T-DEV-04, T-DEV-08 |
| AC-03.9 | Voice mode starts only by an explicit user action and stops by an explicit user action: on-screen hang-up, the notification action, or the headset call control | T-DEV-04 |
| AC-03.10 | Three or more ordinary turns in a row need no interaction with the phone | T-DEV-04, E2E-01 |

## MVP-04 Bluetooth audio

Conversational voice works with Bluetooth headsets and earbuds. At first, rely on Android's own audio processing and the headset's noise suppression.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-04.1 | During a voice call, the Bluetooth earbud microphone is used for input, as confirmed by the active input device in `dumpsys audio` and by a covered-phone-microphone test | T-DEV-07 |
| AC-04.2 | Synthesised speech plays only through the selected output (the earbuds) | T-DEV-07 |
| AC-04.3 | The app never switches to the phone speaker or the phone microphone without the user asking | T-DEV-07 |
| AC-04.4 | When the earbuds disconnect, the call does not play audio on the speaker. The resulting behaviour (end the call, or suspend for a bounded time and resume) matches the owner's decision OD-08. The outcome shows in the call notification. With the bounded wait, the app also speaks when the earbuds return | T-DEV-07 |
| AC-04.5 | A transient audio interruption, such as a navigation prompt or a short focus request from another app, does not end the call | T-DEV-09 |
| AC-04.6 | All of the above hold for the whole continuous voice session in E2E-01 | E2E-01 |
| AC-04.7 | No custom noise-suppression subsystem is added unless a device test shows it is essential | Design review |

## MVP-05 Background and screen-locked operation

Use Android's foreground-service, microphone-permission, notification, audio-focus and lifecycle mechanisms, and respect the platform's security and privacy restrictions.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-05.1 | A voice call keeps capturing and speaking with the screen locked and the phone in a pocket for 60 minutes, with no termination caused by the OS | T-DEV-08, E2E-01 |
| AC-05.2 | The call survives switching to another app and back, with the same call and the same owner | T-DEV-08 |
| AC-05.3 | While the call is active, an ongoing notification shows that the microphone is in use and offers hang-up and mute | T-DEV-08 |
| AC-05.4 | The call cannot start without a user action in the foreground, and the user can stop it from the lock screen | T-DEV-08 |
| AC-05.5 | The reference device's manufacturer battery management has been checked, and the required settings are documented. No OEM kill happens in E2E-01 | T-DEV-11 |

## MVP-06 Connectivity and session continuity

Uses the existing SSH connectivity, including over an independently installed Tailscale client. Constraint: prefer the existing SSH and Herdr capabilities, and add no new transport protocol in the MVP.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-06.1 | After a network outage of up to 90 s (PROPOSED; final limit per decision OD-10), the app reconnects to the same Herdr session on its own | RIG-02, T-DEV-09 |
| AC-06.2 | A Wi-Fi to mobile data handover, and back, during a voice call leaves the call usable. The time from handover to working again is measured and stays within the threshold (PROPOSED, ≤ 60 s) | T-DEV-09 |
| AC-06.3 | After reconnection, the conversation continues in the same agent session with its context. No new agent session is created | RIG-02, T-DEV-09 |
| AC-06.4 | No message or command is submitted twice in any reconnect scenario (count of agent-side prompts equals spoken turns) | AUTO-DELIVERY, RIG-02, T-DEV-09 |
| AC-06.5 | When delivery is uncertain, the app says so (visually and audibly during a voice call) and never reports success | AUTO-DELIVERY, T-DEV-09 |
| AC-06.6 | Disconnected, reconnecting and reconnected states can be heard during hands-free use | T-DEV-09 |
| AC-06.7 | A short outage does not end the voice call. A call that does end because the limit was passed says so audibly | AUTO-VOICE (new test), T-DEV-09 |

## MVP-07 Privacy and local-only mode

Provide a strict local-only mode for speech processing and for SwarmMaster's own communication infrastructure.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-07.1 | Local-only mode has no automatic fallback to any cloud speech provider | AUTO-UNIT, T-DEV-03 |
| AC-07.2 | No relay, application-specific account or cloud service is needed to use the app | Setup inspection, T-DEV-03 |
| AC-07.3 | In local-only mode, a full session sends no microphone audio, transcripts or terminal contents to any destination other than the user's SSH host | T-DEV-03 |
| AC-07.4 | The app has no mandatory telemetry, and no analytics or crash-reporting SDK is in the build | AUTO-STATIC |
| AC-07.5 | When local speech is unavailable, the app fails clearly and offers no cloud option | T-DEV-02 |
| AC-07.6 | Connection credentials are stored only in Keystore-backed storage. Diagnostic logs hold no credentials, transcript text or audio | AUTO-UNIT, T-DEV-12 |
| AC-07.7 | SECURITY-PRIVACY.md states which local-only properties are configuration guarantees and which are architectural guarantees, and the build matches that statement | AUTO-STATIC, review |
| AC-07.8 | Every upstream cloud integration, fallback or telemetry path has a recorded disposition: disabled, isolated or removed | SECURITY-PRIVACY.md inventory |
| AC-07.9 | The app needs no paid service beyond the user's own coding-agent subscriptions | Setup inspection |

## MVP-08 Physical keyboard and visual interaction

Keep touch, software-keyboard and physical-keyboard interaction with the existing chat and terminal interfaces.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-08.1 | The touchscreen and the software keyboard work in Chat View and in the terminal | T-DEV-13 |
| AC-08.2 | An external physical keyboard (USB or Bluetooth) works in the terminal and the chat composer: letters, Enter, Esc, Tab and Shift-Tab, arrows, Backspace and Delete | AUTO-KEYS, T-DEV-13 |
| AC-08.3 | Modifier chords work in the terminal: Ctrl-C, Ctrl-D, Ctrl-Z, Ctrl-R, Alt and arrow, Ctrl and arrow, and the function keys | AUTO-KEYS, T-DEV-13 |
| AC-08.4 | Physical-keyboard shortcuts are unaffected while a voice call is active | T-DEV-13 |
| AC-08.5 | Changes to keyboard handling are made only for a defect a test reproduces | Design review |

## MVP-09 Agent response and notification handling

Voice mode supports real two-way communication with the connected agent. Constraint: prefer upstream's existing agent event mechanisms.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-09.1 | The agent's prose replies to a spoken turn are spoken | T-DEV-04 |
| AC-09.2 | Raw terminal escape sequences, tool output, reasoning, large logs and code blocks are never spoken | AUTO-SPEECH, T-DEV-04 |
| AC-09.3 | The full text of every reply stays available in Chat View | T-DEV-04 |
| AC-09.4 | During a voice call, relevant unsolicited agent output is announced between turns, in the form the owner chooses (OD-07). Examples: the pinned agent finished, is blocked or needs input, or a message arrived that the user did not prompt | AUTO-VOICE (new test), RIG-03, T-DEV-14 |
| AC-09.5 | An announcement that arrives mid-turn does not corrupt the turn in progress: no lost prompt, no merged prompt, no ended call | AUTO-VOICE (new test), T-DEV-14 |
| AC-09.6 | While the pinned agent is waiting for an approval, permission or question answer, a spoken utterance is never typed into that prompt. The user is told the agent is waiting, and must act through chat or the terminal | AUTO-UNIT (new test), RIG-03, T-DEV-14 |
| AC-09.7 | Notification priority and selection stay with the remote agent or orchestrator. The app has no orchestrator-specific logic | Design review |

## MVP-10 Conversation continuity

The user can switch between voice, visual chat and terminal, and between desktop and phone, subject to what Herdr and the agent support.

| ID | Acceptance criterion | Verified by |
|---|---|---|
| AC-10.1 | Switching from voice to Chat View to the terminal and back, on the phone, keeps the same agent session ID, and no new session is created | T-DEV-15 |
| AC-10.2 | A message typed in the chat composer during a voice call is sent once and its reply is spoken | T-DEV-15 |
| AC-10.3 | Work started from the desktop terminal in a Herdr pane can be continued from the phone (voice, chat or terminal) in the same session, and the reverse also works | T-DEV-15 |
| AC-10.4 | A voice call that ends for any reason loses no conversation text. The text remains in the agent's own history and in Chat View | T-DEV-15 |

---

## MVP definition of done

The MVP is complete when **E2E-01** ([MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#e2e-01-one-hour-walk)) passes on the reference device. In E2E-01, the user holds a natural, hands-free voice conversation with an existing Herdr-managed agent session over Bluetooth earbuds, during a one-hour walk, with the screen locked. The run must include:

- several conversational turns
- thinking pauses
- interruptions of spoken replies
- relevant agent notifications
- temporary loss and recovery of connectivity
- switching between voice and visual interaction

It must also show:

- no unintended duplicate submissions
- no cloud speech processing and no application-specific relay
- latency, battery use and thermal behaviour within the confirmed thresholds

## Scope constraints, which apply to every requirement

- Android first, for the personal Herdr workflow.
- No general-purpose multiplexer client, no new transports, no enterprise remote access, no remote speech inference, no custom orchestration, no comprehensive rebrand and no speculative abstractions.
- No work-computer connectivity.
- Every architectural change must cite the requirement ID that needs it.
