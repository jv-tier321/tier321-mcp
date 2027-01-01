# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `AGENTS.md` with repository guidance for coding agents and automated reviewers, and a `CLAUDE.md` that imports it.

### Security

- Override `ws` to 8.23.4 (GHSA-37g9-w4hg-h9qr, GHSA-8862-65x6-997w, GHSA-25qv-j4h4-x525) and resolve `cross-spawn` 7.1.2 within the SDK's range (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f). Development and test tooling only; the deployed Worker is unchanged.
- Update Vite to 8.4.4 (GHSA-p4f5-76q4-ffq7) and semver to 7.8.6 (GHSA-rfgr-cjwv-66j6) in the development and test tooling.
- Update the MCP SDK's transitive Hono dependency to 4.13.28, resolving GHSA-fchq-xxfc-3c5m together with the later fixes published in GHSA-35wx-x9pq-979x, GHSA-4g8q-x826-x59j, GHSA-c3fr-c59r-vjqg, GHSA-fp85-3h2p-83r3, GHSA-j3r2-rrfw-mq2r, GHSA-mw99-gmf7-9h45, GHSA-w7f3-43qv-6mx9 and GHSA-wc4m-2pcm-27j4.
- Update the pinned CodeQL init and analyze Actions to 4.39.7, which includes the fix for GHSA-r4rr-x8p7-qv2x.

### Changed

- Update the MCP SDK to 1.32.3, CfWorker JSON Schema to 4.2.0, Wrangler to 4.177.0, Workers types to 5.20261223.1, TypeScript to 7.1.2 and tsx to 4.23.16.
- Limit the `undici` override to the Cloudflare test pool's Miniflare, so Wrangler's own Miniflare keeps the Undici 8 release it declares, and make the `ws` override global. The test pool still pins older Undici, `ws` and Zod releases.
- Update the pinned `actions/setup-node` Action to 7.2.0 (full commit SHA pin).
- Check the exact email and form URL in the `get_contact_methods` test instead of an unanchored pattern.
- Extend the copyright years in `NOTICE` to 2026-2027.

## [0.2.4] - 2026-11-16

### Security

- Update the MCP SDK's transitive Hono dependency to 4.13.18, resolving GHSA-h7mg-cq63-vhpq, GHSA-4h7h-rv7c-7m2v, GHSA-3gg2-335m-rxc6, GHSA-4m76-xfj5-7975 and GHSA-46wx-v44x-9hh2, together with the later fixes published in GHSA-92p4-j3wq-jmqx, GHSA-39q9-qp46-w8xg, GHSA-h25j-2p75-qj33 and GHSA-74fm-fwc7-3fwp. The Worker uses the SDK's Web-standard transport, not its Hono-based Node server entry point; the update keeps the locked tree free of known advisories.

### Changed

- Update the MCP SDK to 1.32.2, CfWorker JSON Schema to 4.1.6, Wrangler to 4.162.0 and Workers types to 5.20261116.1. The three security overrides remain in force because the Cloudflare test pool still pins older Miniflare, Undici and Zod releases.
- Update the pinned CodeQL init and analyze Actions to 4.39.1.

## [0.2.3] - 2026-11-11

### Security

- Resolve all open dependency advisories (`npm audit` reports 0). Scope Undici 7.30.2 to Miniflare and Zod 4.6.7 to the Cloudflare test pool, and refresh the MCP SDK's transitive body-parser (2.4.0), `@hono/node-server` (2.1.6), fast-uri (3.1.9), ip-address (10.7.6) and qs (6.17.1). Each override's scope, advisories and removal condition are recorded in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#dependency-overrides).

## [0.2.2] - 2026-10-22

### Changed

- Update Zod to 4.6.7, Wrangler to 4.151.2 and Workers types to 5.20261019.1 while retaining the supported test pool, patched Node versions and security overrides.
- Update the pinned setup-node, download-artifact and CodeQL Actions. Preserve read-only CI permissions, separate release publication and immutable version tags.

## [0.2.1] - 2026-10-22

### Security

- Require Node 22.23.4 or 24.22.1 and pin CI/release execution to these patched versions. Update Vitest and its mocker packages to 4.1.12, Vite to 8.3.4, and Hono to 4.13.13. These address known dependency advisories; the public Worker does not configure the affected development-server or Hono static-serving features.

- Update the MCP SDK to 1.32.1 and refresh the locked `fast-uri`, `ip-address`, `proxy-addr` and `source-map-js` dependencies to patched versions. Update the Sharp override to 0.35.5 and scope an Undici 7.29.1 override to Miniflare while upstream tooling retains older pins.

### Changed

- Automatically create the immutable version tag and publish the tested reference bundle after a reviewed package-version bump on main. Tag pushes and main dispatch remain recovery paths; publication stays separate from the read-only build and performs no Cloudflare deployment.

- Use an explicit `tier321-mcp-example` default deployment with its own limiter namespace, no custom routes and disabled version preview URLs. Release checks guard the default and staging identities, namespaces and exposure settings; forks must review these assertions when customizing deployment.
- Redact request query strings in Cloudflare observability, update Wrangler and Workers types, and defer Dependabot's Vitest major updates until the Cloudflare test pool supports them.
- Refresh the README banner and repository social-preview artwork with the Original Triad identity while retaining the fictional-data reference-server scope.

## [0.2.0] - 2026-09-14

### Security

- Bound streamed request bodies to 16 KiB and five seconds, cap JSON nesting, and accept one JSON-RPC message per HTTP request.
- Require exact configured browser origins; native clients without Origin remain supported. Add no-store/nosniff headers and sanitize unexpected exception logs.
- Bound product IDs/blog slugs and filter arrays; advertise all eight tools as read-only.
- Refresh runtime and development dependencies and enforce npm advisory checks in CI.
- Pin GitHub Actions to immutable commits, disable persisted checkout credentials, and isolate release publication from dependency installation and build execution.
- Add CodeQL analysis and broaden local secret-file exclusions.

### Changed

- Require Node 22 or 24; use the latest compatible Vitest 4 because the Cloudflare pool does not yet support Vitest 5.
- Derive the MCP server version from package metadata and verify tag/lockfile/changelog consistency.
- Publish a checksummed bundle with placeholder data and no source maps; verify release ancestry on main.
- Replace ambiguous production claims with explicit public-reference scope and a maintained architecture/threat-model document.

### Migration

- Browser clients must be listed in MCP_ALLOWED_ORIGINS as comma-separated exact HTTP(S) origins; wildcard and opaque origins are rejected.
- Send a single message per POST. Requests over 16 KiB, deeply nested JSON, encoded bodies, IDs/slugs over 128 characters, and more than four status filters are rejected.
- GitHub release publication does not deploy or change mcp.tier321.com.

## [0.1.0] - 2026-04-18

### Added

- Initial public release.
- Eight read-only MCP tools: `get_company_info`, `list_products`, `get_product`, `list_blog_posts`, `get_blog_post`, `list_industries`, `list_use_cases`, `get_contact_methods`.
- `WebStandardStreamableHTTPServerTransport` for the MCP transport layer.
- `CfWorkerJsonSchemaValidator` for JSON Schema validation (Workers-compatible — AJV doesn't work under the V8 isolate).
- Per-IP rate limiting via the Workers Rate Limiting binding (`MCP_RATE_LIMITER`), 20 requests per 10 seconds.
- Miniflare-backed test harness (`@cloudflare/vitest-pool-workers`), 22 tests covering tool dispatch, input validation, error envelopes, and sorted output.
- `scripts/verify-parity.ts` shape-check script for bundled data.
- GitHub Actions CI (`ci.yml`), PR build check (`wrangler-dry-run.yml`), tag-triggered release (`release.yml`).
