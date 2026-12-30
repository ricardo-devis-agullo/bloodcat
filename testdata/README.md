# Test data

Test vectors from ConfigCat's official SDKs, vendored unchanged. Both projects are MIT licensed,
Copyright (c) ConfigCat; their licenses are next to this file.

| Files | From | What they are |
| --- | --- | --- |
| `testmatrix*.csv` | [configcat/go-sdk](https://github.com/configcat/go-sdk) `resources/` at `984c78ef27cf195cb52e1c98d371f33b2efd27e7` ([license](LICENSE-configcat-go-sdk)) | Evaluation matrices: user columns, then the expected value (or variation ID) per setting key |
| `content-by-key.json` | same | The config JSON v6 each matrix was written for, keyed by ConfigCat's public test SDK keys |
| `comparison_*.json`, `test_override_*.json` | same | Override configs for the attribute conversion/trimming, segment and prerequisite tests |
| `evaluationlog/` (`*.json`, expected `*.txt` logs, `_overrides/`) | [configcat/.net-sdk](https://github.com/configcat/.net-sdk) `test/ConfigCat.Client.Tests/data/` at `237fa21ce8433be50b45659aa1b76a617cc96c88` ([license](LICENSE-configcat-dotnet-sdk)) | Evaluation log suites: key, default, user, returned value and the exact log text |
| `test_circulardependency_v6.json`, `test_json_simple.json`, `test_json_complex.json` | same | Circular prerequisite config and the flag override files |

The SDK keys in these files are ConfigCat's public demo keys used by every official SDK's test
suite.
