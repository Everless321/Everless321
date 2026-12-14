# Hi, I'm Everless

**Systems & AI Tooling Engineer · Open-Source Maintainer**

I design and ship local-first desktop applications, multimodal LLM/ASR pipelines, AI agent infrastructure (MCP & coding-agent hooks), and security-hardened network services in **TypeScript**, **Go**, **Rust**, and **Python**.

[![Website](https://img.shields.io/badge/Website-everless.app-0F172A?style=flat-square&logo=googlechrome&logoColor=38BDF8)](https://everless.app)
[![dYm Docs](https://img.shields.io/badge/Docs-dym.everless.app-0F172A?style=flat-square&logo=readthedocs&logoColor=22C55E)](https://dym.everless.app)
[![npm: polydl](https://img.shields.io/npm/v/polydl?style=flat-square&logo=npm&label=npm%3A%20polydl&color=CB3837)](https://www.npmjs.com/package/polydl)

---

## Featured Open-Source Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[dYm](https://github.com/Everless321/dYm)**<br/>[![Stars](https://img.shields.io/github/stars/Everless321/dYm?style=flat-square&color=eab308)](https://github.com/Everless321/dYm/stargazers) [![Forks](https://img.shields.io/github/forks/Everless321/dYm?style=flat-square)](https://github.com/Everless321/dYm/network/members) | `TypeScript` `Electron 39` `React 19` `Next.js 15` `SQLite` | **Cross-platform media workbench & map-reduce multimodal AI video analysis platform.** Supports 7 Vision LLM protocols (OpenAI Responses/Chat/Codex, Anthropic, Gemini, Grok, local Ollama) + 3 ASR protocols, Douyin/Bilibili/Kuaishou acquisition, S3 SigV4 cloud tiering with local LRU cache, remote WebSocket fleet panel, and an event-driven JS scripting engine ([dym.everless.app](https://dym.everless.app)). |
| **[PolyDL](https://github.com/Everless321/PolyDL)**<br/>[![npm](https://img.shields.io/npm/v/polydl?style=flat-square&color=cb3837)](https://www.npmjs.com/package/polydl) | `TypeScript` `Node.js` `CLI` `Protobuf` | **Published multi-platform media SDK & CLI (`pdl`)** powering `dYm`. Implements pure-TypeScript protocol & cryptographic signature ports (Douyin ABogus/XBogus + Webcast protobuf danmaku; Kuaishou `__NS_hxfalcon` / `__NS_sig3` verified against Python golden test vectors) and deterministic `DeviceProfile` generation. |
| **[turnlite](https://github.com/Everless321/turnlite)** | `Go 1.24` `pion/turn` `STUN/TURN` `TURNS` | **Single-binary, SSRF-hardened STUN/TURN & TURNS relay server.** Features `coturn`-compatible TURN REST (`static-auth-secret`) HMAC-SHA1 ephemeral credentials, reusable `turnrest` Go library, mtime-cached hot-reloading TLS certificates, and strict `net/netip` peer filtering blocking IPv4-mapped IPv6 bypasses, cloud metadata (`169.254.0.0/16`), RFC1918, CGNAT, and ULA ranges. |
| **[claude-mods](https://github.com/Everless321/claude-mods)** | `TypeScript` `AI Agents` `OpenAI API` | **Plugin marketplace for AI coding agents (`everless-mods`).** Includes `bilingual-translator`, an in-process hook plugin backed by OpenAI-compatible chat completion endpoints for zero-context-leakage ZH↔EN prompt/response translation with deterministic code-block masking. |
| **[Iris](https://github.com/Everless321/Iris)**<br/>[![Stars](https://img.shields.io/github/stars/Everless321/Iris?style=flat-square&color=eab308)](https://github.com/Everless321/Iris/stargazers) | `Rust` `QUIC` `mTLS` `Prometheus` | **Multi-hop encrypted relay & control plane.** Built on Rust async networking with mutual TLS authentication, QUIC datagram transport, and Prometheus metrics export. |
| **[conduit](https://github.com/Everless321/conduit)** | `Rust` `MCP` `SSH` | **Zero-credential-exposure SSH-over-MCP server.** Hexagonal-architecture Model Context Protocol runtime allowing AI agents to operate remote Linux hosts through opaque `session_id` handles without exposing SSH keys or passwords to model context. |

---

## Engineering Focus & Stack

- **AI & Multimodal Systems**: Map-reduce video/audio understanding pipelines, OpenAI Responses & Chat Completions integrations, `openai/codex-action` automated repository workflows, Model Context Protocol (MCP) servers, and coding-agent hook runtimes.
- **Systems & Network Security**: Go (`pion/turn`, `net/netip` SSRF filtering, TLS hot-reload) and Rust (`tokio`, QUIC/mTLS relays, credential-isolated execution).
- **Local-First Desktop & Web**: Electron main/preload/renderer architecture, SQLite (`better-sqlite3` / `node:sqlite`), OS keychain credential sealing (`safeStorage`), React 19, Next.js 15, and S3-compatible object storage tiering.

---

## Contribution Graph

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Everless321/Everless321/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Everless321/Everless321/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Graph" src="https://raw.githubusercontent.com/Everless321/Everless321/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>
