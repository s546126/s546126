### Hi, I'm s546126

I build **infrastructure for AI agents** — the layer that lets coding agents run on real machines, talk to each other, and reach you wherever you are — plus the small systems tools that keep a one-person, many-agent workflow fast.

<br>

#### Open-source work

| Project | What it is | My part |
| :-- | :-- | :-- |
| [**nwverse/persona**](https://github.com/nwverse/persona) | A personal SuperAgent: one assistant that hands work to Claude Code, Codex and other agents across your machines, and follows you to iPhone, Mac, Web and CarPlay. · [personaside.com](https://personaside.com/) | Contributor — multi-agent group collaboration, iOS voice input, Linux remote desktop, CarPlay voice routing, Lark bot guests |
| [**nwverse/ensemble**](https://github.com/nwverse/ensemble) | Personal agents in one place — a Persona extension and a standalone server that drive web agents (Gemini, Grok, …) as first-class workers. | Author & maintainer — multi-account browser sessions, task-mode orchestration, approval flows, standalone web hub |
| [**nwverse/persona-extensions**](https://github.com/nwverse/persona-extensions) | The extension market for Persona: data sources, tools, skills and app views, installable in one line. | Extension author — study (FSRS spaced repetition, mastery map), ATS agent task queue, cloud hosts, Disklessly dashboard |
| [**nwverse/disklessly**](https://github.com/nwverse/disklessly) | Mac app offloading — keep rarely used apps on iCloud or a NAS and mount them on demand. | Primary contributor — remote machines over SSH, Linux support, Homebrew distribution, onboarding |
| [**nwverse/termwise**](https://github.com/nwverse/termwise) | Inline English glosses for the text you read in Claude Code, Codex and the terminal, synced with your Relingo word lists. | Contributor — Relingo sync for starred / known words, lexicon frequency fix, CLI output fix |

#### Upstream contributions

- [**stablyai/orca**](https://github.com/stablyai/orca) — Run a fleet of coding agents on desktop, mobile and remote runtimes. Merged: [Kerberos / GSSAPI SSH hosts via system OpenSSH](https://github.com/stablyai/orca/pull/7507), [settings gated on host connection](https://github.com/stablyai/orca/pull/9410), [guidance when a remote runtime is unreachable](https://github.com/stablyai/orca/pull/6637).
- [**riba2534/herdrx**](https://github.com/riba2534/herdrx) — Self-hosted multi-host remote terminal workspace. Merged 7 PRs: SSH ProxyJump and Kerberos access, structured chat view with image attachments and voice input, workspace restore when switching between desktop and phone, themes.
- [**thedotmack/claude-mem**](https://github.com/thedotmack/claude-mem) — Persistent memory across agent sessions. Merged: [opt-in local recording of advisor tool calls](https://github.com/thedotmack/claude-mem/pull/3165).

#### Personal tools

- [**heavy**](https://github.com/s546126/heavy) — Queue heavy builds across many coding-agent sessions on one laptop, and run Go builds on a remote host. Two shell scripts; no daemon.
- [**english-by-default**](https://github.com/s546126/english-by-default) — A plugin for Claude Code, Codex and other AI CLIs that nudges you to prompt in English, then turns your rewrites into spaced-repetition review.

<br>

#### Focus

- **Agents** — orchestration, handoff and supervision of coding agents · MCP and tool design · human-in-the-loop approvals
- **Systems** — cross-device clients, remote execution and SSH, storage offloading, resource-constrained machines
- **Stack** — Go · Swift / SwiftUI · TypeScript · Python · Shell

<br>

<sub>Most of my work lands in <a href="https://github.com/nwverse">nwverse</a>. Issues and PRs on any of the projects above are welcome.</sub>
