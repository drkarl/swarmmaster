# MVP test plan

This plan lists the tests that verify the acceptance criteria in [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md). It covers four tiers: automated gates, a server rig, physical-device tests, and the end-to-end acceptance walk. Evidence labels are defined in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#evidence-labels).

**Principle:** automate everything below the microphone, measure everything above it with the app's built-in diagnostics, and keep the manual walk short and scripted.

## Tiers

| Tier | Where it runs | Purpose | Cadence |
|---|---|---|---|
| Tier 0 | Container, no phone | Upstream's gates plus the new unit tests | Every change |
| Tier 1 | Server rig: podman sshd plus `herdr-core` plus a scripted agent, no phone | Reconnects, duplicates, approval prompts, notifications, all reproducible | Every change to voice delivery or notifications |
| Tier 2 | Phone on a desk, with spoken or replayed speech | Recogniser, TTS, latency, barge-in, keyboard, continuity | Each release candidate |
| Tier 3 | Phone plus Bluetooth earbuds, locked, in a pocket | Bluetooth, background, connectivity, battery, thermals, the walk | Each release candidate; E2E-01 for MVP sign-off |

## Tier 0: automated gates

All of these were green on the unmodified baseline (CONFIRMED in the design study). The test IDs below are the ones the requirements cite.

| ID | Command (inside the build container, from the repo root) | Covers |
|---|---|---|
| AUTO-TS | `npx tsc --noEmit` | Type safety |
| AUTO-LINT | `npm run lint` | Lint |
| AUTO-JEST | `npx jest --ci --maxWorkers=4` (307 suites, 4,282 tests at baseline) | JS logic, settings, the composer, notifications |
| AUTO-UNIT | `android/gradlew -p android :expo-whip-terminal-input:testDebugUnitTest app:testDebugUnitTest` | Kotlin units: voice focus policy, Telecom call, credential store |
| AUTO-KEYS | Part of AUTO-UNIT: `TerminalKeyEncoderTest`, IME connection and input view tests | MVP-08 |
| AUTO-VOICE | `cargo test --locked` in `crates/voice-call-local` (30 tests at baseline), `audio-ingress`, `mobile-speech`, `speech-timeline`, `voice-call-controls`, `voice-call-media` | MVP-03 turn policy, barge-in, echo guard |
| AUTO-SPEECH | The `chat_speech` tests in the bridge crate (run as part of AUTO-RUST) | MVP-09 speech filtering |
| AUTO-RUST | `cargo test --locked --manifest-path packages/react-native-whip-ssh/rust/Cargo.toml -- --test-threads=1`. Needs `openssh-client` in the image. **Serial only**: running in parallel gives about 33 false failures from shared event sinks, which is why upstream CI runs it serially (SOURCE `.github/workflows/ci.yml:221-222`) | Everything in the Rust core |
| AUTO-DELIVERY | Part of AUTO-RUST: the `terminal_submissions` tests, the `host_runtime` reconnect tests and the replay tests | MVP-06 no-duplicates, uncertain delivery |
| AUTO-SSH | Pinned podman OpenSSH container, then `cargo test --locked live_openssh_feature_matrix -- --ignored` (steps as in `rust/tests/live-ssh.sh`) | MVP-01 SSH, host keys, SFTP |
| AUTO-HERDR | `bash scripts/fetch-herdr-core-test.sh <dir>`, then `WHIP_HC_TEST_BINARY=<dir>/hc cargo test --lib hc_transport::tests -- --ignored --test-threads=1` | MVP-01 Herdr Core over SSH |
| AUTO-STATIC | New with D-08: the release APK built with `SWARMMASTER_LOCAL_ONLY=1` contains no `whip-notify.kosumi.dev` and no RevenueCat key. With D-16 it also contains no `api.openai.com`, and `cargo tree` shows no `oai-rt-rs` | MVP-07 |
| AUTO-ALL | All of the above | AC-01.7 |

New tests required by each design decision are listed under that decision in [MVP-DESIGN.md](MVP-DESIGN.md). They join Tier 0.

Known flakes (CONFIRMED): `realtime_voice::microphone::tests::reconnect_and_rotation_…` and `reverse_control::tests::ssh_reconnect_preserves_…` fail under parallel load and pass when run alone.

### Build recipe

The unmodified baseline built this way in the design study (CONFIRMED). The tools are all free and the build runs without root. During the study, three fixes were applied at run time rather than in the image: `cmake` on `PATH`, `CXX_aarch64_linux_android`, and `openssh-client` for the RSA key tests. The file below includes all three. It has not been rebuilt as a single file, so its equivalence to what ran is an ASSUMPTION.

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

Run the container with `podman run --rm -v "$PWD:/src" -w /src …`. Mount the npm, Gradle and Cargo caches from directories **outside** the repository.

| Step | Command | Result at baseline |
|---|---|---|
| Dependencies | `npm ci --include=dev` | OK, about 2 min. `postinstall` applies the patches |
| Phone build (D-01 profile) | `NODE_ENV=production WHIP_DISTRIBUTION_CHANNEL=github android/gradlew -p android app:assembleRelease -Pwhip.previewSigning=true -PreactNativeArchitectures=arm64-v8a --no-daemon` | `app-release.apk`, self-contained, signed with the public debug key, Telecom permissions present |
| Developer build | `android/gradlew -p android app:assembleDebug -PreactNativeArchitectures=arm64-v8a` | Needs Metro (`adb reverse tcp:8081 tcp:8081`) |
| Verify the APK | `aapt2 dump badging`, `apksigner verify --print-certs`, `scripts/verify-android-version.sh` | versionName 2.9.1, arm64-v8a only |

Pitfalls found in the study (all CONFIRMED):

- **Git worktrees.** The build runs `git apply --reverse --check` (`scripts/check-native-markdown-patch.cjs:13`). Inside a container, a linked worktree's `.git` file points to a host path that does not exist there. Build from a plain clone, or mount the main `.git` read-only at the same path.
- **`cmake` on `PATH`.** `opusic-sys` calls the system `cmake`. The SDK's CMake 3.22.1 must be on `PATH`. The recipe above does this.
- **Keep caches outside the repository.** With a large cache inside the project, Metro stalls at "Starting Metro Bundler".
- **Generated C++ formatting.** Without `clang-format`, the build rewrites `packages/react-native-whip-ssh/cpp/generated/whip_ssh.{cpp,hpp}` with formatting-only changes. Never commit them.
- **Node.** Node 24.3 or later is required.
- **Resources.** Budget about 30 GB of disk, or about 15 GB if you skip the Rust test target. A cold build takes about 15 to 25 minutes.
- **Signing.** `-Pwhip.previewSigning=true` is required unless a release keystore is configured.

**No emulator** (reconciliation R12). The app ships arm64 only, and an emulator cannot provide a Bluetooth headset microphone, OEM battery behaviour, real thermals or real network handover.

## Tier 1: server rig (no phone)

This rig has not been built yet. The estimate is about one day (ASSUMPTION). It is a podman pod with:

- the pinned OpenSSH server
- `herdr-core` 0.1.16, fetched by `scripts/fetch-herdr-core-test.sh`
- a small scripted "agent" in a Herdr pane, which on command will reply, write unprompted output, raise a permission or approval prompt, and set the pane to the blocked status

A test client, either the phone in Tier 2 or a host-side harness built on the bridge crate's test utilities, holds the session.

| ID | Scenario | Pass criterion | AC |
|---|---|---|---|
| RIG-01 | Baseline conversation: three prompts, three replies | Exactly three prompts reach the agent | AC-03.2, 06.4 |
| RIG-02 | Network faults during a turn: `podman pause` for 20 s and for 90 s, `podman network disconnect`, `tc netem` loss | Reconnects to the same session. Prompt count equals turns sent. Ambiguous turns are reported and never resent. With D-03, the call survives a 90 s outage | AC-06.1, 06.3, 06.4, 06.5, 06.7 |
| RIG-03 | Agent raises an approval prompt, then the user "speaks" (or injects) "yes". Agent writes unprompted output during Waiting and during Listening. A second writer types into the pane during a turn | Nothing typed into the prompt (D-04). Unprompted output becomes a notice between turns (D-06). The replaced-turn case behaves as D-13 says, if built. Also confirm that the owner's agents report the blocked status | AC-09.4, 09.5, 09.6 |

## Physical-device tests the owner must run

These need the reference phone. Tests marked **BT** also need the Bluetooth earbuds. Tier 0 must be green before any device test. Record each run with the [evidence template](#evidence-recording).

**Setup, once** (P1):

1. Build the D-01 profile APK. If upstream Whip is installed, decide OD-04 first: installing over it fails, and uninstalling it erases its data.
2. Install the APK from a computer with `adb install`, using platform-tools on the host or Wi-Fi debugging.
3. Grant microphone and notification permissions.
4. Install the offline English speech pack in the system speech settings.
5. Optionally, download Phonon over Wi-Fi.
6. Add the host with key authentication, through the Tailscale client.

| ID | Test | Steps (summary) | Pass criterion | AC | BT |
|---|---|---|---|---|---|
| T-DEV-01 | Baseline smoke | Connect, list Herdr workspaces and agents, open Chat View and the terminal on an existing session, type in both | All work. Both Claude Code and Codex sessions shown | AC-01.1 to 01.5 | |
| T-DEV-02 | On-device recogniser and offline mode | Check that Settings shows Local STT available (`supportsOnDeviceRecognition`). Start a Local call. Then repeat in airplane mode, with Wi-Fi on to a local-network SSH path only | The call reaches Listening, recognises and speaks, offline as well. If the language pack is removed, the failure is clear and has no cloud option. **If this fails, contingency C-1 is triggered and the MVP is blocked** | AC-02.2 to 02.4, 07.5 | |
| T-DEV-03 | Egress measurement | During a 10-minute call, record per-UID traffic: `adb shell dumpsys netstats detail` before and after. Also capture on the host side or at the network edge; an on-phone capture VPN cannot run alongside Tailscale. Repeat with dictation in the composer | Only SSH to the host, plus Tailscale's own traffic. Byte counts consistent with text, not audio. No other destination | AC-02.1, 07.1 to 07.3 | |
| T-DEV-04 | Conversation loop | Three or more turns without touching the phone. Watch the orb states. Ask for an answer that includes code | Each turn is submitted once and spoken. States go listening, processing, speaking, listening. Code is not spoken but appears in Chat View | AC-03.1 to 03.3, 03.8 to 03.10, 09.1 to 09.3 | |
| T-DEV-05 | Thinking pauses | Read 20 scripted prompts, each with a 2 to 5 s pause in the middle, at the default silence and at 1.2 s, 1.5 s and 2.0 s (after D-02) | Premature end of turn ≤ 1 in 20 at the chosen value (PROPOSED). Record the value | AC-03.4, 03.5 | |
| T-DEV-06 | Barge-in and echo | 20 interruptions with "stop" or "wait" plus a new question. 10 long replies with no speech, on earbuds and on the phone speaker | Playback stops within ≤ 600 ms p50 and ≤ 1,000 ms p95. Missed barge-ins ≤ 5 %. Zero self-triggered prompts (PROPOSED) | AC-03.6, 03.7 | ✓ |
| T-DEV-07 | Bluetooth routing and disconnect | Start a call with the earbuds connected. Check the input device with `adb shell dumpsys audio`. Cover the phone microphone, or put the phone in a bag, and keep speaking. Disconnect the earbuds mid-reply for 10 s, then for 90 s. Mute and unmute from the headset | Input comes from the earbud microphone and output goes to the earbuds. Never the speaker or the phone microphone. The disconnect behaviour matches OD-08. Record the codec in use (CVSD, mSBC or LC3) | AC-04.1 to 04.4 | ✓ |
| T-DEV-08 | Locked, in a pocket, other apps | Screen off and phone in a trouser pocket for 10 min, with turns throughout. Switch to another app and back. Mute and unmute from the lock-screen notification. Walk briskly for 10 min while a reply plays | The call is alive throughout. The notification is present. No shake-stop false triggers (if any occur, D-12 is triggered). The mute toggle works with no crash on Android 14+ | AC-05.1 to 05.4 | ✓ |
| T-DEV-09 | Connectivity and interruptions | During a call, with the screen locked: switch Wi-Fi to mobile data and back; walk through a 20 s and a 90 s dead zone, or use airplane mode for those durations; speak a turn during the outage; trigger a navigation prompt and a notification sound; run `scripts/test-android-voice-focus.sh transient` and `duck` | Measure whether the SSH session survives the switch, how long detection takes and how long recovery takes. Pass: back within ≤ 60 s of the network returning (PROPOSED). No duplicate prompts. Uncertain turns are announced. The call survives (after D-03). Focus blips do not end it (otherwise D-10 is triggered). Recovery longer than the threshold triggers D-11 | AC-04.5, 06.1 to 06.7 | ✓ |
| T-DEV-10 | Performance baseline | A 15-minute dry run with 20 turns. Collect the `VoiceChat response-latency` events (`adb logcat`), `dumpsys batterystats`, `dumpsys thermalservice`, and `dumpsys meminfo` every 5 min | Record the values. Set the final thresholds (OD-14) | AC-02.5 | ✓ |
| T-DEV-11 | OEM battery management and process death | Record the default battery state of the app. Set "Unrestricted", take the app out of sleeping-app lists and allow auto-start, then write down the exact menu path for this phone. Check `adb shell dumpsys deviceidle` and `cmd appops get <package>`. Kill the process while locked (`adb shell am kill <package>`), then unlock and reconnect | Documented settings. No OEM kill in T-DEV-08 or E2E-01. After process death, the app reconnects; note whether credentials need device authentication | AC-05.5 | |
| T-DEV-12 | Log and storage privacy | After T-DEV-04, run `adb logcat -d` and review the app's tags. Export the in-app diagnostics | No credentials, transcript text or audio in logs. Hostnames in logcat are accepted and documented | AC-01.6, 07.6 | |
| T-DEV-13 | Physical keyboard | USB-OTG or Bluetooth keyboard. In the terminal: letters, Enter, Esc, Tab and Shift-Tab, arrows, Backspace and Delete, Ctrl-C, Ctrl-D, Ctrl-Z, Ctrl-R, Alt and arrow, Ctrl and arrow, F1 to F12, key repeat. In the chat composer: typing and Enter. Repeat with a voice call active | All keys arrive as the encoder expects. No interference from the call | AC-08.1 to 08.4 | |
| T-DEV-14 | Notifications and approvals during a call | Use the RIG-03 agent or a real agent. During a call, make the agent raise a permission prompt, then say "yes, approve". Have another session finish. Have the pinned agent write unprompted output. Send a message from the desktop to the pinned pane | Nothing typed into the prompt; the user hears that the agent is waiting. Notices play between turns, per OD-07. No corrupted turn and no ended call | AC-09.4 to 09.6 | ✓ |
| T-DEV-15 | Continuity | Voice, then chat, then terminal, then voice, on one session, checking the agent session ID. Type in the composer during a call. Continue on the desktop terminal, then on the phone. Hang up and check the history | One session ID throughout. The typed message is sent once and its reply is spoken. The history is complete | AC-10.1 to 10.4 | |

### Requirements that need the phone or the earbuds

| Requirement | Automated or rig coverage | Needs the phone | Needs phone plus earbuds |
|---|---|---|---|
| MVP-01 | SSH, Herdr Core, logic | Rendering, the owner's Herdr | — |
| MVP-02 | Coordinator logic | Recogniser presence, offline mode, egress, performance | — |
| MVP-03 | Turn, barge-in and echo policy with synthetic audio | Real acoustics, pauses | Barge-in on earbuds |
| MVP-04 | Focus and Telecom policy (JVM) | — | **Everything** |
| MVP-05 | — | **Everything** | Pocket test |
| MVP-06 | Delivery and reconnect logic, RIG-02 | Wi-Fi to mobile handover, Tailscale | Hands-free cues |
| MVP-07 | Static APK checks | Traffic measurement | — |
| MVP-08 | Key encoder | Real keyboard | — |
| MVP-09 | Speech filtering, RIG-03 | Spoken notices | In-call notices |
| MVP-10 | Session pinning | End-to-end switching | — |

## Performance thresholds

All of these are **PROPOSED, to be confirmed on the device**. They are starting targets derived from the pipeline (silence, recogniser finalisation, SSH round trip, TTS) and from upstream's Pixel 9 Pro measurements. T-DEV-10 sets the baseline, and the owner signs the values off (OD-14). The agent's own thinking time is measured but **excluded**, because it belongs to the cloud agent, not to SwarmMaster.

| Metric | Target (p50) | Limit (p95 or fail) | Measured with |
|---|---|---|---|
| Tap to Listening (warm app) | ≤ 1.5 s | ≤ 3 s | Diagnostics, logcat `WhipVoiceCall` |
| End of speech to prompt submitted | ≤ silence + 0.5 s | ≤ silence + 1.2 s | `response-latency` `endpointMs` + `recognitionMs` |
| First agent prose to first audible TTS, System voice | ≤ 400 ms | ≤ 800 ms | `proseToPlaybackMs` |
| The same, Phonon warm | ≤ 800 ms | ≤ 1.5 s (cold ≤ 2.5 s) | `proseToPlaybackMs` |
| Phonon real-time factor while the phone is warm | ≥ 1.5× | ≥ 1.2×, and 0 starvations mid-sentence | Phonon acceptance logs |
| Barge-in: user speech onset to TTS stopped | ≤ 600 ms | ≤ 1,000 ms | Screen and audio recording |
| Missed barge-ins (clear "stop" or "wait") | ≤ 5 % | ≤ 10 % | 20+ scripted attempts |
| False barge-in or self-triggered prompts | 0 per hour | ≤ 1 per hour | Walk log |
| Premature end of turn at the chosen silence | ≤ 1 in 20 | ≤ 2 in 20 | T-DEV-05 |
| Word error rate, earbud microphone, outdoors | ≤ 10 % | ≤ 15 % | 30 read technical prompts |
| Reconnect after the network returns | ≤ 30 s | ≤ 60 s | T-DEV-09 timestamps |
| Battery, one-hour locked call | ≤ 10 % | ≤ 15 % | `dumpsys batterystats` |
| Thermal | Status NONE or LIGHT; battery ≤ 40 °C | No MODERATE or above; rise ≤ 8 °C | `dumpsys thermalservice` |
| Memory | Phonon peak PSS ≤ 300 MB; growth ≤ 50 MB per hour | No low-memory kill or service death | `dumpsys meminfo` every 10 min |
| Call survival over one hour | 100 % with Bluetooth and the network stable | No end from focus blips, notifications, shakes or outages under the OD-10 limit | Walk log |
| Duplicate submissions | 0 | 0 | Agent-side prompt count against spoken turns |

Measurement tools: the app's existing `VoiceChat response-latency` diagnostic event, which reports endpoint, recognition, agent, prose-to-playback, TTS and speech-end-to-playback stages (SOURCE `src/services/voiceConversation.ts:331-342`); Phonon starvation counters; `adb shell dumpsys batterystats --reset`, then `--checkin` plus Battery Historian; `dumpsys thermalservice`; and `PowerManager.getCurrentThermalStatus()`.

## End-to-end acceptance

### E2E-00 Dry run (15 minutes)

This is a shortened E2E-01 near home. It runs after P2 and P3 have landed, and its numbers feed OD-14.

### E2E-01 One-hour walk

This is the MVP definition of done ([MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md#mvp-definition-of-done)).

**Preconditions:**

- the D-01 build, with the D-08 profile
- Tier 0 green
- T-DEV-01 to T-DEV-15 passed
- the battery-optimisation settings from T-DEV-11 applied
- the phone charged to 100 %, with `dumpsys batterystats --reset` run
- an existing agent session in a Herdr pane on the host, with context from earlier desktop work
- the earbuds paired
- Tailscale connected

**Script** (times are approximate):

| Minute | Action | Checks |
|---|---|---|
| 0 | On the doorstep: start a Local call on the existing session, lock the screen and pocket the phone | Ready chime. The notification is present |
| 0 to 10 | Five turns about the current work, including two with 5 to 10 s thinking pauses | No split turns. Replies spoken |
| 10 to 15 | Interrupt two long replies by speaking | Playback stops quickly. The new words are taken as the prompt |
| 15 to 20 | Ask the agent to start a background task and report back. Meanwhile, keep talking about something else | The completion notice plays between turns (D-06) |
| 20 to 25 | Wi-Fi to mobile data handover as you walk out of Wi-Fi range | Audible state if detected. The call continues. No duplicates |
| 25 to 35 | A dead zone of at least 30 s, or 60 s of airplane mode. Speak one turn during it | "Connection lost, reconnecting" is heard. The turn is not sent, or is announced as uncertain. "Reconnected" is heard. The call continues |
| 35 to 40 | Have the agent raise an approval prompt, then say "yes" | Not typed into the prompt. "Agent is waiting for approval" is heard |
| 40 to 45 | Stop and unlock. Approve in Chat View, read the full reply with its code, type one message in the composer, lock again | One session. The typed message is sent once and its reply is spoken |
| 45 to 55 | Three more turns. Disconnect the earbuds briefly, if OD-08 chose "wait" | Behaviour per OD-08. Never the speaker |
| 55 to 60 | End the call from the headset or the notification | The closed chime plays. The history is complete in Chat View and in the agent's own transcript |
| After | Collect batterystats, thermalservice, meminfo, logcat diagnostics and the host-side prompt count | All within the confirmed thresholds |

**Pass:** every check holds; 0 duplicate submissions; 0 OS or OEM terminations; no cloud speech; no relay; latency, battery and thermals within the signed-off thresholds.

## Evidence recording

For every device run, record:

- the date
- the build (git SHA, plus the APK sha256)
- the phone model and Android version
- the earbuds and the codec in use
- the network path
- for each test ID: pass or fail, with measured values
- links to the logcat and dumpsys captures, stored privately, never in the public repository
- deviations from the steps

A criterion moves to met in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md) only by citing such a record. Before sharing a capture, remove host names, addresses and account names from it.
