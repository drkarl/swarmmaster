# MVP implementation plan

This plan orders the decisions in [MVP-DESIGN.md](MVP-DESIGN.md) along the shortest path to a working MVP. It follows the six-phase order the owner set in the round-1 review. The phases put the questions with the most architectural uncertainty first. **Phase 2, feasibility, is the critical gate:** no gap work starts until it passes. That way, two weeks of improvements are not spent before finding out, for example, that the recogniser stops after ten minutes with the screen locked, or that reliable barge-in needs a different speech architecture.

**Status: design only.** No application code has been changed. Implementation starts only after the owner has reviewed this design and answered the decisions that gate phase 1.

## Phases at a glance

| Phase | Goal | Contents | Who | Exit gate |
|---|---|---|---|---|
| **1** Prepare the test environment | A safe, reproducible way to build, install and test | Owner signing key (D-17), development `applicationId` (D-17), safe test credentials, a verified build recipe, the server rig, Tier 0 baseline | Maintainer, plus the owner for the key and the device facts | See [Gate 1](#gate-1-environment-ready) |
| **2** Validate fundamental feasibility | Answer the high-uncertainty questions on the real phone before investing | Baseline observations B-01 to B-11, the Smart Turn spike (C-3a), the D-16 feasibility check (F-08), the approval-guard feasibility check (B-08) | Owner on the phone, maintainer for the spikes | **Critical.** See [Gate 2](#gate-2-feasibility-critical) |
| **3** Implement the confirmed gaps | Close the gaps that are confirmed in source and that phase 2 showed are needed | D-08, D-16 (if F-08 says go), D-02 (plus C-3a or C-3b if Gate 2 requires it), D-05, D-04, D-03 | Maintainer | Each PR is green on Tier 0 and the rig. The device spot-check for each item passes |
| **4** Conversational notifications | Make the conversation feel natural | D-06 (N1 to N4 and the queue), N2 typed messages, D-07 headset reconnection | Maintainer | Tier 0, RIG-04, T-DEV-07, T-DEV-14 |
| **5** Device-dependent gaps | Only what the evidence demands | D-09 stage 2, D-10, D-11, D-12, D-13, and C-1, C-2, C-4, C-5 if triggered | Maintainer | Each triggered item's observation is re-run and passes |
| **6** Acceptance | Prove the MVP | Full regression (Tier 0 plus the rig), security and privacy inspections (INSP-01 to INSP-08), privacy verification (T-DEV-03, T-DEV-12, T-DEV-16), every T-DEV acceptance test, the dry run E2E-00, then E2E-01 | Owner, with the maintainer | See [Gate 6](#gate-6-mvp-complete). The same condition as the MVP definition of done in [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md#mvp-definition-of-done) |
| Before distribution (not part of the MVP) | Legal identity | D-14, plus D-16 if it was deferred | Maintainer | No reserved artwork or name. Licences kept |

### Baseline observations are not acceptance tests

Phase 2 runs **baseline observations** (`B-nn`) on the unmodified upstream app. It is built with the D-01 profile and the D-17 identity, and nothing else is changed. An observation has an **expected outcome**, not a pass criterion.

When a known gap shows up as expected, that is **evidence confirming the gap**, not a failure of phase 2. For example, the call ending after a 30 s outage confirms GAP-03. The phase fails only if an observation shows that something **cannot be done** with the planned design and contingencies. The **acceptance tests** (`T-DEV-nn`) run in phase 6, and as spot-checks after the fix they cover, against the final criteria.

## Phase 1: Prepare the test environment

| # | Item | Decision | Depends on | Size | Output |
|---|---|---|---|---|---|
| E-01 | Owner signing key: generate it, store it outside the repository with an offline encrypted backup, and keep the passwords in the owner's password manager. Write the procedure down (no code) | D-17 | OD-05 | S | Key held by the owner. INSP-08 |
| E-02 | Development `applicationId` build property, defaulting to upstream's ID | D-17 | OD-04 | S (one build-file PR) | A SwarmMaster build installs beside upstream Whip |
| E-03 | Safe test credentials | AC-07.12 | — | S | A dedicated SSH key pair for the phone, authorised only for the account the tests use, revocable, and never reused elsewhere. A separate throw-away key for any preview-signed build, used only on the rig |
| E-04 | Verify the build recipe: build the consolidated `Containerfile` as a single file (it has not yet been built that way), then commit it with a short README under `scripts/` or `docs/swarmmaster/` | D-01 | — | S | Reproducible-build evidence |
| E-05 | **Server rig**: a podman pod with sshd, pinned `herdr-core` 0.1.16, and a scripted agent. The agent can reply, write unprompted output, raise each prompt mechanism, set `Blocked`, and be paused or partitioned. A harness records each submission ID's outcome and how many times its marker appears in the agent history | — | — | M | RIG-01 to RIG-04 runnable. Required **before** D-03, D-04 and D-06 |
| E-06 | Tier 0 baseline run in the container (without AUTO-STATIC, which arrives with D-08) | — | E-04 | S | Green log |
| E-07 | Phone setup: OxygenOS version recorded, offline English speech pack installed, earbuds paired, Tailscale installed, the dev-ID build installed with the owner key | — | E-01, E-02, OD-01, OD-02 | Owner | Device ready |

### Gate 1: environment ready

All of the following must hold to leave phase 1:

- [ ] E-01 to E-07 are done.
- [ ] Tier 0 is green.
- [ ] The rig runs RIG-01.
- [ ] Decisions answered: **OD-01** (phone and Android version), **OD-04** (side-by-side install), **OD-05** (signing), **OD-06** (one-time downloads), **OD-12** (language).
- [ ] Facts recorded for the decisions still open: **OD-02** (earbuds and their profiles) and **OD-03** (Herdr backend). Both stay open until confirmed.

## Phase 2: Validate fundamental feasibility (critical gate)

| # | Feasibility question | Observations or spike | Feeds |
|---|---|---|---|
| F-01 | Do offline STT and TTS work on the OnePlus, and does its recogniser accept `EXTRA_AUDIO_SOURCE` segmented sessions? | B-02 | C-1 trigger |
| F-02 | Is the earbud microphone used under Telecom, and which codec (CVSD, mSBC or LC3)? | B-03 | C-2 trigger, OD-02 |
| F-03 | Does hands-free barge-in work with the earbuds, and is `AcousticEchoCanceler` available? | B-04 | C-5 trigger |
| F-04 | Does recognition keep restarting with the screen locked in a pocket for 30 to 60 minutes? Do OEM killers or shake-to-stop interfere? | B-05, B-10 | C-4 trigger, D-09, D-12 |
| F-05 | Can thinking pauses be handled? | B-06, plus the **Smart Turn spike**: a branch that is not merged, enabling the `smart-turn` feature and the Settings entry, measured on the owner's speech | D-02 alone, C-3a or C-3b (OD-17) |
| F-06 | How does connectivity behave: does the SSH session survive Tailscale roaming, and how long does detection take? | B-07 | D-11, OD-10 |
| F-07 | Can the approval guard be enforced? Do the owner's agents report `Blocked` or a live prompt for **each** prompt mechanism, and how wide is the race window? | B-08 (on the rig and the real host) | D-04 coverage, OD-19 |
| F-08 | Is it feasible to compile out OpenAI? | A spike of at most 2 days that turns the `openai` feature off (D-16) | D-16 go or no-go (OD-09) |
| — | Performance and egress baselines | B-09, B-11 | PT values (OD-14), GAP-11 evidence |

### Gate 2: feasibility (critical)

For each of F-01 to F-08, record one outcome:

- **Viable as is**
- **Viable with a planned gap fix**
- **Contingency required**, naming which one

| Result | Action |
|---|---|
| All items viable, or need only S or M contingencies (C-2, C-3a, C-5a, C-5b) | Proceed to phase 3 and add the needed contingencies to it |
| Any item needs a large contingency (C-1, C-4, C-5c) or an owner waiver (C-3b's interaction change, OD-18, OD-19) | **Stop and re-plan with the owner** before phase 3. Firstmate records a decision with the options and their cost |
| PT values | Proposed from B-09 and B-06, then signed off by the owner (OD-14) before phase 6 |

## Phase 3: Implement the confirmed gaps

Each item is one small PR against `drkarl/swarmmaster`, with its own tests, green on Tier 0. Sizes are ASSUMPTION estimates.

| # | Item | Decision | Requirements | Depends on | Size | Upstream candidate |
|---|---|---|---|---|---|---|
| 3.1 | Local-only profile with service-boundary enforcement, AUTO-STATIC and AUTO-LOCALONLY | D-08 | MVP-07 | Gate 2 | M | Partly (E2EE on by default) |
| 3.2 | Compile out OpenAI (only if F-08 says go), with explicit full and local-only feature variants, a `compile_error!` for incompatible combinations, and CI for both variants (AUTO-FEATURES) | D-16 | MVP-07 | 3.1, F-08 | M–L | After a Discussion |
| 3.3 | Configurable end-of-turn silence. Plus C-3a or C-3b if Gate 2 requires it | D-02 (+C-3) | MVP-03 | Gate 2 | S–M (+M) | **Yes** (Smart Turn already upstream) |
| 3.4 | Audible cues and the Local "reconnecting" notification state | D-05 | MVP-03, MVP-06 | — | S–M | Yes |
| 3.5 | Approval guard: four status classes, three check points, coverage allowlist of agent kinds, both race windows measured | D-04 | MVP-09 | 3.4, E-05, F-07 | M | **Yes** |
| 3.6 | Voice call survives reconnects: delivery states (acknowledgement separate from consumption), invariants, composed suspension reasons, persistence contract with the retention guarantee, the rig's write log | D-03 | MVP-06, MVP-10 | 3.4, E-05 | M | **Yes** |

## Phase 4: Conversational notifications

| # | Item | Decision | Requirements | Depends on | Size |
|---|---|---|---|---|---|
| 4.1 | Notification categories N1 to N4, and the notice queue | D-06 | MVP-09, MVP-10 | 3.4, 3.6, E-05, OD-07 | M |
| 4.2 | Bounded wait for headset reconnection, as the `audio-route` suspension reason | D-07 | MVP-04 | 3.4, 3.6, OD-08 | M |

## Phase 5: Device-dependent gaps (only when triggered)

| # | Item | Trigger | Size |
|---|---|---|---|
| 5.1 | Battery-exemption shortcut (D-09 stage 2) | B-05, T-DEV-11 or E2E-00 show a kill | S |
| 5.2 | Local suspend on transient focus loss (D-10) | B-07 or T-DEV-09 | M |
| 5.3 | Network-change probe wake (D-11) | B-07 recovery exceeds PT-14 | S |
| 5.4 | Shake-to-stop off during calls (D-12) | B-05 false trigger | S |
| 5.5 | Recover from a replaced turn (D-13) | RIG-03, RIG-04 or E2E-00 | S–M |
| 5.6 | C-1, C-2, C-4, C-5, unless already brought forward at Gate 2 | Gate 2 | per the design |

## Phase 6: Acceptance

1. Tier 0 and RIG-01 to RIG-04 all green.
2. Security and privacy inspections INSP-01 to INSP-08.
3. Privacy verification: T-DEV-03 (controlled network, observation by destination), T-DEV-12 (against the storage policy), T-DEV-16 (local-only enforcement after an in-place upgrade).
4. T-DEV-01 to T-DEV-15 against the signed-off PT limits.
5. E2E-00, a 15-minute dry run.
6. E2E-01, the one-hour walk. A defect found here becomes a phase-6 fix PR, and E2E-01 is then repeated.

### Gate 6: MVP complete

This is identical to the MVP definition of done in [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md#mvp-definition-of-done):

- [ ] Tier 0 green for the release commit
- [ ] RIG-01 to RIG-04 pass
- [ ] T-DEV-01 to T-DEV-16 pass against the signed-off PT limits
- [ ] INSP-01 to INSP-08 pass
- [ ] every acceptance criterion verified in the [traceability matrix](MVP-TEST-PLAN.md#traceability-matrix), and OD-19's residual-window decision taken on the measured PT-19 and PT-20
- [ ] E2E-01 passes

E2E-01 is the culminating test, but it does not on its own establish every security, storage or delivery property.

## Dependency graph

```
Phase 1: E-01 key ─┐
         E-02 appId ┼─► E-07 phone ready ─┐
         E-03 creds ┘                    │
         E-04 recipe ─► E-06 Tier 0       ├─► Gate 1
         E-05 rig ───────────────────────┘
Phase 2: B-01..B-11, Smart Turn spike, F-08 spike ─► Gate 2 (critical; may re-plan)
Phase 3: 3.1 ─► 3.2 (if F-08 go)
         3.3 (± C-3)
         3.4 ─┬─► 3.5 (needs E-05)
              └─► 3.6 (needs E-05)
Phase 4: 3.4 + 3.6 ─► 4.1 ;  3.4 ─► 4.2
Phase 5: triggered items only
Phase 6: everything ─► E2E-00 ─► E2E-01
```

**Estimate (ASSUMPTION):**

- Phase 1: about 3 to 4 days of maintainer work, plus the owner's setup.
- Phase 2: about 2 to 3 owner device sessions, plus about 3 days of spikes.
- Phases 3 and 4: about 12 to 18 working days.
- Phase 5: depends on the triggers.
- C-1, C-4 or C-5c would each add more than a week. That is why Gate 2 comes first.

## Blockers

| Blocker | Effect | How it clears |
|---|---|---|
| No device results exist yet, and upstream's own physical test matrix is unverified | Nothing in AC-02 to AC-06 can be closed | Phase 2 |
| OD-01: Android version and recogniser availability not yet confirmed | OEM battery steps, Telecom behaviour and recogniser availability are unknown | The owner confirms on the phone (E-07, B-02) |
| Whether a recogniser exists that accepts `EXTRA_AUDIO_SOURCE` | If none does, the MVP is blocked until C-1 | B-02 at Gate 2 |
| Recogniser restarts are scheduled from JS while the phone is locked (DOC-CLAIM `docs/voice-chat.md:163-170`) | If restarts fail, the scenario is impossible without C-4 | B-05 at Gate 2 |
| Hands-free barge-in | If it is unavailable, the MVP is blocked until C-5 | B-04 at Gate 2 |
| Thinking pauses | If neither silence nor Smart Turn copes, the interaction must change (C-3b, OD-17) | B-06 and the Smart Turn spike at Gate 2 |
| The Herdr protocol has no conditional send | The approval guard cannot be absolute. Two race windows (insertion and Enter) remain | Documented and measured (D-04, PT-19, PT-20). The owner decides on the residual risk under OD-19 after measurement. A conditional-submission proposal goes to Herdr upstream |

## Risks

Risks are ranked by likely effect on the one-hour walk. Security and privacy risks are in [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md#identified-risks).

| # | Risk | Likelihood / impact | Mitigation |
|---|---|---|---|
| 1 | Locked-screen recognition stops (JS scheduling, OEM killers) | Unknown / high | B-05 at Gate 2, D-09, C-4 |
| 2 | Hands-free barge-in is unavailable or unreliable | Unknown / high | B-04 at Gate 2, C-5 |
| 3 | Thinking pauses split turns, or make every turn slow | High / high | B-06, the Smart Turn spike, C-3 |
| 4 | Earbud microphone not used, or narrowband HFP hurts accuracy | Medium / high | D-01, B-03, OD-02, C-2 |
| 5 | Calls end on ordinary events | High today / high | D-03, D-07, D-10, D-12, OD-16 |
| 6 | No on-device recogniser on the OEM build | Medium / blocks | B-02, C-1 |
| 7 | A spoken reply lands in an approval prompt | Medium / high | D-04. The residual window is documented |
| 8 | A test build signed with a public key holds real credentials | Removed by design | D-17, AC-07.12, INSP-08 |
| 9 | Merge friction with a fast-moving upstream, especially D-16's 16 shared files | High / medium | Small PRs, F-08 go/no-go, upstream first |
| 10 | Battery or thermal limits exceeded | Unknown / medium | B-09, T-DEV-10 |

## Upstream contribution candidates

These are generic and contain nothing SwarmMaster-specific. Owner-recommended default for OD-15: **land them in the fork first, then propose the suitable ones upstream**. Upstream proposals follow `CONTRIBUTING.md`: small PRs with a test plan, and a Discussion first for substantial behaviour changes.

| Change | Why upstream would want it |
|---|---|
| D-02 configurable silence | The current constant cannot be changed in Settings, and the trade-off it fixes affects every user |
| D-04 approval guard | Enforces upstream's own documented rule (`docs/voice-chat.md:139-141`) |
| D-03 survive reconnects, with invariants | Keeps upstream's honest-failure semantics without ending the call |
| D-11 network-change probe | Generalises the Tailcat-only network callback |
| D-05 Local reconnect cues | Gives Local calls the reconnect state that Realtime already has |
| D-12, D-07, D-10, D-13 | Robustness fixes, one PR each |
| Doc fix: `docs/voice-chat.md:172-176` | Outdated text about Telecom registration |
| D-16 OpenAI-free build feature | A smaller build with no cloud dependency. Discussion first |
| To **Herdr** (not Whip): conditional submission, evaluated by the server at execution against its own state ([D-04 proposal](MVP-DESIGN.md#upstream-proposal-conditional-submission-in-herdr)) | Useful to every remote and automated client. The only way to close D-04's race windows. Filed after the phase 2 measurements |

## Outstanding decisions

This is the single, deduplicated list of the owner's open questions from workstreams A to D, the consolidation and the round-1 review.

- **Owner-recommended default (not yet decided)** records the owner's round-1 recommendations verbatim in substance. These are recommendations. They are **not** decisions until the owner confirms them.
- Entries marked **DECIDED** or **PARTLY DECIDED** record the owner's decisions of 2026-12-18 (round-2 review).
- **Blocks** names the earliest gate or item that needs the decision.

| ID | Decision | Raised by | Owner-recommended default (not yet decided) | Blocks |
|---|---|---|---|---|
| OD-01 | Reference phone: make, model, Android version, and whether an on-device recogniser with an offline English pack is available | A Q1, B Q1, D Q1 | **OnePlus 11 (Snapdragon 8 Gen 2, 16 GB), Android version to confirm.** Confirm the Android version and recogniser availability | Gate 1 |
| OD-02 | Exact earbuds, and their call-audio capability (CVSD, mSBC or LE Audio) | A Q2, B Q1, D Q2 | Confirm the exact model and its actual call-audio capabilities. **Open** | Gate 1 (facts), B-03 |
| OD-03 | Herdr backend: Legacy Herdr or Herdr Core? | D Q3 | Inspect the existing installation. **Open** | Gate 1 (facts), B-08 |
| OD-04 | An existing upstream Whip install on the phone | D Q4 | Side-by-side install with a distinct application ID (D-17) | Gate 1 (E-02) |
| OD-05 | Signing | D Q5, round-1 review | An owner-controlled keystore from the first real device test. The public preview key only with disposable credentials (D-17) | Gate 1 (E-01) |
| OD-06 | One-time downloads: Phonon, Smart Turn if C-3a, and the `herdr-core` test binary | D Q6, B | Yes: explicit, one-time, hash-verified downloads | Gate 1 |
| OD-07 | Form of notifications during a call (D-06) | A Q3, B, round-1 review | Short spoken notifications, configurable per session. Full replies to the user's explicit messages (N1, N2) | 4.1 |
| OD-08 | What happens when the earbuds disconnect mid-walk | A Q4, B Q2 | Suspend for 60 s, then end safely | 4.2 |
| OD-09 | How strong local-only mode is: D-08 only, or D-16 as well? | A Q5, C Q1, C Q2, round-1 review | Architectural removal of cloud speech (D-16), subject to the F-08 go/no-go | 3.2 |
| OD-10 | How long a voice call keeps waiting through an outage before ending | C Q3 | 10 minutes at first, with periodic audible reminders | 3.6 |
| OD-11 | Remote push (notify relay) | C Q4 | No for the MVP | — |
| OD-12 | Language for spoken replies | A Q6 | English for the MVP, with no architectural restriction on future languages | Gate 1 |
| OD-13 | Distribution | A Q7 | Sideload only | Before distribution |
| OD-14 | Performance thresholds (PT) and the walking silence value | B Q3 | Confirm the thresholds through actual measurements (B-09, B-06) | Before phase 6 |
| OD-15 | Upstream contribution policy | B, A | Fork first, then propose suitable generic improvements upstream | 3.x |
| OD-16 | An incoming phone call ends the voice call | Consolidation | Accept upstream behaviour for the MVP | Phase 6 |
| OD-17 | If silence alone fails PT-11: Smart Turn (C-3a), an explicit spoken end word plus a long timeout (C-3b), or relaxed thinking-pause targets? | Round-1 review (thinking pauses) | **DECIDED.** Prefer Smart Turn if the feasibility test meets the latency, accuracy and battery targets. Otherwise investigate a configurable spoken end-of-turn phrase (C-3b). Do not relax the targets yet | Gate 2 (applies the decision) |
| OD-18 | If C-5a and C-5b fail: build software echo cancellation (C-5c), or waive hands-free speech interruption in favour of an earbud tap? | Round-1 review (barge-in) | **DECIDED.** Speaking to interrupt is a fundamental MVP requirement. No waiver. An earbud tap may be an additional control, never a replacement. Re-plan around software echo cancellation (C-5c) if necessary | Gate 2 (applies the decision) |
| OD-19 | Approval guard: voice sends while `Working`; unsupported, unknown or stale prompt states; the measured residual race windows (W1 insertion, W2 Enter) | Round-1 review (approval guard) | **PARTLY DECIDED.** Allowed: voice sends while `Working`, subject to the checks. Fail closed for unsupported, unknown or stale prompt states (the coverage allowlist). **Still open:** the residual windows are **not accepted** until PT-19 and PT-20 are measured and their practical consequences understood. Investigate an upstream Herdr solution | Residual window: Gate 6 (AC-09.6). Measurement: Gate 2 (F-07) |

## Physical-device work for the owner

- **Phase 1 (E-07):** set up the phone.
- **Phase 2:** baseline observations B-01 to B-11, about 2 to 3 sessions.
- **Phase 4:** spot checks T-DEV-07 and T-DEV-14.
- **Phase 6:** every T-DEV acceptance test, E2E-00 and E2E-01.

The steps are in [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#physical-device-work-the-owner-must-do).
