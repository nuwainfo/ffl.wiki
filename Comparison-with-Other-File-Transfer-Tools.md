# Comparison with Other CLI File Transfer Tools

Most tools like `croc` are great for **one-to-one CLI transfers**.  
`ffl` is different: it creates a **standard HTTPS link** that can be opened by a browser, downloaded with `curl`, reused by multiple recipients, resumed, or embedded into apps.

---

## Table of Contents

- [Quick capability matrix](#quick-capability-matrix)
- [The biggest difference: paired transfer vs HTTPS delivery link](#the-biggest-difference-paired-transfer-vs-https-delivery-link)
- [Receiver experience](#receiver-experience)
- [Connectivity and routing](#connectivity-and-routing)
- [Security model](#security-model)
- [Embedded use cases](#embedded-use-cases)
- [Where each tool fits](#where-each-tool-fits)
- [Summary](#summary)
- [References](#references)

---

## Quick capability matrix

**Legend:** ✅ = Yes · ❌ = No · ➖ = Depends / not clearly stated · ⭐ = standout

| Dimension | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---:|---:|---:|---:|---:|---:|
| 🌐 Browser download, no install | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `curl` / `wget` download | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Clickable HTTPS URL handoff | ✅⭐ | ➖ | ❌ | ❌ | ❌ | ❌ |
| 👥 Natural one-to-many sharing | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Repeat downloads from same link | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ➖ |
| Resume interrupted downloads | ✅⭐ | ✅⭐ | ➖ | ➖ | ➖ | ✅⭐ |
| Download limits / lifetime controls | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ➖ |
| Human-verbal code phrase | ❌ | ❌ | ✅⭐ | ✅⭐ | ✅⭐ | ✅⭐ |
| P2P path when possible | ✅⭐ | ✅⭐ | ✅ | ✅ | ✅ | ❌ |
| Relay fallback | ✅ | ✅ | ✅ | ✅ | ✅ | ✅⭐ |
| Self-host / choose relay infra | ✅⭐ | ➖ | ✅ | ✅ | ✅ | ✅ |
| Folder / directory transfer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Multiple files / batch transfer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| stdin / piping support | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ✅⭐ |
| Sender can go offline after sharing | ✅⭐ *(upload mode)* | ❌ | ❌ | ❌ | ❌ | ❌ |
| Recipient verification beyond shared code | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ➖ |
| Transfer receipt / confirmation | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| APE / single portable binary strategy | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 🧩 Embedded mode for apps / agents | ✅⭐ | ➖ | ➖ | ➖ | ➖ | ➖ |
| Platform file adapters, e.g. Android `content://` | ✅⭐ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## The biggest difference: paired transfer vs HTTPS delivery link

Most CLI transfer tools are built around a paired session:

```text
sender runs tool  <->  receiver runs tool
one code, one session, usually one recipient
```

`ffl` is built around a reusable HTTPS delivery surface:

```text
sender creates link
    -> recipient A downloads in browser
    -> recipient B downloads with curl
    -> recipient C downloads later
```

That changes the mental model.

With `croc`, `magic-wormhole`, `portal`, or similar tools, the receiver usually needs the same tool installed and must join the transfer session. With `ffl`, the receiver can simply open a link.

> ⭐ **Key difference:** `ffl` is not only a “send this file to one other terminal” tool. It is closer to a temporary, resumable HTTPS delivery link with P2P acceleration when possible.

Common examples:

- send a build artifact to several testers,
- share a photo album with multiple family members,
- paste a temporary download link into chat or email,
- expose CI/CD or AI-agent output as a link,
- let a recipient retry without restarting the sender workflow.

`ffl` can still behave like a one-shot transfer tool, but its default output is a link. That makes one-to-many delivery natural instead of an afterthought.

---

## Receiver experience

### Most tools

```text
Install the same tool.
Receive a code or ticket.
Run the receive command.
Stay in the paired session.
```

This is excellent for developers and power users.

### `ffl`

```text
Open the HTTPS link.
Or use curl / wget.
Or use ffl for P2P download.
```

This is useful when recipients are customers, contractors, friends, family, mobile users, or people on locked-down corporate machines.

> 💡 **Practical takeaway:** If both sides are comfortable installing a CLI, many tools work well. If the receiver should only click a link, `ffl` is in a much smaller category.

---

## Connectivity and routing

| Topic | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---|---|---|---|---|---|
| Direct transport | WebRTC data channels | QUIC / iroh | Direct when reachable | Direct when possible | Same | Not direct-first |
| NAT traversal | WebRTC NAT traversal | QUIC hole punching | Direct or relay | Direct hints or relay | Same | Mostly relay-based |
| Relay role | HTTPS relay fallback | Relay fallback | Relay fallback | Transit relay | Same | Relay carries core traffic |
| Handoff | HTTPS URL | Ticket / dial info | Code phrase | Wormhole code | Wormhole code | Code phrase |
| Receiver protocol | Browser, `curl`, `wget`, or `ffl` | sendme / iroh client | portal client | wormhole client | wormhole-william client | croc client |

`ffl` prefers WebRTC P2P when possible. If direct P2P fails, it falls back to HTTPS relay, so the same link remains usable.

> ⚡ **Important:** Standard browser, `curl`, and `wget` access use HTTPS. For P2P speed on the receiver side, use `ffl` to download the link.

---

## Security model

| Topic | ffl | sendme (iroh) | portal | magic-wormhole | wormhole-william | croc |
|---|---|---|---|---|---|---|
| Key establishment | WebRTC DTLS; optional file-level E2EE | TLS + iroh protocol | PAKE-style model | PAKE / wormhole code | PAKE / wormhole code | PAKE / code phrase |
| E2EE scope | Optional AES-256-GCM file-level E2EE | Encrypted transport / verified blobs | End-to-end encryption | End-to-end encryption | Same | End-to-end encryption |
| Integrity | AEAD tags / checksum verification | BLAKE3-verified blobs | Protocol-dependent | Protocol-dependent | Same | Encrypted-channel integrity |
| Metadata exposure | P2P may reveal peer IP; relay/storage stay zero-knowledge under E2EE | P2P may reveal peer IP | P2P may reveal peer IP | Mailbox/transit metadata exists | Same | Relay sees connection metadata |

> 🔒 **Security note:** All tools make trade-offs between usability, metadata exposure, relay trust, and active-attacker resistance. For sensitive transfers, use authentication, recipient verification, and E2EE where available.

---

## Embedded use cases

Most tools are mainly user-facing CLIs.

`ffl` can also be used as a portable transfer engine inside another product.

```text
VFS  = host app provides files to ffl
Hook = ffl reports events and asks host for optional capabilities
APE  = one portable engine artifact for many host environments
```

Examples:

- 📱 Android app exposes `content://` files through VFS.
- 🖼️ Host app generates thumbnails through Hook endpoint routing.
- 🤖 MCP server drives `ffl` from an AI-agent workflow.
- 🧪 Automation parses `--json` or listens to `--hook` events.

> 🧩 **Why this matters:** This moves `ffl` beyond “a CLI tool you run manually” into “a transfer engine apps can embed.”

---

## Where each tool fits

### `ffl`

Best when you want:

- 🌐 browser / `curl` / `wget` receiving,
- 👥 one link for multiple recipients,
- 🔁 repeat or resumable downloads,
- ⚡ P2P acceleration with relay fallback,
- ☁️ optional upload when both sides cannot stay online,
- 🧩 an embeddable transfer engine for apps, agents, or automation.

### `croc`

Best when you want a very simple CLI-to-CLI transfer, code-phrase UX, relay-first reliability, E2EE, and resume support.

### `magic-wormhole` / `wormhole-william`

Best when you want a mature wormhole-code workflow, PAKE-based secret exchange, and compatibility with the Magic Wormhole ecosystem.

### `sendme` / iroh

Best when you want modern QUIC-based transfer, BLAKE3-verified blobs, resumability, and both sides can use compatible iroh tooling.

### `portal`

Best when you want a simple terminal-to-terminal transfer flow with a code-style handoff.

---

## Summary

The shortest comparison is:

```text
croc / wormhole style:
  pair two endpoints and transfer

ffl style:
  create an HTTPS link and deliver to one or many receivers
```

That is the main distinction.

`ffl` overlaps with CLI transfer tools, but its center of gravity is different: it is a **browser-compatible, P2P-first, one-to-many file delivery engine** that can also be embedded into native apps, MCP servers, GUIs, and automation workflows.

---

## References

Official project pages:

- **ffl**: https://github.com/nuwainfo/ffl
- **sendme (iroh)**: https://github.com/n0-computer/sendme
- **iroh**: https://github.com/n0-computer/iroh
- **portal**: https://github.com/SpatiumPortae/portal
- **magic-wormhole**: https://magic-wormhole.readthedocs.io/
- **wormhole-william**: https://github.com/psanford/wormhole-william
- **croc**: https://github.com/schollz/croc
