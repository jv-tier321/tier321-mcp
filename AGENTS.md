# AGENTS.md

Guidance for coding agents and automated reviewers working in this repository. Human contributors should read [CONTRIBUTING.md](CONTRIBUTING.md) first; this file points to it rather than repeating it.

## This repository is public

Everything here, including issues, PR bodies, review comments, commit messages and release notes, is public. Follow the [public POC boundary](docs/PUBLIC_POC.md):

- Use fictional or explicitly approved public data and placeholder deployment values.
- Never add credentials, account or tenant identifiers, deployment-version identifiers, internal hostnames, production configuration, operator deployment records, customer or employee information, internal plans or raw logs and screenshots.
- Do not describe exploit steps or downplay a finding in public text. Report vulnerabilities through [SECURITY.md](SECURITY.md).
- Do not reference private repositories or systems. This reference server is separate from any production deployment.

## What the server is

An anonymous, read-only MCP server on Cloudflare Workers with eight tools over fixed bundled catalogs. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the request path and limits. Keep these properties unless a reviewed threat model says otherwise:

- Exact browser Origin allowlist, route and method checks; native clients without an Origin header stay supported.
- Per-IP rate limiting, a 16 KiB streamed body limit, a five-second read deadline and a single JSON-RPC message per request.
- Zod-bounded tool arguments, fixed lookups and static reads. No dynamic paths, external fetches, write operations or private records.

## Checks before a PR

Use the Node version in `.node-version`. Install with `npm ci --ignore-scripts`, then run:

```sh
npm run check             # typecheck, tests, data shape, dry-run build
npm run build:staging     # staging dry-run build
npm run package:release   # checksummed bundle; inspect it
node --test scripts/*.test.mjs
npm run audit             # all severities, not only high
npm run verify:release
```

Run `npm run types` after changing Worker configuration. Do not use `--force` or `--legacy-peer-deps` to hide dependency conflicts.

## Repository conventions

- **Dependency overrides**: every entry in `package.json` `overrides` is recorded in the "Dependency overrides" register in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) with the advisory (public GHSA IDs are fine), the reason and the condition for removing it. Add or update the register in the same PR.
- **Changelog**: user-visible changes, dependency updates and override changes get an entry under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md).
- **PR template**: fill in every section and tick only the checklist items you actually ran.
- **Branches and commits**: focused `fix/`, `feat/`, `chore/` or `docs/` branches and conventional commit subjects. History on `main` uses squash merges.
- **Releases**: follow the release steps in CONTRIBUTING.md. Never move a published tag.
- **Tools**: a new or changed tool follows the tool steps in CONTRIBUTING.md, wired in `src/server.ts`, with input-boundary tests, and with the tools table in README.md and docs/ARCHITECTURE.md updated.

## Review and merge

- A PR merges only when every required check passes on the current head, a code review has completed on that head, every finding is addressed and every conversation is resolved. A skipped or rate-limited review status is not a review.
- CodeRabbit is the review bot; read its actual review on the PR, not only its status. As currently configured (an external setting that can change), it does not review Dependabot PRs and skips `package-lock.json`. Verify a Dependabot bump locally and re-open it as a maintainer PR with its changelog entry, then close the bot PR. CodeRabbit reviews the `package.json`, override register and changelog changes; the maintainer reviews the resolved lockfile versions and advisories directly. Together those are the code review for a dependency PR.
- When two advisories land together, fix them in one consolidated PR; separate bot PRs cannot each go green.
- Agents never approve or merge on their own judgment. The maintainer decides.
