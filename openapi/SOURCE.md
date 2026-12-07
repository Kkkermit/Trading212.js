# Where `trading212.json` came from

| | |
| --- | --- |
| API | Trading 212 Public API `v0` (beta) |
| Official source | <https://docs.trading212.com/_bundle/api.yaml> (YAML, converted to JSON) |
| SHA-256 | `f6b5d6d1ba1d7ddeb9817d7bf41a12b79da4cd92a4bf86e4112e5e72098f9eb8` |
| Fetched | 2026-12-07 |

**To refresh:** run `npm run spec:fetch`, then `npm run generate`, and review the diff. The weekly `spec-drift`
workflow does the same and opens a pull request when anything changed. Check `overrides.json`: the generator warns about
any entry the spec has caught up with.
