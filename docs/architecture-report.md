# Resonance: Audited Final Plan

Resonance is a real-time voice chat app. Status: Reviewed (Dec 14, 2026, 6:01 AM UTC+8). One document with every decision made so far. Documentation only; nothing has been built.

> **Audit note:** Signaling is no longer relayed by the hub. LiveKit handles voice signaling, so the hub's jobs are IDs, the user list, text history and issuing LiveKit tokens. Items 1 and 3 below reflect this.

## Update log (Dec 14, 2026, UTC+8)

| # | Change | Replaces |
| --- | --- | --- |
| 0 | App name set to Resonance | Unnamed (Real-Time Voice Chat App) |
| 1 | Hosting: public-IP cloud VM | Home server and Tailscale options |
| 2 | Tailscale removed from deployment and not bundled | Bundling research and install guidance |
| 3 | Room soft cap: 40 users | 100-user version (voided) and the 6-user Tailscale limit |
| 4 | Voice: single-node LiveKit with built-in TURN | Peer-to-peer mesh, which can't handle 40 users |
| 5 | Hub: 30 s heartbeat, history limited to the last 50–100 messages with paging, signaling relay removed | Unbounded history and hub signaling relay |
| 6 | Caddy on 443 routes three domains | Single-service port 443 |
| 7 | Targets: Windows x64, macOS Intel, macOS Apple Silicon | Windows ARM64 (removed; an earlier wrong removal of x64 was reverted) |
| 8 | Generate button: fresh random urn:uuid per click | Typed IDs only |
| 9 | Anti-over-engineering rules active on the R&D lead and architecture researcher | No written rules |

## 1. Server

| | Item | Detail |
| --- | --- | --- |
| Host | One public-IP cloud VM (2 vCPU / 4 GB) | Runs everything below. |
| Hub | One Rust process (tokio + tokio-tungstenite + rusqlite): WebSocket hub + SQLite | Handles ID registration, the online user list, text history and LiveKit tokens. Signaling is handled by LiveKit (see item 3). |
| Data | Text history only | One SQLite table: messages (id, sender_id, text, created_at). IDs and presence are kept in memory. Audio is never stored. |
| Network | Caddy on TCP 443 with three domains | Chat hub, LiveKit signaling and LiveKit TURN over TLS, routed by domain name. |
| Open | Extra UDP port | UDP 443 or UDP 7882: open decision, see item 10. |

## 2. Room size

Soft cap of 40 concurrent users per room. The 100-user version is void.

## 3. Voice and hub behavior

| | Item | Detail |
| --- | --- | --- |
| Voice | Single-node LiveKit on the same server | Forwards each speaker's audio to the room and has TURN built in. Peer-to-peer can't reach 40 users: each person would need 39 connections and about 1.75 Mbps up and down. |
| Hub | 30-second heartbeat | Ping/pong drops dead connections. |
| Hub | Paged history | New users get the last 50 to 100 messages and can load older ones by message id. |
| Hub | Signaling relay removed | The hub issues a LiveKit token with the user's ID as identity; LiveKit does the rest. |

## 4. Platforms

| Target | Build | Output |
| --- | --- | --- |
| Windows x64 | electron-builder --win --x64 | NSIS installer (.exe) |
| macOS Intel | electron-builder --mac --x64 | .dmg |
| macOS Apple Silicon | electron-builder --mac --arm64 | .dmg |

Windows ARM64 is removed.

## 5. App framework

Electron for the Resonance app ([Electron docs](https://www.electronjs.org/docs/latest/)); electron-builder for packaging ([electron-builder](https://www.electron.build/)).

## 6. Code signing

| | Item | Detail |
| --- | --- | --- |
| Rule | Not mandatory on either platform | Fine for sharing with friends. |
| Windows | Unsigned works | SmartScreen warns; users click More info, then Run anyway. |
| macOS | Ad-hoc signing plus manual allow | electron-builder ad-hoc signs by default; users open it once via Privacy & Security > Open Anyway. |
| Release | Get the Apple Developer account before a public release | Enables Developer ID signing and notarization. |

## 7. Tailscale

Not bundled and removed from deployment.

## 8. Generate button

| | Item | Detail |
| --- | --- | --- |
| Click | New random urn:uuid:<UUID> every time | From crypto.randomUUID(); never reused. |
| Field | Editable | The user can edit or copy it, or enter with it. |
| Server | Occupancy check on join only | Nothing is stored ahead of time. |

Specs: [RFC 9562 (UUID)](https://www.rfc-editor.org/rfc/rfc9562) and [MDN: crypto.randomUUID()](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID).

## 9. Anti-over-engineering rules

Active on both 研发主管 (R&D lead) and 架构拆解研究员 (architecture researcher).

1. Simplicity first: build only what the current requirement asks for; no abstraction layers, interfaces or extension points reserved for later.
2. No over-abstraction: no interface, base class or factory for a single call site; don't extract shared modules for fewer than three repeats.
3. Simple tech choices: use the standard library before a third-party framework; justify why any new dependency is irreplaceable.
4. Restrained architecture: monolith by default; no microservices, message queues or cache layers unless the user explicitly asks.
5. Every design decision must pass 'if I delete it, does the feature break?'; keep only what does.
6. Less code is better: self-check before committing and delete anything not directly serving the current requirement.
7. Deliver a 'not done' list of optimizations and abstractions considered but deliberately skipped, for the user to overrule.
8. Architecture researcher only: designs follow the same rules; diagrams and component lists include only what this stage needs, with no rehearsal of future expansion.

## 10. Open decisions

| Decision | Facts |
| --- | --- |
| Open an extra UDP port (yes / no) | With TCP 443 only, all audio runs over TURN/TLS on TCP and quality drops on lossy networks; UDP 443 or UDP 7882 is strongly recommended. |
| Bandwidth budget | About 5 Mbps outbound with 3 speakers; about 70 Mbps with all 40 mics on. |
