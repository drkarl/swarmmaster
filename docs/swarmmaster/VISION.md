# SwarmMaster vision

SwarmMaster is a privacy-first Android app for working with AI coding agents that run on your own computer. You can use it by sight, with chat and a terminal, or hands-free, by holding a natural voice conversation.

SwarmMaster is a fork of [Whip](https://github.com/kosumic/whip) (upstream `kosumic/whip`), licensed under AGPL-3.0-or-later. It keeps Whip's history, licence and attribution. The Whip name and artwork are reserved by upstream (see [`BRANDING.md`](../../BRANDING.md)). This fork does not use them as its own branding (see [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#branding-reservation)).

The project's documents:

| Document | Purpose |
|---|---|
| [VISION.md](VISION.md) | This page: purpose, reference scenario, environment, scope |
| [MVP-REQUIREMENTS.md](MVP-REQUIREMENTS.md) | MVP-01 to MVP-10, with stable IDs and measurable acceptance criteria |
| [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md) | The upstream commit, architecture, capabilities, dependencies and licence |
| [MVP-GAP-ANALYSIS.md](MVP-GAP-ANALYSIS.md) | Evidence-based status of each requirement against upstream |
| [MVP-DESIGN.md](MVP-DESIGN.md) | Design decisions that close only the verified gaps |
| [MVP-IMPLEMENTATION-PLAN.md](MVP-IMPLEMENTATION-PLAN.md) | Ordered plan and the owner's outstanding decisions |
| [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md) | Automated, rig, physical-device and end-to-end tests |
| [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md) | Trust boundaries, data flows, credentials, local-only guarantees and risks |

## Purpose

People already run coding agents (Claude Code, Codex, OpenCode, Pi, Antigravity CLI and others) on their own machines inside the [Herdr](https://herdr.dev) terminal multiplexer. SwarmMaster lets them reach those agent sessions from an Android phone. They can use them visually, or carry on a spoken conversation without looking at the phone.

The project aims for the shortest path to that goal:

- Reuse what upstream Whip already does.
- Change only what a requirement actually needs.
- Keep the fork easy to merge with upstream.

## Reference scenario

> The user leaves home for a one-hour walk wearing Bluetooth earbuds, with the Android phone locked and in their pocket. They connect securely to an existing agent session managed by Herdr and conduct a continuous, natural conversation with the agent without needing to touch or look at the phone.
>
> The user can ask questions, receive responses, discuss technical decisions, interrupt spoken responses, receive relevant notifications and resume conversations after temporary connectivity interruptions.
>
> The same agent session must remain accessible through the existing visual chat and terminal interfaces.

This scenario, run on the reference device as the one-hour walk (see [MVP-TEST-PLAN.md](MVP-TEST-PLAN.md#e2e-01-one-hour-walk)), is the culminating acceptance test. The MVP is complete when it passes together with the automated, rig, device, security and privacy checks listed in the [definition of done](MVP-REQUIREMENTS.md#mvp-definition-of-done).

## Reference environment

| Item | Reference | Status |
|---|---|---|
| Phone | Android, Snapdragon 8 Gen 2 | Candidate: OnePlus 11 (Snapdragon 8 Gen 2, 16 GB). Android version and on-device recogniser still to be confirmed (decision OD-01) |
| Audio | Bluetooth earbuds | Model and supported profiles (HFP narrowband or wideband, LE Audio) still to be confirmed. Open (OD-02) |
| Network | Home Wi-Fi and mobile data. Private networking comes from a separately installed Tailscale client | SwarmMaster sees an ordinary SSH target. It does not manage the tunnel |
| Remote side | A personal computer running Herdr, with coding agents inside Herdr panes | Which Herdr backend is used, Legacy Herdr or Herdr Core, is still to be confirmed. Open (OD-03) |
| Speech | Speech-to-text and text-to-speech both run on the phone | No speech servers, no speech APIs, no speech subscriptions |

## Primary use cases

1. **Hands-free conversation.** Talk to an existing agent session with the screen locked: ask, listen, pause to think, interrupt.
2. **Visual chat.** Read complete agent replies, including code that is not spoken, in the existing Chat View.
3. **Terminal.** Drive the same agent pane in the interactive terminal, with the touchscreen, the software keyboard or a physical keyboard.
4. **Switching modes.** Move between voice, chat and terminal, and between desktop and phone, without starting a new agent session.
5. **Staying informed.** Hear relevant agent notifications during a conversation, and hear about disconnections and recoveries.

## Orchestrators

Agent orchestration systems are an important use case. Firstmate is the reference one: it runs several agents and talks to them through Herdr panes. SwarmMaster must not depend on any particular orchestrator. Notification priorities and project logic belong to the remote agent or orchestrator, not to the app.

## Out of scope for the MVP

- General-purpose multiplexer clients, or any multiplexer other than Herdr.
- New transport protocols, relays or mosh-style session layers. SSH is the only transport.
- Remote speech inference, cloud speech providers as a dependency, or custom noise suppression.
- Custom agent orchestration, or coupling to a specific orchestrator.
- A full rebrand of the app. The repository documents SwarmMaster's identity. The branding assets that must be replaced before any distributed build are listed in [UPSTREAM-BASELINE.md](UPSTREAM-BASELINE.md#branding-reservation).
- Connecting to work computers, or any assumption that personal remote access is allowed in a corporate environment.
- iOS. Upstream supports it, but the MVP covers Android only.
- Features added only because they might be useful later.

## Guiding rules

- If upstream already meets a requirement, keep upstream's implementation.
- Every change must trace to a requirement ID (see [MVP-DESIGN.md](MVP-DESIGN.md#decision-to-requirement-map)).
- Prefer small, separately testable changes that could also go upstream.
- A requirement counts as satisfied only on evidence: a test run or a device observation, never a README claim.
