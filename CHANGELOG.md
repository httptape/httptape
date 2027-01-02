# Changelog

All notable changes to httptape are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- **Docker image built with Go 1.27**: the builder stage moves from
  `golang:1.26-alpine` to `golang:1.27-alpine`. The final image is still
  `scratch` running as UID 65534, so the base image's default user and
  entrypoint do not reach it. The `go` directive stays at 1.26 so
  embedders on the still-supported Go 1.26 are not forced to upgrade.

- **`testcontainers` submodule on testcontainers-go v0.44.0**: v0.44.0
  changed `wait.ForListeningPort` to take the port spec as a `string`.
  The submodule now passes it directly; `github.com/docker/go-connections`
  drops to an indirect dependency. The submodule's exported API is
  unchanged. Dependabot's CI did not catch the break because the root
  `go test ./...` skips the nested module; the Tests workflow now runs
  `go vet` there too.

- Dependency batch 2026-10-23 (examples and CI only, no change to the
  stdlib-only root module): ossf/scorecard-action 2.5.0,
  actions/upload-artifact 7.0.2, github/codeql-action/upload-sarif 4.39.0;
  Kotlin 2.4.20, Ktor 3.5.2, logback 1.6.3, Kotest 6.2.5, Gradle 9.7.1;
  Spring Boot 4.1.1, Spring AI 2.0.1, maven-compiler-plugin 3.16.0,
  Maven 3.9.16 (the regenerated `mvnw.cmd` diff is only LF to CRLF);
  Vite 8.2.1, React 19.2.8, ESLint 10.8.1 and related types in
  `ts-frontend-first`. The actions/setup-go, setup-node and setup-python
  v7 majors ship separately.

- **CI on actions/setup-go, setup-node and setup-python v7** (CI only):
  all three migrate to ESM and @actions/cache 6.x. Removed in v7:
  setup-python's `pip-install` input and setup-node's dummy
  `NODE_AUTH_TOKEN` export; neither is used here, and the inputs we pass
  (`go-version-file`, `node-version`, `cache`, `cache-dependency-path`,
  `python-version`) are unchanged. PR CI exercises setup-go and
  setup-node; setup-python (docs.yml) first runs on the merge to main and
  setup-go in release.yml on the next tag.

- **CI on actions/setup-java v6** (Examples workflow only): v6 migrates
  to ESM (documented as not user-facing), rejects invalid boolean input
  values, renames `jdkFile` to `jdk-file`, and caches Maven and Gradle
  wrapper distributions separately from the dependency cache. We pass
  only `distribution`, `java-version` and `cache`, all unchanged.
  Dependabot never opened this major; it was found by comparing `uses:`
  tags against the latest releases.

- Dependency batch 2026-10-27 (examples and CI only, no change to the
  stdlib-only root module): github/codeql-action/upload-sarif 4.39.1
  (pinned SHA checked against the tag); Kotlin 2.4.21, Ktor 3.6.0,
  kotlinx-serialization 1.12.0, logback 1.6.5, Kotest 6.2.6, Gradle 9.8.2
  (wrapper jar matches Gradle's published SHA-256; `gradlew.bat` is the
  upstream 9.8 template with its new safety-net preamble); Spring Boot
  4.1.2, Spring AI 2.0.2, Maven 3.10.0 (stricter model validation, the
  example builds clean); React 19.3.1, Vite 8.3.5, ESLint 10.13.0,
  typescript-eslint 8.72.0 and related types in `ts-frontend-first`.

- **Examples CI on Node 26** (CI and docs only): the Examples workflow
  still installed Node 20, which reached end of life on 2026-04-30, while
  the `ts-frontend-first` Dockerfile already runs `node:26-alpine` and the
  example depends on `@types/node` 26. CI now matches the image. The
  example's Vite 8 and ESLint 10 engine ranges accept Node 26;
  `npm ci && npm run build` passes locally on Node 26.8.2. The CI snippet
  in `examples/README.md` and the Compose sample in `docs/ui-first-dev.md`
  move from 20 to 26 as well. Dependabot did not flag this because
  `node-version` in a workflow matrix is not a tracked dependency.

- Dependency batch 2026-10-31 (examples only): logback 1.6.6 in
  `kotlin-ktor-koog` (an unmatched `}` in a config value is now an error;
  the example's single pattern is balanced) and typescript-eslint 8.72.1
  in `ts-frontend-first` (rule fixes only; its TypeScript peer range is
  still `<6.1.0`, so the TypeScript 7 ignore rule stays).
  Rejected: TypeScript 7.0.2 (#367). typescript-eslint still declares peer
  `typescript <6.1.0` and TS 7 has no stable compiler API, so `npm ci`
  fails; Dependabot now ignores `typescript >=7` for that example.

- Dependency batch 2026-11-01 (CI only): actions/checkout 7.0.1 in the
  SHA-pinned Scorecard workflow (pinned SHA checked against the tag).
  Fixes only: values passed to `git config --unset` are escaped and branch
  names trim only ASCII whitespace; `action.yml` and its inputs are
  unchanged. Dependabot never proposed it, though v7.0.1 shipped on
  2026-07-20; it was found by comparing the pinned SHA with the latest
  release. The other workflows use the floating `v7` tag and already run
  7.0.1.

- Dependency batch 2026-11-02 (examples only): Ktor 3.6.1 in
  `kotlin-ktor-koog` (bug fixes, including KTOR-10023 restoring
  `BadRequestException` for malformed paths that 3.6.0 dropped; the
  example uses none of the touched APIs directly) and `@types/node`
  26.6.6 in `ts-frontend-first`. Every floating action tag, the pinned
  action SHAs (codeql-action 4.39.1 checked against its tag), Gradle
  9.8.2, Maven 3.10.0 and the testcontainers-go direct dependency are
  already at their latest release.

- Dependency batch 2026-11-04 (examples and CI only, no change to the
  stdlib-only root module): github/codeql-action/upload-sarif 4.39.3
  (pinned SHA checked against the tag; `upload-sarif/action.yml` differs
  only in quoting, and the 2.27.4 bundle default does not apply since
  Scorecard produces the SARIF);
  ESLint 10.14.0 (rule fixes, requires minimatch 10.2.6),
  `@vitejs/plugin-react` 6.2.1 (new `refreshInclude`/`refreshExclude`
  options and wider peer ranges; the example calls `react()` with no
  options) and globals 17.14.0 in `ts-frontend-first`. `npm audit fix`
  also moves dev-only transitives (zod 4.6.7, browserslist 4.29.5,
  `@babel/core` 7.29.13, baseline-browser-mapping 2.11.35), clearing the
  two high findings. Rejected: `npm audit fix --force`, which would
  downgrade ESLint to 9 to silence the minimatch advisory
  (GHSA-g3hv-75wg-m249, moderate, lint tooling only). TypeScript stays
  on 6.0: typescript-eslint 8.72.1 still declares peer `<6.1.0`. Koog
  1.x, Spring Boot 4.2 and Spring AI 2.1 have only beta or RC releases.
  Stale version references in comments (`pom.xml` Spring Boot 4.0.5,
  `Dockerfile` metadata-action v5) no longer name a version.

- Dependency batch 2026-11-09 (examples and `testcontainers` submodule,
  no change to the stdlib-only root module): testcontainers-go 0.45.0 in
  `testcontainers`. Its breaking changes move client adapters out of the
  CockroachDB, Dex and Cosmos DB modules; the submodule uses only the
  core `GenericContainer`, bind mounts and `wait.ForListeningPort`, which
  are unchanged. Transitives follow upstream (moby client 0.6.2,
  x/crypto 0.58.0, `go.yaml.in/yaml/v3` replacing `gopkg.in/yaml.v3`);
  the `go` directive stays at 1.26.1. The `dockertest` integration tests
  need Docker and were not run locally; `go vet` and the unit tests pass.
  Vite 8.3.6 in `ts-frontend-first` (bug fixes only), resolving rolldown
  1.2.18. Every action tag and pinned action SHA is already at its latest
  release.

- Dependency batch 2026-11-16 (examples only, no change to the
  stdlib-only root module): Gradle 9.9.1 (wrapper jar matches Gradle's
  published SHA-256; the CI build logs no deprecation warnings),
  kotlinx-serialization 1.13.0 (reverts the 1.12.0 `JsonException`
  wrapping; the example never catches serializer exceptions) and
  Kotest 6.2.7 in `kotlin-ktor-koog`; Maven 3.10.1 in
  `java-spring-boot`; Vite 8.3.8, `@vitejs/plugin-react` 6.3.0
  (`reactCompilerPreset` worker fix, unused here) and typescript-eslint
  8.72.2 in `ts-frontend-first`. typescript-eslint 8.72.2 still declares
  peer TypeScript `<6.1.0`, so the TypeScript 7 ignore rule stays.
  Every action tag and pinned action SHA is already at its latest
  release.

- Dependency batch 2026-11-19 (CI only): ossf/scorecard-action 2.6.0
  (Scorecard 5.7.0; pinned SHA checked against the tag and matches
  upstream's own example). Released today, so Dependabot had not
  proposed it yet. The Scorecard workflow now sets the new
  `fail_on_publish_error: true`, so a rejected publish to
  api.scorecard.dev fails the run instead of leaving the README badge
  silently stale; network errors, 408, 429 and 5xx stay warnings. The
  SARIF upload steps run on `always()` so results are still kept when
  that happens. Upstream's new `cache-mode: none` workflow key is not
  adopted here: it is unrelated to this bump. Indirect `testcontainers`
  dependencies with newer versions are left to testcontainers-go. Every
  other action tag, Docker base image and direct Go dependency is
  already at its latest release.

- Dependency batch 2026-11-25 (examples and CI only, no change to the
  stdlib-only root module): Gradle 9.9.2 (security fixes; wrapper jar
  matches Gradle's published SHA-256, `gradlew` scripts not regenerated)
  and logback 1.6.8 (the changed `JsonEncoder` output is not used here)
  in `kotlin-ktor-koog`; Spring Boot 4.2.0, Spring AI 2.1.0 and Maven
  3.10.2 in `java-spring-boot`. Boot 4.2 deprecates `RestTemplate` and
  changes forwarded-header handling; the example builds its own
  `RestClient` and sets no forwarding properties. Spring AI 2.1 keeps
  `.stream().content()` and the `spring.ai.openai` properties as they
  were. ESLint 10.15.0 (minimatch 11 for CVE-2026-118764),
  typescript-eslint 8.73.0 (still peers TypeScript `<6.1.0`, so the
  TypeScript 7 ignore rule stays) and eslint-plugin-react-refresh 0.5.8
  in `ts-frontend-first`; github/codeql-action/upload-sarif 4.39.5
  (pinned SHA checked against the tag; only the default CodeQL bundle
  changes, which Scorecard does not use). The JVM example tests need
  Docker and ran in CI only. The example READMEs' stack tables, stale
  since Spring Boot 4.0.5 and Kotlin 2.3.20, match the builds again.

- Dependency batch 2026-12-01 (examples only, no change to the
  stdlib-only root module): Ktor 3.6.2 in `kotlin-ktor-koog` (bugfix and
  security release; it also reverts the kotlinx-datetime compat artifact
  3.6.0 pulled in), and the README stack table follows. In
  `ts-frontend-first`: Vite 8.4.0, typescript-eslint 8.74.0 (still peers
  TypeScript `<6.1.0`, so the TypeScript 7 ignore rule stays),
  @types/node 26.6.11 and @types/react 19.3.3. Vite 8.4 deprecates
  `css.devSourcemap` and `--configLoader=runner`; the example uses
  neither, and `npm ci && npm run build` passes locally. The Kotlin
  example needs the httptape-jvm snapshot and Docker, so it ran in CI
  only.

- Dependency batch 2026-12-07 (examples only, no change to the
  stdlib-only root module): Kotlin 2.5.0 and Gradle 9.9.3 in
  `kotlin-ktor-koog`, and the README stack table follows. Kotlin 2.5.0's
  changes are in the Analysis API, compiler and tooling dependencies; the
  example compiles with no new warnings in CI and its tests pass there.
  `./gradlew wrapper --gradle-version 9.9.3` leaves the wrapper jar and
  scripts unchanged. In `ts-frontend-first`: Vite 8.4.1,
  @vitejs/plugin-react 6.3.1 (fixes HMR under Vite 8.4's
  `server.fs.strict: 'extended'`, which the example does not set),
  ESLint 10.16.0 and globals 17.15.0. `npm ci && npm run build` passes
  locally on Node 26.8.2.

- Dependency batch 2026-12-14 (examples and CI only, no change to the
  stdlib-only root module): github/codeql-action/upload-sarif 4.39.6
  (no user-facing changes; pinned SHA checked against the tag); Gradle
  9.9.4 in `kotlin-ktor-koog` (wrapper jar matches Gradle's published
  SHA-256, which is unchanged since 9.9.1; the README stack table
  follows); Maven 3.10.3 in `java-spring-boot` (regression fixes,
  Resolver 2.0.27). In
  `ts-frontend-first`: Vite 8.4.2, typescript-eslint 8.75.0 (still peers
  TypeScript `<6.1.0`, so the TypeScript 7 ignore rule stays) and
  @types/node 26.6.12. `npm ci && npm run build` passes locally on Node
  26.8.2; the JVM examples were built in CI only. Every floating action
  tag and pinned action SHA is already at its latest release.

- Dependency batch 2026-12-16 (CI only): github/codeql-action/upload-sarif
  4.39.7 (pinned SHA checked against the tag). The release fixes
  GHSA-r4rr-x8p7-qv2x, a token exposure in `codeql-action/init`; the
  Scorecard workflow uses only `upload-sarif`, whose `action.yml` is
  unchanged, so it was not exposed. Released after the 2026-12-14 batch,
  so Dependabot had not proposed it yet. Every other action tag, pinned
  SHA, Docker base image and direct Go dependency is already at its
  latest release.

- Dependency batch 2026-12-20 (examples only, no change to the
  stdlib-only root module). In `kotlin-ktor-koog`: Ktor 3.6.3 (bug fixes,
  including SSE reconnection stopping when the collector is cancelled),
  logback 1.6.10 (Kryo encoder and decoder only, not used here) and
  Kotest 6.3.0. Kotest 6.3 changes the `config(...)` JVM signatures, so
  extensions built against 6.2 may need recompiling; the httptape-jvm SDK
  on main already builds against 6.3.0. Its concurrent execution is now
  multi-threaded, but the example's one spec runs sequentially. In
  `java-spring-boot`: Spring Boot 4.2.1 (gRPC reflection is now off by
  default; the example has no gRPC) and Spring AI 2.1.1. In
  `ts-frontend-first`: Vite 8.4.4, ESLint 10.17.0, typescript-eslint
  8.76.0 and @types/react 19.3.4; `npm audit fix` moves the dev-only
  cross-spawn to 7.1.2 (critical, Windows command injection) and
  minimatch to 11.0.19, leaving no findings. The README stack tables
  follow, including Testcontainers 2.0.5 from the SDK. The JVM examples
  need Docker and were built in CI only. Rejected: TypeScript 7.1.2
  (typescript-eslint 8.76.0 still peers `<6.1.0`, so the ignore rule
  stays) and Koog 1.4.0 (`koog-ktor` is published only as `1.4.0-beta`).
  Go 1.28 is still a release candidate.

- Dependency batch 2026-12-22 (examples only, no change to the
  stdlib-only root module): Vite 8.4.5 (mostly bug fixes),
  typescript-eslint 8.77.0 (its new rules are not enabled here; still
  peers TypeScript `<6.1.0`, so the TypeScript 7 ignore rule stays) and
  globals 17.15.1 (rebuild of 17.15.0, which shipped without its
  generated files) in `ts-frontend-first`. `npm ci && npm run build`
  passes locally and `npm audit` reports no findings. The Compose sample
  in `llms-full.txt` moves from Node 20 to 26, matching
  `docs/ui-first-dev.md`. Not bumped: mkdocs-material, still pinned to
  `9.5.*` in the docs workflow, because the docs build could not be
  verified in this run and no PR check covers it.

- Dependency batch 2026-12-30 (examples only, no change to the
  stdlib-only root module): Maven Wrapper 3.4.0 in `java-spring-boot`.
  `mvnw` now installs Maven through an embedded Java program instead of
  curl and unzip, so the first run needs a JDK rather than a JRE; the
  README already requires JDK 25 and the Dockerfile builds on
  `eclipse-temurin:25-jdk`. The removed wrapper types, properties and
  `MAVEN_CONFIG` are not used here. The installer source embedded in
  `mvnw` was checked against the upstream tag; the example was built in
  CI only. In `ts-frontend-first`: Vite 8.4.6 (bug fixes, rolldown
  1.6.0), `@vitejs/plugin-react` 6.4.0 (an opt-in React Compiler option,
  unused here) and typescript-eslint 8.79.0 (new rules are not enabled
  here). `npm audit fix` moves the dev-only minimatch to 11.0.31
  (GHSA-p9q2-3w37-w9wr, moderate), leaving no findings.
  `npm ci && npm run build` passes locally. TypeScript stays on 6.0:
  typescript-eslint 8.79.0 adds TypeScript 7.1 support but still declares
  peer `<6.1.0`. mkdocs-material stays on `9.5.*`: the docs build still
  could not be verified.

- Dependency batch 2026-12-31 (docs site only): mkdocs-material 9.5.50 to
  9.8.3, which fixes a DOM-based XSS in search suggestions (9.7.7); the
  site enables `search.suggest`. 9.8 needs Python 3.11, the workflow runs
  3.12. The site has no theme overrides and enables only the search and
  minify plugins, so the privacy plugin fix (9.8.2) does not apply.
  pymdown-extensions, previously unpinned, is pinned at 14.1. The docs
  were built in CI only. The versions move from an inline
  `pip install` to `.github/docs/requirements.txt`, which Dependabot now
  tracks, and the docs workflow runs `mkdocs build --strict` on pull
  requests without deploying. Material for MkDocs reaches end of life on
  2027-05-05. Every other direct dependency is at its latest usable
  release; TypeScript stays on 6.0 (typescript-eslint 8.79.0 still peers
  `<6.1.0`).

- Dependency batch 2027-01-02 (examples only, no change to the
  stdlib-only root module): Maven Wrapper 3.4.1 in `java-spring-boot`.
  The installer no longer follows redirects from HTTPS to HTTP, sends
  credentials only to the original scheme, host and port (or its HTTPS
  upgrade), and keeps passwords and signed query strings out of its
  output. `MAVEN_REPO_CENTRAL` now replaces the Maven Central URL when
  `MVNW_REPOURL` is unset; the example sets neither. The wrapper was
  regenerated with `maven-wrapper-plugin`, and the installer embedded in
  `mvnw` and `mvnw.cmd` matches the upstream tag. The example was built
  in CI only. Not bumped: TypeScript 7.1.2 (typescript-eslint 8.79.0
  still peers `<6.1.0`) and Koog (`koog-ktor` 1.x is still beta only).

## [0.14.0] - 2026-08-05

### Module path change (breaking -- first release under the new org)

v0.14.0 is the first tagged release published from the `httptape` GitHub
org. v0.13.1 and earlier were tagged under `VibeWarden`. The Go module
path, the `testcontainers` submodule path, and the container image
namespace all changed:

| | Before (≤ v0.13.1) | After (v0.14.0+) |
|---|---|---|
| Module path | `github.com/VibeWarden/httptape` | `github.com/httptape/httptape` |
| `testcontainers` submodule path | `github.com/VibeWarden/httptape/testcontainers` | `github.com/httptape/httptape/testcontainers` |
| Container image | `ghcr.io/vibewarden/httptape` | `ghcr.io/httptape/httptape` |

**Migration:** update `go.mod` (and the `testcontainers/go.mod` submodule,
if used) and every import site, then re-tidy:

```bash
grep -rl 'github.com/VibeWarden/httptape' --include='*.go' . go.mod | \
  xargs sed -i.bak 's#github.com/VibeWarden/httptape#github.com/httptape/httptape#g'
find . -name '*.bak' -delete
go mod tidy
```

(#249, #250)

### Added

- **Inbound TLS listener**: CLI commands `serve`, `record`, and `proxy`
  accept `--tls-listener-cert`/`--tls-listener-key` (explicit PEM cert)
  or `--tls-listener-auto` (self-signed cert at startup). The
  `--tls-listener-san` flag customizes SANs for auto-generated certs.
  `Server` remains a pure `http.Handler`; TLS is a listener concern. (#197)

- **`GenerateSelfSignedCert`**: Library function that produces an ECDSA
  P-256 self-signed certificate (24h validity, 1h NotBefore skew) for
  programmatic use in tests. Returns `*SelfSignedCert` with
  `TLSCertificate`, `CertPEM`, and SHA-256 `Fingerprint`. (#197)

- **`RecordedResp.ElapsedMS`**: records total response time in milliseconds
  for every HTTP interaction (non-SSE and SSE). Always-on, no opt-out.
  Pre-feature fixtures (missing or zero `elapsed_ms`) are backward
  compatible. (#240)

- **`ResponseTimingMode`** sealed interface with three constructors for
  opt-in replay delay based on recorded elapsed time:
  - `ResponseTimingInstant()` -- no delay (default, preserves pre-feature behavior)
  - `ResponseTimingRecorded()` -- replay with recorded elapsed time
  - `ResponseTimingAccelerated(factor)` -- scale recorded elapsed time by factor

- **`WithReplayTiming(mode)`**: ServerOption that applies replay timing
  delay. Composes additively with `WithDelay` / `metadata.delay`.
  Pre-feature fixtures incur no delay regardless of mode. (#240)

- **`WithCacheReplayTiming(mode)`**: CachingOption that applies replay
  timing delay on cache-hit responses. (#240)

- **`WithCacheLookupDisabled()`**: CachingOption that disables the cache
  hit path entirely. Every request is forwarded to upstream and recorded.
  Single-flight dedup, SSE tee, sanitization, and stale fallback remain
  active. Replaces the internal `neverMatcher` workaround used by Proxy. (#208)

- **Template helpers**: `{{now}}`, `{{uuid}}`, `{{randomHex}}`, `{{randomInt}}`,
  `{{counter}}`, and `{{faker.*}}` template expressions in response bodies and
  headers. Helpers support keyword arguments (e.g., `{{now format=unix}}`). (#196)

- **`PathPatternCriterion`**: Express-style path pattern matching with named
  segments (e.g., `/users/:id`). Captured path parameters are available in
  templates via `{{pathParam.NAME}}`. Score 3. (#196)

- **`{{pathParam.*}}` accessor**: resolves captured path segments from
  `PathPatternCriterion` in template expressions. (#196)

- **Nested template evaluation**: helper arguments can contain `{{...}}`
  expressions that are resolved before the helper runs (e.g.,
  `{{faker.name seed=user-{{pathParam.id}}}}`). (#196)

- **JSON-aware template resolution**: JSON response bodies are parsed,
  templates in string values are resolved, and the result is properly
  JSON-escaped and re-serialized. (#196)

- **`Server.ResetCounter`**: resets named or all template counters. (#196)

- **`ResolveTemplateBodySimple`**: backward-compatible wrapper for template
  resolution using only request data. (#196)

- **Synthesis mode**: exemplar tapes with URL patterns and template expressions
  generate responses for unmatched URLs. Opt-in via `WithSynthesis()` (library)
  or `--synthesize` (CLI). Exemplar tapes use `"exemplar": true` and
  `"url_pattern"` fields. Two-phase match: exact tapes first, exemplar fallback
  second. (#199, ADR-43)

- **Type coercion**: `| int`, `| float`, `| bool` coercion pipes in JSON
  template expressions convert resolved strings to native JSON types. Only
  effective in JSON response bodies of exemplar tapes. (#199)

- **`ValidateTape` / `ValidateExemplar`**: structural validation for tapes,
  including exemplar-specific constraints (url_pattern required, SSE not
  supported, mutual exclusivity with url). (#199)

- **Startup tape validation**: the CLI `serve` command validates all loaded
  tapes at startup. Invalid exemplar tapes produce a startup error. (#199)

- **Config support for `path_pattern`**: declarative `"type": "path_pattern"`
  criterion with `"pattern"` field. (#196)

- **`RedactQueryParams` / `FakeQueryParams`**: `SanitizeFunc` constructors
  that redact or deterministically fake URL query parameter values. Userinfo
  (`user:password@` in the authority) is always stripped, regardless of
  which parameter names are configured. `RedactQueryParams` defaults to
  `DefaultSensitiveQueryParams()` when called with no names; `FakeQueryParams`
  has no default -- called with no names, it fakes nothing (callers must pass
  explicit parameter names). Fail-closed: malformed percent-encoded query
  strings are replaced wholesale with `[REDACTED]` rather than passed through
  as cleartext. (#295)

- **`DefaultSensitiveQueryParams`**: returns a copy of the built-in list of
  query parameter names commonly carrying sensitive data (`api_key`,
  `access_token`, `token`, `secret`, `password`, `sig`, `signature`,
  `X-Amz-Signature`, `X-Goog-Signature`). (#295)

- **`--unsafe-raw` CLI flag**: `record` and `proxy` commands now apply safe
  default sanitization (redact default sensitive headers + query params) unless
  `--unsafe-raw` is passed. This flag disables all sanitization for callers who
  explicitly opt out. The previous behavior (no sanitization by default) is
  now opt-in. (#297)

- **`body_encoding: "base64"` field**: non-UTF-8 text bodies that cannot be
  stored as plain JSON strings are persisted as base64-encoded strings with an
  explicit `"body_encoding": "base64"` marker. Fixtures written before this
  change are unaffected (all-UTF-8 text bodies remain plain strings). (#303)

- **`redact_query` / `fake_query` config actions**: declarative JSON config
  `rules` now support `"action": "redact_query"` and `"action": "fake_query"`,
  mapping to `RedactQueryParams` / `FakeQueryParams`. The new `Rule.Params`
  field lists the URL query parameter names to sanitize. (#295)

### Security

- **CLI fail-closed sanitization**: `httptape record` and `httptape proxy` now
  default to redacting `DefaultSensitiveHeaders()` and `DefaultSensitiveQueryParams()`
  from every recorded tape. Raw recording requires an explicit `--unsafe-raw` flag.
  This eliminates the risk of committing API keys or session tokens to version
  control when using the CLI without a config file. (#297)

- **Matcher-only / empty-rules config fail-closed**: when `--config` is
  supplied but its `rules` array is empty or absent (e.g. a matcher-only
  config), `record` and `proxy` now layer in the safe default sanitization
  instead of proceeding with a no-op pipeline. A warning is printed to stderr
  naming the redacted headers and query params and disclosing that
  request/response bodies are not covered. The invocation proceeds; no error
  is returned. (`serve` is unaffected — it relies on matcher-only configs
  legitimately.) (#306)

- **Bundle import tar entry validation**: `ImportBundle` now rejects tar
  entries with absolute paths, backslashes, or `..` path-traversal segments
  before any entry is deserialized into a `Tape`. Defense in depth at the
  bundle-parsing trust boundary for untrusted archives. (#218, #228)

### Fixed

- **Single-flight key correctness**: the deduplication key for concurrent cache
  misses now includes the raw query string and a canonical SHA-256 hash of all
  request headers outside the hop-by-hop denylist. Previously, two requests
  with the same method, path, and body but different query parameters or headers
  could incorrectly share one upstream call and receive the same response.
  (ADR-47, #294)

- **SSE streams past upstream timeout**: `WithCacheUpstreamTimeout` previously
  bounded the entire SSE stream duration, killing long-lived streams. It now
  bounds only the header (time-to-first-byte) phase for SSE responses -- once
  headers arrive, the timer is disarmed and the stream runs for its natural
  lifetime. Buffered (non-SSE) responses are unaffected: the timeout still
  covers the full upstream interaction, headers and body. (#300)

- **Config schema for `redact_query` / `fake_query` actions**: `config.schema.json`
  now accepts `"redact_query"` and `"fake_query"` as sanitizer action types,
  matching `Config.Validate`. See also the stray-`params` rejection for
  legacy actions under Breaking Changes below. (#310)

- **Non-UTF-8 text bodies persisted correctly**: text-typed response bodies
  containing non-UTF-8 byte sequences (e.g. Latin-1 encoded text) now survive
  the record → persist → replay round-trip byte-identically. Previously they
  were silently corrupted by JSON encoding. (#303)

- **SIGINT drains pending recordings**: `httptape record` and `httptape proxy`
  now call `Recorder.Close()` before exiting on SIGINT, flushing any tapes
  buffered in the async channel. Previously, tapes in flight at shutdown time
  were silently dropped. (#304)

- **`WithOnError` fires on racing-drop path**: buffer-full drops and body
  truncation notices already invoked `WithOnError` from the `RoundTrip`
  goroutine. The one remaining silent path -- a tape dropped because
  `RoundTrip` lost a race against `Recorder.Close()` -- now also invokes
  `WithOnError`, so no tape drop is invisible to callers. (#304)

### Breaking Changes

- **`NewServer` signature change**: `NewServer(store Store, opts ...ServerOption)`
  now returns `(*Server, error)` instead of `*Server`. The constructor validates
  option values (e.g., error rate) after all options are applied and returns an
  error if any are invalid. Nil-store panics are retained (programming error
  convention). (#215, ADR-46)

- **`NewProxy` signature change**: `NewProxy(l1, l2 Store, opts ...ProxyOption)`
  now returns `(*Proxy, error)` instead of `*Proxy`. The constructor validates
  cross-option constraints (e.g., `WithProxyHealthEndpoint` requires
  `WithProxyUpstreamURL`) and returns an error instead of panicking. Nil-store
  panics are retained. (#215, ADR-46)

- **`SSETimingAccelerated` signature change**: `SSETimingAccelerated(factor float64)`
  now returns `(SSETimingMode, error)` instead of `SSETimingMode`. Returns an
  error when factor is <= 0 instead of panicking. (#215, ADR-46)

- **Legacy config actions now reject a stray `params` field**: `redact_headers`,
  `redact_body`, and `fake` rules that include a `params` field now fail
  `Config.Validate` (`"<action>" does not use "params"`) instead of silently
  accepting and ignoring it. A config file that previously loaded
  successfully with an errant `params` field on one of these actions will now
  fail to load; remove the stray field or move it to a `redact_query` /
  `fake_query` rule. (#310)

- **`ResolveTemplateBody` and `ResolveTemplateHeaders` signatures changed**:
  These now accept `*templateCtx` (unexported) instead of `*http.Request`.
  External callers should use `ResolveTemplateBodySimple` instead. Pre-1.0,
  acceptable. (#196)

- **Unknown template namespaces**: expressions like `{{state.counter}}` that
  were previously left as literal text are now replaced with empty string in
  lenient mode (error in strict mode). All supported expressions are now
  explicitly dispatched. (#196)

### Migration

All `NewServer` / `NewProxy` / `SSETimingAccelerated` changes are caught by
the Go compiler — no silent breakage. Update call sites as follows:

```go
// Before
srv := httptape.NewServer(store, opts...)

// After
srv, err := httptape.NewServer(store, opts...)
if err != nil {
    // handle error
}
```

The same pattern applies to `NewProxy` and `SSETimingAccelerated`. Behavior on
success is unchanged.

### Changed

- **decisions.md cleanup**: removed 17 ADRs that did not meet the tightened
  ADR bar (feature-applying, operational, or duplicating CLAUDE.md). Each
  removed ADR is replaced with a one-line stub preserving its heading anchor.
  Surviving ADRs are not renumbered. (#246)

- **decisions.md condense pass**: condensed 10 ADRs (6, 9, 10, 11, 18, 24,
  26, 28, 37, 39) from full design documents to 5-10 line decision+rationale
  summaries. Swept remaining stale `VibeWarden/httptape` org-path references
  (none found in surviving content; prose references to the VibeWarden parent
  project retained). (#246)

- **README/godoc attribution**: reframed VibeWarden mention in README and
  `doc.go` to "httptape originated at VibeWarden and is now a standalone
  project". Reflects post-spinout reality after the GitHub org migration.

- **CLAUDE.md Distribution row**: refreshed to reflect that the CLI and
  Docker image now ship; the "CLI is a future goal" note was stale.

## [0.13.1] - 2026-04-18

### Changed

- `Proxy` now composes `CachingTransport` internally, completing ADR-44
  Option B (deferred from v0.13.0 in PR #204). The L1 cache + fallback
  remain Proxy concerns; L2 cache + SSE tee + stale fallback are
  delegated to CachingTransport. **No observable behavior change for
  CLI users or Go embedders** -- all existing `ProxyOption` functions
  continue to work identically. Single-flight deduplication is now active
  in proxy mode. See #205.

### Fixed

- Documentation previously claimed "Proxy composes CachingTransport"
  as of v0.13.0; this is now actually true.

## [0.13.0] - 2026-04-18

### Added

- **CachingTransport**: New `http.RoundTripper` that provides transparent,
  store-backed caching. On cache hit, returns the recorded response without
  contacting upstream. On cache miss, forwards to upstream, records the
  response (with optional sanitization), and returns it. This is the library
  primitive for cache-through-upstream logic. (#202)
- `NewCachingTransport(upstream, store, opts...)` constructor with functional
  options pattern.
- `CachingOption` type with 10 option functions: `WithCacheMatcher`,
  `WithCacheSanitizer`, `WithCacheFilter`, `WithCacheSingleFlight`,
  `WithCacheMaxBodySize`, `WithCacheRoute`, `WithCacheOnError`,
  `WithCacheSSERecording`, `WithCacheUpstreamDownFallback`,
  `WithCacheUpstreamTimeout`.
- **Single-flight deduplication**: Concurrent identical cache misses share a
  single upstream call (stdlib-only implementation, no external dependencies).
- **Stale-fallback policy** (`WithCacheUpstreamDownFallback`): When upstream
  is unreachable and a cached tape exists, returns it with
  `X-Httptape-Stale: true` header. Opt-in, disabled by default. (#164)
- **Upstream timeout** (`WithCacheUpstreamTimeout`): Configurable deadline for
  upstream requests on cache miss. On timeout, the stale-fallback path is
  entered (if enabled).
- **SSE tee recording**: SSE responses on the miss path are streamed to the
  caller unchanged while events are accumulated and persisted. Partial
  disconnects (client close before upstream EOF) are detected and the
  partial tape is discarded.
- `docs/caching-transport.md`: Complete guide for CachingTransport.

## [0.12.0] - 2026-04-18

### Breaking Changes

- **Content-Type-driven body shape**: The `body` field in fixture JSON now uses
  Content-Type-aware serialization. JSON bodies (`application/json`, `+json` suffix)
  are stored as native JSON objects/arrays. Text bodies (`text/*`, `application/xml`)
  are stored as JSON strings. Binary bodies are stored as base64-encoded strings.
  Previously, all bodies used Go's default `[]byte` JSON encoding (base64).
- **Removed `BodyEncoding` type**: The `BodyEncoding` type, `BodyEncodingIdentity`
  and `BodyEncodingBase64` constants, and `body_encoding` field on `RecordedReq`
  and `RecordedResp` have been removed. The body encoding is now determined
  automatically from the Content-Type header.
- **Custom JSON marshaling**: `RecordedReq` and `RecordedResp` now implement
  `json.Marshaler` and `json.Unmarshaler` for Content-Type-aware body serialization.
  The `Body` field's JSON struct tag is now `json:"-"` (excluded from default marshaling).

### Added

- `media_type.go`: New `MediaType` struct and utilities (`ParseMediaType`,
  `ParseAccept`, `IsJSON`, `IsText`, `IsBinary`, `MatchesMediaRange`, `Specificity`)
  for Content-Type classification and RFC 7231 content negotiation.
- `ContentNegotiationCriterion` in `matcher.go`: Matches incoming requests to
  tapes based on the request's `Accept` header and the tape response's
  `Content-Type`. Enables multiple fixtures at the same path with different
  content types. Score: 3-5 (based on specificity).
- `"content_negotiation"` criterion type in config: Configurable via the
  declarative JSON config under `matcher.criteria`.
- `httptape migrate-fixtures` CLI subcommand: Migrates fixtures from v0.11
  format (base64 bodies with `body_encoding`) to v0.12 format (Content-Type-aware
  body shape). Supports `--recursive` flag for nested directories.

### Migration

Run the migration tool on all fixture directories before upgrading:

```bash
httptape migrate-fixtures --recursive ./fixtures
```

The tool is idempotent and safe to run multiple times. It skips non-tape
JSON files and reports a summary of migrated/skipped/errored files.
