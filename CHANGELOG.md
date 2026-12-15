# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Changed

- The sibling registry sweep: the README's Siblings section now counts and lists
  the three DEVOPS delivery packs
  ([beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
  [beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile) and
  [beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension)),
  so the series reads twenty-one implementations of
  [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook) in place of
  eighteen, after the DEVOPS delivery series shipped its matching companion packs in
  the playbook set. The same sweep confirmed this repository's eval-runner grader
  front matter already carries the `focus: trace` enum the installed CLI accepts,
  so no grader files changed here.
- Established the changelog convention: every change to this repository ships a dated entry here in the same change; README.md carries the synthesis and link.
- Added the `robustness-reviewer` agent to the backend kit
  (`.claude/agents/backend/robustness-reviewer.md`): review diffs for bounded,
  observable, recoverable failure handling — timeouts, capped backoff,
  `SKIP LOCKED` idempotency, fallback and dead-letter paths, fail-closed config —
  with severity-ranked findings at `file:line` and the smallest fix per finding.
  Adapted from the ei2 `aap-robustness` methodology
  ([Facta-Dev customization](CREDITS.md),
  [https://facta.dev/products/ei2](https://facta.dev/products/ei2), MIT).

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for Node.js + TypeScript.** `nodejs-best-practices` steers new code
  toward the strict tsconfig set, discriminated unions and branded ids, async
  discipline, the one-error-envelope error path, BullMQ outbox for durable work,
  Drizzle with paired schema and migrations, and Pino logging — under the unbreakable
  hexagonal + vertical-slicing architecture contract. `nodejs-review` reviews a file, a
  slice, or a diff, ranks a broken architecture contract above everything, and shows a
  concrete fix for every finding. `nodejs-port` ports Python, Go, Rust, C, or legacy
  JavaScript to idiomatic TypeScript with the same behavior, porting the original tests
  first and writing a `PORTING.md`.
- **A drop-in ESLint config.** `lints/eslint.config.mjs` (ESLint 9 flat config + 
  typescript-eslint 8, strictTypeChecked) turns the architecture contract into
  red-on-save output: `no-restricted-imports` walls the domain off from fastify, zod,
  tsyringe, drizzle-orm, pg, bullmq, ioredis, pino, prom-client, and
  `@opentelemetry/*`, keeps slices from importing each other, and keeps use cases off
  adapters. `no-console`, `no-floating-promises`, `ban-ts-comment` (reason required on
  `@ts-expect-error`; `ts-ignore` and `ts-nocheck` are errors) and
  `@eslint-community/eslint-comments` reason requirements make silencing attempts
  themselves into findings.
- **Proof that every rule fires.** `lints/check/` holds one deliberate violation per
  rule plus a clean file, and `scripts/check-lints.sh` runs eslint over both, bounded
  by a timeout with stderr always surfaced. It fails if a rule goes quiet, if
  something unexpected fires, or if the check copy of the config drifts from
  `lints/eslint.config.mjs`.
- **Every TypeScript example is compiled.** `scripts/check-examples.py` compiles each
  `ts` code block in the skills, the reference digests, the README, and `examples/`
  with `tsc --noEmit`, reporting errors at the markdown line. `scripts/examples.json`
  holds the surrounding code that fragments need, or the reason a block is skipped.
  CI runs it with `--require-toolchain` so the checker can never silently downgrade to
  bracket-sanity-only.
- **A skill and manifest checker.** `scripts/check-skill.py` validates every skill's
  frontmatter, links, eval cases, graders, and both plugin manifests, using only
  Python's standard library. `scripts/package-openai-plugin.py` builds the ChatGPT /
  Codex directory ZIP without the eval cases.
- **A unittest suite with its own gates.** `tests/` runs unit tests on the checkers,
  contract tests that pin the canonical phrases, the manifest parity, the lints
  pairing, and the CI gates, integration tests that mutate copies of the repo to prove
  the checkers fail loudly, and e2e tests that parse the workflow file. CI runs it all
  on every push and pull request.
- Distillation into five reference digests — the Google TypeScript Style Guide,
  Effective TypeScript, Node.js Best Practices, TypeScript Deep Dive, and the facta
  backend-node handbook — one per source, bundled with the writing skill.
- Plugin packaging: a portable `plugin.json` for the ChatGPT / Codex Plugins
  Directory, `.claude-plugin/` manifests that make this repo its own marketplace, and
  `PRIVACY.md`.
[Unreleased]: https://github.com/Facta-Dev/beautiful-nodejs/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-nodejs/compare/v0.1.1...v0.1.2
