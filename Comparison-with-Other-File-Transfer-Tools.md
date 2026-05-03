# Comparison with Other File Transfer Tools

Most CLI tools like `croc` and `magic-wormhole` are built around a **paired one-to-one transfer session**.

`ffl` uses a different model: it creates a **standard HTTPS delivery link** that can be opened by a browser, downloaded with `curl` / `wget`, reused by multiple recipients, resumed, or embedded into another app.

This page starts with CLI-first tools, then compares `ffl` with app-first, server-hosted, browser-first, and sync-oriented tools.

---

## Table of Contents

- [Main comparison: CLI file transfer tools](#main-comparison-cli-file-transfer-tools)
- [The biggest difference: paired transfer vs HTTPS delivery link](#the-biggest-difference-paired-transfer-vs-https-delivery-link)
- [Hardcore comparison: connectivity, routing, and crypto model](#hardcore-comparison-connectivity-routing-and-crypto-model)
  - [Connectivity and routing](#connectivity-and-routing)
  - [Security model](#security-model)
- [App-first comparison: LocalSend-like tools](#app-first-comparison-localsend-like-tools)
- [Server-hosted comparison: transfer.sh-like services](#server-hosted-comparison-transfersh-like-services)
- [Browser-first comparison: PairDrop / Snapdrop-like tools](#browser-first-comparison-pairdrop--snapdrop-like-tools)
- [Sync and remote-copy tools](#sync-and-remote-copy-tools)
- [Where `ffl` fits](#where-ffl-fits)
- [References](#references)

---

## Main comparison: CLI file transfer tools

This is the primary comparison: ad-hoc, CLI-first file transfer tools.

**Legend:** ✅ = Yes · ❌ = No · ➖ = Depends / not clearly stated · ⭐ = standout

| Dimension | ffl | croc | magic-wormhole | sendme / iroh | portal |
|---|---:|---:|---:|---:|---:|
| 🌐 Receiver can use browser, no install | ✅⭐ | ❌ | ❌ | ❌ | ❌ |
| Receiver can use `curl` / `wget` | ✅⭐ | ❌ | ❌ | ❌ | ❌ |
| Clickable HTTPS URL handoff | ✅⭐ | ❌ | ❌ | ➖ | ❌ |
| 👥 Natural one-to-many sharing | ✅⭐ | ❌ | ❌ | ❌ | ❌ |
| Repeat downloads from same link | ✅⭐ | ➖ | ➖ | ➖ | ➖ |
| Resume interrupted downloads | ✅⭐ | ✅⭐ | ➖ | ✅⭐ | ➖ |
| Download limits / link lifetime controls | ✅⭐ | ➖ | ➖ | ➖ | ➖ |
| Human-verbal code phrase | ❌ | ✅⭐ | ✅⭐ | ❌ | ✅⭐ |
| P2P path when possible | ✅⭐ | ❌ | ✅ | ✅⭐ | ✅ |
| Relay fallback | ✅ | ✅⭐ | ✅ | ✅ | ✅ |
| Self-host / choose relay infra | ✅⭐ | ✅ | ✅ | ➖ | ✅ |
| Folder / directory transfer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Multiple files / batch transfer | ✅ | ✅ | ✅ | ✅ | ✅ |
| stdin / piping support | ✅⭐ | ✅⭐ | ➖ | ➖ | ➖ |
| Sender can go offline after sharing | ✅⭐ *(upload mode)* | ❌ | ❌ | ❌ | ❌ |
| Recipient verification beyond shared link/code | ✅⭐ | ➖ | ➖ | ➖ | ➖ |
| Receipt / confirmation workflow | ✅⭐ | ❌ | ❌ | ❌ | ❌ |
| APE / portable single-binary strategy | ✅⭐ | ❌ | ❌ | ❌ | ❌ |
| 🧩 Embeddable into apps / agents | ✅⭐ | ➖ | ➖ | ➖ | ➖ |
| Platform file adapters, e.g. Android `content://` | ✅⭐ | ❌ | ❌ | ❌ | ❌ |

> 💡 **Short version:** `croc`-style tools are excellent for pairing two terminals. `ffl` is built around a reusable HTTPS link.

---

## The biggest difference: paired transfer vs HTTPS delivery link

Most CLI transfer tools are designed like this:

```text
sender runs tool  <->  receiver runs tool
one code, one session, usually one recipient
```

`ffl` is designed like this:

```text
sender creates an HTTPS link
    -> recipient A opens it in a browser
    -> recipient B downloads it with curl
    -> recipient C downloads it later
```

That changes the mental model.

With `croc`, `magic-wormhole`, `portal`, or similar tools, the receiver usually joins a paired transfer session using the same tool or compatible protocol.

With `ffl`, the output is a standard HTTPS link. That makes common sharing patterns feel natural:

- send one artifact to multiple testers,
- paste a temporary download link into chat or email,
- let recipients retry without restarting the workflow,
- use browser / `curl` / automation as the receiving side,
- optionally upload so the sender can go offline.

> ⭐ **Key distinction:** `ffl` is not only a “send this file to one other terminal” tool. It is closer to a temporary, resumable HTTPS delivery surface with P2P acceleration when possible.

---

## Hardcore comparison: connectivity, routing, and crypto model

This section is intentionally more technical. It focuses on what is on the wire, what is centralized, and which component provides which security property.

### Connectivity and routing

| Topic | ffl | croc | magic-wormhole | sendme / iroh | portal |
|---|---|---|---|---|---|
| Direct transport | WebRTC data channels | Not direct-first | Direct connection when possible | QUIC / iroh | Direct when reachable |
| NAT traversal | WebRTC NAT traversal | Mostly avoids NAT complexity through relay | Direct hints + relay fallback | QUIC hole punching + relay | Direct or relay |
| Relay role | HTTPS relay fallback | Relay carries the core traffic path | Transit relay for bulk data | Relay fallback | Relay fallback |
| Handoff model | HTTPS URL | Code phrase | Wormhole code | Ticket / dial info | Code phrase |
| Receiver protocol | Browser, `curl`, `wget`, or `ffl` | croc client | wormhole client | sendme / iroh client | portal client |
| One-to-many behavior | Natural link reuse | Not the primary model | Not the primary model | Not the primary model | Not the primary model |
| Offline sender option | Optional upload mode | No | No | No | No |

`ffl` prefers WebRTC P2P when possible. If direct P2P fails, the same HTTPS link can still work through relay fallback.

> ⚡ **Note:** Browser, `curl`, and `wget` downloads use the HTTPS path. For receiver-side P2P acceleration, use `ffl` to download the link.

### Security model

| Topic | ffl | croc | magic-wormhole | sendme / iroh | portal |
|---|---|---|---|---|---|
| Main trust / handoff primitive | HTTPS link + optional auth / recipient verification | Shared code phrase | Wormhole code / PAKE | Ticket / protocol identity | Code / pairing model |
| Key establishment | WebRTC DTLS; optional file-level E2EE | PAKE / code phrase | PAKE / wormhole code | TLS + iroh protocol | PAKE-style / protocol dependent |
| E2EE scope | Optional AES-256-GCM file-level E2EE | End-to-end encrypted transfer | End-to-end encrypted transfer | Encrypted transport / verified blobs | End-to-end encryption model |
| Integrity | AEAD tags / checksum verification | Encrypted-channel integrity | Protocol-dependent encrypted transit | BLAKE3-verified blobs | Protocol-dependent |
| Relay / server visibility | Relay or upload storage stays zero-knowledge under E2EE | Relay sees metadata; contents encrypted | Mailbox / transit metadata exists | Relay metadata exists | Relay metadata exists |
| Metadata exposure | P2P may reveal peer IP; relay mode hides direct peer path | Relay sees both sides | Direct mode may reveal peer IP | Direct mode may reveal peer IP | Direct mode may reveal peer IP |

> 🔒 **Security note:** These tools optimize for different threat models. For sensitive transfers, use E2EE, recipient verification, short lifetimes, and download limits where available.

---

## App-first comparison: LocalSend-like tools

LocalSend is an excellent app-first tool for nearby devices on the same local network.

This is a different category from CLI-first transfer tools, but users may still compare them because both solve “send files between devices.”

| Dimension | ffl | LocalSend-like tools |
|---|---:|---:|
| Primary model | HTTPS link delivery | Nearby-device app sharing |
| Best environment | Internet or mixed networks | Same LAN / local Wi-Fi |
| Receiver install required | No, browser / `curl` works | Usually app installed on both sides |
| One-to-many link sharing | ✅⭐ | ➖ |
| P2P / direct path | ✅ WebRTC when possible | ✅ Local network |
| Relay / internet fallback | ✅ | Usually not the main model |
| Works well for non-technical recipients | ✅ link click | ✅ app UI |
| CLI / automation | ✅⭐ | ❌ / limited |
| Embeddable engine | ✅⭐ | ❌ / not the main goal |

> 📱 **Practical takeaway:** LocalSend is great for nearby devices. `ffl` is better when you want an internet-ready HTTPS link that works with browsers, `curl`, automation, or embedded hosts.

---

## Server-hosted comparison: transfer.sh-like services

Services like `transfer.sh` are upload-first: the sender uploads data to a server, then shares a URL.

`ffl` can also behave like temporary server delivery through upload mode, but its default model is P2P-first with relay fallback.

| Dimension | ffl | transfer.sh-like services |
|---|---:|---:|
| Default model | P2P-first HTTPS link | Upload-to-server first |
| Browser / `curl` receiver | ✅⭐ | ✅⭐ |
| Sender can go offline | ✅ with upload mode | ✅ after upload |
| Direct P2P path | ✅⭐ | ❌ |
| Relay fallback before upload | ✅ | ❌ |
| Server sees file content | Zero-knowledge under E2EE | Depends on service / encryption |
| Self-hostable infra | ✅ tunnels / relay options | ✅ for self-hosted instances |
| One-to-many delivery | ✅⭐ | ✅ |
| Embedded mode | ✅⭐ | ❌ / not the focus |

> ☁️ **Practical takeaway:** transfer.sh-like tools are simple temporary hosting. `ffl` covers that use case with upload mode, but also supports live P2P delivery and embedded workflows.

---

## Browser-first comparison: PairDrop / Snapdrop-like tools

Browser-first tools are great when both sides can open a web app and interact in real time.

| Dimension | ffl | PairDrop / Snapdrop-like tools |
|---|---:|---:|
| Receiver uses browser | ✅⭐ | ✅⭐ |
| Sender can be CLI-only | ✅⭐ | ❌ |
| Standard HTTPS file link | ✅⭐ | ➖ |
| `curl` / `wget` receiver | ✅⭐ | ❌ |
| One-to-many reusable link | ✅⭐ | ➖ |
| Direct P2P path | ✅ | ✅ |
| Relay / internet rooms | ✅ | ➖ |
| Automation / CI usage | ✅⭐ | ❌ |
| Embedded transfer engine | ✅⭐ | ❌ |

> 🌐 **Practical takeaway:** Browser-first tools are convenient for interactive human sharing. `ffl` is more scriptable, link-oriented, and suitable for automation or app embedding.

---

## Sync and remote-copy tools

Tools such as Syncthing, rsync, and rclone solve a different problem.

| Tool family | Main purpose | Why it is different from `ffl` |
|---|---|---|
| Syncthing | Continuous device-to-device synchronization | Long-running sync, not temporary link delivery |
| rsync | Efficient remote copy / mirroring | Requires SSH or remote endpoint setup |
| rclone | Cloud / remote storage copy and sync | Backend-oriented, not ad-hoc recipient delivery |

> 🧭 **Scope note:** These are excellent tools, but they are not direct substitutes for temporary browser-ready file delivery links.

---

## Where `ffl` fits

Use `ffl` when you want:

- 🌐 a browser-ready HTTPS link,
- 👥 one link that can serve multiple recipients,
- 🔁 repeatable / resumable downloads,
- ⚡ P2P acceleration with relay fallback,
- ☁️ optional upload when both sides cannot stay online,
- 🔒 optional file-level E2EE and recipient controls,
- 🧩 an embeddable transfer engine for apps, agents, GUIs, or automation.

Use other tools when they better match the job:

- `croc`: simple CLI-to-CLI transfer with code phrase UX.
- `magic-wormhole`: mature wormhole-code workflow and PAKE-based handoff.
- `sendme` / iroh: modern QUIC / BLAKE3-verified transfer when both sides can use compatible tooling.
- LocalSend: nearby-device sharing on the same local network.
- transfer.sh-like tools: simple upload-first temporary hosting.
- Syncthing / rsync / rclone: continuous sync or remote-copy workflows.

**Summary:**

```text
croc / wormhole style:
  pair two endpoints and transfer

ffl style:
  create an HTTPS link and deliver to one or many receivers
```

`ffl` overlaps with CLI transfer tools, but its center of gravity is different: it is a **browser-compatible, P2P-first, one-to-many file-delivery engine** that can also be embedded into native apps, MCP servers, GUIs, and automation workflows.

---

## References

Official project pages:

- **ffl**: https://github.com/nuwainfo/ffl
- **croc**: https://github.com/schollz/croc
- **magic-wormhole**: https://magic-wormhole.readthedocs.io/
- **sendme**: https://github.com/n0-computer/sendme
- **iroh**: https://github.com/n0-computer/iroh
- **portal**: https://github.com/SpatiumPortae/portal
- **LocalSend**: https://github.com/localsend/localsend
- **transfer.sh**: https://github.com/dutchcoders/transfer.sh
- **PairDrop**: https://github.com/schlagmichdoch/PairDrop
- **Syncthing**: https://syncthing.net/
