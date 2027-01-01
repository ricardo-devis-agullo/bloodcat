<p align="center">
  <img src="assets/logo.svg" alt="bloodcat logo: a cute blood-drop cat wearing a feature-flag toggle" width="180">
</p>

# bloodcat

An unofficial, community [ConfigCat](https://configcat.com) SDK for the
[Blood](https://github.com/anomalyco/blood) language (package `bloodcat`): downloads your config JSON (v6), keeps it
in memory and evaluates feature flags and settings exactly like the official SDKs.

> **Unofficial.** This project is not affiliated with, endorsed by or supported by ConfigCat.
> "ConfigCat" is a trademark of its owner. For a supported SDK, use one of ConfigCat's official SDKs.
>
> **Pre-alpha crypto and TLS.** Downloads go over Blood's TLS (`pkg/tls`) and hashing uses
> `std.crypto` SHA-1/SHA-256; Blood marks both as pre-alpha and unaudited.

It follows ConfigCat's SDK specification and the reference .NET SDK. Evaluation results, error
codes, log event IDs and the evaluation log text are byte-identical to the .NET SDK on its own test
suites.

## Install

```sh
blood pkg add github:ricardo-devis-agullo/bloodcat@v0.1.0
```

It depends on Blood's `http` package and needs Blood 0.0.30. Add the grants `blood pkg add` prints for
`http` (`Grant { source: .Blood, via: ["http", "schedule"], caps: [.Clock] }` and
`Grant { source: .Blood, via: ["http", "tls.io"], caps: [.Fs, .Net] }`) to your `workspace.blood`,
and `Dep { name: "tls", source: .Blood, caps: [.Fs] }` to the package whose `main` provides the TLS
layer, then run `blood pkg lock`.

Since Blood 0.0.27 HTTPS goes through a `tls.Tls` layer you choose once at `main` (or `test`):
`tls.Unaudited` (Blood's pure-Blood TLS 1.3, unaudited) or `tls.awslc` (AWS-LC).

## Use

```blood
pub fn main() -> u8 {
    provide { tls.Unaudited, http.Client.Host, bloodcat.ConfigCache.None, bloodcat.Hooks.None, std.Log.Null } {
        let client = bloodcat.Client.new(bloodcat.Options { sdk_key: "#YOUR-SDK-KEY#" })
        let user: Option<bloodcat.User> = .Some(bloodcat.User.new("user-42").with_email("jane@example.com"))
        if client.get_bool("isMyAwesomeFeatureEnabled", false, user) {
            // ...
        }
        0
    }
}
```

`Client` is a plain value. To share one between tasks, put it in `Shared<Mutex<Client>>` and run
`auto_poll_client` in a forked task: downloads then happen in the background and evaluations
never wait for the network ([examples/background.blood](examples/background.blood)).

Examples (`blood run bloodcat_examples.<name>.main`):
[basic](examples/basic.blood) (download, user, evaluation log),
[overrides](examples/overrides.blood) (local values, no network),
[background](examples/background.blood) (shared client, background polling, external cache).

## Features vs the official SDKs

| Feature | Official SDKs | This SDK |
| --- | --- | --- |
| Config JSON v6 (current format) | yes | yes |
| Older config formats (v5 and earlier) | legacy SDK versions | no |
| Setting types bool, string, int, double | yes | yes (`Int` is 64-bit; .NET reads 32-bit) |
| Targeting rules, all 36 comparators incl. hashed (sensitive) ones | yes | yes |
| Segment and prerequisite flag conditions, cycle detection | yes | yes |
| Percentage options, custom percentage attribute | yes | yes |
| User object: identifier, email, country, custom text/number/date/string-array attributes | yes | yes (`Attr.Text/Number/Date/List`) |
| Evaluation details: value, variation ID, default flag, error code and message, matched rule and option, fetch time, user | yes | yes (`Evaluation`, `Evaluation.rule/option`) |
| `getValue`, `getValueDetails`, `getAllKeys`, `getAllValues`, `getAllValueDetails`, `getKeyAndValue` | yes | yes |
| Default user | yes | yes |
| Snapshots | yes | yes (`Client.snapshot`) |
| Auto poll, lazy load, manual polling; `forceRefresh` | yes | yes (`refresh`); auto poll runs in a task you fork (`auto_poll_client`) or inline on use |
| `maxInitWaitTime` / `waitForReady` | yes | auto poll downloads on first use; `wait_for_ready` returns the state |
| Offline/online switching | yes | yes |
| Flag overrides from a map or a JSON file (simplified or full), LocalOnly / LocalOverRemote / RemoteOverLocal | yes | yes |
| Override file auto-reload (file watcher) | yes | `Client.reload_overrides` (no watcher) |
| Hooks: clientReady, configFetched, configChanged, flagEvaluated, error | yes | yes (`Hooks` service) |
| External config cache with the official key and entry format | yes | yes (`ConfigCache` service, `ConfigCache.Memory`) |
| Data governance (global/EU) and the `p` redirect rules | yes | yes |
| Custom base URL / proxy, custom HTTP client | yes | yes (`base_url`; any `http.Client` layer) |
| Timeouts | yes | yes (`timeout_ms`) |
| Logging with event IDs, log levels and the evaluation log | yes | yes (`std.Log`, `log_level`; `EvalLog` directly) |
| Log filter callback | some SDKs | use a `std.Log` layer |
| Shared client instances per SDK key (`Get`), dispose | yes | no (a client is a value you own) |

## API

| Item | What it does |
| --- | --- |
| `Client.new(Options)` | `Options`: `sdk_key`, `mode` (`AutoPoll(ms)`, `LazyLoad(ms)`, `Manual`), `base_url`, `data_governance`, `timeout_ms`, `offline`, `default_user`, `overrides`, `log_level` |
| `Client.get_value_details / get_value / get_bool / get_str / get_int / get_double` | Evaluate (`user` `.None` uses the default user); never fail |
| `Client.get_all_keys / get_all_values / get_all_value_details / get_key_and_value` | The "get all" helpers |
| `Client.refresh` -> `RefreshResult` | Force a download (`RefreshErrorCode` on failure) |
| `Client.set_offline / set_online / is_offline`, `set_default_user / clear_default_user` | State |
| `Client.snapshot` -> `Snapshot` | A consistent view for synchronous evaluation |
| `auto_poll_client(Shared<Mutex<Client>>, stop)` | Background polling for a shared client |
| `FlagOverrides.from_values / from_json / from_file`, `OverrideBehaviour` | Overrides |
| `Hooks`, `ConfigCache`, `cache_key`, `serialize_entry`, `parse_entry` | Seams (both default to no-ops) |
| `Config.parse`, `Config.evaluate`, `Config.evaluate_logged(.., mut EvalLog)` | Evaluate a config JSON without a client; `EvalLog.at(.Info)` collects the warnings and evaluation log |
| `Fetcher`, `Cache`, `auto_poll`, `evaluate_shared` | Lower-level pieces: one SDK key's download state and a minimal shared cache |

Everything that can download needs `http.Client` and `std.sys.Clock`; client operations also
need `Hooks`, `ConfigCache` and `std.Log`, which have no-op defaults to `provide`.

## Tests

`blood test` from the repository root. The test vectors are the official SDKs' MIT-licensed test data,
vendored in [testdata/](testdata/README.md) with attribution:

- 19 evaluation matrix runs (`testmatrix*.csv`: basic, semver 1 and 2, number, sensitive, old
  and new segments, AND/OR, all v6 comparators, prerequisite flags, unicode, variation IDs);
- the .NET SDK's evaluation log suites: returned value and the exact log text (warnings and the
  `[5000]` evaluation log), 35 tests in 13 suites offline, all 45 tests in 15 suites live;
- table tests from the go and .NET SDKs: attribute conversion to text, attribute and comparison
  value trimming, prerequisite type mismatches, circular dependencies, override segments and
  flag dependencies, missing comparison values, semver and number operators, the external cache
  key and entry format, the override files;
- the client against an HTTP stub: ETag/304, every download error and its log message, data
  governance redirects, custom URLs, redirect loops, polling modes, offline/online, overrides,
  the external cache, hooks, default user, "get all", snapshots, background polling.

Live tests are read-only and skipped unless `CONFIGCAT_LIVE_TESTS=1`; they download ConfigCat's
public test configs.

## Benchmarks

`blood bench -k bloodcat` (Apple M-series, `-O3`), ns per evaluation:

| Case | ns |
| --- | --- |
| simple flag | 38 |
| percentage options (SHA-1) | 100 |
| hashed is-one-of (SHA-256) | 300 |
| rule-heavy flag (9 non-matching rules of every kind incl. segment, hashed and prerequisite, then a rule with % options) | 1,040 |
| parse a 2.5 KB config JSON | 20,700 |

With `log_level` at `Info` every evaluation also builds its evaluation log, as the SDKs do.

## Repository layout and CI

The repository root is a Blood workspace (`workspace.blood`: this package plus `examples/`, the
`http` grants and the pinned compiler, Blood 0.0.30). The package depends only on Blood's own
`http` package; `examples/` is a separate package (`bloodcat_examples`) that depends on it by path.
`.github/workflows/ci.yml` installs Blood with the official installer on `ubuntu-latest` and runs
`blood check`, `blood lint` and `blood test`.

## License

MIT, see [LICENSE](LICENSE). The test data is Copyright (c) ConfigCat, MIT licensed.
