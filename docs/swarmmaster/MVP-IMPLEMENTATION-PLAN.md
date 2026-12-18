# MVP implementation plan

This plan orders the decisions in [MVP-DESIGN.md](MVP-DESIGN.md) along the shortest path to a working MVP, following brief section 8:

1. Get a reproducible build of unmodified upstream.
2. Record an evidence baseline.
3. Find the actual gaps.
4. Close only those gaps, with the smallest changes.
5. Validate on a physical device.
6. Fix whatever problems the validation demonstrates.

**Status: design only.** No application code has been changed. Implementation starts only after the owner has reviewed the design and answered the decisions marked as blocking in [Outstanding decisions](#outstanding-decisions).

## Phases at a glance

| Phase | Goal | Contents | Who | Gate to leave the phase |
|---|---|---|---|---|
| P0 | Reproducible build | Container recipe; unmodified release APK (Telecom on) | Maintainer | **Done (CONFIRMED)** in the design study. Tier 0 is green |
| P1 | Device baseline | Install the unmodified build. Run the baseline device tests | Owner, on the phone | T-DEV-01, 02 and 07 run and recorded. OD-01 to OD-05 answered |
| P2 | Source-confirmed gaps | D-08, D-02, D-05, D-04, D-03 | Maintainer | Each PR passes Tier 0 plus its own tests. Then the device re-test |
| P3 | Gaps that need a decision | D-06 (after OD-07), D-07 (after OD-08) | Maintainer | Tier 0 and RIG-03 pass. T-DEV-07 and T-DEV-14 pass |
| P4 | Conditional fixes | D-09 stage 2, D-10, D-11, D-12, D-13, contingencies C-1 to C-4 | Maintainer | Only those whose trigger fired in P1 to P3 |
| P5 | Acceptance | Dry run (15 min), then E2E-01 (60 min walk) | Owner | E2E-01 passes against the signed-off thresholds |
| P6 | Fix what P5 shows | Fixes limited to defects P5 reproduced | Maintainer | E2E-01 passes again |
| P7 | Before distribution (not part of the MVP) | D-14 identity, plus D-16 if OD-09 chose it | Maintainer | No reserved artwork or name in the APK. Licences kept |

## Dependency graph

```
P0 build ──► P1 device baseline ──┬──► D-01 profile confirmed (T-DEV-07 earbud mic)
                                  │        └─ if it fails: C-2 (mic routing)
                                  ├──► T-DEV-02 recogniser present?
                                  │        └─ if it fails: C-1 (bundled STT), which blocks the MVP until done
                                  └──► conditional triggers (focus, battery, shake, network)

D-08 local-only profile ─────────── independent; lands first
D-02 silence setting ─────────────── independent
D-05 audible cues ──┬──► D-04 approval guard (uses the "agent waiting" cue)
                    ├──► D-03 survive reconnects (uses the reconnect cues)
                    ├──► D-06 announcements (OD-07; shares the notice and cue path)
                    └──► D-07 earbud wait (OD-08)
D-03 ──► D-13 (same turn-correlation code; land D-03 first)
all P2 and P3 ──► P5 E2E-01 ──► P6
```

P1 does not block P2's code work. The P2 items are confirmed in source and are needed whatever the baseline shows. P1 does block the **thresholds** (OD-14) and every conditional item.

## Work items, in order

Every item is one small, separately reviewable pull request against `drkarl/swarmmaster`, with its own tests, and every one must pass Tier 0 ([MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#tier-0-automated-gates)). Sizes are ASSUMPTION estimates: S is under a day, M is one to three days, L is more than three days.

| # | Item | Decision | Requirements | Depends on | Size | Upstream candidate |
|---|---|---|---|---|---|---|
| 1 | Write the build recipe and phone-build profile into the test plan (done in this docs change). Optionally check in a `Containerfile` later | D-01 | MVP-04, MVP-07 | — | S | No |
| 2 | Local-only build profile `SWARMMASTER_LOCAL_ONLY=1`, plus the static APK check | D-08 | MVP-07 | — | S | Partly (the default-on E2EE) |
| 3 | Configurable end-of-turn silence | D-02 | MVP-03 | — | S–M | **Yes** |
| 4 | Audible cues and the Local "reconnecting" notification state | D-05 | MVP-03, MVP-06 | — | S–M | Yes |
| 5 | Voice approval guard | D-04 | MVP-09 | 4 | S | **Yes** |
| 6 | Voice call survives reconnects, and Ambiguous turns hold the call instead of ending it | D-03 | MVP-06, MVP-10 | 4 | M | **Yes** |
| 7 | Between-turn announcements | D-06 | MVP-09 | 4, 6, OD-07 | M | After a Discussion |
| 8 | Bounded wait for earbud reconnection | D-07 | MVP-04 | 4, OD-08 | M | Yes |
| 9 | Conditional: shake-to-stop off during calls | D-12 | MVP-03, MVP-05 | T-DEV-08 | S | Yes |
| 10 | Conditional: network-change probe wake | D-11 | MVP-06 | T-DEV-09 | S | **Yes** |
| 11 | Conditional: battery-exemption settings shortcut | D-09 | MVP-05 | T-DEV-11 | S | Yes |
| 12 | Conditional: Local suspend on transient focus loss | D-10 | MVP-04, MVP-05 | T-DEV-09 | M | Yes |
| 13 | Conditional: recover from a replaced turn | D-13 | MVP-09 | 6, RIG-03 | S–M | Yes |
| 14 | Before distribution: identity and branding replacement | D-14 | Brief §1, §2 | — | M | No |
| 15 | Optional: OpenAI-free Cargo feature | D-16 | MVP-07 | OD-09 | M | After a Discussion |

**Estimate to the MVP**, counting items 2 to 8 plus one or two conditional items: about 10 to 16 working days of implementation (ASSUMPTION), plus the owner's device sessions. Contingency C-1, a bundled STT, would add more than a week if T-DEV-02 fails.

## Blockers

| Blocker | Effect | How it clears |
|---|---|---|
| No device results exist anywhere. Upstream says its own physical matrix is unverified | None of AC-02 to AC-06 can be closed | P1, run by the owner |
| The reference phone model is unknown (OD-01) | The OEM battery steps, the Telecom behaviour and recogniser availability are unknown | The owner names the model |
| Whether a recogniser exists that accepts `EXTRA_AUDIO_SOURCE` | If none does, the MVP is blocked until C-1 is built | T-DEV-02 |
| JS-scheduled recogniser restarts while locked (DOC-CLAIM `docs/voice-chat.md:163-170`) | If they fail, the hands-free scenario is impossible without C-4 | T-DEV-08 and E2E-01 |
| Package-id clash with an existing upstream install (OD-04) | Uninstalling the upstream app erases its data | The owner decides before P1 |

## Risks

Ranked by likely effect on the one-hour walk. Security and privacy risks are in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#identified-risks).

| # | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| 1 | Locked-screen recognition stops (JS scheduling, OEM killers) | Unknown / high | T-DEV-08 early. D-09. C-4 |
| 2 | The earbud microphone is not used, or narrowband HFP lowers accuracy | Medium / high | D-01 Telecom. T-DEV-07. Prefer mSBC or LE Audio earbuds (OD-02). C-2 |
| 3 | The call ends on ordinary events (outage, earbud drop, focus, shake, a phone call) | High (today) / high | D-03, D-07, D-10, D-12. OD-16 |
| 4 | No on-device recogniser on the OEM build | Medium / blocks the MVP | T-DEV-02 first. C-1 |
| 5 | A spoken reply lands in an approval prompt | Medium / high | D-04 |
| 6 | A fixed 800 ms silence splits thinking pauses | High / medium | D-02 |
| 7 | Merge friction with a fast-moving upstream | High / medium | Small additive PRs, unchanged names, upstream-first where possible |
| 8 | Battery or thermal limits exceeded over an hour | Unknown / medium | Measured in T-DEV-10 and E2E-01. The always-on recogniser is the largest draw (ASSUMPTION) |
| 9 | Someone else's speech nearby is taken as a barge-in prompt | Low–medium / medium | Earbud microphone, VAD sensitivity, D-04 for approvals |
| 10 | Build environment drift (Node, JDK, `cmake` on `PATH`, Metro crawling caches) | Medium / low | The container recipe in the test plan |

## Upstream contribution candidates

These are generic and carry no SwarmMaster-specific content. Propose them to `kosumic/whip` following `CONTRIBUTING.md`: small PRs with a test plan, and a Discussion first for anything that changes behaviour substantially.

| Change | Why upstream would want it |
|---|---|
| D-02 configurable silence | The constant has no Settings control. Its walk/desk trade-off applies to every user |
| D-04 voice approval guard | Enforces upstream's own documented rule (`docs/voice-chat.md:139-141`) |
| D-03 survive reconnects | Upstream already values honest failure. This keeps the honesty and stops a short outage from ending the call |
| D-11 network-change probe | Generalises the Tailcat-only network callback to plain SSH |
| D-05 Local reconnect cues and notification state | Gives Local calls the reconnect state that already exists for Realtime |
| D-12, D-07, D-10, D-13 | Robustness fixes, each separate |
| Doc fix: `docs/voice-chat.md:172-176` | The text is out of date: Local voice does register with Telecom on the GitHub channel |
| D-16 OpenAI-free build feature | Offers a smaller, cloud-free build. Discussion first |

Landing a change upstream first, then merging it back, keeps the fork small. While an upstream review is pending, the fork may carry the patch.

## Outstanding decisions

This is the single deduplicated list of every open owner question from workstreams A to D and from the consolidation. The **Blocks** column shows the earliest phase or item that needs the answer. Each entry has a recommended default, so work can go ahead if the owner agrees.

| ID | Decision | Raised by | Recommended default | Blocks |
|---|---|---|---|---|
| OD-01 | Exact reference phone: make, model and Android version. Does it have Google's (or the OEM's) on-device speech service with an offline English pack? | A Q1, B Q1, D Q1 | — (facts needed) | P1 |
| OD-02 | Exact earbuds. Do they support HFP wideband (mSBC) or LE Audio, or only narrowband CVSD? | A Q2, B Q1, D Q2 | Prefer mSBC or LE Audio earbuds | P1 (T-DEV-07) |
| OD-03 | Which Herdr backend does the owner run: Legacy Herdr (the default for new hosts) or Herdr Core? | D Q3 | Use whatever is installed. Herdr Core has the hermetic test | P1 |
| OD-04 | Is upstream Whip already installed on the phone, with data to keep? The test build uses the same package id, so installing it means uninstalling and losing that data | D Q4 | Back up and uninstall upstream on the test phone, or wait for D-14's new `applicationId` | P1 |
| OD-05 | Signing: use the preview (public debug key) build for personal testing, or create the owner's own keystore now? | D Q5 | Preview key for P1 to P5. Own key before any distribution | P1 |
| OD-06 | Is a one-time download acceptable during setup? Phonon model from Hugging Face; the `herdr-core` test binary from `releases.herdr.dev`, needed only for the tests | D Q6, B | Yes. Both are one-time, hash-checked and need no account | P1 |
| OD-07 | Notifications during a call: spoken short notice ("X is waiting" or "X finished"), a tone only, or both? Should unprompted replies from the pinned agent be read aloud in full, or only announced? Which sessions count: the pinned one only, or every session with announcements on? | A Q3, B (consolidation) | Short spoken notice for the pinned session and for sessions with announcements on. Unprompted pinned replies: announce plus first sentence | Item 7 |
| OD-08 | Earbuds disconnect mid-walk: keep upstream's "end the call", or suspend for up to 60 s and resume when they return? Never the speaker either way | A Q4, B Q2 | Suspend for 60 s, then end | Item 8 |
| OD-09 | Strength of local-only mode: build-time configuration profile only (D-08), or also compile out the OpenAI code (D-16)? Keep OpenAI cloud voice available in SwarmMaster at all? | A Q5, C Q1, C Q2 | D-08 now. D-16 only if an architectural guarantee is wanted before distribution | Item 2 / item 15 |
| OD-10 | How long a voice call should keep waiting through an outage before giving up | C Q3 | 10 min, with "Still reconnecting" every 60 s. Revisit after T-DEV-09 | Item 6 |
| OD-11 | Is remote push (the notify relay) ever wanted? | C Q4 | No for the MVP. Live SSH alerts cover the walk. If ever needed, self-host the relay with E2EE on | — |
| OD-12 | Language: is English the only language for spoken replies? Phonon is English-only, and system voices vary | A Q6 | English only for the MVP | P1 (TTS choice) |
| OD-13 | Distribution: sideloaded GitHub-channel APK, or any wish for the Play Store? Play would force the media fallback, which lacks Bluetooth microphone routing | A Q7 | Sideload only | P7 |
| OD-14 | Sign off the performance thresholds and the walk default for silence (PROPOSED 1.2 s) after the baseline measurements | B Q3 | Accept the PROPOSED table in the test plan, then adjust after T-DEV-10 | P5 |
| OD-15 | Contribution policy: land generic fixes upstream first, or carry them in the fork? | B (consolidation), A | Open a PR in the fork, and propose it upstream at the same time | Items 3 to 6 |
| OD-16 | An incoming phone call ends the voice call (Telecom rejects hold). Accept this for the MVP? | Consolidation (from B) | Accept | P5 |

## Physical-device work for the owner

The device test list is in [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#physical-device-tests-the-owner-must-run). P1 needs T-DEV-01, T-DEV-02, T-DEV-07, T-DEV-08 (10 min) and T-DEV-11. P5 needs the rest, then E2E-01.
