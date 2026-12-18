# Upstream baseline

This document records the upstream Whip commit SwarmMaster starts from: its architecture, its existing capabilities, its dependencies and its licence terms. Facts in this document come from the 2026-12-18 design study (four workstreams, A to D) and were checked against the source at the baseline commit.

## Evidence labels

All SwarmMaster documents use these labels.

| Label | Meaning |
|---|---|
| **CONFIRMED** | Run or observed during the design study, for example a build, a test run or a grep result |
| **SOURCE** | Read in code or config at the baseline, cited as `file:line` |
| **DOC-CLAIM** | Stated only in upstream README or docs. A DOC-CLAIM never counts as a satisfied requirement |
| **ASSUMPTION** | Inference, not verified |
| **DEVICE-NEEDED** | Needs a physical Android phone, and for audio a Bluetooth headset |

Paths are relative to the repository root. `rs/` means `packages/react-native-whip-ssh/rust/src/`. `kt/` means `android/app/src/main/java/io/github/kaminarios/whip/`.

## Version

| Item | Value | Evidence |
|---|---|---|
| Upstream repository | `kosumic/whip` | CONFIRMED (fork parent) |
| Fork | `drkarl/swarmmaster`, default branch `main` | CONFIRMED |
| Baseline commit | `83363c40ee15102b9f5ffb09b84823d5cda106b6` (2026-12-16, "fix: run Codex transcript paging on the Tokio runtime") | CONFIRMED `git rev-parse HEAD` |
| App version | 2.9.1, versionCode 259 | CONFIRMED `aapt2 dump badging` on a baseline build; SOURCE `package.json:3` |
| Android package id | `io.github.kaminarios.whip` | SOURCE `android/app/build.gradle:155`; CONFIRMED in the built APK |

## Licence and obligations

| Item | Finding | Evidence |
|---|---|---|
| Software licence | AGPL-3.0-or-later | SOURCE `LICENSE`, `package.json:4` |
| Third-party code | `THIRD_PARTY_NOTICES.md` lists Apache-2.0 Mika code. Per-crate `LICENSE` and `NOTICE` files exist: `herdr-protocol` is MIT with adapted Apache-2.0 parts, `phonon-local` carries `LICENSE-PHONON-APACHE`, and Earshot is attributed | SOURCE |
| In-app licence screen | Reads `src/licenses/index.ts` | SOURCE |
| AGPL source offer | A modified app that is distributed must offer its source. The public fork meets this for builds made from it | ASSUMPTION (legal reading, not legal advice) |
| What SwarmMaster must keep | `LICENSE`, `THIRD_PARTY_NOTICES.md`, every per-crate licence and notice, and the upstream copyright and attribution | Brief section 1 |

### Branding reservation

`BRANDING.md` reserves the Whip name and logo as trademarks under AGPL section 7(e). It also excludes the following artwork from the software licence, all rights reserved: the Whip logo (with the app icon, the in-app mark, and copies and variants used on launch screens, websites and other materials), the Rancher illustration and the Cowboy illustration. Any use of the name or logo as branding, or reuse of the reserved artwork, needs separate permission (SOURCE `BRANDING.md`).

SwarmMaster **does not rebrand the app in the MVP.** A private test build of unmodified upstream is upstream's own product. **Before any SwarmMaster build is distributed to anyone, the following must be replaced** (SOURCE, inventory from workstream A):

| Asset or string | Where |
|---|---|
| Whip logo SVG | `assets/whip-cyborg-hand-concept.svg`, used by `scripts/generate-android-launcher-vector.ts` and `scripts/generate-site-assets.ts` |
| App icon | `assets/icon.png` (`app.json` `expo.icon`); iOS `assets/AppIcon.icon/`, `ios/HerdR/AppIcon.icon/` |
| In-app mark | `assets/whip-mark.png`, used at `src/components/app-ui.tsx:113` |
| Rancher and Cowboy illustrations | `assets/rancher.png`, `assets/cowboy.png`, used in `src/components/MembershipSection.tsx` and `RancherPurchaseSheet.tsx`. Remove these, or hide the membership and tip UI |
| Android launcher and notification variants | `android/app/src/main/res/mipmap-*/ic_launcher*`, `ic_launcher_whip_adaptive*`, `drawable/ic_launcher_whip_foreground.xml`, `drawable-*/whip_launch_logo.png`, `drawable/ic_notification_whip.xml`, `assets/notification-icon.svg` |
| Other copies and variants | `launch-videos/`, `site/whip-install-qr.*`, `assets/screenshots/`, `site/`, `legal-site/`, `fastlane/metadata/`. Do not ship any of these |
| App name "Whip" | `app.json:3`, `android/app/src/main/res/values*/strings.xml`, and the locale files under `src/locales/` (66 occurrences in `en.ts`) |
| Android `applicationId` | `android/app/build.gradle:155`. Keep the `namespace` (line 149), the Kotlin packages and the Rust crate names, to keep merges easy |
| Expo and EAS identity | `app.json` `owner`, `extra.eas.projectId`, `slug`; `eas.json`. SwarmMaster builds with local Gradle, not EAS |
| Upstream service URLs | `src/services/githubReleases.ts:4` (`kosumic/whip` update check); `app.config.js:4` (default notify relay) |
| Signing key | A new key of the owner's own, never upstream's (D-17). The build already reads release signing from `WHIP_UPLOAD_KEYSTORE_PROPERTIES` or a default properties file in the user's config directory, with the keys `storeFile`, `storePassword`, `keyAlias` and `keyPassword`. A release build fails without that file unless `-Pwhip.previewSigning=true` is passed, which signs with the public debug key (SOURCE `android/app/build.gradle:97-101,176-179,268-276`). `.gitignore` excludes `*.keystore`, `*.jks` and `*-keystore.properties`. The `applicationId` is hardcoded; no build property exists yet (SOURCE `build.gradle:155`) |

Not reserved, and safe to keep:

- `assets/audio/*` (CC0 sound cues)
- the fonts under their own licences
- internal identifiers, including the Keystore service labels `io.github.kaminarios.whip.*`, the `whip-*` package and crate names, the `~/.whip` remote directory and the `[Whip local voice <uuid>; …]` prompt marker. The marker is shared between Rust and TypeScript, so renaming it is a coupled change. The identifiers appear in no visual branding.

Third-party marks under `assets/brand/*` and `assets/agents/*` belong to their own owners. Keep them only where upstream uses them, for identification.

## Architecture

| Layer | What it is | Evidence |
|---|---|---|
| App shell | React Native 0.88.2 and Expo SDK 58 as a custom dev client (no Expo Go), Hermes, NativeWind, TypeScript. Code is in `App.tsx` and `src/` | SOURCE `package.json:75,106` |
| Rust core | `packages/react-native-whip-ssh`, exposed through UniFFI and linked as `libreact-native-whip-ssh.so`. It holds: the Russh SSH client, `AppCore` application state, a `HostRuntime` per host with a reconnect loop, the terminal registry, agent transcripts, a Turso database, voice, notifications and billing policy | SOURCE `rs/`; DOC-CLAIM `ARCHITECTURE.md` |
| Herdr protocol | `crates/herdr-protocol` (MIT). It speaks Legacy Herdr protocols 17 to 22, plus Herdr Core (`hc`) generation 1, over SSH stream-local channels to Herdr's Unix sockets, with `hc connect` as an exec fallback. New hosts default to Legacy Herdr | SOURCE `crates/herdr-protocol/README.md`; DOC-CLAIM `docs/herdr-core.md:3-5` |
| Terminal | xterm.js in a WebView, fed binary frames from Rust. Keyboard input goes through the native `InputConnection` module `packages/expo-whip-terminal-input` | SOURCE; DOC-CLAIM `ARCHITECTURE.md` |
| Chat View | Agent transcripts read over SSH from each agent's own logs and normalised in Rust (`agent-transcript-core`). Supported agents: Claude Code, Codex, OpenCode, Pi and Antigravity (`agy`). Composer sends go to the same Herdr pane | SOURCE `rs/chat_capabilities.rs:30-34` |
| Voice | Crates: `voice-call-local` (turn policy, Earshot VAD, echo guard), `audio-ingress` (PCM), `mobile-speech` (playback queue), `phonon-local` (on-device neural TTS) and `speech-timeline`. STT goes through a patched `expo-speech-recognition` 58.0.1. Kotlin: `VoiceCallService`, `VoiceTelecomCall`, `VoiceMediaAudio`, `SpeechPlayback`, `PcmSpeechPlayback` | SOURCE |
| Android services | `VoiceCallService` is a foreground service, type microphone and mediaPlayback, plus phoneCall when Telecom is enabled. `HerdrBackgroundService` (specialUse and mediaPlayback) keeps host monitoring alive. Other native pieces: Keystore credential vault, Block Store, Shizuku | SOURCE `android/app/src/main/AndroidManifest.xml` |
| Optional cloud features | OpenAI Realtime, GPT-Live, STT and TTS (`voice-call-openai`, `oai-rt-rs`); a push relay (`notify-relay`, `whip-notify`); RevenueCat; Tailcat; a feedback worker | SOURCE `package.json`, `app.config.js`, `packages/react-native-whip-ssh/rust/Cargo.toml:20,43` |

### Build-time audio path selection

The Android build variant decides how a voice call reaches audio hardware.

- **Core-Telecom path.** On when `WHIP_DISTRIBUTION_CHANNEL=github` or `-Pwhip.telecomEnabled=true` is set (SOURCE `android/app/build.gradle:108-109`). The voice call is registered with Android Telecom, which owns audio focus, communication mode and endpoint routing. Playback uses `USAGE_VOICE_COMMUNICATION`. The manifest gains `BLUETOOTH_CONNECT`, `MANAGE_OWN_CALLS` and `FOREGROUND_SERVICE_PHONE_CALL` (CONFIRMED in a built APK). Every voice mode registers, Local included (SOURCE `kt/VoiceCallService.kt:99`).
- **Media fallback.** All other builds. It uses media audio focus and `USAGE_MEDIA` playback. There is no code that moves capture to a Bluetooth microphone (SOURCE: no `setCommunicationDevice`, `startBluetoothSco` or recorder device preference anywhere in the app; CONFIRMED by grep).

`docs/voice-chat.md:172-176` says that Android voice chat "does not register with Telecom". That text is out of date relative to the source. It could be fixed upstream.

## Toolchain

| Tool | Version | Evidence |
|---|---|---|
| Node.js | ≥ 24.3.0 | SOURCE `package.json:163` |
| JDK | 17 | DOC-CLAIM `README.build.md`, CONFIRMED by a successful build |
| Android SDK | compileSdk 37, targetSdk 36, minSdk 24, Build Tools 37.0.0 | SOURCE `android/build.gradle:3-7` |
| NDK, CMake | NDK 27.1.12297006, CMake 3.22.1. `cmake` must be on `PATH` for `opusic-sys` | SOURCE; CONFIRMED |
| Rust | 1.100.1, target `aarch64-linux-android` | SOURCE `rust-toolchain.toml` |
| ABI | `arm64-v8a` only | SOURCE `android/gradle.properties`, `packages/react-native-whip-ssh/rust/build-android.sh:7` |
| Voice minimum | Android 13 (API 33) for voice calls | SOURCE `kt/VoiceCallService.kt` (`start`) |
| Documented environment | `nix develop`, then `npm ci`, then Gradle | DOC-CLAIM `README.build.md`, `CONTRIBUTING.md` |

## Reproducible build of unmodified upstream: CONFIRMED

Workstream D built the untouched baseline inside a rootless podman container (Ubuntu 24.04 with the pinned toolchain above). The recipe and its pitfalls are in [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#build-recipe). The build succeeded with three fixes applied at run time. The consolidated `Containerfile` that folds those fixes in **has not yet been built as a single file**, so it is an ASSUMPTION until phase 1 item E-04 verifies it.

| Artefact | Result |
|---|---|
| Debug APK (`app:assembleDebug`, arm64) | BUILD SUCCESSFUL in 14 min with cold caches. Needs Metro at run time |
| Self-contained release APK (`NODE_ENV=production WHIP_DISTRIBUTION_CHANNEL=github … app:assembleRelease -Pwhip.previewSigning=true`) | BUILD SUCCESSFUL. 122,334,853 bytes, sha256 `30f3b0e55029ef4aaed91502dd7f770301caccca2dacda03b9ed4c3b96139ec2`, signed with the public Android debug key. Telecom permissions present. **Use this kind of build only with disposable credentials** (AC-07.12) |

## Automated test health at baseline: CONFIRMED

| Suite | Result |
|---|---|
| `npx tsc --noEmit` | No errors |
| `npm run lint` | Exit 0, zero warnings |
| Jest | 307 suites, 4,282 tests, all passed |
| Android JVM unit tests (`:expo-whip-terminal-input` and `app` `testDebugUnitTest`) | 37 + 59 passed |
| Rust crates (`mobile-speech`, `speech-timeline`, `voice-call-controls`, `audio-ingress`, `voice-call-media`, `voice-call-local`, `herdr-protocol`, `agent-transcript-core`) | All pass |
| Rust bridge crate, serial (`--test-threads=1`, as upstream CI runs it) | 1,617 passed, 24 ignored. 6 failed because `ssh-keygen` was missing from the image, and all 6 pass once `openssh-client` is installed |
| Same crate, in parallel | About 33 false failures from shared process-wide event sinks. Run it serially |
| Live OpenSSH feature matrix (podman sshd) | Pass |
| Real Herdr Core 0.1.16 over loopback SSH | 2 of 2 pass |
| Android instrumented tests (`android/app/src/androidTest`, 17 files) | Not run. They need a device. Upstream CI never runs them (SOURCE `.github/workflows/`; CONFIRMED by grep) |

## Existing capabilities relevant to the MVP

The status here is what the code contains. Whether a capability **satisfies** a requirement is decided only in [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md). No voice, Bluetooth or lock-screen behaviour below has been verified on any device. Upstream itself states that "every physical matrix row remains unverified" (DOC-CLAIM `docs/android-core-telecom.md`) and that physical verification is pending (DOC-CLAIM `docs/voice-chat.md:367`, `:431`).

| Capability | Summary | Evidence |
|---|---|---|
| SSH | Russh client. Keepalive every 15 s, at most 3 misses, 30 s inactivity timeout. Strict host-key checks. Agent forwarding off by default | SOURCE `rs/ssh/mod.rs:1192-1195`, `rs/ssh/known_hosts.rs` |
| Reconnect | Fast phase: 5 attempts with backoff from 750 ms to 8 s and jitter. Then a persistent phase that retries forever, capped at 15 s, 30 s, then 60 s. Health probes run every 15 s while the app or the foreground service is active, and 3 failures trigger a reconnect | SOURCE `rs/host_runtime.rs:100-104`, `rs/host_runtime/monitoring.rs`; CONFIRMED by upstream tests |
| Delivery safety | `TerminalSubmissionQueue` tracks each send as unsent, accepted or ambiguous. Unsent sends retry at most 5 times. Ambiguous sends are never replayed. State-changing Herdr requests are never replayed after a reconnect | SOURCE `rs/terminal_submissions.rs`, `rs/host_runtime/connection.rs:840-869`; CONFIRMED by upstream tests |
| Local voice call | Earshot VAD with adjustable sensitivity. End of turn after 800 ms of silence, which is a constant (SOURCE `crates/voice-call-local/src/input.rs:5`). Each turn is submitted automatically. Reply sentences are spoken as they stream in. Barge-in needs 256 ms of strong speech plus recognised words. An echo guard and the platform echo canceller prevent self-transcription. A filler plays after 2 s | SOURCE `crates/voice-call-local/`; CONFIRMED by 30 crate tests |
| STT | Android `createOnDeviceSpeechRecognizer`, used whenever `requiresOnDeviceRecognition` is set, which is always for Local calls and default dictation. If on-device recognition is unavailable, the app reports an error and never falls back to the network | SOURCE `patches/expo-speech-recognition+58.0.1.patch:172-175`, `src/services/composerSpeechInput.ts:252`, `rs/composer_dictation/lifecycle/state.rs:589` |
| TTS | Either System TTS, which in Local mode rejects voices that need the network, or Phonon: a 31M-parameter English model (Q8, CPU, about 65 MB) downloaded once from Hugging Face after the user asks, and checked with SHA-256. Fallbacks only ever go toward local | SOURCE `rs/speech_backend.rs`, `crates/phonon-local/src/download.rs` |
| Background operation | Foreground service with a CallStyle notification and mute and hang-up actions. A `PARTIAL_WAKE_LOCK` is held for the whole call. A Headless JS task keeps JS timers running in the background. A 250 ms native authority check runs throughout | SOURCE `kt/VoiceCallService.kt` |
| Speech filtering | Code blocks and URLs are stripped. Tool output and reasoning are not spoken | SOURCE `rs/chat_speech.rs:402-447` |
| Keyboard | A shared encoder for hardware and IME keys, with modifier masks. A modifier rail offers one-shot and locked Ctrl and Alt | SOURCE `packages/expo-whip-terminal-input`; CONFIRMED by JVM tests |
| Latency diagnostics | A `VoiceChat response-latency` event with timings for endpoint, recognition, agent, prose to playback, and TTS | SOURCE `src/services/voiceConversation.ts:331-342` |
| Privacy defaults | No analytics, crash-reporting or OTA SDK. Every cloud feature is opt-in or needs a build-time setting | SOURCE; CONFIRMED by grep. Details in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md) |

## Key dependencies

| Dependency | Role | Notes |
|---|---|---|
| `russh` (Rust) | SSH transport | Do not change |
| Earshot 1.2.2 | VAD | About 6 µs per frame on a desktop core (CONFIRMED). Negligible on a phone (ASSUMPTION) |
| `expo-speech-recognition` 58.0.1, patched | STT bridge to the Android on-device recogniser | The recogniser itself is the platform's own, typically Google's. Its network behaviour is outside the app's control (ASSUMPTION) |
| Phonon (`phonon-local`) | Neural TTS | English only |
| `androidx.core.telecom` 1.1.0 | Call registration and Bluetooth routing | Only in the Telecom build |
| `oai-rt-rs` 0.5.1, `voice-call-openai` | OpenAI cloud voice | Unconditional dependencies of the core crate (SOURCE `rust/Cargo.toml:20,43`) |
| `react-native-purchases` (RevenueCat), `expo-notifications` and FCM, Google Play services (Block Store, ML Kit barcode, location) | Billing, push, backup, QR pairing, Phone Use | Shipped in the APK, idle unless configured or opted into |

## Upstream contribution terms

`CONTRIBUTING.md` asks for small, focused pull requests with a clear test plan, and a GitHub Discussion before any substantial feature or architecture change (SOURCE `CONTRIBUTING.md`). Changes that SwarmMaster proposes upstream should follow those terms. See [MVP-IMPLEMENTATION-PLAN.md](MVP-IMPLEMENTATION-PLAN.md#upstream-contribution-candidates).
