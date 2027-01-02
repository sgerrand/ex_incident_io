# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- Setup: `mix setup`
- Run all tests: `mix test`
- Run single test: `mix test path/to/test_file.exs:line_number`
- Run specific test file: `mix test path/to/test_file.exs`
- Format code: `mix format`
- Lint: `mix credo`
- Check for retired packages and security advisories: `mix hex.audit` (fix with `mix deps.update <package>`)
- Lint Markdown: `mado check .` (config in `mado.toml`, needs mado 0.4.0 or later)
- Coverage: `mix coveralls`

## Architecture

This is an Elixir HTTP client library for the incident.io API, published as the `incident_io` hex package.

### Request pipeline

`IncidentIo` (the root module, `lib/incident_io.ex`) owns the HTTP layer. All resource modules `import IncidentIo` to get `get/3`, `post/3`, `put/3`, and `delete/3`. These delegate through `_request/4` → `json_request/5` → `raw_request/5`, which calls `Req.request!()`. The stub name for `Req.Test` is `:incident_io`.

Responses are always returned as `{status_code, decoded_body, %Req.Response{}}` tuples. The body is decoded via `IncidentIo.Json` (a behaviour backed by Jason, swappable via `Application.put_env(:incident_io, :json_module, ...)`).

### Resource modules

Each API resource lives in `lib/incident_io/<resource>_v<n>.ex` (e.g. `IncidentIo.IncidentsV2`). Resources expose a consistent set of functions — typically `list/2`, `show/2`, `create/2`, `update/3`, `delete/2` — all accepting a `%IncidentIo.Client{}` as the first argument. The `Client` struct holds the API key (`auth: %{api_key: "..."}`) and the base endpoint URL (defaults to `https://api.incident.io/`).

### Pagination

`IncidentIo.Pagination.stream/3` wraps any `list/2` function in a lazy `Stream` that follows cursor-based pagination automatically via the `pagination_meta.after` field.

### Testing

Tests use `IncidentIo.TestCase` (`test/support/test_case.ex`), which wires up `Req.Test` stubs and a `Mox`-backed `IncidentIo.Json.Mock`. Each test file stubs `Req.Test.stub(:incident_io, fn conn -> ... end)` in a `setup` block to return canned JSON responses. Test files mirror the lib structure: `test/<resource>_v<n>_test.exs`.

## CI

`Required` in `.github/workflows/ci.yml` is the only status check that `main`
needs before a merge. When you add a job to that workflow, add it to the `needs`
list of `Required` too, or a failure in it will not block merges.

The `lint`, `docs` and `coverage` jobs use the versions in `.tool-versions`. The
`test` job lists each Elixir and OTP pair it runs. To test a new version, add its
pairs to that list.

The `Lint` job runs `mix deps.get --check-locked` before anything else fetches
dependencies. Keep it first: a plain `mix deps.get` can rewrite an outdated
`mix.lock`, and the check would then pass.

## Releases

Releases are cut by [release-please](https://github.com/googleapis/release-please)
via the [release-mate/action](https://github.com/release-mate/action) reusable
workflow (`.github/workflows/release.yml`). Release-mate mints a short-lived
GitHub App installation token instead of a PAT, so the workflow needs two repo
secrets:

- `RELEASE_MATE_CLIENT_ID` — Release Mate GitHub App Client ID
- `RELEASE_MATE_PRIVATE_KEY` — PEM-encoded private key for the same app

The old `RELEASE_PLEASE_PAT` secret is no longer used. Config and manifest paths
keep their defaults: `release-please-config.json` and
`.release-please-manifest.json`.

Release PRs also update the versions in `README.md`, but only between the
`x-release-please-start-version` and `x-release-please-end` comments. Put these
comments around any new install example, and write the full version (`0.3.4`,
not `0.3`).

Merging a release PR tags `vX.Y.Z` and creates a GitHub Release, which fires
`.github/workflows/publish.yml` to run `mix hex.publish`.

## Code Style

- API modules use `@typep` for private request/response shape types; keep them close to the functions that use them.
- Use `import IncidentIo` in resource modules (not `alias`) — the HTTP helpers are designed to be imported.
- Validate enum-like params against predefined lists; use atoms for internal values.
- Branch naming: `feature-description-ticket-id`

## Keeping the library up to date

The upstream API spec lives at `https://api.incident.io/v1/openapiV3.json`. A scheduled GitHub Actions workflow (`.github/workflows/spec-monitor.yml`) runs weekday mornings and opens a GitHub issue whenever the spec hash changes. The current baseline hash is stored in `priv/openapi_spec_hash.txt`.

At the end of every change, update CLAUDE.md with anything useful that would have been helpful at the start.
