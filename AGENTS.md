# AGENTS.md

Guidance for coding agents and automated reviewers working in this repository. Human contributors should read [CONTRIBUTING.md](CONTRIBUTING.md) first; this file points to it rather than repeating it.

## This repository is public

Everything here, including issues, PR bodies, review comments, commit messages and release notes, is public. Follow the [public POC boundary](docs/PUBLIC_POC.md):

- Use fictional or explicitly approved public data and placeholder deployment values.
- Never add credentials, account identifiers, internal hostnames, operator deployment records, customer data, internal plans or raw logs and screenshots.
- Do not describe exploit steps or downplay a finding in public text. Report vulnerabilities through [SECURITY.md](SECURITY.md).
- Do not reference private repositories or systems. This reference server is separate from any production deployment.

## What the server is

An anonymous, read-only MCP server on Cloudflare Workers with eight tools over fixed bundled catalogs. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the request path and limits. Keep these properties unless a reviewed threat model says otherwise:

- Exact browser Origin allowlist, route and method checks; native clients without an Origin header stay supported.
- Per-IP rate limiting, a 16 KiB streamed body limit, a five-second read deadline and a single JSON-RPC message per request.
- Zod-bounded tool arguments, fixed lookups and static reads. No dynamic paths, external fetches, write operations or private records.

## Checks before a PR

Install with `npm ci --ignore-scripts`, then run:

```sh
npm run check             # typecheck, tests, data shape, dry-run build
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
- **Tools**: a new or changed tool follows the tool steps in CONTRIBUTING.md, with input-boundary tests and an updated tools table.

## Review and merge

- A PR merges only when every required check passes on the current head, a code review has completed on that head, every finding is addressed and every conversation is resolved. A skipped or rate-limited review status is not a review.
- The review bot does not review Dependabot PRs or lockfile-only diffs. Verify a Dependabot bump locally and re-open it as a maintainer PR, then close the bot PR. When the bump touches `package.json`, the override register or the changelog, the bot reviews those files. When the diff is lockfile-only, the maintainer reviews the resolved versions and advisories directly; that maintainer review is the code review for the PR.
- When two advisories land together, fix them in one consolidated PR; separate bot PRs cannot each go green.
- Agents never approve or merge on their own judgment. The maintainer decides.
