# Developing `ladesaeulenregister-cli`

Architecture, testing, and the ArcGIS specifics of the Bundesnetzagentur
Ladesäulenregister. Read this before changing the client or CLI.

## What this is

A typed client + CLI over the Ladesäulenregister's public **ArcGIS FeatureServer**
(layer 0 = charging stations), part of the `*-cli` family. It follows the shared
two-layer blueprint (a dependency-free client, `packages/client`, usable as a library, and
a commander CLI, `apps/cli`, over it) with the family's two test seams.

## Commands

```bash
npm install
npm run build       # compiles every workspace (tsc -b) to its dist/
npm run typecheck   # tsc -b over every workspace, as build
npm test            # pretest builds, then `node --test` over each workspace's dist/test
npm run coverage    # the same tests in one run, with a coverage report
npm start -- --help # run the CLI from the build (node apps/cli/dist/src/cli/index.js)
npm run bump -- <patch|minor|major>  # bump every published app (CLI and MCP server), commit, tag vX.Y.Z
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

CI (`ci.yml`) type-checks, builds and tests on Node 22/24/26, then packs each published app
(the CLI and the MCP server), checks the pack left nothing behind, installs it globally with the
registry out of reach and runs its bins; its `interop` job runs the MCP server against the
official client. `images.yml` builds, smoke-tests and scans both container images on every push
and weekly (see [Container image](#container-image)). `release.yml` (on a `v*` tag, made by `npm run bump`) has three jobs: `pack`
(read-only: verifies the tag against `apps/cli/package.json`, writes the changelog, tests, runs
`npm pack --workspace apps/cli` and records the tarball's and the notes' sha256 as job outputs),
`sbom` (read-only: the CycloneDX SBOMs, scoped to the `apps/cli` workspace, with the tool locked
in `tools/sbom/` and installed by `npm ci --ignore-scripts --prefix tools/sbom`, never `npx`)
and `release`, the only one with `contents: write`, which checks the downloaded files against
those digests and runs nothing but `gh`. To update the SBOM tool, change its version in
`tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there;
don't chain its install into an npm script (the `tools/docs/` rule). The release also carries
both image archives, their SBOMs, `SHA256SUMS` and signed provenance (see
[Container image](#container-image)). `publish.yml` (dispatched from the release tag) publishes
the release's own files: both tarballs to npm via OIDC Trusted Publishing, both images to ghcr.io.

## Layout

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/ladesaeulenregister-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/ladesaeulenregister-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/ladesaeulenregister-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (a mock FeatureServer)
apps/mcp/            # @maschinenlesbar.org/ladesaeulenregister-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, lockfile-pinned, for release.yml's sbom job only
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { LadesaeulenClient } from
  "@maschinenlesbar.org/ladesaeulenregister-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/ladesaeulenregister-client/internal/engine`) for
  what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and
  fixtures from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # Feature / ArcGIS query envelope / ChargingStation / query types
    query.ts     # dependency-free query-string builder
    http.ts      # Transport interface + default node:http/https transport
    engine.ts    # URL building, GET (POST for long queries), retry/backoff, JSON decode, HTTP-error mapping
    errors.ts    # LadesaeulenError / …ApiError / …NetworkError / …ValidationError / …ParseError
    validate.ts  # Problem type + assertValid(): the library's input rules, shared with the CLI
    power.ts     # per-charge-point power from the connector columns (max_charge_point_kw)
    columns.ts   # EMPTY_FIELDS: the columns the register never fills
    operations.ts # the skills' use cases: searchStations / findStationsNear / countStationsBy / getStation / getRegisterInfo
    client.ts    # LadesaeulenClient (stations / count / geojson / countBy / fields / layerInfo)
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O (CliDeps / CliIO) — no env seam (no auth); the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (incl. --near lat,lon), global->engine mapping, action()
    output.ts    # renderJson: DEL, C1 and bidi controls escaped, a deep or huge answer printed (or refused) cleanly
    commands/stations.ts  # stations / count-by / info / fields
    program.ts   # assembles the commander program
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

## THE thing to know: the documented endpoint is dead

The bund.dev spec (`bundesAPI/ladestationen-api`) points at
`services6.arcgis.com/6jU7RmJig2Wwo1b0/…/Ladesaeulenregister/FeatureServer/7` — which
now returns **`{"error":{"code":499,"message":"Token Required"}}` on every layer**
(private). The live public data moved to a different ArcGIS org. The current endpoint
(found by tracing the live Ladesäulenkarte Experience Builder app → its web maps →
operational layers) is:

```
https://services-eu1.arcgis.com/TJm8oSvOdJUQvQT5/arcgis/rest/services/Ladesaeulen/FeatureServer/0
```

116,343 charging stations on 2026-09-15, anonymous. This is the `DEFAULT_BASE_URL` (the
`/FeatureServer` part; the client appends `/0`). If it moves again, override
`--base-url` and re-trace the map app.

## ArcGIS specifics (all live-verified)

- Standard Esri `/query`: `where` (SQL), `outFields`, `resultRecordCount`/
  `resultOffset` (paging), `orderByFields`, `f` (`json`|`geojson`), `returnCountOnly`,
  `outStatistics`+`groupByFieldsForStatistics` (used by `countBy`), and geometry
  params (`geometry`/`geometryType`/`inSR`/`distance`/`units`/`spatialRel`) for `--near`.
- **Retries honour `Retry-After`, but never burst.** A 429/503 is retried up to
  `maxRetries` times, each after `retryDelayMs * attempt` (`retryDelayMs` 0..30 000,
  default 200), or after the response's `Retry-After` (delay-seconds or an IMF-fixdate,
  parsed strictly by `parseRetryAfter`) when that is longer: the header can lengthen a
  wait, never shorten it, so `Retry-After: 0` or a past date doesn't turn the retries
  into a burst. A `Retry-After` above `MAX_RETRY_AFTER_MS` (30 s) is not retried: the
  `LadesaeulenApiError` surfaces at once, with `retryAfterMs` set and a message that
  names the wait (`…; the server asked to retry after 3600 s, longer than the 30 s the
  client waits; not retried — try again after that`). After spent retries the message
  ends `(after N retries)` and `retries` holds the count. A **reset connection** is
  retried like a 503, with the linear backoff and the same `maxRetries`: the engine
  retries when the transport's error, or one in its `cause` chain, has the code
  `ECONNRESET` (Node's `socket hang up`, a response cut off mid-body), `EPIPE`,
  `ECONNABORTED` or `UND_ERR_SOCKET` (fetch's `other side closed`) — `hasTransientCode`
  in `engine.ts`. Only a GET or HEAD is sent again: the long-query form POST is not
  re-sent after a reset (a 503 to it still is). A reset that persists surfaces as a
  `LadesaeulenNetworkError` ending `(after N retries)`. Other network errors (a refused
  connection, DNS, a timeout) are not retried; they surface at once as
  `LadesaeulenNetworkError` (exit 6). Every network error names the request it broke:
  `GET <url> failed: connect ECONNREFUSED 127.0.0.1:1`, `… failed: Request timed out after
  500ms`, `… failed: Response exceeded the size limit of …` (userinfo redacted, the
  transport's original error as `cause`), so a script or library user making several calls
  can tell which one failed.
  Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
  `{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
  masked) `}`) is called once per retry right before the sleep, never when there is none, and
  a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
  `ladesaeulen.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only,
  whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`,
  `apps/cli/test/retry-log.test.ts`.
- **Every transport is held to the same contract** (`engine.ts`), so a custom one (a
  `fetch` adapter, a test double) needs none of it itself: each call runs under the
  overall `timeoutMs` deadline (the request carries an `AbortSignal`,
  `HttpRequest.signal`, that fires then, aborted with the timeout error as its reason, and the
  call rejects at the deadline whether the transport stops or not; the default transport stops
  with the signal's reason, and for a signal some other caller aborted (the MCP server's tool
  call: its deadline, a cancellation) it says "Request aborted by its caller before it
  finished", never a timeout it didn't have); `maxResponseBytes` is checked on the body it returns
  (`GET <url> failed: Response exceeded the size limit of N bytes (maxResponseBytes;
  --max-response-bytes on the CLI)`; the default transport joins small chunks as they arrive,
  every 1024 chunks or 64 KiB, so its memory follows the bytes of an answer, not the number of
  chunks a server splits it into); headers may come as a plain record in any case, a `Headers` object or
  a `Map`; the body may be a `Buffer`, any `ArrayBuffer` view or an `ArrayBuffer` (from
  any realm). Whatever else a transport throws or returns — a plain `Error`, a string,
  `null`, a response without a valid status — becomes a `LadesaeulenNetworkError`
  (`GET <url> failed: <reason>`, URL redacted, the original as `cause`).
  `apps/cli/test/conformance-p5-transport-contract.test.ts` checks it.
- **The client validates its own arguments** before any request (not only the CLI):
  `where` passes `whereProblem` and is sent as `normalizeText` gives it (trimmed, NFC; not
  blank or only invisible characters, no lone surrogate, no control character but TAB/LF/CR,
  no format character but ZWNJ/ZWJ; one condition on its own: outside its string literals its
  parentheses balanced, every literal closed, no `--` or `/*` comment, since the client puts it
  into `(…) AND CAST(…)` for `minChargePointKw` and the use cases AND it with their filters, and
  `1=1) OR (1=1` would OR its way past them), `outFields` passes `outFieldsProblem` (a comma list of
  tokens, no empty item; sent item by item trimmed and NFC, `normalizeOutFields`), `orderBy`
  passes `orderByProblem` (a token — no control, format or invisible character — in the
  documented sort syntax: column names, `ASC`/`DESC`, `CAST(…)`, commas, spaces; sent as
  `normalizeToken`), `limit` 1..`MAX_LIMIT`, `offset` ≥ 0,
  `near` lat/lon in range and `radiusKm` `MIN_RADIUS_KM`..`MAX_RADIUS_KM`, a single
  `countBy` field that is a token (`tokenProblem`; trimmed and NFC, so a decomposed name is
  the column) and one column name (letters, digits and `_`: no list, no line
  break, space, bracket or quote, which the live server answered with a body that was
  not JSON), and no key outside `STATION_QUERY_KEYS` (`where`,
  `outFields`, `limit`, `offset`, `orderBy`, `near`) or `near`'s `lat`/`lon`/`radiusKm`
  — a misspelled `wher`, a `Where` or a `__proto__` from JSON used to be dropped and the
  call answered for every station → `LadesaeulenValidationError`
  (`Invalid <name>: expected <what>, got <value>.`). `count()` also refuses a
  `limit`, `offset`, `orderBy` or `outFields` (`countQueryProblem`, `Invalid count
  query: …`): ArcGIS ignores them next to `returnCountOnly` and returns the full
  total. The CLI's `--count` rewords that error with the flag names.
  The `RequestEngine` constructor (so `new LadesaeulenClient()` too) range-checks its
  numeric options the same way: `timeoutMs` 0..`MAX_TIMEOUT_MS`, `maxRetries`
  0..`MAX_RETRIES` (10), `retryDelayMs` and `maxResponseBytes` non-negative integers
  (`intRangeProblem`); a negative, NaN, infinite or fractional value throws instead
  of silently switching off the timeout or the size cap. The CLI's parsers read the
  same constants.
  It also checks the header values: `userAgent` and every `defaultHeaders` value
  must be non-blank Latin-1 without control characters (tab is fine), and every
  `defaultHeaders` name an HTTP token (`headerValueProblem`/`headerNameProblem`,
  `assertHeaderValue`). `--user-agent` runs the same rule. The default transport
  turns Node's own synchronous header error into a `LadesaeulenNetworkError`.
  The base URL is checked raw, before the trailing-slash strip (`validateBaseUrl`,
  `baseUrlProblem`): blank, unparsable, not `http:`/`https:`, a query or fragment, a
  backslash (WHATWG ends an http(s) host at `\`, text-based code reads on, so
  `https://u:pw@a.example\@b.example` was checked as one host and its credentials could go to
  another), surrounding whitespace, a scheme not followed by exactly `//` and the host
  (`http:host`, `http:/host`, `http:///host`, which WHATWG repairs silently into another
  authority than the one typed), or a `%`
  in the user name or password that doesn't start an escape (Node decodes the userinfo
  for the Authorization header and failed at request time with "URI malformed", exit 6;
  a literal `%` is `%25`) is a
  `LadesaeulenValidationError` (`Invalid baseUrl: …`), not a network error. The engine then
  requests the base URL as WHATWG parses it (`new URL(…).href`, trailing slashes stripped: the
  host lower-cased, a default port dropped), the reading every check makes, so a transport that
  reads the URL as text reaches the same host. `credentialsIn` reads the userinfo where WHATWG
  does: after any slashes and backslashes a special scheme skips, up to a `\` too.
  `--base-url` runs the same rule. `LadesaeulenNetworkError` stays for the default
  transport's per-hop scheme check and real transport failures. That check's messages
  (`Invalid URL: …`, `Unsupported protocol … in URL: …`) quote the URL with its userinfo
  redacted, also for one a library caller hands `nodeHttpTransport` without its scheme
  (`user:pw@host`, `TOKEN:@host`, read as if it had one), and name the scheme only when the URL
  spells `<scheme>://` (a scheme-less `TOKEN:@host` parses with the token as its scheme).
  **The CLI redacts credentials on output:** `run.ts` (`redactionFor`, `withRedactedOutput`) takes the
  exact userinfo of every URL in every argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`, on the argument and
  on the rest of it from wherever a scheme starts inside it, `urlsWithin`, linear: each `://` found with
  indexOf, at most 64 URLs per argument: a URL in an SQL literal of `--where`, padded or after a dash; and its percent-encoded form with the `@`, as a
  request URL in an error record carries it; only a URL that starts with a scheme counts, since a bare `a:b@c` is a search text or a User-Agent as
  often as a credential, except as the `--base-url` value, which is read as if it had
  one) and replaces it with
  `***` in everything it prints — commander's usage errors, which echo rejected values
  (`argument '<url>' is invalid`, `unknown command '<url>'`, `too many arguments … got
  1: <url>`), the help that follows them, and API errors — so a password with spaces,
  quotes, `#`, `?` or `/` is caught as well as an ordinary one. The log replaces them in
  each record's *message*, before the record is cut and escaped, and writes it to the raw
  stderr: the frame (time, level, topic) is never touched, and a password with DEL, C1 or
  bidi characters is matched in its raw form. The forms a server echoes a userinfo back
  in are replaced too: the `Basic` value and the decoded `user:password` on stdout and
  stderr, the password alone (4 characters or more) on stderr only, since it may well
  occur in the data. A userinfo without a password (`https://TOKEN@host`, `TOKEN:@host`) is a
  token: the user name is the secret, sent as Basic `TOKEN:`, and scrubbed in the same forms. Behind the exact strings, every text gets a pattern backstop for the userinfo
of any URL in it (`redactUrlUserinfo`, the client's `errors.ts`), one linear pass: the regex it
replaced was quadratic on a long `a.a.…` run in an answer and ran past `--timeout`. `redactUrl` falls back to
  the same text-based cut (`redactCredentials`) for a value that doesn't parse as a URL.
  `apps/cli/test/conformance-p1-cli-redaction.test.ts` checks ten passwords, seven URL shapes and
  nine argv positions (the schemeless shape as the `--base-url` value only).
  **The library keeps them out too:** the engine holds the base URL in a real `#private`
  field (so `console.log(client)`, `util.inspect` and `JSON.stringify` never show it),
  every error names the request URL through `redactUrl` (`LadesaeulenApiError.url` and
  `.message` read `http://***@host/…`, on the ArcGIS `error` envelope, an HTTP error and
  the POST path alike), and server or transport text that echoes the URL — an error
  body, `detail`, a transport's error message and its `cause` chain — has the userinfo
  (raw and percent-decoded) and the forms a server echoes it back in (the `Basic` value,
  the decoded `user:password`, the password alone from 4 characters, or for a userinfo
  without a password the token in its place:
  `echoedCredentialForms`) scrubbed, the userinfo taken both as typed and as WHATWG sends it
  (a typed `p"ä` goes out as `p%22%C3%A4`), each form also percent-encoded. The Content-Type and
  the charset a parse error quotes are scrubbed too (`decodeBody`'s `scrub`). Each part of the ArcGIS envelope (`message`, every `details`
  entry) is scrubbed before it is joined and cut at 500 characters (`describeArcGisError`'s
  `scrub`), so the cut never splits a password into a prefix no exact string matches; a value a
  shape error quotes from a 2xx answer (the GeoJSON `type`) is quoted with
  `RequestEngine.quoteServerValue`, scrubbed before the cut. Text decoded from a JSON error body
  (`message`, `detail`, the ArcGIS `error`) is scrubbed again after `JSON.parse`, since an escape
  (`\"`, `\u00e4`) hides an echoed password from the scrub of the body as sent; and `.body` keeps the
  body as sent unless it is JSON whose decoded text still holds an echoed form, in which case it is
  that JSON written again (`JSON.stringify`) with the form scrubbed (`scrubBody`; `""` for one too
  deep to write again). The echoed forms are matched percent-encoded too. `apps/cli/test/conformance-p2-library-redaction.test.ts`
  checks the client, nine failing transports and five rejected base URLs.
  Wrong-typed arguments are a `LadesaeulenValidationError` too, never a raw
  `TypeError`: a query that is not an object (`null`/`undefined` mean `{}`), options
  that are not an object, a `transport` or `sleep` that is not a function,
  `defaultHeaders` that is not an object. Messages cut a URL or server text at
  `MAX_MESSAGE_VALUE_LENGTH` (500) characters (`cutForMessage`), a plain-text error body
  at 200, never inside a surrogate pair (`cutText`), so the message stays well-formed;
  `url` and `body` keep the full value. Every other value an own message quotes from
  a server answer or the caller's input (a charset, a field or key name, a header
  name, a rejected value) is cut at `MAX_MESSAGE_VALUE_LENGTH` too, so `err.message`
  stays bounded for a library caller. A refused value is quoted visibly (`quoteValue`,
  `errors.ts`): as `JSON.stringify` does, plus DEL, C1, U+2028/2029 and every format
  character (a zero-width space, a soft hyphen, a bidi override) written as `\uXXXX`, so a
  refusal of `"Ort\u200b"` never looks like one of `"Ort"`. `apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts` checks the
  charset, the 2xx shapes and fifteen wrong-typed calls.
  The library owns these rules; the CLI calls the same functions and only turns
  their error into a usage error. `validate.ts` holds the shared pieces: the
  `Problem` type (`(value) => string | undefined`) and `assertValid(name, value,
  problem)`, which throws `LadesaeulenValidationError` (`Invalid <name>: <reason>`).
  A rejected input sends no request; `run.ts` maps the error to exit 2
  (an `ERROR` record of `ladesaeulen.cli`). The CLI makes a single-value option given twice a usage error
  (`forbidRepeatedOptions` in `shared.ts`): commander kept the last `--where` silently.
  `apps/cli/test/conformance-p10-strict-filters.test.ts` checks unknown keys, wrong-typed values
  and repeated options.
- **An option given as `undefined` means its default**, as an omitted one does: every
  optional field of `EngineOptions` (= `LadesaeulenClientOptions`) and `StationQuery` is
  declared `?: T | undefined`, so a consumer compiled with `exactOptionalPropertyTypes` can
  write `{ baseUrl: process.env.X }`. `packages/client/test/types.test.ts` compiles such a
  consumer with `tsc` and checks the runtime side.
- **The library owns the request defaults.** `stations()`/`geojson()` send `where=1=1`,
  `outFields=DEFAULT_FIELDS` and `resultRecordCount=DEFAULT_LIMIT` (50) when the query
  leaves them out; without a page size the server would send its cap of about 2000
  rows. `count()` sends no page size. The CLI passes `--limit` only when given and
  reads `DEFAULT_LIMIT` for its help text and truncation note.
- **Long queries go as a POST.** ArcGIS Online answers a GET URL of about 2.9 KB with a
  misleading HTTP 404 (and above about 20 KB with 414). `/query` takes the same parameters
  as an `application/x-www-form-urlencoded` POST body, so the engine switches to a POST to
  the bare path once the GET URL would pass `MAX_GET_URL_LENGTH` (2,000 characters;
  `requestTarget()` decides, and error messages name the method actually used).
- **Bodies are decoded by their declared charset** (`decodeBody`, `TextDecoder`): UTF-8
  when the Content-Type names none, a leading BOM dropped, an unknown label a
  `LadesaeulenParseError`. A Latin-1 answer keeps its umlauts. Text is never changed
  silently: bytes that are not valid in the charset (a `fatal` decoder first, then a
  replacing one that counts) and lone surrogates written as JSON escapes (`\ud800`,
  `wellFormedEscapes`) become U+FFFD, and the engine option `onWarning(message)` is told
  how many (`GET <url>: 2 characters of the answer were not valid text (invalid bytes or a
  lone surrogate) and replaced with U+FFFD.`); the CLI's `action()` logs it as a `WARN`
  record of `ladesaeulen.api`. One bad character never sinks a whole answer, and the
  printed JSON stays readable for `jq`. A body too large to be one string (512 MB and
  more, possible with `maxResponseBytes: 0`) is a `LadesaeulenParseError` too: `GET <url>:
  the answer is too large to read as text (N bytes; the longest string is 536870888
  characters).` (V8's `ERR_STRING_TOO_LONG` used to escape as a plain Error, "Unexpected
  error"); an error status with such a body keeps its `LadesaeulenApiError`, without the body.
- **Every 2xx reply is checked against its documented shape** before it reaches a
  caller: `stations()`/`countBy()` need a `features` array of objects with `attributes`,
  `count()` a non-negative integer `count`, `fields()` a `fields` array, and `geojson()`
  a `FeatureCollection` with a `features` array of objects. `null`, `{}`, a string or
  an HTML page is a `LadesaeulenParseError` (exit 1), never data or an empty map.
  Every error about an answer names the request, as a network error does:
  `GET <url>: unexpected response shape: expected a features array.`, `GET <url>: the answer
  is not valid JSON (expected JSON, got Content-Type "text/html").`, `GET <url>: unsupported
  response charset "x".` (`describeRequest`: the method actually used, `POST` and the bare
  URL for a long query, userinfo redacted, cut at 500 characters).
  So is a number `JSON.parse` can't carry exactly (`firstInexactNumber` in `getJson`): out
  of a double's range (`1e400`), past 2^53 in any written form (`12345678901234567890`,
  `9007199254740993e0`, `9007199254740992.5`), non-zero and too small (`1e-400`), or a
  subnormal that does not print as written (`3e-324` would become `5e-324`) —
  `GET <url>: the number <N> cannot be represented exactly.` Past
  2^53 and below the smallest normal double (2.2250738585072014e-308) the check compares the number as written with the number as printed
  (`String(value)`, `decimalOf`), not with the double's exact binary value:
  `12345678901234567890` prints as `12345678901234567000` and is refused, while `1E23` or
  an ArcGIS sentinel like `1.7976931348623157E308` print as the same number and pass. A
  decimal fraction below 2^53 (a power of `22.08`, a coordinate) keeps a double's
  precision; the register's numbers (OBJECTIDs, epoch-ms dates, kW, degrees) are all
  well inside that. A library caller whose server sends a member past 2^53 (a 64-bit id)
  declares it with the engine option `bigIntegerKeys` (a set of member names, none by
  default): the value of a declared member is delivered as its exact literal, a string
  (`"1858054135406919680"`), whatever its size; every other number keeps the rule above.
  `scanNumbers` (`engine.ts`) does both in one linear pass that skips strings, with no
  reviver. The register declares none.
- **Printed JSON is terminal-safe.** `JSON.stringify` escapes C0 but leaves DEL, the C1
  range (U+009B is the 8-bit CSI) and the bidi controls (`isBidiControl`: U+061C, U+200E,
  U+200F, U+202A–U+202E, U+2066–U+2069) raw, and a terminal acts on them; `renderJson`
  (`escapeControlChars`, `output.ts`) writes them as `\uXXXX`, so U+202E in an operator
  name prints as `\u202e`. The JSON stays equivalent. Each such character becomes six, so the
  output is measured first: one longer than V8's longest string is an `OutputError` (`The
  answer is too large to print (N characters once its control characters are escaped).`,
  exit 1); otherwise it is built in chunks of 64 Ki characters and joined once, which keeps
  100 MB of DEL characters within memory.
- **Logical errors are HTTP 200 with `{"error":{code,message,details}}`** — the client
  checks for `error` and throws `LadesaeulenApiError` (`arcgisCode` set). This is the
  key correctness point (mirrors the family's HTTP-200-error pattern).
- **`max_electric_power_station` is not per car** (result 01 bug 1 of the 2026-10-05
  review): operators enter the sum of the charge points (Jolt 2 × 160 → 320), the fastest
  point (4 × 22 → 22) or a station limit below the connectors (EnBW 2 × 300 → 150).
  `power.ts` reads each charge point's connector ratings from `Steckersystem_LadepunktN`
  (`… (160 kw)` per line) and derives `max_charge_point_kw` = the fastest rating, capped at
  the station figure (`maxChargePointKw`). The client adds it to every row that carries a
  connector column. `StationQuery.minChargePointKw` (`--min-point-kw`) filters on it: the
  server gets `(max_electric_power_station IS NULL OR max_electric_power_station = '' OR
  CAST(max_electric_power_station AS FLOAT) >= n)` (`stationFigureAtLeast`; exact, because of the
  cap, and a station without a figure is left to its connectors), the client checks the ratings and adds the connector columns to `outFields`; `count()`
  pages through the candidates (2,000 per request, `OBJECTID` order). A failure on a later
  page keeps its error class and fields, and its message ends `; page N of the
  minChargePointKw count (resultOffset O), after N-1 pages read`: the URL in the message is
  cut at 500 characters before `resultOffset`, so the page could not be told otherwise. `apps/cli/test/power.test.ts`
  uses real register rows.
- The layer has ~60 columns incl. per-charge-point connector fields and a large
  `F_response_body` JSON blob → the client ships a **curated `DEFAULT_FIELDS`**; the
  CLI's `--fields '*'` returns everything.
- **The as-of date is the layer's `editingInfo`** (`/0?f=json`); no row carries one
  (`documentDate` and `json_type` are always `null`). `layerInfo()` (`ladesaeulen info`)
  returns the name, `lastEditDate`, `dataLastEditDate` (epoch ms → ISO 8601) and
  `maxRecordCount`, from the same request `fields()` makes. The layer is refreshed
  irregularly (last edit 2026-10-01 when checked on 2026-10-05).
- **Eighteen columns are always empty** (`columns.ts`, `EMPTY_FIELDS`; one live
  `IS NOT NULL` count over all of them gave 0 on 2026-10-21): the `evses_*` per-connector
  columns, `documentDate`, `documentTime`, `json_type`, `Steckersystem_Ladepunkt7..10`,
  `Zugangsbeschraenkung`, `Paymentsystem_Con`.
  `emptyFieldsIn(text)` finds them in a `where`/`orderBy`/`outFields`/group field (as whole
  identifiers, outside SQL string literals); the CLI prints a stderr note then (`IS NULL` on
  it matches every row, any other condition none; exit code unchanged), and `fields` names
  them.
- Coordinates are in `coordinates_latitude`/`coordinates_longitude` (and the geometry).
  `stations()` requests `returnGeometry=false` for lean JSON; `--geojson` returns full
  geometry.

## Testing

`node --test` on each workspace's `dist/test/`. The client's tests are in
`packages/client/test/` (`query`, `http`, `engine`, `types`), with the transport helpers and the
fixtures (`helpers.ts`, `fixtures.ts`); everything that drives the CLI is in `apps/cli/test/`,
`client.test.ts` too (one of its tests runs the CLI), and `apps/cli/test/helpers.ts`
re-exports the client's helpers next to the CLI's own.
Coverage highlights (`client.test.ts`): the full param
mapping (where/outFields/paging), `returnCountOnly`, the ArcGIS `error` envelope
throwing, `countBy` (outStatistics group-by → `{value,count}`), and the `--near`
geometry params. `cli.test.ts` covers the three commands, `--near`/`--radius`
validation, and the hardening guards (control-char UA, empty base URL, bounded retries).
Parity tests use `parity()` from `apps/cli/test/helpers.ts`: it runs one input through `run()`
and through the matching library call on one recording mock transport, so a test
asserts that both reject with no request sent, or both send the identical request.
`power.test.ts` checks the per-charge-point power on real register rows. `output.test.ts` checks
`renderJson` (deep nesting, the `--compact` path, the escaped characters).
`log.test.ts` tests the record helpers of `apps/cli/src/cli/log.ts` on their own
(`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
P23's. `io.test.ts` tests `handleOutputErrors` and `stderrAfterStdout` with fake streams (a
closed pipe, a stdout write error as a record, a record held behind stdout's backlog).

The conformance tests of the 2026-10-05 review's fix patterns are shared across the
`*-cli` repos; only their adapter block at the top is this repo's:
`conformance-p1-cli-redaction`, `-p2-library-redaction`, `-p4-p19-config-validation`
(P19 skipped: no environment variable), `-p5-transport-contract` (`RESETS_RETRIED =
true`), `-p6-retry-policy` (`ABOVE_CAP = "fail"`), `-p7-pipes-exit-codes` (runs the
built bin), `-p8-p9-p13-responses-and-errors` and `-p10-strict-filters` (the filter-name
cases empty: ArcGIS rejects an unknown column itself). The follow-up round of 2026-10-06
added P20 (`conformance-p20-cleartext-warning`: a remote plain `http:` base URL gets one
`WARN` record of `ladesaeulen.http` on stderr from the library's `cleartextProblem`, printed by `action()` in
`shared.ts` before the client is built; no base-URL variable and no secret here, so those
two cases are skipped) and P21 (`conformance-p21-readme-links`: every relative link in
`README.md` points to a file `package.json` `files` ships, since npmjs.com shows the README;
other documents are linked by their GitHub URL). P23 (`conformance-p23-log-format`, 2026-10-09)
checks that every stderr line is a log record and `--log-format text|jsonl`.
P27 (`conformance-p27-big-and-odd-answers`, fix round 2026-10-21) runs the built bin under a
small heap: a large flat answer prints with `--compact`, an answer full of DEL characters prints
escaped or, past V8's longest string, is one ERROR record; and a lone surrogate or invalid bytes
are replaced with U+FFFD and reported in a WARN record, on the CLI and in the library; an answer
in two million one-byte chunks (a raw TCP answer) is read within a 256 MB heap. The kit rollout
of 2026-10-21 added P24 (`conformance-p24-input-corpus`: an input is canonicalised or refused,
never sent raw: the text inputs are `--where` of `stations` and `count-by`, the tokens
`--order-by` and the `count-by` field, the list `--fields`; no id goes into a path. The adapter
puts a long query's POST form body back into the recorded URL, so a 5,000-character `--where`
is read like a short one) and P25 (`conformance-p25-response-corpus`: a number a double
can't carry exactly, or an empty answer, is an error on the CLI and in the library, read on a
station's latitude). P26 (`conformance-p26-output-integrity`) runs with `HAS_OUTPUT_OPTION =
false`: the CLI has no `-o`, so only its stdout case runs (stdout redirected to a file and cut
short under `ulimit -f` is exit 1 with an ERROR record of `ladesaeulen.output`).

The security audit of 2026-10-27 added P28–P31 (reference `create-cli-template`, bodies
verbatim, adapter on top). P28 (`conformance-p28-hostile-error-answers`) runs `stations --geojson`
/ `geojson()`: a number with a long run of zeros and an error answer of unterminated
control-string introducers are refused or cleaned in linear time; a 16 MB ArcGIS error message
ends in one ERROR record and six million lone-surrogate escapes are repaired, each in the bin
under a 128 MB heap; the base URL's credential, echoed with JSON escapes in an ArcGIS envelope,
in the GeoJSON `type` a shape error quotes (`quotedBody`) or in a redirect's Location, reaches no
message, detail or decoded body (`REDIRECT_ERROR` is `HTTP 302`: no redirect is followed or its
Location quoted). P29 (`conformance-p29-base-url-credentials`, on `stations`): a token userinfo is
scrubbed in every echoed form, a backslash or a repaired scheme in `--base-url` is refused
without echoing the password, requests go to the parsed host, and the CLI's stdout redaction is
linear and covers glued URLs. P30 (`conformance-p30-output-links`) runs with `HAS_OUTPUT_OPTION =
false`, every case skipped (no `-o`; stand-ins for `nodeFilesFor` and `run`). P31
(`conformance-p31-release-pipeline`) reads `release.yml` and `tools/sbom/`. P27's and P28's bin
runs and the client's small-heap `scanNumbers` test start a process and get 30 s
(`STARTS_A_PROCESS`).

## Conventions to keep

- **Zero runtime HTTP deps**; strict TS + ESM; passes on Node 22/24/26 (`engines` `>=22.12`, the floor of the pinned `commander`).
- **Exit codes** (`run.ts`): help/version → 0; usage → 2; 404 → 4; network → 6; other → 1.
  The bin shim installs `handleOutputErrors()` (`io.ts`) before `run()`: an EPIPE on
  stdout (`| head`) exits 0 quietly, an EPIPE on stderr is ignored so the run's own code
  stands (`apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built bin).
- **Scaffold origin:** scaffolded from `marktstammdatenregister-cli` (GET + query,
  no auth); adapted for the ArcGIS `/query` semantics and the `error` envelope.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/ladesaeulenregister-mcp` (bin
`ladesaeulen-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (searchStations, findStationsNear, countStationsBy, getStation, getRegisterInfo, stationsToGeoJson), with their traps built in: filters become the register's SQL with quotes doubled and, in a contains-match (`LIKE '%…%'`), `%` and `_` escaped (`ESCAPE '\'`), so `operator: "_"` doesn't match every station (`stationWhere`); a state is taken as a code or a name; the operator is `operator_companyName`, trimmed (`Betreiber` is null on most rows); the power a car gets is the fastest charge point's rating (`maxChargePointKw`), not the station figure, and both are numbers; DC is read from all six connector columns, `fast` is not DC; the go-live date is filtered as `dd.mm.yyyy` text and given as ISO; findStationsNear reads every station in the radius, ranks by distance, gives a page of them (`offset`, `nextOffset`) and marks a station whose address is in a state holding under 5 % of the (at least 20) stations around (`checkLocation`: the register has Düren and Dahme/Mark stations on the Brandenburger Tor); a place search also names the other places whose name contains it (one group-by request: Frankfurt am Main's stations are also under "Frankfurt"); countStationsBy merges names that differ by a trailing space and says when the server cut the groups at 2,000; a call that would read more than `maxRows` rows (power per point, a radius) is refused before it reads, and one whose pages give fewer rows than the count said fails (`LadesaeulenParseError`: the register changed meanwhile), never answering from a part; the server's 400 for a call with a `where` of one's own ("Unable to perform query. Please check your parameters." and no more) adds that the where is the likely cause and that getRegisterInfo lists the columns; every answer carries the CC BY 4.0 attribution with the layer's `dataLastEditDate`; an empty place answers with the places that contain it. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the six tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. `--max-pages` (pages of 2,000 rows) bounds what one call reads. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`LadesaeulenClient` as `Client`, `LadesaeulenError` as `ClientError`, …, `apiBase`). A result's `source` is the query under the FeatureServer (`…/FeatureServer/0/query?where=…`, with the point and the radius, or the group-by field). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../ladesaeulenregister-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the six tools, the traps). The mock FeatureServer is the client's
`test/fixtures.ts` (`registerApi`): live-shaped rows, and the subset of the register's SQL the use
cases send (AND, OR, NOT, parentheses, comparisons, LIKE, IS NULL, CAST), a point and a radius,
counts, groups and pages, so a malformed `where` fails a test as it would fail upstream. The stdio
tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job; it has
its own lockfile and is never installed by the workspace, release or publish runs; the calls it
makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `stations --limit 1`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/ladesaeulenregister-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/ladesaeulenregister-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/ladesaeulenregister-cli` and `…/ladesaeulenregister-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> ladesaeulen stations`) is dropped.

## Website

The project website — <https://maschinenlesbar.org/ladesaeulenregister-cli/> in
English and <https://maschinenlesbar.org/ladesaeulenregister-cli/de/> in German — is
built from `site/` with [Jekyll](https://jekyllrb.com/),
[banira](https://sebs.github.io/banira/) web components and [Fylgja](https://fylgja.dev/) CSS,
and deployed by `docs.yml` together with the TypeDoc API reference under `/api/`. Its content
comes from this repository: the README intro and quick start, the command tree of the built CLI
(`site/scripts/cli-reference.mjs`), `Usage.md`, `GLOSSARY.md` and its German version
`GLOSSARY.de.md`, the skills, and the skill examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The
only repo-specific files are `site/_config.yml` (which also says where the published manifest
and the built program are: `manifest: apps/cli/package.json`, `program:
apps/cli/dist/src/cli/program.js`) and `site/_data/project.yml` (the German intro and the
access requirements); the rest of `site/` is identical in every maschinenlesbar.org
CLI, so change it in all of them together. When the README intro changes, update the German
intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/ladesaeulenregister-cli/
```

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `ladesaeulen.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The library's error messages carry a server's
text cleaned by `sanitizeServerText` (the ArcGIS `error` envelope's `message` and `details`, an
error body, a Content-Type, a charset, a transport's reason): it reads at most the first 16 384
characters (`MAX_SERVER_TEXT`), drops whole escape sequences (`ESCAPE_SEQUENCE`; a control
string ends at ESC or another introducer, so an unterminated run of them stays linear), then the
remaining C0/C1 controls, DEL and every format character (`DROPPED_CHAR`), and folds whitespace
runs, line breaks included, into one space, each step a regex replace; `describeArcGisError`
reads the envelope's parts only until the joined text is past its 500-character cut. The answers
the engine rewrites (the lone-surrogate repair `wellFormedEscapes`, the declared big integers of
`scanNumbers`) are built in a `TextBuilder` (errors.ts), so memory follows the text, not the
number of pieces. The areas are `cli` (usage errors, commander's messages, unexpected errors, the `--near` swap note), `api` (the API's answers and the notes on them: an error status, the ArcGIS `error` envelope on HTTP 200, a malformed answer — a `LadesaeulenParseError`: bad JSON, the wrong shape, an empty body, an unknown charset —, text replaced with U+FFFD (a WARN), truncated pages and group lists, the always-empty columns), `http` (the connection, the size-cap hint, the cleartext warning, one WARN per retry before it waits) and `output` (a failed write to stdout, an answer nested too deeply or too large to print: `The answer is nested too deeply to pretty-print; try --compact.` or `The answer is too large (more than 536870888 characters of JSON) to pretty-print.`, exit 1, from `renderJson` in `output.ts`; "try --compact" is added only when the compact form of that very answer prints (probed, not assumed from the Node version). `--compact` takes V8's fast path unless the answer holds a string or key of 64 Mi characters or more — on Node 26 that path aborts on a ~250 MB string, but it is also the only one that prints very deep nesting there; `holdsHugeString`, which decides, walks arrays by index and objects with `for…in`, iteratively and without an allocation per value). A failed write to stdout other than a closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR record of `ladesaeulen.output` (`Could not write to stdout: …`, exit 1); when stdout is a regular file (`> out.json`) every byte is written with `writeSync` in a loop (`stdoutWriter`), so a write cut short by a file-size limit or a full disk (EFBIG, ENOSPC) is that error too, never exit 0 with half the output, and the shim's last-resort `Unexpected error: …` an ERROR of `ladesaeulen.cli`, both in the format argv asks for and redacted like the run's log (`processLogger`), and so are Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`), WARN records of `ladesaeulen.cli`: the shim installs `installWarningLog`, which removes Node's default `warning` listener and logs `(node) <name>: <message>`. In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands inside the data. Code logs through `logOf(deps)` and never writes diagnostics
with `io.err` directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, used only for the records of a parse error: it takes the first
`--log-format`, the one `forbidRepeatedOptions` keeps, and skips the value of the
program's own value options, as commander does; a `preAction` hook then sets the format
commander parsed, so `--user-agent --log-format=jsonl` logs text),
so commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a
`(Did you mean …?)` line joined to it), the help it shows after one an INFO record per
line, and a run with options but no command an ERROR "missing command:
`ladesaeulen <subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps
testable. stdout carries data only. Conformance test P23 checks all of this, and its
body is shared across the *-cli repos.
