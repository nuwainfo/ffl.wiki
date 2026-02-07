# Comparison with Other CLI File Transfer Tools

This page compares **CLI-first file transfer tools** with an emphasis on:

- **Ad-hoc “one-shot” transfers** (not long-running sync/daemons)
- **Direct P2P paths** (when possible) + **relay fallback** (when direct is not possible)
- Recipient experience: **browser / standard HTTP clients** vs “both sides must install a client”

> Scope: This page intentionally focuses on *CLI tools*. Web-only services (e.g., wormhole.app) and sync systems (e.g., Syncthing) are out of scope.

---

## Quick capability matrix (✅/❌/➖ + ⭐)

**Legend:** ✅ = Yes · ❌ = No · ➖ = Depends / Not clearly stated · ⭐ = standout

| Dimension | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---:|---:|---:|---:|---:|---:|
| **Receiver supports Browser (no install)** | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Receiver supports standard HTTP clients (`curl`/`wget`)** | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| URL / link handoff (clickable) | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Code phrase handoff (human-verbal) | ❌ | ❌ | ✅⭐ | ✅⭐ | ✅⭐ | ✅⭐ |
| Attempts direct P2P path when possible | ✅⭐ | ✅⭐ | ✅ | ✅ | ✅ | ❌ |
| Automatic fallback relay when direct fails | ✅ | ✅ | ✅ | ✅ | ✅ | ✅⭐ *(relay-first)* |
| Self-host relay / choose your own infra | ✅⭐ | ➖ | ✅ | ✅ | ✅ | ✅ |
| Resume interrupted transfers | ✅⭐ | ✅⭐ | ➖ | ➖ | ➖ | ✅⭐ |
| Folder / directory transfer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| stdin / piping support | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ✅⭐ |
| Sender can go offline after sharing | ✅⭐ *(optional upload mode)* | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Hardcore comparison: connectivity, routing, and crypto model

This section is “systems-level”: what’s on the wire, what’s centralized, and what security properties come from which component.

### A) Connectivity & routing

| Topic | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---|---|---|---|---|---|
| **Direct transport** | WebRTC (data channels) | QUIC (iroh) | Direct transfer (e.g., LAN) | Direct connection when possible | Same as wormhole | Not direct-first |
| NAT traversal strategy | WebRTC NAT traversal | QUIC hole punching | Direct if reachable | Hints for direct; else relay | Same | Avoids NAT complexity by relaying |
| Relay role for bulk data | HTTPS relay via tunnel fallback | Relay fallback | Relay fallback | Transit Relay for bulk data | Same | Relay carries bulk data (core path) |
| Coordination / rendezvous | URL/link session | Ticket (dial info) | Code phrase | Mailbox server (PAKE + hints) | Mailbox server (wormhole) | Code phrase bootstraps session |
| Default “central” services | ffl host + optional tunnels | Public relay ecosystem | Public relay (by default) | Public mailbox + transit (by default) | Same | Public relay (by default) |

### B) Security model

| Topic | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---|---|---|---|---|---|
| Key establishment | WebRTC DTLS; optional file E2EE | TLS + protocol | PAKE2 (password-auth) | PAKE (code phrase) | PAKE (code phrase) | PAKE (code phrase) |
| E2EE scope | Optional AES-256-GCM (file level) | Encrypted connections; protocol-level integrity | End-to-end encryption | End-to-end encryption (server can’t read) | Same | End-to-end encryption |
| Integrity verification | AEAD tags in E2EE mode; DTLS for transport | BLAKE3-verified streaming (iroh-blobs) | Transport/protocol dependent | Protocol-dependent; encrypted transit | Same | Encrypted channel (integrity via AEAD) |
| Active MITM considerations | Depends on handshake/auth settings | Depends on ticket secrecy | Depends on code secrecy | Depends on code secrecy + user vigilance | Same | Depends on code secrecy + user vigilance |
| Metadata exposure (high-level) | Direct P2P can reveal peer IP; relay sees ciphertext under E2EE | Direct P2P can reveal peer IP; relay fallback | Direct P2P can reveal peer IP; relay fallback | Mailbox/transit are centralized; direct can reveal peer IP | Same | Relay sees connections; contents encrypted |

---

## References (official project pages)

- **ffl**: https://github.com/nuwainfo/ffl
- **sendme (iroh)**: https://github.com/n0-computer/sendme
- **iroh**: https://github.com/n0-computer/iroh
- **portal**: https://github.com/SpatiumPortae/portal
- **magic-wormhole**: https://magic-wormhole.readthedocs.io/
- **wormhole-william**: https://github.com/psanford/wormhole-william
- **croc**: https://github.com/schollz/croc
