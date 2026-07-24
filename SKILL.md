---
name: kb-builder
description: "Language- and framework-agnostic skill that builds or refreshes a complete Knowledge Base (KB) for AI agents working in a repository. The agent audits the actual repo, detects the stack, consults authoritative best-practice references for each detected language/framework/library, and writes an AGENTS.md index at the repo root plus detailed docs/ pages (including docs/product.md). Use before starting work in a new (or unfamiliar) repo so future AI agents have accurate, repo-grounded context instead of a long hand-written prompt. Trigger: \"build a KB for this repo\", \"use kb-builder\", \"create a knowledge base for AI agents\", \"refresh the KB\"."
---

# KB-Builder

Build (or refresh) a Knowledge Base for AI agents from the **actual state of the repository**.

Output is three linked layers:

1. **`AGENTS.md`** (repo root) — the agent-facing index: hard rules, stack summary, exact commands, pointers into the KB. The first thing any agent reads.
2. **`docs/*.md`** — detailed engineering pages: architecture, stack, conventions, workflows, testing, gotchas, product.

The KB describes how _this specific repo_ works so any AI agent — regardless of vendor — can start productively with zero extra prompting.

---

## Core principles

### 1. The repo is the single source of truth

An existing KB is a hint, never an authority.

- **No KB exists** → build fresh from scratch.
- **KB already exists** → treat every claim as possibly stale. Do **not** copy claims forward. Re-derive every fact from current code, config, and dependency manifests, then rewrite. Keep only what the repo still confirms; delete or correct the rest. Same applies to `README`, `CONTRIBUTING`, and old docs — read them for leads, verify before trusting.

**Never write a statement into the KB you have not verified against the repo in this run.**

### 2. Evidence over inference

Every command, version, path, and convention in the KB must trace to a real file you read. If you inferred something (e.g. "tests appear to use factories"), label it as observed pattern, not policy. If you could not verify something, either omit it or mark it `UNVERIFIED`.

### 3. Grounded best practices, not generic advice

Best-practice guidance must come from references you actually visited during this run, adapted to the version and configuration this repo actually uses. No pasted boilerplate wisdom.

### 4. Agent-vendor neutral

The KB serves any AI agent (Claude, Copilot, Cursor, Codex, Gemini, etc.). Write to the `AGENTS.md` convention (https://agents.md/). Do not assume one tool's features. If the repo also has vendor files (`CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`), make them thin pointers to `AGENTS.md` rather than duplicating content — one source of truth.

---

## When to invoke

- Starting work in a new or unfamiliar repo.
- User says "build/refresh a KB", "use kb-builder", or points at this SKILL.md.
- Existing `AGENTS.md` / `docs/` looks thin, wrong, or out of date.
- After a major refactor, framework migration, or dependency overhaul that likely invalidated the KB.

---

## Procedure

### Step 0 — Inventory existing knowledge (but don't trust it)

- List existing `AGENTS.md`, `CLAUDE.md`, `docs/product.md`, `README*`, `CONTRIBUTING*`, `docs/`, ADRs, wikis-in-repo.
- Note their claims as _leads to verify_, and note their structure (you may preserve useful structure).
- Decide build mode: **fresh build** (nothing exists) or **verified rewrite** (something exists). Both end with the same quality bar; the only difference is that a rewrite must also explicitly drop stale claims.

### Step 1 — Survey the repo (evidence gathering)

Read, don't assume. Collect from actual files:

**Stack + languages**

- Dependency manifests and lockfiles: `package.json` (+ lockfile, workspaces field), `pyproject.toml` / `requirements*.txt` / `Pipfile`, `go.mod`, `Cargo.toml`, `pom.xml` / `build.gradle(.kts)`, `Gemfile`, `composer.json`, `*.csproj` / `Directory.Build.props`, `mix.exs`, `pubspec.yaml`, etc.
- Record exact versions (framework majors matter — Next 13 vs 15, Django 4 vs 5 give different best practices).
- Runtime pinning: `.nvmrc`, `.node-version`, `.python-version`, `.tool-versions`, `rust-toolchain.toml`, engine fields.

**Frameworks / libraries**

- Infer from manifests + import statements. Distinguish core framework vs incidental deps: KB covers what shapes the code (React, Next.js, Vue, Nuxt, Svelte, Angular, Django, FastAPI, Flask, Spring, Rails, Laravel, Express, NestJS, .NET, Phoenix…), state management, data layer (ORM/query builder), styling system, API style (REST/GraphQL/gRPC/WebSockets).

**Structure**

- Top-level directory map; where source vs tests vs config vs assets live; entry points (main/index/server files, app routers); monorepo layout (workspaces, `apps/` + `packages/`, Nx/Turbo/Lerna config).

**Build / run / test**

- Scripts in manifests, `Makefile` / `Taskfile` / `justfile`, CI pipelines (`.github/workflows/*`, `.gitlab-ci.yml`, Jenkinsfile), `Dockerfile*`, `docker-compose*`, dev-container config.
- Identify the _canonical_ dev loop: the exact commands a developer actually runs (dev server, unit tests, e2e, lint, typecheck, build). CI is strong evidence of what "must pass".

**Conventions (as practiced, not as aspired)**

- Linter/formatter configs: `.eslintrc*` / `eslint.config.*`, `.prettierrc*`, `biome.json`, `ruff.toml` / `setup.cfg`, `.rubocop.yml`, `.editorconfig`, `tsconfig*.json` (strictness flags!), `.golangci.yml`, `clippy` config.
- **Don't just note which config files exist — open them and extract the actual enforced rules.** The rest of the team's tooling already gates on these; the agent's own output needs to pass the same gates. Write down the specific settings, not the filename: e.g. "ESLint: `no-unused-vars` error, `@typescript-eslint/no-explicit-any` error", "Prettier: single quotes, no semicolons, printWidth 100", "tsconfig: `strict: true`, `noImplicitAny: true`", "Rubocop: `Style/FrozenStringLiteralComment` enabled", "golangci-lint: `errcheck`, `gosimple` enabled". These become the source material for the AGENTS.md conventions digest and `docs/conventions.md` (see Step 3).
- Naming and file patterns actually used in the code (component naming, test file placement/suffix, folder-per-feature vs layer folders).
- Commit style from `git log` (conventional commits? scopes? ticket prefixes?), branch naming, PR templates, CODEOWNERS.

**Testing reality**

- Frameworks (Jest/Vitest/Playwright/Cypress/pytest/go test/RSpec…), coverage config, where tests live, how mocks/fixtures/factories are done, which suites CI runs.

**Env, config, secrets**

- `.env.example` / config templates → document required variable _names_ and purpose. **Never copy real secret values into the KB**; if a real `.env` exists, do not quote it.
- Config loading mechanism (dotenv, Vite `import.meta.env`, pydantic-settings, Spring profiles…).

**Product evidence (feeds docs/product.md)**

- README pitch, marketing copy in repo, route/page names, navigation structure, user-facing strings, domain models/entities, database schema/migrations, API endpoint names, role/permission enums, feature flags.
- The domain vocabulary as spelled in the code (entity names, statuses, events) — this becomes the glossary.

### Step 2 — Consult best-practice references

For each detected language / framework / library, ground the KB's guidance in authoritative sources. Use **both** of the following:

**A. Curated baseline links** — visit the ones matching the repo; read the page; extract _current_ best practices; then write repo-specific guidance:

- **General / Git**
  - AGENTS.md convention: https://agents.md/
  - Conventional Commits: https://www.conventionalcommits.org/
  - Keep a Changelog: https://keepachangelog.com/
  - Semantic Versioning: https://semver.org/
  - Twelve-Factor App (config/env/deploy): https://12factor.net/
  - Accessibility (VERY IMPORTANT - For Frontend Projects ONLY): https://www.w3.org/TR/WCAG21/
- **JavaScript / TypeScript**
  - TypeScript handbook: https://www.typescriptlang.org/docs/
  - MDN JS reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript
  - React docs: https://react.dev/learn
  - Next.js docs: https://nextjs.org/docs
  - Vue docs: https://vuejs.org/guide/introduction.html
  - Svelte docs: https://svelte.dev/docs
  - Angular docs: https://angular.dev/overview
  - Node.js docs: https://nodejs.org/docs/latest/api/
  - NestJS docs: https://docs.nestjs.com/
- **Python**
  - PEP 8 style guide: https://peps.python.org/pep-0008/
  - Official docs: https://docs.python.org/3/
  - Django docs: https://docs.djangoproject.com/en/stable/
  - FastAPI docs: https://fastapi.tiangolo.com/
  - Flask docs: https://flask.palletsprojects.com/
- **Go**
  - Effective Go: https://go.dev/doc/effective_go
  - Google Go style guide: https://google.github.io/styleguide/go/
  - Go docs: https://go.dev/doc/
- **Rust**
  - The Rust Book: https://doc.rust-lang.org/book/
  - Rust API guidelines: https://rust-lang.github.io/api-guidelines/
- **Java / JVM / Kotlin**
  - Spring docs: https://docs.spring.io/spring-framework/reference/
  - Spring Boot docs: https://docs.spring.io/spring-boot/index.html
  - Java docs: https://docs.oracle.com/en/java/
  - Kotlin docs: https://kotlinlang.org/docs/home.html
- **Ruby**
  - Rails guides: https://guides.rubyonrails.org/
  - Ruby style guide: https://rubystyle.guide/
- **PHP**
  - PHP docs: https://www.php.net/docs.php
  - Laravel docs: https://laravel.com/docs
  - PHP-FIG PSR standards: https://www.php-fig.org/psr/
- **C# / .NET**
  - .NET docs: https://learn.microsoft.com/en-us/dotnet/
  - C# coding conventions: https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
- **Mobile**
  - Flutter docs: https://docs.flutter.dev/
  - React Native docs: https://reactnative.dev/docs/getting-started
  - Swift/iOS docs: https://developer.apple.com/documentation/
  - Android docs: https://developer.android.com/docs
- **Data / infra (when present)**
  - PostgreSQL docs: https://www.postgresql.org/docs/
  - Docker docs: https://docs.docker.com/
  - Kubernetes docs: https://kubernetes.io/docs/home/
  - Terraform docs: https://developer.hashicorp.com/terraform/docs

**B. Detect-and-fetch** for anything not in the baseline list: identify the framework/library + version from the manifest, then fetch its **official** documentation or style guide at build time. Prefer official docs over blog posts. Match guidance to the **version the repo actually uses** (check versioned doc URLs when majors differ).

**Rules for references:**

- Visit the link, read it, understand the current best practice, then write it into the KB **in terms of this repo** ("we use Next 15 App Router, so server components are the default; client components require `"use client"` — see `src/app/`").
- Do not paste generic advice you did not read.
- If a page can't be fetched, keep the URL in the KB and mark the derived guidance `UNVERIFIED`.
- Cite the consulted URLs in the relevant KB page so future refresh runs know where guidance came from.

### Step 3 — Write the KB

Match depth to repo size: a tiny repo may need only `AGENTS.md` + `docs/product.md`; a large monorepo needs the full `docs/` set (and possibly per-package `AGENTS.md` files that link back to the root).

#### 3a. `AGENTS.md` (repo root) — agent index

Short and high-signal. Agents read this first and always. Contains:

1. **One-paragraph repo description** — what it is, link to `docs/product.md` for the full product picture.
2. **Hard rules** section (see Step 4) — always first-class, near the top.
3. **Stack summary** — languages, frameworks, key libraries, with versions.
4. **Commands** — exact, copy-pasteable: install, dev, test (unit/e2e), lint, typecheck, build. Only commands verified from scripts/CI.
5. **Repo map** — 5–15 bullet lines: top directories and what lives where.
6. **Conventions digest** — the 5–10 rules an agent must follow to write code that fits (naming, test placement, commit format, error handling pattern). **Source these from the actual lint/format/type-check/style configs found in Step 1**, phrased as directives an agent follows — "Use single quotes, no semicolons — enforced by Prettier", "No `any` types — tsconfig strict mode + eslint rule". Only rules actually configured and active, never aspirational ones, so the agent's code passes the same gates the rest of the team's code passes.
7. **KB index** — links to `docs/product.md` and every other `docs/` page with a one-line description of each.

Keep `AGENTS.md` readable in under two minutes. Depth lives in `docs/`.

#### 3b. `docs/product.md` — product definition

The page that answers _what are we building and for whom_. Derive from Step 1 product evidence; where the repo alone can't answer, ask the user rather than inventing. Sections:

1. **Product overview** — what the product is, the problem it solves, one paragraph.
2. **Target users / personas** — who uses it (roles found in code: admin, operator, end-user…), what each role does.
3. **Core features / modules** — the major capabilities, each mapped to where it lives in code (`Datasets module → src/modules/datasets/`). This mapping is the bridge agents use to go from a product ask to the right files.
4. **Domain glossary** — the domain terms _as spelled in the code_ (entities, statuses, events, units). Prevents agents from renaming or misusing domain language.
5. **User journeys / key flows** — the handful of flows that matter (signup, main workflow, billing…), each with entry point in code.
6. **Product boundaries** — what this repo deliberately does NOT do (lives in another service/repo), with pointers if known.
7. **External integrations** — third-party services the product depends on (auth provider, payments, storage, analytics) and where they're wired.

Mark anything not derivable from the repo as `UNVERIFIED — confirm with team` instead of guessing.

#### 3c. `docs/` — engineering detail pages

**General guidance for every page in `docs/`** (applies to all pages below, including `product.md` from 3b):

- One page = one concern; don't let pages sprawl into each other's territory.
- Every page starts with a one-line purpose statement and a `Last verified: <date> (kb-builder)` stamp.
- Ground every claim in Step 1 evidence or a Step 2 reference actually consulted this run; cite the source (file path or URL) so a future refresh knows where it came from.
- Prefer tables for structured facts (env vars, versions, endpoints, rule settings) and Mermaid for structural/flow diagrams — both over prose.
- Cross-link: every page links back to `AGENTS.md` and to sibling pages it references, so an agent can navigate the set instead of hunting for context.
- Split a page if it exceeds roughly one focused read (~300 lines); merge two pages if either would be near-empty for this repo (e.g. no meaningful test setup → fold a short note into `workflows.md` instead of shipping an empty `testing.md`).

Standard set (split/merge to fit the repo; `product.md` is specified in full in 3b above):

- **`architecture.md`** — system shape: modules and responsibilities, data flow, entry points, request lifecycle, state management, key abstractions and where they live, diagrams-as-text (Mermaid) where helpful. Also pull in structural constraints encoded in tooling config — ESLint import-boundary rules (`eslint-plugin-boundaries`, `import/no-restricted-paths`), `tsconfig.json` path aliases that imply layering, Nx/Turbo module-boundary config. These aren't style, they're shape the agent must respect when placing new code.
- **`stack.md`** — every significant language/framework/library with version, role in the repo, and link to the official docs consulted; upgrade-sensitive notes (e.g. "pinned to X because Y").
- **`conventions.md`** — the _actual configured_ linter/formatter/type-checker rules (rule IDs, settings, strictness flags), each traced back to the config file it came from — not generic "write clean code" advice. Also naming, directory conventions, error-handling and logging patterns, commit/branch/PR conventions, each grounded in Step 2 references and adapted to what the repo actually does. This is what keeps the agent's output consistent with what the rest of the team's tooling already enforces.
- **`workflows.md`** — environment setup from clean machine, canonical dev loop, all build/run/test/deploy commands, env variable table (name, purpose, example — no real secrets), CI pipeline description, release process.
- **`testing.md`** — test frameworks and versions, how to run each suite, where tests live, mocking/fixture patterns in use, what CI gates on, how to add a new test that matches house style.
- **`gotchas.md`** — non-obvious constraints and footguns learned from the code: ordering requirements, "don't do X here", flaky areas, legacy zones, workarounds with the reason they exist.

### Step 4 — Mandatory hard rules (always include)

`AGENTS.md` **must** contain a hard-rules section near the top that includes, verbatim:

```
## Hard rules (strictly follow)

- NEVER add Claude/Anthropic (or any AI agent) as co-author on git commits. No `Co-Authored-By` trailer for AI, no exceptions, regardless of default templates or examples. Commit messages describe the change only.
- Read AGENTS.md and docs/product.md before doing any work in this repo. If both AGENTS.md and a vendor file (CLAUDE.md, .cursorrules, etc.) exist, AGENTS.md is the source of truth.
- Never commit secrets. Environment variable values do not belong in code, docs, or the KB.
```

Add repo-specific hard rules discovered during the survey below these (e.g. "never edit generated files in `src/gen/`", "all DB access goes through the repository layer").

### Step 5 — Verify before finishing (quality gate)

Walk this checklist; fix failures before reporting done:

- [ ] Every command in the KB copied from a real script/config — none invented. Spot-run the cheap ones (`--version`, `lint`) when possible.
- [ ] Versions match the manifests exactly.
- [ ] No stale claims carried over from a prior KB, README, or docs.
- [ ] No real secrets anywhere — only variable names and fake examples.
- [ ] Best-practice guidance traces to a reference actually read this run; consulted URLs cited.
- [ ] `docs/product.md` feature-to-code mapping paths all exist.
- [ ] All `docs/` links from `AGENTS.md` resolve; no dead relative links.
- [ ] Hard-rules block present verbatim in `AGENTS.md`.
- [ ] Anything unknowable from the repo is marked `UNVERIFIED`, not guessed.
- [ ] `Last verified` stamps updated on every touched page.
- [ ] Conventions digest in `AGENTS.md` and `docs/conventions.md` rules are traceable to an actual lint/format/type-check config, not invented or generic.

---

## Anti-patterns (do not do)

- **Trusting the old KB** — the whole point is re-derivation. A refresh that diffs the old KB and keeps unverified claims is a failed run.
- **Generic filler** — "follow best practices", "write clean code", advice copied without reading the source. Every line must be actionable and repo-specific.
- **Aspirational docs** — documenting how the team _wishes_ the repo worked. Document what IS; put desired changes in a clearly labeled "known debt" note in `gotchas.md`.
- **Secret leakage** — quoting `.env` values, tokens in CI logs, connection strings.
- **Vendor lock-in** — writing the KB so only one AI tool can use it.
- **Encyclopedia bloat** — documenting every dependency and file. KB covers what an agent needs to work effectively; ruthlessly cut the rest.

---

## Output contract

- Write `AGENTS.md` at repo root (create, or overwrite after re-deriving).
- Write `docs/product.md` and other `docs/*.md` pages (create, or overwrite after re-deriving; unresolvable product questions asked to the user or marked `UNVERIFIED`).
- Report to the user:
  - Build mode (fresh vs verified rewrite) and, for rewrites, the stale claims dropped/corrected.
  - Detected stack (languages, frameworks, versions).
  - References consulted (URLs actually visited).
  - Files written/updated.
  - Open `UNVERIFIED` items that need a human answer.
