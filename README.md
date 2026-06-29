# Playwright Skills for Claude Code

A collection of [Agent Skills](https://agentskills.io) that turn Claude Code into a Playwright E2E specialist — scaffolding frameworks, writing and refactoring tests, planning coverage, and debugging failures (locally and in CI).

> ### 🎓 Master this workflow end-to-end
>
> These skills come straight out of my course **[Claude Code for Playwright](https://bondaracademy.com/courses/claude-code-for-playwright)** at **Bondar Academy**. The course teaches you how to build, scale, and debug Playwright E2E suites with Claude Code.
>
> 👉 **[Enroll at bondaracademy.com →](https://bondaracademy.com/courses/claude-code-for-playwright)**

> **Compatibility:** These skills are **designed for [Claude Code](https://claude.com/claude-code)**. They rely on Claude Code features such as the `AskUserQuestion` tool, plan mode, and `.claude/rules/` project rules. They can be installed into other agents via the `skills` CLI, but will not behave as intended there.

## Install

Using the [`skills` CLI](https://skills.sh) ([vercel-labs/skills](https://github.com/vercel-labs/skills)):

```bash
# Install all skills into the current project (.claude/skills/)
npx skills add bondar-artem/playwright-scripting-skills --all

# Install into your global skills (~/.claude/skills/) so they're available everywhere
npx skills add bondar-artem/playwright-scripting-skills --all --global

# Install only specific skills
npx skills add bondar-artem/playwright-scripting-skills --skill pw-init --skill pw-new-test

# See what's in the repo without installing
npx skills add bondar-artem/playwright-scripting-skills --list
```

Once installed, Claude Code activates a skill automatically when your request matches its description, or you can invoke one explicitly (e.g. `/pw-new-test`).

## Skills

### Setup

| Skill | What it does |
| --- | --- |
| `pw-init` | Initialize a Playwright E2E framework in a brand-new project — config, directory structure, multi-environment env files, auth setup, fixtures, sample smoke tests, npm scripts, and tooling. |
| `init-playwright-architecture` | Add the Playwright **architecture** rule to a project's `.claude/rules/` — Page Object conventions, custom fixtures, auth with `storageState`, directory structure, and anti-patterns. |
| `init-playwright-scripting` | Add the Playwright **scripting** rule to a project's `.claude/rules/` — locators, assertions, waiting, test structure, naming, and code style. |

### Authoring

| Skill | What it does |
| --- | --- |
| `pw-coverage-planner` | Plan E2E coverage for a parent scenario — researches existing tests and source, brainstorms positive/edge/negative cases, and saves an approved plan for later generation. |
| `pw-new-test` | Write a new test from user-provided steps when application source code **is** accessible. Reviews existing tests, inspects source, writes, then runs and debugs. |
| `pw-new-test-cli` | Write a new test from user-provided steps when source code is **not** accessible — inspects a live URL via Playwright CLI snapshots and `generate-locator`. |

### Refactoring & review

| Skill | What it does |
| --- | --- |
| `pw-refactor-into-pom` | Refactor existing tests into a Page Object Model with a `PageManager` and a single `pom` fixture, enforcing project POM conventions. |
| `pw-test-audit` | Audit a recently written test as a fresh pair of eyes — reviews uncommitted changes against the project's scripting, architecture, and POM rules. |

### Debugging

| Skill | What it does |
| --- | --- |
| `pw-debug-test` | Debug a failed test by re-running with tracing on and analyzing the trace via `npx playwright trace`. |
| `pw-debug-live` | Debug interactively — pause a test at a chosen line and drive the live page (`snapshot`, `eval`, `generate-locator`, `console`, `requests`) to catch race conditions and timing bugs. |
| `pw-debug-actions` | Debug a test that failed in **GitHub Actions** — locate the failed run via `gh`, download the trace artifact, find the root cause, and fix the spec. |

## Requirements

- [Claude Code](https://claude.com/claude-code)
- [Node.js](https://nodejs.org) and a project using [Playwright](https://playwright.dev) (the `pw-init` skill can set this up for you)
- `gh` CLI for `pw-debug-actions`

## License

[MIT](./LICENSE) © Artem Bondar / [bondaracademy](https://www.bondaracademy.com)
