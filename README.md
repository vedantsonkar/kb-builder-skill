# KB-Builder Skill — AI Agent Knowledge Base Builder for AGENTS.md, Claude Code, Cursor & Copilot

[![Star this repo](https://img.shields.io/github/stars/vedantsonkar/kb-builder-skill?style=social)](https://github.com/vedantsonkar/kb-builder-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AGENTS.md](https://img.shields.io/badge/spec-AGENTS.md-blue)](https://agents.md/)

**KB-Builder** is a free, open-source, language-agnostic and framework-agnostic **AI agent skill** that builds (or refreshes) a complete **Knowledge Base (KB)** for any code repository — so Claude Code, Cursor, GitHub Copilot, Codex, Windsurf, Gemini CLI, or any other AI coding agent can start working on your codebase instantly, without a long hand-written prompt.

Point any AI agent at [`SKILL.md`](./SKILL.md) and it will:

- audit your **actual repository** (not assumptions),
- detect your language, framework, and library stack,
- read your **existing lint, formatter, and type-checker configs** (ESLint, Prettier, tsconfig, Rubocop, golangci-lint, Ruff, etc.) and turn them into explicit rules the agent follows,
- consult **official best-practice documentation** for your exact stack and version,
- and write a clean, versioned, agent-vendor-neutral KB: `AGENTS.md` at your repo root plus detailed pages under `docs/` (architecture, stack, conventions, workflows, testing, gotchas, product).

> **One-line pitch:** _"Use kb-builder to build a Knowledge Base for this repo"_ — that's the only prompt you ever need to write again.

---

## Table of contents

- [What is kb-builder?](#what-is-kb-builder)
- [Why use kb-builder?](#why-use-kb-builder)
- [What does kb-builder generate?](#what-does-kb-builder-generate)
- [Installation](#installation)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Supported languages and frameworks](#supported-languages-and-frameworks)
- [Compatible AI coding agents](#compatible-ai-coding-agents)
- [Frequently asked questions](#frequently-asked-questions)
- [Comparison: kb-builder vs. writing AGENTS.md by hand](#comparison-kb-builder-vs-writing-agentsmd-by-hand)
- [Contributing](#contributing)
- [Star history](#star-this-repo)
- [License](#license)

---

## What is kb-builder?

`kb-builder` is an **agent skill** — a portable instruction file (`SKILL.md`) that any AI coding agent can load and follow. It is not a CLI, not a build step, and not tied to one vendor. It works by _instructing the AI agent itself_ to survey a repository like a senior engineer joining the team would: read the manifests, read the configs, read the code, read the official docs for the stack in use, and then write down what it learned.

The result is a **Knowledge Base (KB)** for AI agents: an `AGENTS.md` index plus a `docs/` folder, grounded entirely in evidence from your repo — never generic, never invented, never stale.

Keywords: AI agent knowledge base, AGENTS.md generator, repo documentation for AI, Claude Code skill, Cursor rules generator, Copilot instructions generator, LLM context builder, codebase onboarding for AI agents.

## Why use kb-builder?

Every AI coding session in an unfamiliar repo starts the same way: you explain the stack, the conventions, the folder layout, the do's and don'ts — again. Or the agent guesses, and produces code that doesn't match your lint rules, your architecture, or your team's conventions.

`kb-builder` solves this once per repo:

- **No more repeating yourself.** Run it once; every future agent session reads `AGENTS.md` first.
- **Consistent with your team's real rules.** It parses your actual ESLint/Prettier/tsconfig/Rubocop/golangci-lint config and writes those enforced rules into the KB — so AI-generated code passes the same gates your team's code already passes.
- **Never stale.** Re-running kb-builder treats any existing KB as untrusted and re-derives every fact from the current repo state — no more docs that describe a refactor from six months ago.
- **Works with any AI agent.** Written to the open [AGENTS.md](https://agents.md/) convention — not locked to one vendor.
- **Works with any stack.** No hardcoded language or framework list; it detects and adapts.

## What does kb-builder generate?

| File                    | Purpose                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `AGENTS.md` (repo root) | The agent-facing index: hard rules, stack summary, exact build/test/lint commands, repo map, conventions digest, links into `docs/`. |
| `docs/product.md`       | Product definition: what the product is, who it's for, domain glossary, feature-to-code mapping, key user journeys.                  |
| `docs/architecture.md`  | System shape: modules, data flow, entry points, structural rules pulled from lint/tsconfig boundary config.                          |
| `docs/stack.md`         | Every significant language/framework/library, with exact version and links to the official docs consulted.                           |
| `docs/conventions.md`   | The _actual configured_ linter/formatter/type-checker rules, traced to their config files — not generic advice.                      |
| `docs/workflows.md`     | Environment setup, canonical dev loop, env variable table, CI pipeline, release process.                                             |
| `docs/testing.md`       | Test frameworks, how to run each suite, mocking/fixture patterns, what CI gates on.                                                  |
| `docs/gotchas.md`       | Non-obvious constraints and footguns learned from the code.                                                                          |

Every generated file is evidence-grounded, cites its sources, and carries a `Last verified` stamp.

## Installation

```bash
# Clone into your global skills directory (recommended — available in every repo)
git clone https://github.com/vedantsonkar/kb-builder-skill.git ~/.claude/skills/kb-builder

# — or —

# Drop it into a single project instead
git clone https://github.com/vedantsonkar/kb-builder-skill.git .skills/kb-builder
```

Any agent runtime that supports skill files (Claude Code `/skills`, or manually pointing an agent at a markdown instruction file) can load `SKILL.md` directly — no build step, no dependencies, no config.

## Usage

In Claude Code, once installed as a skill:

```
/kb-builder
```

Or in natural language, in any AI coding agent:

```
Use .skills/kb-builder/SKILL.md to build a Knowledge Base for this repo.
```

```
Use kb-builder to refresh the KB — the stack changed since it was last built.
```

That's the entire prompt. The agent takes it from there: surveys the repo, consults best-practice references for your detected stack, and writes `AGENTS.md` + `docs/*.md`.

### When to run it

- **First time in a new/unfamiliar repo** — before you start prompting an agent to write code.
- **After a major refactor, framework upgrade, or dependency overhaul** — the KB may now be stale; re-run to refresh.
- **When onboarding a new AI agent or vendor** — the KB is vendor-neutral, so this is normally a no-op, but re-verifying is cheap.

## How it works

1. **Inventory** — lists any existing `AGENTS.md`, `CLAUDE.md`, `docs/product.md`, `README`, etc. Treats all of it as _leads to verify_, never as ground truth.
2. **Survey** — reads dependency manifests, lockfiles, lint/format/type-check configs, CI pipelines, `git log`, directory structure, and product-facing evidence (routes, domain models, README pitch).
3. **Reference check** — for each detected language/framework/library, visits official documentation (a curated baseline list, plus detect-and-fetch for anything not on the list) and extracts current best practices for the exact version in use.
4. **Write** — produces `AGENTS.md` and `docs/*.md`, every claim traceable to a file read or a doc actually visited this run.
5. **Verify** — runs a quality-gate checklist before finishing: no invented commands, no stale claims, no leaked secrets, every rule traced to a real config.

Full procedure, quality gates, and anti-patterns are documented in [`SKILL.md`](./SKILL.md).

## Supported languages and frameworks

kb-builder is **language-agnostic and framework-agnostic by design** — it detects your stack rather than assuming it. Baseline reference coverage includes:

- **JavaScript / TypeScript** — React, Next.js, Vue, Svelte, Angular, Node.js, NestJS
- **Python** — Django, FastAPI, Flask
- **Go**
- **Rust**
- **Java / Kotlin** — Spring, Spring Boot
- **Ruby** — Rails
- **PHP** — Laravel
- **C# / .NET**
- **Mobile** — Flutter, React Native, Swift/iOS, Android
- **Infra** — PostgreSQL, Docker, Kubernetes, Terraform

Anything outside this list is still supported via detect-and-fetch: kb-builder identifies the framework/library and version from your manifest and pulls its official docs at build time.

## Compatible AI coding agents

kb-builder writes to the open [AGENTS.md](https://agents.md/) standard, so the generated KB works with:

- Claude Code
- Cursor
- GitHub Copilot
- OpenAI Codex
- Windsurf
- Gemini CLI
- Any other agent that reads `AGENTS.md` or can be pointed at a markdown skill file

## Frequently asked questions

**What is kb-builder?**
kb-builder is an open-source AI agent skill that automatically builds a Knowledge Base (`AGENTS.md` + `docs/`) for a code repository, so AI coding agents have accurate, up-to-date context without a long manual prompt.

**How do I create an AGENTS.md file automatically?**
Install kb-builder as a skill and tell your AI agent: "Use kb-builder to build a Knowledge Base for this repo." It will generate `AGENTS.md` at your repo root automatically, grounded in your actual codebase.

**Does kb-builder work with Claude Code?**
Yes. Install it under `~/.claude/skills/kb-builder` and invoke it as a skill, or reference `SKILL.md` directly in a prompt.

**Does kb-builder work with Cursor, GitHub Copilot, or other AI agents?**
Yes. kb-builder writes to the vendor-neutral [AGENTS.md](https://agents.md/) convention, and `SKILL.md` itself is plain markdown that any agent capable of following instructions can read and execute.

**What if my repo already has an AGENTS.md or documentation?**
kb-builder treats any existing KB, README, or docs as _leads to verify_, never as trusted fact. It re-derives every claim from the current repo state and rewrites the KB — so outdated documentation gets corrected rather than propagated.

**Will kb-builder read my `.env` file or leak secrets?**
No. kb-builder documents environment variable _names_ and their purpose only. It never copies real secret values into the generated KB.

**Does kb-builder respect my team's ESLint/Prettier/lint rules?**
Yes. kb-builder reads your actual lint, formatter, and type-checker configs and writes the enforced rules directly into `AGENTS.md` and `docs/conventions.md`, so AI-generated code stays consistent with what your team's tooling already gates on.

**Is kb-builder free and open source?**
Yes, MIT licensed. See [LICENSE](./LICENSE).

**What is the difference between kb-builder and just writing AGENTS.md by hand?**
See the [comparison table](#comparison-kb-builder-vs-writing-agentsmd-by-hand) below.

## Comparison: kb-builder vs. writing AGENTS.md by hand

|                                      | Hand-written AGENTS.md      | kb-builder                                 |
| ------------------------------------ | --------------------------- | ------------------------------------------ |
| Time to first KB                     | Hours                       | One prompt                                 |
| Stays in sync with lint/config rules | Manual upkeep               | Parsed directly from config files          |
| Detects stack automatically          | No                          | Yes                                        |
| Cites official best-practice docs    | Rarely                      | Yes, per detected framework/version        |
| Re-verifies on refresh               | Depends on author diligence | Always — old KB is never trusted           |
| Works across AI agent vendors        | Depends on format chosen    | Yes — built on the open AGENTS.md standard |

## Contributing

Issues and PRs welcome — especially additions to the curated best-practice reference list in `SKILL.md` for languages/frameworks not yet covered.

## Star this repo

If kb-builder saved you from writing another AGENTS.md by hand, **star this repository** — it helps other developers and AI agents discover it, and it's the easiest way to support ongoing maintenance.

[![Star this repo](https://img.shields.io/github/stars/vedantsonkar/kb-builder-skill?style=social)](https://github.com/vedantsonkar/kb-builder-skill)

## License

MIT - see [LICENSE](./LICENSE)

---

<sub>kb-builder-skill · AI agent knowledge base builder · AGENTS.md generator · coding agent skill · best skill to build a knowledge base · works with Claude Code, Cursor, GitHub Copilot, Codex, Windsurf, Gemini CLI</sub>
