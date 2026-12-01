# Working on trading212.js

How this library is built, how to change it safely, and the rules that hold whatever the task. Written for anyone,
person or coding agent, arriving with no memory of earlier sessions. `CLAUDE.md` only points here.

## What it is

An unofficial TypeScript client for the Trading 212 Public API (`v0`, beta). Zero runtime dependencies. It moves
real money, so **safety beats convenience in every trade-off**.

## Commands

| Command                    | Does                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------ |
| `npm ci`                   | Install. Always `ci`, unless you are changing dependencies                                             |
| **`npm run check`**        | Typecheck, lint, format, tests with coverage, build, package checks and size. Run before every commit  |
| `npm test`                 | Vitest with coverage (90% on every measure)                                                            |
| `npm run generate`         | Regenerate `src/types/api.generated.ts` and `src/http/endpoints.generated.ts`                          |
| `npm run generate:check`   | Fail if the generated files are stale                                                                  |
| `npm run spec:fetch`       | Download the official spec into `openapi/`                                                             |
| `npm run test:demo`        | Contract tests against the **demo** API; needs `T212_DEMO_API_KEY` / `_SECRET`, in the shell or `.env` |
| `npm run fixtures:capture` | Record real demo error bodies into `fixtures/errors.json`; the same two variables                      |
| `npm run example <file>`   | Run an example against the source, such as `examples/try-it-offline.ts`                                |
| `npm run docs:dev`         | Preview the documentation site; installs its dependencies on the first run                             |
| `npm run smoke`            | Run the built package in Node, as ESM and CommonJS; CI also runs it in Bun and Deno                    |
| `npm run secrets`          | Scan the repository for committed secrets                                                              |
| `npm run changeset`        | Describe a user-facing change for the changelog                                                        |

## Layout

```
src/
├── index.ts              public exports only; tests/exports.test.ts pins the list
├── client.ts             Trading212: builds one Transport and the resources around it
├── config.ts             options, validation, fromEnv, the Basic header
├── http/
│   ├── transport.ts      the only place a request is sent: auth, budget, timeout, retries, errors, logs, hooks
│   ├── rateLimiter.ts    per-endpoint budgets, shared per account through globalThis
│   ├── retry.ts          reads only
│   ├── endpoint.ts       the EndpointDefinition type
│   └── endpoints.generated.ts
├── errors/               classes, the response-to-error mapping, and every hint
├── logging/              logger adapters and the one redact()
├── resources/            account, positions, instruments, exchanges, orders, history, reports, pies, portfolio, watch
├── orders/               quantity maths and pre-send validation
├── pagination.ts         Page, PagedList, nextPagePath hardening
├── watcher.ts            Watcher: polling, listeners, for await, and which errors stop it
├── cache.ts              CacheStore, MemoryCache, single-flight loading
├── testing/              ./testing entry: the fake server and scriptedFetch
├── csv/                  ./csv entry
├── cli/                  the read-only `trading212` command: doctor, summary, positions, orders
└── types/                generated API models and friendly aliases
openapi/                  the vendored spec, SOURCE.md and overrides.json
scripts/                  generateApi, fetchSpec, captureErrors, and the smoke tests
tests/                    one file per source module at the same path; a folder's index.ts is tested in <folder>.test.ts
                          security.test.ts and exports.test.ts cover the whole package; tests/contract runs against demo only
examples/                 type-checked; *.test.ts files run with the suite
docs/                     the documentation site (Astro Starlight); pages are MDX in docs/src/content/docs
.github/                  CI, nightly, CodeQL, release, docs and spec-drift workflows; Dependabot; issue and PR templates
```

## Rules that hold whatever the task

1. **Never use live.** No live credentials, no request to `live.trading212.com`, ever. Unit tests never touch the
   network; contract tests use demo only and only when run on purpose.
2. **Never retry a trade.** `kind: "trade"` endpoints get one attempt. Do not add an option that changes this.
   `ENDPOINTS` is frozen so nothing at run time can change an endpoint's kind.
3. **A trade that may have run is `OrderOutcomeUnknownError`**, never a plain failure. Only a failure that certainly
   happened before sending (`NOT_SENT` codes, an abort before the request) may say otherwise.
4. **Nothing secret is printed.** Every new log field, error property, hook event or recorded value goes through
   `redact()`, and gets a case in `tests/security.test.ts`.
5. **Credentials only go to the configured origin.** No redirects, `nextPagePath` pinned, downloads without auth.
6. **Zero runtime dependencies.** Adding one needs the maintainer's approval first.
7. **The spec is the source of truth.** Endpoint facts come from `openapi/` through the generator. A behaviour the
   spec does not state is either confirmed against demo (contract test or `fixtures/errors.json`) or marked as
   unconfirmed where it is used. Never state API behaviour from memory.
8. **Generated files are regenerated, never edited.** Corrections the live docs make go in `openapi/overrides.json`.
9. **No publishing, tagging, releasing or repository settings changes.** Prepare them and say what to run;
   [`RELEASING.md`](RELEASING.md) has the steps.
10. **A method that returns a promise never throws synchronously.** Make it `async`.

## Adding or changing an endpoint

1. `npm run spec:fetch`, then `npm run generate`. A new path fails generation until it has a name in `NAMES` in
   `scripts/generateApi.ts`; a harmless write goes in `HARMLESS_WRITES`.
2. Add the method to the right resource: a few lines that call `transport.request(ENDPOINTS.x, …)`. TSDoc it with
   the scope and rate limit, and an `@example` when it is not obvious.
3. Teach `src/testing/fakeServer.ts` the route, so users' tests can use it.
4. Test the method against the fake, and its failure modes with `scriptedFetch`.
5. Document it on the right page in `docs/src/content/docs`, add it to both endpoint tables, and add a changeset.

## Documentation

- The site in `docs/` is its own npm package with its own lockfile, and needs Node 22.23.4 or later. `npm run docs:dev`
  previews it and `npm run docs:build` builds it; both go through `scripts/docs.mjs`, which installs the site's
  dependencies on the first run. The build fails on a broken link between pages.
- GitHub Pages serves the site under `/Trading212.js/`, so a link between pages starts with that base, such as
  `/Trading212.js/guides/orders/`.
- Leave a blank line between a component such as `<TabItem>` and the Markdown inside it, or Prettier folds a code
  block into one line.
- The endpoint tables in `README.md` and `reference/api-coverage.mdx` are checked against `ENDPOINTS` by
  `tests/coverage.test.ts`.
- Examples live in `docs/src/examples` as TypeScript, type-checked against the source by `npm run typecheck`. A page
  shows one with `<Example name="…" />`, which generates the JavaScript tab from the TypeScript at build time, so
  write an example once and never by hand in both languages. Keep blank lines out of template literals in them.
- The JavaScript tab is CommonJS for ES2022, made by `docs/src/lib/commonjs.ts`: `require()` for each import, and an
  `async function main()` around code that awaits at the top level. So an example cannot export anything, and may
  only import what `require()` can load (Vitest cannot be required; the testing example uses `node:test`). The tabs are
  titled `.mts` and `.cjs`, the names that run as written in any project, and `tests/docs.test.ts` checks every one.
- `tests/docs.test.ts` fails when an export, an exported type or a client method is not documented. A new method
  gets its own heading in `reference/methods.mdx`, written as the method name and brackets in code, the way
  `orders.buy()` is.
- Write for beginners: say what something is before how to use it, and link a term to Key concepts or the glossary
  the first time a page uses it.

## Tests

- **A test must be able to fail.** For every guard, put the bug back, watch the test go red, then revert. Every
  safety guard has been checked this way: redaction (including log messages and `__proto__` keys), the live switch,
  no trade retries, unknown outcomes after a 5xx or an interrupted body, pinned pagination, manual redirects,
  truncation, the position match, credential-free downloads, refused rate-limit reservations booking nothing, cache
  failures being bypassed, the live switch behind a custom `baseUrl`, unknown outcomes for unreadable successes and
  redirects, waiting calls rechecking a 429, aborts not crossing between callers of a shared download, the
  frozen endpoint table, success bodies kept intact by redaction, a 3xx with a broken body on a trade, a `null` cache
  miss, invalid durations refused before sending, `waitFor` asking only the history once an order has gone,
  `findAfterUnknown`'s time window, direction and history depth, the `maxOpenQuantity` check, `cancelAll` stopping when
  trading is off, `onError` skipping expected 404s, watchers stopping on errors that need a person and when a loop
  ends, and the CLI's client having trading off with logs on stderr. Keep it true.
- Name the behaviour, not the implementation. A one-line `/** */` above a test says which bug it pins.
- Prefer the fake server for behaviour and `scriptedFetch` for exact HTTP.
- Each test starts with empty rate-limit budgets (`tests/setup.ts`).

## Dependencies and CI

- `npm audit` must report nothing, at any severity, including development dependencies. CI fails otherwise.
- `overrides.minimatch` in `package.json` forces `minimatch@11.0.8` or later under ESLint and typescript-eslint, which
  still ask for 10.x: every release before it is affected by GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4,
  GHSA-cf2h-pxjq-68xw or GHSA-hqmv-qgp3-jx75. Remove it once they depend on `minimatch@11.0.8` or later. TypeDoc was dropped because no
  release works with the patched version.
- `npm audit signatures` runs on npm 11 in CI: npm 10 fails any package whose attestations are all keyless
  (Sigstore) with `EMISSINGSIGNATUREKEY`, which npm 11 fixed.
- Every GitHub Action is pinned to a full commit with its version in a comment. Dependabot keeps both current.
- Workflows get `contents: read` unless a job needs more, and only that job is granted it.
- CI and CodeQL run on pull requests and on pushes to `main`, so a branch is tested once, through its pull request; a
  new commit cancels the pull request's older run. Every job has a `timeout-minutes`. The nightly run repeats the test
  matrix on the newest Node, re-audits, runs the demo contract tests when their secrets are set, and opens an issue
  when it fails.
- Nothing in CI downloads from GitHub's release servers if it can be avoided, as they answer 504 for hours at a time:
  Bun and Deno come from npm, and CodeQL, which has no other source, tries its set-up a second time.

## Style

- TypeScript strict, with `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess`. Prettier: tabs, width 120.
- Comments are rare and one sentence: a constraint or a quirk the code cannot say itself. Never narrate a change.
- User-facing text (errors, hints, docs) is plain British English, says what to do, and never blames.
- Commits: `type: Capitalized subject`, with types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`,
  `add`, `update` and `remove`. commitlint enforces it.

## Working style

- Verify, do not assume. Read the spec, the fixture or the dependency's source before theorising.
- Say what you could not verify, and which parts are proven.
- Do the whole task. If part is blocked, finish the rest and say what was left and why.
