# Changelog

## 0.1.1 (unreleased)

For Blood 0.0.30 (was 0.0.23). No API or behaviour change in the package itself.

- Workspace: toolchain pinned to `0.0.30`; root grants declare `source: .Blood` (required since
  0.0.27); the `http` -> `tls` grant is gone (the live tests now depend on `tls` directly).
- HTTPS needs a `tls.Tls` layer at the root since Blood 0.0.27: the examples, the live tests and the
  README provide `tls.Unaudited` next to `http.Client.Host`.
- CI installs Blood 0.0.30.
- Checked on 0.0.30: `blood check`, `blood lint` (0 findings), `blood test` (39/39, incl. the
  official SDKs' evaluation matrices), and the live suites against ConfigCat's CDN
  (`CONFIGCAT_LIVE_TESTS=1`, 3/3, 15 evaluation log suites with exact log text).

## 0.1.0 (unreleased)

First version of `bloodcat`, for Blood 0.0.23.

- Config JSON v6: download from ConfigCat's CDN (global or EU data governance, custom base URL
  or proxy), ETag / `If-None-Match`, the `p` redirect rules with loop protection, timeouts.
- Evaluation: every setting type, targeting rules with all 36 comparators (text, semver, number,
  date, string array, hashed/sensitive), segment and prerequisite flag conditions with cycle
  detection, percentage options, variation IDs, matched rule and option, error codes. A port of
  the reference .NET SDK's evaluator.
- Logging in the SDKs' format (event IDs, warnings, the `[5000]` evaluation log) through
  `std.Log`.
- Client: auto poll (inline or `auto_poll_client` in the background), lazy load, manual,
  `refresh`, offline/online, default user, `get_value_details`, `get_all_keys`,
  `get_all_values`, `get_all_value_details`, `get_key_and_value`, snapshots.
- Flag overrides from values or JSON files (simplified or full), local only, local over remote,
  remote over local; `reload_overrides`.
- Seams: `Hooks` (client ready, config fetched, config changed, flag evaluated, error),
  `ConfigCache` (external cache with the official key and entry format), `http.Client` (any
  HTTP client layer).
- Tests: the official SDKs' evaluation matrices, evaluation log suites (exact log text),
  comparator, trimming, conversion and override tests.
