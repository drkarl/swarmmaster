# MVP test plan

This plan verifies every acceptance criterion in [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md). Evidence labels are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels). The phases are those of [MVP-IMPLEMENTATION-PLAN.md](MVP-IMPLEMENTATION-PLAN.md).

**Principle:** automate everything below the microphone, measure everything above it with the app's own diagnostics, and keep the manual walk short and scripted.

## Kinds of verification

| Kind | IDs | When | Pass or fail? |
|---|---|---|---|
| Automated gates | `AUTO-*` | Every change (Tier 0) | Yes |
| Server rig | `RIG-nn` | Every change to delivery, the guard or notifications | Yes |
| Inspections | `INSP-nn` | At the named phase, and for each relevant PR | Yes |
| **Baseline observations** | `B-nn` | Phase 2, on the unmodified upstream app (D-01 profile, D-17 identity) | **No.** Each records evidence against an expected outcome. An expected failure confirms a gap |
| **Acceptance tests** | `T-DEV-nn` | Phase 6. Also as spot-checks after the fix each one covers | Yes, against the PT **Limit** values |
| End to end | `E2E-00`, `E2E-01` | Phase 6 | Yes. E2E-01 is the culminating test, one part of the [definition of done](MVP-REQUIREMENTS.md#mvp-definition-of-done) |

## Tier 0: automated gates

At the baseline commit, the gates marked "baseline" were green (CONFIRMED in the design study). Gates marked "added by" join Tier 0 when their decision lands. Tier 0 is therefore defined per commit, and **AUTO-STATIC is not part of the baseline**.

| ID | Command or content | Covers | Status |
|---|---|---|---|
| AUTO-TS | `npx tsc --noEmit` | Type safety | baseline |
| AUTO-LINT | `npm run lint` | Lint | baseline |
| AUTO-JEST | `npx jest --ci --maxWorkers=4` (307 suites, 4,282 tests at baseline) | JS logic | baseline |
| AUTO-UNIT | `android/gradlew -p android :expo-whip-terminal-input:testDebugUnitTest app:testDebugUnitTest` | Kotlin units | baseline |
| AUTO-KEYS | Within AUTO-UNIT: `TerminalKeyEncoderTest`, the IME connection tests and the input view tests | MVP-08 | baseline |
| AUTO-VOICE | `cargo test --locked` in `crates/voice-call-local` (30 tests), `audio-ingress`, `mobile-speech`, `speech-timeline`, `voice-call-controls` and `voice-call-media` | Turn policy, barge-in, echo guard | baseline |
| AUTO-SPEECH | The `chat_speech` tests within AUTO-RUST | Speech filtering | baseline |
| AUTO-RUST | `cargo test --locked --manifest-path packages/react-native-whip-ssh/rust/Cargo.toml -- --test-threads=1`. Needs `openssh-client`. **Serial only**: run in parallel it gives about 33 false failures (SOURCE `.github/workflows/ci.yml:221-222`) | Rust core | baseline |
| AUTO-DELIVERY | Within AUTO-RUST: `terminal_submissions`, the `host_runtime` reconnect tests, the replay tests | Upstream delivery semantics | baseline |
| AUTO-SSH | Pinned podman OpenSSH, then `cargo test --locked live_openssh_feature_matrix -- --ignored` | SSH, host keys, SFTP | baseline |
| AUTO-HERDR | `scripts/fetch-herdr-core-test.sh <dir>`, then `WHIP_HC_TEST_BINARY=<dir>/hc cargo test --lib hc_transport::tests -- --ignored --test-threads=1` | Herdr Core over SSH | baseline |
| AUTO-EOT | Silence clamp, pause handling, next-turn application. Smart Turn tests if C-3a is built | AC-03.4, AC-03.5 | added by D-02 |
| AUTO-OUTCOME | One test per delivery-state row and per invariant I1 to I7, under each interleaving listed in D-03, including an agent killed after `Accepted` and a definitely-unsent retry. Persistence contract: recorded before dispatch, eviction order (including a full history of non-`confirmed` entries), a pending entry at restart, a failed history write blocking dispatch. One cue per transition | AC-06.4 to 06.9, AC-10.4 | added by D-03, D-05 |
| AUTO-SUSPEND | Every ordering of adding and removing each pair and triple of suspension reasons, asserting S0 and S1 after every step. The owner's five-step sequence as a named test | AC-06.10 | added by D-03, D-07, D-10 |
| AUTO-GUARD | Each status class against each of the three check points, with status transitions injected between the check points. Agent kinds outside the coverage allowlist refused at admission | AC-09.6 | added by D-04 |
| AUTO-NOTICE | Categories N1 to N4. Every queue-semantics row in D-06 | AC-09.4, 09.5, 09.8, 10.2 | added by D-06 |
| AUTO-LOCALONLY | With the profile on, call every service boundary in D-08's table directly and expect a refusal. Persisted settings and stored credentials do not re-enable anything | AC-07.1, 07.10, 07.11 | added by D-08 |
| AUTO-FEATURES | Rust build and tests for the full and the local-only feature variants. `cargo tree --target aarch64-linux-android` for the local-only variant lists neither `oai-rt-rs` nor `voice-call-openai`. A build with both `local-only` and `openai` fails | AC-07.4, 07.7 | added by D-16 |
| AUTO-STATIC | The profile APK contains neither `whip-notify.kosumi.dev` nor any RevenueCat key. The dependency list contains no analytics or crash SDK. With D-16: no `api.openai.com` in the APK and no `oai-rt-rs` in `cargo tree` | AC-07.4, 07.7 | added by D-08, D-16 |
| AUTO-ALL | Every gate current at the commit | AC-01.7 | — |

Known flakes (CONFIRMED): `realtime_voice::microphone::tests::reconnect_and_rotation_…` and `reverse_control::tests::ssh_reconnect_preserves_…` fail under parallel load and pass when run alone.

### Build recipe

The unmodified baseline was built in a rootless podman container (Ubuntu 24.04, the pinned toolchain, free tools only) and produced a working release APK (CONFIRMED). Three fixes were applied at run time during the study:

- `cmake` added to `PATH`
- `CXX_aarch64_linux_android` set
- `openssh-client` installed

The consolidated file below folds all three in. **It has not been built as a single file**, so its reproducibility is an ASSUMPTION until phase 1 item E-04 builds it.

```dockerfile
# Containerfile — podman build -t swarmmaster-android-build -f Containerfile .
FROM docker.io/library/ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl unzip xz-utils git build-essential pkg-config python3 \
    openjdk-17-jdk-headless libwebp-dev patch openssh-client && rm -rf /var/lib/apt/lists/*
ARG NODE_VERSION=24.18.0
RUN curl -fsSL https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.xz | tar -xJ -C /opt && \
    ln -s /opt/node-v${NODE_VERSION}-linux-x64/bin/* /usr/local/bin/
ENV RUSTUP_HOME=/opt/rustup CARGO_HOME=/opt/cargo PATH=/opt/cargo/bin:$PATH
RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain 1.100.1 \
    -t aarch64-linux-android -c clippy -c rustfmt
ENV ANDROID_HOME=/opt/android-sdk ANDROID_SDK_ROOT=/opt/android-sdk
RUN mkdir -p $ANDROID_HOME/cmdline-tools && cd /tmp && \
    curl -fsSL -o clt.zip https://dl.google.com/android/repository/commandlinetools-linux-14742923_latest.zip && \
    unzip -q clt.zip -d $ANDROID_HOME/cmdline-tools && \
    mv $ANDROID_HOME/cmdline-tools/cmdline-tools $ANDROID_HOME/cmdline-tools/latest && rm clt.zip
ENV PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmake/3.22.1/bin:$PATH
RUN yes | sdkmanager --licenses >/dev/null && \
    sdkmanager "platform-tools" "platforms;android-36" "platforms;android-37.0" "build-tools;37.0.0" \
               "ndk;27.1.12297006" "cmake;3.22.1"
ENV ANDROID_NDK_ROOT=$ANDROID_HOME/ndk/27.1.12297006 ANDROID_NDK_HOME=$ANDROID_HOME/ndk/27.1.12297006
ENV NDK_BIN=$ANDROID_NDK_ROOT/toolchains/llvm/prebuilt/linux-x86_64/bin
ENV CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER=$NDK_BIN/aarch64-linux-android24-clang \
    CC_aarch64_linux_android=$NDK_BIN/aarch64-linux-android24-clang \
    CXX_aarch64_linux_android=$NDK_BIN/aarch64-linux-android24-clang++ \
    AR_aarch64_linux_android=$NDK_BIN/llvm-ar \
    CFLAGS_aarch64_linux_android=--target=aarch64-none-linux-android24
WORKDIR /src
```

Run it with `podman run --rm -v "$PWD:/src" -w /src …`. Mount the npm, Gradle and Cargo caches from **outside** the repository.

| Step | Command | Baseline result |
|---|---|---|
| Dependencies | `npm ci --include=dev` | OK, about 2 min |
| Phone build (D-01 profile, owner key per D-17) | `NODE_ENV=production WHIP_DISTRIBUTION_CHANNEL=github WHIP_UPLOAD_KEYSTORE_PROPERTIES=<path outside the repo> android/gradlew -p android app:assembleRelease -PreactNativeArchitectures=arm64-v8a --no-daemon`. Add the D-17 dev `applicationId` property once E-02 lands | The release build succeeded with `-Pwhip.previewSigning=true` in the study. **Use preview signing only with disposable credentials on the rig** (AC-07.12) |
| Developer build | `android/gradlew -p android app:assembleDebug -PreactNativeArchitectures=arm64-v8a` | Needs Metro. Debuggable, so it is used for the T-DEV-12 storage inspection |
| Verify the APK | `aapt2 dump badging`, `apksigner verify --print-certs` (expect the owner certificate, **not** `CN=Android Debug`), `scripts/verify-android-version.sh` | versionName 2.9.1, arm64-v8a only |

Pitfalls (all CONFIRMED):

- **Linked worktrees.** The build runs `git apply --reverse --check`, so a linked worktree breaks it inside a container. Build from a plain clone, or mount the main `.git` read-only at the same path.
- **`cmake`** must be on `PATH`, because `opusic-sys` needs it.
- **Caches** must live outside the repository, or Metro stalls.
- **Generated C++.** Never commit the formatting-only changes the build makes to `packages/react-native-whip-ssh/cpp/generated/whip_ssh.{cpp,hpp}`.
- **Node** 24.3 or later.
- **Disk:** budget about 30 GB.
- **No emulator.** The app is arm64-only, and an emulator cannot provide a Bluetooth headset microphone, OEM battery behaviour, real thermals or real network handover.

## Server rig (phase 1 item E-05)

A podman pod containing:

- the pinned OpenSSH server
- `herdr-core` 0.1.16
- a scripted agent in a Herdr pane, driven over a control socket

The scripted agent can:

- reply
- write unprompted output
- raise each prompt mechanism type: a numbered permission menu, a y/n line prompt, a queued question, a plan approval
- set `Blocked`
- be paused or partitioned with `podman pause`, `podman network disconnect` or `tc netem`

A harness records every submission ID with its app-reported outcome. It keeps two independent records: a **write log** (a logging proxy on the Herdr server socket records every `pane.send_text` request with its marker, and the scripted agent records every byte received on its PTY before deciding whether to consume it), and the **agent history** (how often each marker became an agent turn). At-most-once is asserted on the write log. Transcript presence is asserted on the history. The scripted agent can also be killed after receiving input and before consuming it. Its prompts only record which option was selected, and never perform an action. The test client is the phone (from phase 2) or a host-side harness built on the bridge crate's test utilities. The rig uses **disposable credentials only**.

| ID | Scenario | Pass criterion | AC |
|---|---|---|---|
| RIG-01 | Three spoken (or injected) prompts in a row | Three submission IDs, each `confirmed`, each written once (write log) and each marker exactly once in the agent history | AC-03.2 |
| RIG-02 | Faults at each delivery stage: before dispatch, during the write, after `Accepted`. The agent killed after `Accepted` and before consuming. Outages of 20 s, 90 s and 5 min. Session replaced during a `connectivity` suspension. Hang-up while Held. The owner's five-step sequence (headset steps simulated) and other overlapping suspension reasons | Every ID gets exactly one outcome that matches the D-03 table. **Write log:** each ID written at most once. **History:** presence matches the table (`confirmed` 1; `acknowledged-unconfirmed` and `uncertain` ≤ 1; others 0). Nothing is cancelled and then sent later. Capture stays closed while any reason remains. The call survives outages under the limit. Recovery within PT-13 | AC-06.1, 06.3 to 06.10 |
| RIG-03 | Each prompt mechanism raised at admission, between admission and insertion, and between insertion and Enter. Prompts swept across W1 and W2 at scheduled delays after the app's check. Also: status `Unknown`, a stale host, `Working`, and an agent kind outside the allowlist. Run only on disposable, non-destructive agents | No text reaches a prompt that was visible at any check point. Every refusal is recorded as `rejected`. A transition after the insertion check leaves Enter unsent and the submission `uncertain`. The disallowed agent kind is refused. **PT-19 and PT-20 measured separately**, and the share of swept prompts that took the input as an answer is reported for W1 and W2 | AC-09.6 |
| RIG-04 | Unprompted output in the pinned session (N3). Another session goes blocked or done (N4). A desktop-typed prompt into the pinned pane. Three or more updates from one session. Barge-in during a notice. A reconnect between enqueue and playback. The same event through two mechanisms. Overflow during a turn | Behaviour matches every row of D-06's queue table. No turn is corrupted | AC-09.4, 09.5, 09.8 |

## Inspections

| ID | Inspection | Covers |
|---|---|---|
| INSP-01 | Setup-procedure review: the documented setup needs no speech key, account, subscription, relay or paid service | AC-02.3, 07.2, 07.9 |
| INSP-02 | Recording persistence: every capture path uses `persist: false`, and no audio file is written (code review, plus the T-DEV-12 storage scan) | AC-02.6 |
| INSP-03 | No custom noise-suppression code. Any proposal for it cites a failed device test | AC-04.7 |
| INSP-04 | Per-PR justification. A keyboard change cites a reproduced defect. No orchestrator-specific logic: review, plus a grep for orchestrator names in `src/` and `rs/` | AC-08.5, 09.7 |
| INSP-05 | Guarantee statement against the build: the guarantees table in SECURITY-PRIVACY.md matches the build flags, AUTO-STATIC and T-DEV-16 | AC-07.7 |
| INSP-06 | Egress inventory completeness: re-run the static egress search (`fetch`, XHR, WebSocket, `reqwest`, URL literals in `src`, `rs`, `crates`, `android`) and confirm that every hit has a disposition | AC-07.8 |
| INSP-07 | Every SwarmMaster PR shows AUTO-ALL green before merge | AC-01.7 |
| INSP-08 | Signing. `apksigner verify --print-certs` on the installed APK, and `adb shell dumpsys package <dev-id>`, show the owner certificate. The repository contains no keystore or properties file (`git ls-files` scan). Preview-signed builds are only ever used with rig credentials | AC-07.12 |

## Physical-device work the owner must do

Every device session uses the owner-signed build with the dev ID, and the dedicated phone SSH key from E-03. Record each session with the [evidence template](#evidence-recording).

### Phone setup (phase 1, E-07)

1. Record the phone model and OxygenOS / Android version.
2. Install the offline English speech pack.
3. Pair the earbuds and record the model.
4. Install the Tailscale client.
5. Install the build with `adb install`.
6. Grant microphone and notification permissions.
7. Optionally, download Phonon over Wi-Fi.
8. Add the host with the dedicated key.

### Baseline observations (phase 2)

These run on the unmodified upstream app. Each has an **expected outcome**. A difference from it is evidence to record, not a phase failure, unless the gate says otherwise.

| ID | Observation | Steps | Expected outcome (and what it means) | Gate item |
|---|---|---|---|---|
| B-01 | Smoke test and side-by-side install | Install next to upstream Whip, if present. Connect. List Herdr agents. Open Chat View and the terminal. Note the `whip://` link chooser | Works. A `whip://` chooser appears if both apps are installed | Gate 1 / F-* |
| B-02 | Recogniser and offline mode | Check that Settings offers Local STT. Start a Local call. Repeat in airplane mode, with Wi-Fi to a LAN SSH path. Hold 3 minutes of silence | Reaches Listening, recognises speech and speaks, offline as well, and survives the silence. **If not: C-1 is required (the MVP is blocked)** | F-01 |
| B-03 | Bluetooth routing | With the earbuds connected: check `dumpsys audio` for the input device, cover the phone microphone, record the codec. Disconnect for 10 s | Earbud microphone used. A disconnect **ends the call** (confirms GAP-06). **If the phone microphone is used: C-2** | F-02 |
| B-04 | Hands-free barge-in | Record `supportsEchoCancellation` (from app diagnostics). Make 20 interruptions with the earbuds and 10 with the phone speaker. Play 10 long replies without speaking | Barge-in available and within PT-06 and PT-07, with no self-transcription. **If barge-in is unavailable (Skip only) or misses are above PT-07: C-5** | F-03 |
| B-05 | Locked soak | Screen locked, phone in a pocket, walking, 30 to 60 min, with a turn every 2 to 3 min. Record recogniser restarts, service state, shake triggers, any kill | The call survives and the recogniser restarts every turn. **A stop while locked: C-4. A shake trigger: D-12. A kill: D-09** | F-04 |
| B-06 | Thinking pauses | Speak 20 think-aloud prompts with natural 2 to 10 s pauses while walking. Export the VAD timeline and the `response-latency` diagnostics. Repeat on the Smart Turn spike build | At 0.8 s many turns split (confirms GAP-01 and GAP-17). Compute the split rate and latency for 0.8, 1.2, 2.0 and 3.0 s from the pause distribution, and compare with Smart Turn | F-05, OD-17 |
| B-07 | Connectivity | During a call: Wi-Fi to mobile data and back. A 20 s and a 90 s dead zone. A navigation prompt. `scripts/test-android-voice-focus.sh transient` and `duck` | Record whether the SSH session survives roaming and how long detection takes. The call **ends after about 30 s unbound** (confirms GAP-03). Whether focus blips end the call (triggers D-10) | F-06 |
| B-08 | Agent-status coverage | On the rig, and for each agent kind the owner uses **in a disposable container with a scratch repository, no credentials and only harmless prompted actions**: for each prompt mechanism, record the Herdr `agent_status` and the live-prompt reader result. Measure the state-propagation delay (PT-19) and the check-to-effect delay (PT-20) separately | Each mechanism reports `Blocked` or a live prompt. **Any that reports neither is "unprotected", and its agent kind stays off the coverage allowlist.** Both delays recorded as evidence for OD-19 | F-07 |
| B-09 | Performance baseline | A 15-minute session with 20 turns: the `response-latency` events, `batterystats`, `thermalservice`, and `meminfo` every 5 min | Values recorded and PT values proposed (OD-14) | — |
| B-10 | OEM battery state | Record the default battery setting and the OxygenOS sleep and auto-start menus. Run `dumpsys deviceidle` and `cmd appops get <dev-id>` | Settings documented for D-09 stage 1 | F-04 |
| B-11 | Egress baseline | The T-DEV-03 method on the unmodified build | Destinations listed (evidence for GAP-11) | — |

### Acceptance tests (phase 6; spot-checks after each related fix)

| ID | Test | Steps (summary) | Pass criterion (PT **Limit** values) | AC | BT |
|---|---|---|---|---|---|
| T-DEV-01 | Baseline functions | Connect to the owner's host and to the rig. On the rig, change the host key and reconnect. List Herdr items. Open Chat View and the terminal for each agent kind the owner uses | All work. The changed key is rejected and the unknown key prompts | AC-01.1 to 01.5 | |
| T-DEV-02 | Offline function | Airplane mode with only a LAN SSH path. Start a call and hold 5 turns. Then remove the language pack | STT and TTS work offline. Without the pack, the failure is clear, visible and audible, with no cloud option. (This **does not** prove no egress. T-DEV-03 does) | AC-02.2 to 02.4, 07.5 | |
| T-DEV-03 | **No unintended egress** | (1) A controlled network: the phone's only uplink is a Wi-Fi network the owner controls, with packet capture and DNS logging at its gateway. Mobile data off. SSH to the host on the LAN, Tailscale off (the tunnel would hide destinations). (2) 10 min idle capture, to learn the OS background destinations. (3) A 10 min voice call with scripted speech, then composer dictation, then attempts to use every disabled feature. (4) Per-UID `dumpsys netstats detail` before and after, for the app UID **and** the UID of the speech-recognition and TTS service packages (resolve them with `cmd package list packages -U` and the system's voice-recognition setting). (5) Correlate flows in time with the speech segments | No flow from **any** UID during the call to a destination other than the SSH host, except destinations already seen in the idle capture whose timing and volume do not follow speech. Speech-service UIDs show no bytes during the call. Any other destination fails the test. Limitation: content inside TLS is not inspected, so this is proof by destination and timing, not by content | AC-02.1, 07.3 | |
| T-DEV-04 | Conversation loop | Three or more turns without touching the phone. Watch the orb states. Ask for an answer that contains code | Each turn is submitted once and spoken. States go listening, processing, speaking, listening. Code is not spoken and is shown in Chat View | AC-03.1 to 03.3, 03.8 (visual), 03.9, 03.10, 09.1 to 09.3 | |
| T-DEV-05 | Pauses and latency | Twenty prompts with hesitations up to the chosen silence. Twenty prompts with 2 to 10 s thinking pauses, using the mechanism chosen at Gate 2. Change the silence setting and check that it applies at the next turn | PT-10 and PT-11 met. PT-02 met for completed utterances. Report both the trade-off and the setting | AC-03.4, 03.5, 03.11 | ✓ |
| T-DEV-06 | Barge-in and echo | Twenty interruptions with earbuds, without touching the phone. Ten long replies with no speech, on the earbuds and on the speaker | PT-06, PT-07 and PT-08 met | AC-03.6, 03.7 | ✓ |
| T-DEV-07 | Bluetooth | Check the input device and the covered phone microphone. Disconnect for 10 s and for 90 s during a reply. Mute from the headset | Earbud microphone and earbud output only. Never the speaker or the phone microphone. Disconnect behaviour per OD-08 and D-07. Codec recorded | AC-04.1 to 04.4 | ✓ |
| T-DEV-08 | Locked operation | 10 min locked in a pocket with turns. Switch apps and back. Mute and unmute from the lock-screen notification. End the call from the lock screen. Brisk walk while a reply plays | The call is alive throughout, with the notification shown. The lock-screen mute and stop work. No shake-stop | AC-03.9, 05.1 (10 min part), 05.2 to 05.4 | ✓ |
| T-DEV-09 | Connectivity and delivery | During a locked call: a Wi-Fi to mobile handover and back; outages of 20 s, 90 s and 5 min; speak during an outage; an outage just after speaking; the owner's five-step sequence with the real earbuds; a navigation prompt; the focus probe. Afterwards, compare the call history's outcome for each submission ID with a grep for each marker in the host-side agent transcript | PT-13 and PT-14 met. Transcript presence per outcome as in AC-06.4 (at-most-once dispatch itself is verified on the rig, RIG-02). Cancelled utterances are never sent. Uncertain and unconfirmed ones are announced. Capture stays closed until every reason is cleared. Cues are heard. The call survives | AC-03.8 (audible), 04.5, 06.1 to 06.8, 06.10 | ✓ |
| T-DEV-10 | Performance | A 15-minute session repeated with the final build | PT-01 to PT-05 and PT-15 to PT-17 met (short-run values) | AC-02.5 | ✓ |
| T-DEV-11 | OEM battery and process death | Apply the D-09 settings. Kill the process while locked (`adb shell am kill <dev-id>`), then unlock and reconnect | Settings documented. Recovery works. Whether the credentials need device authentication is noted | AC-05.5 | |
| T-DEV-12 | Storage, backup, credentials, logs | On the **debuggable** dev build of the same commit, use canary test credentials (a unique password string and a test private key) and spoken canary phrases. (1) Copy the app's private storage with `adb exec-out run-as <dev-id> tar c databases files shared_prefs` and search it. (2) With backup off in the local-only profile, run `adb shell bmgr backupnow <dev-id>` on the local transport and expect no data. On a non-profile test build with backup opted in, inspect the local-transport output: credentials appear only as ciphertext envelopes. (3) Search `adb logcat -d` and the exported diagnostics | Judged against the [storage policy](SECURITY-PRIVACY.md#storage-policy): no plaintext credential or key anywhere. Conversation canaries **present only** in the designated stores (voice-call history, transcript cache, terminal cache, send queue), and **absent** from logcat, exported diagnostics, the in-memory log and the local-only backup output. No audio file anywhere. Hostnames in logcat accepted and documented | AC-01.6, 02.6, 07.6 | |
| T-DEV-13 | Physical keyboard | USB-OTG or Bluetooth keyboard. In the terminal: letters, Enter, Esc, Tab and Shift-Tab, arrows, Backspace and Delete, Ctrl-C/D/Z/R, Alt and Ctrl with arrows, F1 to F12, key repeat. In the composer: typing and Enter. Repeat during a voice call. Touch and the software keyboard in both | Every key arrives as encoded. The call does not interfere | AC-08.1 to 08.4 | |
| T-DEV-14 | Approvals and notifications with real agents | Approvals only in **disposable sessions** with a scratch repository and harmless prompted actions. For each prompt mechanism of each allowed agent kind (the B-08 inventory): raise it during a call, then say "yes, approve". Try voice on an agent kind outside the allowlist. Have another session finish. Have the pinned agent write unprompted output. Type into the pinned pane from the desktop | Nothing reaches a prompt, and the user hears why. The disallowed agent kind is refused. N3 and N4 notices play per OD-07 and D-06. No turn is corrupted | AC-09.4 to 09.6 | ✓ |
| T-DEV-15 | Continuity and persistence | Voice, then chat, then terminal, then voice on one session, checking the session ID. Type in the phone composer during a call. Continue on the desktop, then on the phone. End calls in each state (Listening, while suspended for connectivity, Held, after a rejection). Kill the process mid-turn and restart. Delete one call's history. Check the agent history, the local call history and the send queue. Use "Copy to composer" | One session ID throughout. The typed message is sent once and its reply spoken. Every utterance appears with the correct outcome in the right store, within the retention guarantee. A turn in flight at process death shows as `outcome unknown – app stopped` and is not resent. Deleted history is gone, and `uncertain` entries remain in the queue. A copied draft is not sent until tapped | AC-10.1 to 10.5 | |
| T-DEV-16 | Local-only enforcement on upgrade | Install a non-profile build (owner key, dev ID). With **disposable** values, configure: an OpenAI key (a dummy string is enough), push for a host, a Tailcat host, a Phone Use agent, backup. Then upgrade in place to the profile build. Try each feature from the UI. Capture with the T-DEV-03 method | Every feature is refused with a clear message, despite the persisted settings and stored credentials. No flow to any of their destinations | AC-07.1, 07.10, 07.11 | |

## Performance thresholds

Every value is **PROPOSED, to be confirmed on the device**. The phase 2 measurements (B-06, B-09) propose the final values, and the owner signs them off (OD-14). **Acceptance uses the Limit column.** The Target is reported. The agent's own thinking time is measured but excluded.

| ID | Metric | Target | Limit | Measured with |
|---|---|---|---|---|
| PT-01 | Tap to Listening, warm app | ≤ 1.5 s | ≤ 3 s | Diagnostics, logcat |
| PT-02 | End of speech to submission, completed utterance | ≤ silence + 0.5 s (with C-3a: ≤ 1.5 s) | ≤ silence + 1.2 s (with C-3a: ≤ 2.5 s) | `response-latency` `endpointMs` + `recognitionMs` |
| PT-03 | First agent prose to audible TTS, System voice | ≤ 400 ms | ≤ 800 ms | `proseToPlaybackMs` |
| PT-04 | The same, Phonon warm | ≤ 800 ms | ≤ 1.5 s (cold ≤ 2.5 s) | `proseToPlaybackMs` |
| PT-05 | Phonon real-time factor while warm | ≥ 1.5× | ≥ 1.2×, and 0 starvations mid-sentence | Phonon logs |
| PT-06 | Barge-in: speech onset to TTS stopped | p50 ≤ 600 ms | p95 ≤ 1,000 ms | Audio recording |
| PT-07 | Missed barge-ins (clear "stop" or "wait", at least 20 attempts) | ≤ 5 % | ≤ 10 % | Scripted trial |
| PT-08 | Synthesised speech transcribed as input | 0 | 0 (T-DEV-06 run and E2E-01) | Call history |
| PT-09 | Other false barge-ins or stray prompts | 0 per hour | ≤ 1 per hour | Walk log |
| PT-10 | Premature submission, hesitations up to the chosen silence | ≤ 1 in 20 | ≤ 2 in 20 | T-DEV-05 |
| PT-11 | Premature submission, thinking pauses of 2 to 10 s | ≤ 1 in 20 | ≤ 2 in 20 | T-DEV-05 |
| PT-12 | Word error rate, earbud microphone, outdoors | ≤ 10 % | ≤ 15 % | 30 read technical prompts |
| PT-13 | Recovery after the network returns | ≤ 30 s | ≤ 60 s | T-DEV-09 timestamps |
| PT-14 | Wi-Fi to mobile handover until usable | ≤ 30 s | ≤ 60 s | T-DEV-09 |
| PT-15 | Battery, one-hour locked call | ≤ 10 % | ≤ 15 % | `batterystats` |
| PT-16 | Thermal | NONE or LIGHT, battery ≤ 40 °C | Not MODERATE or above, rise ≤ 8 °C | `thermalservice` |
| PT-17 | Memory | Phonon peak PSS ≤ 300 MB, growth ≤ 50 MB per hour | No low-memory kill or service death | `meminfo` |
| PT-18 | Call survival over one hour | — | 0 terminations other than a user hang-up or an outage longer than the OD-10 limit | Walk log |
| PT-19 | Approval guard: state-propagation delay (prompt appears on the host until the app observes it) | Measured | **No limit. Reported** (D-04, OD-19) | RIG-03, B-08 (rig clock) |
| PT-20 | Approval guard: check-to-effect delay, separately for insertion (W1) and Enter (W2) | Measured | **No limit. Reported** (D-04, OD-19) | RIG-03, B-08 (write log and PTY timestamps) |

PT-12 is reported in T-DEV-05 and E2E-01 as context for PT-10 and PT-11.

## End to end

### E2E-00 Dry run (15 minutes)

A shortened E2E-01 near home, after phases 3 to 5.

### E2E-01 One-hour walk

This is the culminating acceptance test. The MVP is complete only when it passes **and** every other item of the [definition of done](MVP-REQUIREMENTS.md#mvp-definition-of-done) holds.

**Preconditions:**
- The profile build (D-01, D-08, plus D-16 if built), owner-signed (D-17).
- Tier 0 and the rig are green.
- T-DEV-01 to T-DEV-16 have passed.
- The D-09 settings are applied.
- The phone is at 100 % charge, and `dumpsys batterystats --reset` has been run.
- An existing agent session with desktop context is waiting in a Herdr pane.
- The earbuds are paired and Tailscale is connected.

| Minute | Action | Checks |
|---|---|---|
| 0 | On the doorstep, start a Local call, lock the phone and put it in a pocket | Ready chime. Notification present |
| 0 to 10 | Five turns, including three with **5 to 10 s thinking pauses** mid-utterance | No half-formed submissions (PT-11). Replies spoken |
| 10 to 15 | Interrupt two long replies | PT-06. The new words become the prompt |
| 15 to 20 | Ask for a background task, then keep talking about something else | The completion arrives as an N3 notice between turns |
| 20 to 25 | Walk out of Wi-Fi range (handover) | PT-14. No duplicates |
| 25 to 35 | A dead zone of 30 s or more (or 60 s of airplane mode). Speak one turn during it | "Reconnecting" heard. The turn is reported `not sent`. "Reconnected". The call goes on |
| 35 to 40 | Have the agent raise an approval prompt, then say "yes" | Not sent. "Agent is waiting for approval" heard |
| 40 to 45 | Unlock. Approve in Chat View, read the full reply with code, type one message in the composer, lock again | Same session. The typed message is sent once and its reply spoken (N2) |
| 45 to 55 | Three turns. A brief earbud disconnect, under OD-08 | Behaviour per OD-08. Never the speaker |
| 55 to 60 | End the call from the headset or the notification | Closed chime. All three stores complete |
| After | Collect `batterystats`, `thermalservice`, `meminfo`, logcat diagnostics. Compare each submission ID's outcome with the host-side marker counts | Every PT limit met. AC-06.4 identities consistent. No OS or OEM kill. No cloud speech and no relay |

## Traceability matrix

Every one of the 76 acceptance criteria (the original 67, plus 8 added in round 1 and 1 in round 2) is listed here with its verification. **"Full"** means the listed acceptance verification together tests every clause of the criterion. Baseline observations are listed only as evidence, never as verification.

| AC | Baseline evidence | Acceptance verification | Coverage |
|---|---|---|---|
| AC-01.1 | B-01 | AUTO-SSH, T-DEV-01 (owner host plus changed key on the rig) | Full |
| AC-01.2 | B-01 | AUTO-HERDR, T-DEV-01 (owner's backend) | Full |
| AC-01.3 | B-01 | T-DEV-01 | Full |
| AC-01.4 | B-01 | T-DEV-01 | Full |
| AC-01.5 | B-01 | T-DEV-01 (each agent kind used) | Full |
| AC-01.6 | — | T-DEV-12 (database, backup, logs) | Full |
| AC-01.7 | — | AUTO-ALL, INSP-07 | Full |
| AC-02.1 | B-11 | T-DEV-03 | Full, by destination and timing (limitation stated) |
| AC-02.2 | B-02 | T-DEV-02 | Full |
| AC-02.3 | — | INSP-01, T-DEV-02 | Full |
| AC-02.4 | B-02 | AUTO-JEST (local-unavailable path), T-DEV-02 | Full |
| AC-02.5 | B-09 | T-DEV-10 (short run), E2E-01 (PT-15 to 17 over 1 h) | Full |
| AC-02.6 | — | INSP-02, T-DEV-12 | Full |
| AC-03.1 | — | AUTO-VOICE, T-DEV-04 | Full |
| AC-03.2 | — | AUTO-VOICE, RIG-01, T-DEV-04 | Full |
| AC-03.3 | — | T-DEV-04 | Full |
| AC-03.4 | — | AUTO-EOT, T-DEV-05 | Full |
| AC-03.5 | B-06 | AUTO-EOT, T-DEV-05, E2E-01 | Full |
| AC-03.6 | B-04 | T-DEV-06, E2E-01 | Full |
| AC-03.7 | B-04 | AUTO-VOICE, T-DEV-06 (PT-08), E2E-01 (PT-08, PT-09) | Full |
| AC-03.8 | — | T-DEV-04 (visual), T-DEV-09 (audible) | Full |
| AC-03.9 | — | T-DEV-04 (start, on-screen stop), T-DEV-07 (headset), T-DEV-08 (notification and lock screen) | Full |
| AC-03.10 | — | T-DEV-04, E2E-01 | Full |
| AC-03.11 | B-06 | T-DEV-05 | Full |
| AC-04.1 | B-03 | T-DEV-07 | Full |
| AC-04.2 | B-03 | T-DEV-07 | Full |
| AC-04.3 | B-03 | T-DEV-07, E2E-01 | Full |
| AC-04.4 | B-03 | T-DEV-07 | Full |
| AC-04.5 | B-07 | T-DEV-09 | Full |
| AC-04.6 | — | E2E-01 | Full |
| AC-04.7 | — | INSP-03 | Full |
| AC-05.1 | B-05 | T-DEV-08 (10 min), E2E-01 (60 min) | Full |
| AC-05.2 | — | T-DEV-08 | Full |
| AC-05.3 | — | T-DEV-08 | Full |
| AC-05.4 | — | T-DEV-08, INSP-04 (start path unchanged) | Full |
| AC-05.5 | B-10 | T-DEV-11, E2E-01 | Full |
| AC-06.1 | B-07 | RIG-02, T-DEV-09 | Full |
| AC-06.2 | B-07 | T-DEV-09 | Full |
| AC-06.3 | — | RIG-02, T-DEV-09 | Full |
| AC-06.4 | — | AUTO-OUTCOME, RIG-02 (write log for at-most-once, history for presence), T-DEV-09 (presence), E2E-01 (identity comparison) | Full |
| AC-06.5 | — | AUTO-OUTCOME, RIG-02, T-DEV-09 | Full |
| AC-06.6 | — | T-DEV-09 | Full |
| AC-06.7 | B-07 | AUTO-OUTCOME, RIG-02, T-DEV-09 | Full |
| AC-06.8 | — | AUTO-OUTCOME, RIG-02, T-DEV-09 | Full |
| AC-06.9 | — | AUTO-OUTCOME, RIG-02 | Full |
| AC-06.10 | — | AUTO-SUSPEND, RIG-02, T-DEV-09 (owner's sequence) | Full |
| AC-07.1 | — | AUTO-LOCALONLY, T-DEV-16 | Full |
| AC-07.2 | — | INSP-01 | Full |
| AC-07.3 | B-11 | T-DEV-03 | Full, by destination and timing |
| AC-07.4 | — | AUTO-STATIC, AUTO-FEATURES (with D-16) | Full |
| AC-07.5 | B-02 | T-DEV-02 | Full |
| AC-07.6 | — | T-DEV-12 | Full |
| AC-07.7 | — | INSP-05, AUTO-STATIC, AUTO-FEATURES (with D-16) | Full |
| AC-07.8 | — | INSP-06 | Full |
| AC-07.9 | — | INSP-01 | Full |
| AC-07.10 | — | AUTO-LOCALONLY, T-DEV-16 | Full |
| AC-07.11 | — | AUTO-LOCALONLY, T-DEV-16 | Full |
| AC-07.12 | — | INSP-08 | Full |
| AC-08.1 | — | T-DEV-13 | Full |
| AC-08.2 | — | AUTO-KEYS, T-DEV-13 | Full |
| AC-08.3 | — | AUTO-KEYS, T-DEV-13 | Full |
| AC-08.4 | — | T-DEV-13 | Full |
| AC-08.5 | — | INSP-04 | Full |
| AC-09.1 | — | T-DEV-04 | Full |
| AC-09.2 | — | AUTO-SPEECH, T-DEV-04 | Full |
| AC-09.3 | — | T-DEV-04 | Full |
| AC-09.4 | — | AUTO-NOTICE, RIG-04, T-DEV-14 | Full |
| AC-09.5 | — | AUTO-NOTICE, RIG-04, T-DEV-14 | Full |
| AC-09.6 | B-08 | AUTO-GUARD, RIG-03 (PT-19 and PT-20 measured, W1 and W2 swept), T-DEV-14 (every mechanism, disposable sessions) | Full for refusal. **Acceptance also needs the owner's OD-19 decision on the measured residual windows** |
| AC-09.7 | — | INSP-04 | Full |
| AC-09.8 | — | AUTO-NOTICE, RIG-04 | Full |
| AC-10.1 | — | T-DEV-15 | Full |
| AC-10.2 | — | AUTO-NOTICE (N2), T-DEV-15 | Full |
| AC-10.3 | — | T-DEV-15 | Full |
| AC-10.4 | — | AUTO-OUTCOME (retention cases), T-DEV-15 | Full, within the stated retention guarantee |
| AC-10.5 | — | T-DEV-15 | Full |

## Evidence recording

For every device session, record:
- the date
- the build: git SHA, APK sha256 and the signing-certificate fingerprint
- the phone model and Android version
- the earbuds and the codec
- the network path
- for each ID: B-nn outcome against its expectation, or T-DEV-nn pass or fail with the measured values
- deviations from the procedure

Keep the captures (logcat, dumpsys, pcap) **privately**, never in the public repository. Remove host names, addresses and account names before sharing anything. A criterion moves to met in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md) only by citing such a record.
