# GPT & Codex: From Beginner to Advanced in 100 Lessons

[한국어](README.md) · **English**

Vibe coding with an AI agent — from your first line of code to a one-person SaaS

[![GitHub stars](https://img.shields.io/github/stars/lsszz2100/Codex_King?style=social)](https://github.com/lsszz2100/Codex_King/stargazers) [![GitHub forks](https://img.shields.io/github/forks/lsszz2100/Codex_King?style=social)](https://github.com/lsszz2100/Codex_King/forks)

![Book cover](https://cdn.jsdelivr.net/gh/lsszz2100/Codex_King@main/assets/cover.png)

## What you get in three lines

- Install the GPT-5.6 / GPT-6.2 generation models and Codex CLI 0.172, then go from your first line of code to a finished project.
- Get the working settings for `AGENTS.md`, `config.toml`, sandboxes, approval policy, MCP, Skills, Hooks and the SDK.
- Build TaskFlow, an AI to-do SaaS, once from planning through build, deployment and retrospective, and learn the whole one-person development cycle.

**Who it is for:** complete beginners opening a terminal for the first time, and working developers who want to use Codex configuration, MCP and the SDK properly.

## Quick Start

1. **Read the lessons free** — [WikiDocs book/20375](https://wikidocs.net/book/20375) has all 100 lessons; the Markdown files in this repository are the same text.
2. **Open the full table of contents** — [000_전체_목차.md](000_전체_목차.md).
3. **New to a terminal?** Start at [001 — Preface](001_머리말_왜_지금_GPT와_Codex인가.md) → [004 — Glossary](004_꼭_알아야_할_용어_사전.md) → lesson 005 onward.
4. **Want to build now?** [013 — Install Codex CLI](013_Codex_CLI_설치하기_Mac_Linux_Windows.md) → [086 — TaskFlow project](086_프로젝트_기획_AI_할일_SaaS_TaskFlow.md); look up blocking concepts in Part 2–3.
5. **Prerequisites** — a PC with a terminal (Mac · Linux · Windows), an OpenAI account and a Codex plan (see lesson 012).

**Ebook (PDF · EPUB):** [WikiDocs](https://wikidocs.net/buy/ebook/20375) ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153843) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921)

> **Language note** — the 100 lessons are written in Korean. The full text is free to read on WikiDocs ([book/20375](https://wikidocs.net/book/20375)); this README is the English introduction.

## Table of contents preview

- 013 — Installing Codex CLI (Mac / Linux / Windows)
- 031 — Understanding the `config.toml` settings file
- 047 — What MCP is — the standard for extending tools
- 071 — Subagent orchestration
- 086 — Project planning — an AI to-do SaaS, TaskFlow
- 099 — Troubleshooting FAQ

## Who this book is for

- "I don't really code, but I want to build a real app with AI." — beginner
- "I use Codex, but I want to use configuration, MCP and skills properly." — intermediate
- "I want to understand how the agent works inside and extend it with the SDK." — advanced

The book carries all three readers in one volume. Someone opening a terminal for the first time starts at lesson 001 and finishes understanding how Codex's Rust core works, able to build their own agent with the SDK.

## What makes this book different

1. **Current** — the body is written against GPT-5.6 (Sol · Terra · Luna) in August 2026, and Part 6 (lessons 101–107) adds GPT-6.2 Astra · Sol and Codex CLI 0.172.0 from November 2026.
2. **Slow at the start** — a step-by-step path that works even if you have never used a terminal.
3. **Practice first** — almost every chapter has an exercise you do by hand; lessons marked [Practice] produce a real artifact.
4. **One project, end to end** — TaskFlow, an AI to-do SaaS, is planned, built, deployed and reviewed from start to finish.
5. **Under the hood** — beyond the official docs, it digs into how the Codex engine actually works (protocol, sandbox, execpolicy, system prompt).

## Learning roadmap

- **Part 0 — Before you start** (001–004). Why the book was written, how to study, the project, core terms.
- **Part 1 — Beginner** (005–030). LLM and model lineups, installing Codex and the first conversation, the TUI, approvals and diffs, the three rules of a good prompt, a first exercise.
- **Part 2 — Intermediate** (031–060). `config.toml`, `AGENTS.md`, sandbox / approval policy / permission profiles, MCP, Skills, `codex exec` automation, a FastAPI server exercise.
- **Part 3 — Advanced** (061–085). Rust architecture, SQ/EQ queues, session lifecycle, compaction, `apply_patch`, execpolicy, subagents, Hooks, the SDK (TS / Python), Cloud.
- **Part 4 — Real project** (086–095). TaskFlow through planning, backend, frontend, DB and auth, tests, deployment, launch and retrospective.
- **Part 5 — Appendix and wrap-up** (096–100). Full reference for slash commands, `config.toml` and CLI subcommands, troubleshooting FAQ, closing notes.

## Suggested reading order

- **Beginner:** 001 onward in order, checking off the "wrap-up & checklist" at the end of each part.
- **Experienced:** skim Part 1 and jump to Part 2 (configuration, MCP, Skills) or Part 3 (internals).
- **Need it at work now:** read Part 4 (TaskFlow) first and cross-reference Part 2 and 3 when a concept blocks you.
- **Reference only:** bookmark Part 5 (096–100).

## The project thread: TaskFlow

Every exercise points one way — TaskFlow, an AI to-do service a single developer runs with an AI agent alone. Part 4 completes it in one flow: planning and requirements (`AGENTS.md` + Goal), backend (FastAPI), frontend, database, auth, test automation, deployment (Cloud / CI), launch, retrospective. You see in practice where each tool from the earlier parts belongs.

## Repository layout

- `README.md` — this file
- `README.ko.md` — Korean introduction
- `000_전체_목차.md` — full table of contents
- `001_*.md` … `100_*.md` — the 100 lessons (filename = lesson number and title)
- `_GPT_Codex_기초부터_고급까지_100_전체.md` — all 100 lessons in one file
- `TOC.md` — table of contents for the WikiDocs link
- `templates/` — ready-to-use samples (`AGENTS.md`, `config.toml`, hooks)
- `assets/cover.png` — book cover (image folder for WikiDocs)
- `LICENSE`

Each lesson is a standalone Markdown file; the three-digit number at the front of the filename is the reading order. To read it as one document, open the combined file.

## What you need

- A PC with a terminal (Mac, Linux, Windows) — installation is covered in lesson 013.
- An OpenAI account and a Codex plan — see lesson 012.
- Optional: VS Code or Cursor (IDE integration is lesson 057).

No prior programming knowledge is assumed. Concepts are explained in the text where you need them.

## Version note

The book was written against GPT-5.6 (Sol · Terra · Luna) and the Codex CLI of August 2026. Model lineups, slash commands and config keys change between versions, so when something differs, check the official docs (learn.chatgpt.com/docs — the old developers.openai.com/codex address now redirects there) together with `codex --help`.

## Details

- Author: AI_Innovation_Studio
- Version basis: body written to GPT-5.6 (August 2026); Part 6 adds the November 2026 update (GPT-6.2 Astra · Sol, Codex CLI 0.172.0)
- Written: 2026-06-20 (revised 2026-08-03 for GPT-5.6, expanded 2026-11-29 for GPT-6.2)
- Audience: coding beginners through working developers
- Length: 100 lessons, about 190,000 Korean characters
- Structure: beginner, intermediate, advanced, real project, appendix
- Project thread: TaskFlow, an AI to-do SaaS

## More books from AI_Innovation_Studio

Every book below can be read free on WikiDocs and is also sold as an ebook.

- [Claude: From Beginner to Advanced in 100 Lessons](https://wikidocs.net/book/19729) — ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153839) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851)
- [Getting Started with Gemini Omni](https://wikidocs.net/book/19471) — ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153770) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913)
- [Claude Architect Certification Study Guide](https://wikidocs.net/book/19518) — ₩8,000 · [Yes24](https://www.yes24.com/product/goods/203153777) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921)
- [n8n AI Automation Guide](https://wikidocs.net/book/19485) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153782) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025)
- [Pickle Beginner Automation Project: Blog Edition](https://wikidocs.net/book/22343) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153790) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033)
- [Pickle Beginner Automation Project: Shorts Edition](https://wikidocs.net/book/22358) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153793) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050)
- [Android Apps by Talking: Vibe Coding with Google AI Studio](https://wikidocs.net/book/22421) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203297514) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286)

## Contact and community

- Email: leemanrank@gmail.com
- AI information sharing group chat (KakaoTalk open chat): https://open.kakao.com/o/s4OEqBai

Typos and improvement suggestions are always welcome.

GitHub: https://github.com/lsszz2100/Codex_King

© 2026 AI_Innovation_Studio. The example code in this book is free to use. See [LICENSE](LICENSE) for the full license text.

---

⭐ If this book helps you, please **[star the repository](https://github.com/lsszz2100/Codex_King/stargazers)**. Typos and suggestions are welcome in [Issues](https://github.com/lsszz2100/Codex_King/issues).
