# Changelog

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
