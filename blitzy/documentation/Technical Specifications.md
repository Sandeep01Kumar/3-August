# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

This document specifies `hello_world` version `1.0.0`: a four-file, zero-dependency Node.js project whose entire runtime artifact is a loopback-bound HTTP server that answers every request with the same fourteen-byte greeting. The repository holds `server.js` (the only executable source), `package.json` (the npm manifest), `package-lock.json` (the lockfile) and `README.md` (a two-line notice). There is no other source, test, configuration, build or deployment file in the tree.

### 1.1.1 Project Overview

`server.js` creates a single `http.Server` from Node's built-in `http` module, binds it to `127.0.0.1:3000`, and replies to every request — regardless of method, path, headers or body — with status `200`, `Content-Type: text/plain`, and the literal body `'Hello, World!\n'` [server.js:1-14]. The manifest describes the same artifact as `hello_world` version `1.0.0` under the MIT license, and declares no dependencies of any kind [package.json:1-11].

| Attribute | Value | Source |
|---|---|---|
| Package name / version | `hello_world` / `1.0.0` | [package.json:2-3] |
| Declared description | `Hello world in Node.js` | [package.json:4] |
| License / author | `MIT` / `hxu` | [package.json:9-10] |
| Repository label in README | `hao-backprop-test` — "test project for backprop integration. Do not touch!" | [README.md:1-2] |
| Executable source | `server.js`, 14 lines (11 non-blank) | [server.js:1-14] |
| Listen address | `127.0.0.1`, port `3000` | [server.js:3-4] |
| Response contract | `200`, `text/plain`, `Hello, World!\n` (14 bytes) | [server.js:7-9] |
| Third-party dependencies | none; lockfile carries only the root package record | [package-lock.json:6-12] |

The artifact is one commit deep: commit `5313c12` ("Add files via upload") introduced all four files as 40 added lines and is the only content commit in the working tree's history. Three different names describe the same project — `hello_world` in the manifest, `hao-backprop-test` as the README heading, and `3-August` in the Git remote URL (`https://github.com/Sandeep01Kumar/3-August.git`) — so the manifest name is the authoritative identifier and the others are container or fixture labels.

### 1.1.2 Core Business Problem

The repository states no business domain. It contains no domain nouns beyond the greeting literal, no user or account model, no persistence, and no outbound call; the only statement of intent anywhere in the tree is the README sentence "test project for backprop integration. Do not touch!" [README.md:2]. Read together with the code, that sentence identifies the problem the artifact solves: an integration pipeline needs a target whose behaviour is perfectly repeatable and free of setup cost, so that a pass or failure in the pipeline can be attributed to the pipeline itself rather than to the target.

Each property a fixture of that kind needs is met by a specific, observable feature of the code:

| Fixture requirement | How the code satisfies it | Evidence |
|---|---|---|
| Byte-identical output on every call | One constant literal is written; the `req` argument is never read, so method, path, query and headers cannot influence the reply | [server.js:6-10] |
| No installation or supply-chain surface | No `dependencies`, `devDependencies` or `engines` field; the lockfile's `packages` map holds one key, `""`, with no `resolved` or `integrity` entry | [package.json:1-11], [package-lock.json:6-12] |
| Safe coexistence with other work on the same machine | The listener binds loopback only, so the service is unreachable from any other host | [server.js:3-4], [server.js:12] |
| Obvious signal that this is not a real service | `npm test` runs the unmodified npm-init placeholder and exits `1`; the README warns "Do not touch!" | [package.json:7], [README.md:2] |
| No side effects to clean up between runs | No filesystem, database or network client is required; the only state is three module-level constants and the server handle | [server.js:1-14] |

### 1.1.3 Stakeholders and Users

The system has no remote users, no identity concept and no authorization layer: every request arriving on the loopback socket is answered identically. Its stakeholders are therefore the people and processes that run or depend on it locally.

| Stakeholder or user | Relationship to the system | Evidence |
|---|---|---|
| Maintainers of the "backprop" integration under test | Consume this repository as a disposable integration fixture, which is the only stated purpose of the project | [README.md:2] |
| Local HTTP clients and harnesses | Sole runtime consumers: any verb on any path is served the same `200` response, so the caller needs no routing knowledge | [server.js:6-10]; verified by `GET /` and `POST /nonexistent` returning identical responses |
| The operator on the host machine | Starts the process with `node server.js` (and, as observed, `npm start`, which falls back to that command) and reads the single readiness line as proof of a live listener | [server.js:12-14] |
| Repository owner and package author | Owns the checkout and commits; the manifest declares author `hxu`, and the initial commit `5313c12` was authored by `Sandeep01Kumar` | [package.json:9], Git history |

No other party is a supported stakeholder: the loopback bind in [server.js:3] excludes remote consumers, and the absence of any deployment, packaging or publishing configuration leaves no delivery channel to external users.

### 1.1.4 Business Impact and Value Proposition

The value of this repository is confined to integration-test enablement. It delivers a repeatable oracle — one request in, one fixed response out — at the cost of a single command and zero installed packages, and it cannot disturb the rest of the host because it speaks only on loopback and writes nothing.

| Value delivered | Mechanism | Evidence |
|---|---|---|
| Repeatable oracle for an integration pipeline | Every request receives the same status, content type and fourteen-byte body | [server.js:7-9]; observed for `GET /` and `POST /nonexistent` |
| Zero install cost and zero supply-chain exposure | Empty dependency graph; `npm ls` reports `hello_world@1.0.0` with an empty tree | [package.json:1-11], [package-lock.json:6-12] |
| Immediate, unambiguous readiness | The listen callback logs `Server running at http://127.0.0.1:3000/` exactly once | [server.js:12-14] |
| Contained blast radius | Loopback-only bind; no filesystem, database or outbound network use | [server.js:1-14] |

The impact is bounded by what the repository does not contain. There is no automated regression gate (`npm test` prints `Error: no test specified` and exits `1` [package.json:7]), no configuration surface (`hostname` and `port` are constants [server.js:3-4]), no application-level error handling or shutdown hook, and no telemetry beyond the one startup line [server.js:13]. Consequently the project generates no revenue path, serves no end-user population, and defines no SLA, capacity target or metric; its return is the confidence a downstream integration run gains from a target that cannot vary between runs.


## 1.2 System Overview

The system is a single Node.js process that opens one TCP listener on the loopback interface and answers every HTTP request with a fixed payload. Four files describe it completely: `server.js` carries all behaviour, `package.json` and `package-lock.json` describe packaging without declaring any dependency, and `README.md` records the project's fixture role.

### 1.2.1 Project Context

**Business context and market positioning.** The project is not a market-facing product and the repository asserts no market role for it. Its metadata positions it as sample code: the manifest description is `Hello world in Node.js`, the license is MIT, and there is no `repository`, `homepage`, `keywords` or `private` field [package.json:1-11]. Its identity is documented differently in three places — `hello_world` in the manifest, `hao-backprop-test` in the README heading [README.md:1], and `3-August` in the Git remote — and the README's own framing is that of an off-limits integration fixture ("Do not touch!") [README.md:2]. Any downstream work should treat the manifest name and version as canonical and the other labels as container or fixture names.

**Current system limitations.** The project replaces no earlier system; it is a new, one-commit artifact. Its limitations are the gaps that any consumer of the fixture would meet:

| Limitation | Consequence | Evidence |
|---|---|---|
| No automated test exists; `test` is the npm-init placeholder that exits `1` | No regression gate protects the response contract, so drift could go undetected | [package.json:7] |
| `main` points at `index.js`, which is absent from the tree | The package cannot be loaded as a library; `server.js` is executed only for its side effect of listening | [package.json:5], [server.js:1-14] |
| Address and port are hardcoded constants, with no environment or file override | A second instance, or any other port, requires editing the source | [server.js:3-4] |
| No `server.on('error')` handler and no signal handlers | A bind failure has no application-level handling, and termination depends entirely on the runtime's default behaviour | [server.js:1-14] |
| No request logging, metrics or tracing | Nothing about served traffic is observable after startup | [server.js:13] |
| No build, container, CI or deployment descriptor in the tree | The project runs only from a source checkout on the host | root file inventory: `README.md`, `package-lock.json`, `package.json`, `server.js` |

**Integration with the existing enterprise landscape.** The sole integration surface is the loopback TCP socket on port `3000`, carrying HTTP/1.1 through Node's built-in `http` module; the observed responses advertise `Connection: keep-alive` with `Keep-Alive: timeout=5`, the runtime defaults. `server.js` requires nothing but `http` [server.js:1], so there is no database, message broker, cache, identity provider, secret store or telemetry sink in the design. The project runs on the host's Node.js runtime — `v22.23.5` with npm `11.21.3` in the environment inspected — and, because the manifest declares no `engines` field, it constrains no runtime version of its own.

### 1.2.2 High-Level Description

**Primary system capabilities.** Everything the system does is listed below; no capability exists outside these rows.

| Capability | Behaviour | Evidence |
|---|---|---|
| Fixed-response HTTP endpoint | Any method on any path returns `200`, `Content-Type: text/plain`, body `Hello, World!\n` (14 bytes); `req` is never read | [server.js:6-10]; observed for `GET /` and `POST /nonexistent` |
| Loopback-only listener on a fixed port | Binds `127.0.0.1:3000`, so only local clients can connect | [server.js:3-4], [server.js:12] |
| Startup readiness signal | The listen callback writes one line, `Server running at http://127.0.0.1:3000/`, to standard output | [server.js:12-14] |
| HTTP/1.1 connection reuse | Persistent connections are served by the runtime defaults; the handler sends one complete response per request | [server.js:7-9]; observed keep-alive headers |
| Dependency-free, lockfile-pinned packaging | No dependency is declared and none is locked; `npm install` resolves nothing from the network | [package.json:1-11], [package-lock.json:6-12] |
| Launch without a declared start script | `npm start` succeeds because npm falls back to `node server.js` when `server.js` exists, even though no `start` script is declared | [package.json:6-8]; observed |

**Major system components.** The four files divide cleanly into one runtime component and three supporting artifacts.

| Component | Role | Evidence |
|---|---|---|
| `server.js` | The entire runtime: creates the server, defines the inline handler, binds the listener, logs readiness | [server.js:1-14] |
| `package.json` | Manifest: name, version, description, `main`, `test` script, author, license | [package.json:1-11] |
| `package-lock.json` | Lockfile (`lockfileVersion: 3`) restating the root package and locking no dependency | [package-lock.json:1-13] |
| `README.md` | Two-line notice naming the project and declaring it a backprop integration fixture that must not be touched | [README.md:1-2] |

**Core technical approach.** `server.js` uses CommonJS `require` of the built-in `http` module, two module-level `const` values for the address, and one `http.createServer` call whose handler sets `res.statusCode`, sets a single header, and completes the response with one `res.end` write [server.js:1-10]. There is no router, middleware chain, framework, template, asynchronous work or shared mutable state: the handler is a synchronous three-statement function, so latency is a single write to the socket and behaviour cannot vary with input.

```mermaid
flowchart LR
    subgraph Host["Local host"]
        Client["HTTP client or integration harness"]
        subgraph NodeProc["Node.js process: node server.js"]
            Listener["http.Server listening on 127.0.0.1:3000"]
            Ready["console.log readiness line"]
            Handler["Inline handler: statusCode 200, Content-Type text/plain"]
            Body["res.end fixed 14-byte literal"]
        end
    end
    Client -->|"TCP + HTTP/1.1 on loopback:3000"| Listener
    Listener --> Handler
    Handler --> Body
    Body -->|"200 / text/plain / 14 bytes"| Client
    Listener --> Ready
```

### 1.2.3 Success Criteria

The repository defines no KPI, no SLO and no threshold: none of the four files contains a metric, target or assertion. Success is therefore defined by the observable contract the code implements, and each item below is checkable with a single command.

| Measurable objective | Verification | Observed result |
|---|---|---|
| Every request is answered with `200` and `text/plain` | `curl -D - http://127.0.0.1:3000/` and the same with `-X POST /nonexistent` | Both returned `HTTP/1.1 200 OK` with `Content-Type: text/plain` [server.js:7-8] |
| The body is exactly `Hello, World!\n` | `Content-Length` and byte comparison of the reply | `Content-Length: 14`, body byte-identical to the source literal [server.js:9] |
| The listener is reachable only from the local machine | Inspect the bind arguments; attempt an off-host connection | `127.0.0.1` and `3000` [server.js:3-4], [server.js:12] |
| Readiness is signalled once at startup | Run the process and read standard output | Exactly one line: `Server running at http://127.0.0.1:3000/` [server.js:13] |
| No third-party package is installed | `npm ls` | `hello_world@1.0.0` with an empty dependency tree [package-lock.json:6-12] |
| An automated regression gate protects the contract | `npm test` | **Not met**: prints `Error: no test specified` and exits `1` [package.json:7] |

**Critical success factors.** Four properties determine whether the fixture is usable; three hold today and one does not.

| Critical success factor | Why it matters | Current state |
|---|---|---|
| Determinism of the response bytes | A pipeline cannot use the target as an oracle if its output can vary | Held — one literal, `req` ignored [server.js:6-10] |
| Agreement on address and port between server and caller | A hardcoded listener must match what the calling harness dials | Held — `127.0.0.1:3000`, no override surface [server.js:3-4] |
| Zero install footprint | Keeps setup to a checkout and keeps the fixture immune to dependency churn | Held — no dependencies declared or locked [package.json:1-11] |
| Repeatability under automated checks | Manual requests do not defend the contract between runs | Not held — placeholder `test` script only [package.json:7] |

**Key performance indicators.** None are defined. The only non-functional behaviours the repository exhibits are the startup line [server.js:13] and the runtime's HTTP/1.1 keep-alive defaults, observed as `Connection: keep-alive` and `Keep-Alive: timeout=5`; neither is asserted, measured or documented by the project, and no throughput, latency, availability or error-rate target appears anywhere in the tree.


## 1.3 Scope

Scope is drawn from what the four tracked files implement. Anything the tree does not contain is out of scope by evidence rather than by choice, and the README's instruction not to modify the checkout bounds implementation work here as well [README.md:2].

### 1.3.1 In-Scope

**Core features and functionalities.** The must-have capability set is small and fully enumerated below; each row corresponds to code or a manifest entry that exists today.

| Feature | What it does | Evidence |
|---|---|---|
| Fixed-response HTTP endpoint | Answers every request with `200`, `text/plain` and the 14-byte body `Hello, World!\n`, ignoring method, path, headers and body | [server.js:6-10] |
| Loopback-only listener on a fixed port | Binds `127.0.0.1:3000`, making the service local-only and single-instance per host | [server.js:3-4], [server.js:12] |
| Startup readiness signal | Logs `Server running at http://127.0.0.1:3000/` once the listener is bound | [server.js:12-14] |
| Dependency-free package manifest and lockfile | Declares name, version, description, `main`, `test` script, author and license; locks no dependency | [package.json:1-11], [package-lock.json:6-12] |
| Fixture identification | The README names the project and states its purpose and the "Do not touch!" constraint | [README.md:1-2] |

**Primary user workflow.** There is exactly one supported end-to-end path.

1. Start the process on the host: `node server.js`, or `npm start`, which npm resolves to the same command because no `start` script is declared [package.json:6-8].
2. Read the single readiness line from standard output to confirm the listener is bound [server.js:13].
3. Issue any HTTP request to `http://127.0.0.1:3000/`; any path and any verb receive the same `200` plain-text greeting [server.js:6-10].
4. Stop the process with an operating-system signal; the process exits on the runtime default, with no shutdown message because no handler is registered [server.js:1-14].

**Essential integrations.** The system has three integrations and no others: the host's Node.js runtime, which supplies the built-in `http` module [server.js:1]; the npm CLI, which reads the manifest and lockfile [package.json:1-11], [package-lock.json:1-13]; and the local HTTP client or integration harness that dials loopback port `3000`.

**Key technical requirements.** These are the concrete constraints a conforming implementation must satisfy.

| Requirement | Value | Evidence |
|---|---|---|
| Runtime | Node.js using the built-in `http` module and CommonJS `require`; observed on `v22.23.5`, with no `engines` constraint declared | [server.js:1], [package.json:1-11] |
| Transport and address | HTTP/1.1 over TCP on `127.0.0.1`, port `3000`; no TLS | [server.js:3-4], [server.js:12] |
| Response contract | Status `200`, header `Content-Type: text/plain`, body `Hello, World!\n` with `Content-Length: 14` | [server.js:7-9] |
| State and dependencies | No persistence, no external service, no third-party package, `lockfileVersion: 3` | [server.js:1-14], [package-lock.json:4-12] |

**Implementation boundaries.** The boundaries below define what the system is and what population it can serve.

| Boundary | Limit | Evidence |
|---|---|---|
| System boundary | One OS process and one listening socket; no child processes, no background workers, no external storage | [server.js:1-14] |
| User groups covered | Any client on the same host, unauthenticated and unaccounted for; no remote users | [server.js:3], [server.js:12] |
| Geographic and market coverage | None — the service is unreachable from any other machine | [server.js:3] |
| Data domains included | One static response literal; request data is never read, so no input is captured, stored or echoed | [server.js:6-10] |

### 1.3.2 Out-of-Scope

**Explicitly excluded features and capabilities.** Every exclusion below follows from the absence of the corresponding code or manifest entry.

| Excluded capability | Why it is excluded | Evidence |
|---|---|---|
| Path routing, method semantics, redirects, URL parameters | The handler never reads `req`; all paths and verbs are indistinguishable | [server.js:6-10] |
| Status codes other than `200`; error, 404 or 500 responses | Only `statusCode = 200` is ever assigned | [server.js:7] |
| Request-body, query-string and header parsing; uploads and downloads | No request data is accessed anywhere | [server.js:6-10] |
| Response headers beyond `Content-Type`; cookies, CORS, caching, compression | A single `setHeader` call exists | [server.js:8] |
| HTTPS/TLS, certificates, mutual TLS | Plain `http` module, no TLS options | [server.js:1], [server.js:12] |
| Authentication, authorization, sessions, rate limiting | No identity or gate concept in the source | [server.js:1-14] |
| Configuration and environment overrides | Address and port are `const` values | [server.js:3-4] |
| Observability beyond one startup line; health or metrics endpoints | One `console.log`; no metrics or HTTP diagnostics endpoint | [server.js:13] |
| Graceful shutdown, signal handling, bind-failure handling | No `server.on('error')` or process-signal listener | [server.js:1-14] |
| Persistence, databases, caches, message brokers, outbound calls | Nothing beyond `http` is required | [server.js:1] |
| Automated tests and coverage | `test` script is the npm-init placeholder that exits `1`; no test file, framework or fixture exists | [package.json:7] |
| Build, bundling, containers, CI/CD, deployment descriptors | No such file exists in the tree | root inventory: `README.md`, `package-lock.json`, `package.json`, `server.js` |
| Third-party dependency management | No dependency is declared or locked | [package.json:1-11], [package-lock.json:6-12] |

**Future phase considerations.** The repository records no roadmap, TODO, backlog or issue reference, and its README instructs that the checkout not be modified [README.md:2]. The observable gaps that a later phase would have to close are the placeholder `test` script [package.json:7], the `main` field pointing at an absent `index.js` [package.json:5], the hardcoded address and port [server.js:3-4], and the missing error and shutdown handling [server.js:1-14]. No such phase is planned or described in the tree.

**Integration points not covered.** Each of the following is absent by construction, so no interface exists to integrate against.

| Integration point | Status | Evidence |
|---|---|---|
| Outbound HTTP, RPC or webhook calls | Not present | [server.js:1] |
| Database, cache or message broker | Not present | [server.js:1-14] |
| Enterprise identity provider or directory | Not present; every local request is equally trusted | [server.js:6-10] |
| Metrics, logging or tracing backend | Not present; output is one startup line to standard output | [server.js:13] |
| Non-loopback network exposure or reverse proxy | Not present; the bind address is `127.0.0.1` | [server.js:3], [server.js:12] |
| npm registry publishing and packaging metadata | Undefined: no `repository`, `homepage`, `files`, `bin`, `private` or `engines` field | [package.json:1-11] |

**Unsupported use cases.** Serving production or multi-tenant traffic; acting as a static file server; exposing programmatic health, readiness or metrics endpoints; running on a different port or address without a source edit; being consumed as a library through `require('hello_world')`, since `main` names a file that does not exist [package.json:5]; serving differing content per route, client or method; and any capacity or latency commitment, because the repository defines no performance target.


## 1.4 References

Every claim in this section rests on the four tracked files of the repository root, the Git metadata of the checkout, or first-hand execution of the server on the host runtime.

- `README.md` — project title `hao-backprop-test` and the statement "test project for backprop integration. Do not touch!" [README.md:1-2]; the only record of the project's purpose and its modification constraint.
- `package.json` — package name `hello_world`, version `1.0.0`, description, `main: "index.js"`, the placeholder `test` script that exits `1`, author `hxu`, MIT license, and the absence of any dependency or `engines` field [package.json:1-11].
- `package-lock.json` — `lockfileVersion: 3`, a single root package record, and no locked dependency, `resolved` URL or `integrity` hash [package-lock.json:1-13].
- `server.js` — the complete runtime: `http` require, `127.0.0.1` and `3000` constants, the inline handler returning `200` / `text/plain` / `Hello, World!\n`, and the readiness log [server.js:1-14].
- Repository root (`""`) — confirms the tree holds exactly these four files and no folder, so the component inventory is exhaustive.
- `.git/` — commit `5313c12` ("Add files via upload", authored by `Sandeep01Kumar`) introducing all four files as 40 added lines, and the remote URL `https://github.com/Sandeep01Kumar/3-August.git`.

Observed runtime behaviour, gathered by executing the project rather than by reading it: on Node.js `v22.23.5` with npm `11.21.3`, `node server.js` printed `Server running at http://127.0.0.1:3000/` once; `GET /` and `POST /nonexistent` both returned `HTTP/1.1 200 OK` with `Content-Type: text/plain`, `Content-Length: 14`, `Connection: keep-alive` and `Keep-Alive: timeout=5`; `npm test` printed `Error: no test specified` and exited `1`; `npm ls` reported an empty dependency tree; `npm start` fell back to `node server.js`; and the process exited on termination without logging a shutdown message.

No external or web source was consulted; every statement is grounded in the repository and the observations above.


# 2. Product Requirements

## 2.1 Feature Catalog

The catalog holds five features. Each is implemented in the four tracked files — `server.js` (14 lines), `package.json` (11 lines), `package-lock.json` (13 lines) and `README.md` (2 lines) — so the catalog is exhaustive for the checkout and contains no planned, proposed or partially built work. Capabilities the tree does not implement are enumerated once in §1.3.2 and are deliberately not restated here as features, because a requirement cannot be written for behaviour no file performs.

### 2.1.1 Catalog Summary

| ID | Feature name | Category | Priority / Status |
|---|---|---|---|
| F-001 | Fixed-Response HTTP Endpoint | Core HTTP service | Critical / Completed |
| F-002 | Loopback-Only Listener on a Fixed Port | Networking and binding | Critical / Completed |
| F-003 | Process Launch and Readiness Signal | Operations and observability | High / Completed |
| F-004 | Dependency-Free Package Manifest and Lockfile | Packaging and supply chain | High / Completed |
| F-005 | Fixture Identification Notice | Documentation and governance | Low / Completed |

Two features are `Critical` because removing either one destroys the artifact's only purpose: without F-001 there is no fixed answer to test against, and without F-002 the service cannot be reached at the address any caller expects. F-003 and F-004 are `High` because the fixture still functions without them, but setup and diagnosis degrade. F-005 is `Low` because it carries no runtime behaviour.

`Status` is reported as `Completed` for all five because the implementing statements exist in the checkout, which is a single commit — `5313c12`, "Add files via upload", 40 insertions across the four files. The repository records no approval gate, backlog, release process or version history beyond that commit, so no feature carries `Proposed`, `Approved` or `In Development`; assigning those statuses would describe a process the tree does not have.

### 2.1.2 F-001 Fixed-Response HTTP Endpoint

| Attribute | Value |
|---|---|
| Unique ID | F-001 |
| Feature name | Fixed-Response HTTP Endpoint |
| Category | Core HTTP service |
| Priority / Status | Critical / Completed |
| Primary evidence | [server.js:6-10] — `http.createServer` with an inline `(req, res)` handler |

**Overview.** The sole behaviour of the system. Every request the process accepts is answered with status `200`, the header `Content-Type: text/plain`, and the 14-byte body `Hello, World!\n`. The handler consists of exactly three statements and the `req` argument is never read, so method, path, query string, headers and body cannot influence the reply [server.js:6-10].

**Business value.** This is the oracle the "backprop" integration pipeline measures against [README.md:2]. Because the answer is a single constant, a pass or failure in a downstream run can be attributed to the pipeline rather than to the target, which is the only value the repository was created to deliver.

**User benefits.** A harness needs no route knowledge: any verb on any path is served identically, verified by `GET /`, `POST /nonexistent?q=1` with a request body, and `DELETE /a/b/c` with a custom header all returning byte-identical responses. Assertions stay short because there is one expected value, and no request fixture has to be maintained.

**Technical context.** One `res.statusCode` assignment, one `res.setHeader` call and one `res.end` write form the whole handler [server.js:7-9]. There is no router, middleware chain, framework, asynchronous work, branch or shared mutable state, so the response is produced synchronously and determinism is structural rather than enforced by testing. The runtime adds `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5` and `Content-Length: 14` itself.

| Dependency type | Item | Status |
|---|---|---|
| Prerequisite feature | F-002 — a bound listening socket is required before any request can arrive | Satisfied [server.js:12] |
| System dependency | Node.js runtime supplying the built-in `http` module, loaded by CommonJS `require` | Satisfied; no `engines` field constrains the version [package.json:1-11] |
| External dependency | None — no third-party package is declared or locked | Satisfied by construction [package-lock.json:6-12] |
| Integration requirement | An HTTP/1.1 client on the same host dialling `127.0.0.1:3000` | Supplied by the caller, not by the repository |

### 2.1.3 F-002 Loopback-Only Listener on a Fixed Port

| Attribute | Value |
|---|---|
| Unique ID | F-002 |
| Feature name | Loopback-Only Listener on a Fixed Port |
| Category | Networking and binding |
| Priority / Status | Critical / Completed |
| Primary evidence | [server.js:3-4] — `hostname = '127.0.0.1'`, `port = 3000`; [server.js:12] — `server.listen(port, hostname, ...)` |

**Overview.** The process opens one TCP listener bound to the IPv4 loopback address on port `3000`. Both values are module-level `const` declarations, so no environment variable, argument or configuration file can change them [server.js:3-4]. A connection attempt to the host's non-loopback address fails at the TCP layer, confirmed by a refused connection to `100.64.48.16:3000` while `127.0.0.1:3000` answered normally.

**Business value.** Containment. The fixture coexists with whatever else runs on the machine without exposing an unauthenticated service to the network, and the address a harness must dial is fixed and knowable without reading runtime state.

**User benefits.** The operator never configures an address, and the harness never discovers one; both sides hardcode `http://127.0.0.1:3000/`. Because the bind is loopback-only, no firewall rule or credential is needed to keep the service private.

**Technical context.** Only one instance can run per host, and the code offers no handling for that collision: a second `node server.js` raises an unhandled `error` event on the server object — `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` — and the process exits with code `1`, because no `server.on('error')` listener exists anywhere in the file. The single-instance limit and the loud failure are consequences of the same missing code.

| Dependency type | Item | Status |
|---|---|---|
| Prerequisite feature | None — this is the first statement with side effects at runtime | — |
| System dependency | Node.js `net`/`http` listen capability; loopback interface present; OS permission to bind port `3000` | Satisfied; port `3000` is above the privileged range |
| External dependency | None | — |
| Integration requirement | Callers must agree on `127.0.0.1:3000`; nothing in the tree publishes or negotiates it | Documented at [server.js:3-4] and [server.js:13] only |

### 2.1.4 F-003 Process Launch and Readiness Signal

| Attribute | Value |
|---|---|
| Unique ID | F-003 |
| Feature name | Process Launch and Readiness Signal |
| Category | Operations and observability |
| Priority / Status | High / Completed |
| Primary evidence | [server.js:12-14] — `server.listen(port, hostname, () => { console.log(...) })`; [package.json:6-8] |

**Overview.** The system starts by executing the single entry-point file; there is no build, no compilation, no install step required by the code, and no declared start script. The listen callback writes exactly one line to standard output, `Server running at http://127.0.0.1:3000/`, built from the two address constants with a template literal [server.js:13]. Because the callback fires only after the socket is bound, the line is a true readiness signal.

**Business value.** A pipeline can detect readiness by reading one predictable line rather than by polling the port, and a human can confirm the fixture is live from a single line of output. Startup cost is one process launch, which keeps integration runs fast and their logs small.

**User benefits.** Two launch paths work unchanged: `node server.js` directly, and `npm start`, which succeeds even though no `start` script is declared because npm falls back to running `server.js` when that file exists at the package root. Output is one line, so a harness can match it literally without parsing.

**Technical context.** `console.log` is the only output statement in the repository; there is no request logging, no metric, no health endpoint and no shutdown message. Terminating the process with `SIGTERM` ends it without printing anything further, since no signal handler is registered. Readiness and liveness are therefore the same observable: process alive and socket bound.

| Dependency type | Item | Status |
|---|---|---|
| Prerequisite feature | F-002 — the callback runs only after a successful bind | Satisfied [server.js:12] |
| System dependency | Node.js runtime; the npm CLI, required only on the `npm start` path | Satisfied; npm `11.21.3` observed |
| External dependency | None — output goes to the process's own standard output | — |
| Integration requirement | The supervisor or harness reads standard output; no socket, file or log sink is offered | — |

### 2.1.5 F-004 Dependency-Free Package Manifest and Lockfile

| Attribute | Value |
|---|---|
| Unique ID | F-004 |
| Feature name | Dependency-Free Package Manifest and Lockfile |
| Category | Packaging and supply chain |
| Priority / Status | High / Completed |
| Primary evidence | [package.json:1-11]; [package-lock.json:1-13] |

**Overview.** `package.json` declares the package as `hello_world` version `1.0.0`, description `Hello world in Node.js`, author `hxu`, license `MIT`, and nothing else of substance: there is no `dependencies`, `devDependencies`, `peerDependencies` or `optionalDependencies` block and no `engines` field. `package-lock.json` uses `lockfileVersion: 3` and its `packages` map contains exactly one key, `""` — the project root — restating name, version and license, with no `node_modules/...` entry, no `resolved` URL and no `integrity` hash [package-lock.json:6-12].

**Business value.** Setup cost is zero and supply-chain exposure is zero: nothing is downloaded at install time, so no registry outage, version drift or compromised transitive package can affect the fixture. That immunity is what makes the artifact safe to run repeatedly in a pipeline.

**User benefits.** A fresh machine needs only a Node.js runtime and a checkout; `npm install` resolves nothing from the network, `npm ls` reports `hello_world@1.0.0` with an empty tree, and no lockfile churn appears in diffs.

**Technical context.** Two manifest entries are inconsistent with the tree and are recorded here as observed facts, not as features. `main` names `index.js`, which does not exist, so the package cannot be loaded as a library — the only JavaScript file is `server.js`, which exports nothing [package.json:5]. The `test` script is the unmodified npm-init placeholder `echo "Error: no test specified" && exit 1`, so `npm test` prints that message and exits `1`; no test runner, test file or assertion exists anywhere in the tree [package.json:7].

| Dependency type | Item | Status |
|---|---|---|
| Prerequisite feature | None | — |
| System dependency | npm CLI able to read `lockfileVersion: 3`; only needed for the npm-driven paths, not for `node server.js` | Satisfied; npm `11.21.3` observed |
| External dependency | The npm registry — referenced by nothing, since no package is declared or locked | Not exercised |
| Integration requirement | npm reads the manifest for `npm install`, `npm ls` and the `npm start` fallback; the runtime does not read either file | — |

### 2.1.6 F-005 Fixture Identification Notice

| Attribute | Value |
|---|---|
| Unique ID | F-005 |
| Feature name | Fixture Identification Notice |
| Category | Documentation and governance |
| Priority / Status | Low / Completed |
| Primary evidence | [README.md:1-2] |

**Overview.** `README.md` is two lines: the H1 heading `# hao-backprop-test` and the sentence "test project for backprop integration. Do not touch!". It names the project and states its purpose and its modification constraint; it defines no usage, contract, configuration or support terms.

**Business value.** It is the only record in the repository — and therefore the only discoverable source — of why the artifact exists and that it is disposable. It prevents the fixed response from being mistaken for an unfinished implementation that ought to be built out.

**User benefits.** A reader learns in one line that the checkout is an integration fixture and is asked not to change it, which protects both the oracle in F-001 and the containment in F-002 from well-intentioned edits.

**Technical context.** Plain Markdown with no links, code fences, lists or tables. It is not referenced by any other file: neither `package.json` nor `server.js` reads or links it, so this feature is documentation only and has no runtime effect.

| Dependency type | Item | Status |
|---|---|---|
| Prerequisite feature | None | — |
| System dependency | None — plain text requiring no renderer to read | — |
| External dependency | None | — |
| Integration requirement | None at runtime; the content is consumed by human readers and repository renderers | — |

### 2.1.7 Features Not Catalogued

No requirement is written for a capability the tree does not implement. The candidates a reader might expect — path routing and method semantics, error and 404 responses, request parsing, cookies/CORS/compression headers, TLS, authentication and authorization, configuration overrides, metrics or health endpoints, graceful shutdown, persistence, deployment descriptors, and automated tests — appear nowhere in `server.js`, `package.json`, `package-lock.json` or `README.md`; a text search for each returns no implementing line. They are classified as out of scope in §1.3.2.

The stale `main` entry and the placeholder `test` script are likewise not features. They are defects of F-004 recorded in §2.1.5 and §2.4.5, because describing a missing module as a "library interface feature" would attribute behaviour to the repository that it does not have.


## 2.2 Functional Requirements

Seventeen requirements cover the five catalogued features. Each carries an identifier in the form `F-XXX-RQ-YYY`, where `F-XXX` is the owning feature and `YYY` a sequence within it. Every requirement is testable from outside the process with an HTTP client, a shell command or a file read, and every acceptance criterion below records the result obtained by running that check against this checkout.

Two properties of the system shape the whole requirement set. First, no requirement has a data requirement beyond a compile-time constant: nothing is parsed from the request, nothing is persisted, and no file, database or external service is touched — the only data the process holds are the two address strings and the response literal. Second, `Complexity` is `Low` for all seventeen requirements because each one is implemented by between one and three statements; the rating describes the code the requirement constrains, not the effort of writing an acceptance test for it.

### 2.2.1 Requirement Identifier Scheme and Baseline

| Element | Value |
|---|---|
| Identifier format | `F-XXX-RQ-YYY` — feature `F-XXX`, requirement sequence `YYY`, assigned in catalog order |
| Baseline | Version 1.0, derived from commit `5313c12` ("Add files via upload", 40 insertions) |
| Priority vocabulary | `Must-Have`, `Should-Have`, `Could-Have` |
| Complexity vocabulary | `High`, `Medium`, `Low` — all seventeen are `Low` |

No requirement in this baseline has a revision history: the repository holds one commit, so version 1.0 is both the first and the current definition of every requirement. Acceptance evidence was produced by executing the project on Node.js `v22.23.5` with npm `11.21.3`; the verification steps left the working tree unmodified, confirmed by an empty `git status --porcelain`.

The request path all F-001 requirements constrain is a straight line with no branch, and that absence of branching is what makes the response deterministic:

```mermaid
flowchart TD
    Client["Local HTTP client on 127.0.0.1"] --> Accept["Listener accepts TCP connection on port 3000"]
    Accept --> Handler["Inline handler invoked with req and res (server.js:6)"]
    Handler --> Status["res.statusCode = 200 (server.js:7)"]
    Status --> Header["res.setHeader Content-Type text/plain (server.js:8)"]
    Header --> End["res.end 14-byte literal (server.js:9)"]
    End --> Reply["Client receives 200, text/plain, 14 bytes"]
    Handler -.->|"req is never read"| Ignored["Method, path, query, headers and body have no effect"]
```

The system context and component view of the same process is given in §1.2.2; the listener-side requirements in §2.2.3 constrain the socket that this path begins at.

### 2.2.2 F-001 Fixed-Response HTTP Endpoint

**Requirement details**

| Requirement ID | Description | Priority | Complexity |
|---|---|---|---|
| F-001-RQ-001 | Answer every accepted request with HTTP status `200`, whatever its method, path, query string, headers or body | Must-Have | Low |
| F-001-RQ-002 | Send exactly one response header, `Content-Type: text/plain`, with no `charset` parameter | Must-Have | Low |
| F-001-RQ-003 | Return the 14-byte body `Hello, World!` followed by one newline, announced as `Content-Length: 14` | Must-Have | Low |
| F-001-RQ-004 | Return a byte-identical response to every request by reading no part of the request | Must-Have | Low |
| F-001-RQ-005 | Complete each response in a single write, with no chunked transfer and no streaming | Should-Have | Low |

**Acceptance criteria**

| Requirement ID | Acceptance criterion | Verified result |
|---|---|---|
| F-001-RQ-001 | `GET /`, `POST /nonexistent?q=1` with a body, and `DELETE /a/b/c` with a custom header each return `HTTP/1.1 200 OK` | All three returned `HTTP/1.1 200 OK` |
| F-001-RQ-002 | Response header block contains `Content-Type: text/plain` and no `charset` token | Present exactly as `text/plain` |
| F-001-RQ-003 | `Content-Length` equals `14` and the body is byte-identical to the source literal | `Content-Length: 14`; `od -c` shows `H e l l o , _ W o r l d ! \n` |
| F-001-RQ-004 | Twenty concurrent requests to twenty distinct paths yield one unique body checksum | All `200`; exactly one unique md5 across the twenty bodies |
| F-001-RQ-005 | Source contains one `res.end` call and no `res.write`; the response carries `Content-Length` and no `Transfer-Encoding` | Confirmed at [server.js:9]; headers show `Content-Length`, no `Transfer-Encoding` |

**Technical specifications**

| Requirement ID | Input parameters | Output / response | Performance criterion |
|---|---|---|---|
| F-001-RQ-001 | Any HTTP/1.1 request on the bound socket; values ignored | Status line `HTTP/1.1 200 OK` | Synchronous; one write per request |
| F-001-RQ-002 | None | Exactly one header set by the handler | Header emitted before the body [server.js:8] |
| F-001-RQ-003 | None | `Hello, World!\n`, 14 bytes | Emitted in the terminating write |
| F-001-RQ-004 | None — `req` is never dereferenced | Response independent of input | Deterministic under concurrency (verified) |
| F-001-RQ-005 | None | One complete response, then the connection is reusable | No chunking; `Connection: keep-alive` from runtime defaults |

**Validation rules**

| Rule area | Requirement IDs | Rule |
|---|---|---|
| Business rule | F-001-RQ-001 to F-001-RQ-004 | The response must not vary with the request; the `req` object is never read, so no input-dependent branch can exist [server.js:6-10] |
| Data validation | F-001-RQ-003 | No input is validated, parsed or stored; the only datum is the literal at [server.js:9] |
| Security requirement | F-001-RQ-001, F-001-RQ-004 | No request data reaches an interpreter, filesystem path, query or shell, so no injection surface exists; there is no authentication by design (§1.3.2) |
| Compliance requirement | All | No personal data is captured, logged or retained; nothing sent to the service is echoed back, so no data-governance obligation arises |

### 2.2.3 F-002 Loopback-Only Listener on a Fixed Port

**Requirement details**

| Requirement ID | Description | Priority | Complexity |
|---|---|---|---|
| F-002-RQ-001 | Bind one TCP listener to `127.0.0.1` on port `3000` and listen before signalling readiness | Must-Have | Low |
| F-002-RQ-002 | Accept connections only from the local machine; no non-loopback interface may answer | Must-Have | Low |
| F-002-RQ-003 | Take the address and port from fixed constants; consult no environment variable, argument or configuration file | Must-Have | Low |
| F-002-RQ-004 | Fail loudly and exit non-zero if the port is already in use, rather than retrying or degrading silently | Should-Have | Low |

**Acceptance criteria**

| Requirement ID | Acceptance criterion | Verified result |
|---|---|---|
| F-002-RQ-001 | Readiness line names `http://127.0.0.1:3000/` and a request to that address returns `200` | Line printed; request returned `200` |
| F-002-RQ-002 | A connection to the host's non-loopback IPv4 address on port `3000` is refused | Refused (`curl` exit 7) against `100.64.48.16:3000` |
| F-002-RQ-003 | Launching with `PORT=4000 HOST=0.0.0.0` and `--port 4000` still binds `127.0.0.1:3000` | `3000` answered `200`; `4000` refused |
| F-002-RQ-004 | A second instance writes an `EADDRINUSE` error and exits with a non-zero code | `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`, exit code `1` |

**Technical specifications**

| Requirement ID | Input parameters | Output / response | Performance criterion |
|---|---|---|---|
| F-002-RQ-001 | Constants `hostname = '127.0.0.1'`, `port = 3000` [server.js:3-4] | A bound `http.Server` and active listener | Bind completes once, before the readiness callback fires |
| F-002-RQ-002 | TCP connection attempt on a non-loopback interface | Connection refused at the transport layer | No application code runs for a refused connection |
| F-002-RQ-003 | Environment variables, CLI arguments, files — all ignored | Listener always at `127.0.0.1:3000` | Constant, independent of the launching environment |
| F-002-RQ-004 | Occupied port | Stack trace on stderr, process exit code `1` | Immediate; no retry loop exists |

**Validation rules**

| Rule area | Requirement IDs | Rule |
|---|---|---|
| Business rule | F-002-RQ-001, F-002-RQ-003 | The endpoint address is fixed and non-negotiable, so server and caller can hardcode the same value without a discovery step |
| Data validation | All | Only two literals are involved; there is no parsed or derived address to validate |
| Security requirement | F-002-RQ-002 | The loopback bind is the system's only access control. It keeps an unauthenticated service off the network; it is not authentication, and any local user can connect |
| Compliance requirement | F-002-RQ-001, F-002-RQ-003 | No TLS and no configuration surface, so no certificate or secret-management obligation exists; no data crosses the socket beyond a constant |

### 2.2.4 F-003 Process Launch and Readiness Signal

**Requirement details**

| Requirement ID | Description | Priority | Complexity |
|---|---|---|---|
| F-003-RQ-001 | Start by executing the single entry-point file, with no build, compile, generate or install step required by the code | Must-Have | Low |
| F-003-RQ-002 | Be startable through `npm start` even though no `start` script is declared | Should-Have | Low |
| F-003-RQ-003 | Write exactly one readiness line to standard output after a successful bind: `Server running at http://127.0.0.1:3000/` | Must-Have | Low |
| F-003-RQ-004 | Emit no other output at any point — no per-request logging, no shutdown message | Should-Have | Low |

**Acceptance criteria**

| Requirement ID | Acceptance criterion | Verified result |
|---|---|---|
| F-003-RQ-001 | `node server.js` starts and serves a request with no preceding install, build or generation | Started and served; no `node_modules` exists in the tree |
| F-003-RQ-002 | `npm start` runs the server without a declared `start` script | Printed `> node server.js` then the readiness line |
| F-003-RQ-003 | Standard output contains the readiness line exactly once, byte-identical to the template literal | Exactly one line: `Server running at http://127.0.0.1:3000/` |
| F-003-RQ-004 | After serving requests and receiving `SIGTERM`, standard output still holds only the readiness line | Process exited; log held the single line, no shutdown message |

**Technical specifications**

| Requirement ID | Input parameters | Output / response | Performance criterion |
|---|---|---|---|
| F-003-RQ-001 | Process launch of `server.js` | Bound listener | Callback runs as soon as the bind completes; no build artifact exists |
| F-003-RQ-002 | `npm start` with no `start` script | npm's fallback invoking `node server.js` | One extra npm process compared with direct invocation |
| F-003-RQ-003 | None | One line on standard output [server.js:13] | Written after the bind, once per process |
| F-003-RQ-004 | HTTP requests; `SIGTERM`, `SIGINT` | No additional output | No handler is registered, so termination uses the runtime default |

**Validation rules**

| Rule area | Requirement IDs | Rule |
|---|---|---|
| Business rule | F-003-RQ-003 | The readiness line is the only liveness evidence offered, so a harness may match it literally |
| Data validation | F-003-RQ-003 | The line is composed from the same two constants passed to `listen`, so the advertised address cannot drift from the bound one |
| Security requirement | F-003-RQ-004 | Nothing is logged per request, so request data can never leak into logs; the readiness line reveals only address and port on the local console |
| Compliance requirement | All | No audit trail is produced or required; the fixture processes no regulated data |

### 2.2.5 F-004 Dependency-Free Package Manifest and Lockfile

**Requirement details**

| Requirement ID | Description | Priority | Complexity |
|---|---|---|---|
| F-004-RQ-001 | Declare the package identity — name `hello_world`, version `1.0.0`, description, author, MIT license — in the manifest | Should-Have | Low |
| F-004-RQ-002 | Declare no dependencies of any kind: no `dependencies`, `devDependencies`, `peerDependencies` or `optionalDependencies` | Must-Have | Low |
| F-004-RQ-003 | Lock nothing beyond the root package: the lockfile's `packages` map holds one key, `""`, with no `resolved` URL, no `integrity` hash and no `node_modules` entry | Must-Have | Low |
| F-004-RQ-004 | Complete `npm install` without contacting the npm registry or modifying the working tree | Must-Have | Low |

**Acceptance criteria**

| Requirement ID | Acceptance criterion | Verified result |
|---|---|---|
| F-004-RQ-001 | Manifest exposes name, version, description, author and license; the lockfile root restates name, version and license | `hello_world` / `1.0.0` / `Hello world in Node.js` / `hxu` / `MIT`, consistent in both files |
| F-004-RQ-002 | None of the four dependency keys appears in the manifest, and `npm ls` reports an empty tree | Keys absent; `npm ls` printed `hello_world@1.0.0` with `└── (empty)` |
| F-004-RQ-003 | `package-lock.json` declares `lockfileVersion: 3` and exactly one entry in `packages`, the root `""` | Confirmed: one key, no `resolved`, `integrity` or `node_modules` entry |
| F-004-RQ-004 | `npm install --dry-run --offline` succeeds and `git status --porcelain` stays empty | `up to date in 157ms`; working tree unmodified |

**Technical specifications**

| Requirement ID | Input parameters | Output / response | Performance criterion |
|---|---|---|---|
| F-004-RQ-001 | None | Five metadata fields readable by npm and by humans | Static file, read only |
| F-004-RQ-002 | `npm install` | Nothing installed | Completes in milliseconds with no network access |
| F-004-RQ-003 | `npm ci` or `npm install` | Lockfile honored; empty dependency graph | No tarball fetch, no integrity verification to perform |
| F-004-RQ-004 | `npm install` with network disabled | Success (`up to date`) | No registry round-trip |

**Validation rules**

| Rule area | Requirement IDs | Rule |
|---|---|---|
| Business rule | F-004-RQ-002, F-004-RQ-003 | The dependency set must stay empty: a single added package would forfeit the zero-install property that makes the fixture usable in a pipeline (§1.1.2) |
| Data validation | F-004-RQ-001, F-004-RQ-003 | Name, version and license must agree between `package.json` and the lockfile root record — verified as identical |
| Security requirement | F-004-RQ-002 | No third-party code runs at install or at runtime, so there is no supply-chain attack surface |
| Compliance requirement | F-004-RQ-001 | The MIT license is declared in both files and must remain consistent; the manifest declares no `repository`, `private` or `publishConfig`, so no publishing obligation exists |

Two deviations from a conventional manifest are requirements defects of this feature rather than separate features: `main` names `index.js`, which is absent, so the package cannot be loaded as a library [package.json:5]; and `test` is the npm-init placeholder that prints `Error: no test specified` and exits `1` [package.json:7], which means no automated gate protects any requirement in §2.2 — the gap is analysed in §2.4.5 and listed as out of scope in §1.3.2.

### 2.2.6 F-005 Fixture Identification Notice

**Requirement details**

| Requirement ID | Description | Priority | Complexity |
|---|---|---|---|
| F-005-RQ-001 | State the project's name and its purpose as a backprop integration test fixture in the README | Should-Have | Low |
| F-005-RQ-002 | State the modification constraint that the checkout is not to be changed | Could-Have | Low |

**Acceptance criteria**

| Requirement ID | Acceptance criterion | Verified result |
|---|---|---|
| F-005-RQ-001 | `README.md` contains the heading `# hao-backprop-test` and names the backprop integration purpose | Both present on lines 1-2 |
| F-005-RQ-002 | `README.md` contains the sentence "test project for backprop integration. Do not touch!" | Present on [README.md:2] |

**Technical specifications**

| Requirement ID | Input parameters | Output / response | Performance criterion |
|---|---|---|---|
| F-005-RQ-001 | None | Two lines of Markdown rendered by the repository host | No runtime effect; not read by any code |
| F-005-RQ-002 | None | The same two lines carry the constraint | No runtime effect |

**Validation rules**

| Rule area | Requirement IDs | Rule |
|---|---|---|
| Business rule | F-005-RQ-001, F-005-RQ-002 | The notice must describe only behaviour that exists; it must not promise configuration, usage or support that the code does not provide |
| Data validation | F-005-RQ-001 | Two lines of plain text; no links, code fences, lists or tables to keep valid |
| Security requirement | All | No secret, credential, internal hostname or personal detail appears in the notice |
| Compliance requirement | All | No licence text beyond the manifest's MIT declaration; the notice asserts no terms |


## 2.3 Feature Relationships

Every relationship below is visible in the source. The five features are not separate modules: three of them are statements in the same 14-line file, so their relationships are statement-level coupling rather than module imports, and the two packaging features couple only through the npm CLI.

### 2.3.1 Feature Dependency Map

In the diagram an edge `A --> B` reads "B depends on A": A must exist or succeed for B to function. Solid edges are runtime dependencies; dashed edges are enabling or documentary relationships that do not gate execution.

```mermaid
flowchart TB
    F002["F-002 Loopback-Only Listener"]
    F001["F-001 Fixed-Response HTTP Endpoint"]
    F003["F-003 Process Launch and Readiness Signal"]
    F004["F-004 Dependency-Free Packaging"]
    F005["F-005 Fixture Identification Notice"]
    F002 -->|"a bound socket is required by"| F001
    F002 -->|"a successful bind triggers"| F003
    F004 -.->|"enables the npm start path only"| F003
    F005 -.->|"documents, with no runtime coupling"| F001
```

| Edge | Nature of the dependency | Evidence |
|---|---|---|
| F-002 → F-001 | Runtime requirement. The handler is passed to `http.createServer` at [server.js:6], but no request reaches it until `server.listen` succeeds at [server.js:12]; an unbound process serves nothing | [server.js:6], [server.js:12] |
| F-002 → F-003 | Runtime sequencing. The readiness line is written by the third argument of `server.listen`, so it fires only after a successful bind and never after a failed one | [server.js:12-13] |
| F-004 ⇢ F-003 | Enabling only. `node server.js` needs nothing from the manifest; the `npm start` path exists because npm reads `package.json` and falls back to `node server.js` when no `start` script is declared | [package.json:6-8]; fallback observed |
| F-005 ⇢ F-001 | Documentary only. The README describes the artifact's purpose and its "Do not touch!" constraint; no file reads it | [README.md:1-2] |

Source order runs opposite to the runtime dependency for the first edge: the handler for F-001 is defined four statements before the listener for F-002 exists, because `createServer` registers behaviour at construction time while the socket opens later. There is no cycle and no feature depends on F-005.

### 2.3.2 Integration Points

The system has four integration points and no others. Each is a boundary the repository does not implement itself: the client, the host runtime, the stdout stream and the npm CLI.

| Feature | Integration point | Protocol / direction | Evidence |
|---|---|---|---|
| F-001, F-002 | Loopback TCP socket at `127.0.0.1:3000` | HTTP/1.1 inbound; responses return on the same connection, keep-alive by runtime default | [server.js:3-4], [server.js:12]; `Connection: keep-alive` observed |
| F-003 | Process standard output | One line of UTF-8 text, outbound, at startup only | [server.js:13] |
| F-003, F-004 | npm CLI reading the manifest and lockfile | File read by `npm install`, `npm ls`, `npm start`; no runtime coupling | [package.json:1-11], [package-lock.json:1-13] |
| F-001, F-002, F-003 | Node.js runtime, built-in `http` module | In-process CommonJS `require`; supplies `createServer` and `listen` | [server.js:1] |

No outbound HTTP, RPC, webhook, database, message broker, cache, identity provider or telemetry sink is contacted by any feature; the absence is confirmed by the single `require` statement in the tree and by the empty dependency graph that §2.2.5 specifies.

### 2.3.3 Shared Components

| Shared component | Consumed by | Role | Evidence |
|---|---|---|---|
| Built-in `http` module | F-001, F-002 | Provides `createServer` (handler registration) and the server's `listen` method — the only library surface in the system | [server.js:1] |
| `hostname` and `port` constants | F-002, F-003 | The same two values are passed to `listen` and interpolated into the readiness line, so the advertised address cannot disagree with the bound one | [server.js:3-4], [server.js:12-13] |
| `server.js` module scope | F-001, F-002, F-003 | One file, no exports and no classes: all three features share a single module and a single process lifetime | [server.js:1-14] |
| `package.json` | F-003, F-004 | Manifest that npm reads for metadata and for the `npm start` fallback | [package.json:1-11] |

The `hostname`/`port` pair is the only deliberately shared state in the system, and it is read-only. No feature writes to shared mutable state, so no feature can affect another's output; that isolation is what makes F-001's determinism hold under concurrent load.

### 2.3.4 Common Services

The system implements no common service layer. Each row records an absent service and the consequence of its absence, because the fixture's zero-setup usability depends on that absence rather than on any implemented abstraction.

| Common service | State | Consequence |
|---|---|---|
| Authentication, authorization, session management | Absent | Every local request is equally trusted; the loopback bind (F-002) is the only access control |
| Logging, metrics, tracing | Absent beyond the single startup line (F-003) | Served traffic is unobservable after startup; no shared logging component exists to reuse |
| Configuration or environment management | Absent — address and port are constants (F-002) | No configuration service, file format or precedence order to maintain |
| Persistence, caching, messaging | Absent | Features hold no state that must be shared, so no service is needed to coordinate them |
| Service discovery or registry | Absent | Callers hardcode `127.0.0.1:3000`; the readiness line is the only address publication |
| Shared application framework or middleware | Absent — only Node built-ins | No cross-cutting request pipeline, so no shared request-scoped context exists |

One inconsistency in the shared naming surface is worth recording: the project is named `hello_world` in [package.json:2] and `hao-backprop-test` in [README.md:1], with a third label, `3-August`, in the Git remote. No file resolves which name is authoritative, so F-004 and F-005 describe the same project under different names — the condition noted in §1.2.1.


## 2.4 Implementation Considerations

The considerations below are properties of the code as written, not recommendations. Where the repository sets no target, the entry says so and reports the measured behaviour instead, so the reader can tell a commitment from an observation.

### 2.4.1 Technical Constraints

| Feature | Constraint | Consequence | Evidence |
|---|---|---|---|
| F-001 | The response body is a single hardcoded literal; no template, parameter or configuration supplies it | Changing the greeting requires a source edit and a process restart; no per-client variation is possible | [server.js:9] |
| F-001 | The literal's 14-byte length is not asserted anywhere | An edit to the literal silently changes `Content-Length`; nothing fails until a caller compares bytes | [server.js:9]; no test exists |
| F-001, F-002 | Plain `http` module only — no TLS, no HTTP/2 | Traffic is unencrypted; tolerable solely because the socket is loopback-only | [server.js:1] |
| F-002 | Address and port are `const` values; environment, arguments and files are never read | One port and one address per source revision; a second instance or a different port needs a code change and a re-review of the fixture | [server.js:3-4]; `PORT=4000 HOST=0.0.0.0 node server.js --port 4000` still bound `127.0.0.1:3000` |
| F-002 | Bind address is the IPv4 literal `127.0.0.1` | Only IPv4 loopback is served: `http://[::1]:3000/` is refused while `http://127.0.0.1:3000/` and `http://localhost:3000/` both answer | [server.js:3]; IPv6 attempt refused (curl exit 7) |
| F-002 | No `server.on('error')` handler | A bind failure terminates the process with a stack trace instead of an application-level message | [server.js:1-14]; `EADDRINUSE` exit code `1` |
| F-003 | No `start` script; npm's fallback executes `server.js` | `npm start` depends on npm's documented fallback behaviour rather than on a declared entry point | [package.json:6-8] |
| F-003 | No signal handler and no connection-draining logic | `SIGTERM` ends the process immediately; in-flight requests are not awaited and nothing is logged | [server.js:1-14]; `SIGTERM` exit with no output |
| F-004 | `main` names `index.js`, which does not exist | The package cannot be loaded as a library; `require('hello_world')` has no resolvable entry point | [package.json:5]; tree holds only `server.js` |
| F-004 | `test` is the npm-init placeholder | No automated verification exists for any requirement in §2.2 | [package.json:7]; `npm test` exits `1` |
| F-005 | The notice is not linked from the manifest or the source | Discovery of the fixture's purpose depends on a reader opening `README.md` | [README.md:1-2], [package.json:1-11] |

### 2.4.2 Performance Requirements

The repository defines no latency, throughput, memory or availability target: no file contains a threshold, and §1.2.3 records the same gap at project level. The measurements below were taken to establish a baseline for the fixed-response path, on one host over loopback with keep-alive and 50 concurrent sockets, on Node.js `v22.23.5`. They are observations of this checkout, not capacity commitments.

| Behaviour | Measured characteristic | Target defined in repository |
|---|---|---|
| Sustained request throughput | 2,000 requests completed in 126.0 ms — 15,875 requests/s, 0.063 ms mean latency | None |
| Response size on the wire | 14-byte body plus a 149-byte status and header block | None |
| Steady-state process footprint | 61,164 KB resident, 7 threads, after serving 2,000 requests | None |
| Startup | No build or generate step; bind then one readiness line | None |
| Output stability under load | 2,000 requests produced no additional log output — still the single readiness line | None |

The requirement-level performance criteria are minimal by construction: each response is produced by three synchronous statements with no I/O, no allocation of request-derived data and no asynchronous continuation [server.js:6-10]. Latency therefore reduces to the cost of one socket write, and throughput is bounded by the event loop and the loopback transport rather than by application work.

### 2.4.3 Scalability Considerations

| Dimension | Behaviour | Limit | Evidence |
|---|---|---|---|
| Concurrent connections | Served by the Node.js event loop from a single process; connections are reused by HTTP/1.1 keep-alive | One JavaScript execution thread; the benchmark used 50 sockets and was not pushed to exhaustion | [server.js:12]; keep-alive headers observed |
| Instances per host | One — a second bind fails | `EADDRINUSE`, exit code `1`, no retry or port fallback | [server.js:3-4]; second instance verified |
| Instances across hosts | Unbounded in principle; each is isolated because nothing is shared or dialled outward | None, but each host needs its own checkout and runtime | [server.js:1-14] |
| Horizontal scaling | Not possible without a source edit: there is no configuration surface to vary the port or address per replica | Constants only | [server.js:3-4] |
| State growth over time | None — the process stores no request, session or accumulator, so memory does not grow with traffic | None | [server.js:1-14]; RSS stable after 2,000 requests |

The design scales by replication of identical fixtures on separate hosts, not by adding resources to one instance. Since the response is constant and stateless, replicas cannot diverge; the only per-replica variable is the port, which is not configurable.

### 2.4.4 Security Implications

| Aspect | Finding | Consequence | Evidence |
|---|---|---|---|
| Access control | Loopback bind is the only control; every local process is equally trusted and unauthenticated | Any local user can reach the service; nothing identifies or authorizes them | [server.js:3], [server.js:12] |
| Transport security | Plain HTTP, no TLS | Data is unencrypted, acceptable only while the listener stays on loopback; exposing it would require code changes and would violate this constraint | [server.js:1], [server.js:3] |
| Input handling | `req` is never dereferenced; no parsing, deserialization, path resolution, query, shell or template evaluation occurs | No injection, traversal, upload or request-splitting surface exists | [server.js:6-10] |
| Secrets and credentials | None in the tree; the only strings are the two address constants and the greeting | No secret-store integration is needed or possible | [server.js:1-14]; manifest has no `dependencies` |
| Supply chain | Zero dependencies declared or locked, so no third-party code runs at install or at runtime | Lockfile carries no `integrity` hash because there is nothing to verify | [package.json:1-11], [package-lock.json:6-12] |
| Logging and privacy | No request data is ever logged; output is one startup line naming address and port | Nothing sensitive can leak into local logs | [server.js:13] |
| Availability | No rate limiting, timeout tuning or concurrency cap; a local client can saturate the event loop | Denial of service is confined to the host, since remote clients cannot connect | [server.js:1-14] |
| Error disclosure | The bind-failure path prints a full Node.js stack trace including internal filesystem paths to standard error | Minor information disclosure if stderr is collected and shared; the only error the process can raise at startup | [server.js:1-14]; `EADDRINUSE` trace observed |

No compliance control, authentication flow, audit record or data-protection measure is implemented, and none is required by what the system does: it accepts any request, reads nothing, stores nothing and returns a constant. That reasoning is bounded by the loopback bind, which keeps the unauthenticated surface local.

### 2.4.5 Maintenance Requirements

| Maintenance concern | Current state | Risk | Evidence |
|---|---|---|---|
| Regression protection | `npm test` runs the npm-init placeholder that prints `Error: no test specified` and exits `1`; no test file, framework or assertion exists | The response contract, the port and the loopback bind are all unprotected — an edit that changed any of them would pass `npm test` only by failing it for the wrong reason | [package.json:7] |
| Single point of change for the contract | The response literal appears exactly once | Edits are easy to locate, but nothing constrains the new value's length or content | [server.js:9] |
| Address consistency | The readiness line is templated from the same constants passed to `listen`, so the two cannot disagree | Low: the only drift risk is a new hardcoded URL introduced elsewhere | [server.js:3-4], [server.js:12-13] |
| Stale manifest entries | `main` names a missing `index.js`; `test` is a placeholder | A consumer attempting to `require` the package fails; the manifest misdescribes the artifact | [package.json:5], [package.json:7] |
| Change control | The repository holds one commit (`5313c12`, 40 insertions) and no branch policy, review template or CI configuration in the tree | No history to consult for intent; no automated gate on changes | Git history; root file inventory |
| Modification constraint | The README instructs that the checkout not be touched | Remedying the two manifest defects would conflict with that instruction, so they are recorded rather than fixed | [README.md:2] |
| Environment coupling | No `engines` field constrains the Node.js version; behaviour was confirmed on `v22.23.5` only | An older runtime lacking a required API would fail at first use, with no manifest-level guard | [package.json:1-11] |

### 2.4.6 Documented Assumptions

| Assumption | Statement | Basis | If it fails |
|---|---|---|---|
| A-01 | Callers dial `127.0.0.1:3000`, because the address is not discoverable at runtime beyond the readiness line | [server.js:3-4], [server.js:13] | Requests never reach the service; the fixture appears broken while running correctly |
| A-02 | Only one instance runs per host | Verified `EADDRINUSE` on a second bind | The second process exits `1` before serving anything |
| A-03 | A Node.js runtime is present and modern enough for the built-in `http` API as used | Observed `v22.23.5`; no `engines` constraint | Startup fails with a runtime error or an unsupported-API error, outside the project's control |
| A-04 | Consumers assert the response bytes, not the absence of later headers | The handler sets one header and the runtime adds `Date`, `Connection`, `Keep-Alive` and `Content-Length` | An assertion on the exact header set would fail on a different Node.js version |
| A-05 | No consumer needs routing, authentication, TLS, configuration, metrics or persistence | Every such capability is absent (§1.3.2); the README states the fixture purpose | Any such requirement would need new features, which the README's constraint discourages |
| A-06 | All legitimate clients are on the same host | Loopback-only bind [server.js:3]; remote connections refused | Remote callers cannot connect and there is no mechanism to allow them |
| A-07 | The checkout is a disposable fixture, not evolving software | [README.md:2] — "Do not touch!" | Accumulated edits would erode the determinism A-04 depends on |


## 2.5 Traceability Matrix

Traceability for this section runs in one direction only: every requirement traces back to an implementing line and forward to a verification that was executed. No requirement exists that lacks both, and no implementing statement in the runtime is left without a requirement, which is what makes the catalog in §2.1 exhaustive.

### 2.5.1 Requirement-to-Evidence Traceability

| Requirement ID | Implementing evidence | Verification performed |
|---|---|---|
| F-001-RQ-001 | [server.js:6-7] — handler and single `statusCode` assignment | `GET /`, `POST /nonexistent?q=1` with body, `DELETE /a/b/c` with header — all `HTTP/1.1 200 OK` |
| F-001-RQ-002 | [server.js:8] — the only `setHeader` call | Inspected header block: `Content-Type: text/plain`, no `charset` |
| F-001-RQ-003 | [server.js:9] — the only `res.end` literal | `Content-Length: 14`; `od -c` byte dump of the body |
| F-001-RQ-004 | [server.js:6-10] — `req` never dereferenced | 20 concurrent requests to 20 paths: one unique body md5 |
| F-001-RQ-005 | [server.js:9]; no `res.write` in the file | Single write confirmed; `Content-Length` present, `Transfer-Encoding` absent |
| F-002-RQ-001 | [server.js:3-4], [server.js:12] | Readiness line names `127.0.0.1:3000`; request to it returned `200` |
| F-002-RQ-002 | [server.js:3] — IPv4 loopback literal | Connection to host non-loopback IPv4 and to `[::1]` both refused (curl exit 7) |
| F-002-RQ-003 | [server.js:3-4] — `const` declarations only | `PORT=4000 HOST=0.0.0.0 node server.js --port 4000` still bound `127.0.0.1:3000` |
| F-002-RQ-004 | [server.js:1-14] — no `server.on('error')` | Second instance printed `EADDRINUSE` trace and exited `1` |
| F-003-RQ-001 | [server.js:1-14] — no build step or generated artifact | `node server.js` served requests with no install; no `node_modules` exists |
| F-003-RQ-002 | [package.json:6-8] — no `start` script declared | `npm start` printed `> node server.js` then the readiness line |
| F-003-RQ-003 | [server.js:12-13] — listen callback with template literal | Standard output held exactly one line, byte-identical to the literal |
| F-003-RQ-004 | [server.js:1-14] — one `console.log`, no signal handler | 2,000 requests plus `SIGTERM` left the single startup line and no shutdown message |
| F-004-RQ-001 | [package.json:2-4], [package.json:9-10], [package-lock.json:7-11] | Fields read in both files; name, version and license agree |
| F-004-RQ-002 | [package.json:1-11] — no dependency key of any kind | `npm ls` reported `hello_world@1.0.0` with an empty tree |
| F-004-RQ-003 | [package-lock.json:4-12] — one `packages` key, `""` | File read: no `resolved`, no `integrity`, no `node_modules` entry |
| F-004-RQ-004 | [package-lock.json:6-12] with [package.json:1-11] | `npm install --dry-run --offline` reported `up to date`; `git status --porcelain` empty |
| F-005-RQ-001 | [README.md:1-2] — heading and purpose sentence | File read; both statements present |
| F-005-RQ-002 | [README.md:2] — the constraint sentence | File read; sentence present verbatim |

No requirement is marked unimplemented, and none was derived from the manifest's stale `main` entry or placeholder `test` script; those two entries are recorded as defects under F-004 in §2.2.5 and §2.4.5.

### 2.5.2 Related Process Flowcharts and Specification Cross-References

| Feature | Related flowchart | What the flowchart establishes |
|---|---|---|
| F-001 | Request path in §2.2.1 | The handler is a branch-free three-statement sequence, which is why the response cannot vary with input |
| F-001, F-002, F-003 | System context diagram in §1.2.2 | The process, its single listener, the readiness line and the response all belong to one component with no external peer |
| F-001, F-002, F-003, F-004, F-005 | Dependency map in §2.3.1 | Which features gate which others, and that F-005 has no runtime coupling |

The launch path that spans F-002 and F-003 is the one cross-feature flow not drawn above; it is the sequence the acceptance criteria in §2.2.3 and §2.2.4 exercise:

```mermaid
flowchart TD
    Direct["node server.js"] --> Load["require http; set hostname 127.0.0.1 and port 3000"]
    NpmStart["npm start (no start script declared; npm falls back to node server.js)"] --> Load
    Load --> Register["http.createServer registers the fixed-response handler"]
    Register --> Bind{"listen on 127.0.0.1:3000 succeeds?"}
    Bind -->|"yes"| Ready["Readiness line written once to stdout"]
    Bind -->|"no, e.g. EADDRINUSE"| Fail["Unhandled error event on the server object"]
    Ready --> Serve["Every subsequent request served with 200 and the 14-byte body"]
    Fail --> Exit["Stack trace on stderr; process exits with code 1"]
    Serve --> Term["SIGTERM: process ends with no shutdown output"]
```

| Feature | Specification section | What that section establishes for these requirements |
|---|---|---|
| All | §1.1.1, §1.1.2 | The project's identity and its fixture purpose, which is the business basis for F-001 through F-005 |
| F-001, F-002, F-003 | §1.2.2 | Primary capabilities, component inventory and the runtime defaults the requirements treat as fixed |
| F-001, F-002 | §1.2.3 | Success criteria and the recorded gap that no automated gate exists |
| All | §1.3.1 | In-scope features and key technical requirements that these requirement IDs make testable |
| All | §1.3.2 | Out-of-scope capabilities, which explain why no requirement covers routing, auth, TLS, configuration, observability, tests or deployment |
| F-002, F-004 | §1.1.3 | Stakeholders: local-only consumers, which is why the loopback bind and zero-install packaging are sufficient |
| All | §2.1, §2.2, §2.3, §2.4 | Feature metadata, requirement statements, coupling and implementation considerations respectively |

Sections of this specification that address architecture, data design and operational procedures are outside the scope of this section; the requirement identifiers above are the anchors those sections should cite when they describe these features.

### 2.5.3 Requirement Version Register

| Requirement group | Version | Baseline commit | Status |
|---|---|---|---|
| F-001-RQ-001 to F-001-RQ-005 | 1.0 | `5313c12` | Current; no revision exists |
| F-002-RQ-001 to F-002-RQ-004 | 1.0 | `5313c12` | Current; no revision exists |
| F-003-RQ-001 to F-003-RQ-004 | 1.0 | `5313c12` | Current; no revision exists |
| F-004-RQ-001 to F-004-RQ-004 | 1.0 | `5313c12` | Current; the two manifest defects are recorded, not revised |
| F-005-RQ-001 to F-005-RQ-002 | 1.0 | `5313c12` | Current; no revision exists |

Every requirement is version 1.0 because the repository contains a single commit: there is no earlier definition to supersede and no later change to record. Any future change to `server.js`, `package.json`, `package-lock.json` or `README.md` that alters an acceptance criterion in §2.2 would require the affected requirement group to be re-baselined, and the README's instruction not to modify the checkout [README.md:2] means such a change would also need to be justified against the fixture's purpose.


## 2.6 References

Every claim in this section rests on the four tracked files of the repository root or on first-hand execution of the project on the host runtime. No external or web source was consulted.

- `server.js` — the entire runtime and the evidence for F-001, F-002 and F-003: the single `require('http')`, the `hostname = '127.0.0.1'` and `port = 3000` constants (lines 3-4), the inline handler setting `statusCode`, `Content-Type` and the 14-byte body (lines 6-10), and the `listen` callback that logs the readiness line (lines 12-14).
- `package.json` — the manifest underlying F-004: name `hello_world`, version `1.0.0`, description, author `hxu`, MIT license, no dependency or `engines` field, the stale `main: "index.js"` (line 5) and the placeholder `test` script that exits `1` (line 7).
- `package-lock.json` — `lockfileVersion: 3` with a single root package record and no `resolved`, `integrity` or `node_modules` entry, establishing the empty dependency graph.
- `README.md` — the two-line notice underlying F-005: the heading `# hao-backprop-test` and the sentence "test project for backprop integration. Do not touch!".
- Repository root (`""`) — confirms the tree holds exactly these four files and no folder, which makes the feature catalog in §2.1 exhaustive.
- `.git/` — the single commit `5313c12` ("Add files via upload", 40 insertions across the four files) that constitutes the version 1.0 baseline in §2.5.3.

Observed by executing the project rather than by reading it, on Node.js `v22.23.5` with npm `11.21.3`: `GET /`, `POST /nonexistent?q=1` with a request body and `DELETE /a/b/c` with a custom header all returned `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 14` and a byte-identical `Hello, World!\n` body; 20 concurrent requests produced one unique body checksum; a connection to the host's non-loopback address and to `[::1]` was refused while `127.0.0.1` and `localhost` answered; `PORT=4000 HOST=0.0.0.0 node server.js --port 4000` still bound `127.0.0.1:3000`; a second instance failed with `EADDRINUSE` and exit code `1`; `SIGTERM` ended the process with no further output; `npm start` fell back to `node server.js`; `npm test` printed `Error: no test specified` and exited `1`; `npm install --dry-run --offline` reported `up to date`; `npm ls` reported an empty tree; a keep-alive benchmark of 2,000 requests completed in 126.0 ms with a 149-byte header block, 61,164 KB resident memory and no additional log output; and `git status --porcelain` remained empty throughout.


# 3. Technology Stack

## 3.1 Programming Languages

The repository is written in exactly one programming language. JavaScript on the Node.js runtime is the only way the artifact is expressed, and JSON is the only other notation present, used for the npm manifest and lockfile. No compiled language, template language, stylesheet language or query language appears anywhere in the tree.

### 3.1.1 Languages by Platform and Component

| Component | Language | Edition / module format | Evidence |
|---|---|---|---|
| HTTP service (`server.js`) — the entire runtime | JavaScript (ECMAScript) | CommonJS; ES2015-era syntax only (`const`, arrow function, template literal) | `const http = require('http')` [server.js:1]; handler `(req, res) => { … }` [server.js:6]; template literal [server.js:13] |
| Package manifest | JSON | npm manifest schema | [package.json:1-11] |
| Dependency lockfile | JSON | `lockfileVersion: 3` | [package-lock.json:1-13] |
| Automated test step | POSIX shell fragment executed by npm's script shell | `echo "…" && exit 1` | [package.json:7] |
| Project notice | Markdown | — | [README.md:1-2] |
| Client / front-end, mobile, native, desktop | **None** | — | No HTML, CSS, JSX, TSX, Swift, Kotlin, Objective-C or Electron artifact exists; the tree holds four files |
| Persistence, reporting, analytics, infrastructure code | **None** | — | No SQL, Terraform, Dockerfile, YAML or pipeline file exists |

**Module format.** The single source file is CommonJS: it loads its dependency through `require` and exports nothing (no `module.exports`, no `export`) [server.js:1-14]. The manifest declares no `type` field, so Node.js applies its CommonJS default to `.js` files [package.json:1-11]. No `import`, `export`, dynamic `import()` or `require`-of-ESM appears, so the package is not a dual-format package and needs no transpilation.

**Language surface actually exercised.** Module-level `const` bindings, an arrow function used as an `http` request listener, property assignment on the response object, one `setHeader` call, one `end` call, a string literal with an escape sequence, a template literal, a `console.log` call, and a callback passed to `listen` [server.js:1-14]. The file contains no class, no `async`/`await`, no `Promise`, no generator, no optional chaining, no nullish coalescing, no destructuring, no type annotation, no JSDoc block and no comment of any kind; it is 14 lines of which 11 are non-blank.

### 3.1.2 Selection Criteria and Justification

| Criterion | How JavaScript on Node.js satisfies it | Why an alternative was not taken |
|---|---|---|
| Zero install footprint | The language runtime also supplies the HTTP server primitive (`http`), so the artifact needs no package at all to serve traffic [server.js:1-6] | Any other stack would require a web framework, a WSGI/ASGI server and a package index to be reachable before the first request |
| Determinism of the fixture | One language, one file, one literal: the response bytes are fixed at source [server.js:9] | A templating or config-driven language would reintroduce variability the fixture exists to exclude (§1.1.2) |
| Source-to-runtime identity | Node.js executes the checked-in file directly; no compile, bundle or transpile stage stands between the repository and the running process | A typed or compiled language would add a build artifact that could drift from source |
| Reviewability | The complete behaviour fits in 14 lines, so a reviewer can verify determinism without tooling [server.js:1-14] | More expressive stacks buy features that the requirements do not contain (§1.3.2) |
| CommonJS rather than ES modules | `.js` with no `type` field is CommonJS by default, so the file runs with no build or extension change [package.json:1-11] | Choosing ESM would require either `"type": "module"` in the manifest or `.mjs` naming, a change with no behavioural benefit for one file |
| No TypeScript | No compiler, no `tsconfig`, no type packages, no emitted output | Static checking would add a devDependency tree and a build step to protect 11 non-blank lines |

JavaScript is therefore not a preference expressed in the repository but the only language the repository contains: the sole executable artifact is one `.js` file [server.js:1-14] and the only declared script is a shell fragment for the npm placeholder test [package.json:7].

### 3.1.3 Constraints and Dependencies

| Constraint | Statement | Consequence | Evidence |
|---|---|---|---|
| Runtime requirement | A Node.js runtime capable of executing the built-in `http` module, with CommonJS `require` | Without Node.js the artifact cannot run at all; there is no alternative entry point | [server.js:1] |
| Unpinned runtime version | The manifest declares no `engines` field, so npm and Node.js enforce no version range | Any Node.js release is accepted; nothing warns an operator running an unsupported one | [package.json:1-11]; `engines` verified absent |
| Validated runtime only | Execution was verified on Node.js **v22.23.5** | Other versions are untested; response headers the runtime adds are version-dependent (§2.4 A-04) | observed `node --version` |
| Observed runtime's support window | Node.js 22 occupies the Maintenance LTS phase, with support ending 2027-04-30 | The version in use is supported today but has a dated horizon; the repository records no upgrade path | [web] Node.js Release Working Group schedule |
| Language edition available | Node.js 22 embeds V8 12.4, whose JavaScript baseline is ECMAScript 2024 | The code uses only ES2015 features, so no construct in the repository depends on a recent edition — the edition constraint comes from the chosen schedule, not from the source | [server.js:1-14]; [web] V8 12.4 / ECMA-262 15th edition |
| Toolchain for package operations | npm CLI, observed at **11.21.3** | Needed only for `npm start`/`npm test`/lockfile handling; `node server.js` runs the service without npm | observed `npm --version` |
| Version pairing note | Node.js 22.x distributions normally bundle npm 10; npm 11 ships with the Node.js 24 and 26 lines and supports Node.js `^20.17.0 || >=22.9.0` | The observed Node.js 22.23.5 + npm 11.21.3 pairing is supported but is not the vendor-default combination, so the environment, not the manifest, defines it | [web] npm 11.0.0 release notes; Node.js download archive |
| Absent quality tooling | No linter, formatter, type checker or editor configuration exists in the tree | Correctness of the response contract rests on the source alone; nothing mechanically constrains an edit | root inventory: `README.md`, `package-lock.json`, `package.json`, `server.js` |
| Change constraint | The README instructs that the checkout not be touched | Language-level improvements (type annotations, ESM, linting) are out of bounds for this artifact | [README.md:2] |


## 3.2 Frameworks & Libraries

The application uses no application framework. Its entire HTTP surface comes from one built-in Node.js core module, and no supporting third-party library is present, declared or locked. The stack therefore has three layers only: the source file, the core `http` module that ships with the runtime, and the operating-system socket.

### 3.2.1 Core Frameworks

| Layer | Selection | Version | Source of the code | Evidence |
|---|---|---|---|---|
| HTTP server | Node.js core module `http` | Versioned with the runtime — Node.js **v22.23.5** in the inspected environment; the module carries no independent version | Node.js standard library, not a package | `const http = require('http')` [server.js:1]; `http.createServer(...)` [server.js:6] |
| Application / web framework | **None** (no Express, Koa, Fastify, Hapi, NestJS, Flask, Django, Rails equivalent) | — | — | No framework appears in the manifest or lockfile [package.json:1-11], [package-lock.json:1-13]; the handler reads no request data [server.js:6-10] |
| Rendering / templating | **None** | — | — | The body is one string literal [server.js:9] |
| Test framework | **None** | — | — | `test` is the npm-init placeholder [package.json:7] |
| Front-end / mobile framework | **None** | — | — | No client asset, bundler config or native project file exists |

```mermaid
flowchart TB
    subgraph Proc["Single Node.js v22.23.5 process — node server.js"]
        App["server.js — CommonJS application code, 14 lines"]
        Core["Core module: http — createServer only"]
        Sock["TCP listener on 127.0.0.1:3000 — HTTP/1.1, no TLS"]
    end
    subgraph Absent["Absent from the repository"]
        Fw["Web framework (Express, Koa, Fastify)"]
        Mw["Router, middleware, templating"]
        Lib["Third-party library of any kind"]
        Sec["https, http2 or tls modules"]
    end
    Host["Host operating system and Node.js runtime supplied by the operator"]
    App --> Core
    Core --> Sock
    Sock --> Host
```

### 3.2.2 Supporting Libraries and API Surface Used

The core `http` module exposes 20 members; exactly one of them is used, and the request object is never dereferenced.

| API element | Kind | Use in the repository | Evidence |
|---|---|---|---|
| `http.createServer` | Core module function | Creates the single server instance | [server.js:6] |
| `res.statusCode` | Response property | Set to `200` on every response | [server.js:7] |
| `res.setHeader` | Response method | Called once, with `Content-Type: text/plain` | [server.js:8] |
| `res.end` | Response method | Writes the 14-byte literal `Hello, World!\n` and completes the response | [server.js:9] |
| `server.listen` | Server method | Binds `127.0.0.1:3000` and registers the readiness callback | [server.js:12] |
| `console.log` | Runtime global (not a module) | Emits the single startup line | [server.js:13] |
| `req` | Request object | **Never read** — method, path, headers, query and body have no effect | [server.js:6-10] |

No other module is imported, so there is no supporting-library inventory to record: no body parser, no logger, no configuration loader, no HTTP client, no validation library, no ORM, no metrics or tracing SDK, no polyfill and no shim. There is also no transitive library, because there are no direct dependencies (§3.3).

### 3.2.3 Compatibility Requirements

| Requirement | Statement | Evidence |
|---|---|---|
| Stable core API | Every API element used predates modern Node.js and is non-experimental; the server starts without flags | [server.js:1-14]; startup produced the readiness line with no warning |
| CommonJS resolution | `require('http')` always yields the built-in module, never a similarly named package, because core modules take precedence in resolution | [server.js:1]; `require.resolve('http')` returned `http` |
| Protocol ceiling | HTTP/1.1 only. The chosen module offers no TLS entry point — `createSecureServer` is not among its exports — and HTTP/2 lives in the separate `node:http2` module, which is not imported | [server.js:1]; HTTPS request to the listener returned no response (curl `http_version` 0, code 000) |
| Runtime-added headers | The application sets exactly one header; the runtime adds `Date`, `Connection`, `Keep-Alive` and `Content-Length` on the wire | Response observed as `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14` |
| Header assertions | Because those headers are generated by the runtime, a caller must assert the status, content type and body rather than an exact header set | [server.js:7-9]; ties to assumption A-04 in §2.4.6 |
| No framework lifecycle hooks | No middleware ordering, error middleware, body-size limit, request timeout or CORS layer exists to configure or depend on | [server.js:1-14] |
| Address family | The bind address is the IPv4 literal `127.0.0.1`, so the listener is IPv4-loopback only | [server.js:3], [server.js:12] |

### 3.2.4 Justification of Choices

| Decision | Justification from the repository's own requirements | Cost accepted |
|---|---|---|
| Use the core `http` module instead of a web framework | Every capability the system delivers — fixed status, fixed header, fixed body, fixed bind — is expressible in three statements [server.js:7-9]. A framework's distinguishing features (routing, middleware, templating, content negotiation, body parsing) have no consumer because `req` is never read [server.js:6-10] | No framework-provided logging, error handling, request timeouts or graceful shutdown; §2.4 records each of those as an observed gap |
| No supporting library at all | The fixture's value rests on byte-identical output and zero setup cost (§1.1.2, §1.1.4); each library would add install time, audit surface and upgrade churn to protect behaviour that is already three statements | No structured logging, no config loader, no validation helpers — none of which the requirements call for (§1.3.2) |
| No test framework | Adding one would introduce the repository's first dependency and still not change the served bytes | No regression gate exists: `npm test` prints `Error: no test specified` and exits `1` [package.json:7] |
| No compatibility layer or polyfill | The code uses ES2015 syntax and core APIs available across supported Node.js releases, so nothing needs down-levelling or shimming | An operator on an unusual runtime gets no diagnostic from the manifest, which declares no `engines` [package.json:1-11] |
| Framework choice deferred entirely | The README forbids modification, so no framework evaluation is planned, specified or scoped in the tree [README.md:2] | If routing, authentication or persistence were ever required, the framework decision would be open rather than settled |


## 3.3 Open Source Dependencies

The dependency surface is empty. No third-party or open-source package is declared, locked, installed or imported, and package installation therefore resolves nothing from the network.

### 3.3.1 Dependency Inventory

| Measure | Value | Evidence |
|---|---|---|
| `dependencies` | none — the field is absent | [package.json:1-11] |
| `devDependencies`, `peerDependencies`, `optionalDependencies` | none — all absent | [package.json:1-11] |
| Packages recorded in the lockfile | zero; the `packages` map holds one key, `""`, the project root itself | [package-lock.json:6-12] |
| Installed packages | zero; `npm ls --depth=0` reports `hello_world@1.0.0` with an empty tree, and no `node_modules` directory exists | observed |
| Transitive packages | zero, by construction — nothing to expand | [package-lock.json:1-13] |
| Imports in source | one, and it is a core module | `const http = require('http')` [server.js:1] |
| Install-time network traffic | none; `npm install --dry-run` reported `up to date` and created nothing | observed |

### 3.3.2 Registry, Lockfile and Resolution

| Aspect | Value | Evidence |
|---|---|---|
| Package registry | `https://registry.npmjs.org/` — the CLI default, inherited from npm configuration rather than declared in the project; the repository contains no `.npmrc` | observed `npm config get registry`; root inventory has no `.npmrc` |
| Registry usage | none — no `resolved` URL is recorded, so the registry is never contacted for a package | [package-lock.json:6-12] |
| Lockfile format | `lockfileVersion: 3`, `requires: true` | [package-lock.json:4-5] |
| Lockfile semantics | Version 3 is the format written by npm 9 and later; entries for installed packages would appear as `node_modules/<name>` keys carrying `resolved` and `integrity` fields. No such key exists, so there is no version to pin and no hash to verify | [package-lock.json:6-12]; [web] npm `package-lock.json` documentation |
| Root package record | The lockfile restates `name`, `version` and `license` for the root only, duplicating the manifest | [package-lock.json:7-11] |
| Resolution outcome | `npm install` and `npm ci` both complete without contacting the registry: there is nothing to resolve, so the resulting tree is the root package alone | observed `npm install --dry-run`; [package-lock.json:1-13] |

```mermaid
flowchart LR
    Man["package.json — no dependencies, devDependencies, engines or type field"]
    Lock["package-lock.json — lockfileVersion 3, packages map holds the root key only"]
    Resolve["npm install / npm ci — resolves hello_world@1.0.0"]
    Tree["node_modules not created — dependency tree empty"]
    Run["Process start — imports core http only"]
    Man --> Lock --> Resolve --> Tree --> Run
```

### 3.3.3 Supply-Chain and Licensing Implications

| Implication | Position of this repository | Evidence |
|---|---|---|
| Install-time code execution | None — no package can ship a `postinstall` or other lifecycle script because no package is installed | [package.json:1-11] |
| Transitive vulnerability exposure | Zero: there is no dependency graph for an advisory to reach | [package-lock.json:6-12] |
| Provenance and integrity verification | Nothing to verify — the lockfile carries no `integrity` hash precisely because it records no package | [package-lock.json:6-12] |
| Lockfile currency | The lockfile is in the current format (`lockfileVersion: 3`), so any future dependency would be recorded with `resolved` and `integrity` rather than trusted loosely | [package-lock.json:4] |
| Project licensing | MIT, declared in both the manifest and the lockfile's root record; the author is recorded as `hxu` | [package.json:9-10], [package-lock.json:10] |
| Third-party licence obligations | None inside the repository: no third-party licence text, `NOTICE`, attribution file or vendored source exists, because no third-party code is present | root inventory: `README.md`, `package-lock.json`, `package.json`, `server.js` |
| Runtime supplied, not vendored | The Node.js runtime, including the `http` module the service depends on, is provided by the host operator and is not part of the repository's dependency graph | [server.js:1]; no runtime binary or vendored copy in the tree |
| Registry trust | Not exercised — a compromised or unreachable registry would not affect installation or startup, since resolution short-circuits | observed dry-run installation |
| Cost of the empty graph | No regression gate exists, because the placeholder `test` script deliberately avoids installing a runner | [package.json:7]; §2.4.5 |


## 3.4 Third-Party Services

No third-party service is integrated, called or configured. The process makes no outbound connection of any kind, so the only external system it depends on is the host's own Node.js runtime.

### 3.4.1 External APIs and Integrations

| Category | Selection | Evidence |
|---|---|---|
| External HTTP/REST/GraphQL APIs | **None** | The only use of the `http` module is `createServer` — the server side [server.js:1], [server.js:6]; no client request is ever constructed |
| RPC, webhook or message-broker integrations | **None** | No such client is imported; no broker address appears in the tree [server.js:1-14] |
| Identity provider or directory | **None** (no Auth0, Cognito, Okta, LDAP or OAuth flow) | No identity concept exists in the source; every local request is answered identically [server.js:6-10]; §2.4.4 records the loopback bind as the only access control |
| Monitoring, APM, error tracking or log shipping | **None** | The single output is `console.log` to standard output [server.js:13]; no SDK, DSN, endpoint or agent configuration exists |
| Cloud platform services (compute, storage, queue, secret manager) | **None** | No cloud SDK, credential, region or resource identifier appears; the listener is a host process on loopback [server.js:3-4] |
| Payment, messaging, email, SMS or analytics providers | **None** | No such integration exists in the tree |
| Public npm registry | Configured at the npm CLI level (`https://registry.npmjs.org/`) but **not exercised**: installation resolves nothing and runtime startup imports only a core module (§3.3.2) | observed `npm config get registry`; [server.js:1] |

Corroborating absence: a search of the source for outbound or filesystem facilities (`fetch`, `https`, `tls`, `http2`, `net.`, `socket.`, `dns.`, `child_process`, `fs.`, `process.`) returns no match, and `Buffer` and `eval` are likewise absent [server.js:1-14]. The process has no mechanism to reach a third party even if one were configured.

### 3.4.2 Authentication, Monitoring and Cloud Services

| Service class | Current state | Security and operational consequence | Evidence |
|---|---|---|---|
| Authentication / authorization | No provider, no session store, no token validation, no API key | Trust is granted by network position alone: any process on the host that can reach the loopback socket is served | [server.js:3], [server.js:12]; §2.4.4 |
| Transport security / certificates | No TLS termination, no certificate, no proxy in front | Traffic is plain HTTP and stays unencrypted; tolerable only because the socket is loopback-only | [server.js:1]; HTTPS probe to the listener returned no response |
| Application monitoring | No metrics, traces, health or readiness endpoint; readiness is inferred from one stdout line | Nothing about served traffic is observable after startup; a consumer must tail stdout or poll the socket | [server.js:13]; §1.3.2 |
| Log aggregation | None — stdout only, no shipper or sink configured | Logs exist only where the operator redirects them; the process itself writes one line per lifetime | [server.js:13] |
| Secret management | None needed and none possible: no credential, key or endpoint is read, and environment variables are never consulted | No secret-store integration, rotation path or injection surface exists; equally, no configuration can be supplied at runtime | no `process.*` reference in [server.js:1-14]; §2.4.1 |
| Cloud infrastructure | None — no provider account, region, IAM role or managed service is referenced | Deployment is a host process (§3.6.5); there is no cloud dependency to provision or reconcile | [server.js:1-14]; root inventory |

### 3.4.3 Integration Requirements

| Requirement | Status | Evidence |
|---|---|---|
| API keys, client secrets or OAuth client registration | None required | [server.js:1-14] |
| Egress firewall rules, allowlists or proxy configuration | None required — nothing is dialled outward | no outbound facility in source |
| Vendor quotas, rate limits or SLAs to track | None — no vendor is contracted | — |
| Data-processing agreement or vendor data-sharing review | None triggered: nothing leaves the host, and no request data is captured | [server.js:6-10], [server.js:13] |
| Credential rotation, certificate renewal or endpoint versioning | None in place, none needed | §2.4.4 |
| Contract or interface documentation for a consumer | The HTTP response contract only: `200`, `Content-Type: text/plain`, `Hello, World!\n` | [server.js:7-9] |

The consequence is a stack with no external contract to monitor and no third-party failure mode: if every external service on the host's network were unreachable, the fixture would behave identically. The mirror image is that no external party can observe it, which matches its fixture role rather than contradicting it (§1.1.2).


## 3.5 Databases & Storage

No database, cache, broker or storage service is used, and the process persists nothing — not to disk, not to a network service, and not to a file. The only state is held in the process's own memory for the lifetime of the process.

### 3.5.1 Primary and Secondary Databases

| Store class | Selection | Evidence |
|---|---|---|
| Primary relational or document database | **None** (no MongoDB, PostgreSQL, MySQL, SQLite, DynamoDB or equivalent) | No database driver is imported and no dependency is declared [server.js:1], [package.json:1-11] |
| Secondary / read-replica / analytical store | **None** | No second data source exists to replicate to |
| Embedded store | **None** — no SQLite file, no LevelDB directory, no embedded key-value store | The tree contains four files and no data artifact [server.js:1-14] |
| Schema, migrations or seed data | **None** | No DDL, migration directory or fixture file exists |
| Connection pool, credentials, TLS to a datastore | **None** | No connection string, host, user or password appears anywhere in the tree |
| Message broker or queue | **None** | No client for a queue is imported [server.js:1] |

### 3.5.2 Data Persistence Strategy

The persistence strategy is "none", and the repository's state is small enough to enumerate in full.

| State item | Type | Lifetime | Evidence |
|---|---|---|---|
| `hostname` | Module-level `const`, `'127.0.0.1'` | Process lifetime; re-created from source on each start | [server.js:3] |
| `port` | Module-level `const`, `3000` | Process lifetime | [server.js:4] |
| `server` | The `http.Server` handle and its bound socket | Process lifetime | [server.js:6], [server.js:12] |
| Request-derived data | **None** — `req` is never read, so nothing from a request is retained, echoed or written | — | [server.js:6-10] |
| Files written at runtime | **None** — `fs` is never imported | — | no `fs.` reference in [server.js:1-14] |

Consequences that follow directly from the absence of persistence:

| Concern | Position | Evidence |
|---|---|---|
| Backup, restore and point-in-time recovery | Not applicable — there is no dataset to protect | [server.js:1-14] |
| Data retention, deletion and residency | Not applicable — no data leaves the process, and none is written | [server.js:6-10] |
| Restart behaviour | Nothing is lost and nothing is warmed: a restart re-establishes the same constants and the same listener | [server.js:3-4], [server.js:12] |
| Data-volume growth under load | None — the process stores no request, session or counter, and resident memory was stable after 2,000 requests | §2.4.3; [server.js:1-14] |
| Multi-instance consistency | Trivially consistent: replicas share no state, so they cannot diverge | [server.js:1-14] |
| Latency contribution | Zero — the response path performs no I/O of any kind, which is why measured mean latency reduced to a single socket write (0.063 ms at 15,875 requests/s on the inspected host) | §2.4.2; [server.js:6-10] |
| Failure modes | No connection loss, pool exhaustion, deadlock or migration failure is possible | [server.js:1-14] |

### 3.5.3 Caching and Storage Services

| Facility | Selection | Evidence |
|---|---|---|
| Application cache (in-process) | **None** — the response body is a source-level literal, so there is nothing to cache | [server.js:9] |
| Distributed cache (Redis, Memcached) | **None** | No client imported, no dependency declared [server.js:1], [package.json:1-11] |
| CDN or edge cache | **None** — the listener is loopback-only, so no edge can front it | [server.js:3] |
| Object or blob storage (S3 or equivalent) | **None** | No SDK, bucket or key in the tree |
| File-system storage, uploads or downloads | **None** — no upload handling, no static-file serving, no path construction | [server.js:6-10]; §2.4.4 |
| Transport-level reuse | The only reuse mechanism in play is HTTP/1.1 keep-alive, provided by the runtime rather than the application; responses carry no cache directives beyond the implicit default | observed `Connection: keep-alive`, `Keep-Alive: timeout=5`; the handler sets one header only [server.js:8] |
| Cache invalidation strategy | Not applicable: the served value cannot change without a source edit and a process restart | [server.js:9] |


## 3.6 Development & Deployment

Development and deployment are reduced to two tools — a Node.js runtime and the npm CLI — operating on a source checkout. There is no build step, no container, no pipeline and no provisioned infrastructure; the artifact runs directly from the files a developer checked out.

### 3.6.1 Development Tools

| Tool | Version | Role in this project | Evidence |
|---|---|---|---|
| Node.js runtime | **v22.23.5** (observed); no `engines` range declared, so nothing is pinned | Executes `server.js`; supplies the `http` module the service is built on | observed `node --version`; [server.js:1]; `engines` absent from [package.json:1-11] |
| npm CLI | **11.21.3** (observed) | Reads the manifest and lockfile, runs the `test` script, provides the `start` fallback, writes `lockfileVersion: 3` | observed `npm --version`; [package.json:6-8], [package-lock.json:4] |
| Git | host client | Version control; the checkout carries a single commit `5313c12` ("Add files via upload"), plus remote branches including `origin/main` and dated branches such as `23-Oct`, `27-Oct` and `15_Dec` | `git log`, `git branch -a` |
| Linter, formatter, editor configuration | **None** | No `.eslintrc`, Prettier, EditorConfig or equivalent file exists | root inventory |
| Type checker | **None** | No TypeScript, `tsconfig` or `checkJs` configuration | root inventory |
| Test runner or assertion library | **None** | The `test` script is the npm-init placeholder that prints `Error: no test specified` and exits `1` | [package.json:7] |
| Debugger, profiler or inspector configuration | **None** | No launch configuration or `--inspect` usage in the tree | [server.js:1-14] |
| Environment manager (nvm, Volta, asdf) | **None** | No `.nvmrc`, `.node-version` or tool-version file | root inventory |

Version pairing note: Node.js 22.x distributions normally bundle npm 10, while npm 11 was released on 2024-12-16 and supports Node.js `^20.17.0 || >=22.9.0` [web]. The inspected environment pairs Node.js 22.23.5 with npm 11.21.3, a supported but non-default combination, so the toolchain versions come from the machine rather than from the repository.

### 3.6.2 Build System

| Aspect | State | Evidence |
|---|---|---|
| Build, compile, bundle, minify or transpile step | **None** — source is executed as written | [server.js:1-14] contains valid CommonJS that Node.js runs directly |
| `build` script | **None declared** — the manifest's single script is `test` | [package.json:6-8] |
| Build output / `dist` directory | **None** — the repository's own files are the deployable artifact | root inventory |
| Source maps, bundler or loader configuration | **None** | no such configuration file exists |
| Artifact versioning | The manifest `version` `1.0.0` is the only version marker; nothing produces or publishes an artifact | [package.json:3] |
| Library entry point | `main` names `index.js`, which does not exist, so the package is not consumable as a library and no publish pipeline could produce one | [package.json:5]; tree holds only `server.js` |
| Rationale | A build stage would add tooling and a second artifact to keep aligned with a 14-line file, against the install-free posture recorded in §1.1.2 | [server.js:1-14] |

### 3.6.3 Containerization

| Aspect | State | Evidence |
|---|---|---|
| Dockerfile / `docker-compose` / `.dockerignore` | **None** | root inventory: `README.md`, `package-lock.json`, `package.json`, `server.js` |
| Container orchestration (Kubernetes, ECS, Nomad) | **None** — no manifest, chart or task definition | root inventory |
| Container registry or image tag | **None** | no reference to an image anywhere in the tree |
| Isolation currently achieved | Only the loopback bind: the process is reachable from the local machine and from nowhere else | [server.js:3], [server.js:12] |
| Portability consequence | Packaging this artifact would require a source edit rather than environment injection, because the address and port are `const` values and no environment variable is read | [server.js:3-4]; §2.4.1 |

### 3.6.4 CI/CD

| Aspect | State | Evidence |
|---|---|---|
| CI platform configuration | **None** — no GitHub Actions workflow, Jenkinsfile, GitLab CI, CircleCI or Azure Pipelines file exists | root inventory; no `.github` directory |
| Automated quality gate | **None effective** — the only candidate script fails by design: `npm test` prints `Error: no test specified` and exits `1` | [package.json:7] |
| Pipeline-stage integration evidence | **None** — the single commit (`5313c12`) was uploaded directly; there is no history of a pipeline acting on the repository | `git log` |
| Dependency caching or lockfile validation in a pipeline | **None** — nothing consumes `package-lock.json` automatically | [package-lock.json:1-13] |
| Delivery mechanism | **Manual** — an operator starts the process on the host (§3.6.5) | [server.js:12-14] |
| Infrastructure as code | **None** — no Terraform, CloudFormation, Pulumi or Ansible file exists | root inventory |
| Practical warning for a future pipeline | Wiring `npm test` into a pipeline today would make every run fail, so the placeholder must be replaced before CI can pass | [package.json:7] |

### 3.6.5 Runtime and Deployment Model

| Property | Behaviour | Evidence |
|---|---|---|
| Start command | `node server.js`; `npm start` also works because npm falls back to `node server.js` when no `start` script is declared and `server.js` exists | observed npm output lines `> hello_world@1.0.0 start` then `> node server.js`; [package.json:6-8] |
| Process model | One foreground process, one listening socket, no workers, no child processes | [server.js:1-14] |
| Readiness signal | A single stdout line, `Server running at http://127.0.0.1:3000/`, printed once the listener is bound | [server.js:12-14] |
| Configuration surface | None: address and port are module-level constants that no environment variable, argument or file overrides | [server.js:3-4]; no `process.*` reference |
| Instances per host | One — a second bind fails with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` and exits non-zero | observed |
| Shutdown | No signal handler and no connection draining; termination follows the runtime default | [server.js:1-14] |
| Supervision | No service unit, process manager or restart policy is provided | root inventory |
| Ingress path | Direct to the process on loopback; no reverse proxy, load balancer or TLS terminator | [server.js:3], [server.js:12] |
| Startup cost | No build, install or migration step precedes the bind; startup is bind-then-log | [server.js:12-14] |

```mermaid
flowchart LR
    subgraph Dev["Developer workstation"]
        Checkout["git checkout — 4 tracked files at commit 5313c12"]
        Node["node server.js — no build step"]
        Npm["npm start — npm fallback to node server.js"]
        Test["npm test — placeholder, exit code 1"]
    end
    subgraph Host["Host machine"]
        Proc["Single foreground process — logs to stdout"]
        Sock["Listener on 127.0.0.1:3000"]
    end
    subgraph Absent["Not present in the repository"]
        Img["Dockerfile / image registry"]
        Pipe["CI workflow / pipeline definition"]
        IaC["Terraform / cloud provisioning"]
        Sup["Service unit / process supervisor"]
    end
    Checkout --> Node
    Node --> Proc
    Checkout --> Npm
    Npm --> Proc
    Checkout --> Test
    Proc --> Sock
```

### 3.6.6 Reconciliation with the Reference Default Stack

The specification supplies a reference default stack. None of its items is implemented in this repository, and documenting them as chosen technologies would misstate the system. The table records, per item, what exists in its place.

| Reference default item | Implemented here? | What the repository actually contains | Evidence |
|---|---|---|---|
| Cloud platform: AWS | No | Runs as a host process with no cloud account, SDK, region or managed service referenced | [server.js:1-14]; root inventory |
| Containerization: Docker | No | No container definition of any kind; the process runs on the host | root inventory |
| Infrastructure as code: Terraform | No | No provisioning file; the only deployment artifact is the source checkout | root inventory |
| CI/CD: GitHub Actions | No | No workflow file; delivery is a manual process start | root inventory; [server.js:12-14] |
| Backend language: Python | No | JavaScript (CommonJS) in `server.js` | [server.js:1-14] |
| Backend framework: Flask | No | Node.js core `http` module only; no web framework | [server.js:1], [server.js:6] |
| Authentication: Auth0 | No | No identity provider, token flow or session concept | [server.js:6-10]; §2.4.4 |
| Database: MongoDB | No | No database, driver or connection string | [server.js:1], [package.json:1-11] |
| AI framework: LangChain | No | No AI, model-provider or agent code at all | [server.js:1-14] |
| Web front end: React with TypeScript | No | No client asset, bundler, JSX/TSX or TypeScript configuration | root inventory |
| CSS framework: TailwindCSS | No | No stylesheet, no markup, no build pipeline that could process CSS | root inventory |
| Mobile/cross-platform: React Native with TypeScript | No | No mobile project, dependency or manifest | root inventory |
| iOS: Swift | No | No native iOS code or project file | root inventory |
| Android: Kotlin | No | No native Android code or Gradle configuration | root inventory |
| macOS: Objective-C | No | No native macOS code or Xcode project | root inventory |
| Desktop: ElectronJS | No | No Electron dependency, main process or packaging configuration | [package.json:1-11] |

The as-built stack is therefore: **JavaScript (CommonJS) on Node.js v22.23.5, serving HTTP/1.1 on `127.0.0.1:3000` through the core `http` module, packaged by npm 11.21.3 with a `lockfileVersion: 3` lockfile that pins no package, with no framework, no library, no service, no datastore, no build step, no container and no pipeline.** Adopting any item of the reference default stack would be new scope rather than a description of this system, and would conflict with the README's instruction not to modify the checkout [README.md:2].


## 3.7 References

Every technology statement in this section traces to one of the four tracked files, to the repository root's file inventory, or — for runtime lifecycle and lockfile-format facts only — to the vendor documentation listed below.

**Repository evidence**

- `server.js` — the sole executable source: the only import (`http`), the `127.0.0.1`/`3000` constants, the three-statement request handler, the response contract, and the single startup log line (lines 1-14).
- `package.json` — project name and version, description, the absent `dependencies`/`devDependencies`/`engines`/`type`/`start` fields, the stale `main: index.js` entry point, the npm-init placeholder `test` script, and the MIT licence (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3`, `requires: true`, and a `packages` map whose only key is the root `""`, proving that no package version, tarball URL or integrity hash is recorded (lines 1-13).
- `README.md` — the project label `hao-backprop-test` and the fixture constraint "Do not touch!" that bounds any stack change (lines 1-2).
- Repository root (`""`) — the complete file inventory establishing that exactly four files exist, with no build, container, CI, infrastructure, configuration, test or client artifact.

**External documentation**

- [web] Node.js Release Working Group — Release schedule (https://github.com/nodejs/Release) — Node.js 22 "Jod" is an LTS line in Maintenance LTS from 2025-10-21 with End-of-Life 2027-04-30, and identifies which lines carry npm 11.
- [web] Node.js 22 download archive (https://nodejs.org/en/download/archive/v22) and the v22 release announcement (https://nodejs.org/en/blog/announcements/v22-release-announce) — Node.js 22 embeds V8 12.4, and 22.x distributions bundle npm 10.
- [web] ECMA-262, 15th edition, June 2024 (https://ecma-international.org/publications-and-standards/standards/ecma-262/) — the ECMAScript 2024 baseline associated with V8 12.4.
- [web] npm CLI release v11.0.0 (https://github.com/npm/cli/releases/tag/v11.0.0) — npm 11's release date and its Node.js support range `^20.17.0 || >=22.9.0`.
- [web] npm documentation, `package-lock.json` (https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json) and `lockfile-version` configuration (https://docs.npmjs.com/cli/v11/using-npm/config) — `lockfileVersion: 3` is the format written by npm 9 and later, with per-package `resolved` and `integrity` entries.
- [web] Node.js v22 documentation, HTTP (https://nodejs.org/docs/latest-v22.x/api/http.html) and HTTP/2 (https://nodejs.org/docs/latest-v22.x/api/http2.html) — `http` is a core CommonJS module and HTTP/2 is a separate `node:http2` module, so the imported module provides no HTTP/2 or TLS entry point.


# 4. Process Flowchart

## 4.1 System Workflows

The repository implements one business process — answering an accepted request with a fixed payload — plus two supporting lifecycle processes: start-up with a socket bind, and termination. `server.js` contains no scheduled job, no message consumer, no background worker, no retry loop and no outbound call [server.js:1-14], so the workflows documented below are exhaustive for the checkout. Each behaviour described here was executed against the running process on Node.js `v22.23.5` with npm `11.21.3`, and the components referenced are the four files catalogued in §2.1.1.

Two structural facts govern every flow in this section. First, the request handler is a straight line of three statements that never reads `req`, so no request value can create a branch: method, path, query string, headers and body are all inert [server.js:6-10]. Second, the process holds no mutable state beyond the server handle, so no workflow can be resumed, retried or replayed from a checkpoint — every flow is a single-pass transition of a live process [server.js:1-14].

### 4.1.1 Core Business Processes

**Actors and touchpoints.** Four participants take part in the system's flows; only two are code.

| Actor | Role in the flow | Touchpoint | Evidence |
|---|---|---|---|
| Operator or supervisor | Starts the process and reads its readiness line | Shell invocation; standard output | [server.js:12-14]; §3.6.5 |
| Local HTTP client or integration harness | Issues the request that the fixture answers | TCP connection to `127.0.0.1:3000` | [server.js:3-4] |
| Node.js process running `server.js` | Binds the socket, answers requests, holds the constants | Its own event loop and stdout | [server.js:1-14] |
| Operating-system TCP stack and HTTP parser | Accepts connections, frames requests, rejects malformed input before the handler | Loopback interface; socket buffers | observed `400 Bad Request` for malformed input |

**End-to-end journey.** The complete journey from launch to served response has six stages. Nothing precedes stage 1 — there is no install, build, migration or dependency-resolution step the code requires [package.json:1-11].

| Stage | Actor | Action | Observable result | Evidence |
|---|---|---|---|---|
| 1. Launch | Operator | `node server.js`, or `npm start` which npm resolves to the same command because no `start` script is declared | Process starts; no output yet | [package.json:6-8]; observed `> node server.js` under `npm start` |
| 2. Initialise | Process | Loads the built-in `http` module, evaluates the `hostname`/`port` constants, registers the inline handler | No observable output | [server.js:1-10] |
| 3. Bind | Process | `server.listen(3000, '127.0.0.1', callback)` | Listener accepts loopback connections | [server.js:12] |
| 4. Announce | Process | The listen callback writes one line to stdout | `Server running at http://127.0.0.1:3000/` appears exactly once | [server.js:13]; observed |
| 5. Serve | Client and process | Client sends any request; the handler sets `statusCode`, one header and ends the response | `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!` + newline | [server.js:7-9]; observed for `GET /`, `POST /nonexistent?q=1` with a body, `DELETE /a/b/c` with a custom header, and `HEAD /x` |
| 6. Terminate | Operator or OS | `SIGTERM` / `SIGINT`, or a crash such as a failed bind | Process exits by signal; no shutdown message is printed | [server.js:1-14] holds no signal handler; observed `signal=SIGTERM` with stdout unchanged |

Stage 5 repeats for the life of the process. Because the listener is bound to `127.0.0.1` and no other interface, the journey is only reachable from the local machine: a request to the host's non-loopback address `100.64.48.16:3000` was refused (`curl` exit `7`) while `127.0.0.1:3000` answered `200` [server.js:3-4], satisfying F-002-RQ-002 (§2.2.3).

**Decision points.** The system has exactly four decision points, and none of them sits inside the application's request handler. This inventory is complete: a text search of `server.js` for `if`, `else`, `switch`, `try`, `catch`, `?`, `&&` and `||` returns no occurrence.

| # | Decision point | Location | Outcomes | Evidence |
|---|---|---|---|---|
| D1 | Does the bind succeed? | `server.listen` call at [server.js:12] | Success → readiness line and serving; failure → unhandled `error` event, exit code `1` | observed `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`, exit `1` |
| D2 | Does the runtime parser accept the request frame? | Node.js HTTP parser, before the handler | Valid → handler runs; malformed request line, invalid header, or HTTP/1.1 without `Host` → `400 Bad Request`, handler never runs | observed three `400` responses |
| D3 | Keep the connection open or close it? | Runtime, from HTTP version and `Connection` header | HTTP/1.1 without `Connection: close` → `keep-alive`, `Keep-Alive: timeout=5`; HTTP/1.0 or explicit close → `Connection: close` | observed both framings |
| D4 | Does a signal arrive? | Operating system, no application listener registered | `SIGTERM`/`SIGINT` → immediate termination by default disposition | observed termination by `SIGTERM` with no output |

D2 and D3 are properties of the Node.js `http` server the code instantiates, not of any statement the repository wrote; they appear in this inventory because they shape the observable flow, and they are stated as runtime behaviour rather than as application logic.

**Error handling paths.** Every failure mode the process can meet, and what the observable outcome is:

| Trigger | Flow | Observable outcome | Recovery available | Evidence |
|---|---|---|---|---|
| Port `3000` already bound | D1 fails; the `error` event has no listener, so Node.js throws from `node:events` | Stack trace on stderr naming `EADDRINUSE`, `errno -98`, `syscall listen`; exit code `1`; no readiness line | None in-process; the operator must free the port and restart | observed second-instance launch |
| Malformed request line or header | D2 fails inside the parser | `HTTP/1.1 400 Bad Request`, `Connection: close`, no body, no application code runs | Client may reconnect and retry; the process is unaffected | observed `NOTAMETHOD` and `Invalid header` probes |
| HTTP/1.1 request without `Host` | D2 fails inside the parser | `400 Bad Request` with `Transfer-Encoding: chunked` and a `0` terminator | Client resends with `Host` | observed |
| Client aborts mid-request, or connects then disconnects without sending | Connection torn down before a response is written | No response, no log line, process stays alive | None needed; a subsequent request was served `200` | observed abort-then-serve probe |
| Non-loopback connection attempt | Refused at the TCP layer before any application code | Connection refused | None by design; loopback bind is the only access control | observed `curl` exit `7` against `100.64.48.16:3000` |
| Termination signal | D4 applies | Process ends by signal; stdout still holds only the readiness line | Operator restarts the process manually; no supervisor is provided | observed `SIGTERM` |

The complete journey, its actors and its failure exits are shown below; the canonical versions of the per-feature and error diagrams follow in §4.4.

```mermaid
flowchart TD
    subgraph OpLane["Operator or supervisor"]
        OpLaunch["Start node server.js or npm start"]
        OpReadLine["Read stdout readiness line"]
        OpReady["Fixture available at 127.0.0.1:3000"]
        OpRestart["Restart process manually"]
    end
    subgraph ProcLane["Node.js process running server.js"]
        LoadMod["Load built-in http module - server.js line 1"]
        SetConsts["Evaluate hostname 127.0.0.1 and port 3000 - lines 3-4"]
        RegHandler["Register inline req/res handler - lines 6-10"]
        BindDecision{"Bind to 127.0.0.1:3000<br/>succeeds? - line 12"}
        BindError["Unhandled error event<br/>stack trace on stderr"]
        LogReady["console.log readiness - line 13"]
        ParseDecision{"Runtime parser accepts<br/>request frame?"}
        Reject400["Runtime answers 400 Bad Request<br/>handler never invoked"]
        Handler["Set statusCode 200, set Content-Type<br/>text/plain, res.end 14-byte literal - lines 7-9"]
        Idle["Event loop waits for next request"]
        ExitOne["Exit code 1"]
        ExitSig["Exit by signal, no shutdown message"]
    end
    subgraph ClientLane["Local HTTP client or harness"]
        CliSend["Send any request on loopback port 3000"]
        CliOk["Receive 200, text/plain, 14 bytes"]
        CliBad["Receive 400 with Connection close"]
    end
    subgraph StackLane["OS TCP stack and HTTP parser"]
        Accept["Accept connection on loopback"]
        Frame["Frame request, apply keep-alive rules"]
        Refuse["Refuse connection on non-loopback address"]
    end
    OpLaunch --> LoadMod --> SetConsts --> RegHandler --> BindDecision
    BindDecision -->|"success"| LogReady
    BindDecision -->|"EADDRINUSE"| BindError --> ExitOne --> OpRestart
    LogReady --> OpReadLine --> OpReady
    OpReady -.->|"fixture live"| CliSend
    CliSend --> Accept --> Frame --> ParseDecision
    ParseDecision -->|"valid"| Handler --> CliOk
    ParseDecision -->|"malformed"| Reject400 --> CliBad
    Handler --> Idle
    Idle -.->|"subsequent request"| Accept
    Refuse -.->|"off-host attempt"| CliBad
    ProcLane -.->|"SIGTERM or SIGINT"| ExitSig
```

**System interactions.** The interactions are the four edges of that diagram: operator-to-process (a shell invocation and a stdout line), client-to-process (a request and a response over loopback), process-to-stack (a bind and socket events), and operator-to-process again at termination. No interaction crosses the host boundary, and none is initiated by the process — it makes no outbound call of any kind [server.js:1-14].

### 4.1.2 Integration Workflows

**Integration surface inventory.** Four surfaces carry data into or out of the system. None involves a network peer beyond the loopback interface, a datastore, a broker or an identity provider.

| Surface | Direction | Protocol or format | Payload | Evidence |
|---|---|---|---|---|
| Loopback TCP listener on `127.0.0.1:3000` | Inbound, then outbound reply | HTTP/1.1 (HTTP/1.0 also accepted) | Request bytes are parsed and discarded; reply is a constant 14-byte literal | [server.js:3-4], [server.js:12], [server.js:7-9] |
| Standard output | Outbound | One plain-text line | `Server running at http://127.0.0.1:3000/` | [server.js:13] |
| npm CLI reading the manifest and lockfile | Inbound, at install or start time | JSON (`package.json`, `package-lock.json`) | Identity fields, one `test` script, an empty `packages` map | [package.json:1-11], [package-lock.json:1-13] |
| Source checkout | Inbound, at delivery time | Four tracked files at commit `5313c12` | The whole runtime | `git ls-files`; §3.6.5 |

Absent by evidence: no database driver or connection string, no message broker or queue client, no cache client, no HTTP client, no telemetry exporter, and no filesystem access exist in `server.js` [server.js:1], and no package that could supply one is declared [package.json:1-11].

**Data flow between systems.** The system is a data sink and a constant source. Request data enters the parser and stops there.

| Data item | Origin | Transformation | Destination | Retained |
|---|---|---|---|---|
| Method, path, query string, headers, body | Local client | Parsed by the runtime, never dereferenced by the handler (`req` is unused) | Discarded when the request completes | No |
| Response status, header and body | Compile-time literals in `server.js` | None; no interpolation into the reply | Client socket | No |
| Readiness line | `hostname` and `port` constants, interpolated once | Template-literal interpolation | Process stdout | No; nothing writes it to a file |
| Manifest and lockfile fields | Repository files | None | Read by the npm CLI only; never read by the runtime | Yes — static files under version control |

**API interactions.** The implicit API is a single operation. Because `req` is never read, every verb and path maps to one response contract [server.js:6-10]; the observed framing details are the ones the runtime adds.

| Interaction aspect | Observed behaviour | Note |
|---|---|---|
| Operations exposed | One: any method on any path | `GET /`, `POST /nonexistent?q=1` with a body, `DELETE /a/b/c` all returned `200` |
| Response contract | `HTTP/1.1 200 OK`, `Content-Type: text/plain`, body `Hello, World!` + newline, `Content-Length: 14` | Header set by the handler; length added by the runtime |
| HTTP/1.0 request | `200` with `Connection: close` and no `Content-Length` | Close-delimited framing, chosen by the runtime |
| `HEAD` request | `200` with headers and no body, no `Content-Length` | Runtime suppresses the body; the handler code path is unchanged |
| Connection reuse | `Connection: keep-alive`, `Keep-Alive: timeout=5`; three successive requests re-used one connection | Runtime defaults, never overridden [server.js:1-14] |
| Pipelining | Two requests written in one segment produced two in-order `200` responses, the second closing the connection | Serial handling per connection |
| Concurrency determinism | Twenty concurrent requests to twenty distinct paths produced exactly one unique body checksum | No shared mutable state to interleave [server.js:6-10] |
| Version negotiation | None: no `Accept`, `Accept-Encoding`, `ETag` or `Content-Encoding` handling | The handler reads no header |

**Event processing flows.** No application-level event flow exists. The repository registers exactly two callbacks: the listen callback that fires once after the bind [server.js:12-14] and the per-request handler that fires on each accepted request [server.js:6-10]. There is no `EventEmitter` subscription of its own, no timer, no promise, no queue consumer and no webhook endpoint; an aborted or idle connection raises no application event and produces no log line, which was confirmed by aborting requests and observing the process continue to serve.

**Batch processing sequences.** The runtime has no batch path: no cron, scheduler, loop over records, bulk import or export exists anywhere in `server.js` [server.js:1-14]. The only sequential, non-interactive sequences in the repository are the npm CLI lifecycle commands, and they run outside the service.

| Sequence | Command | Steps | Terminal outcome | Evidence |
|---|---|---|---|---|
| Install | `npm install` | Read manifest, read lockfile, resolve zero packages | Succeeds without network access; tree unmodified | [package-lock.json:6-12]; observed `up to date` in §2.2.5 |
| Start | `npm start` | No `start` script, so npm falls back to `node server.js` | Server starts and prints the readiness line | observed `> node server.js` then the readiness line |
| Test | `npm test` | Runs the npm-init placeholder | Prints `Error: no test specified`, exits `1` — cannot serve as a pipeline gate | [package.json:7]; observed exit `1` |
| Deliver and run | Manual | Checkout, then `node server.js` | Process serves until signalled | §3.6.5; no CI or container descriptor in the tree |

The integration and data-flow picture — one inbound channel, one outbound constant, and the tooling-only surfaces — is drawn below.

```mermaid
flowchart LR
    subgraph CallerSide["Local caller"]
        Harness["Integration harness or curl"]
    end
    subgraph Boundary["System boundary: single Node.js process"]
        Listener["Listener 127.0.0.1:3000 - server.js line 12"]
        Parser["Runtime HTTP parser"]
        Discard["Request data discarded - req never read"]
        Handler["Fixed handler - server.js lines 7-9"]
        ReadyLine["Readiness line on stdout - line 13"]
    end
    subgraph ToolingSide["Tooling and packaging"]
        NpmCli["npm CLI"]
        Manifest["package.json and package-lock.json"]
        TestScript["test script: placeholder, exit code 1"]
    end
    Harness -->|"HTTP/1.1 request on loopback"| Listener
    Listener --> Parser --> Discard
    Parser --> Handler
    Handler -->|"200 text/plain 14 bytes"| Harness
    ReadyLine -->|"one line at startup"| Harness
    NpmCli -->|"reads"| Manifest
    NpmCli -->|"npm start fallback: node server.js"| Listener
    NpmCli -->|"npm test"| TestScript
    TestScript -->|"exit 1, no coverage"| NpmCli
```


## 4.2 Flowchart Requirements

Four workflows account for everything the checkout does. They are named here and reused as the unit of analysis in §4.4.

| ID | Workflow | Owning features | Trigger | Evidence |
|---|---|---|---|---|
| W-1 | Start-up and bind | F-002, F-003 | Process launch | [server.js:1-14] |
| W-2 | Request and response | F-001 | An accepted TCP connection carrying a request | [server.js:6-10] |
| W-3 | Termination | F-003 | `SIGTERM`, `SIGINT`, or an unhandled error on the server object | [server.js:1-14]; observed |
| W-4 | Tooling lifecycle (install, start, test) | F-004 | An operator or pipeline running an npm command | [package.json:6-8], [package-lock.json:1-13] |

### 4.2.1 Workflow Element Coverage

Every workflow below is drawn in §4.4 using the same conventions, so a reader can compare them without re-learning the notation.

| Element | Mermaid notation | How it is used in §4.4 |
|---|---|---|
| Start point | Stadium node `(["..."])` | One per workflow; W-2 starts at the TCP accept, not at the client, because the client is outside the system boundary |
| End point | Stadium node | Terminal states are explicit: ready, answered, exited non-zero, exited by signal |
| Process step | Rectangle | One rectangle per executable statement (W-1, W-2) or per command (W-4); no rectangle aggregates two statements |
| Decision | Diamond | Only D1–D4 from §4.1.1 appear; no diamond is invented for a branch the code does not contain |
| System boundary | `subgraph` | Separates the local caller, the Node.js process, the OS stack, and the tooling plane |
| User touchpoint | Actor lane labelled with the participant | Operator shell and stdout; client socket; harness |
| Error state | Rectangle in a dedicated lane, entered only from a diamond | The two states are `400/431 emitted by the runtime` and `process exited non-zero` |
| Recovery path | Dotted edge back to a live state | Only two exist: client reconnect after `400`, and operator restart after a failed bind |

**Coverage matrix.** The columns record what each workflow actually provides, not what a conventional spec would assume.

| Requirement | W-1 Start-up and bind | W-2 Request and response | W-3 Termination | W-4 Tooling lifecycle |
|---|---|---|---|---|
| Start point | Process launch by operator | `connection` event on the bound socket | Running, serving process | npm command invocation |
| End point | Readiness line printed and listener accepting | Response fully written; connection reused or closed | Process gone; socket released by the OS | Command exits `0` (install, start) or `1` (test) |
| Process steps | 5 — load module, evaluate constants, register handler, listen, log | 3 — set status, set header, end response | 0 — no application code runs | 1–2 per command |
| Decision diamonds | D1 bind outcome | D2 parser verdict, D3 connection persistence | D4 signal arrival | None |
| System boundary | Process ↔ OS network stack | Process ↔ client socket | Process ↔ OS process table | npm CLI ↔ manifest files ↔ process |
| User touchpoints | Operator shell, stdout line | Client socket `127.0.0.1:3000` | Operator shell; no message | Operator or pipeline console |
| Error states | `EADDRINUSE` → exit `1` | `400`, `431`, or aborted connection | None handled | `npm test` exit `1` |
| Recovery path | Manual restart after freeing the port | Client reconnect; no in-process recovery | Manual restart; no supervisor provided | None — a failing test blocks a gate by design |
| Timing and SLA | Bind completes before the callback fires; no timeout is set on the bind | Inherited timeouts only: headers 60 s, request 300 s, keep-alive 5 s | Immediate; no drain period | Milliseconds; no network round-trip |
| Diagram | §4.4.2 (F-002, F-003), §4.4.1 | §4.4.2 (F-001), §4.4.4 | §4.4.5 | §4.4.1 |

**Timing and SLA considerations.** The repository defines no SLA, SLO, latency budget, throughput target or timeout of its own; §1.2.3 records that no metric, target or assertion appears in any of the four files. The only timing behaviour in the running process is inherited from the Node.js `http` server, which `server.js` never reconfigures [server.js:12].

| Timer | Effective value | Source | Effect on the flow | Evidence |
|---|---|---|---|---|
| Bind completion | Immediate; no timeout on `listen` | Operating system | The readiness callback cannot fire before the socket is bound, so the readiness line is a true readiness signal | [server.js:12-13] |
| Request headers | 60 000 ms (`headersTimeout`) | Node.js default, untouched by the code | A connection that never completes its headers is dropped by the runtime after 60 s, with no application code involved | inherited default, observed `headersTimeout=60000` |
| Whole request | 300 000 ms (`requestTimeout`) | Node.js default | A slow or stalled request is cut off after 300 s; the handler itself is synchronous and returns immediately | inherited default, observed `requestTimeout=300000` |
| Idle keep-alive | 5 000 ms (`keepAliveTimeout`), advertised as `Keep-Alive: timeout=5` | Node.js default | A reused connection idles out after 5 s, forcing the client to reconnect | observed response header and `keepAliveTimeout=5000` |
| Socket inactivity | 0 — disabled (`server.timeout`) | Node.js default | No application-level idle timeout beyond the two above | inherited default, observed `timeout=0` |
| Timeout sweep | 30 000 ms (`connectionsCheckingInterval`) | Node.js default | Header and request deadlines are enforced on a 30 s sweep, not exactly at the deadline | inherited default, observed `connectionsCheckingInterval=30000` |
| Response latency | One synchronous write; no measurable work beyond framing | Application | The handler does no I/O, hashing, serialisation or template work, so latency is dominated by the socket round-trip | [server.js:7-9]; 20 concurrent requests produced one unique body |

Because no retry, backoff or queue sits anywhere in these flows, a missed deadline is terminal for that connection: the client must reconnect and the process never learns that it happened.

### 4.2.2 Validation Rules

**Business rules at each step.** Each rule below is enforced by a specific statement or by the absence of one, and each is tied to the requirement it satisfies.

| Step | Business rule | Enforcement mechanism | Outcome when violated | Evidence |
|---|---|---|---|---|
| Launch | The entry point is a single file executed directly; no build or install step may be required | The only JavaScript file is `server.js`, which requires only the built-in `http` module | Not applicable — no alternative path exists | [server.js:1]; F-003-RQ-001 |
| Bind | The listener must bind `127.0.0.1:3000` and consult no environment variable, argument or file | Module-level `const` values passed straight to `listen` | The rule cannot be violated without editing source | [server.js:3-4], [server.js:12]; F-002-RQ-003 |
| Bind | A bind failure must surface, not be masked | No `server.on('error')` listener, so the runtime throws | Process exits `1` with the `EADDRINUSE` trace | observed; F-002-RQ-004 |
| Announce | Exactly one readiness line, byte-identical, and no other output at any time | A single `console.log` in the listen callback; no `console.*` calls elsewhere | A second line would have to be added by new code | [server.js:13]; F-003-RQ-003, F-003-RQ-004 |
| Answer | The response must not vary with the request | `req` is never dereferenced; all three response values are literals | No input can reach the reply | [server.js:6-10]; F-001-RQ-004 |
| Answer | Exactly one header, `Content-Type: text/plain`, with no `charset` parameter | One `res.setHeader` call | Additional headers would require new statements | [server.js:8]; F-001-RQ-002 |
| Answer | One complete write, no streaming and no chunked transfer | A single `res.end` with no `res.write` | — | [server.js:9]; F-001-RQ-005 |
| Package | The dependency set must stay empty and the lockfile must lock nothing | No dependency key in the manifest; one `""` key in the lockfile | `npm install` would begin resolving from the network | [package.json:1-11], [package-lock.json:6-12]; F-004-RQ-002, F-004-RQ-003 |
| Package | Name, version and license must agree between manifest and lockfile root | Duplicated metadata, verified by read | Drift would break `npm ci` | [package.json:2-3], [package-lock.json:4-9]; F-004-RQ-001 |
| Govern | The checkout is not to be modified | A prose instruction only — nothing enforces it | Silent, and the oracle can be broken without a failing gate | [README.md:2]; F-005-RQ-002 |

**Data validation requirements.** The application validates nothing: no request data is parsed, coerced, schema-checked, length-checked, content-type-checked or stored, because the handler never reads `req` [server.js:6-10]. The only validation in the flow is the runtime's HTTP framing check at decision D2, which tests protocol syntax rather than business meaning.

| Input class | Validated by | Rule applied | Rejection result | Evidence |
|---|---|---|---|---|
| Request line and header syntax | Node.js HTTP parser | RFC 7230 framing: method token, request target, HTTP version, `name: value` headers | `HTTP/1.1 400 Bad Request`, `Connection: close`, empty body | observed for `NOTAMETHOD` and for a malformed header line |
| `Host` header on HTTP/1.1 | Node.js HTTP parser | Required in HTTP/1.1 | `400 Bad Request` with a chunked empty body | observed |
| Aggregate header size | Node.js HTTP parser (`http.maxHeaderSize`) | 16 384 bytes | `HTTP/1.1 431 Request Header Fields Too Large` | observed with a 20 000-byte header; default is `16384` |
| Request body | Nothing | Not read, not buffered by application code, not persisted | Accepted and discarded | [server.js:6-10] |
| Query string and path | Nothing | Not read and not routed | Accepted and discarded | observed identical replies on distinct paths |
| Response payload | Nothing | A compile-time literal | — | [server.js:9] |

**Authorization checkpoints.** There are none, and the flow contains no place to put one. No authentication, session, cookie, token, API key, CORS preflight, CSRF, role check or rate limit exists in `server.js` [server.js:1-14], and no middleware layer could host one because there is no framework or chain. The loopback bind at [server.js:3] is containment, not authorization: any local user or process can connect, and no request is attributed to an identity. The consequence for the flowchart is that no lane, diamond or gate in §4.4 represents an access-control decision — a reader must not infer one.

**Regulatory compliance checks.** No compliance control is implemented or required by anything in the tree. Nothing sent to the service is echoed, logged, stored or forwarded, so no personal data is captured and no retention, consent, audit-trail or data-residency obligation arises; §2.2.2 records the same conclusion per requirement. The only metadata consistency obligation the repository states is that the MIT license declaration agree between `package.json` and `package-lock.json` [package.json:9], [package-lock.json:9], which is a packaging rule rather than a regulatory one. No TLS, certificate or secret-management step appears in the flow because the transport is loopback-only plain HTTP [server.js:3-4].


## 4.3 Technical Implementation

The flows in §4.1 are carried by three statements of application logic, two module-level constants and one listening socket [server.js:1-14]. This sub-section records the state those elements hold and the error handling the process does and does not perform, because both determine what the diagrams in §4.4 can and cannot show.

### 4.3.1 State Management

**State inventory.** Every piece of state in the system is listed below. There is no datastore, no cache, no session store and no in-memory collection; the only durable state is the source files themselves.

| State item | Kind | Created at | Mutability | Lifetime | Evidence |
|---|---|---|---|---|---|
| `hostname` = `'127.0.0.1'` | Module-level `const` | Module load | Immutable | Process lifetime | [server.js:3] |
| `port` = `3000` | Module-level `const` | Module load | Immutable | Process lifetime | [server.js:4] |
| `server` — an `http.Server` handle | Object reference | `http.createServer` call | Rebound to `listening` by the runtime; never mutated by the code | Process lifetime | [server.js:6], [server.js:12] |
| Inline handler closure | Function object | `http.createServer` call | Immutable; closes over nothing but module scope | Process lifetime | [server.js:6-10] |
| Per-request `req`, `res` | Runtime-supplied objects | Each accepted request | Written by the handler (`statusCode`, header, body); `req` never read | One request | [server.js:7-9] |
| Socket and parser state per connection | Runtime internal | `connection` event | Managed by Node.js | One connection | [server.js:12]; observed keep-alive reuse |
| Open connection set | Runtime internal | Each accept | Managed by Node.js; released on close or keep-alive timeout | Process lifetime | observed `keepAliveTimeout=5000` |
| Event-loop queue | Runtime internal | Continuous | Managed by Node.js | Process lifetime | [server.js:12-14] |

Because the handler reads and writes no shared mutable state, requests cannot interleave observably: twenty concurrent requests to twenty distinct paths produced exactly one unique body checksum. That property is structural — it follows from the three literal writes at [server.js:7-9] — rather than the result of a lock, a queue or a test.

**State transitions.** Two transition systems exist: the process lifecycle (one pass) and the connection lifecycle (repeated per connection). Both are drawn in §4.4.5.

| System | From | Trigger | To | Observable signal | Evidence |
|---|---|---|---|---|---|
| Process | Not started | Operator launches the file | Initialising | — | [server.js:1-10] |
| Process | Initialising | Module load finishes, `listen` called | Binding | — | [server.js:12] |
| Process | Binding | Bind succeeds | Ready | Readiness line on stdout | [server.js:13]; observed |
| Process | Binding | Bind fails (D1) | Failed | `EADDRINUSE` trace on stderr, exit code `1` | observed |
| Process | Ready | Request accepted | Serving | Response written | [server.js:7-9] |
| Process | Serving | Response completed | Ready | Connection reused or closed | observed keep-alive reuse |
| Process | Ready or Serving | `SIGTERM` / `SIGINT` (D4) | Terminated | No message; exit by signal | observed `signal=SIGTERM` |
| Connection | Closed | TCP accept | Connected | — | [server.js:12] |
| Connection | Connected | Request frame parsed (D2 passes) | Handled | `200` with `Content-Length: 14` | observed |
| Connection | Connected | Frame rejected (D2 fails) | Rejected | `400` or `431` with `Connection: close` | observed |
| Connection | Handled | HTTP/1.1 without `Connection: close` (D3) | Idle keep-alive | `Keep-Alive: timeout=5` | observed |
| Connection | Idle keep-alive | New request within 5 s | Handled | Second response on the same socket | observed three requests on one connection |
| Connection | Idle keep-alive | 5 s elapsed | Closed | Socket closed by the runtime | inherited `keepAliveTimeout=5000` |

**Data persistence points.** There are none in the running system. `server.js` opens no file, writes no file, opens no socket as a client and holds no database or cache connection [server.js:1-14]; the manifest and lockfile are read only by the npm CLI, never by the process [package.json:1-11]. The single outbound write is the readiness line to standard output, which the process itself does not persist — where that line is retained depends entirely on the supervisor or shell that started the process.

| Persistence concern | Present? | Detail | Evidence |
|---|---|---|---|
| Database writes or reads | No | No driver, connection string or query exists | [server.js:1] |
| File reads or writes | No | No `fs` require and no path literal | [server.js:1-14] |
| Cache or key-value store | No | No client declared or imported | [package.json:1-11] |
| Session or cookie store | No | No `Set-Cookie` is emitted and no session concept exists | [server.js:7-9] |
| Log sink | No | `console.log` writes one line to stdout; no file, rotation or remote sink | [server.js:13] |
| Durable state | Source files only | Four tracked files hold the entire system definition | root inventory |

**Caching requirements.** None. The service emits no `Cache-Control`, `Expires`, `ETag`, `Last-Modified` or `Vary` header, so no response carries a cache directive of any kind [server.js:7-9]. There is no in-process memoisation because there is nothing to compute, and no client-side caching contract because every response is byte-identical by construction. The only reuse the system performs is connection reuse, which the runtime enables by default and which three successive requests exercised on one socket.

**Transaction boundaries.** No transactions exist, and the flow has no atomic unit larger than a single synchronous handler invocation. Each request is one write sequence — status, header, body — with no intermediate state that could be committed or rolled back, and no compensating action is possible because no side effect is produced [server.js:7-9]. The only all-or-nothing outcomes in the system are process-level:

| Boundary | Atomic unit | Failure outcome | Rollback |
|---|---|---|---|
| Bind | One `listen` call | The socket is not acquired; the process exits `1` | Not needed — nothing was acquired |
| Response | Three synchronous statements | An aborted client leaves a partially written response on that socket only; the process is unaffected | None; the connection is torn down by the runtime |
| Process exit | One signal | All sockets die with the process | None; no state was persisted to lose |

### 4.3.2 Error Handling

**Error inventory.** The system's error surface is entirely at the edges — bind, parse, transport and signal — because the application logic itself cannot fail: it performs no allocation loop, no I/O, no parsing and no arithmetic beyond formatting two constants into a string.

| Error | Detected by | Application handler present | Process effect | Client-visible effect | Evidence |
|---|---|---|---|---|---|
| `EADDRINUSE` on bind (D1) | Node.js, raised as an `error` event on the server object | No — no `server.on('error')` listener exists | Uncaught throw from `node:events`; exit code `1` | Connection refused on port `3000` | observed stack trace and exit `1` |
| Malformed request frame (D2) | Node.js HTTP parser | No | None — the process continues | `400 Bad Request`, `Connection: close` | observed |
| Oversized headers (D2) | Node.js HTTP parser, 16 384-byte limit | No | None | `431 Request Header Fields Too Large` | observed with a 20 000-byte header |
| HTTP/1.1 without `Host` (D2) | Node.js HTTP parser | No | None | `400` with a chunked empty body | observed |
| Client abort mid-request | Runtime socket handling | No — no `clientError` listener | None; a later request was served normally | None; connection reset by the client itself | observed abort-then-serve probe |
| `SIGTERM` / `SIGINT` (D4) | Operating system | No signal handler | Terminated immediately; no drain and no shutdown message | In-flight bytes are lost; idle sockets close | observed `signal=SIGTERM`, stdout unchanged |
| Out-of-range port or invalid bind arguments | Operating system | Not applicable | Cannot occur: both values are the literals `'127.0.0.1'` and `3000` [server.js:3-4] | — | — |

**Retry mechanisms.** None exist at any layer. There is no retry loop, no backoff, no exponential delay, no circuit breaker, no idempotency key and no re-queue, because the process makes no outbound call that could fail and retries nothing that could succeed on a second attempt [server.js:1-14]. The only repeated action in the system is the handler running once per request, which is request handling rather than retry. A client's own reconnection after the 5 s keep-alive expiry is the closest observable analogue, and it is initiated entirely by the client.

**Fallback processes.** None. A failed bind does not try another port, another address or a degraded posture; the process exits. A rejected request does not fall through to another handler, because there is no handler chain and no route table to fall through. There is no default route, no error document, no dead-letter path and no read-only mode. The one configured default in the stack belongs to npm, not to the service: `npm start` falls back to `node server.js` when no `start` script is declared, so the launch path has a fallback while the runtime has none [package.json:6-8].

**Error notification flows.** Only one error ever reaches an observer, and it reaches them on stderr as an uncaught-exception trace:

| Event | Channel | Format | Consumer | Evidence |
|---|---|---|---|---|
| Bind failure | stderr, via the runtime's uncaught `error` event | Node.js stack trace naming `EADDRINUSE`, `errno -98`, `syscall listen`, `address` and `port` | Operator or supervisor reading the process's stderr | observed |
| Exit status of a bind failure | Process exit code | `1` | Supervisor, shell or pipeline | observed |
| Request rejection | HTTP response only | `400` or `431` status line with `Connection: close` | The requesting client | observed |
| Successful start | stdout | One readiness line | Operator or supervisor | [server.js:13] |
| Any per-request outcome, including failures | **No channel** | — | — | [server.js:13] is the only output statement in the file |

Nothing else is observable: no metric counter, no structured log record, no trace span, no health endpoint and no alert hook exists in the tree, so a request-level error leaves the process and its logs indistinguishable from a success.

**Recovery procedures.** Recovery is entirely manual, because the code provides no recovery path, no supervisor unit and no restart policy (§3.6.5).

| Failure | Recovery step | Verification |
|---|---|---|
| Port already bound | Identify the process holding port `3000` (`lsof -ti tcp:3000 -sTCP:LISTEN`), stop it, then relaunch | The readiness line appears; a request returns `200` |
| Unexpected exit | Relaunch the process — there is no supervisor to do it automatically | Same readiness check |
| Request rejected with `400` / `431` | Fix the request on the client side and resend; no server-side action is needed | A well-formed request returns `200` |
| Hung or slow connection | Nothing to do at the server: the inherited `headersTimeout` (60 s) and `requestTimeout` (300 s) reclaim the socket | Connection closes without an application log |
| Deploying a configuration change | Not possible without editing `server.js`, because address and port are `const` values [server.js:3-4] | — |

The canonical error-handling flowchart, the sequence view of a normal and a failing exchange, and the state transition diagrams are in §4.4.3, §4.4.4 and §4.4.5 respectively.


## 4.4 Required Diagrams

The diagrams below are the canonical views of workflows W-1 to W-4 from §4.2, drawn with the conventions listed in §4.2.1 and limited to decisions D1–D4 from §4.1.1. Every node corresponds to a statement, a runtime behaviour or an observable outcome recorded in §4.1 and §4.3; no step, lane or recovery path has been added that the code does not implement.

### 4.4.1 High-Level System Workflow

The system-level view spans five participants and shows where the application boundary falls. The npm CLI lane exposes the tooling plane that starts the process and the placeholder test gate; the OS lane shows the only transport the process ever touches.

```mermaid
flowchart TD
    StartNode(["Start: operator launches node server.js or npm start"])
    subgraph NpmLane["npm CLI - tooling plane"]
        NpmStart["npm start - no start script declared"]
        NpmFallback["npm falls back to node server.js"]
        NpmTest["npm test - placeholder script"]
        NpmTestEnd(["Exit 1: no automated gate"])
    end
    subgraph ProcLane["Node.js process - application boundary"]
        LoadMod["Load http module, evaluate two constants"]
        RegHandler["Register inline handler - three literal writes"]
        BindQ{"D1: bind 127.0.0.1:3000 succeeds?"}
        BindErr["Uncaught error event: EADDRINUSE on stderr"]
        ExitOne(["Exit code 1"])
        Ready(["Ready: one readiness line on stdout"])
        Serve["Serve: 200, text/plain, 14 bytes"]
        Term(["Terminated by signal, no message"])
    end
    subgraph ClientLane["Local HTTP client or harness"]
        Req["Send request on loopback port 3000"]
        Resp["Receive fixed response"]
        OffHost["Attempt from non-loopback address"]
    end
    subgraph StackLane["OS TCP stack"]
        Bound["Socket bound, loopback only"]
        Refused["Off-host connection refused at TCP layer"]
    end
    StartNode --> NpmStart
    NpmStart --> NpmFallback --> LoadMod
    StartNode --> LoadMod
    NpmTest --> NpmTestEnd
    LoadMod --> RegHandler --> BindQ
    BindQ -->|"yes"| Bound
    Bound --> Ready
    BindQ -->|"no"| BindErr --> ExitOne
    Ready --> Req
    Req --> Serve
    Serve --> Resp
    Resp -.->|"next request, connection reused"| Req
    Ready -.-> Term
    Serve -.-> Term
    OffHost --> Refused
```

Reading the diagram: the solid path through `BindQ` is the only successful start-up route, and it is the route every other diagram assumes. The `npm test` branch terminates at exit code `1` and touches no other lane, which is why no pipeline gate appears anywhere in the flow. The loop from `Resp` back to `Req` represents connection reuse, not application state.

### 4.4.2 Detailed Process Flows for Core Features

**F-001 Fixed-Response HTTP Endpoint — request path.** Statement-level flow for W-2. The handler is entered only after the runtime's parser accepts the frame, and it exits through exactly one of the two end states.

```mermaid
flowchart LR
    R0(["Start: request accepted on loopback socket"]) --> R1["Runtime parses request frame"]
    R1 --> R2{"D2: frame valid?"}
    R2 -->|"no"| R3["400 Bad Request or 431 Header Too Large"]
    R3 --> R9(["End: connection closed, handler never invoked"])
    R2 -->|"yes"| R4["Invoke inline handler with req and res - line 6"]
    R4 --> R5["res.statusCode = 200 - line 7"]
    R5 --> R6["res.setHeader Content-Type text/plain - line 8"]
    R6 --> R7["res.end 14-byte literal - line 9"]
    R7 --> R8{"D3: keep-alive?"}
    R8 -->|"yes"| R10(["End: response complete, socket idle 5 s"])
    R8 -->|"no"| R9
    R4 -.-> Note1["req never read: method, path, query, headers and body have no effect"]
```

There is no branch between `R4` and `R7`. That absence is the mechanism behind F-001-RQ-004: the reply cannot depend on the request because the only path through the handler writes three literals [server.js:7-9].

**F-002 Loopback-Only Listener — bind path.** W-1's decisive step, with both exits. A failed bind is the only application-visible failure that terminates the process.

```mermaid
flowchart TD
    B0(["Start: server.listen(3000, 127.0.0.1) - line 12"]) --> B1{"D1: port 3000 free on loopback?"}
    B1 -->|"yes"| B2["Kernel binds socket, listener accepts connections"]
    B2 --> B3(["End: bound, loopback only, readiness line printed"])
    B1 -->|"no"| B4["error event EADDRINUSE - no error listener registered"]
    B4 --> B5["Runtime throws from node:events, trace on stderr"]
    B5 --> B6(["End: exit code 1, no readiness line"])
    B3 -.-> B7["Non-loopback attempt to host IP port 3000 refused at TCP layer"]
```

The dotted edge records a property of the completed state rather than a step: once bound, the listener answers on loopback and refuses connections addressed to any other interface, which was confirmed against the host address `100.64.48.16:3000` (F-002-RQ-002).

**F-003 Process Launch and Readiness Signal — launch and termination path.** W-1 and W-3 together. Both launch routes converge before the bind, and the readiness line is emitted once, after it.

```mermaid
flowchart TD
    L0(["Start: node server.js or npm start"]) --> L1{"start script declared in package.json?"}
    L1 -->|"no - npm path"| L2["npm runs node server.js"]
    L1 -->|"direct invocation"| L3["node executes server.js"]
    L2 --> L3
    L3 --> L4["Bind completes, listen callback scheduled"]
    L4 --> L5["console.log one readiness line - line 13"]
    L5 --> L6["Ready: readiness line printed, serving requests"]
    L6 --> L7{"D4: signal received?"}
    L7 -->|"no signal yet"| L6
    L7 -->|"SIGTERM or SIGINT"| L8(["End: terminated by signal, no shutdown message"])
```

The `start script declared` diamond is a property of the manifest, not of the runtime: `package.json` declares only `test` [package.json:6-8], so the npm route always takes the fallback branch to `node server.js`, and `npm start` was observed printing `> node server.js` before the readiness line.

### 4.4.3 Error Handling Flowchart

All four decision points in one chart, grouped by the stage in which they are evaluated. Every terminal state is either an HTTP status the runtime writes or a process exit; no error state exists in which the process remains running while reporting the failure to an observer.

```mermaid
flowchart TD
    E0(["Event occurs in a running or starting system"]) --> E1{"Which stage?"}
    E1 -->|"start-up"| E2{"D1: bind succeeded?"}
    E2 -->|"yes"| E3(["Ready: readiness line on stdout"])
    E2 -->|"no"| E4["error event raised, no listener registered"]
    E4 --> E5["Uncaught throw from node:events"]
    E5 --> E6["Stack trace on stderr naming EADDRINUSE"]
    E6 --> E7(["Exit code 1 - operator must free port 3000 and restart"])
    E1 -->|"request"| E8{"D2: frame valid?"}
    E8 -->|"no"| E9{"Headers exceed 16384 bytes?"}
    E9 -->|"yes"| E10["431 Request Header Fields Too Large"]
    E9 -->|"no"| E11["400 Bad Request"]
    E10 --> E12(["Connection closed, handler never invoked, process unaffected"])
    E11 --> E12
    E8 -->|"yes"| E13["Handler writes 200 and 14-byte body"]
    E13 --> E14{"Client still connected during write?"}
    E14 -->|"no - aborted"| E15["Partial bytes on socket, no log line"]
    E15 --> E16(["Connection reset, process survives, next request served"])
    E14 -->|"yes"| E17(["Response complete"])
    E1 -->|"termination"| E18["SIGTERM or SIGINT delivered"]
    E18 --> E19["No signal handler and no connection drain"]
    E19 --> E20(["Exit by signal, no shutdown message"])
    E17 -.-> NoRetry["No retry, no fallback, no error notification path exists anywhere in server.js"]
    E16 -.-> NoRetry
```

Two properties of this chart carry the most operational weight. First, the start-up branch is the only one where an error reaches a human, and it reaches them as a stderr trace plus exit code `1` (§4.3.2). Second, the request branch never loops back: there is no retry edge, no fallback node and no compensating action, so a client that receives `400`, `431` or a reset must decide on its own whether to try again.

### 4.4.4 Integration Sequence Diagram

The sequence view of one full integration run: launch through npm, the bind, an exchange over loopback with a reused connection, and termination. The `alt` block covers the only two outcomes of the bind.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator or supervisor
    participant Npm as npm CLI
    participant Srv as Node.js process
    participant OS as OS TCP stack
    participant Cli as Local client or harness
    Op->>Npm: npm start
    Npm-->>Op: prints "> node server.js"
    Op->>Srv: node server.js
    Srv->>OS: listen(3000, 127.0.0.1)
    alt Bind succeeds
        OS-->>Srv: listening
        Srv-->>Op: Server running at http://127.0.0.1:3000/
    else Port already in use
        OS-->>Srv: error EADDRINUSE
        Srv-->>Op: stack trace on stderr
        Note over Srv: process exits with code 1
    end
    Cli->>OS: TCP connect 127.0.0.1:3000
    OS->>Srv: connection event
    Cli->>Srv: GET / HTTP/1.1 with Host header
    Note over Srv: req is never read, handler is three literal writes
    Srv-->>Cli: 200 OK, Content-Type text/plain, Content-Length 14
    Srv-->>Cli: Hello, World! plus newline
    Cli->>Srv: second request on the reused connection
    Srv-->>Cli: byte-identical 200 response
    Note over Cli,Srv: idle for 5 s closes the connection (keepAliveTimeout)
    Op->>Srv: SIGTERM
    Note over Srv: no signal handler, process terminates by signal
```

Every message in that sequence was observed: the npm fallback lines, the readiness line, the `200` response with `Content-Length: 14` and its body, the second response on the same socket, the `Keep-Alive: timeout=5` advertisement and termination by `SIGTERM` without further output. Note that no message travels from the process to the client or operator except the two response writes and the single readiness line — there is no per-request acknowledgment, heartbeat or metrics push.

### 4.4.5 State Transition Diagrams

**Process lifecycle.** One pass per process: five reachable states, two terminal exits, and no state that can be re-entered after termination.

```mermaid
stateDiagram-v2
    state "Not started" as NotStarted
    state "Initialising" as Init
    state "Binding" as Bind
    state "Ready and listening" as Ready
    state "Serving" as Serving
    state "Failed, exit code 1" as Failed
    state "Terminated by signal" as Terminated
    [*] --> NotStarted
    NotStarted --> Init : launch node server.js or npm start
    Init --> Bind : constants evaluated, handler registered
    Bind --> Ready : bind succeeds, readiness line printed
    Bind --> Failed : EADDRINUSE, uncaught error event
    Ready --> Serving : request accepted
    Serving --> Ready : response written, connection idle
    Ready --> Terminated : SIGTERM or SIGINT
    Serving --> Terminated : SIGTERM or SIGINT
    Failed --> [*]
    Terminated --> [*]
    note right of Ready
        No persisted state: only the server
        handle and two constants exist
    end note
```

`Ready` and `Serving` differ only in whether a handler invocation is in progress; neither carries data forward, because the handler writes literals and reads nothing (§4.3.1). The `Failed` and `Terminated` states have no outgoing transition, which is the diagrammatic form of the missing supervisor and the missing restart policy.

**Connection lifecycle.** Repeated per accepted socket, independent of the process state.

```mermaid
stateDiagram-v2
    state "Connected" as Connected
    state "Handled" as Handled
    state "Idle keep-alive" as Idle
    state "Rejected" as Rejected
    state "Closed" as Closed
    [*] --> Connected
    Connected --> Handled : frame valid (D2)
    Connected --> Rejected : 400 or 431 (D2 fails)
    Connected --> Closed : client aborts before response
    Handled --> Idle : HTTP/1.1 without Connection close (D3)
    Handled --> Closed : Connection close or HTTP/1.0
    Idle --> Handled : next request within 5 s
    Idle --> Closed : keepAliveTimeout 5 s elapses
    Rejected --> Closed : Connection close
    Closed --> [*]
```

The `Idle` self-loop back to `Handled` is the only cyclic path in the system, and it is bounded: the inherited `keepAliveTimeout` of 5 000 ms closes the socket, so no connection persists indefinitely and no per-connection state outlives the client's interest.


## 4.5 References

Every workflow, decision, state and timing value in this section traces to the files below, to execution of the running process, or to cross-referenced specification sections.

**Repository files**

- `server.js` — the entire runtime: the `http` require, the `hostname`/`port` constants, the inline three-statement handler [server.js:6-10], the `listen` call [server.js:12] and the readiness log [server.js:13]. Source of W-1, W-2, W-3, decisions D1–D4, the state inventory in §4.3.1 and every error row in §4.3.2.
- `package.json` — the declared `test` placeholder script that exits `1`, the absent `start` script that makes the npm fallback apply, and the absent dependency and `engines` blocks; source of W-4 and the tooling lane in §4.4.1.
- `package-lock.json` — `lockfileVersion: 3` with a single `""` root entry and no `resolved` or `integrity` fields; establishes that the install sequence resolves nothing and that no package can supply a retry, cache or telemetry path.
- `README.md` — the two-line fixture notice, including the "Do not touch!" constraint recorded as the governance rule in §4.2.2.
- `./` (repository root) — the complete file inventory (four files, no sub-folders, no CI, container, linter or test configuration), which is the evidence that W-1 to W-4 are exhaustive for this system.

**Execution evidence**

- Running `node server.js` and `npm start` on Node.js `v22.23.5` with npm `11.21.3`: readiness line, request responses, keep-alive reuse, pipelining, HTTP/1.0 framing, concurrent-request determinism, malformed-request `400` and oversized-header `431` responses, `EADDRINUSE` exit code `1`, `SIGTERM` termination, refused non-loopback connection, and the process surviving client aborts.
- Inherited `http.Server` defaults read from the same runtime: `headersTimeout` 60 000 ms, `requestTimeout` 300 000 ms, `keepAliveTimeout` 5 000 ms, `timeout` 0, `connectionsCheckingInterval` 30 000 ms, `http.maxHeaderSize` 16 384 bytes.

**Cross-referenced specification sections**

- §1.2.2 and §1.2.3 — component model, capability list and the statement that no KPI, SLO or threshold is defined anywhere in the repository.
- §2.1.1 and §2.2 — feature identifiers F-001 to F-005 and the requirement identifiers cited per rule and per diagram.
- §3.6.5 — runtime and deployment model: start command, readiness signal, single-instance limit and absent supervision.

No external web source was consulted for this section; no fact about the system depends on anything outside the repository and the observed runtime.


# 5. System Architecture

## 5.1 High-Level Architecture

The system is a single Node.js process whose entire application logic is fourteen lines of CommonJS in `server.js`. Its architecture is therefore a boundary problem rather than a decomposition problem: nothing inside the process is modular enough to warrant layers, and every architectural property that matters is fixed by three decisions — what the process binds, what it answers, and what it refuses to depend on.

### 5.1.1 System Overview

**Architectural style.** The as-built style is a *stateless single-process HTTP fixture*: one operating-system process, one event loop, one listening socket, one inline request handler, no third-party dependency and no persisted state. In monolithic terms it is the degenerate case — a monolith with a single endpoint and a single file.

| Style characteristic | What is present in this repository | Evidence |
|---|---|---|
| Process topology | One foreground process, one JavaScript execution thread, one listening socket; no workers, child processes or cluster module | [server.js:1-14]; no `cluster` or `worker_threads` reference in any tracked file |
| Component count | One executing component plus three non-executing artifacts (manifest, lockfile, notice) | root inventory: `server.js`, `package.json`, `package-lock.json`, `README.md` |
| Statefulness | Stateless. The only application state is two immutable address constants and the server handle; no request-derived value is retained | [server.js:3-4], [server.js:6]; 20 concurrent requests to distinct paths returned one unique body |
| Communication style | Synchronous request-response over HTTP/1.1 on the IPv4 loopback interface; the process initiates no outbound connection | [server.js:1], [server.js:12] |
| Dependency posture | Zero third-party packages declared, locked or installed; the only import is the core `http` module | [server.js:1], [package.json:1-11], [package-lock.json:6-12] |
| Packaging and delivery | No build, bundle, container, pipeline or supervisor; the deployable artifact is the source checkout | §3.6.5; root inventory |
| Storage | None — no database, cache, file write, session store or log sink | §4.3.1 persistence inventory; [server.js:1-14] |
| Trust boundary | The loopback bind is the only access control and the only isolation mechanism | [server.js:3], [server.js:12]; off-host request refused (curl exit `7`) |

**Architectural rationale.** The README defines the project's purpose as a backprop integration fixture that must not be modified [README.md:1-2]. That purpose imposes three architectural requirements, and each one selects for simplicity rather than for capability:

- **Determinism.** A fixture can only serve as an integration oracle if its output cannot vary between runs. Three literal writes with no request-derived input make the response bytes identical under any method, path, header set or concurrency (§5.3.4).
- **Zero setup footprint.** A checkout plus a runtime is the whole installation. With no dependency to resolve, no build to run and no datastore to provision, a consuming harness starts the process and dials a known address.
- **Minimal mutable surface.** Because address, port and body are compile-time literals, there is no configuration file to drift, no environment variable to set incorrectly and no schema to migrate.

The accepted cost is that the system has no capability beyond greeting: no routing, no configuration, no observability, no resilience and no horizontal-scaling surface. Every one of those omissions is recorded as an observed property, not as a pending task, because the README forbids modifying the checkout [README.md:2].

**Key architectural principles.** Six principles are enforced by the code itself rather than by convention or review:

| Principle | How the code enforces it | Evidence |
|---|---|---|
| Single responsibility | The process exists only to answer a request with a fixed payload; no other action is taken in the process's lifetime | [server.js:6-14] |
| Immutability over configuration | Address, port and response body are literals; no environment variable, argument or file is read, so behaviour cannot differ between hosts | [server.js:3-4], [server.js:9]; `PORT`/`HOST` overrides had no effect (§2.4.1) |
| Request-agnostic handling | `req` is never dereferenced, so no input can create a branch, allocate per-request state or alter output | [server.js:6-10] |
| Zero dependencies | One core-module import; nothing outside the Node.js standard library participates at install or at runtime | [server.js:1], [package-lock.json:6-12] |
| Fail fast at startup | A bind failure raises an unhandled `error` event and exits `1`; there is no retry, alternate port or degraded mode | [server.js:12]; observed `EADDRINUSE`, exit `1` |
| Local-only trust | The listener is bound to the IPv4 literal `127.0.0.1`, so reachability is the access-control mechanism | [server.js:3], [server.js:12]; off-host attempt refused |

**System boundaries and major interfaces.** The boundary encloses one process and one socket. Everything the system can be observed through crosses that boundary on exactly five interfaces.

| Interface | Direction | Contract | Evidence |
|---|---|---|---|
| I-1 Loopback TCP listener | Inbound | Binds `127.0.0.1:3000`; connections accepted only from the local host, IPv4 only | [server.js:3-4], [server.js:12] |
| I-2 HTTP request/response | Inbound then outbound | Any method, any path → `200`, `Content-Type: text/plain`, body `Hello, World!` + newline (14 bytes) | [server.js:6-10]; observed for `GET`, `POST` with body, `HEAD`, HTTP/1.0 |
| I-3 Startup readiness line | Outbound | One stdout line `Server running at http://127.0.0.1:3000/`, emitted once after the bind | [server.js:13]; observed exactly once |
| I-4 Process termination status | Outbound | Exit code `1` on bind failure; termination by `SIGTERM`/`SIGINT` with no shutdown message | [server.js:1-14] holds no handler; both observed |
| I-5 Packaging metadata | Inbound at install/start time | `package.json` and `package-lock.json` read by the npm CLI only, never by the process | [package.json:1-11], [package-lock.json:1-13] |

Absent by evidence: no filesystem access at runtime (`fs` is never required), no outbound socket, no inbound path from any non-loopback address, and no administrative interface of any kind [server.js:1-14].

```mermaid
flowchart TB
    subgraph HostBoundary["Host machine — trust boundary"]
        Client["Local HTTP client or integration harness"]
        subgraph Process["System boundary: one Node.js process"]
            Bootstrap["Bootstrap: require http, two constants<br/>server.js lines 1-4"]
            Listener["Listener 127.0.0.1:3000<br/>server.js line 12"]
            Handler["Inline request handler<br/>server.js lines 6-10"]
            Ready["Readiness line to stdout<br/>server.js line 13"]
        end
        Stack["OS TCP stack and Node.js HTTP parser"]
    end
    subgraph Artifacts["Non-executing artifacts"]
        Manifest["package.json — manifest"]
        Lockfile["package-lock.json — lockfile, no packages"]
        Notice["README.md — fixture notice"]
    end
    Npm["npm CLI 11.21.3"]
    Client -->|"HTTP/1.1 request on loopback"| Stack
    Stack --> Listener
    Listener --> Handler
    Handler -->|"200 text/plain 14 bytes"| Stack
    Stack --> Client
    Process --> Ready
    Npm --> Manifest
    Npm --> Lockfile
    Npm -.->|"npm start fallback: node server.js"| Bootstrap
    Bootstrap --> Listener
    Notice -.->|"declares fixture role and no-touch constraint"| Npm
```

### 5.1.2 Core Components Table

Five components carry the architecture: one executing process containing three cooperating elements, the host-supplied platform they run on, and the packaging metadata that describes them. The documentation artifact is included because it carries the binding constraint on change.

| Component Name | Primary Responsibility | Key Dependencies | Integration Points |
|---|---|---|---|
| HTTP service process (`server.js`) | Hosts the entire runtime: loads the core module, defines the address, creates the server, binds the listener and announces readiness | Node.js runtime; core `http` module | I-1, I-2, I-3, I-4; started by `node server.js` |
| Request handler (inline function, `server.js:6-10`) | Produces the one response contract: status `200`, `Content-Type: text/plain`, body `Hello, World!` + newline | `res` object supplied by the platform | Invoked once per accepted request by I-2 |
| Loopback listener (`server.js:12`) | Acquires `127.0.0.1:3000`, accepts connections, delegates each request to the handler | OS TCP stack; the handler | I-1 inbound; readiness callback (I-3) on success |
| Node.js platform and core `http` module | Supplies the server implementation, HTTP/1.1 parser, socket management, keep-alive, default headers, event loop and process exit semantics | Host operating system; runtime installation (v22.23.5 observed) | Underlies every other component; contributes `Date`, `Connection`, `Keep-Alive`, `Content-Length` |
| Packaging artifacts (`package.json`, `package-lock.json`) | Declare project identity, the single `test` script and lockfile state; resolve zero packages | npm CLI 11.21.3 | I-5; read only by tooling |
| Repository notice (`README.md`) | Records the project's role as a backprop integration fixture and the constraint that it must not be modified | — | Human and agent readers; traces to every rationale in this section |

| Component Name | Critical Consideration | Architectural Consequence |
|---|---|---|
| HTTP service process | All three logical elements live in one file with no module boundary, so they cannot be replaced, mocked or exercised independently | Any change is a whole-file change; no unit-test seam exists (§2.4.5) |
| Request handler | Ignoring `req` is what guarantees determinism, but it also means the handler cannot serve any second purpose without breaking the fixture's contract | The endpoint is not extensible; a second route would require a new design, not a new branch |
| Loopback listener | The fixed address and port are not configurable, and a second bind on the same host fails outright | One instance per host; multi-instance operation would need a source edit (§2.4.3) |
| Node.js platform | Behaviour on the wire (default headers, keep-alive timeout, parser rejection rules) comes from the runtime, which the manifest does not version (`engines` absent) | A caller must assert status, content type and body rather than an exact header set (assumption A-04, §2.4.6) |
| Packaging artifacts | `main` names `index.js`, which does not exist, and `test` is the npm-init placeholder that exits `1` | The package is not loadable as a library and has no regression gate [package.json:5], [package.json:7] |
| Repository notice | The no-touch constraint is recorded only in prose and is not referenced from the manifest or the source | Every gap in this section is documented as a property of the fixture rather than scheduled as work [README.md:2] |

### 5.1.3 Data Flow Description

**Primary data flows.** Four flows exist in total. Three are runtime flows inside one process; the fourth is a tooling flow outside it. No flow conveys data from one software component to another — the system has one software component — so every runtime flow is an interaction between the process and its operating environment.

| Flow | Source | Path through the system | Termination |
|---|---|---|---|
| F1 Request ingress | Local client socket | OS TCP stack → Node.js HTTP parser → request object handed to the handler → discarded | Request data is released when the request completes; nothing is logged, stored or echoed |
| F2 Response egress | Compile-time literals in `server.js` | Handler sets `statusCode` `200`, sets `Content-Type`, writes the 14-byte literal via `res.end` → runtime adds framing headers → socket | Bytes reach the client; the process retains nothing |
| F3 Readiness signal | Two module constants | Listen callback → template-literal interpolation → stdout | One line, once per process lifetime; retention depends on the shell or supervisor |
| F4 Tooling metadata | Repository files | npm CLI reads `package.json` and `package-lock.json` | Consumed by the CLI; never reaches the runtime |

Flow F1 carries no data forward. The parser frames a request and hands it to the handler, and the handler never reads it [server.js:6-10]. The architectural consequence is that the response path is causally independent of the request path: no request value can influence any response byte, so there is no taint path, no per-client variation and no way for two concurrent requests to observe each other's data.

**Integration patterns and protocols.** One protocol is in use, at one layer, in one direction of initiation.

| Pattern | Detail | Evidence |
|---|---|---|
| Transport | Plain TCP on the loopback interface, no TLS; HTTP/1.1 by default, HTTP/1.0 also accepted and answered with `Connection: close` | [server.js:1], [server.js:12]; observed both framings |
| Interaction style | Synchronous request-response; the handler performs no asynchronous work — no promise, timer or callback is created per request | [server.js:6-10]; no `async`, `await`, `Promise`, `setTimeout` or `setInterval` in any tracked file |
| Connection management | Persistent connections by runtime default: `Connection: keep-alive` with `Keep-Alive: timeout=5`; three requests reused one socket | inherited runtime defaults; observed `num_connects` 1 then 0, 0 |
| Concurrency model | Event-loop cooperative concurrency in one thread; each handler invocation is a bounded synchronous sequence | [server.js:6-10]; 20 concurrent requests produced 20 identical bodies |
| Document formats | `text/plain` response body; JSON manifests consumed only by tooling | [server.js:8], [package.json:1-11] |
| Absent patterns | No message queue, publish/subscribe, webhook, batch job, streaming, gRPC, GraphQL or outbound HTTP client | repository-wide text search found no such mechanism |

**Data transformation points.** Four transformations occur, and none of them changes the payload.

| # | Transformation | Performed by | Input → output | Evidence |
|---|---|---|---|---|
| T1 | Byte stream framing | Node.js HTTP parser | Raw socket bytes → request object with method, URL, headers, body | runtime behaviour; malformed frames were answered `400` before the handler ran |
| T2 | Request disposal | Nothing — the handler does not dereference `req` | Request object → dropped | [server.js:6-10] |
| T3 | Response construction | The handler | Three literals → status line, one header, one body write | [server.js:7-9] |
| T4 | Readiness string interpolation | The listen callback | `hostname`, `port` → one log line | [server.js:13] |

Because T2 discards its input and T3 consumes only literals, the system has no data lineage from request to response. The only value derived from state is the readiness line, and its inputs are the same two constants that were passed to `listen`, so the announced address cannot disagree with the bound address [server.js:3-4], [server.js:12-13].

**Key data stores and caches.** None in the running system. The only durable store is the source checkout itself, which the process never reads.

| Store or cache | Present | What exists instead | Evidence |
|---|---|---|---|
| Relational or document database | No | No driver, connection string or query anywhere in the tree | [server.js:1]; zero packages locked [package-lock.json:6-12] |
| Key-value cache or session store | No | No cache client; no `Set-Cookie` is emitted, so there is no session to store | [server.js:7-9] |
| Filesystem at runtime | No | `fs` is never required; the process opens no file for reading or writing | [server.js:1] |
| In-memory application state | No | Two immutable constants and the server handle only | [server.js:3-4], [server.js:6] |
| Log or metrics sink | No | One line to stdout; no file, rotation or remote exporter | [server.js:13] |
| Durable definition of the system | Yes — source control | Four tracked files at commit `5313c12` | `git ls-files` |

```mermaid
flowchart LR
    subgraph ClientSide["Local caller"]
        Cli["HTTP client or harness"]
    end
    subgraph ProcSide["Node.js process — system boundary"]
        Parser["HTTP parser — frames request"]
        Dropped["Request data discarded — req unread<br/>server.js lines 6-10"]
        Literal["Response literals: status 200,<br/>Content-Type text/plain, body 14 bytes<br/>server.js lines 7-9"]
        Framing["Runtime framing: Date, Connection,<br/>Keep-Alive, Content-Length"]
        ReadyLine["Readiness line from hostname and port<br/>server.js line 13"]
        Stdout["Process stdout"]
    end
    subgraph StoreSide["Stores and caches"]
        None1["No database"]
        None2["No cache or session store"]
        None3["No runtime file I/O"]
    end
    Cli -->|"F1 request bytes over loopback"| Parser
    Parser --> Dropped
    Dropped -.->|"no data lineage to the response"| Literal
    Literal --> Framing
    Framing -->|"F2 200 text/plain 14 bytes"| Cli
    ReadyLine -->|"F3 once at startup"| Stdout
    ProcSide -.->|"never reads or writes"| None1
    ProcSide -.->|"never connects"| None2
    ProcSide -.->|"never opens a file"| None3
```

### 5.1.4 External Integration Points

The system integrates with four external entities, all of them local: the caller that exercises it, the host's TCP stack, the Node.js runtime installation and the npm CLI. No remote system, managed service, datastore, broker, identity provider or telemetry sink is referenced anywhere in the tree.

| System Name | Integration Type | Data Exchange Pattern | Protocol/Format |
|---|---|---|---|
| Local HTTP client or integration harness | Inbound runtime consumer; the system under test in the backprop flow named by the README | Request sent, single response received; request data discarded, response independent of the request | HTTP/1.1 (HTTP/1.0 accepted) over TCP on `127.0.0.1:3000`; body `text/plain`, 14 bytes |
| Host operating system (TCP stack, process supervision) | Platform provider | IPv4 loopback traffic delivered to the listener; process reaped on exit; stdout captured by the launching shell | TCP/IPv4 sockets; POSIX signals and exit statuses |
| Node.js runtime installation (v22.23.5 observed) | Platform dependency supplied by the operator, not packaged with the repository | Core `http` module loaded at startup; runtime supplies parser, event loop and default headers | JavaScript execution of `server.js` under the `http` module's HTTP/1.1 implementation |
| npm CLI (11.21.3 observed) | Build-and-launch tooling | Reads identity and the single `test` script; resolves nothing from the network; falls back to `node server.js` for `npm start` | JSON manifest and lockfile (`lockfileVersion: 3`) |

| System Name | SLA Requirement Defined in Repository | Basis for the Absence |
|---|---|---|
| Local HTTP client or integration harness | None | No availability, latency, throughput or error-rate target exists in any tracked file; §1.2.3 and §2.4.2 record the same gap at project level |
| Host operating system | None | No supervision unit, restart policy or resource limit is declared in the tree (§3.6.5) |
| Node.js runtime | None | The manifest declares no `engines` field, so no runtime version is required [package.json:1-11] |
| npm CLI | None | Only the placeholder `test` script consumes the manifest; nothing consumes the lockfile automatically [package.json:7] |

Two integration facts bound the section. First, the only inbound path is the loopback socket: reaching the service from another host is refused at the TCP layer (observed `curl` exit `7` against the host's non-loopback address), so no remote integration is possible without a source edit to [server.js:3]. Second, the process initiates no outbound call at all, which means the system has no egress dependency that could fail, time out or need a circuit breaker — an architectural property that removes whole categories of integration risk while leaving the fixture entirely dependent on the runtime and host the operator supplies.


## 5.2 Component Details

Three components make up the system: the service process that runs, the host platform it runs on, and the metadata and notice that describe it. Each is detailed below on the five dimensions the architecture turns on — purpose, technology, interfaces, persistence and scaling — followed by the interaction, state and sequence views.

### 5.2.1 HTTP Service Process (`server.js`)

**Purpose and responsibilities.** The process has one responsibility with four sequential parts, executed in the order written:

- Load the core `http` module through CommonJS `require` [server.js:1].
- Evaluate two immutable address constants, `hostname = '127.0.0.1'` and `port = 3000` [server.js:3-4].
- Create the server with an inline handler that sets `res.statusCode = 200`, sets `Content-Type: text/plain` and writes `Hello, World!\n` [server.js:6-10].
- Bind the listener and, in the listen callback, write the readiness line [server.js:12-14].

It performs no other action. There is no export, no class, no `module.exports`, no router, no middleware, no request logging, no configuration load, no signal handler, no error listener and no shutdown path [server.js:1-14].

**Technologies and frameworks.** JavaScript in CommonJS form, executed directly by the runtime with no transpilation, on the Node.js core `http` module and nothing else. The `test` script is the npm-init placeholder, so no test framework participates [package.json:7]; §3.2 records the framework inventory in full.

| Element | Selection | Version | Source |
|---|---|---|---|
| Language and module system | JavaScript, CommonJS | ES2015 syntax as used; no `type` field in the manifest | [server.js:1], [package.json:1-11] |
| HTTP implementation | Node.js core `http` module | Shipped with the runtime (v22.23.5 observed); no independent version | [server.js:1] |
| Application framework | None | — | [package.json:1-11] |
| Build or transpile step | None — source runs as written | — | §3.6.2 |

**Key interfaces and APIs.** Every interface the component exposes or consumes is listed below; the request object is consumed by nothing.

| Interface | Kind | Contract | Evidence |
|---|---|---|---|
| `http.createServer(handler)` | Consumed API | Returns an `http.Server`; the handler is registered for every request | [server.js:6] |
| `server.listen(port, hostname, callback)` | Consumed API | Acquires `127.0.0.1:3000`; invokes the callback once the socket is bound | [server.js:12] |
| `res.statusCode`, `res.setHeader`, `res.end` | Consumed API | Status `200`, one header, one 14-byte write that completes the response | [server.js:7-9] |
| `console.log` | Consumed global | One interpolated line on stdout at startup | [server.js:13] |
| `req` | Consumed but unused | Never dereferenced; method, path, headers and body have no effect | [server.js:6-10] |
| HTTP response contract | Exposed | `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!` + newline, for any method and any path | [server.js:7-9]; observed for `GET /`, `POST /nonexistent?q=1` with a body, `HEAD /`, HTTP/1.0 |
| Loopback TCP endpoint | Exposed | `127.0.0.1:3000`, IPv4 only, plain TCP | [server.js:3-4], [server.js:12] |
| Readiness line | Exposed | `Server running at http://127.0.0.1:3000/`, once per process lifetime | [server.js:13]; observed |
| Process status | Exposed | Exit `1` on failed bind; termination by signal with no message | observed `EADDRINUSE` exit `1`; observed `SIGTERM` |

**Data persistence requirements.** None. The component writes no file and reads none at runtime, holds no connection to any store and retains no request-derived value [server.js:1-14]. Its only external write is the readiness line to standard output, whose retention is decided entirely by the shell or supervisor that launched it (§4.3.1). Durability of the system's definition rests on version control, not on the process.

**Scaling considerations.**

| Dimension | Observed behaviour | Limit or blocker | Evidence |
|---|---|---|---|
| Concurrency within the process | Event-loop concurrency on one thread; each response is three synchronous statements, so no request waits on I/O | Bounded by one JavaScript thread and the loopback transport; no worker, thread pool entry for the handler, or cluster module | [server.js:6-10]; §2.4.2 baseline of 15,875 requests/s with 0.063 ms mean latency |
| Instances per host | One — a second bind fails hard | `EADDRINUSE`, exit `1`, no retry or port fallback | observed second launch; [server.js:3-4] |
| Configuration for replication | None — address and port are `const`, no environment or argument is read | Horizontal scaling on one host is impossible without editing the source | [server.js:3-4]; `PORT`/`HOST` overrides had no effect (§2.4.1) |
| Instances across hosts | Isolated and identical; nothing is shared, so replicas cannot diverge | Each host needs its own checkout and runtime | [server.js:1-14] |
| Memory growth with traffic | None — no per-request retention | RSS stable at 61,164 KB after 2,000 requests (§2.4.2) | §4.3.1 state inventory |
| Connection reuse | HTTP/1.1 keep-alive with a 5 s idle timeout, from runtime defaults | A client reconnecting after the timeout is client-initiated only | observed `Keep-Alive: timeout=5`; three requests on one socket |

The component therefore scales by replication of identical fixtures on separate hosts, never by adding resources to one instance. Because the response is constant and stateless, replicas are interchangeable in behaviour; the sole per-replica variable, the listening port, has no configuration surface.

### 5.2.2 Host Platform: Node.js Runtime and Core `http` Module

**Purpose and responsibilities.** The platform supplies everything the service does not implement itself: the HTTP/1.1 parser, socket acceptance and framing, keep-alive management, the four headers added on the wire, the event loop that runs the handler, the `console` implementation and process exit semantics. It is supplied by the operator's runtime installation and is not packaged with the repository.

**Technologies and frameworks.** Node.js v22.23.5 was observed in the inspected environment; the manifest declares no `engines` field, so the repository constrains no version and the dependency is an environmental assumption (A-03, §2.4.6) rather than a declared requirement [package.json:1-11].

**Key interfaces and APIs.** The relevant platform surfaces are the ones the service uses plus the one it declines: `http2` and `https` exist in the same runtime but are never imported, so the protocol ceiling is HTTP/1.1 without TLS [server.js:1]. Behaviour that originates in the platform and appears on the wire includes `Date`, `Connection`, `Keep-Alive` and `Content-Length`, the parser's `400`/`431` rejections, the 5 s keep-alive idle timeout, and the `EADDRINUSE` error raised as an unhandled `error` event (§4.3.2).

**Data persistence requirements.** None. The platform keeps only in-memory socket and parser state per connection, released on close or keep-alive expiry.

**Scaling considerations.** The runtime determines the ceiling: a single execution thread, cooperative scheduling, no preemption. Because the handler never blocks on I/O or computes on request data, the process can saturate a loopback benchmark without queueing delay (§2.4.2), but a long-running synchronous handler added later would stall every connection — a constraint worth recording because nothing in the current design guards against it.

### 5.2.3 Packaging and Documentation Artifacts (`package.json`, `package-lock.json`, `README.md`)

**Purpose and responsibilities.** These three files describe the system without executing. The manifest supplies identity (`hello_world`, `1.0.0`, MIT), an unmodified `main` path and one placeholder script; the lockfile pins `lockfileVersion: 3` with a single root entry and no packages; the notice records the fixture role and the no-touch constraint.

**Technologies and frameworks.** JSON consumed by npm 11.21.3, and Markdown read only by humans and agents. Neither the lockfile nor the notice is read by the runtime.

**Key interfaces and APIs.** The npm CLI reads the manifest for `npm start` and `npm test`; npm's fallback rule is what makes `npm start` launch `node server.js` despite no `start` script being declared [package.json:6-8]. The manifest's two defects are interfaces that misdescribe the artifact: `main` names `index.js`, which is absent, so the package cannot be required as a library, and `test` exits `1` by design, so no gate exists [package.json:5], [package.json:7].

**Data persistence requirements.** Static files under version control; the process never reads them, so no runtime coupling exists between code and metadata.

**Scaling considerations.** Not applicable — these artifacts have no runtime footprint and no per-instance behaviour. Their practical significance is change control: the README's constraint [README.md:2] is the reason every gap in this section is documented rather than remediated.

### 5.2.4 Required Diagrams

The following three views are exhaustive for the system: how the components interact, what states the process and a connection pass through, and what the key flows look like over time. Canonical flow and state diagrams also appear in §4.4; those below are drawn at component granularity.

**Component interaction.** The platform mediates every interaction; the service's components never call each other directly except along the single bootstrap chain.

```mermaid
flowchart TB
    subgraph HostZone["Host machine"]
        Caller["Local HTTP client or harness"]
        subgraph ProcZone["Node.js process — system boundary"]
            Boot["Bootstrap: require http + constants<br/>server.js lines 1-4"]
            Srv["Server instance from http.createServer<br/>server.js line 6"]
            Hdl["Inline handler — status, header, body<br/>server.js lines 7-9"]
            Lis["Listener 127.0.0.1:3000<br/>server.js line 12"]
            Log["Readiness console.log<br/>server.js line 13"]
        end
        subgraph PlatZone["Host platform"]
            Parser["HTTP parser and socket framing"]
            Loop["Event loop — single thread"]
            Headers["Wire headers: Date, Connection,<br/>Keep-Alive, Content-Length"]
        end
    end
    subgraph MetaZone["Metadata and notice"]
        Man["package.json"]
        Lock["package-lock.json"]
        Readme["README.md — no-touch constraint"]
    end
    NpmCli["npm CLI"]
    Caller -->|"request bytes"| Parser
    Parser -->|"parsed request object"| Loop
    Loop -->|"dispatch"| Hdl
    Boot --> Srv
    Srv --> Hdl
    Boot --> Lis
    Lis -->|"listen callback"| Log
    Lis -->|"accept"| Parser
    Hdl -->|"status, header, 14-byte body"| Headers
    Headers -->|"response bytes"| Caller
    NpmCli -->|"reads"| Man
    NpmCli -->|"reads"| Lock
    Man -.->|"npm start fallback"| Boot
    Readme -.->|"constrains change"| Man
```

**State transitions.** Two transition systems exist. The process lifecycle runs once per launch; the connection lifecycle repeats per socket. There is no application-level state machine, because the handler holds no state to transition.

```mermaid
stateDiagram-v2
    [*] --> Initialising: operator runs node server.js
    Initialising --> Binding: module loaded, listen called
    Binding --> Ready: bind succeeds
    Binding --> Failed: EADDRINUSE or other bind error
    Ready --> Serving: request accepted
    Serving --> Ready: response completed
    Ready --> Terminated: SIGTERM or SIGINT
    Serving --> Terminated: SIGTERM or SIGINT
    Failed --> [*]: exit code 1
    Terminated --> [*]: exit by signal, no shutdown message
    Ready --> [*]: readiness line already emitted once
```

```mermaid
stateDiagram-v2
    [*] --> Connected: TCP accept on loopback
    Connected --> Rejected: parser rejects frame (400 or 431)
    Connected --> Handled: parser accepts frame
    Handled --> IdleKeepAlive: HTTP/1.1 without Connection close
    Handled --> Closed: HTTP/1.0 or explicit close
    IdleKeepAlive --> Handled: next request within 5 seconds
    IdleKeepAlive --> Closed: 5 second idle timeout
    Rejected --> Closed: Connection close
    Closed --> [*]
```

**Sequence diagrams for key flows.** Three flows cover the observable behaviour: a successful exchange including startup, a parser rejection, and a startup failure.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Proc as Node.js process
    participant Plat as Runtime HTTP layer
    participant Cli as Local client
    Op->>Proc: node server.js
    Proc->>Plat: http.createServer(handler)
    Proc->>Plat: server.listen(3000, 127.0.0.1)
    Plat-->>Proc: listening, listen callback runs
    Proc->>Op: "Server running at http://127.0.0.1:3000/"
    Cli->>Plat: any method, any path over loopback
    Plat->>Proc: parsed request object (never read)
    Proc->>Plat: statusCode 200, Content-Type text/plain
    Proc->>Plat: res.end "Hello, World!" + newline
    Plat-->>Cli: 200 OK, 14 bytes, keep-alive timeout 5
    Op->>Proc: SIGTERM
    Proc-->>Op: exit by signal, stdout unchanged
```

```mermaid
sequenceDiagram
    autonumber
    participant Cli as Local client
    participant Plat as Runtime HTTP layer
    participant Proc as Node.js process
    Cli->>Plat: malformed request line or oversized header
    Plat-->>Cli: 400 Bad Request or 431, Connection close
    Note over Proc: handler never invoked, no log emitted
    Cli->>Plat: well-formed request
    Plat->>Proc: handler invoked
    Proc-->>Cli: 200 OK, 14 bytes
```

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Proc as Second process instance
    participant Plat as OS and Node.js runtime
    Op->>Proc: node server.js (port 3000 already bound)
    Proc->>Plat: server.listen(3000, 127.0.0.1)
    Plat-->>Proc: error event EADDRINUSE (no listener registered)
    Proc->>Op: uncaught exception trace on stderr
    Proc-->>Op: exit code 1, no readiness line
```


## 5.3 Technical Decisions

Every decision below is reconstructed from the code and the repository's stated purpose, not from a design record: the tree contains no design document, no RFC and no ADR file. Each decision is therefore stated together with the evidence that fixes it and the cost the code accepts as a result.

### 5.3.1 Architecture Style Decisions and Tradeoffs

The style was driven by one requirement — that a backprop integration harness can depend on an invariant response — and every other capability was traded away to keep that invariant unbreakable.

| Decision | Rationale | Tradeoff Accepted | Evidence |
|---|---|---|---|
| Single process, single file, no module decomposition | The whole behaviour is three statements, so a module boundary would add indirection without isolation | No unit-test seam, no replaceable element, no partial deployment; any change is a whole-file change | [server.js:1-14]; §2.4.5 |
| Stateless design with no datastore | A fixture cannot depend on state that a pipeline might not provision, and statelessness guarantees replicas cannot diverge | No persistence, no history, no per-client behaviour, no ability to evolve into a stateful service without redesign | [server.js:1-14]; §4.3.1 |
| Address and port as compile-time literals | Eliminates configuration drift so every instance is identical | No environment override, one instance per host, no horizontal scaling without a source edit | [server.js:3-4]; `PORT`/`HOST` overrides had no effect (§2.4.1) |
| Loopback-only bind | Replaces the entire authentication and network-perimeter layer with one address literal | The service is unusable from another host and cannot be exposed without a source edit | [server.js:3], [server.js:12]; off-host request refused |
| No framework | Routing, middleware, templating and body parsing have no consumer because `req` is never read | No framework-provided logging, error handling, request timeouts or graceful shutdown; each is absent and observed as a gap (§2.4.2, §4.3.2) | [server.js:1], [server.js:6-10] |
| No build step, no container, no pipeline | The artifact is the source; startup is bind-then-log | Delivery is manual and unverified; no image, no isolation beyond the loopback bind, no gate on change (§3.6.4) | root inventory; §3.6.5 |
| No automated tests | Adding a runner would introduce the first dependency and still not change the served bytes | The response contract, the port and the bind are all unprotected; `npm test` exits `1` [package.json:7] | §2.4.5 |

### 5.3.2 Communication Pattern Choices

| Aspect | Choice as built | Why it is sufficient here | Alternative excluded and why |
|---|---|---|---|
| Interaction model | Synchronous request-response; one response per request, no streaming | The payload is 14 constant bytes, so there is nothing to stream, chunk or page | Server-sent events, WebSocket and chunked streaming have no data to carry |
| Protocol | HTTP/1.1 over plain TCP; HTTP/1.0 also answered | The runtime's default implementation is HTTP/1.1 and no feature used requires more | HTTP/2 and TLS excluded because `http2` and `https` are not imported [server.js:1]; plaintext is tolerable only on loopback |
| Initiation direction | Inbound only — the process dials nothing | No downstream system exists to consult | Outbound HTTP client, message producer and callback/webhook patterns are all absent |
| Connection management | Persistent connections by runtime default (`keep-alive`, `timeout=5`) | Cheap reuse for a harness issuing repeated probes; nothing to tune at 14 bytes per reply | Explicit `Connection: close` or custom timeouts are never set [server.js:1-14] |
| Asynchronous work | None per request; the handler is a synchronous three-statement function | No I/O, no timer, no callback, so nothing can be delayed or reordered | `async`/`await`, `Promise`, `setTimeout` and `setInterval` appear nowhere in the tree |
| Messaging and events | No broker, no queue, no event bus, no webhook endpoint | The only callback registrations are the listen callback and the per-request handler | Publish/subscribe and batch patterns would require infrastructure the fixture must not depend on |
| Error signalling to callers | Only through HTTP status from the runtime parser (`400`, `431`) or connection refusal | The application itself cannot fail, so no application-level error channel was designed | No error body, no problem-details format, no retry hint and no `Retry-After` header |

### 5.3.3 Data Storage Solution Rationale

No storage solution was selected because nothing is stored. The decision is deliberate and load-bearing rather than incidental: a fixture whose job is to answer identically cannot afford a dependency on data that a consumer's environment might not contain.

| Storage concern | Decision | Consequence for the architecture | Evidence |
|---|---|---|---|
| Persistent data model | None — no schema, entity, migration or seed | No provisioning step precedes startup; the process is ready after the bind | [server.js:1-14]; no `fs`, no driver |
| Read/write path | Neither — the process performs no runtime I/O | Latency is one socket write; failure modes reduce to bind, parse and transport | §2.4.2 |
| Session or identity storage | None — no cookie, token or session concept | Every request is independent; no client can carry state between requests | [server.js:7-9] |
| Durability of the system definition | Version control only — four tracked files at commit `5313c12` | Restoring the system means checking out the repository and starting it | `git ls-files` |
| Data that would be needed to change this decision | A place to put state and a reason to keep it | Adding persistence would introduce the repository's first external service and the fixture's first environmental dependency, contradicting [README.md:2] | §1.3.2 scope exclusions |

### 5.3.4 Caching Strategy Justification

There is no cache, and none is warranted, because the response is already the degenerate case a cache would produce: identical bytes computed from constants in nanoseconds.

| Caching layer | Present | What exists instead | Evidence |
|---|---|---|---|
| HTTP cache directives | None | No `Cache-Control`, `Expires`, `ETag`, `Last-Modified` or `Vary` header is emitted | [server.js:7-9] |
| Conditional request support | None | `If-None-Match` and `If-Modified-Since` are never read; `304` is never returned | [server.js:6-10] |
| Application-level memoisation | Not needed | Nothing is computed per request, so there is no result to memoise | [server.js:7-9] |
| In-process or external cache store | None | No client, no connection, no key space | [package.json:1-11] |
| Reuse that does occur | Connection reuse | The runtime keeps HTTP/1.1 connections alive for 5 s of idle time; three requests were served on one socket | observed `Keep-Alive: timeout=5` |
| Caching risk accepted | None material | Because the body is a literal, a stale copy cannot differ from a fresh one; a caller caching the response cannot observe drift | [server.js:9] |

The architectural point is that caching normally trades freshness for speed. Here the freshness question does not arise: the response has no source of truth beyond the source line itself, so any intermediate cache is exactly as correct as the origin.

### 5.3.5 Security Mechanism Selection

Security rests on a single mechanism — the loopback bind — with every other control absent by design.

| Control area | Mechanism selected | Consequence | Evidence |
|---|---|---|---|
| Network exposure | IPv4 loopback bind `127.0.0.1:3000` as the sole access-control mechanism | Only processes on the same host can connect; an off-host attempt is refused at the TCP layer. There is no firewall rule, proxy or allow-list in the repository | [server.js:3], [server.js:12]; off-host `curl` exit `7` |
| Authentication | None | No credential, token, certificate or API key exists or is validated, because no request data is read | [server.js:6-10] |
| Authorization | None | There is one operation available to every caller; no subject, role or policy exists | [server.js:6-10] |
| Transport protection | None — plain HTTP, no TLS | Traffic is unencrypted on a loopback socket; exposing the listener would require code changes and would breach the documented constraint | [server.js:1]; `https`/`tls` never imported |
| Input validation and injection defence | Not applicable by construction | `req` is never dereferenced, and no path, query, header, shell, template or deserialisation sink exists | [server.js:6-10] |
| Secrets management | None needed | The tree contains no secret, credential or secret-store reference; the only strings are two address literals and the greeting | [server.js:1-14] |
| Supply-chain exposure | Zero third-party packages declared or locked, so nothing is fetched at install and no integrity hash exists to verify | Compromise through a dependency is impossible; the trust boundary reduces to the Node.js runtime itself | [package.json:1-11], [package-lock.json:6-12] |
| Denial-of-service posture | No rate limit, concurrency cap or timeout tuning | A local client can saturate the single event loop; the blast radius is confined to the host because remote clients cannot connect | [server.js:1-14]; §2.4.4 |
| Error disclosure | Bind failures print a full runtime stack trace, including internal paths, to stderr | Minor disclosure to whoever collects stderr; the only error the process can raise at startup | observed `EADDRINUSE` trace |

The reasoning that makes this coherent is scope: a service that reads nothing, stores nothing and returns a constant has no data to protect and no privilege to escalate. That reasoning is bounded strictly by the loopback bind — the moment the listener is exposed beyond the host, plaintext transport and absent authentication become the dominant architectural risks.

### 5.3.6 Architecture Decision Records

The records below capture the decisions an assessor would otherwise have to infer from the code. They are written retrospectively; the repository holds no ADR file.

| ADR ID | Decision | Rationale | Consequence |
|---|---|---|---|
| AD-01 | Build the service on the core `http` module rather than a web framework | Every required capability is expressible in three statements [server.js:7-9]; framework features have no consumer | No framework logging, error middleware, timeouts or graceful shutdown; §3.2.4 records the same tradeoff |
| AD-02 | Bind `127.0.0.1:3000` from literals, with no configuration surface | Determinism and one-command startup; a caller knows the address without discovery | One instance per host; reconfiguration requires a source edit; assumption A-01 (§2.4.6) |
| AD-03 | Answer every method and path identically, ignoring `req` | The contract is one invariant, which is what makes the fixture usable as an oracle | The endpoint is not extensible; any routing requirement implies a new design |
| AD-04 | Keep the process stateless with no datastore or cache | Removes provisioning, schema and data-consistency risk from a disposable fixture | No persistence, no history, no per-client variation |
| AD-05 | Declare no dependencies and lock none | Install resolves nothing from the network; the audit surface is the runtime alone | No library for logging, config, validation or testing; no `integrity` hash exists [package-lock.json:6-12] |
| AD-06 | Ship no build, container, pipeline or supervisor | The source is the artifact; startup is bind-then-log | Manual delivery, no isolation beyond loopback, no restart policy, no quality gate (§3.6.4) |
| AD-07 | Accept the runtime's default socket and HTTP behaviour instead of configuring it | Defaults give keep-alive, header framing and parser rejection for free | Wire details vary with the runtime version, so callers must assert status, content type and body rather than an exact header set (A-04, §2.4.6) |
| AD-08 | Leave the manifest defects and the missing tests in place | [README.md:2] forbids modifying the checkout, so the defects are recorded rather than remediated | `main` points at a missing file and `npm test` exits `1`; both are documented in §2.4.5 and this section |

### 5.3.7 Decision Tree

Two decision trees are relevant. The first shows where a single request can diverge — at the runtime's parser only, never inside the application. The second shows the questions the current architecture already answers, and the point at which a new requirement would force a different architecture rather than a code change.

```mermaid
flowchart TD
    Start["Request arrives on 127.0.0.1:3000"]
    Accept{"TCP connection accepted<br/>from loopback?"}
    Refuse["Connection refused before<br/>any application code runs"]
    Parse{"Runtime HTTP parser<br/>accepts the frame?"}
    Reject["Runtime replies 400 or 431<br/>with Connection close"]
    Dispatch["Handler invoked — server.js lines 6-10"]
    Method{"Method or path<br/>influences behaviour?"}
    Never["Never — req is not dereferenced"]
    Respond["Set statusCode 200, Content-Type text/plain,<br/>write 14-byte literal"]
    KeepAlive{"HTTP/1.1 without<br/>Connection close?"}
    Idle["Connection kept alive, idle timeout 5 s"]
    Close["Connection closed by runtime"]
    Start --> Accept
    Accept -->|"no, non-loopback address"| Refuse
    Accept -->|"yes"| Parse
    Parse -->|"malformed"| Reject
    Parse -->|"valid"| Dispatch
    Dispatch --> Method
    Method -->|"asking"| Never
    Never -->|"single path"| Respond
    Respond --> KeepAlive
    KeepAlive -->|"yes"| Idle
    KeepAlive -->|"no, HTTP/1.0 or explicit close"| Close
```

```mermaid
flowchart TD
    Q1{"Must the response be<br/>byte-identical across runs?"}
    Req1["Requirement: determinism for an<br/>integration oracle — README.md line 2"]
    Q2{"Does any request value<br/>need to be read?"}
    Req2["No consumer for routing, parsing,<br/>negotiation or persistence — section 1.3.2"]
    Q3{"Can the caller reach the host<br/>by any other address?"}
    Req3["No — single-host harness — assumption A-06"]
    Q4{"Is state needed between<br/>requests?"}
    D1["Decision AD-01, AD-03: core http,<br/>single fixed response"]
    D2["Decision AD-02, AD-05: literals only,<br/>zero dependencies"]
    D3["Decision AD-04: stateless,<br/>no datastore or cache"]
    D4["No TLS, no authN, loopback bind<br/>as the only control — AD-02"]
    Change["New requirement: read request data, expose off-host, or keep state<br/>— would force a new architecture, not a branch in this one"]
    Req1 --> Q1
    Q1 -->|"yes"| Q2
    Q2 -->|"no"| D1
    Q2 -->|"yes, hypothetically"| Change
    Q1 --> Req2
    Req2 --> Q3
    Q3 -->|"no"| D4
    Q3 -->|"yes"| Change
    Q1 --> Q4
    Q4 -->|"no"| D3
    Q4 -->|"yes"| Change
    D1 --> D2
    Req3 --> D4
    D4 --> Done(["Architecture as built:<br/>single process, stateless, loopback-only, dependency-free"])
    D3 --> Done
    D2 --> Done
```


### 5.3.8 Architectural Question Traceability

The two trees in §5.3.7 reduce to five architectural questions. This table is the authoritative reading of the second tree: every answer it gives is fixed by evidence, and the "Forced outcome" column names the decision that follows.

| Architectural question | Answer in this repository | Forced outcome | Evidence |
|---|---|---|---|
| Must the response be byte-identical across runs? | Yes — the project exists to be an integration oracle for a backprop harness | Single fixed response, no request-derived value (AD-03) | [README.md:2]; [server.js:7-9] |
| Does any request value need to be read? | No consumer exists for method, path, headers, query or body | The handler ignores `req` entirely; no router, parser, negotiator or validator (AD-01, AD-03) | [server.js:6-10]; §1.3.2 |
| Can a caller reach the host by any address other than loopback? | No — all legitimate callers are on the same host | Loopback bind serves as the sole control; no TLS, authentication or authorization (AD-02) | [server.js:3]; assumption A-06 (§2.4.6) |
| Is state needed between requests? | No — each response is independent and nothing is retained | Stateless process, no datastore, no cache, no session store (AD-04) | [server.js:1-14]; §4.3.1 |
| Must the deployment vary per environment? | No — one address, one port, one identical artifact | No configuration surface, no build, no container, no supervisor (AD-02, AD-06) | [server.js:3-4]; §3.6.5 |

A "yes" to the first question combined with a "yes" to any of the remaining four would not be satisfiable inside this architecture: reading request data, exposing the listener off-host, or retaining state each require a component the repository does not contain and the README discourages adding [README.md:2]. That is why §5.3.7 shows those branches terminating at a redesign rather than at a code change.


## 5.4 Cross-Cutting Concerns

The four concerns below that the system does implement — startup signalling, absence of request logging, edge-only error handling and loopback-based security — are properties of the code as written. The remaining concerns exist only as absences, and each absence is stated with the evidence that establishes it rather than as a recommendation.

### 5.4.1 Monitoring and Observability

The system exposes two observable signals and no instrumentation. There is no health endpoint, no readiness probe path, no metrics endpoint, no status field and no administrative surface anywhere in the tree.

| Observability capability | Present | What the operator must rely on instead | Evidence |
|---|---|---|---|
| Liveness signal | Partial — the readiness line, printed once when the bind succeeds | Reading stdout, or a successful request | [server.js:13] |
| Health or readiness endpoint | None | A probe request to any path returns `200` with the constant body, which is itself the liveness check | [server.js:6-10] |
| Metrics (counters, latency histograms) | None | Nothing; no counter is incremented anywhere | [server.js:1-14] |
| Service-level indicators | None defined | §2.4.2 supplies an unasserted baseline only (15,875 requests/s, 0.063 ms mean latency, RSS 61,164 KB after 2,000 requests) | §2.4.2 |
| Alerting hooks | None | None; no alert rule, exporter or agent configuration exists | root inventory |
| External dependency health | Not applicable | The process has no outbound dependency to watch | [server.js:1-14] |
| Failure visibility | Exit code and stderr only | The bind-failure trace and exit code `1`; after startup, a request-level failure is indistinguishable from success | observed `EADDRINUSE` trace; §4.3.2 |

Effective observability is therefore external to the system: the meaningful measurement is taken by the caller that exercises the fixture, comparing the response it expected with the response it received. The architecture supports that measurement well — a 14-byte constant body and a `text/plain` content type are trivial to assert — but contributes nothing to it.

### 5.4.2 Logging and Tracing Strategy

The service has exactly one output statement and no logging framework. `console.log` writes a single templated line at startup from the two address constants; nothing else in the process ever writes to stdout or stderr [server.js:13]. A request, a rejected request, an aborted connection and a served response all produce no output.

| Logging concern | As built | Consequence | Evidence |
|---|---|---|---|
| Framework or library | None — the runtime's `console` only | No levels, no structured fields, no sampling, no redaction | [server.js:13]; no logger package declared [package.json:1-11] |
| Record volume | One record per process lifetime | 2,000 requests produced no additional output beyond the readiness line | §2.4.2 observation; [server.js:13] |
| Log destination | Process stdout, inherited from the launching shell | Retention, rotation and shipping are entirely the operator's responsibility | [server.js:13] |
| Request logging | None | Method, path, status and timing are never recorded; no access log exists | [server.js:6-10] |
| Correlation and request identifiers | None | There is nothing to correlate: no downstream call, no multi-step work, no request record | [server.js:1-14] |
| Trace spans and context propagation | None | No tracer SDK, no `traceparent` handling, no exporter | `trace`, `otel` and `prometheus` appear in no tracked file |
| Error logging | None application-level; only the runtime's uncaught-exception trace on stderr | A bind failure is diagnosable; a request rejection is visible only to the rejecting client | observed `EADDRINUSE` trace |
| Sensitive data in logs | None possible | The only logged strings are the address and port the code itself chose | [server.js:3-4], [server.js:13] |

The architectural reading is that logging was traded away for determinism and silence: a fixture that emitted per-request records would give a harness output to parse and a supervisor files to rotate, in exchange for information that the harness already holds on the client side.

### 5.4.3 Error Handling Patterns

Error handling is entirely absent from the application and entirely delegated to the runtime and the operating system. `server.js` contains no `try`, `catch`, `if`, `else`, `switch` or ternary, no `server.on('error')` listener, no `clientError` listener and no signal handler, so every failure surfaces at the process edge.

| Error class | Detected by | Application handling | Observable outcome | Evidence |
|---|---|---|---|---|
| Bind failure (`EADDRINUSE`) | Runtime, raised as an `error` event on the server object | None — the event has no listener, so the runtime throws from `node:events` | Stack trace on stderr, exit code `1`, no readiness line | observed; [server.js:12] |
| Malformed request frame | Runtime HTTP parser | None | `400 Bad Request` with `Connection: close`; the handler never runs | observed |
| Oversized headers (over 16,384 bytes) | Runtime HTTP parser | None | `431 Request Header Fields Too Large` | §4.3.2 observation |
| HTTP/1.1 request without `Host` | Runtime HTTP parser | None | `400` with a chunked empty body | §4.3.2 observation |
| Client abort mid-request | Runtime socket handling | None | No response and no log line; the process continues serving | observed abort-then-serve probe |
| Termination signal | Operating system | None | Exit by signal, no drain, no shutdown message | observed `SIGTERM` |
| Application exception inside the handler | Not reachable | Three literal statements that allocate nothing and read no input cannot throw in practice | Would terminate the process, since no handler is registered | [server.js:7-9] |

Three patterns are therefore absent together, and their absence is coherent rather than accidental: no retry, because there is no outbound call; no fallback, because there is no alternate port, address, route or degraded mode; and no dead-letter or error queue, because no message is consumed or produced. The only default behaviour in the stack belongs to npm, which falls back to `node server.js` for `npm start` when no `start` script is declared [package.json:6-8] — a launch-path fallback, not a runtime one.

```mermaid
flowchart TD
    Launch["Operator launches node server.js"] --> Bind{"Bind 127.0.0.1:3000 succeeds?"}
    Bind -->|"no"| BindErr["Runtime throws uncaught error event<br/>EADDRINUSE errno -98 syscall listen"]
    BindErr --> Stderr["Stack trace printed to stderr"]
    Stderr --> ExitOne["Exit code 1 — no readiness line"]
    ExitOne --> Manual["Operator frees the port and relaunches"]
    Bind -->|"yes"| Ready["Readiness line on stdout"]
    Ready --> Accept{"Request arrives on loopback?"}
    Accept -->|"non-loopback"| Refused["TCP connection refused<br/>no application code runs"]
    Accept -->|"loopback"| Parser{"Runtime parser accepts frame?"}
    Parser -->|"malformed or oversized"| Reject["Runtime answers 400 or 431<br/>with Connection close"]
    Parser -->|"valid"| Serve["Handler writes 200 text/plain 14 bytes"]
    Reject --> NoLog1["No application log, no metric,<br/>process unaffected"]
    Serve --> NoLog2["No application log, no metric"]
    NoLog1 --> Alive["Process keeps serving"]
    NoLog2 --> Alive
    Alive --> Signal{"Signal received?"}
    Signal -->|"SIGTERM or SIGINT"| Kill["Immediate termination<br/>no drain, no shutdown message"]
    Signal -->|"none"| Accept
    Click(["Client abort mid-request"]) --> Silent["Socket torn down, no log line"]
    Silent --> Alive
    Refused --> Alive
```

### 5.4.4 Authentication and Authorization Framework

No authentication or authorization framework exists, and the architecture replaces both with one network boundary.

| Concern | As built | What compensates | Evidence |
|---|---|---|---|
| Identity and authentication | No identity concept: no credential, token, certificate, API key or `Authorization` header is read | The loopback bind admits only local processes | [server.js:6-10]; [server.js:3] |
| Authorization and roles | No subject, role, scope or policy; the single operation is available to every caller | There is no privileged operation, resource or data to protect | [server.js:6-10] |
| Session management | None — no cookie is set, no store exists, no expiry is tracked | Every request is stateless and complete on its own | [server.js:7-9] |
| Transport security | Plain HTTP, no TLS termination in the process | Unencrypted traffic never leaves the host | [server.js:1] |
| Security headers | None — no `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options` or CSP header | No browser-facing content, no HTML, no script | [server.js:7-9] |
| Boundary enforcement point | The bind address alone | Any local process is equally trusted; the model is host-level trust, not user-level | [server.js:3], [server.js:12] |
| Assumption that sustains this design | All legitimate callers are on the same host (A-06) | If it fails, there is no mechanism to allow a remote caller without a source edit | §2.4.6 |

The dependency direction matters: because authentication is absent, the loopback bind is not a convenience but the security control. Exposing the listener would therefore be an architectural change spanning transport, identity, rate limiting and audit, not a configuration change.

### 5.4.5 Performance Requirements and SLAs

No SLA, SLO, latency target, throughput target, availability objective or error-rate budget is defined anywhere in the repository. What exists is a measured baseline for the fixed-response path and a design that makes performance a property of the transport rather than of the code.

| Performance aspect | Requirement defined | Behaviour as built | Evidence |
|---|---|---|---|
| Response latency | None | Three synchronous statements, no I/O and no request-derived work, so latency is one socket write | [server.js:6-10]; §2.4.2 |
| Throughput | None | 15,875 requests/s at 50 concurrent sockets, 0.063 ms mean latency over 2,000 requests | §2.4.2 measurement |
| Concurrency | No cap, timeout or queue configured | Event-loop concurrency on one thread; runtime defaults for `headersTimeout` (60 s) and `requestTimeout` (300 s) | [server.js:1-14]; inherited runtime defaults |
| Response size | Implicitly 14 bytes, but not asserted anywhere | 14-byte body plus a 149-byte status and header block | [server.js:9]; §2.4.2 |
| Startup time | None | Bind then one log line; no build, install, migration or warm-up | [server.js:12-14] |
| Steady-state footprint | None | RSS 61,164 KB with 7 threads after 2,000 requests; no growth with traffic because nothing is retained | §2.4.2; §4.3.1 |
| Availability objective | None | No supervisor, no replica set, no restart policy; a terminated process stays down until relaunched | §3.6.5 |
| Output stability under load | None | 2,000 requests produced no additional log output and one unique body checksum under 20-way concurrency | §2.4.2; observed concurrency probe |

The important architectural consequence is that performance risk sits outside the application. The handler cannot become slow through data volume, contention or downstream latency, because it has none of those inputs; the only variables are the runtime's socket handling and the host's event loop. Equally, the absence of any published objective means a consumer cannot cite a target that the fixture has promised to meet — an honest reading is that the fixture offers determinism, not capacity.

### 5.4.6 Disaster Recovery Procedures

Disaster recovery reduces to restarting a process, because there is no state to lose, no backup to restore and no replica to fail over to.

| DR concern | As built | Rationale or consequence | Evidence |
|---|---|---|---|
| Recovery point objective (RPO) | Zero data loss by construction — nothing is persisted | The system holds no data whose loss could matter; the only durable artifact is the source checkout | [server.js:1-14]; §4.3.1 |
| Recovery time objective (RTO) | The time to relaunch the process — bind then one log line | No build, install, migration or dependency resolution precedes startup | [server.js:12-14]; §3.6.5 |
| Backup procedure | None needed beyond version control | Four tracked files at commit `5313c12` fully define the system | `git ls-files` |
| Restore procedure | Check out the repository, then `node server.js` (or `npm start`, via npm's fallback) | The artifact is the source; no external asset is required | §3.6.5; [package.json:6-8] |
| Automatic restart | None — no supervisor unit, restart policy, orchestrator or self-healing mechanism | A terminated process remains down until an operator relaunches it | root inventory; observed `SIGTERM` exit |
| Failover | Not applicable — no replica, no leader, no shared state | Because instances share nothing, replicas on other hosts would be interchangeable in behaviour, but each needs its own checkout and runtime | [server.js:1-14]; §2.4.3 |
| Single point of failure | The single process on the single host, on the single fixed port `3000` | A second instance on the same host cannot start; the port is not configurable | [server.js:3-4]; observed `EADDRINUSE` |
| Blast radius | Local only | The listener is loopback-bound, so a failure or compromise is contained to the host | [server.js:3] |
| Graceful degradation | None — no reduced mode, fallback port or cached response path | There is no partial capability to degrade to; the response is the whole service | [server.js:6-10] |
| Data-loss risk on abrupt termination | None | No buffered application state and no in-flight write beyond one socket's response | [server.js:7-9] |

Recovery guidance for the operator is therefore three steps: free port `3000` if it is held (for example with `lsof -ti tcp:3000 -sTCP:LISTEN`), relaunch the process, and confirm the readiness line appears before sending a probe request. Anything beyond that — automatic restart, multi-host failover, traffic shifting — would require infrastructure the repository does not contain and, in the case of a second local port, a source edit the README discourages [README.md:2].


## 5.5 References

Every claim in this section rests on the four files of the checkout and on observations of the running process. No external web source was consulted, and no material outside the repository informed the architecture described here.

**Repository files**

- `server.js` — the entire runtime component: core `http` import (line 1), the `hostname`/`port` literals (lines 3-4), the `http.createServer` call with its inline handler (lines 6-10), the `server.listen` bind (line 12) and the readiness `console.log` (line 13). Establishes the process topology, the response contract, the loopback bind, the absence of error and signal handling, and the absence of any per-request state.
- `package.json` — identity (`hello_world`, `1.0.0`, MIT), the stale `main` path `index.js` (line 5), the placeholder `test` script (line 7), and the absence of `dependencies` and `engines`. Establishes the zero-dependency posture and the missing regression gate.
- `package-lock.json` — `lockfileVersion: 3` with a single root entry in the `packages` map (lines 6-12). Establishes that `npm install` resolves nothing from the network and that no `integrity` hash exists.
- `README.md` — the two-line notice naming the project a backprop integration fixture that must not be touched (line 2). Establishes the purpose that every architectural tradeoff in this section is weighed against.

**Repository folders**

- repository root (`""`) — contains exactly the four files above and no sub-folder, build descriptor, container definition, CI workflow, configuration file or test file. Establishes every absence claim about tooling, deployment and observability.

**Runtime observations** (Node.js v22.23.5, npm 11.21.3, branch `15_Dec`)

- Startup and shutdown: the readiness line emitted once; termination by `SIGTERM` with no shutdown message and no additional output.
- Response framing: `200 OK` with `Content-Type: text/plain`, `Content-Length: 14`, `Connection: keep-alive`, `Keep-Alive: timeout=5`; body byte-identical to the source literal. Same result for `POST /nonexistent?q=1` with a body, for `HEAD /`, and for HTTP/1.0 (answered with `Connection: close`).
- Connection reuse: three requests served on one socket.
- Determinism: 20 concurrent requests to distinct paths returned 20 identical bodies.
- Boundary: a request to the host's non-loopback address was refused (`curl` exit `7`).
- Bind failure: a second instance raised an unhandled `error` event (`EADDRINUSE`, `errno -98`, `syscall listen`) and exited `1`.
- Absence check: a repository-wide text search for cache, datastore, logger, metrics, trace, auth, TLS, router, middleware, async, timer and cluster constructs returned only the manifest's `author` field.

**Diagram validation**

- All Mermaid diagrams in §5.1-§5.4 were rendered with the local Mermaid CLI (v12.2.0) to confirm their syntax before publication.

**Internal cross-references**

- §1.2 System Overview — project context, capability inventory and the absence of defined KPIs.
- §1.3 Scope — the exclusions that make the absent capabilities deliberate.
- §2.4 Implementation Considerations — constraints, the performance baseline quoted in §5.4.5, scalability limits in §5.2.1, security implications in §5.3.5, and assumptions A-01 to A-07.
- §3.2 Frameworks & Libraries and §3.6 Development & Deployment — the framework inventory and the deployment model that §5.2 relies on.
- §4.1 System Workflows, §4.3 Technical Implementation and §4.4 Required Diagrams — the canonical flow, state and error diagrams at feature granularity.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Core Services Architecture is not applicable for this system.**

The repository contains no microservices, no distributed architecture and no distinct service components. Exactly one component executes: a single Node.js process whose entire behaviour is fourteen lines of CommonJS in `server.js` [server.js:1-14]. There is no second deployable unit, no process boundary to cross at runtime, no network contract between components, and no shared state that two components could contend for. The remaining sub-sections of 6.1 therefore do not describe a services topology; they record, against each required service-architecture area, what the single-component reality is and the evidence that establishes it. Section 5.1 reaches the same conclusion from the structural side, classifying the as-built style as a stateless single-process HTTP fixture.

**Why the area does not apply.** Four findings settle the question, and each is verifiable in the checkout rather than inferred.

| Applicability criterion | Finding in this repository | Evidence |
|---|---|---|
| Multiple independently deployable units | One process, started by `node server.js`; nothing else is packaged or launched | [server.js:12-14]; no Dockerfile, supervisor unit, chart or pipeline in the tree (§3.6.3, §3.6.5) |
| A network boundary between components | None. The only socket is the inbound loopback listener; the process opens no outbound connection | [server.js:1], [server.js:12]; zero `http`/`https` client calls, `net.` and `dns.` absent from every tracked file |
| A decomposition driver (independent scaling, isolation, team ownership) | None. The workload is a constant 14-byte response and the README forbids modifying the checkout | [server.js:6-10]; [README.md:2] |
| Component-to-component messaging, discovery or orchestration | None. No registry, broker, gateway, sidecar, service mesh or orchestrator configuration exists | text search of every tracked file for `cluster`, `worker_threads`, `child_process`, `process.env`, `k8s`, `docker`, `compose` returned zero matches |

**What does exist.** The system does contain exactly one runtime service component, and it is worth naming precisely because every service-architecture question below resolves to it.

| Component | Responsibility | Exposed interface | Evidence |
|---|---|---|---|
| HTTP service process (`server.js`) | Load `http`, define the fixed address, create the server, bind `127.0.0.1:3000` and emit one readiness line | Loopback TCP endpoint plus a constant HTTP response | [server.js:1-14]; interfaces I-1 to I-4 in §5.1.1 |

That component is self-sufficient by construction rather than by accident. Its dependency surface is one core module, its configuration surface is two compile-time constants, and its only interaction partner is the caller that dials it [server.js:1], [server.js:3-4]. A service architecture exists to manage the complexity of many such components talking to each other; with one component there is no such complexity to manage, and introducing the machinery — a registry, a load balancer, a circuit breaker, a retry budget — would add failure modes to a fixture whose stated purpose is deterministic output for backprop integration [README.md:2].

**What would make this section applicable.** The area becomes applicable only if the system acquires a second component with its own lifecycle: a second process the first calls over a network, a datastore that outlives the process, or a split between a front end and a back end. None of those exists today. Because address, port and body are literals, even running two instances on one host is impossible without a source edit — a second bind fails with `EADDRINUSE` and exit code `1` (§6.1.3.1). The absence is therefore architectural, not incidental, and §6.1.2 through §6.1.4 document it area by area.


### 6.1.2 Service Components

Six service-architecture areas are required of this section — boundaries and responsibilities, inter-service communication, discovery, load balancing, circuit breaking, and retry with fallback. Each resolves to the same single component, detailed in §5.2.1: the Node.js process defined by `server.js`. What follows records each area as built, in each case stating what exists and what the evidence shows is absent.

#### 6.1.2.1 Service Boundaries and Responsibilities

The system has exactly one service boundary, and it is a process boundary. Inside it sits one JavaScript execution thread running one inline request handler; outside it sits the caller and the host platform. There is no second boundary of the kind a services architecture manages.

| Boundary | What it encloses | What it excludes | Evidence |
|---|---|---|---|
| Process / system boundary | The bootstrap, the listener, the inline handler and the readiness log | Every other process on the host, including a second copy of itself | [server.js:1-14]; second launch fails `EADDRINUSE` (§6.1.3.1) |
| Network boundary | The IPv4 loopback listener on `127.0.0.1:3000` | All non-loopback traffic, which is refused at the TCP layer | [server.js:3], [server.js:12]; off-host `curl` exit `7` |
| Module boundary | None — the file has no `module.exports`, no class and no separate module | Any reusable or replaceable internal unit | [server.js:1-14]; `module.exports` absent from every tracked file |
| Data boundary | Two immutable address constants and the server handle | Persisted state, caches and sessions, of which there are none | [server.js:3-4], [server.js:6] |

Responsibilities are correspondingly narrow and entirely sequential: load the core `http` module, evaluate the address constants, create the server with its handler, bind the listener, and print one readiness line [server.js:1], [server.js:3-4], [server.js:6-14]. The handler's own responsibility is narrower still — set status `200`, set `Content-Type: text/plain`, write the 14-byte body — and it reads nothing from the request, so it cannot acquire a second responsibility by accident [server.js:7-9]. Because the whole service is one file with no internal seam, responsibility cannot be split between components: any change is a whole-file change (§5.1.2).

#### 6.1.2.2 Inter-Service Communication Patterns

There is no inter-service communication, because there is no second service to communicate with. The process issues no outbound call of any kind: `http.createServer` is the only member of the `http` module used, and no HTTP client, `net` socket, `dns` lookup or TLS context appears in any tracked file [server.js:1], [server.js:6].

| Communication pattern | Present | What exists instead | Evidence |
|---|---|---|---|
| Remote procedure or HTTP call to a peer service | No | Nothing; the process never initiates a connection | [server.js:1-14]; `fetch`, `https`, `net.`, `dns.` all absent |
| Publish/subscribe or message queue | No | Nothing; no broker client, no producer or consumer | zero packages declared [package.json:1-11], [package-lock.json:6-12] |
| Shared database or cache as an integration channel | No | Nothing; no driver and no connection string | [server.js:1]; no `fs`, no store client |
| Inbound request-response from the caller | Yes — the only pattern | HTTP/1.1 over plain TCP on loopback; request discarded, constant response returned | [server.js:6-10]; observed identical response for `GET`, `POST`, `HEAD`, `PATCH`, HTTP/1.0 |

Even the two internal functions never call each other: the listen callback writes the readiness line and the handler writes the response, and both are invoked by the runtime's event loop rather than by application code [server.js:12-14], [server.js:6-10]. Interaction is therefore mediated entirely by the platform — the HTTP parser dispatches to the handler, as shown in Figure 6.1-1. The practical consequence is that the system has no egress dependency that could fail, time out or need a fallback, which removes the usual triggers for a services topology while leaving the fixture wholly dependent on the runtime and host the operator supplies (§5.1.4).

#### 6.1.2.3 Service Discovery Mechanisms

Discovery is compile-time. The address is two literals, `hostname = '127.0.0.1'` and `port = 3000`, evaluated once when the module loads and passed straight to `listen` [server.js:3-4], [server.js:12]. No environment variable, command-line argument or configuration file is read, so a deployment cannot be told where to listen — verified by launching with `PORT=4000 HOST=0.0.0.0` and an explicit `--port 4000`, which still bound `127.0.0.1:3000` (§2.4.1).

| Discovery mechanism | Present | What the caller relies on instead | Evidence |
|---|---|---|---|
| Registry or service catalog | No | The hard-coded target in its own configuration | [server.js:3-4]; no registry client in the tree |
| DNS-based discovery | No | The literal loopback address | `dns.` absent; [server.js:3] |
| Environment or config injection | No | Nothing — the values are constants | no `process.env` or argument parsing anywhere (§3.6.5) |
| Readiness announcement | Yes — one line | `Server running at http://127.0.0.1:3000/` printed once the bind succeeds | [server.js:13]; observed exactly once per launch |

The readiness line is the only discovery artifact the system produces, and it is a log record rather than a mechanism: the string is interpolated from the same two constants passed to `listen`, so it cannot disagree with the bound address, but nothing consumes it programmatically [server.js:12-13]. A harness that needs the target must know it in advance — which is consistent with the fixture contract, where the caller is the system under test's own driver.

#### 6.1.2.4 Load Balancing Strategy

There is no load balancer, and no place in the topology where one could sit. Requests reach the listener directly; no reverse proxy, gateway, TLS terminator or ingress controller is defined anywhere in the tree, and no `X-Forwarded-*` header handling exists because no header is read at all [server.js:6-10], [server.js:12]. The absence is corroborated by §3.6.5, which records the ingress path as direct-to-process.

| Balancing capability | Present | Consequence for this system | Evidence |
|---|---|---|---|
| Request distribution across instances | No | One instance serves every request; a second bind on the same host fails `EADDRINUSE` | [server.js:3-4]; observed exit code `1` |
| Health-checked backend pool | No | No health endpoint exists; a probe request to any path returning `200` is the only signal | §5.4.1; [server.js:6-10] |
| Connection-level fairness or limits | No | Runtime defaults only; `headersTimeout` 60 s, `requestTimeout` 300 s, no connection cap | inherited runtime defaults (§4.3.2) |
| Session affinity requirement | Not applicable | The service is stateless and every response is byte-identical, so affinity cannot matter | [server.js:7-9]; one unique body across distinct paths |

Because the response is constant and the process retains nothing, replicas would be interchangeable in behaviour — but each replica must live on its own host and be dialled directly by its caller, since neither the port nor the bind address is configurable (§5.2.1). Distribution, if a consumer wants it, is therefore the consumer's responsibility: run N fixtures on N hosts and choose between them in the harness.

#### 6.1.2.5 Circuit Breaker Patterns

No circuit breaker exists, and the pattern has no application surface here. A circuit breaker protects a caller from a failing callee by opening after a failure threshold and failing fast or degrading; this process is never a caller, so it has no callee to protect against [server.js:1-14]. Its only interaction is inbound, and an inbound request that the parser rejects is answered `400 Bad Request` with `Connection: close`, after which the process keeps serving — observed directly, with a subsequent request returning `200`.

| Circuit-breaker element | Present | What happens instead | Evidence |
|---|---|---|---|
| Closed / open / half-open state machine | No | No request-dependent state of any kind is retained | [server.js:6-10]; no variable is written per request |
| Failure threshold or sliding window | No | Nothing counts failures; no counter is incremented anywhere | [server.js:1-14]; no metrics code (§5.4.1) |
| Call timeout or bulkhead | No | No per-request timer; no `setTimeout`, `setInterval` or `Promise` in any tracked file | text search of every tracked file returned zero matches |
| Fallback path on rejection | No | The parser answers `400` or `431` and closes the connection; the handler never runs | observed `400` + `Connection: close`; §4.3.2 for `431` |

The nearest analogue is fail-fast at startup: if the bind fails, the runtime raises an unhandled `error` event, prints the stack trace and exits `1` with no readiness line, rather than retrying on an alternate port [server.js:12]. That is a launch-time behaviour, not a runtime protection pattern, and §6.1.4.1 records it in its own terms.

#### 6.1.2.6 Retry and Fallback Mechanisms

The process implements neither. There is no retry loop, no backoff, no alternate address, no degraded response and no queue to park a failed request in — `server.js` contains no `try`, `catch`, `if`, `else` or ternary at all [server.js:1-14]. Retry, if any, is entirely the caller's concern: a harness that fails to reach the fixture relaunches it or reissues the request.

| Retry or fallback element | As built | Evidence |
|---|---|---|
| Retry on failed outbound call | Not applicable — no outbound call exists | [server.js:1-14] |
| Retry or alternate port on bind failure | None; the process exits `1` | [server.js:12]; observed `EADDRINUSE`, exit `1` |
| Application-level fallback body or degraded mode | None; there is one response and no branch that could select another | [server.js:7-9] |
| Retry on a rejected request | None; the runtime answers `400` and closes | observed; §4.3.2 |
| Launch-path fallback | Present, but from npm not from the code: with no `start` script declared, npm falls back to `node server.js` | [package.json:6-8]; observed `> node server.js` |

The only fallback in the entire system therefore belongs to tooling outside it, and the only recovery procedure is operational: free port `3000` if it is held, relaunch, and wait for the readiness line before probing (§5.4.6). Both are recorded here because a consumer of this specification should not expect the service to absorb a transient failure on its own.

```mermaid
flowchart TB
    subgraph HostZone["Host machine"]
        Caller["Local HTTP client or integration harness"]
        subgraph ServiceZone["Service component: one Node.js process, server.js"]
            Listener["Listener 127.0.0.1:3000<br/>server.js line 12"]
            Handler["Inline request handler<br/>status 200, text/plain, 14 bytes<br/>server.js lines 6-10"]
            Ready["Readiness line on stdout<br/>server.js line 13"]
        end
        subgraph PlatformZone["Host platform"]
            Parser["HTTP parser and socket acceptance"]
            Loop["Event loop, single thread"]
        end
    end
    subgraph AbsentZone["Service-architecture surfaces not present"]
        Registry["Service registry or discovery"]
        Balancer["Load balancer or ingress"]
        Breaker["Circuit breaker"]
        RetryPolicy["Retry or fallback policy"]
        Peer["Peer service to call outbound"]
    end
    Caller -->|"request on loopback"| Parser
    Parser -->|"valid frame"| Loop
    Loop -->|"dispatch"| Handler
    Handler -->|"200 text/plain 14 bytes"| Caller
    Listener -->|"listen callback"| Ready
    Listener -->|"accept"| Parser
    ServiceZone -.->|"no lookup performed"| Registry
    Caller -.->|"dials direct, no distribution"| Balancer
    Handler -.->|"no failing callee to guard"| Breaker
    Handler -.->|"no retry path"| RetryPolicy
    Handler -.->|"never initiates"| Peer
```

**Figure 6.1-1 — Service interaction diagram.** The single service component interacts only with its caller and its platform; the five collaboration surfaces a multi-service system would require are dashed as absent.


### 6.1.3 Scalability Design

Scalability for this system is a question about how many copies of a fixed-response process an operator can run, because the process itself has nothing to scale. It performs no request-derived work, holds no state between requests and blocks on no I/O, so adding CPU, memory or concurrency to one instance cannot change its behaviour or its cost per request [server.js:6-10].

#### 6.1.3.1 Horizontal and Vertical Scaling

| Dimension | Observed behaviour | Limit or blocker | Evidence |
|---|---|---|---|
| Horizontal within one host | Not possible — a second bind on `127.0.0.1:3000` fails | Unhandled `error` event, `EADDRINUSE` errno `-98`, exit code `1`, no retry on another port | [server.js:3-4], [server.js:12]; observed |
| Horizontal across hosts | Possible and behaviourally interchangeable — replicas share nothing | Each host needs its own checkout and runtime; the port is not configurable | [server.js:1-14]; §2.4.3 |
| Vertical (more CPU or memory) | No effect on capability; the handler is three synchronous statements | No CPU-bound work to accelerate and no memory pressure to relieve | [server.js:7-9]; RSS 57,968 KB observed at idle, 61,164 KB after 2,000 requests (§2.4.2) |
| Concurrency within the instance | Event-loop concurrency on one thread; requests never queue behind I/O | Single JavaScript thread; no `cluster` or `worker_threads` in any tracked file | [server.js:1-14]; both modules absent |
| Replica divergence risk | None — the response is constant and stateless | No shared store, no cache and no session to synchronise | [server.js:6-10]; one unique body across five distinct paths |

The scaling story is therefore replication by deployment, not by configuration: N fixtures on N hosts, each reachable only from its own machine because the listener is loopback-bound [server.js:3]. Making the port configurable would remove the per-host single-instance constraint, but it would be a source change, and the README instructs that the checkout not be touched [README.md:2]. Figure 6.1-2 shows the resulting topology and the scaling machinery that is absent from it.

#### 6.1.3.2 Auto-Scaling Triggers and Rules

No auto-scaling exists, and no signal exists that an auto-scaler could consume. The system publishes no metrics, exposes no health or readiness path distinct from the response itself, and defines no supervisor, orchestrator or replica-set resource in the repository [server.js:1-14]; §5.4.1 records the same absence for observability.

| Candidate trigger | Signal available | What would have to exist first | Evidence |
|---|---|---|---|
| CPU or memory utilisation per instance | No exporter, no agent | A metrics endpoint or sidecar | [server.js:1-14]; no metrics code (§5.4.1) |
| Request rate or latency | No counter, no histogram, no timer | Instrumentation in the handler and a time source | [server.js:7-9]; no `setTimeout`, `Promise` or `process.hrtime` |
| Queue depth | Not applicable — no queue exists | A work queue and a consumer | no broker client; [server.js:6-10] |
| Health-probe failure | A probe to any path returns `200`, so a probe cannot distinguish healthy from unhealthy | A health endpoint reporting state | §5.4.1; [server.js:6-10] |
| Scaling policy or replica count | None declared | Kubernetes, ECS, Nomad or equivalent manifest — none present | root inventory; §3.6.3 |

Because the only failure that a supervisor could observe is process exit, the effective scaling rule is an operational one: exactly one instance per host, started by the operator with `node server.js` or `npm start`, and relaunched by hand after termination (§5.4.6). Any elastic behaviour would come from infrastructure the repository does not contain.

#### 6.1.3.3 Resource Allocation Strategy

Nothing is allocated explicitly. The process declares no CPU or memory request, no connection cap, no worker count and no timeout override; every limit in force is a Node.js runtime default [server.js:1-14].

| Resource | Allocation as built | Consequence | Evidence |
|---|---|---|---|
| Execution threads | One JavaScript thread; runtime-managed libuv pool untouched | Memory bound by one isolate; no thread configuration surface | [server.js:6-10]; `worker_threads` absent |
| Memory | No limit declared; steady state 57,968 KB observed at idle and 61,164 KB after 2,000 requests | No growth with traffic, because nothing per request is retained | observed; §2.4.2; §4.3.1 |
| Port and address | Fixed `127.0.0.1:3000`, exclusive per host | Cannot coexist with any other service on port `3000` | [server.js:3-4]; `EADDRINUSE` observed |
| File descriptors | One per open connection plus the listener; keep-alive holds an idle socket for 5 s | Connection count is bounded by the host's descriptor limit, not by the application | observed `Keep-Alive: timeout=5`; inherited runtime defaults |
| Request timeouts | Runtime defaults: `headersTimeout` 60 s, `requestTimeout` 300 s, `keepAliveTimeout` 5 s | No application-level timeout policy exists to tune | inherited defaults, never set in [server.js:1-14] |
| Log volume and storage | One stdout line per process lifetime | Negligible disk or log-shipping footprint | [server.js:13]; 2,000 requests produced no extra output (§2.4.2) |

Resource planning for a fixture therefore reduces to the cost of a Node.js runtime process — tens of megabytes resident — plus one listening port per host. Neither number is tunable from within the repository.

#### 6.1.3.4 Performance Optimization Techniques

The techniques present are the properties that make the response path trivial; the techniques absent are the ones a data-serving application would need.

| Technique | Present | Effect or reason absent | Evidence |
|---|---|---|---|
| Constant response with no request processing | Yes | Latency is one socket write; no parsing beyond the runtime's frame handling, no serialisation, no allocation per request | [server.js:7-9]; §2.4.2 baseline 15,875 req/s, 0.063 ms mean latency |
| Single non-chunked write with `Content-Length: 14` | Yes | Response is framed in one write, no streaming overhead | [server.js:9]; `Content-Length: 14` observed, no `Transfer-Encoding` |
| Connection reuse | Yes, by runtime default | `Connection: keep-alive`, `Keep-Alive: timeout=5`; three requests reused one socket | observed `num_connects` 1 then `0`, `0`; §5.1.3 |
| Statelessness | Yes | No session lookup, cache lookup or write amplification | [server.js:3-4], [server.js:6] |
| Caching, compression, pooling, clustering | No | Nothing to cache or compress, no downstream to pool, and clustering is blocked by the fixed port | caching and compression absent from every tracked file; `cluster` absent; [server.js:3-4] |

Performance risk sits outside the application: the handler cannot degrade through data volume, contention or downstream latency because it has none of those inputs, so the only variables are the runtime's socket handling and the host's event loop (§5.4.5). A 200-request burst at 20-way parallelism completed in 0.157 s wall in this environment, a figure bounded by the client-side `curl` processes rather than by the server, which is why §2.4.2's instrumented baseline is the number to cite.

#### 6.1.3.5 Capacity Planning Guidelines

The guidelines below follow from the constraints above rather than from any published capacity target, because no SLA, throughput objective or availability objective is defined in the repository (§5.4.5).

| Planning question | Guidance derived from the system | Basis |
|---|---|---|
| Instances per host | Exactly one | Fixed port; second bind fails and exits `1` |
| Port availability | Reserve `3000` for the fixture before launch, and free it before relaunch | Port is a literal, not configurable [server.js:4] |
| Reaching a replica | Dial `127.0.0.1:3000` on the same host; off-host callers are refused | Loopback bind [server.js:3]; observed `curl` exit `7` |
| Concurrency ceiling | The single event loop; safe for the fixed-response workload, unsafe for any handler that later blocks synchronously | [server.js:6-10]; single thread, no workers |
| Memory footprint per instance | Budget roughly 60 MB resident and verify on the target host | 57,968 KB idle and 61,164 KB after 2,000 requests observed |
| Adding capacity | Add hosts, not resources to a host | Replication is the only available axis (§6.1.3.1) |
| Monitoring capacity in use | Cannot be done from inside the system; measure at the caller | No metrics or health surface (§5.4.1) |

```mermaid
flowchart TB
    subgraph CallerZone["Consumers"]
        HarnessA["Integration harness A"]
        HarnessB["Integration harness B"]
    end
    subgraph HostOne["Host 1"]
        CallerOne["Local client"]
        subgraph InstOne["Instance 1: one Node.js process"]
            BindOne["Listener 127.0.0.1:3000<br/>fixed literal address"]
            RespOne["Constant 200 text/plain 14 bytes"]
        end
        CallerOne --> BindOne
        BindOne --> RespOne
    end
    subgraph HostTwo["Host 2"]
        CallerTwo["Local client"]
        subgraph InstTwo["Instance 2: identical separate copy"]
            BindTwo["Listener 127.0.0.1:3000<br/>same fixed literal address"]
            RespTwo["Constant 200 text/plain 14 bytes"]
        end
        CallerTwo --> BindTwo
        BindTwo --> RespTwo
    end
    subgraph AbsentScale["Scaling machinery not present"]
        AutoScaler["Auto-scaler or replica controller"]
        MetricsSink["Metrics or health signal"]
        ProxyLayer["Load balancer or ingress"]
        SecondLocal["Second local instance on port 3000"]
    end
    HarnessA -->|"own host only"| CallerOne
    HarnessB -->|"own host only"| CallerTwo
    InstOne -.->|"no signal to trigger on"| AutoScaler
    InstOne -.->|"emits only a startup line"| MetricsSink
    HarnessA -.->|"dials directly"| ProxyLayer
    InstOne -.->|"bind fails EADDRINUSE"| SecondLocal
```

**Figure 6.1-2 — Scalability architecture.** Capacity grows by adding hosts that each run one unmodified copy; the vertical axis buys nothing, the per-host second instance is blocked by the fixed port, and no auto-scaler, metrics sink or proxy layer exists to mediate distribution.


### 6.1.4 Resilience Patterns

Resilience in this system is not implemented in the application; it is delegated to the runtime and the operating system, and it rests on one property: the process holds nothing that a restart would lose. Every pattern a service architecture normally supplies — replication, failover, bulkheads, timeouts, degradation — is absent, and the sections below record each absence with the observed behaviour that establishes it.

#### 6.1.4.1 Fault Tolerance Mechanisms

`server.js` contains no `try`, `catch`, no `server.on('error')` listener, no `clientError` listener and no signal handler, so every failure surfaces at the process edge [server.js:1-14]. The tolerances that remain are the runtime's: it rejects a malformed frame before the handler runs and keeps the process alive.

| Failure class | Detected by | Application handling | Observed outcome |
|---|---|---|---|
| Bind failure (`EADDRINUSE`) | Runtime, as an unhandled `error` event | None | Stack trace on stderr, exit code `1`, no readiness line |
| Malformed request frame | Runtime HTTP parser | None | `400 Bad Request` with `Connection: close`; handler never runs; process keeps serving (`200` on the next request) |
| Oversized headers above 16,384 bytes | Runtime HTTP parser | None | `431 Request Header Fields Too Large` (§4.3.2) |
| HTTP/1.1 request without `Host` | Runtime HTTP parser | None | `400` with an empty chunked body (§4.3.2) |
| Client abort mid-request | Runtime socket handling | None | Socket torn down silently; no log line; process unaffected |
| Termination signal | Operating system | None | Immediate exit by `SIGTERM`/`SIGINT`; no drain, no shutdown message |
| Exception inside the handler | Not reachable in practice | None — an uncaught exception would terminate the process | Three literal statements that read no input [server.js:7-9] |

Three tolerances are absent together and their absence is coherent: no timeout policy beyond runtime defaults (`headersTimeout` 60 s, `requestTimeout` 300 s), no bulkhead because there is a single thread and a single code path, and no error budget because no failure is counted anywhere (§5.4.1). The one fail-fast behaviour that does exist is at startup — a failed bind exits `1` instead of retrying an alternate port [server.js:12] — which is the correct choice for a fixture whose address is part of its published contract.

#### 6.1.4.2 Disaster Recovery Procedures

Disaster recovery reduces to relaunching a process, because there is no state to recover, no backup to restore and no replica to promote.

| DR concern | As built | Basis |
|---|---|---|
| Recovery point objective | Zero data loss by construction — nothing is persisted | No store, no file write, no session [server.js:1-14] |
| Recovery time objective | The time to relaunch: bind, then one log line | No build, install, migration or dependency resolution precedes the bind (§3.6.5) |
| Backup procedure | None beyond version control | Four tracked files at commit `5313c12` fully define the system |
| Restore procedure | Check out the repository, then `node server.js` (or `npm start`, via npm's fallback) | [package.json:6-8]; §3.6.5 |
| Automatic restart | None — no supervisor unit, restart policy or orchestrator | root inventory; observed termination with no recovery |
| Blast radius | Local only — the listener never leaves the host | [server.js:3]; off-host `curl` exit `7` |

The operator procedure is three steps and is unchanged by how the process failed: free port `3000` if it is held (for example with `lsof -ti tcp:3000 -sTCP:LISTEN`), relaunch the process, and wait for the readiness line before issuing a probe request [server.js:12-13]. Anything beyond that — supervised restart, multi-host standby, traffic shifting — requires infrastructure the repository does not contain (§3.6.3, §3.6.4).

#### 6.1.4.3 Data Redundancy Approach

There is no data to make redundant. The process writes no file and reads none at runtime, opens no connection to any store, and retains no request-derived value; its only state is two immutable constants and the server handle [server.js:1-14]. Consequently no replication scheme, no quorum, no write-ahead log and no backup job exists anywhere in the tree.

| Data class | Exists | Redundancy mechanism | Evidence |
|---|---|---|---|
| Application data written by the process | No | Not applicable | no `fs`, no store client, no outbound socket [server.js:1] |
| In-memory state across requests | No | Not applicable | nothing per request is retained [server.js:6-10] |
| Session or cache records | No | Not applicable | no `Set-Cookie` emitted, no cache client [server.js:7-9] |
| Definition of the system (source) | Yes | Version control: four tracked files, a single commit, multiple remote branches | `git ls-files`; branch list |

The only durable artifact that matters — the definition of the system — is protected by the same mechanism a developer already uses, and it is trivially reproducible: any host with a Node.js runtime can reconstruct the full service from the checkout.

#### 6.1.4.4 Failover Configurations

No failover configuration exists. There is no replica set, no leader or standby role, no shared state to arbitrate, no proxy or DNS entry that could be repointed, and no alternate port the process would fall back to. The single point of failure is explicit: one process on one host on one fixed port [server.js:3-4], [server.js:12].

| Failover element | Present | Consequence | Evidence |
|---|---|---|---|
| Standby or replica promotion | No | Recovery is a manual relaunch, not an automatic promotion | §5.4.6; observed termination with no successor |
| Alternate bind address or port | No — literals only | A busy port means the service does not start at all | [server.js:3-4]; `EADDRINUSE` exit `1` |
| Traffic redirection on failure | No — callers dial the process directly | A caller experiences connection refusal, not a transparent retry | observed off-loopback `curl` exit `7` |
| State handover requirement | None | Because replicas share nothing, a replacement copy needs no synchronisation | [server.js:1-14]; one unique body under concurrency |

Because the response is constant and stateless, an operator can run identical copies on separate hosts and swap which one a harness addresses, and the observed behaviour will not differ. That is not failover — nothing detects the failure or moves the traffic — but it does mean the recovery target state is always a fresh, behaviourally identical process.

#### 6.1.4.5 Service Degradation Policies

There is no degraded mode, and none is possible without a design change. The service has exactly two outcomes: the constant `200` response, or a connection that is refused because no process is listening. There is no partial response, no cached fallback body, no reduced endpoint, no rate-limited mode and no maintenance response [server.js:6-10].

| Degradation scenario | Available response | Reason nothing finer exists | Evidence |
|---|---|---|---|
| Process terminated | None until relaunch; callers get connection refused | No supervisor, no standby | §5.4.6; observed `SIGTERM` |
| Port already held | Startup aborts with exit `1` | No alternate port and no retry [server.js:12] | observed `EADDRINUSE` |
| Overload | Not reachable in practice — work per request is three synchronous statements | No queue, no shed-load path, no concurrency cap | [server.js:7-9]; event-loop concurrency only |
| Runtime parser rejects a request | `400` or `431` with connection close, decided entirely by the runtime | The application has no branch that could choose a different answer | observed `400`; §4.3.2 |
| Partial dependency failure | Not applicable — there is no dependency to fail | No outbound call exists | [server.js:1-14] |

For a consumer, the honest reading is that availability is binary and entirely dependent on the process being resident. A harness should therefore treat connection refusal as equivalent to a failed probe, relaunch the fixture, and assert only the response contract — status, content type and the 14-byte body — rather than any header set that the runtime could vary (assumption A-04, §2.4.6).

```mermaid
flowchart TD
    Start(["Operator launches node server.js"]) --> Bind{"Bind 127.0.0.1:3000 succeeds?"}
    Bind -->|"no"| BindFail["Unhandled error event<br/>EADDRINUSE errno -98"]
    BindFail --> ExitOne["Exit code 1, no readiness line<br/>recovery owner: operator"]
    Bind -->|"yes"| Ready["Readiness line emitted once"]
    Ready --> Accept{"Connection arrives on loopback?"}
    Accept -->|"non-loopback"| Refused["TCP connection refused<br/>no recovery path in system"]
    Accept -->|"loopback"| Parse{"Runtime parser accepts frame?"}
    Parse -->|"malformed or oversized header"| Reject["400 or 431 with Connection close<br/>process continues, no counter incremented"]
    Parse -->|"valid"| Serve["200 text/plain 14 bytes"]
    Reject --> Alive["Process still serving"]
    Serve --> Alive
    Alive --> Abort{"Client aborts mid-request?"}
    Abort -->|"yes"| Silent["Socket torn down, no log line<br/>process unaffected"]
    Abort -->|"no"| Alive
    Silent --> Alive
    Alive --> Signal{"Signal received?"}
    Signal -->|"SIGTERM or SIGINT"| Kill["Immediate exit, no drain<br/>recovery owner: operator relaunch"]
    Signal -->|"none"| Accept
    subgraph Missing["Resilience controls not present"]
        NoRetry["No retry or alternate port"]
        NoSupervisor["No supervisor or restart policy"]
        NoStandby["No standby or failover target"]
        NoDegrade["No degraded or fallback response"]
    end
    ExitOne -.->|"would need"| NoSupervisor
    Refused -.->|"would need"| NoStandby
    Kill -.->|"would need"| NoRetry
    Reject -.->|"would need"| NoDegrade
```

**Figure 6.1-3 — Resilience pattern implementation.** Every failure terminates at the process edge with an operator-owned recovery step; the four dashed links mark the resilience controls the repository does not contain.


### 6.1.5 Diagram Catalog and Coverage Map

The three required diagram classes — service interaction, scalability architecture and resilience pattern implementation — are drawn at component granularity in §6.1.2, §6.1.3 and §6.1.4 respectively. No fourth diagram is needed: a service mesh or discovery topology view would have nothing to draw, since no registry, proxy, sidecar or peer service exists in the repository. Canonical process flows and state transitions appear separately in §4.4 and §5.2.4.

| Figure | Diagram type | What it establishes | Owning sub-section |
|---|---|---|---|
| Figure 6.1-1 | Service interaction flowchart | One service component, mediated only by caller and platform; five collaboration surfaces dashed as absent | §6.1.2.2 |
| Figure 6.1-2 | Scalability architecture flowchart | Capacity grows by adding hosts running one unmodified copy; no auto-scaler, metrics sink or proxy layer | §6.1.3.1, §6.1.3.5 |
| Figure 6.1-3 | Resilience pattern flowchart | Every failure terminates at the process edge with an operator-owned recovery step | §6.1.4.1, §6.1.4.5 |

Each required area is answered in a single sub-section, so a reader can trace any question to its verdict without reading the whole section.

| Required area | Where answered | Verdict |
|---|---|---|
| Service boundaries and responsibilities | §6.1.2.1 | One process boundary; no module boundary; responsibilities fixed in `server.js` |
| Inter-service communication patterns | §6.1.2.2 | None; inbound request-response on loopback is the only pattern |
| Service discovery mechanisms | §6.1.2.3 | Compile-time literals plus one readiness line; no registry or DNS |
| Load balancing strategy | §6.1.2.4 | None; callers dial the process directly |
| Circuit breaker patterns | §6.1.2.5 | None; no outbound callee to protect |
| Retry and fallback mechanisms | §6.1.2.6 | None in code; only npm's `start` fallback |
| Horizontal and vertical scaling | §6.1.3.1 | One instance per host; vertical scaling has no effect |
| Auto-scaling triggers and rules | §6.1.3.2 | None; no signal exists to trigger on |
| Resource allocation strategy | §6.1.3.3 | No explicit allocation; runtime defaults only |
| Performance optimization techniques | §6.1.3.4 | Constant response, single write, keep-alive, statelessness |
| Capacity planning guidelines | §6.1.3.5 | One instance per host, reserve port `3000`, add hosts to add capacity |
| Fault tolerance mechanisms | §6.1.4.1 | Delegated to runtime; fail-fast at startup |
| Disaster recovery procedures | §6.1.4.2 | Relaunch the process; zero RPO, RTO equal to startup |
| Data redundancy approach | §6.1.4.3 | No runtime data; source is durable in version control only |
| Failover configurations | §6.1.4.4 | None; single point of failure on a fixed port |
| Service degradation policies | §6.1.4.5 | Binary outcome; no partial or degraded mode |


### 6.1.6 References

- `server.js` — the entire runtime: `http` import, `127.0.0.1:3000` literals, inline handler returning `200`/`text/plain`/14 bytes, listen callback readiness line; basis for every service-component, scaling and resilience finding (lines 1-14).
- `package.json` — npm manifest confirming zero dependencies, no `engines` constraint and no `start` script, which explains npm's `node server.js` launch fallback (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3` with a single root package entry and no resolved packages, confirming there is no service-side dependency surface (lines 1-13).
- `README.md` — the fixture notice that establishes the project's role and the constraint against modifying the checkout (lines 1-2).
- Repository root `` — the complete inventory of four tracked files and no sub-folders, establishing the absence of Dockerfiles, orchestrator manifests, pipeline definitions, supervisors and infrastructure-as-code.
- Cross-referenced specification sections: §2.4.2 (performance baseline of 15,875 requests/s, 0.063 ms mean latency, RSS 61,164 KB), §2.4.6 (assumptions A-03, A-04, A-06), §3.6.3 and §3.6.5 (no containerization, no CI/CD, manual runtime model), §4.3.2 (parser rejections `400`/`431`), §5.1.1 (interface identifiers I-1 to I-5), §5.2.1 and §5.2.2 (component detail and runtime defaults), §5.4.1, §5.4.5 and §5.4.6 (observability, performance objectives, disaster recovery).
- No external web sources were required; every statement in this section rests on the repository files above and on runtime probes executed against the checkout.


## 6.2 Database Design

### 6.2.1 Applicability Determination

**Database Design is not applicable to this system.**

The repository contains no database, no persistent store, no cache tier and no schema artifact of any kind. The complete checkout is four files — `README.md`, `package.json`, `package-lock.json` and `server.js` — and the entire runtime is fourteen lines of CommonJS that answer every request with a fixed literal and retain nothing from it [server.js:1-14]. Every area this section is required to cover (entity relationships, indexing, partitioning, replication, backup, migration, retention, caching, pooling, read/write splitting, batch processing) presumes a durable store that outlives a request. No such store exists, so the remainder of this section records, against each required area, what the code actually does and the evidence that establishes the absence. Section 3.5 reaches the same conclusion from the technology-selection side, and §5.1.3 from the data-flow side.

**Why the area does not apply.** Four criteria settle the question, and each is checkable in the checkout rather than inferred.

| Applicability criterion | Finding in this repository | Evidence |
|---|---|---|
| A datastore client, driver or ORM loaded at runtime | None. The sole import is the core `http` module; no other `require` exists | [server.js:1]; zero packages resolved [package-lock.json:6-12] |
| A schema, DDL, migration, seed or fixture artifact | None. No `CREATE TABLE`, `ALTER TABLE`, `CREATE INDEX`, model definition or seed file appears anywhere | keyword sweep of every non-`.git` file returned no matches; no non-`.js`/`.json`/`.md` file exists |
| A connection string, host, port, credential or pool setting | None. The only address in the system is the loopback listener `127.0.0.1:3000` | [server.js:3-4], [server.js:12] |
| An I/O path where a request reads or writes durable storage | None. The handler never dereferences `req` and never touches a store or the filesystem | [server.js:6-10]; `fs` never imported [server.js:1] |

**What exists instead of a data tier.** The system's complete state is three items, and none of them is durable in any storage sense.

| State item | Kind | Lifetime | Evidence |
|---|---|---|---|
| `hostname` = `'127.0.0.1'` | Module-level `const`, compile-time literal | Process lifetime; re-derived from source on each start | [server.js:3] |
| `port` = `3000` | Module-level `const`, compile-time literal | Process lifetime | [server.js:4] |
| `server` | The `http.Server` handle and its bound socket | Process lifetime | [server.js:6], [server.js:12] |

The response payload is not state at all: it is the string literal `'Hello, World!\n'` passed to `res.end`, so there is no value a store could supply and no value worth persisting [server.js:9]. The only durable artifact in the project is the source checkout itself, held in version control (four tracked files at commit `5313c12`), which the running process never reads.

**Verification.** Five probes were run against the checkout and a live instance; each rules out a class of persistence.

| Probe | Observed result | What it rules out |
|---|---|---|
| Keyword sweep for `sql`, `postgres`, `mysql`, `mongo`, `redis`, `database`, `schema`, `migrat`, `cache`, `pool`, `fs.` across every file | No matches in any file | A driver import, connection string, query or file write hiding in code or data |
| `npm ls --all` | `hello_world@1.0.0 ... └── (empty)` | A transitive ORM, driver or cache client installed but unimported |
| `ls -l /proc/<pid>/fd` with three requests served | Only `/dev/null`, the shell-redirected log on fd 1/2, anonymous `eventfd`/`eventpoll`/`io_uring` handles, pipes, and one socket | Any open data file, write-ahead log, journal, spill file or second socket to a store |
| `/proc/<pid>/net/tcp` | One listening entry, `0100007F:0BB8` (`127.0.0.1:3000`), state `0A` | An outbound connection to a database or cache, local or remote |
| `git status --porcelain` after the requests | Empty output | Any file created or modified in the working tree by request handling |

**Consequences for the rest of this section.** §6.2.2 through §6.2.5 therefore do not describe a schema, a storage engine or a tuning plan. They record, area by area, the single-component, zero-persistence reality and the evidence behind it, and §6.2.6 catalogs the three required diagrams, each of which shows the absence explicitly rather than a store that does not exist.

**What would make this section applicable.** The area becomes applicable the moment the process acquires state that must survive it: a request counter, an access log written to a file, a session record, a cached upstream response, or a connection to any datastore. None of those exists, and each would require a source change to `server.js`, which the repository notice explicitly forbids ("Do not touch!") [README.md:2]. The absence is therefore an architectural property of the fixture, not a gap awaiting implementation, and the operational consequence is that the system has no backup to schedule, no schema to migrate and no dataset whose growth could ever need capacity planning (§3.5.2, §6.1.3.5).


### 6.2.2 Schema Design

A schema design normally fixes the entities, their attributes and keys, the relationships between them, the indexes that make lookups cheap, the partitions that bound each relation's size, the replicas that hold second copies and the backups that outlive the cluster. The as-built inventory of all six is empty. Each sub-section below records one area, the shape the absence takes, and the evidence that establishes it.

#### 6.2.2.1 Entity Relationships

The system has zero persistent entities and therefore zero relationships. An entity requires an identity that survives the request that created it; here no request creates anything, because the handler never reads `req` and the response is assembled from a literal [server.js:6-10]. The four files in the checkout are source artifacts, not data stores; none is opened by the running process.

| Candidate entity class | Exists | Basis for the verdict |
|---|---|---|
| User, account or identity | No | No authentication, session, cookie or credential reference in any file [server.js:1-14] |
| Session or token record | No | No `Set-Cookie` emitted; the handler sets one header only [server.js:8] |
| Request or access record | No | `req` is never dereferenced, so nothing about a request can be captured [server.js:6-10] |
| Configuration or feature record | No | Address and payload are compile-time literals, not configuration rows [server.js:3-4], [server.js:9] |
| Audit, event or metric record | No | No counter, timer or log sink; one stdout line at startup [server.js:13] |
| Catalog, inventory or business object | No | The system models no domain; it has one constant response |

**Figure 6.2-1** is an entity-relationship projection of the only entity class a request-serving service would need, and it is drawn to make the absence explicit: no entity in it is implemented, no attribute exists, and the as-built relationship count is zero.

```mermaid
erDiagram
    REQUEST_RECORD {
        int request_id "would be PK - not implemented"
        string path "would be column - never read"
        datetime received_at "would be column - no clock used"
    }
```

**Figure 6.2-1 — Entity-relationship diagram of the absent entity set.** The single entity is a projection, not an implementation: `server.js` declares no model, no key and no relation, and `req` is discarded unread [server.js:6-10]. The as-built cardinality of the schema is therefore zero entities and zero relationships, and the only identifier-like values in the process are the loopback address constants [server.js:3-4].

#### 6.2.2.2 Data Models and Structures

The only declarative structure in the repository is the npm manifest, and it is read by the npm CLI rather than by the process [package.json:1-11]. It describes the package, not the workload, so it is not a data model in the database sense; it is recorded here because a reader looking for *any* structured definition of data in this checkout will find this one and nothing else.

| Structure | Where it lives | Who reads it | Data-model role |
|---|---|---|---|
| Package identity and metadata (`name`, `version`, `author`, `license`, `main`) | `package.json` | npm CLI only | Tooling manifest; describes the package, never the served data |
| Script table (`test`) | `package.json` | npm CLI only | The unmodified npm-init placeholder that exits `1` [package.json:7] |
| Lockfile root entry (`lockfileVersion: 3`, one package key) | `package-lock.json` | npm CLI only | Dependency resolution state; zero packages resolved [package-lock.json:6-12] |
| Response payload | `server.js` literal | The HTTP response path | 14 bytes, `text/plain`; the entire "record" the system produces [server.js:9] |
| Address constants | `server.js` module scope | The `listen` call and the readiness log | Two immutable scalars, `'127.0.0.1'` and `3000` [server.js:3-4] |

The data model is therefore *implicit in code* rather than declared anywhere: one immutable output value, two immutable address scalars, and no collection, map, array or record type. There is no serialization boundary to design either — the process neither parses a request body nor emits JSON, so no schema-validation surface exists at any edge [server.js:6-10].

#### 6.2.2.3 Indexing Strategy and Constraint Inventory

No index and no constraint exists, because neither has a key space or a relation to attach to. The complete inventory is stated below so that the absence is auditable rather than implied.

| Object class | Count | Evidence |
|---|---|---|
| Indexes (primary, secondary, unique, composite, partial, full-text) | 0 | No DDL or model definition anywhere; keyword sweep for `create index`, `create table` returned no matches |
| Constraints (primary key, foreign key, unique, check, not-null, default, exclusion) | 0 | Same sweep for `primary key`, `foreign key`, `not null`, `unique` returned no matches |
| Sequences, triggers, stored procedures or views | 0 | No SQL text of any kind in the repository |
| Referential relationships to enforce | 0 | No second relation exists for a foreign key to reference (§6.2.2.1) |

What replaces an index is the runtime's own dispatch. A request path is not looked up in a table — it is framed by Node's HTTP parser, dispatched to the single inline handler, and answered with a constant, so the handler's cost is independent of the path, method or header set [server.js:6-10]. Measured on the inspected host, that path ran at 15,875 requests per second with 0.063 ms mean latency and produced the same 14-byte body for every one of five distinct paths (§2.4.2; §5.1.3). There is no key to index and no row to locate, so no scan-versus-seek trade-off exists to tune. The only structural constraint the system enforces is at the socket layer: the listener binds `127.0.0.1:3000` exclusively, and a second bind fails with `EADDRINUSE` and exit code `1` [server.js:3-4], [server.js:12] — a uniqueness constraint on a port, not on a relation.

#### 6.2.2.4 Partitioning Approach

Nothing is partitioned, and no partition key exists to choose. Partitioning bounds a relation's size by a key — range, hash, list or time — so that each partition stays individually manageable; with no relation that grows and no insert path, there is nothing for a partition boundary to divide [server.js:6-10].

| Partitioning dimension | As built | Evidence |
|---|---|---|
| Horizontal (shard by key) | None; no key space and no shard map | [server.js:1-14]; no store client |
| Vertical (split columns or tables) | None; no relation to split | same |
| Time-based or range-based | None; the process holds no timestamp or history | no `Date` use in application code [server.js:1-14] |
| Deployment-level separation | One process per host, each bound to the same literal `127.0.0.1:3000` | [server.js:3-4]; second bind fails `EADDRINUSE` (§6.1.3.1) |

The nearest analogue to partitioning is operational rather than structural: because the address is a compile-time literal, instances cannot share a host, so any spread of load across instances is a spread across machines, each holding an identical stateless copy (§6.1.3.1). That is replica placement, not partitioning, and it requires no coordination because the copies share no data.

#### 6.2.2.5 Replication Configuration

No replication is configured. Replication copies data from a primary to one or more replicas, and this system has no data to copy: the response is a literal, the process retains nothing per request, and no writes ever occur [server.js:6-10]. Consequently there is no replication topology, no log shipping, no synchronous or asynchronous mode to choose, no quorum, no read replica and no promotion path.

| Replication element | Present | Consequence |
|---|---|---|
| Primary / replica roles | None | No node holds authority over any dataset |
| Change stream, WAL shipping or binlog | None | No write ever happens, so there is no change to stream |
| Quorum or consensus configuration | None | Nothing to agree on; replicas share no state |
| Replication lag, RPO or failover target | Not applicable | Every copy is byte-identical at start and stays so without synchronisation |

**Figure 6.2-2** shows what replication looks like in practice for this system: independent copies on separate hosts, each created from the same source checkout, with no data channel between them because there is nothing to send.

```mermaid
flowchart TB
    subgraph Source["Durable definition"]
        Repo["Source checkout: README.md, package.json,<br/>package-lock.json, server.js"]
    end
    subgraph HostA["Host A"]
        subgraph ProcA["Copy A: one Node.js process"]
            LisA["Listener 127.0.0.1:3000"]
            BodyA["Constant 200 / text/plain / 14 bytes"]
        end
        ClientA["Local client"]
    end
    subgraph HostB["Host B"]
        subgraph ProcB["Copy B: identical process"]
            LisB["Listener 127.0.0.1:3000"]
            BodyB["Constant 200 / text/plain / 14 bytes"]
        end
        ClientB["Local client"]
    end
    subgraph AbsentReplication["Replication machinery not present"]
        Primary["Primary node role"]
        ChangeStream["WAL, binlog or change stream"]
        ReplicaRole["Read replica or standby"]
        Quorum["Quorum, lag or promotion policy"]
    end
    Repo -->|"deployed by checkout, no data copy"| ProcA
    Repo -->|"deployed by checkout, no data copy"| ProcB
    ClientA --> LisA
    LisA --> BodyA
    ClientB --> LisB
    LisB --> BodyB
    ProcA -.->|"holds no dataset to replicate from"| Primary
    ProcA -.->|"emits no change events"| ChangeStream
    ProcB -.->|"never applies a change"| ReplicaRole
    ProcA -.->|"no agreement required"| Quorum
```

**Figure 6.2-2 — Replication architecture.** Copies are created by deploying the same checkout to separate hosts and are behaviourally interchangeable because they share nothing; the four dashed links mark the replication machinery the repository does not contain. The absence of a data channel is what makes replica divergence impossible here (§6.1.4.3).

#### 6.2.2.6 Backup Architecture

No backup exists, and none is needed: there is no dataset whose loss a backup could mitigate. The recovery point objective is zero by construction, because no state is ever written, and the recovery action is to check out the repository and start the process again.

| Backup concern | As built | Basis |
|---|---|---|
| What would be backed up | Nothing at runtime. Only the source checkout is durable | Four tracked files at commit `5313c12`; no `fs` write in [server.js:1-14] |
| Backup mechanism and schedule | None. Version control holds the only durable artifact | `git ls-files` |
| Restore procedure | Check out the repository, then run `node server.js` (or `npm start`, which npm resolves to the same command) | [package.json:6-8]; no build or install step precedes the bind |
| Verification of a restore | Re-issue a probe and assert status `200`, `Content-Type: text/plain` and the 14-byte body | [server.js:7-9]; observed byte-identical responses |
| Retention of backup media | Not applicable; no media is produced | §6.2.4.1 |
| Consistency guarantees needed | None. There is no write in flight at any moment, so no point-in-time consistency problem exists | [server.js:6-10] |

The absence is coherent rather than accidental: a backup protects state that outlives a process, and this process is designed so that no state does. The operational analogue of a restore — relaunch and wait for the readiness line `Server running at http://127.0.0.1:3000/` — is recorded in §6.1.4.2 and takes effect in seconds because nothing has to be rehydrated [server.js:12-13].


### 6.2.3 Data Management

Data management covers how a store's contents are changed over time, how those changes are versioned and archived, how values are read and written, and how often a read is served from cache instead of the store. With no store, each of the five areas resolves to a property of the fixture: nothing to migrate, no schema version to declare, nothing to archive, a fixed in-memory answer in place of a retrieval path, and no cache because there is no value that could change.

#### 6.2.3.1 Migration Procedures

There is no migration procedure, no migration tooling and no migration directory. A migration exists to move a live dataset from one schema version to the next; this repository defines no schema, so a migration would have no subject [server.js:1-14]. The tree contains no `migrations/` folder, no seed or fixture script, and no SQL, and the manifest declares no migration dependency — `npm ls --all` reports an empty tree, and the lockfile's `packages` map holds only the root entry [package-lock.json:6-12].

| Migration concern | As built | Basis |
|---|---|---|
| Schema change procedure | None; there is no schema to change | keyword sweep for `create table`, `alter table` returned no matches |
| Framework, runner or version table | None; no dependency exists to run one | zero packages declared [package.json:1-11] |
| Forward and rollback strategy | Not applicable; a rollback would restore source, not data | the only durable artifact is the checkout |
| Deployment cutover ordering | Not applicable; no data must be compatible across a deploy | [server.js:1-14] holds no compatibility surface |

The nearest equivalent to a migration is a code deployment: replace the checkout and restart the process, which re-evaluates the two address constants and rebinds the listener [server.js:3-4], [server.js:12]. Because nothing is persisted, that operation carries no data-compatibility risk — but it is also blocked in principle by the repository notice that the checkout must not be modified [README.md:2].

#### 6.2.3.2 Versioning Strategy

Two version identifiers exist, and both describe the package rather than any data.

| Identifier | Value | What it versions | Evidence |
|---|---|---|---|
| `version` | `1.0.0` | The npm package identity only; nothing reads it at runtime | [package.json:3] |
| `lockfileVersion` | `3` | The npm lockfile format; resolves zero packages | [package-lock.json:4] |
| Schema version | **None** | No schema, no version table, no migration ledger | [server.js:1-14]; no DDL anywhere |
| Runtime compatibility | **None declared** — no `engines` field | The Node.js major version is unconstrained by the manifest | [package.json:1-11]; v22.23.5 used in observation |

The missing compatibility declaration is the one versioning gap with a real consequence: a caller cannot assert behaviour from the manifest, because wire-level details such as the default header set and body framing come from whichever Node.js release the operator installed (§5.1.2, assumption A-04 in §2.4.6). The mitigation is to assert the response contract — status `200`, `Content-Type: text/plain`, 14-byte body — rather than an exact header set [server.js:7-9].

#### 6.2.3.3 Archival Policies

Nothing is archived, because nothing accumulates. Archival moves aged records out of an active store into cheaper storage under a retention rule; this system produces no record that could age. The only output the process ever emits is one stdout line per process lifetime, `Server running at http://127.0.0.1:3000/`, and the application neither captures nor rotates it [server.js:13].

| Artifact | Produced per | Where it goes | Retention owner |
|---|---|---|---|
| Readiness line | One per process start | Process stdout, captured only if the launching shell redirects it | The shell, terminal or supervisor that launched the process |
| Request-derived records | Never | — | Not applicable; `req` is unread [server.js:6-10] |
| Metrics, traces or counters | Never | — | Not applicable; no instrumentation exists (§5.4.1) |
| Files written by the process | Never | — | Not applicable; `fs` is never imported [server.js:1] |

Because 2,000 requests produced no additional stdout output in the observed run (§2.4.2), the volume of this system's only log artifact is bounded by how often it is restarted, which removes any need for log rotation, cold storage or purge jobs.

#### 6.2.3.4 Data Storage and Retrieval Mechanisms

Retrieval is a constant, not a lookup. When a request arrives, Node's HTTP parser frames it, the runtime dispatches to the single inline handler, and the handler performs three synchronous statements that read nothing from the request: set the status to `200`, set `Content-Type` to `text/plain`, and end the response with the 14-byte literal `'Hello, World!\n'` [server.js:6-10]. No key is computed, no store is consulted, no serialization occurs and no value is deserialized.

| Retrieval step | What happens | Cost driver |
|---|---|---|
| 1. Frame the request | Runtime HTTP parser reads the socket bytes into a request object | Runtime and socket, not the application |
| 2. Dispatch | Runtime invokes the one registered handler regardless of path, method or headers | Constant; no routing table |
| 3. Read inputs | **Nothing** — `req` is never dereferenced | Zero; no I/O, no allocation from request data |
| 4. Produce output | Three literals plus runtime framing headers (`Date`, `Connection`, `Keep-Alive`, `Content-Length`) | One socket write of 14 bytes [server.js:7-9] |
| 5. Dispose | Request object released when the response completes; nothing retained | Zero retention |

**Figure 6.2-3** traces the complete data path and marks, on the store side, the four access modes that never occur.

```mermaid
flowchart LR
    subgraph Caller["Local caller"]
        Client["HTTP client or integration harness"]
    end
    subgraph Process["Node.js process — system boundary"]
        Parser["HTTP parser frames request"]
        Discard["Request data discarded unread<br/>server.js lines 6-10"]
        Literals["Status 200, Content-Type text/plain,<br/>14-byte body literal<br/>server.js lines 7-9"]
        Framing["Runtime framing headers<br/>Date, Connection, Keep-Alive, Content-Length"]
        Buffer["No application buffer, no row, no record<br/>retained after the response"]
    end
    subgraph Stores["Storage access modes"]
        NoRead["No read: no query, no key lookup"]
        NoWrite["No write: no insert, update or delete"]
        NoFile["No file I/O: fs never imported"]
        NoCache["No cache read or populate"]
    end
    Client -->|"request on loopback"| Parser
    Parser --> Discard
    Discard -.->|"no data lineage to the response"| Literals
    Literals --> Framing
    Framing -->|"200 text/plain, 14 bytes"| Client
    Framing --> Buffer
    Process -.->|"never"| NoRead
    Process -.->|"never"| NoWrite
    Process -.->|"never"| NoFile
    Process -.->|"never"| NoCache
```

**Figure 6.2-3 — Data flow diagram with storage access.** The response path is causally independent of the request path, and all four storage access modes are absent; the only socket opened by the process is the inbound loopback listener.

The probe evidence matches the diagram: after three requests to distinct paths, the process held one socket — the listener, `0100007F:0BB8` in state `0A` — and no regular data file was open beyond the shell-redirected log, while `git status` reported an unchanged tree.

#### 6.2.3.5 Caching Policies

No cache exists at any tier. There is no in-process memo, no Redis or Memcached client, no CDN and no filesystem cache; the response body is a source-level literal, so a cache could only add a lookup in front of a constant [server.js:9]. Cache policy is therefore recorded as an absence in both directions — nothing is cached by the application, and nothing is declared to downstream caches.

| Caching tier | Present | Evidence |
|---|---|---|
| Application cache (in-process map or memo) | No | No collection or map is declared in [server.js:1-14] |
| Distributed cache (Redis, Memcached) | No | No client imported; zero packages resolved [package-lock.json:6-12] |
| HTTP cache directives (`Cache-Control`, `ETag`, `Last-Modified`, `Expires`) | No | The handler sets exactly one header, `Content-Type` [server.js:8]; observed response carried none of the four |
| Invalidation strategy | Not applicable | The served value cannot change without a source edit and a restart [server.js:9] |

The only reuse mechanism in play is transport-level: HTTP/1.1 keep-alive, provided by the runtime rather than the application, which lets a client send several requests over one socket — observed as `Connection: keep-alive` and `Keep-Alive: timeout=5`, with three requests reusing a single connection. That reduces connection setup cost; it caches no data. Because no cache headers are emitted, a client-side or intermediary cache falls back to its own defaults, which is consistent with a fixture whose responses are meant to be asserted afresh on every probe.


### 6.2.4 Compliance Considerations

Compliance obligations attach to stored data — how long it is kept, who may read it, how access to it is proven, what record of that access survives. This system stores no data, so each of the five required areas resolves to a single fact about the *absence* of a data lifecycle, plus one control that does exist: the loopback bind. The areas are recorded individually below so that a reviewer can close each one without inference.

#### 6.2.4.1 Data Retention Rules

No retention rule exists and none is needed, because the system retains nothing. Retention schedules, purge jobs and legal-hold procedures all operate on a store; the process writes no file, opens no connection, and holds only three immutable items in memory for the lifetime of the process [server.js:3-4], [server.js:6].

| Data class | Retained | Where it would live | Basis for the verdict |
|---|---|---|---|
| Request content (path, method, headers, body) | Never | — | `req` is never dereferenced; nothing is logged or echoed [server.js:6-10] |
| Client identity (address, cookie, credential) | Never | — | No cookie is set, no header is read, no auth logic exists [server.js:7-9] |
| Application state | Process lifetime only | Process memory | Two constants and the server handle [server.js:3-4], [server.js:6] |
| Operational log | One line per process start | Whatever sink the launching shell provides | Readiness line on stdout [server.js:13] |
| Durable artifacts | Indefinitely, in version control | Repository checkout | Four tracked files at commit `5313c12` |

There is likewise no deletion path to design: no erase, anonymise or tombstone operation exists, because no record is ever created [server.js:1-14]. The one retention decision in the system belongs to the operator, not the code — the readiness line persists exactly as long as the shell or supervisor keeps the redirected stdout.

#### 6.2.4.2 Backup and Fault Tolerance Policies

Neither a backup policy nor a fault-tolerance policy exists, and both are unnecessary for the same reason: there is no state whose loss or corruption a policy would guard against. The recovery point objective is zero by construction and the recovery time objective is the time to relaunch a process, which involves no build, install, dependency resolution or restore step (§6.1.4.2, §6.2.2.6).

| Policy | As built | Consequence |
|---|---|---|
| Backup schedule, media and verification | None; version control is the only durable copy of the definition | A lost host is recovered by re-deploying the checkout |
| Integrity verification or restore drill | None; the observable contract is re-asserted by a probe after restart | Verification is a `curl` that checks status, content type and the 14-byte body |
| Automatic restart or supervisor | None; the process exits `1` on a failed bind and is relaunched by the operator | Availability is binary and operator-owned (§6.1.4.1) |
| Fault-tolerance mechanism (replica, quorum, retry) | None in code | A restart or a second host is the whole recovery strategy |

The policy void is deliberate: the fixture's stated purpose is deterministic output for integration testing, and durable state would undermine the determinism that purpose depends on [README.md:1-2].

#### 6.2.4.3 Privacy Controls

There is no personal data in the system to control, so no privacy control exists. No field records an identity, an address, a device, a location or a preference; the handler reads nothing from the request and writes a constant [server.js:6-10]. The absence is structural rather than a matter of policy configuration: with no input pathway, no data-protection mechanism — consent gate, redaction, pseudonymisation, encryption at rest, data-subject access or erasure path — has an object to operate on.

| Privacy control | Present | Evidence |
|---|---|---|
| Data minimisation | Satisfied trivially — no data is collected at all | `req` unread; no body parsed [server.js:6-10] |
| Encryption at rest | Not applicable — nothing is written to rest | no `fs` import, no store connection [server.js:1] |
| Encryption in transit | None — plain TCP on loopback, no TLS context | [server.js:1], [server.js:12]; no `https` or `tls` reference in any file |
| Access logging of personal data | None — there is no access log | one startup line only [server.js:13] |
| Erasure, portability or consent mechanism | Not applicable — no subject record exists | [server.js:1-14] |

The one residual privacy surface is the readiness line, and it exposes only the literals already published in the source, `127.0.0.1:3000` [server.js:13].

#### 6.2.4.4 Audit Mechanisms

No audit trail exists. An audit mechanism records who did what to which data and when; this system performs no data operation that could be audited, and it holds no clock, counter or log sink in its request path [server.js:6-10]. The process's entire output over its lifetime is one startup line [server.js:13].

| Audit element | Present | What exists instead |
|---|---|---|
| Access log per request | No | Nothing is written per request; 2,000 requests produced no additional output (§2.4.2) |
| Change log or history table | No | No write path and no store to record one in |
| Tamper-evident or append-only record | No | No log pipeline, storage or signing |
| Authentication or authorisation audit trail | No | No identity is established, so none can be audited (§6.2.4.5) |
| Evidence of data handling for a compliance review | Partial — the code itself | Four tracked files, reviewable in full; `server.js` is 14 lines [server.js:1-14] |

For a fixture this is a defensible posture: the audit question a reviewer actually asks — *what could this process do with data?* — is answerable by reading fourteen lines, which is why §6.2.1's evidence is presented as file content rather than as policy documentation.

#### 6.2.4.5 Access Controls

Exactly one access control exists, and it is a network one: the listener binds the IPv4 loopback address `127.0.0.1`, so only processes on the same host can reach it, and all off-host traffic is refused at the TCP layer before the application sees anything [server.js:3], [server.js:12]. An off-host attempt during observation was refused (`curl` exit `7`), which confirms that the bind, not application code, is what enforces reachability.

| Control | Present | Effect or evidence |
|---|---|---|
| Network reachability restriction | Yes — loopback bind | Off-host connection refused at the TCP layer [server.js:3]; `curl` exit `7` |
| Authentication (credential, token, mTLS) | No | No header, cookie or body is read, so no credential could be accepted [server.js:6-10] |
| Authorisation or role model | No | There is one response for every caller; no principal and no permission exists |
| Transport encryption | No | Plain HTTP/1.1 over loopback; no `https` or `tls` module in any file |
| Datastore credentials or secrets | No | No connection string, user, password or `.env` anywhere in the tree |

Because there is no data behind the endpoint, an unauthenticated caller can obtain nothing but the constant greeting the fixture publishes by design. The practical control boundary is therefore the host itself: file-system permissions on the checkout and OS-level process isolation protect the system, and the repository's own notice — that the checkout must not be modified — is the change-control rule for its content [README.md:2].


### 6.2.5 Performance Optimization

Performance optimization normally reshapes the store-facing path: it rewrites queries, adds caches, pools connections, routes reads to replicas and batches writes. None of those levers exists here, because the path they act on does not exist. What the system does have is a request path so short that it is already at the floor of what a Node.js HTTP server can do — three synchronous statements and one socket write — so this sub-section records each required optimization area as structurally inapplicable, then states the properties that actually determine throughput.

#### 6.2.5.1 Query Optimization Patterns

No query is executed, so no query exists to optimize. There is no SQL or document query, no plan, no execution strategy, no join and no cursor anywhere in the tree; the handler resolves its payload from a source literal rather than from any store [server.js:6-10]. The patterns a data-serving system relies on — predicate pushdown, index-covered reads, projection pruning, plan caching, N+1 elimination — have no subject here.

| Optimization pattern | Applicable | What serves the same purpose instead |
|---|---|---|
| Index-driven lookup or plan tuning | No | The answer is a compile-time literal; no lookup occurs [server.js:9] |
| Projection or payload trimming | No | The payload is a 14-byte constant, already minimal [server.js:9] |
| Query result caching or prepared statements | No | Nothing to prepare and nothing to reuse |
| N+1 elimination, batching of reads | No | One response per request; no related records exist |
| Response framing efficiency | Yes — the one lever present | `res.end` writes the body in a single non-chunked write; the runtime frames it with `Content-Length: 14`, so no `Transfer-Encoding` or streaming overhead applies [server.js:9] |

The measured result confirms the path is at its floor: 15,875 requests per second at 0.063 ms mean latency on the inspected host, with the response body identical across five distinct paths (§2.4.2; §5.1.3). There is no store-side latency to remove because the response path performs no I/O of any kind.

#### 6.2.5.2 Caching Strategy

There is no caching strategy because there is no variable value to cache. The payload is the string literal `'Hello, World!\n'` in the handler; serving it from memory is already cheaper than any cache lookup, so an added cache would increase latency rather than reduce it [server.js:9]. §6.2.3.5 records the full absence across tiers; for performance purposes the relevant point is that no cache-related axis exists to tune — no hit ratio, no eviction policy, no TTL, no warm-up.

| Caching lever | Present | Performance consequence |
|---|---|---|
| In-process memo or object cache | No | Nothing to memoise; the constant is read directly from code |
| Distributed cache (Redis, Memcached) | No | No network hop exists on the request path, which is why mean latency is 0.063 ms |
| HTTP cache directives | No | Intermediaries apply their own defaults; the system neither requests nor forbids caching [server.js:8] |
| Connection reuse (keep-alive) | Yes, by runtime default | Three requests reused one socket, removing repeat TCP and TLS-free handshake cost |

#### 6.2.5.3 Connection Pooling

No connection pool exists, and the concept has no referent: pooling bounds the cost of opening a connection to a downstream resource, and this process opens no downstream connection at all. Its only socket is the inbound listener created by `server.listen` [server.js:12].

| Pooling concern | As built | Consequence |
|---|---|---|
| Datastore connection pool (size, timeout, validation) | None | No database connection is ever made [server.js:1-14] |
| Outbound HTTP client pool or agent | None | The process initiates no HTTP request; only `http.createServer` is used [server.js:1] |
| Inbound connection handling | Runtime default: persistent keep-alive with `Keep-Alive: timeout=5`, held per open client socket | Descriptor usage is bounded by the host's limit, not by any application cap |
| Exhaustion, leak or deadlock risk | Not applicable | No resource is acquired per request beyond the socket the runtime already holds |

Resource allocation is likewise implicit: one JavaScript thread, no worker or cluster configuration, no timeouts overridden — `headersTimeout` 60 s, `requestTimeout` 300 s and `keepAliveTimeout` 5 s all remain at runtime defaults. Resident memory was measured at 57,968 KB at idle and 61,164 KB after 2,000 requests, which shows no per-request accumulation (§2.4.2; §6.1.3.3).

#### 6.2.5.4 Read/Write Splitting

Read/write splitting does not apply: the system has neither reads nor writes against a store, and no replica to route either to. Every request is answered from the process's own code path, so there is exactly one route and no routing decision to make [server.js:6-10]. §6.2.2.5 records the same absence from the topology side — replicas, where an operator deploys them, share no data and therefore require no read/write split.

| Splitting element | Present | Basis |
|---|---|---|
| Primary endpoint for writes | None | No write path exists |
| Read replica endpoints | None | No read path exists against a store |
| Routing or load-balancing layer | None | Callers dial the process directly on loopback [server.js:12] |
| Consistency model to choose | Not applicable | Nothing is replicated, so no staleness window exists (§6.1.4.3) |

#### 6.2.5.5 Batch Processing Approach

There is no batch processing, no queue, no scheduler, no background job and no bulk ingestion path. Every unit of work is a single request handled to completion in three synchronous statements on the event loop; nothing is accumulated, windowed, retried or drained [server.js:6-10]. The repository contains no `setTimeout`, `setInterval`, `Promise`, `async` or `await`, which rules out deferred or periodic work of any kind.

| Batch mechanism | Present | What happens instead |
|---|---|---|
| Job queue, worker or consumer | No | No broker client; zero packages resolved [package-lock.json:6-12] |
| Scheduled or cron-driven task | No | No timer primitive in any file [server.js:1-14] |
| Bulk write, upsert or bulk load | No | No write path exists |
| Concurrent request handling | Yes — event-loop concurrency | Requests interleave cooperatively on one thread; a 200-request burst at 20-way parallelism completed in 0.157 s wall, bounded by the client side rather than the server (§6.1.3.4) |

The practical performance guidance that follows is short: the system's throughput ceiling is set by the runtime's socket handling and the host's event loop, not by any data operation, so tuning effort belongs at the caller and the host. A consumer that needs more capacity adds hosts running identical copies; a consumer that needs faster responses can only reduce client-side overhead, because the server side is already one write (§6.1.3.4, §6.1.3.5).


### 6.2.6 Diagram Catalog and Coverage Map

All three required diagram classes are drawn, and each is drawn to establish an absence rather than a store: the entity-relationship view carries a single projected entity with zero implemented attributes, the replication view carries independent copies with no data channel, and the data flow view carries the request path with all four storage access modes dashed out. No fourth diagram is needed — a partitioning or sharding topology would have nothing to draw, since no dataset and no partition key exist (§6.2.2.4).

| Figure | Diagram type | What it establishes | Owning sub-section |
|---|---|---|---|
| Figure 6.2-1 | Entity-relationship diagram | Zero implemented entities and zero relationships; the single entity shown is a projection | §6.2.2.1 |
| Figure 6.2-2 | Replication architecture flowchart | Copies are created by deploying the checkout to separate hosts; no primary, change stream, replica role or quorum exists | §6.2.2.5 |
| Figure 6.2-3 | Data flow diagram | The response path never touches a store; all four storage access modes (read, write, file I/O, cache) are absent | §6.2.3.4 |

Every required area of this section resolves to a single verdict, and each is answered in exactly one sub-section so that a reviewer can close an area without reading the whole section.

| Required area | Where answered | Verdict |
|---|---|---|
| Entity relationships | §6.2.2.1 | Zero entities; `req` is unread so no record can be created |
| Data models and structures | §6.2.2.2 | One implicit in-code model: a constant payload plus two address scalars |
| Indexing strategy and constraint inventory | §6.2.2.3 | Zero indexes, zero constraints; dispatch is by constant, not by key |
| Partitioning approach | §6.2.2.4 | None; one process per host is replica placement, not partitioning |
| Replication configuration | §6.2.2.5 | None; replicas share no data, so no change stream exists |
| Backup architecture | §6.2.2.6 | None; RPO zero by construction, restore is checkout plus relaunch |
| Migration procedures | §6.2.3.1 | None; no schema to migrate and no migration dependency |
| Versioning strategy | §6.2.3.2 | Package version `1.0.0` and `lockfileVersion: 3` only; no schema version, no `engines` |
| Archival policies | §6.2.3.3 | None; only artifact is one readiness line per start |
| Data storage and retrieval mechanisms | §6.2.3.4 | Retrieval is a literal; no key, query, serialization or store access |
| Caching policies | §6.2.3.5 | None at any tier; the served value cannot change without a restart |
| Data retention rules | §6.2.4.1 | Nothing retained; no record and therefore no deletion path |
| Backup and fault tolerance policies | §6.2.4.2 | None; recovery is reloading the checkout and relaunching |
| Privacy controls | §6.2.4.3 | No personal data collected, so no control has an object |
| Audit mechanisms | §6.2.4.4 | No access log or change history; code itself is the reviewable record |
| Access controls | §6.2.4.5 | Loopback bind only; no authentication, authorisation or TLS |
| Query optimization patterns | §6.2.5.1 | No query; single non-chunked write with `Content-Length: 14` |
| Caching strategy | §6.2.5.2 | No cache; keep-alive is connection reuse, not data caching |
| Connection pooling | §6.2.5.3 | No pool; no downstream connection is ever opened |
| Read/write splitting | §6.2.5.4 | Not applicable; neither reads nor writes target a store |
| Batch processing approach | §6.2.5.5 | None; no queue, timer or bulk path — one request per handler invocation |


### 6.2.7 References

- `server.js` — the entire runtime and the basis for every finding in this section: the single core `http` import, the `127.0.0.1` / `3000` literals, the inline handler that sets `200`, `Content-Type: text/plain` and a 14-byte literal body without reading `req`, the `listen` call and the readiness line (lines 1-14).
- `package.json` — npm manifest establishing zero dependencies, zero dev-dependencies, no `engines` constraint, `version: 1.0.0`, the placeholder `test` script that exits `1`, and the absence of a `start` script (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3` with a single root package entry and no resolved packages, hashes or tarball URLs, establishing that no ORM, driver or cache client is installed even transitively (lines 1-13).
- `README.md` — the fixture notice (`# hao-backprop-test`, "test project for backprop integration. Do not touch!") that establishes the project's purpose and the constraint against modifying the checkout (lines 1-2).
- Repository root `` — the complete inventory of four tracked files and no sub-folders, establishing the absence of migrations, DDL, seed data, schema files, configuration files, `.env` files, container definitions and any non-`.js`/`.json`/`.md` data artifact.
- Cross-referenced specification sections: §2.4.2 (measured baseline: 15,875 requests/s, 0.063 ms mean latency, RSS 57,968 KB idle and 61,164 KB after 2,000 requests, no extra stdout under load), §2.4.6 (assumption A-04 on the runtime-supplied header set), §3.5 (database and storage technology selection), §5.1.3 (data flows F1-F4 and the absent data stores), §5.4.1 (no observability surface), §6.1.3.1 through §6.1.3.5 (scaling, resource allocation and capacity), §6.1.4.2 and §6.1.4.3 (disaster recovery and data redundancy).
- Runtime probes executed against the checkout during this analysis: a persistence keyword sweep across every non-`.git` file (no matches), `npm ls --all` (`(empty)`), three requests to distinct paths (identical `200` / `text/plain` / 14-byte responses), `/proc/<pid>/fd` inspection (no regular data file open; one socket, the loopback listener), `git status --porcelain` (clean tree after the requests).
- No external web sources were used; every statement in this section rests on the repository files above and on the probes listed.


## 6.3 Integration Architecture

### 6.3.1 Integration Scope and Applicability Determination

The system has exactly one integration relationship, and it is inbound: a local caller sends an HTTP request to a loopback socket and receives a constant reply. The process initiates no connection to anything, consumes no service, and publishes nothing to a broker or a remote sink. Outbound external-system integration is therefore not applicable for this system, and the message-processing areas of this section resolve to the same verdict. The inbound HTTP interface is real, however, and is the contract a consuming harness codes against, so it is documented here in full rather than dismissed.

**The verdict, stated per required area.** Three of the four areas the section prompt names are not applicable; one is applicable but trivially small.

| Required area | Verdict | Reason established by the repository |
|---|---|---|
| API Design | **Applicable** — one operation, defined chiefly by what it omits | One inbound HTTP contract exists: any method and any path yield `200`, `Content-Type: text/plain`, body `Hello, World!` + newline [server.js:6-10] |
| Message Processing | **Not applicable** | No event, queue, stream, batch job, scheduler or consumer exists; the single import is the core `http` module, used only as `createServer` [server.js:1], [server.js:6] |
| External Systems | **Not applicable for outbound integration** | No outbound facility of any kind: no HTTP client, socket client, DNS lookup, database driver, SMTP client or child process appears in any tracked file; zero packages are declared or locked [package.json:1-11], [package-lock.json:6-12] |
| Required Diagrams | **Applicable** — five diagrams | The inbound contract, its absences and its failure paths are drawn in §6.3.2, §6.3.3 and §6.3.5 |

**Why outbound integration does not apply.** The absence is structural, not a gap awaiting implementation. Four observations establish it.

- The dependency surface is empty. `package.json` declares no `dependencies`, `devDependencies`, `peerDependencies` or `optionalDependencies`, and `package-lock.json` (`lockfileVersion: 3`) contains a single `packages` entry, the root `""`, with no `node_modules/...` keys, no `resolved` URLs and no `integrity` hashes — so no third-party code can be loaded at all [package.json:1-11], [package-lock.json:6-12].
- The only import is `const http = require('http')`, and the only member dereferenced from it is `createServer` — the server-side constructor, never the client-side `request` [server.js:1], [server.js:6].
- A text search of every tracked file for `https`, `fetch(`, `net.`, `dns`, `socket`, `grpc`, `amqp`, `kafka`, `redis`, `mongo`, `pg`, `mysql`, `sqlite`, `smtp`, `child_process`, `spawn` and `exec(` returns no match; `process.env` is never read, so no endpoint, credential or broker address could even be injected at runtime.
- The listener is bound to the IPv4 loopback literal `127.0.0.1` on port `3000` [server.js:3-4], [server.js:12]. A connection to the same host's non-loopback address (`100.64.48.16:3000`) is refused at the TCP layer (`curl` exit `7`), so no remote peer can reach the service without editing the source.

**Why the README matters to this section.** `README.md` declares the repository a "test project for backprop integration. Do not touch!" [README.md:1-2]. The integration this project participates in is thus the backprop harness's own flow, in which this process is the system under test rather than a client of anything. That role explains both halves of the finding: it needs a deterministic, addressable HTTP surface to be a useful integration oracle, and it needs no counterparties — a fixture that called out to other services would introduce exactly the variability it exists to exclude. Section §1.1.2 and §5.1.1 record the same conclusion from the project and architecture perspectives.

**What the reader should take from this section.** A consumer integrates with this system by dialling `127.0.0.1:3000` on the host where the checkout runs and asserting the response contract; nothing else is available and nothing else is needed. The remaining sub-sections document that contract precisely: §6.3.2 the API surface including its absent security and governance layers, §6.3.3 the message-processing verdict area by area with the one runtime error path that does exist, §6.3.4 the complete external dependency inventory, §6.3.5 the diagrams, and §6.3.6 the constraints an integrator must design around.


### 6.3.2 API Design

The API is one operation that answers every request identically. It has no path space, no method semantics, no representation variants and no governance layer of any kind. The design is therefore best specified as a list of decisions the code makes by construction, each pairing what the contract guarantees with the evidence that establishes it.

The whole of the application-side API logic is three statements:

```javascript
res.statusCode = 200;
res.setHeader('Content-Type', 'text/plain');
res.end('Hello, World!\n');
```

#### 6.3.2.1 Protocol Specification

**Transport and protocol.** Plain HTTP/1.1 over TCP/IPv4 on `127.0.0.1:3000`, with no TLS, no ALPN negotiation, no HTTP/2 and no HTTP/3 [server.js:3-4], [server.js:12]. A TLS handshake attempt against the port fails at the first record (`curl` exit `35`, "wrong version number"), confirming there is no cipher layer to negotiate. HTTP/1.0 requests are also accepted and answered, with the runtime switching framing to `Connection: close`.

| Protocol property | Observed behaviour | Source of the behaviour |
|---|---|---|
| Application protocol | HTTP/1.1 by default; HTTP/1.0 accepted | Node.js core `http` server [server.js:1], [server.js:6] |
| Transport security | None — plaintext TCP; no certificate, no TLS listener | No `https`, `tls` or certificate reference in any tracked file; TLS probe refused |
| Address family | IPv4 loopback literal only; no hostname resolution | `hostname = '127.0.0.1'` [server.js:3] |
| Connection model | Persistent by default: `Connection: keep-alive`, `Keep-Alive: timeout=5`; `Connection: close` for HTTP/1.0 | Runtime defaults; `keepAliveTimeout` observed as 5000 ms |
| Body framing | One write with `Content-Length: 14`; no chunking, no compression | `res.end` with a single 14-byte string [server.js:9] |

**Operation surface.** Node's parser recognises 35 request methods (from `ACL` through `UNSUBSCRIBE`), and every one reaches the same handler, which reads nothing from `req` [server.js:6-10]. The result is a fully degenerate operation table: one row describes the entire API.

| Request | Response status | Response body | Evidence |
|---|---|---|---|
| Any method, any path, any query, any header, any body | `200` | `Hello, World!` + newline (14 bytes) | Observed identical for `GET /`, `POST /deep/path?x=1` with body, `HEAD /`, `OPTIONS /`, `TRACE /`, HTTP/1.0 |

Four consequences follow directly and are each visible in the probes: path is not a routing key (`/` and `/deep/path?x=1` are indistinguishable); method is not a semantics selector (`POST` and `DELETE` are answered as reads); content negotiation does not occur (`Accept` is never consulted and the type is always `text/plain`); and the request body is never read, so it can be absent, empty or arbitrary with no effect. Because the response is a constant and the handler mutates nothing, every request is idempotent and safe in the HTTP sense regardless of the verb used.

**Header contract.** Five response headers are produced, and only one of them comes from the application.

| Header | Value | Produced by |
|---|---|---|
| `Content-Type` | `text/plain` | Application, `res.setHeader` [server.js:8] |
| `Content-Length` | `14` | Runtime, computed from the single body write [server.js:9] |
| `Date` | RFC 7231 timestamp | Runtime |
| `Connection` | `keep-alive` (HTTP/1.1) or `close` (HTTP/1.0) | Runtime |
| `Keep-Alive` | `timeout=5` | Runtime |

The header set that is absent is as much a part of the contract as the headers emitted, because a consumer that asserts on any of them is asserting on something the system does not promise.

| Absent header class | Effect on the integration contract |
|---|---|
| `Server`, `X-Powered-By` | No runtime or framework identity is disclosed or asserted |
| `Access-Control-Allow-*`, `Vary` | No CORS support: an `OPTIONS` preflight carrying `Origin` and `Access-Control-Request-Method` is answered `200 text/plain` with no CORS headers, so a browser cross-origin fetch cannot read the response |
| `ETag`, `Cache-Control`, `Last-Modified` | No cacheability contract; caching is left entirely to the caller |
| `X-Content-Type-Options`, `Content-Security-Policy`, `Strict-Transport-Security` | No security headers are emitted |
| `Set-Cookie` | No session is created or persisted, so there is nothing to carry between calls |
| `Content-Encoding` | No compression, since `Accept-Encoding` is never read |

**Runtime limits in force.** No limit is configured in the source; all are Node.js defaults, which the manifest does not pin because it declares no `engines` field [package.json:1-11].

| Limit | Value | Consequence for an integrator |
|---|---|---|
| `maxHeaderSize` | 16,384 bytes | A larger header block is rejected by the parser with `431` before the handler runs |
| `keepAliveTimeout` | 5,000 ms | An idle kept-alive socket is closed after five seconds |
| `headersTimeout` | 60,000 ms | A client that stalls mid-headers is disconnected after sixty seconds |
| `requestTimeout` | 300,000 ms | Whole-request ceiling; `server.timeout` is `0`, so there is no separate socket inactivity timer |
| Application-level limits | None | No payload cap, connection cap or concurrency cap exists in the code |

```mermaid
flowchart TB
    subgraph CallerZone["Integrating caller on the same host"]
        Harness["Integration harness or HTTP client"]
    end
    subgraph ProcZone["System boundary: one Node.js process"]
        Listener["Listener 127.0.0.1:3000<br/>IPv4 loopback only<br/>server.js line 12"]
        Parser["Node.js HTTP/1.1 parser<br/>maxHeaderSize 16,384 bytes"]
        Handler["Inline handler: three literals<br/>server.js lines 6-10"]
        Framing["Runtime framing: Date, Connection,<br/>Keep-Alive, Content-Length 14"]
    end
    subgraph AbsentZone["API governance layers not present"]
        Gateway["API gateway or reverse proxy"]
        AuthLayer["Authentication and authorization"]
        RateLimiter["Rate limiter or quota enforcement"]
        VersionRouter["Version router or path dispatcher"]
        SchemaValidator["Schema validator or OpenAPI contract"]
    end
    Harness -->|"HTTP/1.1 over plain TCP"| Listener
    Listener --> Parser
    Parser -->|"any method, any path"| Handler
    Handler --> Framing
    Framing -->|"200 text/plain, 14 bytes"| Harness
    Harness -.->|"dials the process directly"| Gateway
    Parser -.->|"no credential checked"| AuthLayer
    Handler -.->|"no counter consulted"| RateLimiter
    Handler -.->|"no path inspected"| VersionRouter
    Handler -.->|"no document enforced"| SchemaValidator
```

**Figure 6.3-1 — API architecture.** The request path is the runtime's parser plus one inline handler; every governance layer a published API normally traverses is dashed as absent.

```mermaid
sequenceDiagram
    autonumber
    participant C as Integrating caller
    participant L as Loopback listener 127.0.0.1:3000
    participant P as Node.js HTTP parser
    participant H as Inline handler
    Note over C,H: No authentication, authorization, rate limiting or version check occurs at any step
    C->>L: TCP connect on IPv4 loopback
    L-->>C: Connection accepted (no negotiation, no TLS)
    C->>P: Request line, headers, optional body
    P->>P: Frame request, enforce 16,384-byte header limit
    P->>H: Invoke handler with req and res
    Note over H: req is never dereferenced - method, path, headers and body are discarded
    H->>H: statusCode 200, Content-Type text/plain, write 14-byte body
    H-->>P: res.end single write
    P-->>C: 200 OK, Content-Length 14, keep-alive
    Note over C,P: Socket stays open for 5 s of idle time and may be reused
```

**Figure 6.3-2 — Canonical request and response sequence.** The only integration flow the system implements, annotated with the checks that never happen.

#### 6.3.2.2 Authentication Methods

No authentication mechanism exists, at any layer. The process reads no credential, validates no proof and holds no identity concept: `req` is never dereferenced, so the `Authorization`, `Cookie`, `X-API-Key` or any other header is not merely accepted unverified — it is never inspected [server.js:6-10]. An `Authorization: Bearer abc` request returns the same bytes as an unauthenticated one.

| Mechanism | Present | What exists instead |
|---|---|---|
| HTTP authentication schemes (Basic, Digest, Bearer) | No | Requests carrying them are answered exactly like anonymous requests |
| API keys or client certificates | No | No key store, no trust anchor, no TLS layer to present a certificate to |
| Session or cookie authentication | No | No `Set-Cookie` is ever emitted, so no session can be established |
| OAuth 2.0, OIDC, SSO or directory bind | No | No identity provider, token endpoint or directory client appears in the tree |
| Mutual TLS | No | The port speaks plaintext HTTP; a TLS handshake is refused |

**The substitute for authentication is network position.** Access control is the loopback bind [server.js:3], [server.js:12]: a process that can open a socket to `127.0.0.1:3000` on the host is served, and a process that cannot is refused at the TCP layer. Section §2.4.4 and §3.4.2 record this as the only trust mechanism. Two properties of that substitute matter to an integrator: it authenticates nothing about the caller, since any local user or local process is equivalent; and it is the sole reason plaintext is tolerable, because the traffic never crosses a network interface. If the bind address ever changed to a non-loopback interface, the service would be unauthenticated and unencrypted on that network — a source edit the README forbids [README.md:2] and the only change that would raise this area from not-applicable to required.

#### 6.3.2.3 Authorization Framework

No authorization framework exists. There are no roles, scopes, claims, policies, permission checks, tenant boundaries or resource ownership rules, and none is possible: the system holds exactly one resource — the fixed greeting — and every caller receives it in full [server.js:7-9]. There is no rule the code could evaluate, because there is no varying subject, no varying resource and no varying action.

| Authorization concern | Present | Consequence |
|---|---|---|
| Permission model (RBAC, ABAC, ACL, scopes) | No | Every request is authorized by virtue of reaching the handler |
| Per-path or per-method policy | No | Path and method are not read, so no policy could discriminate between them [server.js:6-10] |
| Resource ownership or tenancy isolation | No | One shared constant resource; no principal is identified |
| Denial path (`401`, `403`) | No | No code path can produce either status; the handler sets `200` unconditionally [server.js:7] |
| Privilege boundaries within the process | No | The process performs no privileged action beyond acquiring its port |

The single access-control decision in the system is the bind address, and it is made once at startup rather than per request. That is a deliberate reduction: for a fixture whose contract is "any local caller gets the same answer", per-request authorization would add a failure mode without adding protection, and the README constrains the checkout against modification anyway [README.md:2].

#### 6.3.2.4 Rate Limiting Strategy

No rate limiting, throttling, quota or backpressure mechanism exists. `server.js` keeps no counter, holds no per-client state and creates no timer; there is no code that could increment a budget or return `429` [server.js:1-14]. A burst of 200 sequential requests produced 200 responses with status `200` and no rejections.

| Limiter element | Present | What exists instead |
|---|---|---|
| Request-rate or concurrency cap | No | Only the event loop's cooperative scheduling; no `cluster`, no `worker_threads`, no queue |
| Per-client or per-IP budget | No | The client address is never read, so no key exists to count against |
| Quota response (`429`) and `Retry-After` | No | No branch in the handler can select a non-`200` status |
| `X-RateLimit-*` headers | No | No quota state to advertise |
| Circuit breaking or load shedding | No | No failure counter and no rejection threshold; §6.1.2.5 records the same absence |

Two runtime behaviours are the closest thing to throttling, and neither is a policy: `headersTimeout` (60,000 ms) and `requestTimeout` (300,000 ms) eventually disconnect a stalled client, and the 5-second keep-alive timeout releases idle sockets. Capacity itself is bounded only by the host: one JavaScript thread, one open descriptor per connection, and the operating system's file-descriptor limit. Since the handler performs no I/O and retains nothing, sustained load cannot exhaust application state — measured throughput in this environment was 15,875 requests/s at 0.063 ms mean latency (§2.4.2), which places the practical ceiling far above any plausible fixture workload.

#### 6.3.2.5 Versioning Approach

The API is unversioned. There is no `/v1` path segment, no version header, no media-type parameter, no query parameter and no negotiation of any kind, because the handler never inspects the URL or the headers [server.js:6-10]. The only version identifiers in the repository are packaging metadata, and they describe the npm package rather than the wire contract.

| Versioning artefact | Value | What it versions |
|---|---|---|
| `package.json` `version` | `1.0.0` | The npm package [package.json:3] |
| `package-lock.json` `version` | `1.0.0` | The root package entry [package-lock.json:3] |
| `package-lock.json` `lockfileVersion` | `3` | The lockfile format [package-lock.json:4] |
| HTTP API version | None | Nothing — there is one contract and no second to distinguish from |

The practical consequence is that the contract behaves as if frozen at `1.0.0`: the only way to change the greeting, the status or the content type is a source edit, and a source edit is precisely what the README forbids [README.md:2]. A consumer therefore has no version to pin beyond the commit it checked out (`5313c12`), and no upgrade path to plan for. Should the service ever need a second contract, a path prefix or an `Accept`-based media type would be the minimal addition; neither exists today, and §6.3.6 records the consequence for compatibility.

#### 6.3.2.6 Documentation Standards

No machine-readable interface description exists in the repository: there is no OpenAPI or Swagger document, no AsyncAPI document, no JSON Schema, no `.http` collection, no Postman collection, no generated reference and no API changelog. `server.js` carries no comments at all, so the protocol behaviour is not documented in the source either [server.js:1-14]. The complete documentation set is the two-line README and the one-line package description.

| Documentation artefact | Present | Where the contract is documented instead |
|---|---|---|
| OpenAPI / Swagger specification | No | This sub-section and §6.3.2.1, by observation of the running process |
| AsyncAPI or event schema | No | Not applicable — no messaging surface exists (§6.3.3) |
| Request/response examples or fixtures | No | The examples in the tables above, captured from runtime probes |
| Inline source comments or JSDoc | No | `server.js` has no comment tokens [server.js:1-14] |
| README usage or contract section | No | The README states role and a no-modification warning only [README.md:1-2] |
| Consumer-facing test suite | No | `test` is the npm-init placeholder that prints an error and exits `1` [package.json:6-8] |

For an integrating harness the consequence is concrete: the contract must be asserted from the specification and from observation, not from a published schema, and any assertion on runtime-supplied headers risks a false failure when the Node.js version changes (assumption A-04, §2.4.6). A regression gate cannot be derived from the repository, because the declared `test` script fails by design. Because the entire contract fits in one table row, the absence of a formal specification costs an integrator little — the eleven-line handler is more precise than any document that would wrap it — but it does mean this specification, not the repository, is the reference of record.


### 6.3.3 Message Processing

Message processing in the asynchronous, queued or streaming sense does not exist in this system. What exists is a single synchronous request-response exchange with no message that outlives it: the request is framed by the runtime's parser, handed to a handler that never reads it, and released. There is no producer, no consumer, no broker, no topic, no partition, no offset, no consumer group, no scheduler and no batch window. The four patterns the section prompt names therefore resolve to a documented absence, and the only substantive message-processing behaviour in the system is how a malformed message is rejected — which the runtime, not the application, decides.

| Pattern area | Status | Mechanical reason |
|---|---|---|
| Event processing | Absent | No event emitter, listener registry or handler map exists; the single callback is the inline request handler [server.js:6-10] |
| Message queue architecture | Absent | No broker client and no in-process queue; zero packages are declared or locked [package.json:1-11], [package-lock.json:6-12] |
| Stream processing | Absent | No `pipe`, `Readable`, `Writable`, `Transform` or `stream` import; the response is one 14-byte write [server.js:9] |
| Batch processing | Absent | No cron, interval, timer, file scanner or job table; the process does work only when a request arrives |
| Error handling | Present, delegated to the runtime | No `try`, `catch`, `if` or `else` in the source; all rejection behaviour comes from the Node.js HTTP parser [server.js:1-14] |

#### 6.3.3.1 Event Processing Patterns

No event pattern is implemented. `server.js` never imports `events`, never constructs an `EventEmitter`, never calls `on`, `once` or `emit`, and registers no listener other than the two callbacks the runtime itself invokes: the request handler passed to `createServer` and the anonymous callback passed to `listen` [server.js:6], [server.js:12]. There is consequently no publish-subscribe, no event sourcing, no choreography, no domain-event vocabulary and no dead-letter path — the concepts have nothing to attach to.

| Event pattern | Present | Evidence of absence |
|---|---|---|
| Publisher / subscriber or topic fan-out | No | No emitter, broker client or subscriber registration in any tracked file |
| Event handler registry or dispatch table | No | One inline closure serves every request; no map, no array, no switch |
| Domain events or event sourcing | No | No state transition is recorded anywhere; the process retains nothing per request |
| Webhooks (inbound or outbound) | No | No registration, verification or dispatch logic; no outbound call capability |
| Dead-letter or retry queue | No | No queue and no retry; a failed request simply ends |

The nearest structural analogue is the callback registration at startup: `server.listen(port, hostname, callback)` registers a function the runtime invokes once, when the bind succeeds [server.js:12-13]. That is the platform's event mechanism used once for a readiness signal, not an application event pattern, and it fires at most once per process lifetime.

#### 6.3.3.2 Message Queue Architecture

There is no message queue, in-process or brokered. The dependency surface that a queue client would occupy is empty — `package-lock.json` (`lockfileVersion: 3`) holds one `packages` entry, the root `""`, with no `node_modules/...` keys, no `resolved` URLs and no `integrity` hashes [package-lock.json:6-12] — and no broker address, connection string or credential appears anywhere in the tree, since `process.env` is never read. An AMQP, Kafka, Redis, SQS or NATS integration is not merely unimplemented; it could not be configured without adding both a package and a source change.

| Queue concern | Present | What exists instead |
|---|---|---|
| Broker connection and channel | No | One inbound TCP listener, used in the accept direction only [server.js:12] |
| Producer / consumer roles | No | The process produces nothing except one stdout line [server.js:13] |
| Delivery guarantees (at-most/at-least-once, ordering) | No | Delivery is a single HTTP exchange; ordering is per-socket and decided by the runtime |
| Queue depth, backlog or poison-message handling | No | No buffer, no depth metric, no requeue path |
| In-process work queue or worker pool | No | No `setImmediate`, `process.nextTick`, promise or worker thread; the handler is fully synchronous [server.js:7-9] |

The closest thing to buffering is the operating system's TCP accept backlog and the Node.js event loop's pending-callback queue, both of which are platform behaviour that the application neither configures nor observes.

#### 6.3.3.3 Stream Processing Design

No stream processing exists. The `stream` module is not imported, no `pipe` is called, and the response is a single `res.end` of a constant 14-byte string rather than a chunked or streamed body [server.js:9]. There is no windowing, no watermark, no aggregation, no stateful operator and no exactly-once semantics, and nothing to justify them: the total payload the system ever transmits is fixed at 14 bytes.

| Streaming element | Present | Consequence |
|---|---|---|
| Readable / Writable / Transform usage | No | No stream objects are created or consumed |
| Chunked transfer encoding | No | `Content-Length: 14` is emitted; no `Transfer-Encoding` appears on a served response |
| Backpressure signalling | No | Not applicable: one write completes the response |
| Windowed aggregation or stateful operators | No | No state exists across requests [server.js:6-10] |
| Server-sent events or WebSocket upgrade | No | No `upgrade` listener; an `Upgrade` request is answered `200` like any other |

Request uploads are equally non-streaming in practice: the handler ends the response without reading `req`, so any request body is parsed and discarded by the runtime rather than processed incrementally.

#### 6.3.3.4 Batch Processing Flows

No batch flow exists. The process holds no timer of any kind — `setTimeout`, `setInterval` and `setImmediate` appear nowhere in the tree — so it cannot wake on a schedule, and it reads no file, so it cannot scan an input directory. Work happens only in response to an inbound request, and each unit of work is a single request, never accumulated into a batch.

| Batch element | Present | What exists instead |
|---|---|---|
| Scheduler or cron trigger | No | The process is idle until a socket accepts a connection |
| Job or task table, retry of failed jobs | No | No persistence of any kind at runtime; `fs` is never imported |
| Input collection or file ingestion | No | Request data is the only input and it is discarded [server.js:6-10] |
| Chunked or paginated bulk API | No | One request yields one fixed 14-byte response; there is no bulk operation |
| Batch completion reporting | No | One stdout line at startup is the entire log output [server.js:13] |

An integrating harness that needs to exercise the service repeatedly must therefore issue N requests itself. The service offers no bulk endpoint, no idempotency key and no job identifier, and none is needed because each call is independent and side-effect free.

#### 6.3.3.5 Error Handling Strategy

`server.js` contains no `try`, `catch`, `throw`, `if` or `else`, registers no `server.on('error')` or `clientError` listener, and installs no `process.on('uncaughtException')` or signal handler [server.js:1-14]. The strategy is therefore not an application strategy: it is fail-fast at the process edge, with every message-level rejection decided by the Node.js HTTP parser before the handler is reached, and every infrastructure failure terminating the process.

| Failure class | Detected by | Observed outcome | Integrator-visible signal |
|---|---|---|---|
| Bind failure (`EADDRINUSE`) | Runtime, as an unhandled `error` event | Stack trace on stderr, exit code `1`, no readiness line; a second local instance cannot coexist | Launch fails; port must be freed before relaunch |
| Malformed request line or frame | Runtime HTTP parser | `400 Bad Request` with `Connection: close`; handler never runs; process keeps serving | Connect-level failure; retry the well-formed request |
| HTTP/1.1 request without `Host` | Runtime HTTP parser | `400` with a chunked, zero-length body and `Connection: close` | Same as above |
| Header block above 16,384 bytes | Runtime HTTP parser | `431 Request Header Fields Too Large`, `Connection: close` | Same as above; the runtime ceiling is not configurable from the source |
| Client abort mid-request | Runtime socket handling | Socket torn down silently; no log line; process unaffected | Caller sees a reset; no server-side record |
| Exception inside the handler | Not reachable in practice | No handler exists, so an uncaught exception would terminate the process | Three literal statements that read no input [server.js:7-9] |
| Termination signal | Operating system | Immediate exit on `SIGTERM` or `SIGINT`; no drain, no shutdown message | Connection refused after exit; operator must relaunch |

Three properties of this table matter to an integrator. First, no error is ever counted, logged or reported — the only stdout line is the readiness message [server.js:13] — so a rejected request leaves no server-side trace and the only evidence is what the caller observed. Second, the process never degrades: after a `400` or `431` it continues serving, because the parser rejects the frame before the handler and the parser's error path does not touch the listener (verified: a subsequent request returned `200`). Third, there is no retry anywhere in the system — not on bind, not on request, not on downstream work — so every recovery decision belongs to the caller or the operator (§6.1.4.1, §6.1.4.5).

**Error surface the application itself can produce.** None. The handler sets `200` unconditionally, so no `4xx` or `5xx` status originates in application code [server.js:7]. Every non-`200` a caller can observe therefore comes from the runtime's parser or from the operating system's refusal to connect, which is why an integration harness should treat "connection refused" and "unexpected status" as the same class of failure: both mean the fixture is not in its expected state.

```mermaid
flowchart TD
    Start(["Request or event arrives"]) --> Ingress{"Ingress path"}
    Ingress -->|"TCP connect on non-loopback address"| Refused["Connection refused at TCP layer<br/>no process involvement"]
    Ingress -->|"TCP connect on 127.0.0.1:3000"| Parse{"Runtime parser accepts frame?"}
    Parse -->|"malformed request line"| FourHundred["400 Bad Request<br/>Connection: close"]
    Parse -->|"HTTP/1.1 without Host"| FourHundred
    Parse -->|"headers above 16,384 bytes"| FourThreeOne["431 Request Header Fields Too Large"]
    Parse -->|"valid frame"| Handler["Inline handler, three literals<br/>req never dereferenced"]
    Handler --> Serve["200 text/plain, Content-Length 14"]
    FourHundred --> Alive["Process continues serving"]
    FourThreeOne --> Alive
    Serve --> Alive
    Alive --> Abort{"Client aborts mid-request?"}
    Abort -->|"yes"| Silent["Socket torn down silently<br/>no log line, no counter"]
    Abort -->|"no"| Alive
    Silent --> Alive
    subgraph AbsentPipeline["Message pipeline stages not present"]
        Topic["Topic, queue or partition"]
        Consumer["Consumer or worker pool"]
        Retry["Retry policy or backoff"]
        DLQ["Dead-letter queue"]
        BatchWindow["Batch window or scheduler"]
    end
    Handler -.->|"no publication step"| Topic
    Topic -.->|"no consumer to register"| Consumer
    Retry -.->|"no retry attempted anywhere"| DLQ
    BatchWindow -.->|"no timer in the process"| Handler
```

**Figure 6.3-3 — Message flow and rejection paths.** Every request terminates in exactly one of two ways — served or rejected by the parser — while the five stages an asynchronous message pipeline would require are dashed as absent.


### 6.3.4 External Systems and Dependencies

Four external entities participate in the system's operation, and all four are local to the host: the integrating caller, the host operating system's TCP stack, the Node.js runtime installation and the npm CLI used to launch it. No remote system, managed service, datastore, broker, identity provider or telemetry sink is referenced anywhere in the tree. This sub-section records each dependency, the contract on each side of it, and the interfaces that are absent.

#### 6.3.4.1 Third-Party Integration Patterns

No third-party integration pattern is implemented, and none is representable in the current design. There is no vendor SDK, no API client, no signed request, no retry-with-backoff, no circuit breaker, no idempotency key and no webhook receiver. The single import is `const http = require('http')`, a Node.js core module, and the single member dereferenced from it is `createServer` [server.js:1], [server.js:6].

| Pattern | Present | Evidence |
|---|---|---|
| Vendor SDK or generated API client | No | Zero packages declared, locked or installed [package.json:1-11], [package-lock.json:6-12] |
| Outbound HTTP/RPC call, sync or async | No | `http.request`, `https`, `fetch(` and `net.` all absent from every tracked file |
| Webhook receiver or callback endpoint | No | Every path is answered identically, so no callback route can be registered [server.js:6-10] |
| Retry, circuit breaker, bulkhead or timeout policy | No | No such construct in the source; the only timeout values in force are runtime defaults |
| Credentialed or signed integration | No | No credential, key, token or signature logic exists; `process.env` is never read |

The pattern the system does follow is the inverse of vendor integration: it is itself the dependency of another system's flow. `README.md` identifies the project as a backprop integration fixture that must not be modified [README.md:1-2], which places this process on the served side of the backprop harness's integration and makes the harness the only third party in the relationship. That is why the absence of outbound integration is a design property rather than an unfinished area: an oracle that called other services could not guarantee a deterministic verdict.

#### 6.3.4.2 Legacy System Interfaces

No legacy system interface — no mainframe connector, file-drop exchange, SOAP endpoint, fixed-width record format, FTP transfer, database link or message-format adapter — exists in the repository. The one interface that carries a legacy mismatch is a packaging one, and it is worth recording because a tool that treats this project as a loadable library will fail on it.

| Interface | Declared | Reality | Consequence |
|---|---|---|---|
| Package entry point | `main: "index.js"` [package.json:5] | No `index.js` exists; the only JavaScript source is `server.js` | `require('hello_world')` cannot resolve; the package is not consumable as a module |
| Library surface | Implied by `main` | `server.js` has no `module.exports`, no named export and no class [server.js:1-14] | Nothing is exported even if the path were corrected; the module exists only for its side effect |
| Start script | None declared [package.json:6-8] | npm falls back to `node server.js` | Launch still works, but by npm's fallback rather than by declaration (§6.1.2.6) |
| Test script | `echo "Error: no test specified" && exit 1` [package.json:7] | The unmodified npm-init placeholder | `npm test` fails by design; no legacy regression gate is inherited |
| Runtime version | `engines` absent [package.json:1-11] | Node.js v22.23.5 observed in this environment | No version is pinned, so wire-level defaults may differ on another runtime (assumption A-04) |
| Release identifier | `version: 1.0.0` [package.json:3] | A single commit `5313c12` holds the whole tree | A consumer pins by commit, not by semantic version |

The practical guidance is that this project is an executable fixture, not a component: it is integrated by launching the process and dialling the socket, never by importing it. Its stale `main` field is the only legacy-shaped interface in the tree, and it is inert unless some tool attempts a library load.

#### 6.3.4.3 API Gateway Configuration

There is no gateway, reverse proxy, ingress controller, sidecar or TLS terminator, and the deployment offers no place to put one. Callers dial the process directly on the loopback interface; no `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` or `Forwarded` header is read, because no header is read at all [server.js:6-10]. A gateway placed in front would be functionally invisible: it could rewrite paths and methods freely without changing any response, and it would add a hop that the process neither needs nor observes.

| Gateway function | Present | Consequence for integration |
|---|---|---|
| Reverse proxy or ingress | No | Direct dial to `127.0.0.1:3000`; §6.1.2.4 records the same absence |
| TLS termination or certificate management | No | Plaintext only; a TLS handshake is refused at the port |
| Path or method routing | No | The application discriminates on neither, so a router would add nothing |
| Authentication offload, key or quota enforcement | No | No credential or quota state exists to enforce; §6.3.2.2 through §6.3.2.4 |
| Traffic policy, retry, or rate limiting | No | All recovery is caller-side |

The loopback bind also makes a shared gateway impractical: a gateway running in another container, pod or host cannot reach `127.0.0.1` on this machine, so any ingress would have to run in the same network namespace as the process. Adding one is therefore a deployment change to infrastructure the repository does not contain (§3.6.3, §3.6.5), not a configuration change to the application.

#### 6.3.4.4 External Service Contracts

Four contracts bound the system, and only one of them is a service contract in the usual sense — the inbound HTTP response the caller receives. None of the four carries a service-level agreement, an availability target, a latency budget or an error-rate objective, because no such target is declared in any tracked file (§5.4.5, §5.1.4).

| Counterparty | Contract as it effectively stands | Where it is established |
|---|---|---|
| Integrating harness or local client | Send any well-formed HTTP request to `127.0.0.1:3000`; receive `200`, `Content-Type: text/plain`, 14-byte body | Observed contract; [server.js:6-10] |
| Host operating system | Deliver loopback IPv4 traffic to the listener; reap the process and propagate its exit status; capture stdout | Observed; [server.js:12-13] |
| Node.js runtime | Provide `http.createServer`, the HTTP/1.1 parser, default headers, keep-alive and event-loop semantics | [server.js:1], [server.js:6]; v22.23.5 observed |
| npm CLI | Read the manifest for identity and the single `test` script; resolve nothing from the network | [package.json:1-11], [package-lock.json:6-12]; npm 11.21.3 observed |

**The one contract with published guarantees.** The response contract is the system's external commitment, and it is narrow by design: status `200`, content type `text/plain`, body exactly `Hello, World!\n` (14 bytes), independent of request content. Everything else a caller observes — `Date`, `Connection`, `Keep-Alive`, `Content-Length`, the exact rejection codes for malformed input — is produced by the runtime and may vary with its version, which is why assumption A-04 (§2.4.6) holds that a harness should assert status, content type and body and not the full header set.

**Contracts the system does not offer.** No availability commitment (there is no supervisor, no replica and no health endpoint distinct from the response itself), no latency commitment, no versioning or deprecation policy (§6.3.2.5), no support or escalation path, and no machine-readable schema (§6.3.2.6). A consumer's only recourse is the commit it checked out and the behaviour it observes.

#### 6.3.4.5 External Dependency Inventory

The inventory is deliberately short: one runtime, one toolchain, one core module, one operating-system facility and one human-facing notice. There are no packages to audit, patch, license-check or track for vulnerabilities — the lockfile's `packages` map holds only the root entry [package-lock.json:6-12] — which removes the supply-chain surface that §3.3 and §3.4 examine from the dependency and service angles.

| Dependency | Version observed | Kind | Integration point |
|---|---|---|---|
| Node.js runtime | v22.23.5 | Platform, supplied by the operator; not pinned (`engines` absent) | Executes `server.js`; supplies the `http` server, parser, default headers, keep-alive, event loop and exit semantics [server.js:1], [server.js:6-13] |
| npm CLI | 11.21.3 | Toolchain, used at launch only | Reads manifest and lockfile; falls back to `node server.js` for `npm start` [package.json:1-11] |
| Node.js core `http` module | Bundled with the runtime | Standard library | `createServer` is the only member used [server.js:1], [server.js:6] |
| Host OS TCP/IPv4 stack | — | Operating system | Accepts and delivers loopback traffic to `127.0.0.1:3000`; enforces the file-descriptor limit [server.js:3], [server.js:12] |
| Integrating harness (out of tree) | — | Consumer | The backprop flow's driver, which launches and probes the process [README.md:1-2] |

| Dependency | Third-party packages | Network egress | Upgrade surface |
|---|---|---|---|
| Node.js runtime | 0 | None | Operator-chosen; a major upgrade could change default headers or parser limits |
| npm CLI | 0 | None exercised; `npm install` resolves nothing | Toolchain only; no runtime effect |
| `http` core module | 0 | None | Ships with the runtime |
| Host OS TCP stack | 0 | None | Operating-system lifecycle |

Because no dependency is pinned, the only version-affecting risk on the integration contract is an upgrade of the Node.js runtime itself, and its scope is limited to the runtime-supplied headers and parser rejection codes. The application-produced part of the contract — `200`, `text/plain`, the 14 bytes — is invariant under any runtime that can execute the file.


### 6.3.5 Integration Diagrams

Five diagrams cover the integration surface. Two are drawn here — the end-to-end integration flow that crosses the host boundary, and the key startup sequence that an integrating harness must follow — while the API architecture, the canonical exchange and the message-rejection paths appear where they are explained in §6.3.2.1, §6.3.2.1 and §6.3.3.5. No sixth diagram is warranted: a gateway, broker or partner-integration view would have nothing to draw, since none of those elements exists in the repository.

```mermaid
flowchart TB
    subgraph HarnessZone["Integrating system: backprop harness, out of tree"]
        Driver["Launch step: node server.js or npm start"]
        Probe["Request step: HTTP call to 127.0.0.1:3000"]
        Assert["Assertion step: status 200,<br/>Content-Type text/plain, 14-byte body"]
    end
    subgraph HostZone["Host machine, trust boundary"]
        Shell["Launching shell: captures stdout<br/>and process exit status"]
        Stack["OS TCP/IPv4 stack"]
        subgraph ProcZone["System under test: one Node.js process"]
            BindNode["Listener 127.0.0.1:3000<br/>server.js line 12"]
            HandlerNode["Inline handler<br/>server.js lines 6-10"]
            ReadyNode["Readiness line on stdout<br/>server.js line 13"]
        end
    end
    subgraph RemoteZone["Network beyond loopback"]
        RemotePeer["Remote caller or service"]
        TlsPeer["TLS client expecting a secure port"]
    end
    subgraph AbsentZone["Integration elements not present"]
        OutboundCall["Outbound call to a third party"]
        Broker["Message broker or queue"]
        GatewayNode["API gateway or proxy"]
        WebhookReceiver["Webhook or callback route"]
        ContractDoc["OpenAPI or AsyncAPI document"]
    end
    Driver -->|"starts process"| Shell
    Shell --> BindNode
    BindNode -->|"bind succeeds"| ReadyNode
    ReadyNode -->|"one line signals ready"| Probe
    Probe -->|"request on loopback"| Stack
    Stack -->|"accepted connection"| HandlerNode
    HandlerNode -->|"200 text/plain, 14 bytes"| Stack
    Stack -->|"response"| Assert
    BindNode -->|"bind fails, exit 1"| Shell
    RemotePeer -.->|"refused, curl exit 7"| Stack
    TlsPeer -.->|"handshake refused, exit 35"| Stack
    HandlerNode -.->|"initiates nothing"| OutboundCall
    HandlerNode -.->|"publishes nothing"| Broker
    Probe -.->|"dials direct, no hop"| GatewayNode
    HandlerNode -.->|"no route to register"| WebhookReceiver
    Assert -.->|"asserts from specification"| ContractDoc
```

**Figure 6.3-4 — Integration flow.** The launch, request and assertion loop is the complete integration path; traffic from beyond loopback is refused, and the five integration elements a distributed system would supply are dashed as absent.

```mermaid
sequenceDiagram
    autonumber
    participant H as Harness driver
    participant S as Launching shell
    participant P as Node.js process
    participant L as Listener 127.0.0.1:3000
    H->>S: node server.js (or npm start)
    S->>P: spawn process, inherit stdout and stderr
    P->>P: require('http'), evaluate hostname and port literals
    P->>L: listen(3000, '127.0.0.1')
    alt Bind succeeds
        L-->>P: listening callback fires
        P-->>S: "Server running at http://127.0.0.1:3000/"
        S-->>H: readiness line observed
        H->>L: probe request (any method, any path)
        L-->>H: 200 OK, Content-Type text/plain, 14 bytes
        H->>H: assert status, content type and body
        H->>L: further probes on the same or a new socket
        L-->>H: identical response every time
    else Port 3000 already held
        L-->>P: unhandled error event, EADDRINUSE errno -98
        P-->>S: stack trace on stderr, exit code 1
        Note over H: No readiness line, operator frees port 3000 and relaunches
    end
```

**Figure 6.3-5 — Key integration sequence: launch, readiness and probe.** The success branch is the normal path; the failure branch is the only startup failure the system produces, and recovery belongs to the operator rather than to the process.

| Figure | Diagram class | What it establishes | Owning sub-section |
|---|---|---|---|
| 6.3-1 | API architecture | Request path is parser plus one handler; five governance layers absent | §6.3.2.1 |
| 6.3-2 | Sequence, canonical exchange | The single integration flow, with the checks that never run | §6.3.2.1 |
| 6.3-3 | Message flow | Every request is served or parser-rejected; five pipeline stages absent | §6.3.3.5 |
| 6.3-4 | Integration flow | Complete launch, request and assertion loop across the host boundary | §6.3.5 |
| 6.3-5 | Sequence, startup and probe | Readiness discovery and the single startup failure branch | §6.3.5 |


### 6.3.6 Integration Risks and Constraints

Every constraint below follows from a property already documented, and each is stated as guidance rather than as a defect: the fixture's narrow contract is the feature that makes it usable as an integration oracle [README.md:1-2]. The risks are the ones an integrator inherits when it treats this process as anything other than a loopback-served constant.

| Constraint | Risk if ignored | Guidance for the integrating harness |
|---|---|---|
| Listener bound to `127.0.0.1:3000` only [server.js:3-4], [server.js:12] | A caller on another host, container or pod cannot connect (`curl` exit `7`); a gateway cannot reach it either | Run the probe on the same host and network namespace as the process; do not plan for cross-host access |
| Port and address are literals, not configuration [server.js:3-4] | `PORT`/`HOST` overrides and CLI arguments have no effect (§2.4.1); a busy port aborts startup with exit `1` | Reserve port `3000` before launch, free it before relaunch, and start exactly one instance per host |
| No authentication or authorization [server.js:6-10]; §6.3.2.2, §6.3.2.3 | Any local process is served in full; exposing the port beyond loopback would publish an unauthenticated, unencrypted endpoint | Treat the host as the trust boundary; never bind or forward the port to a shared interface |
| No TLS (handshake refused) | A client that assumes HTTPS fails before any request is parsed (`curl` exit `35`) | Configure the client for plain HTTP explicitly; do not add a TLS-expecting proxy |
| No CORS support (no `Access-Control-Allow-*` on an `OPTIONS` preflight) | A browser cross-origin call cannot read the response | Issue probes from a non-browser client, or same-origin, or behind a proxy that adds the headers |
| No rate limiting or quota state (§6.3.2.4) | Nothing protects the endpoint if it is ever exposed; conversely 200 sequential requests all returned `200`, so load testing needs no backoff | Do not expect `429`; bound your own concurrency to the host's descriptor limit |
| Runtime-supplied headers are version-dependent (assumption A-04, §2.4.6) | Asserting the full header set fails across Node.js versions | Assert status `200`, `Content-Type: text/plain` and the 14-byte body only |
| No versioning or schema (§6.3.2.5, §6.3.2.6) | There is nothing to pin beyond the commit and no contract document to diff | Pin the commit (`5313c12`) and treat this specification as the reference of record |
| Request content is ignored [server.js:6-10] | A harness that expects routing, verbs or validation to be exercised will find no such behaviour to test | Use the fixture to verify connectivity, framing and harness plumbing, not application semantics |
| No supervisor, health endpoint or restart policy (§6.1.4.2, §6.1.4.4) | A terminated process stays down; a probe to any path returns `200` and cannot distinguish health states | Detect failure via connection refusal, relaunch yourself, and wait for the readiness line before probing |
| No error observability (one stdout line at startup) | A rejected request leaves no server-side trace [server.js:13] | Capture the caller's own response and exit codes as the evidence of record |
| No outbound capability of any kind (§6.3.4.1) | No dependency failure mode exists, but also no way to forward, notify or enrich | Keep every integration responsibility — retry, logging, assertions — on the harness side |

**What would make these areas applicable.** Four changes, each a source or infrastructure edit the README forbids [README.md:2], would convert a documented absence into a required design. Binding to a non-loopback address would make authentication, authorization, TLS and rate limiting mandatory. Declaring a `start` script plus a supervisor would make readiness and liveness contracts necessary. Adding a third-party package would create the dependency-audit and version-pinning surface §3.3 and §3.4 currently record as empty. Introducing a second component — a datastore or a downstream service — would make message processing, retries and circuit breaking relevant. None of the four exists today, which is why §6.3.1's verdict holds rather than being deferred.

**Residual risk accepted.** The single integration risk the repository cannot mitigate is that its contract is only as stable as the runtime beneath it: Node.js version, parser limits and default headers come from the platform and are not pinned by `engines` [package.json:1-11]. Because the application-produced bytes are literals, that risk is bounded to observability of framing headers and rejection codes, and it is why assumption A-04 tells a harness to assert the minimum.


### 6.3.7 References

- `server.js` — the entire runtime and the source of every contract stated here: the core `http` import (line 1), the `127.0.0.1`/`3000` literals (lines 3-4), the inline handler that sets `200`, `Content-Type: text/plain` and the 14-byte body while ignoring `req` (lines 6-10), the listener (line 12) and the readiness line (line 13). Establishes the absence of routing, authentication, authorization, rate limiting, versioning, streaming, batching, retry and any outbound call.
- `package.json` — npm manifest: identity and `version: 1.0.0` (lines 2-3), the stale `main: "index.js"` entry point (line 5), the placeholder `test` script (lines 6-8) and the absence of `dependencies`, `devDependencies` and `engines` (lines 1-11). Establishes zero third-party dependencies and an unpinned runtime.
- `package-lock.json` — `lockfileVersion: 3` with a single root `""` package entry and no resolved packages, integrity hashes or `node_modules` keys (lines 6-12). Establishes that no message-queue, SDK or HTTP-client package can be loaded.
- `README.md` — the two-line fixture notice identifying the project as a backprop integration fixture that must not be modified (lines 1-2). Establishes the integration role and the constraint that makes every absence a fixed property rather than pending work.
- Repository root `` — complete inventory of four tracked files and no sub-folders, establishing the absence of OpenAPI/AsyncAPI documents, gateway or proxy configuration, broker configuration, Dockerfiles, orchestrator manifests and CI pipelines.
- Cross-referenced specification sections: §1.1.2 (fixture role), §2.4.1 (`PORT`/`HOST` overrides ineffective), §2.4.2 (15,875 req/s, 0.063 ms mean latency), §2.4.4 (loopback bind as sole access control), §2.4.6 (assumption A-04 on runtime-variable headers), §3.3 and §3.4 (empty dependency and third-party service surfaces), §3.6.3 and §3.6.5 (no containerization or CI/CD; manual runtime model), §5.1.1 (interfaces I-1 to I-5), §5.1.4 (the four external integration entities), §5.4.5 (no SLA, availability or latency target), §6.1.2.4 through §6.1.2.6 and §6.1.4 (absent load balancing, circuit breaking, retry, supervision and failover).
- No external web sources were used. Every statement rests on the four repository files above and on runtime probes executed against the checkout with Node.js v22.23.5 and npm 11.21.3: `GET`/`POST`/`HEAD`/`OPTIONS`/`TRACE` requests, HTTP/1.0 framing, an `Authorization: Bearer` header, a 200-request burst with no `429`, a malformed request line and a missing `Host` (both `400`), a 17,000-byte header block (`431`), a TLS handshake attempt (refused), an off-loopback connection (refused) and a second instance (`EADDRINUSE`, exit `1`).


## 6.4 Security Architecture

### 6.4.1 Applicability Determination and Security Posture

**Detailed Security Architecture is not applicable for this system.**

The repository contains no authentication framework, no authorization model, no cryptographic operation and no protected data. Its complete runtime is fourteen lines of CommonJS that answer every request on a loopback socket with a fixed literal, and its entire trust model is one line of code: `const hostname = '127.0.0.1';` [server.js:1-14]. A search of every file in the checkout for authentication, session, token, cryptographic, TLS, secret, role, permission, audit and security-header vocabulary returns one match — the string `author` in the manifest [package.json:9] — confirming that nothing of the kind exists. The remainder of this section therefore records, against each required area, what the code actually does, the control that stands in place of the missing mechanism, and the evidence that establishes the absence. Section 5.4.4 reaches the same conclusion at cross-cutting level, §3.4 from the third-party-service side and §6.2.4 from the data-lifecycle side.

**Why the security architecture area does not apply.** Five criteria settle the question, each checkable in the checkout rather than inferred.

| Applicability criterion | Finding in this repository | Evidence |
|---|---|---|
| A principal to authenticate | None. No credential, certificate, API key or `Authorization` header is ever read; `req` is never dereferenced | [server.js:6-10]; a request carrying `Authorization: Bearer x` and `Cookie: sid=1` received the same `200` and 14-byte body as a bare request |
| A protected resource or operation | None. One operation exists — emit a constant — and it is served identically to every caller | [server.js:7-9]; `HEAD`, `OPTIONS`, `TRACE`, `DELETE` on `/secret/path` all returned `200` |
| Data at rest to encrypt or mask | None. `fs` is never imported and no store client exists, so the process writes nothing | [server.js:1]; zero packages resolved [package-lock.json:6-12] |
| A secret or key to manage | None. No `process.env`, `process.argv` or file read occurs, so no configuration can be injected at runtime | no `process.*` or `fs` reference in [server.js:1-14] |
| A trust boundary inside the software | None. The only boundary is the socket, enforced by the operating system before application code runs | [server.js:3], [server.js:12]; off-host connection refused (`curl` exit `7`) |

**The one control that does exist.** Reachability is the entire access-control mechanism, and it is a bind argument rather than a policy. The listener attaches to the IPv4 literal `127.0.0.1` on port `3000`, so the kernel refuses every off-host connection and the process never sees such a request [server.js:3-4], [server.js:12]. The control was verified in three directions: a connection to the host's non-loopback address was refused (`curl` exit `7`), a connection to `[::1]` was refused because no IPv6 listener exists, and a second instance on the same host failed with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` and exit code `1`.

**Standard security practices followed instead of a security architecture.** Each practice below is a property of the code as written or of the surrounding platform, and each is stated with the fact that establishes it.

| Standard practice | How it is satisfied here | Evidence |
|---|---|---|
| Network-level isolation instead of authentication | Loopback-only bind; all local processes are equally trusted, all remote hosts are refused at the TCP layer | [server.js:3], [server.js:12]; `curl` exit `7` off-host and on `[::1]` |
| Least capability | The process requires one core module, opens one listening socket, makes no outbound connection and opens no file; its full authority is to write 14 bytes | [server.js:1-14]; `fetch`, `https`, `tls`, `net.`, `dns.` and `child_process` appear in no tracked file |
| Zero supply-chain surface | No dependency is declared, locked or installed, so no third-party package can introduce a vulnerability | [package.json:1-11], [package-lock.json:6-12]; `npm ls --all` reports an empty tree |
| Data minimisation by construction | No request value is read, so nothing can be captured, logged, echoed or retained | [server.js:6-10]; 2,000 requests produced no stdout beyond the readiness line (§2.4.2) |
| No secret material to protect | No credential, key, certificate or endpoint is stored or read; there is no `.env` file, key store or configuration file in the tree | root inventory; no `process.env` reference in [server.js:1-14] |
| Defence in depth supplied by the platform | File-system permissions on the checkout, OS process isolation and the host's own access control are the layers beneath the bind — the repository neither weakens nor duplicates them | [README.md:2]; [server.js:1-14] |
| Immutable, reviewable artifact | Four tracked files at commit `5313c12`; the whole security-relevant surface is fourteen lines a reviewer can read in full | [server.js:1-14]; `git ls-files` |

**Posture and residual risk.** The system's exposure reduces to one question: what can a local process obtain by connecting? The answer is the 14-byte constant the fixture publishes by design [server.js:9]. No identity, record or side effect is reachable, so the residual risk is confined to the host and to the fixture's own availability — an unprivileged local process could exhaust the single listening socket or hold port `3000` against the real consumer, and nothing in the application detects or limits that, because no rate limit, connection cap, timeout override or error handler exists [server.js:1-14].

| Residual risk | Why it is bounded | Evidence |
|---|---|---|
| Unauthorised remote access to the endpoint | Impossible without a source change to the bind address; the kernel refuses off-host connections | [server.js:3]; `curl` exit `7` |
| Disclosure of sensitive data through the service | No sensitive data reaches the process; the only response byte sequence is a source literal | [server.js:9]; `req` unread [server.js:6-10] |
| Local denial of service or port contention | Real and unbounded: any local process may connect freely, and a second bind fails outright with `EADDRINUSE` | [server.js:12]; observed exit `1` |
| Tampering with the artifact | Governed by version control and host file permissions, not by code; the README records that the checkout must not be modified | [README.md:2]; `git status` clean |
| Supply-chain compromise | No dependency, lockfile entry, install script or build step could be compromised | [package-lock.json:6-12]; `npm ls --all` empty |

**What would make this section applicable.** The area becomes applicable the moment the process acquires anything worth protecting: a read of `req` (which would admit input-derived behaviour), a second route (which would create a resource to authorize), a TLS context, a credential or cookie, a datastore, or a log sink. Each requires a source change to `server.js`, which the repository notice forbids ("Do not touch!") [README.md:2], so the absence is an architectural property of the fixture rather than a gap awaiting implementation.


### 6.4.2 Authentication Framework

No authentication stage exists between the socket and the handler. A request is framed by the runtime's HTTP parser, handed to a handler that never dereferences `req`, and answered with a constant [server.js:6-10]. There is therefore no identity to manage, no factor to challenge, no session to keep and no token to validate; the five areas below record each absence with the probe that establishes it.

| Authentication area | As built | Standing in its place | Evidence |
|---|---|---|---|
| Identity management | No subject concept; no credential is solicited or read | Network position: any local process is admitted identically | [server.js:6-10]; `Authorization` and `Cookie` request headers had no effect |
| Multi-factor authentication | No factor of any kind | None; the bind address is the sole gate | [server.js:3], [server.js:12] |
| Session management | Stateless per request; no cookie, store, expiry or identifier | Every request is self-contained | [server.js:7-9]; response carried no `Set-Cookie` |
| Token handling | No token parsed, validated, refreshed or issued | None | `Authorization: Bearer x` returned `200` with the unchanged body |
| Password policies | No credential store, no hash, no comparison, no rotation | None | No `crypto`, `password`, `hash` or `salt` reference in any file |

#### 6.4.2.1 Identity Management

The system has no concept of a principal. A principal requires a name that the software can resolve to a set of rights; here nothing in the request is inspected, so every caller is the same anonymous agent [server.js:6-10]. The process holds no user record, no directory client, no identity provider integration and no identifier of its own beyond the two address constants [server.js:3-4].

| Identity element | Present | Evidence |
|---|---|---|
| User, account or service identity | No | No user model, table, file or in-memory structure exists [server.js:1-14] |
| Credential intake (header, body, certificate, query) | No | `req` never dereferenced; a request with `Authorization` and `Cookie` headers was served unchanged |
| Identity provider or directory integration | No | No outbound connection is possible or attempted (§3.4.2) |
| Caller identity recorded anywhere | No | No per-request output; stdout holds one readiness line [server.js:13] |

The nearest thing to an identity assertion is the source address of the TCP connection, and the application never reads it — the bind to `127.0.0.1` guarantees that every such address is the loopback address [server.js:3]. Identity is therefore delegated wholly to the host: whoever can run a process on the machine can call the service.

#### 6.4.2.2 Multi-Factor Authentication

No authentication factor is requested, so no second factor exists. There is no password prompt, no one-time code, no push approval, no hardware key, no client certificate request and no step-up path anywhere in the tree [server.js:1-14]. The single result of any connection attempt is a `200` with a 14-byte body, whether or not the caller presents a credential.

| MFA element | Present | Evidence |
|---|---|---|
| Knowledge factor (password, PIN) | No | No credential field or comparison exists [server.js:6-10] |
| Possession factor (OTP, hardware key, device) | No | No challenge, nonce or verification endpoint exists |
| Inherence factor (biometric) | No | No such integration exists; no outbound call is possible |
| Mutual authentication (client certificate, mTLS) | No | The listener is plaintext; no `tls` context is created and a TLS handshake fails with OpenSSL `wrong version number` |

The compensating property is that there is no privileged outcome to gate. A caller who fails every conceivable factor check obtains exactly the constant the fixture publishes, so MFA could add no protection that the absence of sensitive function does not already supply.

#### 6.4.2.3 Session Management

Every request is complete on its own, and nothing about it survives. No session identifier is created, no cookie is set, no server-side session store exists and no expiry or idle timeout is tracked [server.js:7-9]. Two consequences follow directly: a caller cannot be logged in or out, and there is no session state to hijack, fixate or replay.

| Session element | Present | Evidence |
|---|---|---|
| Session creation and identifier | No | Handler sets one header only, `Content-Type` [server.js:8]; observed response carried no `Set-Cookie` |
| Session store (memory, file, cache, database) | No | No store client or in-memory map exists [server.js:1-14] |
| Expiry, idle timeout or rotation | No | No clock, timer or counter is used in the request path |
| Session termination (logout) | No | No state to discard; termination is process exit |

Connection reuse is the one persistent behaviour, and it is transport-level rather than a session: the runtime keeps HTTP/1.1 connections alive by default, observed as `Connection: keep-alive` and `Keep-Alive: timeout=5`, with three requests served over one socket. That reuse carries no identity and grants nothing — a new socket receives the identical response — so it introduces no session-fixation surface.

#### 6.4.2.4 Token Handling

No token of any type is read, validated, refreshed or issued: not a bearer token, JWT, opaque session token, API key, signed request or CSRF token. The handler does not inspect headers at all, so a request presenting `Authorization: Bearer x` was answered with `200`, `Content-Type: text/plain` and the standard 14-byte body — indistinguishable from a request presenting nothing.

| Token element | Present | Evidence |
|---|---|---|
| Token issuance (JWT, opaque, API key) | No | Response emits no token and no `Set-Cookie`; headers are four runtime defaults plus one application header |
| Token validation (signature, expiry, audience) | No | No `crypto`, `hmac`, `sign` or `jwt` reference in any file; no library to perform it |
| Token storage or caching | No | No state is retained between requests [server.js:6-10] |
| Token revocation or rotation | No | No token exists to revoke; no key material exists to rotate (§6.4.4.2) |

The absence removes whole classes of defect — no signature-verification bug, no algorithm-confusion path, no expiry bypass, no token leakage into logs — because no code path parses a token [server.js:1-14].

#### 6.4.2.5 Password Policies

There is no password, no credential store and therefore no policy governing one. No password is accepted, hashed, compared, reset or expired; no complexity rule, length minimum, breach-list check, lockout threshold or rotation interval exists anywhere in the repository [server.js:1-14]. The manifest's `author` field is the only occurrence of the letters `pass`-adjacent vocabulary in the tree, and it is metadata consumed by the npm CLI, not by the process [package.json:9].

| Password policy element | Present | Evidence |
|---|---|---|
| Credential storage (hash, salt, KDF parameters) | No | No credential value exists; no `crypto` or hashing reference in any file |
| Complexity, length or breach-list rules | No | No validation code of any kind exists [server.js:6-10] |
| Lockout, throttling or attempt counting | No | No counter or rate limit exists in the request path |
| Rotation, reset or expiry procedure | No | No account lifecycle exists (§6.4.2.1) |

A password policy would have no subject here, and stating one would misrepresent the system: the service authenticates nothing, so the absence of a policy is consistent with the absence of credentials rather than a control omission inside an implemented login flow.


### 6.4.3 Authorization System

No authorization decision is made anywhere in the request path. The handler performs three unconditional statements — set status `200`, set `Content-Type`, write a literal body — with no branch, comparison or lookup that could depend on a caller, a resource or a policy [server.js:6-10]. Authority is granted by network position alone: if the connection reaches the socket, the operation is permitted.

| Authorization area | As built | Authority that stands in its place | Evidence |
|---|---|---|---|
| Role-based access control | No role, group, scope or claim | None; all callers are equivalent | [server.js:6-10]; no role vocabulary in any file |
| Permission management | No permission set, grant, revocation or administration surface | None | no administrative route exists; every path returns the same `200` |
| Resource authorization | One operation over zero protected resources | None needed: the served value is public by design | [server.js:9] |
| Policy enforcement points | One, at the socket bind, enforced by the kernel | The `127.0.0.1` bind | [server.js:3], [server.js:12] |
| Audit logging | None; no access record of any kind | None | one readiness line per process lifetime [server.js:13] |

#### 6.4.3.1 Role-Based Access Control

No role model exists. There is no role definition, no role assignment, no role hierarchy, no scope or tenancy boundary and no notion of privilege level; the software cannot distinguish one caller from another because it inspects no part of the request [server.js:6-10]. The complete set of "roles" the system recognises has one anonymous member with one permission: receive the constant greeting.

| RBAC element | Present | Evidence |
|---|---|---|
| Role, group or scope definitions | No | No such structure in any file; no configuration file exists in the tree |
| Role assignment or mapping to a principal | No | No principal exists to assign a role to (§6.4.2.1) |
| Privilege hierarchy or separation of duties | No | A single operation with one outcome for every caller [server.js:7-9] |
| Administrative or superuser role | No | No administrative interface, route or command exists [server.js:1-14] |

#### 6.4.3.2 Permission Management

No permission is defined, granted, denied or revoked, and no interface exists through which one could be administered. There is no permission table, policy file, ACL, capability list or environment-driven switch; the manifest declares no configuration surface and the code reads no environment variable [package.json:1-11], [server.js:1-14]. The consequence is that a consumer cannot widen or narrow access at all: the only lever is the bind address, and changing it requires editing the source [server.js:3].

| Permission element | Present | Evidence |
|---|---|---|
| Permission catalog or policy document | No | No policy file, YAML, JSON or code structure defines one |
| Grant, deny or revoke operation | No | No mutation path exists; the process holds no mutable state |
| Administrative interface or CLI | No | No route beyond the catch-all handler; `npm test` is the placeholder that exits `1` [package.json:7] |
| Runtime configuration of access | No | `process.env` and `process.argv` are never consulted in [server.js:1-14] |

#### 6.4.3.3 Resource Authorization

The system exposes exactly one resource — the fixed response — and it protects nothing. There is no path-based, method-based, object-level or field-level authorization, because paths and methods are not examined: `GET /`, `POST /admin/x`, `DELETE /secret/path`, `TRACE`, `OPTIONS` and `HEAD` all returned `200` with an identical 14-byte body [server.js:6-10].

| Resource-authorization dimension | As built | Evidence |
|---|---|---|
| Path or route scoping | None; every path is answered identically | `POST /admin/x` returned `200` with the standard body |
| Method scoping | None; `TRACE`, `OPTIONS`, `HEAD`, `DELETE` all returned `200` | observed for each method |
| Object-level or row-level filtering | Not applicable; no object, record or store exists (§6.2.2.1) | [server.js:1-14]; no store client |
| Field-level or column masking on output | Not applicable; output is one public literal | [server.js:9] |

Because the only resource is a compile-time literal, there is no data whose disclosure an authorization check could prevent. A caller who bypasses every conceivable control obtains `Hello, World!\n` — the same bytes the source publishes [server.js:9].

#### 6.4.3.4 Policy Enforcement Points

One enforcement point exists, and it is below the application: the kernel's refusal to deliver off-host traffic to a socket bound to `127.0.0.1`. Everything above it is unconditionally permissive.

| Candidate enforcement point | Present | Layer and effect | Evidence |
|---|---|---|---|
| Network admission (loopback bind) | Yes | Kernel TCP layer; off-host connections refused before application code runs | [server.js:3], [server.js:12]; off-host `curl` exit `7`, `[::1]` exit `7` |
| HTTP request filter (auth middleware, guard) | No | No middleware, router or interceptor exists; the runtime parser rejects only malformed frames with `400` | [server.js:6-10]; observed `400 Bad Request` before the handler ran |
| Handler-level authorization check | No | Handler has no branch, so no decision can be enforced | [server.js:7-9] |
| Data-access or output filter | No | No data access occurs and output is a literal | [server.js:9] |

The single-point structure is the section's most important consequence: exposing the listener to a broader network would not weaken an existing filter, it would remove the only one. Transport security, identity, rate limiting and audit would all have to be introduced together, which makes such a change an architectural redesign rather than a configuration edit (§5.4.4).

#### 6.4.3.5 Audit Logging

No audit record is produced. There is one output statement in the entire process — the startup readiness line — and it writes only the two constants the code chose, `127.0.0.1` and `3000`, so no request, no caller and no outcome can appear in a log [server.js:13]. Nothing records who connected, which path was requested, what status was returned or when any of it happened.

| Audit element | Present | What exists instead | Evidence |
|---|---|---|---|
| Access log per request | No | Nothing; 2,000 requests produced no additional stdout (§2.4.2, §5.4.2) | [server.js:6-10], [server.js:13] |
| Identity or source-address record | No | The listener is loopback-only, so every source is the same host | [server.js:3] |
| Authorization decision record (allow/deny) | No | No decision is taken, so none can be recorded | [server.js:7-9] |
| Tamper-evident or append-only store, retention policy | No | None; the readiness line's retention belongs to whichever shell captured it | [server.js:13] |

Two properties soften the absence. First, the process cannot leak request content into a log because it never reads request content, which removes the classic audit-log privacy problem rather than solving it. Second, the audit question a reviewer actually asks of a fixture — what could this process do with data? — is answerable by reading fourteen lines, so the source itself serves as the reviewable record [server.js:1-14].


### 6.4.4 Data Protection

The system protects nothing because it holds nothing. No data is collected, stored, masked, encrypted or transmitted to another system; the only bytes it emits are a 14-byte source literal and one startup line [server.js:9], [server.js:13]. The protection areas below therefore record the absence of each mechanism, the property that makes the absence tolerable, and the point at which it would stop being tolerable.

| Data-protection area | As built | What bounds the exposure | Evidence |
|---|---|---|---|
| Encryption standards | None in use; no cryptographic module is loaded | No confidential data exists to encrypt, at rest or in transit | [server.js:1]; no `crypto`, `tls` or `https` reference in any file |
| Key management | No key, certificate, secret or secret-store integration | Nothing to protect with a key; no configuration can be injected | no `process.env` reference in [server.js:1-14] |
| Data masking | No masking, redaction or tokenisation | Request data is never read, so none can be exposed | [server.js:6-10] |
| Secure communication | Plain HTTP/1.1 over loopback; no TLS, no HSTS | Traffic never leaves the host, so it crosses no untrusted medium | [server.js:1], [server.js:3]; TLS handshake to the port fails |
| Compliance controls | None asserted; no regulated data is processed | No personal, financial or health data enters the process | [server.js:6-10]; no store or log sink |

#### 6.4.4.1 Encryption Standards

No encryption algorithm, mode, key length or library is used, referenced or configured. The process loads one module, `http`, and never calls a cryptographic function [server.js:1-14]. There is no data at rest to encrypt — the process opens no file and writes no record — and no data in transit that crosses an untrusted boundary, because the listener is reachable only through the loopback interface [server.js:3], [server.js:12].

| Asset class | Protection as built | Basis | Evidence |
|---|---|---|---|
| Data in transit (off-host) | Not applicable — no off-host path exists | Kernel refuses non-loopback delivery | [server.js:3]; off-host `curl` exit `7` |
| Data in transit (on-host) | None — plaintext HTTP/1.1 on loopback | The loopback path does not leave the machine | [server.js:1], [server.js:12]; observed plaintext response |
| Data at rest (application) | Not applicable — nothing is written | `fs` never imported | [server.js:1]; no file created by request handling |
| Data at rest (source artifact) | None by the code; delegated to host file permissions and version control | The checkout is the only durable artifact | [README.md:2]; `git ls-files` |

If encryption were required, the choice would not be a parameter change: `http.createServer` would have to become `https.createServer` with a certificate and key that the repository does not contain and cannot load, since it reads no file and no environment variable [server.js:1-14].

#### 6.4.4.2 Key Management

There is no key material of any kind: no TLS private key or certificate, no signing key, no HMAC secret, no API credential, no database password and no encryption key. Consequently there is no key store, no envelope or derivation scheme, no rotation interval, no revocation procedure and no custody arrangement [server.js:1-14]. The process cannot even receive a secret at runtime, because it consults neither `process.env` nor `process.argv` and opens no configuration file — a property recorded in §2.4.1 and §3.4.2 as the reason address and port cannot be overridden.

| Key-material class | Present | Evidence |
|---|---|---|
| TLS certificate and private key | No | Listener is plaintext; TLS handshake fails with OpenSSL `wrong version number` |
| Signing, HMAC or encryption secret | No | No `crypto` call and no key file in the tree |
| Credential for any external system | No | No outbound connection exists (§3.4.1) |
| Secret injection or rotation mechanism | No | No environment, argument or file read in [server.js:1-14]; no `.env`, vault client or KMS SDK present |

The absence is total, which means there is no leakage path to manage, no rotation calendar to honour and no custody evidence to produce — but equally no mechanism to add one without introducing configuration loading that the fixture deliberately lacks.

#### 6.4.4.3 Data Masking Rules

No masking rule exists because no value ever reaches a place where masking would apply. The handler neither reads the request nor writes a log, so there is no field to redact in an output, no record to pseudonymise in a store and no column to mask in a report [server.js:6-10], [server.js:13]. The single string the process emits on stdout is `Server running at http://127.0.0.1:3000/`, built entirely from the two literals the code itself declares [server.js:3-4], [server.js:13].

| Masking target | Present | Evidence |
|---|---|---|
| Request fields reflected in output | None — `req` is never dereferenced | [server.js:6-10]; identical response for any headers, path or method |
| Personal data in logs or traces | None — one startup line, no per-request output | [server.js:13]; 2,000 requests added no output (§2.4.2) |
| Sensitive data in error responses | None — the handler cannot fail, and parser rejections are runtime-generated (`400`, `431`) with no echo of input | observed `400 Bad Request` with `Connection: close` |
| Secrets in diagnostics | None — no secret exists to appear in a stack trace | [server.js:1-14] |

Data minimisation therefore substitutes for masking: the system is compliant in the strictest sense — nothing collected, nothing exposed — rather than compliant by applying redaction to data it holds.

#### 6.4.4.4 Secure Communication

Communication is plaintext HTTP/1.1 over the IPv4 loopback interface. There is no TLS termination, no certificate, no proxy or sidecar in front of the listener, no HSTS or transport-security header, and no client-authentication handshake; a TLS handshake directed at port `3000` fails outright with OpenSSL `wrong version number`, confirming that the socket speaks HTTP only [server.js:1-14].

| Communication path | Protection | Evidence |
|---|---|---|
| Client to listener, same host | Transport isolation only: the kernel delivers traffic only through the loopback interface | [server.js:3], [server.js:12]; off-host and `[::1]` connections refused |
| Client to listener, off host | Not possible; the bind address prevents it rather than encrypting it | off-host `curl` exit `7` |
| Listener to any downstream system | Not applicable; the process initiates no connection | no outbound facility in [server.js:1-14] |
| Application security headers | None emitted: no HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options` or `Cache-Control` | [server.js:8]; observed response carried only `Content-Type`, `Date`, `Connection`, `Keep-Alive`, `Content-Length` |

The absent headers are coherent rather than negligent: the response is `text/plain`, so there is no markup, script, frame or download to protect, and the fixture has no browser-facing role [server.js:8-9]. The practical guidance for a consumer is to keep the listener on loopback and to treat any request for cross-host access as a redesign, since neither TLS nor identity exists to be configured (§5.4.4).

#### 6.4.4.5 Compliance Controls

No compliance framework is implemented, claimed or required, because no regulated data enters the process. There is no personal data, financial instrument data, health data or authentication secret — the handler reads nothing from the request and returns a constant — so the data-protection obligations those regimes impose have no subject in this system [server.js:6-10].

| Regime or obligation | Applicability here | Basis |
|---|---|---|
| GDPR / UK GDPR and similar privacy law | Not triggered — no personal data is collected, stored or transferred | `req` unread, no log sink, no store [server.js:6-10], [server.js:13] |
| PCI DSS, HIPAA, financial-record rules | Not triggered — no cardholder, health or financial data exists in the system | no data model, no store, no input path (§6.2.2.1) |
| SOC 2 / ISO 27001 style control attestation | Not applicable — no control environment, monitoring or audit trail exists to attest | §5.4.1, §6.4.3.5 |
| Open-source licence obligations | MIT for the project itself; no third-party code is bundled, so no attribution or copyleft obligation attaches | [package.json:10]; zero packages locked [package-lock.json:6-12] |

Two repository-level obligations do bite, and both are procedural: the README's instruction that the checkout must not be modified ("Do not touch!") is the change-control rule for the artifact [README.md:2], and the manifest's MIT licence means redistributions must carry the copyright and permission notice [package.json:10]. Beyond those, the verifiable compliance evidence for this system is the source itself — four tracked files at commit `5313c12`, of which the security-relevant surface is fourteen lines — plus the absence sweeps and wire probes recorded in §6.4.8.


### 6.4.5 Authentication Flow Diagram

The authentication flow is a request path with the authentication stage removed. What remains is the kernel's loopback admission check and the handler's unconditional reply; the request never reaches a step that could ask who is calling [server.js:6-10]. The diagram draws the as-built path and marks, as dashed nodes, the four stages an authenticated service would occupy.

```mermaid
flowchart TD
    subgraph CallerSide["Local caller"]
        Harness["Integration harness, curl or any local process"]
    end
    subgraph ProcSide["Node.js process — no authentication stage"]
        Accept["TCP accept on 127.0.0.1:3000<br/>server.js line 12"]
        Parser["HTTP parser frames the request<br/>runtime, not application code"]
        NoIdentity["No identity established<br/>req never dereferenced<br/>server.js lines 6-10"]
        Handler["Handler writes status 200,<br/>Content-Type text/plain, 14-byte literal<br/>server.js lines 7-9"]
        Ready["Readiness line on stdout<br/>server.js line 13"]
    end
    subgraph AbsentAuth["Stages not implemented"]
        Credential["Credential submission<br/>no password, key or certificate requested"]
        SecondFactor["Second factor<br/>no challenge issued"]
        Verify["Credential verification<br/>nothing compared or hashed"]
        Session["Session or token issuance<br/>no Set-Cookie, no token"]
    end
    Harness -->|"plain HTTP/1.1 over loopback"| Accept
    Accept --> Parser
    Parser --> NoIdentity
    NoIdentity -->|"every caller admitted identically"| Handler
    Handler -->|"200 text/plain, 14 bytes"| Harness
    Accept -->|"once, on successful bind"| Ready
    NoIdentity -.->|"never asks for one"| Credential
    NoIdentity -.->|"never escalates"| SecondFactor
    NoIdentity -.->|"nothing to verify"| Verify
    Handler -.->|"never establishes state"| Session
```

**Figure 6.4-1 — As-built authentication flow.** The solid path is the only path that executes: accept, frame, answer, with no branch that could depend on a caller. The dashed nodes mark the four authentication stages the repository does not implement. Evidence for each step: the bind and its loopback address [server.js:3], [server.js:12]; the request object that is never read [server.js:6-10]; the constant status, header and body [server.js:7-9]; the single stdout line [server.js:13]. Verification that the flow has no identity branch: a request carrying `Authorization: Bearer x` and `Cookie: sid=1` received the same `200` and the same 14 bytes as a bare `GET /`.

Three properties of this flow follow from the diagram. First, the successful path contains no cycle and no retry, because there is no failure branch to return to — a rejected connection is refused by the kernel before the process is involved. Second, the runtime parser is the only component that can decline a request, and it declines only malformed frames, answering `400 Bad Request` with `Connection: close` before the handler runs. Third, because nothing is issued at the end of the flow, there is no artefact for a later request to present — every request traverses the same path from the start.


### 6.4.6 Authorization Flow Diagram

The authorization flow contains exactly one decision — whether the kernel delivers the connection — and one outcome, which is implicit allow. No policy is consulted, no principal is evaluated and no decision is recorded, so the flow is the same for every request that reaches the socket [server.js:6-10].

```mermaid
flowchart TD
    Connect["Local process connects to 127.0.0.1:3000"] --> Admission{"Kernel admits the connection?"}
    Admission -->|"source not loopback, or no listener"| Refused["TCP connection refused<br/>curl exit 7, application never runs"]
    Admission -->|"loopback source"| Frame{"Runtime parser accepts frame?"}
    Frame -->|"malformed or oversized"| Rejected["400 Bad Request or 431<br/>Connection close, handler never runs"]
    Frame -->|"valid"| Attributes["Method, path, headers and body available<br/>but never read"]
    Attributes --> Decision{"Policy decision requested?"}
    Decision -->|"no policy engine, no principal, no resource model"| Allow["Implicit allow<br/>status 200, Content-Type text/plain, 14 bytes"]
    Allow --> NoAudit["No access record written<br/>stdout unchanged"]
    NoAudit --> Deliver["Response returned to the caller"]
    Refused --> Alive["Process keeps serving"]
    Rejected --> Alive
    Deliver --> Alive
    Alive --> Idle["No state retained between requests"]
```

**Figure 6.4-2 — As-built authorization flow.** Both failure branches belong to the platform rather than the application: the refusal is the kernel's, and the `400`/`431` responses are the HTTP parser's [server.js:12]; the handler itself contains no conditional, so the only application outcome is the implicit allow at [server.js:7-9]. Observed outcomes: an off-host connection returned `curl` exit `7`, a malformed request line returned `HTTP/1.1 400 Bad Request` with `Connection: close`, and every valid request — any method, any path, with or without credentials — returned `200` with the identical 14-byte body.

Read as a control flow, the diagram shows why the system has no denial path an application-level attacker could trigger: there is no allow-or-deny decision to influence, so request content cannot change the outcome. Read as a risk picture, it shows the opposite weakness — the single admission test is the bind address, so anything able to originate loopback traffic is inside the trust boundary by definition, and nothing records that it arrived (§6.4.3.4, §6.4.3.5).


### 6.4.7 Security Zone Diagram

Three zones exist and one of them enforces anything. The host's local processes form a single undifferentiated zone, the loopback interface is the boundary between that zone and the process, and the process itself is a zone with no internal subdivision because it holds no identity, policy or data [server.js:1-14]. Every zone a security architecture normally places — public network, DMZ, identity provider, datastore, secret store, TLS terminator — is absent, and the diagram draws each absence rather than implying a control that is not there.

```mermaid
flowchart TB
    subgraph HostZone["Host machine — the real trust boundary"]
        subgraph LocalProcs["Zone 1: local processes — undifferentiated trust"]
            HarnessNode["Integration harness or curl"]
            OtherProc["Any other process or user on the host"]
        end
        subgraph LoopbackBoundary["Zone 2: loopback interface — the only enforcement point"]
            LoopIf["127.0.0.1 TCP port 3000, IPv4 only<br/>kernel refuses every off-host source"]
        end
        subgraph AppZone["Zone 3: Node.js process — no identity, no policy, no data"]
            Listener["http.Server listener<br/>server.js line 12"]
            HandlerNode["Inline handler: 200, text/plain,<br/>14-byte literal<br/>server.js lines 7-9"]
            StdoutNode["Readiness line on stdout<br/>server.js line 13"]
        end
        subgraph ArtifactZone["Zone 4: durable artifact — version control and file permissions"]
            RepoFiles["README.md, package.json,<br/>package-lock.json, server.js"]
        end
    end
    subgraph AbsentZones["Zones absent from the architecture"]
        PublicNet["Public network, DMZ, WAF or proxy"]
        IdPZone["Identity provider or directory"]
        StoreZone["Datastore, cache or secret store"]
        TlsZone["TLS terminator or certificate"]
    end
    HarnessNode -->|"connect on loopback:3000"| LoopIf
    OtherProc -->|"equally admitted — same trust level"| LoopIf
    LoopIf -->|"accepted connection"| Listener
    Listener --> HandlerNode
    HandlerNode -->|"response over same socket"| LoopIf
    Listener --> StdoutNode
    RepoFiles -.->|"read at start by node and npm CLI only"| Listener
    HandlerNode -.->|"no egress path exists"| PublicNet
    HandlerNode -.->|"no credential to validate"| IdPZone
    HandlerNode -.->|"nothing stored or retrieved"| StoreZone
    Listener -.->|"plaintext only"| TlsZone
```

**Figure 6.4-3 — Security zone diagram.** Solid edges are the only data paths that exist; dashed edges mark the boundaries the repository does not cross. Zone 2 is the whole of the access-control model: the address literal at [server.js:3] is passed to `listen` at [server.js:12], and the kernel refuses both an off-host source and an IPv6 loopback connection (`curl` exit `7` for each). Zone 1 is undifferentiated because the application reads nothing about the caller [server.js:6-10]; Zone 3 has no internal boundary because there is no security stage inside the process; Zone 4 is read by the runtime and the npm CLI alone and is protected by host file permissions rather than by code.

| Zone | Enforced by | What crosses into it | Evidence |
|---|---|---|---|
| Zone 1 — local processes | Host OS accounts, file permissions and process isolation; not the application | Any local process may originate a loopback connection | [server.js:6-10]; no source inspection |
| Zone 2 — loopback interface | Kernel TCP stack; the `127.0.0.1` bind is the only control | Inbound loopback connections; all off-host sources refused | [server.js:3], [server.js:12]; `curl` exit `7` off-host and on `[::1]` |
| Zone 3 — Node.js process | Nothing inside the process; no identity, policy or data boundary | Request bytes are framed and discarded unread; only literals leave | [server.js:7-9]; `req` unread |
| Zone 4 — durable artifact | Version control and the host's file system | The checkout is read at startup by `node` and by the npm CLI | [README.md:2]; [package.json:1-11] |

| Figure | Diagram type | What it establishes |
|---|---|---|
| Figure 6.4-1 | Authentication flow | No authentication stage exists between accept and answer; credential, factor, verification and session stages are absent |
| Figure 6.4-2 | Authorization flow | One admission test at the kernel boundary, then implicit allow for every request; no policy decision and no audit record |
| Figure 6.4-3 | Security zone diagram | Four zones, one enforcement point; public network, identity provider, datastore and TLS zones do not exist |

Two readings of the zone picture matter to an operator. The containment boundary is the host, not the process: any local process reaching Zone 2 is inside the trust model by definition, so host-level access control is the control that actually protects the artifact and the endpoint. The blast radius of a compromise is likewise the host, since the process holds no credential, opens no outbound connection and reaches no datastore (§5.4.6); what a compromise could do is exhausted by the privilege of the account that launched it.


### 6.4.8 Security Control Matrices

The matrices below consolidate this section into auditable form: what control exists for each required area, which threats the architecture is exposed to and why, which probe establishes each finding, and where a reviewer can close each area. Every row rests on the fourteen lines of `server.js`, the two manifest files and the probes listed in §6.4.8.3.

#### 6.4.8.1 Control Inventory Matrix

| Control domain | Status as built | Basis | Evidence |
|---|---|---|---|
| Authentication | Absent | No principal, factor, session, token or credential policy exists | [server.js:6-10]; §6.4.2 |
| Authorization | Absent in the application; one network-level admission control | Implicit allow for every request that reaches the socket | [server.js:7-9]; §6.4.3 |
| Network access control | Present — the only application-relevant control | IPv4 loopback bind; off-host and IPv6 loopback refused | [server.js:3], [server.js:12]; `curl` exit `7` |
| Encryption in transit | Absent | Plaintext HTTP/1.1; TLS handshake fails on the port | [server.js:1]; OpenSSL `wrong version number` |
| Encryption at rest | Not applicable | No file or store write; `fs` never imported | [server.js:1] |
| Key and secret management | Not applicable | No key, certificate or credential is read or stored | no `process.env` in [server.js:1-14] |
| Audit and monitoring | Absent | One startup line; no per-request record or metric | [server.js:13]; §5.4.1 |
| Supply chain | Present — by elimination | Zero dependencies declared, locked or installed | [package-lock.json:6-12]; `npm ls --all` empty |
| Change control | Delegated to process | README forbids modifying the checkout; Git holds the artifact | [README.md:2]; commit `5313c12` |

#### 6.4.8.2 Threat Exposure Matrix

| Threat | Exposure in this system | Why it is bounded or unbounded | Evidence |
|---|---|---|---|
| Remote unauthorised access | None | No off-host path exists; the kernel refuses all non-loopback sources | [server.js:3]; `curl` exit `7` |
| Credential theft, replay or fixation | None | No credential, token or cookie is ever issued, accepted or stored | [server.js:7-9]; `Authorization` and `Cookie` headers ignored |
| Sensitive-data disclosure through the API | None | The response is a public source literal and request data is never read | [server.js:9]; `req` unread [server.js:6-10] |
| Injection (SQL, shell, path, template) | None | No query, command, path or template is constructed from input | [server.js:1-14]; no `eval`, `fs`, `child_process` reference |
| Local denial of service or port squatting | Present and unbounded | No rate limit, connection cap or error handler; a second bind fails `EADDRINUSE` | [server.js:12]; observed exit `1` |
| Supply-chain compromise | None | No dependency, install script or build step exists to compromise | [package.json:1-11]; `npm ls --all` empty |
| Eavesdropping on the wire | Bounded to the host | Traffic is plaintext but never leaves the loopback interface | [server.js:1], [server.js:3] |
| Repudiation of an action | Present | No audit record exists, so no action can be attributed | [server.js:13]; §6.4.3.5 |

#### 6.4.8.3 Verification Matrix

Each row is a probe that was executed against the checkout or a live instance during this analysis; together they establish every absence claimed in this section.

| Probe | Observed result | Finding it establishes |
|---|---|---|
| Keyword sweep across every non-`.git` file for authentication, session, token, cryptographic, TLS, secret, role, audit and header vocabulary | One match only: `"author": "hxu"` at `package.json:9`, a manifest metadata field | No security mechanism exists in code or configuration; there is no credential, key or policy artefact anywhere |
| `npm ls --all` and inspection of the lockfile `packages` map | `hello-world@1.0.0` with an empty tree; lockfile holds only the root entry, no `resolved` URL or `integrity` hash | No third-party security library (passport, helmet, jsonwebtoken, bcrypt) is installed, even transitively |
| `GET /` and `POST /admin/x` with `Authorization: Bearer x` and `Cookie: sid=1` | Both returned `200`, `Content-Type: text/plain`, `Content-Length: 14`, identical body | No authentication or authorization stage runs; credentials are ignored |
| `HEAD`, `OPTIONS`, `TRACE`, `DELETE` on `/secret/path` | Each returned `200` | No method- or path-based authorization; the handler is method-agnostic |
| Response header inspection | Only `Content-Type`, `Date`, `Connection`, `Keep-Alive`, `Content-Length` present; no `Set-Cookie`, `WWW-Authenticate`, HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options` or `Cache-Control` | No session artefact, no authentication challenge, no browser-security headers |
| Connection to the host's non-loopback address and to `[::1]` on port `3000` | Both refused, `curl` exit `7` | The loopback bind is IPv4-only and is the sole admission control |
| TLS handshake to `127.0.0.1:3000` | `OpenSSL ... wrong version number` | The listener speaks plaintext HTTP only; no TLS context exists |
| Malformed request line `GET / HTTP/9.9` | `HTTP/1.1 400 Bad Request` with `Connection: close`; handler never runs | Input rejection happens in the runtime parser, not in any application security control |
| Second `node server.js` on the same host | `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`, exit code `1` | One instance per host; the port is a fixed, non-configurable resource |
| stdout inspection during and after traffic | Only `Server running at http://127.0.0.1:3000/` | No access log, no audit trail and no leakage of request content into logs |

#### 6.4.8.4 Coverage Map

| Required area | Where answered | Verdict |
|---|---|---|
| Identity management | §6.4.2.1 | No principal concept; every caller anonymous and equivalent |
| Multi-factor authentication | §6.4.2.2 | No factor of any kind; no challenge endpoint |
| Session management | §6.4.2.3 | Stateless; no cookie, store or expiry; keep-alive is transport reuse only |
| Token handling | §6.4.2.4 | No token issued, parsed or validated; `Authorization` ignored |
| Password policies | §6.4.2.5 | No credential store, so no policy, complexity rule or lockout |
| Role-based access control | §6.4.3.1 | No role, group, scope or hierarchy; one anonymous role |
| Permission management | §6.4.3.2 | No permission, grant or administrative surface |
| Resource authorization | §6.4.3.3 | One public literal resource; no path, method or object scoping |
| Policy enforcement points | §6.4.3.4 | One: the kernel's loopback admission; no application-level guard |
| Audit logging | §6.4.3.5 | No access or decision record; one startup line per lifetime |
| Encryption standards | §6.4.4.1 | None in use; no data at rest and no off-host transit |
| Key management | §6.4.4.2 | No key, certificate, secret or injection mechanism exists |
| Data masking rules | §6.4.4.3 | Not applicable; nothing collected, nothing reflected, nothing logged |
| Secure communication | §6.4.4.4 | Plaintext HTTP/1.1 on loopback; no TLS, proxy or security headers |
| Compliance controls | §6.4.4.5 | No regulated data, so no regime is triggered; MIT licence and no-touch notice are the live obligations |
| Authentication flow diagram | §6.4.5 | Figure 6.4-1: the authentication stage is absent between accept and answer |
| Authorization flow diagram | §6.4.6 | Figure 6.4-2: one kernel admission test, then implicit allow |
| Security zone diagram | §6.4.7 | Figure 6.4-3: four zones, one enforcement point, four absent zones |

**Guidance for a consumer of this fixture.** Treat the loopback bind as the security boundary and do not widen it: exposing port `3000` beyond `127.0.0.1` would remove the only control the system has, and no TLS, identity, rate limit or audit exists to replace it [server.js:3], [server.js:12]. Keep host-level access control, file permissions on the checkout and process isolation as the real defences, and rely on the caller — not the service — for any record of what was exercised, since the service itself logs nothing [server.js:13].


### 6.4.9 References

- `server.js` — the entire runtime and the basis for every finding in this section: the single core `http` import with no `crypto`, `tls` or `https` module, the `127.0.0.1` and `3000` literals that form the only access control (lines 3-4), the inline handler that sets status `200`, `Content-Type: text/plain` and a 14-byte literal body without ever dereferencing `req` (lines 6-10), the `listen` call that binds the loopback socket (line 12), and the single readiness line on stdout (line 13).
- `package.json` — manifest establishing that no dependency, dev-dependency, `engines` constraint, security tooling or configuration surface is declared, that `test` is the npm-init placeholder exiting `1`, and that the licence is MIT with `author` `hxu` (lines 1-11); the `author` field at line 9 is the sole match for authentication vocabulary in the whole tree.
- `package-lock.json` — `lockfileVersion: 3` with a single root package entry and no resolved URLs, integrity hashes or package keys, establishing that no authentication, session or cryptography library is installed even transitively (lines 1-13).
- `README.md` — the fixture notice (`# hao-backprop-test`, "test project for backprop integration. Do not touch!") that establishes the project's purpose and the change-control constraint on the checkout (lines 1-2).
- Repository root `` — the complete inventory of four tracked files and no sub-folders at commit `5313c12`, establishing the absence of `.env` files, key or certificate material, configuration files, policy documents, container definitions, proxies and any dependency directory.
- Cross-referenced specification sections: §2.4.1 (no runtime configuration surface), §2.4.2 (2,000 requests produced no log output beyond the readiness line), §2.4.6 (assumption A-04 on runtime-supplied headers, assumption A-06 that all legitimate callers are on the same host), §3.4.1 and §3.4.2 (no identity provider, TLS terminator, secret store or monitoring service integrated), §5.4.1 and §5.4.2 (no observability or request logging), §5.4.4 (loopback bind as the security control), §5.4.6 (blast radius confined to the host), §6.2.2.1 and §6.2.4.3 through §6.2.4.5 (no entity, no personal data, no access control beyond the bind).
- Runtime probes executed against the checkout and a live instance during this analysis: a security-vocabulary sweep across every non-`.git` file (single match, `"author": "hxu"`); `npm ls --all` (empty tree); `GET /` and `POST /admin/x` carrying `Authorization: Bearer x` and `Cookie: sid=1` (identical `200`, `text/plain`, 14 bytes); `HEAD`, `OPTIONS`, `TRACE` and `DELETE` on `/secret/path` (all `200`); response-header inspection (no `Set-Cookie`, `WWW-Authenticate`, HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options` or `Cache-Control`); connections to the host's non-loopback address and to `[::1]` (both refused, `curl` exit `7`); TLS handshake to port `3000` (OpenSSL `wrong version number`); malformed request line (runtime `400` with `Connection: close`); a second `node server.js` (`EADDRINUSE`, exit `1`); stdout inspection during traffic (readiness line only).
- No external web sources were used; every statement in this section rests on the repository files above and on the probes listed.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Detailed Monitoring Architecture is not applicable for this system.**

The repository contains no instrumentation, no monitoring agent, no exporter, no tracer and no monitoring-side dependency of any kind. Its entire observability surface is one sentence written to stdout when the listener binds, plus the HTTP response the process returns to its caller [server.js:12-14], [server.js:6-10]. Four findings settle the applicability question, and each is verifiable in the checkout rather than inferred.

| Applicability criterion | Finding in this repository | Evidence |
|---|---|---|
| An instrumentation surface to collect from | None. No counter, gauge, histogram, timer, span or exporter exists; `console` occurs exactly once in the whole tree, in the listen callback | text search of every tracked file: `counter`, `histogram`, `gauge`, `prometheus`, `exporter`, `traceparent`, `metrics` all return zero matches; the single `console` match is [server.js:13] |
| A dedicated telemetry endpoint | None. Every path returns the same 14-byte body, so `/healthz` and `/metrics` are indistinguishable from `/` | [server.js:6-10]; observed `GET /healthz` → `200`, 14 bytes, 0.000613 s; `GET /metrics` → `200`, 14 bytes of `Hello, World!` |
| A monitoring dependency that could be present | None. Zero third-party packages are declared, so no APM SDK, agent, structured logger or collector client can be installed | [package.json:1-11] declares no dependency field; [package-lock.json:6-12] holds one `""` root entry and no resolved package |
| A second component for a monitor to watch, or a component that watches | None. One process, no sidecar, no supervisor unit, no orchestrator manifest, no pipeline that could inject an agent | root inventory (`README.md`, `package-lock.json`, `package.json`, `server.js`); §6.1.1 |

**What the system does expose.** Two signals exist, both incidental to correct operation rather than designed for observation, and everything in this section is derived from them.

| Signal | Where it originates | What it establishes about the system | Evidence |
|---|---|---|---|
| Readiness line | Stdout, once, from the `listen` callback | That the bind to `127.0.0.1:3000` succeeded at that instant; the string is interpolated from the same two constants passed to `listen`, so it cannot disagree with the bound address | [server.js:12-13]; observed exactly one line per launch |
| Fixed response | Any accepted HTTP request | That the process is resident, that its single event loop is accepting and dispatching, and that the published response contract still holds | [server.js:6-10]; observed `200`, `Content-Type: text/plain`, `Content-Length: 14` for every verb, path and query string |
| Exit status and stderr | The process edge | That startup failed, or that the process was signalled; the only application-fault evidence the system can produce | observed second instance: exit code `1` with an `EADDRINUSE` trace; observed `SIGTERM`: silent exit, no shutdown message |

**Why the architecture omits what this section would otherwise document.** Monitoring exists to answer questions about a running system whose behaviour varies: how many requests, how slow, how often failing, which dependency degraded. None of those questions has a variable answer here. The handler reads nothing from the request — `req` is declared and never used — writes three literal statements and returns 14 constant bytes, so there is no per-request quantity to count, no latency to bucket and no failure path to tally [server.js:6-10]. The process opens no outbound connection, so there is no dependency whose health could be reported [server.js:1]. It retains nothing between requests, so there is no queue depth, cache ratio or pool saturation to gauge [server.js:1-14]. What remains observable — bind success, liveness, exit — is exactly what the runtime and the operating system already report without help, which is why no instrumentation was added and why adding it would be new scope against a checkout the README marks off-limits [README.md:2]. Section §5.4.1 reaches the same conclusion from the cross-cutting-concerns side.

**What would make this section applicable.** The monitoring architecture becomes applicable at the first of: a second component or outbound call whose latency and failure rate matter, a datastore whose health must be reported, a non-loopback bind admitting traffic that must be metered, a published SLA against which availability is judged, or a deployment topology in which more than one instance exists. Each would require the instrumentation, endpoints and alerting paths that §6.5.3 records as absent.

**Reader's map.** The four required monitoring areas, and the verdict each receives below.

| Required area | Where answered | Verdict as built |
|---|---|---|
| Monitoring infrastructure — metrics, log aggregation, tracing, alerts, dashboards | §6.5.3 | None of the five exists as a repository asset; the two emitted signals are described instead |
| Observability patterns — health checks, performance, business metrics, SLA, capacity | §6.5.4 | Only liveness-style probing and a measured performance baseline exist; no SLA and no business metric is defined |
| Incident response — routing, escalation, runbooks, post-mortem, improvement | §6.5.5 | No process artefacts exist; an operator-owned procedure is derived from observed behaviour |
| Required diagrams and alert threshold matrix | §6.5.6 | Three diagrams showing the two-signal architecture, the operator-owned alert path and the maximum dashboard the signals can populate, plus a threshold matrix whose provenance is stated per row |
| Basic practices followed in place of a monitoring architecture | §6.5.2 | Seven practices, each anchored in an observed behaviour |


### 6.5.2 Basic Monitoring Practices Followed Instead

What replaces a monitoring architecture is a set of seven basic practices, each of which uses a signal the system already emits or an observation the operating system already provides. None requires an agent, an SDK, an endpoint or a source change, and every threshold-free judgement in them rests on a measured value recorded in §6.5.4.2.

| # | Practice | Signal it uses | How it is applied | Evidence |
|---|---|---|---|---|
| P-1 | Startup confirmation by readiness line | One stdout line, `Server running at http://127.0.0.1:3000/` | Read the launching terminal for that exact string; its absence means the bind did not succeed, since the line is written only from the `listen` callback | [server.js:12-13]; observed exactly one occurrence per successful launch, and none on the failed second instance |
| P-2 | Response-contract probe | `200` + `Content-Type: text/plain` + 14-byte body on any path | Issue a `GET` from the same host to any path and assert status, content type and body; the three together are the only statement the service makes about its own health | [server.js:7-9]; observed identical results for `/`, `/healthz`, `/metrics`, `/does/not/exist` and `/?a=1` |
| P-3 | Process-residence check | Presence of a listening socket on `127.0.0.1:3000` and a live PID | Inspect the process and socket tables, or attempt a bind; a refused connection and an absent listener are the same fact | observed listening PID identified from `/proc/net/tcp`; port released within one second of `SIGTERM` |
| P-4 | Exit-status and stderr watch | Exit code plus the runtime's uncaught-error trace | Treat any non-zero exit or any stderr output as a startup fault requiring the R-1 runbook in §6.5.5.3 | observed exit `1` with `EADDRINUSE` `errno -98`; stderr empty in every successful run |
| P-5 | Log silence as a positive signal | Total stdout line count over the process lifetime | Require exactly one line; because nothing else in the code writes anywhere, additional output indicates a different process or a modified checkout | [server.js:13] is the only write site; observed 1 line after 200 requests at 20-way concurrency, and 1 line still after `SIGTERM` |
| P-6 | Host-level resource observation | OS process metrics — resident set size, thread count | Read them with host tooling such as `ps`; the system publishes no such number itself | observed 47,752 KB RSS and 7 threads at idle, 57,868 KB and 7 threads after 200 requests |
| P-7 | Caller-side assertion in the harness | The response the caller expected versus the response it received | Treat the exercising client as the measurement point: it holds the request record the server discards | [server.js:6-10] reads nothing from `req`; §2.4.2 baseline of 15,875 requests/s and 0.063 ms mean latency was taken this way |

**Practices deliberately not adopted.** Each of the following would add a component whose entire input set is two signals, so each was omitted rather than overlooked.

| Practice not adopted | Why it is not warranted here | Evidence |
|---|---|---|
| Metrics agent, sidecar or exporter | Nothing to scrape: no counter exists to expose and no endpoint beyond the constant body | [server.js:1-14]; zero dependencies in [package.json:1-11] |
| Log shipping pipeline (Fluent Bit, Filebeat, Vector) | One record per process lifetime would make a pipeline cost more than the data it moves | 1 line observed per run; §5.4.2 |
| APM or distributed-tracing SDK | No distributed call graph exists to reconstruct: one process, one hop, no egress | [server.js:1]; `traceparent` and `span` return zero matches across the tree |
| Uptime or SLO platform with error budgets | No SLA, SLO or availability objective is defined to budget against, and no failure is counted anywhere | `sla` and `slo` return zero matches; §5.4.5 |
| Synthetic multi-step transaction monitoring | The system performs one step; there is no transaction to script beyond the single request | [server.js:6-10] |

**Measurement posture.** The authoritative record of any exchange lives with the caller, not with the service. A harness that expected `200` and received `200` has established more about the system than any dashboard could, because it holds both sides of the comparison; the service retains neither. This inverts the usual monitoring relationship — the fixture is observed rather than self-observing — and it is consistent with the project's stated role as a disposable integration-test target whose checkout should not be modified [README.md:2].


### 6.5.3 Monitoring Infrastructure

The five required infrastructure areas resolve to the same finding: none exists as a repository asset. What follows records each area against the two signals the system does emit, so a reader can see both the absence and what an operator can substitute for it without touching the checkout.

| Infrastructure area | Present in the repository | What stands in its place |
|---|---|---|
| Metrics collection | No | External probing of the constant response, plus host-level process metrics |
| Log aggregation | No | One stdout line per process lifetime, inherited from the launching shell |
| Distributed tracing | No, and not applicable | A single-hop request with no downstream call to trace |
| Alert management | No | The operator watching the terminal and the probe result |
| Dashboard design | No | Nothing served by the process; the maximum panel set is defined in §6.5.6.3 |

#### 6.5.3.1 Metrics Collection

Nothing is collected. No counter is incremented, no timer is read and no value is exported: the handler's three statements set a status, set a header and end the response, and no measurement surrounds them [server.js:7-9]. Searches of every tracked file for `counter`, `histogram`, `gauge`, `prometheus`, `exporter` and `Date.now` return zero matches, and no `setTimeout`, `setInterval` or `process.hrtime` call exists from which a duration could be derived.

| Metric class | Collection mechanism as built | What is therefore unknown | Evidence |
|---|---|---|---|
| Request counters (rate, volume, by verb or path) | None — no counter is written anywhere | Whether any request has ever been served, and how many | [server.js:6-10]; `req` is declared and never read |
| Latency distribution | None — no time source is consulted | Server-side latency per request; a client can measure only its own round trip | no `process.hrtime`, `Date.now` or timer in [server.js:1-14] |
| Error and rejection counters | None — the runtime answers `400` or `431` before the handler runs, and no counter observes it | How often the parser rejected traffic | observed `400` with `Connection: close`; §4.3.2 for `431` |
| Saturation and resource gauges | None — the process reads no memory, socket or thread statistic | Whether the instance is approaching any limit | [server.js:1-14] contains no `process.memoryUsage`, no `server.getConnections` |
| Dependency and downstream metrics | Not applicable — no outbound connection exists | Nothing; there is no dependency to measure | [server.js:1]; no HTTP client, `net.` or `dns.` usage |
| Business-event counters | None, because no request-derived value is ever read | Whether a caller completed the workflow the fixture exists to support | [server.js:6-10] |

**What an external sampler can derive.** Everything measurable about this system is measurable from outside it, which is the practical consequence of having no instrumentation.

| Derived signal | How it is obtained | Fidelity | Evidence |
|---|---|---|---|
| Availability | `GET` any path; assert `200`, `text/plain`, 14-byte body | Exact for the response contract; a `HEAD` probe returns `200` with a suppressed body, so it cannot assert the body | [server.js:7-9]; observed `HEAD` → `200`, 0 bytes |
| Latency | Client-measured round trip | Approximate: it includes client and socket overhead, so it overstates server time | observed sequential `curl` totals of 0.000273 / 0.000386 / 0.000654 s (min/median/max) vs the 0.063 ms instrumented mean in §2.4.2 |
| Request volume | Counted by the client, if it counts | Exact only for that client; the server contributes no tally | [server.js:6-10] |
| Process footprint | Host tooling reading the PID, for example `ps -o rss,nlwp` | Exact at sample time | observed 47,752 KB / 7 threads idle, 57,868 KB / 7 threads after 200 requests |
| Lifetime and terminal state | Shell wait status, or the PID's disappearance | Exact | observed `SIGTERM` → process gone, 1 log line, no shutdown message |
| Startup success | Presence of the readiness line in captured stdout | Exact for the bind, at one instant only | [server.js:13] |

The distinction matters for anyone designing a probe: the only in-process measurement the system can ever yield is the one the runtime makes implicitly — whether a request was answered — and the only traffic-derived number available is the one the caller keeps.

#### 6.5.3.2 Log Aggregation

There is no aggregation, no shipping and no log framework. The process writes exactly one record in its entire lifetime, from the `listen` callback, using the runtime's global `console` [server.js:13]. That call is the only write to stdout or stderr anywhere in the tree; the single dependency is the core `http` module, and no logging package is declared [package.json:1-11].

| Logging concern | As built | Operational consequence | Evidence |
|---|---|---|---|
| Framework and levels | None — `console.log` only; no `debug`, `info`, `warn` or `error` distinction | Severity filtering is impossible because every record carries the same implicit level | [server.js:13]; 4-6 severity-keyword searches return zero matches |
| Record format | One template literal interpolating the two address constants, terminated by `\n` | Not structured: no JSON, no key-value pairs, no parseable schema beyond a substring match | [server.js:13] |
| Timestamp | **None in the record** | A captured line cannot be placed in time except by whatever captured it, so log-based timeline reconstruction depends entirely on the collector | [server.js:13] writes no time value; no `Date` usage in the tree |
| Record volume | One per process lifetime | Volume is a function of how often the process is restarted, not of traffic | observed 1 line after 200 requests at 20-way concurrency; §5.4.2 records the same after 2,000 |
| Request logging | None — method, path, status, duration and remote address are never recorded | No access log exists to aggregate, so no traffic analysis is possible from logs | [server.js:6-10] |
| Destination | fd 1 of the process, inherited from the launching shell or supervisor | Retention, rotation and shipping are wholly the operator's concern; a foreground run loses the line when the terminal closes | [server.js:13]; readiness line observed only where stdout was captured |
| Shipper or collector configuration | None — no Fluent Bit, Filebeat, Vector, Syslog or cloud logging configuration exists | There is no component to aggregate into, and nothing that would emit more than one line | root inventory; zero dependency entries |
| Error records | Only the runtime's uncaught-exception trace on stderr; no application-level error record | A bind failure is diagnosable from stderr, but a rejected or aborted request leaves no record at all | observed `EADDRINUSE` trace on stderr; observed silent client abort |
| Correlation identifiers | None emitted, and none would have anything to correlate | No downstream call, no multi-step work, no request record to join | [server.js:6-10]; no `X-Request-Id` header observed |
| Sensitive data | None possible | The only logged strings are the address and port the code itself chose, so no redaction or scrubbing need exists | [server.js:3-4], [server.js:13] |

For an aggregator, the practical ceiling is a single searchable fact per restart: that this host bound `127.0.0.1:3000` at some point. Because the record carries no timestamp and no process identifier, even that fact is only usable when the capturing pipeline supplies both — which is why §6.5.2 routes startup confirmation to the operator's direct observation of stdout rather than to a log search.

#### 6.5.3.3 Distributed Tracing

Distributed tracing is not applicable, and the absence is structural rather than a gap to close. A trace exists to reconstruct a request's path across process and network boundaries; this system has one process, one hop and no egress [server.js:1-14]. The request arrives on loopback, the handler writes a constant response and the exchange ends within the same event-loop turn.

| Tracing element | Present | Consequence | Evidence |
|---|---|---|---|
| Tracer SDK, agent or collector | None | Nothing can produce or export a span | zero dependency entries in [package.json:1-11], [package-lock.json:6-12]; `otel` and `traceparent` return zero matches |
| Span creation and parenting | None | No operation is timed or nested; the handler performs no measurable unit of work | [server.js:7-9] |
| Context propagation (`traceparent`, `tracestate`, baggage) | None — no inbound header is read and no outbound header written | A caller's trace context cannot enter the system, so the fixture cannot appear in a caller's trace as a child span | [server.js:6-10] reads nothing from `req` |
| Exporter endpoint or sampling policy | None | No span could leave the process even if one were created | [server.js:1-14] |
| Correlation of a retry or fan-out | Not applicable — the system neither retries nor fans out | There is no second leg whose causality could be reconstructed | §6.1.2.6 |

A caller that needs the fixture represented in its own trace would have to place a proxy or instrumented client in front of it, because the process will neither read an inbound trace context nor emit one. That would be instrumentation of the caller's environment, not of this system, and it does not change what the repository contains.

#### 6.5.3.4 Alert Management

No alert management exists in any form. There are no rule definitions, no evaluation engine, no notification receiver, no severity taxonomy and no threshold — the relevant terms return zero matches across every tracked file, and the repository holds no configuration for any alerting product.

| Alerting element | Present | What stands in its place | Evidence |
|---|---|---|---|
| Rule or threshold definitions | None | Nothing; no comparison against any value occurs at runtime | [server.js:1-14] contains no branch of any kind — no `if`, `else`, `switch` or ternary |
| Evaluation engine (Prometheus, CloudWatch, health-checker) | None — and no metric exists for one to evaluate | An external probe would have to supply its own series | zero metric surface (§6.5.3.1) |
| Notification receivers (email, chat, paging) | None — no webhook, URL, token or integration appears in the tree | The launching terminal is the receiver | root inventory; zero configuration files |
| Severity levels and routing policy | None | Every event is equally severe, because the only distinct events are start and exit | [server.js:12-14] |
| Silencing, maintenance windows, deduplication | None | Not applicable: the two signals are one-shot or absent rather than repeated | [server.js:13] emits once per launch |
| Runbook references attached to alerts | None | The procedure exists only as the operator steps documented in §6.5.5.3 | no documentation beyond the two-line [README.md:1-2] |
| Alert on error rate | No error rate is measurable | A caller's own failure count is the only source | [server.js:6-10] |

The de facto alerting mechanism is therefore human attention: the process's one signal and any stderr trace appear in the terminal of whoever launched it, and nobody else is informed. §6.5.6.2 draws the resulting alert path, and §6.5.6.4 supplies the thresholds an operator would apply when monitoring externally — all of them derived from measured behaviour, since the repository defines none.

#### 6.5.3.5 Dashboard Design

No dashboard exists as a repository asset: there is no Grafana JSON, no HTML, no static file of any kind and no template. The absence is compounded by a transport constraint — the process returns `text/plain` with a 14-byte constant body for *every* path, so it cannot serve a dashboard even if an asset were added without a source change [server.js:6-10]. A dashboard for this system must therefore live entirely outside it.

| Panel candidate | Signal it would display | Granularity available | Evidence |
|---|---|---|---|
| Availability (probe up/down) | Result of an external `GET` against any path | One binary state plus a timestamp the probe supplies | [server.js:6-10]; observed `200`/14 bytes |
| Probe latency over time | Client-measured round-trip duration | Nominal resolution limited by client and socket overhead, not by the server | observed 0.000273–0.000654 s over 20 sequential requests |
| Process footprint | Host-reported RSS and thread count | Sampled at the host's polling interval | observed 47,752 → 57,868 KB with 7 threads throughout |
| Restart counter | Number of readiness lines captured, which equals the number of successful starts | Exact per captured stream, because the line is written once per successful bind | [server.js:13] |
| Startup-failure counter | Non-zero exits and `EADDRINUSE` traces on stderr | Exact per captured stream | observed exit `1` on a second instance |
| Traffic panels (rate, verbs, status mix, error ratio) | None available | Not drawable: the server records no request, so a traffic panel can only show what the probe itself generated | [server.js:6-10] reads nothing from `req` |

The last row is the constraint that shapes the design: any panel population beyond the five that survive is the monitor's own traffic reflected back, not the system's workload. §6.5.6.3 draws the resulting dashboard layout, with each panel labelled by the signal that fills it.


### 6.5.4 Observability Patterns

The five observability patterns divide cleanly: health checking and performance measurement exist in a minimal but usable form because the response path itself provides them, while business metrics and SLA monitoring have nothing to attach to, and capacity tracking reduces to a count of hosts.

#### 6.5.4.1 Health Checks

There is no health endpoint, and the system does not need one: **any path is a liveness probe**, because the handler reads nothing from the request and answers every valid frame with `200`, `Content-Type: text/plain` and the 14-byte body [server.js:6-10]. Verified by probing `/`, `/healthz`, `/metrics`, `/does/not/exist` and `/?a=1`, all of which returned `200` and 14 bytes.

| Check type | How it can be performed | Result | Evidence |
|---|---|---|---|
| Liveness — is the process serving? | `GET` any path; assert `200` and the 14-byte body | Works exactly. A response proves the listener is bound, the event loop is dispatching and the contract holds | [server.js:6-10]; observed `200`, `text/plain`, `Content-Length: 14` |
| Readiness — should traffic be routed to it? | The same request | Indistinguishable from liveness, and correctly so: the bind precedes the log line, and the handler needs no warm-up, no dependency and no state, so a process that answers is fully ready | [server.js:12-14]: bind, then one log line, with no preparation in between |
| Startup — has the bind completed? | Read stdout for `Server running at http://127.0.0.1:3000/` | Works once per launch, and only for a captured stream | [server.js:13]; observed absent on the failed second instance |
| Dependency health | Not applicable | No outbound call exists whose health could be reported | [server.js:1-14] |
| Deep or self-diagnostic check | Not available | No endpoint, and no internal component whose health could differ from the process's | [server.js:1-14] |
| Body-validating probe | `GET`, comparing the body or `Content-Length` | Required, because a `HEAD` probe returns `200` with the body suppressed | observed `HEAD` → `200`, 0 bytes; `GET` → `200`, 14 bytes |

The strength worth recording is that a `200` here is a true positive rather than a shallow one. There is no state in which the process answers successfully while unhealthy: it holds no connection to anything that could have failed, serves no data that could have gone stale, and has no partial mode [server.js:1-14]; §6.1.4.5 reaches the same conclusion about degradation. The only unhealthy state is not answering at all, which any probe detects on its first refused connection.

Probe settings are the operator's choice, since the repository defines none. The following are consistent with the measured latency of 0.000273–0.000654 s client-inclusive (§6.5.4.2): method `GET`, any path, success on `200` with a 14-byte body, interval 10–30 s, timeout 250–1000 ms, and one retry only if the operator wants to tolerate a restart gap. A `HEAD` probe is acceptable when status alone is being watched, but it silently drops the body assertion.

#### 6.5.4.2 Performance Metrics

The system publishes no performance metric; what follows are measurements taken of it, each labelled with its basis so the numbers are not mistaken for exported series. Two sources are used and they do not conflict: the instrumented baseline recorded in §2.4.2, and probes executed against this checkout while this section was written.

| Metric | Observed value | Measurement basis | Source |
|---|---|---|---|
| Throughput | 15,875 requests/s at 50 concurrent connections | Instrumented load run of 2,000 requests | §2.4.2 |
| Mean latency | 0.063 ms | Same instrumented run | §2.4.2 |
| Client-measured latency | 0.273 ms min, 0.386 ms median, 0.654 ms max | 20 sequential `curl` requests; includes client process and socket overhead, so it overstates server time | probed this session |
| Behaviour under concurrency | 200 of 200 responses `200` | 200 requests at 20-way parallelism | probed this session |
| Response payload | 14-byte body, `Content-Length: 14`, single non-chunked write | Response headers and body inspected | [server.js:9]; observed |
| Resident memory | 47,752 KB idle → 57,868 KB after 200 requests | `ps -o rss` on the listening PID | probed this session |
| Resident memory, longer run | 57,968 KB idle → 61,164 KB after 2,000 requests | Instrumented run with the same method | §2.4.2, §6.1.3.3 |
| Thread count | 7 throughout | `ps -o nlwp` on the listening PID | probed this session |
| Connection defaults in force | `Keep-Alive: timeout=5`; host `headersTimeout` 60 s, `requestTimeout` 300 s | Response headers plus runtime defaults never overridden in code | observed; [server.js:1-14] |
| Startup cost | Bind, then one log line — no build, install or migration | Launch observation | [server.js:12-14] |

Two readings follow. First, the performance envelope is a property of the transport rather than of the code: three synchronous statements that allocate nothing and read no input cannot become slow through data volume, cache misses or downstream latency, so the only variables are the runtime's socket handling and the host's event loop (§5.4.5). Second, the two RSS pairs, taken in different sessions at different request counts, agree in magnitude — roughly 48–58 MB resident with no growth attributable to traffic, since nothing per request is retained. A memory trend is therefore the only performance signal where an increase would mean something, and it can only be observed from the host, not from the process.

#### 6.5.4.3 Business Metrics

No business metric exists, and none can exist without a source change, because the handler never reads a request field. `req` is declared and unused; the method, path, headers, query string and body have no effect on the response and are recorded nowhere [server.js:6-10]. There is consequently no dimension to slice by — no route, no verb, no caller identity, no tenant, no outcome code produced by application code.

| Business question a metric would answer | Metric that would be required | Status | Evidence |
|---|---|---|---|
| How many greetings were served, and at what rate? | Request counter by path and verb | Unavailable — no counter is incremented | [server.js:6-10] |
| Who called, and from where? | Caller identifier or remote address label | Unavailable — no header or socket property is read | [server.js:6-10] |
| How often did a caller get something other than the contract? | Server-side outcome counter | Unavailable; and in practice almost impossible, since the parser rejects malformed frames before the handler runs | observed `400` from the parser; §4.3.2 |
| What did the fixture cost per unit of work? | Resource metric divided by request count | Unavailable — neither side exists in the process | [server.js:1-14] |
| Is the integration check the fixture supports passing? | None — this is the caller's question | Answerable only at the caller, which holds both the expectation and the response | §6.5.2 P-7 |

The honest formulation is that this system has exactly one business event — a request was served with the expected contract — and it is recorded by the party that issued the request. Treating the caller's own results as the business-metric layer is not a workaround; for a fixture whose purpose is integration verification, it is the correct attribution [README.md:2].

#### 6.5.4.4 SLA Monitoring

No service-level agreement, objective, indicator or error budget is defined anywhere in the repository: `sla` and `slo` return zero matches across every tracked file, no target latency, throughput, availability percentage or measurement window appears in the documentation, and nothing computes or exports a ratio [server.js:1-14], [README.md:1-2]. §5.4.5 records the same absence for performance objectives.

| SLA attribute | Defined in repository | What is observable in its place | Evidence |
|---|---|---|---|
| Availability target | No | Whether a probe received `200` at a given moment | [server.js:6-10] |
| Latency objective | No | Client-measured round trip, or the 0.063 ms instrumented mean as a reference point | §2.4.2 |
| Throughput objective | No | 15,875 requests/s measured once at 50 concurrent connections | §2.4.2 |
| Error-rate budget | No | No error is counted, so no rate can be computed | [server.js:1-14] |
| Measurement window and reporting period | No | Nothing aggregates over time | [server.js:13] emits one record per lifetime |
| Breach detection and notification | No | Nothing detects or notifies; an operator notices a failed probe | §6.5.3.4 |

**What may be asserted, and what may not.** The only promise the system makes is its response contract, and it is exact and cheap to verify. Anything phrased as a timing or availability commitment has no basis in the repository and must be supplied by the consumer of the fixture, using the measured baseline above as its only defensible input.

| Contract attribute the system does guarantee | Value | How a consumer verifies it |
|---|---|---|
| Status | `200` for every verb, path and query string | Assert the status line |
| Content type | `text/plain` | Assert the header |
| Body | Exactly `Hello, World!` plus a newline, 14 bytes | Compare the body or `Content-Length` |
| Transport | HTTP/1.1 over plain TCP on loopback only | Dial `127.0.0.1:3000`; off-host callers are refused by design |
| Not guaranteed | Any latency, uptime percentage or recovery time | No basis exists; §5.4.5 and §5.4.6 |

#### 6.5.4.5 Capacity Tracking

Capacity for this system is a count of processes and hosts, not of resources within a process. One instance per host is a hard limit imposed by the fixed port literal, and the per-instance footprint is small and flat, so tracking reduces to watching three external values: restart count, resident memory and probe latency.

| Capacity dimension | Observed or designed value | How it can be tracked | Evidence |
|---|---|---|---|
| Instances per host | Exactly 1 — a second bind fails with `EADDRINUSE` and exit `1` | Attempted bind, or a check of the listener on port `3000` | [server.js:3-4]; observed exit `1` |
| Resident memory per instance | 47,752 KB idle, 57,868 KB after 200 requests; 57,968 / 61,164 KB in the longer run | Host process metrics on the listening PID | probed this session; §2.4.2 |
| Threads per instance | 7, constant | Host process metrics | probed this session |
| Concurrency ceiling | One event loop, one JavaScript thread; no workers, no cluster | No in-process signal; infer from probe latency under load | [server.js:1-14]; `cluster` and `worker_threads` absent |
| Connection ceiling | Bounded by the host's descriptor limit; idle keep-alive sockets held 5 s | Host socket counts, outside the process | observed `Keep-Alive: timeout=5` |
| Request timeouts in force | `headersTimeout` 60 s, `requestTimeout` 300 s, runtime defaults | Nothing to tune; not configurable from the repository | [server.js:1-14] sets none |
| Growth path | Add hosts, each running one unmodified copy | Count of running instances across hosts | §6.1.3.1, §6.1.3.5 |

What cannot be tracked from the system side is demand: request rate, concurrent callers and bytes served are all invisible to a process that reads no request field and counts nothing (§6.5.3.1). A capacity decision therefore depends on the caller's own records plus host-level observation, and a memory trend is the one internal-capacity signal that would justify investigation, since a handler that retains nothing should show a flat line.


### 6.5.5 Incident Response

No incident-response artefact exists in the repository: no paging integration, no severity taxonomy, no runbook document, no post-mortem template and no tracker configuration. What follows records each area as built and, where a procedure can be derived from observed behaviour, states it precisely — labelled as derived rather than as repository-defined, so no reader mistakes it for policy the project has adopted.

#### 6.5.5.1 Alert Routing

There is no routing. No alert router, incident platform, webhook, chat integration or paging credential appears in the tree, and no service-ownership or on-call metadata exists — the repository holds four files and no configuration directory at all.

| Routing element | Present | What exists instead | Evidence |
|---|---|---|---|
| Trigger source | Yes, implicitly | Process exit, a stderr trace, or an absent readiness line | [server.js:12-14]; observed exit `1` with `EADDRINUSE` |
| Evaluator that turns a signal into an alert | None | A probe's own pass/fail judgement, if one is running | no rule or threshold definition anywhere; §6.5.3.4 |
| Router and receiver | None | The terminal of the process that launched the fixture | [server.js:13] writes to fd 1; no integration configured |
| Ownership table (which team owns the alert) | None | Nobody is designated; the launcher is the de facto owner | root inventory; [package.json:1-11] names only an `author` field |
| Severity classification | None | Every event is the same class: start succeeded, or the process ended | [server.js:12-14] |
| Deduplication, grouping, silencing | None | Not needed: each signal is one-shot or absent rather than repeating | [server.js:13] emits once per launch |
| On-call rotation or schedule | None | No schedule, no escalation contact, no rota file | root inventory |

The effective route is one hop and synchronous: process → stdout or stderr → the launching terminal → the person who launched it. That has a sharp operational consequence worth stating plainly. If the fixture is started in the foreground, the readiness line and any bind trace are visible to the operator immediately. If it is started in the background with output redirected — `node server.js > server.log 2>&1 &` — the signals land in a file that nothing watches, and the route terminates there with no recipient at all. Routing for this system is therefore not a configuration question but a launch-habit question, and the only reliable recipient is whichever operator is actively watching.

#### 6.5.5.2 Escalation Procedures

No escalation procedure is defined, and no roles, response targets or severities exist in the repository. A workable ladder can be derived from the failure classes that were actually observed, and it is presented as derived guidance for whoever operates the fixture.

| Failure class | Observable signal | Immediate owner | First action |
|---|---|---|---|
| Startup aborted — port held | Exit code `1` with `EADDRINUSE` `errno -98` on stderr | Operator who launched it | Runbook R-1: identify the holder of port `3000`, stop a stale copy, relaunch |
| Unexpected termination | Process absent, no shutdown line in stdout, connection refused | Operator who launched it | Relaunch, then establish who or what signalled it |
| Process resident but not answering | Listening socket present, probe refused or non-`200` | Operator who launched it | Runbook R-2: confirm the listener, then relaunch |
| Output inconsistent with the code | More than one stdout line, or any stderr while serving | Operator, then change owner | Runbook R-3: verify the checkout at commit `5313c12` and the 14-line source |
| Off-host connection refused | Caller's TCP connect fails | Not an incident | Runbook R-4: designed behaviour of the loopback bind, no action |

| Escalation tier | Held by | Triggered when | Authority available |
|---|---|---|---|
| Tier 1 — launch operator | Whoever started the process | Any failed probe, non-zero exit or absent readiness line | Free the port and relaunch; no source change |
| Tier 2 — host owner | Whoever administers the machine | The port is held by a process that cannot be identified as a stale copy, or the fixture terminates repeatedly | Stop the competing process, or move the fixture to another host |
| Tier 3 — change owner | Whoever owns the source | The fault cannot be resolved without editing `server.js`, for example changing the literal address or port | Requires relaxing the README's instruction not to modify the checkout [README.md:2]; out of scope as the system stands |

Two boundaries in this ladder are firm. Tier 1 resolves every failure observed during this inspection — a held port, a terminated process and a refused probe — because all three share the same remedy, a relaunch. Tier 3 is not reachable under the project's own constraint, so an incident that genuinely requires a source change is an accepted, documented limitation rather than an escalation path that exists [README.md:2].

#### 6.5.5.3 Runbooks

Four runbooks cover every failure the system can produce. Each step is grounded in an observed behaviour or an exact observed string, and each states the verification that ends it.

| Runbook | Symptom | First action | Verification of recovery | Evidence |
|---|---|---|---|---|
| R-1 | Exit code `1`; stderr carries `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` | Identify and stop the process holding port `3000`, then relaunch | Exactly one readiness line on stdout, empty stderr, probe returns `200` / 14 bytes | observed exit `1`, `code: 'EADDRINUSE'`, `errno: -98`, `syscall: 'listen'` |
| R-2 | Probe refused, or no readiness line although launch was attempted | Confirm whether a listener exists on `127.0.0.1:3000`, then relaunch | Readiness line appears, probe returns `200` / 14 bytes | observed; [server.js:12-14] |
| R-3 | More than one stdout line, or any stderr while the process serves requests | Verify the source is unmodified, then separate the streams | Stdout holds exactly one line for the process lifetime | [server.js:13] is the only write site; 200 requests produced 1 line |
| R-4 | An off-host client cannot connect | Confirm the refusal is at the TCP layer, then record as expected | Not recoverable without a source change to the bind address | [server.js:3] binds loopback only |

**R-1 — startup fails because port 3000 is held.**

1. Confirm the symptom: exit code `1` and a stderr trace naming `EADDRINUSE` for `127.0.0.1:3000`, with `errno: -98` and `syscall: 'listen'`. These are the exact values observed from a second instance.
2. Identify the holder: `lsof -ti tcp:3000 -sTCP:LISTEN`. Where `lsof` is unavailable, read `/proc/net/tcp`, locate the entry whose local address is `0100007F:0BB8` in state `0A`, take its socket inode, and find the process whose `/proc/<pid>/fd` links to that inode. This procedure was used successfully during this inspection.
3. If the holder is a stale copy of this fixture, stop it. If it is another service, stop nothing and escalate to Tier 2.
4. Relaunch with `node server.js`, or `npm start` via npm's fallback.
5. Verify: stdout shows exactly `Server running at http://127.0.0.1:3000/` and stderr is empty; a probe returns `200` with a 14-byte body.
6. Do not attempt an alternate port. The address and port are module-level literals [server.js:3-4], so choosing another port is a source edit, which the README prohibits [README.md:2].

**R-2 — probe refused, or no readiness line.**

1. Determine whether a process is resident and listening on `127.0.0.1:3000`, using the port-to-PID procedure from R-1 step 2.
2. If nothing is listening, the process has terminated. Relaunch and wait for the readiness line before probing; a probe issued before the bind completes will be refused even on a healthy launch.
3. If a process is listening but the command line is not `node server.js`, the resident copy is not this checkout. Compare the command line before acting.
4. Re-probe and confirm `200` / 14 bytes.

**R-3 — output inconsistent with the source.**

1. The code writes exactly one line, once, from the listen callback [server.js:13]. It contains no other `console` call, no logger and no error handler, so additional stdout or any stderr cannot originate from the unmodified file.
2. Check the checkout: `git log --oneline -1` should show `5313c12`, `wc -l server.js` should report 14, and the only `console` occurrence should be line 13.
3. If the source differs, the incident is a modified checkout rather than a runtime fault; restore the file before further diagnosis.
4. If the source matches, another process is writing to the same stream. Separate the streams and re-observe.

**R-4 — off-host client refused.**

1. The bind is `127.0.0.1`, so no remote caller can connect [server.js:3]. The refusal happens at the TCP layer and no application code executes.
2. Confirm with a client-side connection failure such as `curl` exit code `7`.
3. Record as expected behaviour, not an incident. Resolving it would require changing the literal address or placing a proxy in front of the fixture, both of which are changes outside the checkout.

A fifth behaviour deserves a note in every runbook: termination by `SIGTERM` or `SIGINT` is immediate, with no drain, no shutdown message and no change to stdout — observed directly, with the port released within one second. A restart gap therefore produces no shutdown evidence, and its absence is not itself a fault.

#### 6.5.5.4 Post-Mortem Processes

No post-mortem process, template or incident record store exists, and the system retains nothing that would populate one. The evidence a post-mortem could work from is limited to what the two signals and the runtime's error output can supply.

| Post-mortem question | Answerable from evidence the system produces | Reason |
|---|---|---|
| Did the process start, and did the bind succeed? | Yes | The readiness line is present or absent, and the string is derived from the same constants passed to `listen` [server.js:12-13] |
| When did it start? | Only if the capturing pipeline stamped the record | The line carries no timestamp [server.js:13] |
| How long did it run, and how did it end? | Partly — a non-zero exit or `EADDRINUSE` trace is visible; a signal termination leaves nothing | No signal handler and no shutdown message [server.js:1-14]; observed silent `SIGTERM` |
| How many requests were served, and how slow were they? | No | Nothing is counted or timed; 200 requests left the log at one line |
| Which callers were affected, and when? | No | No request field is read or recorded [server.js:6-10] |
| Did memory or latency degrade before failure? | No, from the system; maybe from the host if it was sampled independently | No in-process series exists (§6.5.3.1) |
| Was the same fault seen before? | No | There is no incident store, and a single commit `5313c12` leaves no operational history to compare |

The complete timeline the system can produce for any incident is therefore two events: a launch attempt, and an end state. For the failure observed during this inspection that timeline was precisely `startup attempted` → `exit 1 with EADDRINUSE`, which is sufficient to identify the cause because the error names the port and the address. For any failure occurring after a successful start, the timeline collapses to `started` → `no longer running`, with nothing in between.

#### 6.5.5.5 Improvement Tracking

No improvement-tracking mechanism exists: no issue reference in the source, no TODO or FIXME marker, no changelog, no ADR, no backlog file and no linked tracker. A text search for `TODO`, `FIXME`, `XXX` and `HACK` across every tracked file returns zero matches.

| Improvement artefact | Present | Consequence | Evidence |
|---|---|---|---|
| Tracker integration or issue references in code | None | Follow-up work lives outside the repository | [server.js:1-14] carries no comment or reference of any kind |
| Inline TODO, FIXME, XXX or HACK markers | None | No known deficiency is recorded where a reader of the code would find it | zero matches across all tracked files |
| Changelog or release notes | None | Version `1.0.0` is the only marker, with a single commit behind it | [package.json:3]; `git log` shows `5313c12` only |
| Architecture decision records | None | Decisions such as the loopback bind and the fixed port are recorded only in the code itself | root inventory |
| Observability roadmap | None | Nothing states which signal would be added first, or that any is planned | [README.md:1-2] states only that the project is a test fixture not to be touched |

Because there is one source file, the improvement surface is small and entirely visible: every observability gap identified in this section closes inside the same 14 lines, in a clear dependency order. A request counter would be first, since it unlocks traffic volume, error rate and — once a time source is available — latency; a distinct health path would be second, so that liveness and readiness become separable and a probe stops depending on the constant body; a structured log record with a timestamp and a request identifier would be third, giving aggregation and post-mortem reconstruction something to work from. Each is a source change, so each currently conflicts with the instruction not to modify the checkout [README.md:2]; the value of recording the order here is that the first change to be authorised has a defined starting point rather than an open-ended survey.


### 6.5.6 Required Diagrams

The three required diagram classes are drawn below. None of them is produced by the system or maintained in the repository: they describe an architecture of two emitted signals, an operator-owned response path, and the maximum dashboard those signals can populate. Each diagram distinguishes what exists from what is absent, so a reader can see the monitoring topology and its gaps in one view.

#### 6.5.6.1 Monitoring Architecture

The architecture has three zones. The system emits exactly three signals, two of them observable from outside the process and one produced by the runtime at the process edge. The operator side holds the only components capable of observing them. The third zone names the five infrastructure components a monitoring architecture would consist of, none of which exists in the repository.

```mermaid
flowchart TB
    subgraph Emitted["Signals the system emits — server.js"]
        Ready["Readiness line on stdout<br/>once per successful launch<br/>server.js line 13"]
        Resp["Fixed response<br/>200 text/plain 14 bytes<br/>server.js lines 7-9"]
        Edge["Exit status and stderr trace<br/>raised by the runtime<br/>no application handler"]
    end
    subgraph OperatorSide["Operator-side observation — outside the repository"]
        Terminal["Launching terminal<br/>or captured stream"]
        Probe["HTTP GET probe on any path"]
        HostTools["Host process metrics<br/>ps, CPU and socket table"]
        Harness["Caller harness assertion<br/>expected versus received"]
    end
    subgraph NotPresent["Monitoring infrastructure not present in the repository"]
        MetricsEnd["Metrics endpoint or exporter"]
        LogPipe["Log framework or aggregation pipeline"]
        Tracer["Tracer SDK or trace collector"]
        AlertRule["Alert rules and notification router"]
        DashboardAsset["Dashboard asset or renderer"]
    end
    Ready --> Terminal
    Edge --> Terminal
    Resp --> Probe
    Probe --> Harness
    HostTools --> Harness
    Ready -.->|"never exported or parsed by the system"| MetricsEnd
    Resp -.->|"not counted, timed or bucketed"| MetricsEnd
    Ready -.->|"no levels, no timestamp, no shipper"| LogPipe
    Resp -.->|"no span created, no context read"| Tracer
    Edge -.->|"no rule evaluates it automatically"| AlertRule
    Resp -.->|"cannot serve HTML on any path"| DashboardAsset
```

**Figure 6.5-1 — Monitoring architecture.** Three emitted signals feed four operator-side observers; the six dashed links mark the instrumentation a monitoring architecture would require, none of which the repository contains.

The asymmetry the diagram makes visible is the important finding: every edge that carries data points outward to the operator, and none points to a component that aggregates, correlates or alerts on its own. Two of the three signals are only as durable as the terminal that received them — the readiness line exists in a captured stream or not at all [server.js:13], and the exit trace exists only on stderr of the failing process.

#### 6.5.6.2 Alert Flow

There is no automated alert flow, so the diagram traces the path a signal actually takes: from the failure that produces it, through detection by a human or a probe, to triage, recovery and verification. Every node in the route is owned by the operator, and the branch that terminates without a recipient is drawn explicitly.

```mermaid
flowchart TD
    Launch(["Operator launches node server.js"]) --> Bind{"Bind 127.0.0.1:3000 succeeds?"}
    Bind -->|"no"| TraceOut["Exit code 1 plus EADDRINUSE trace on stderr"]
    Bind -->|"yes"| ReadyLine["Readiness line printed once on stdout"]
    ReadyLine --> Serving["Process serves the fixed 200 response"]
    Serving --> ProbeAsk{"External probe answered 200?"}
    ProbeAsk -->|"yes"| Quiet["No alert condition<br/>probe latency recorded by the caller"]
    Quiet --> ProbeAsk
    ProbeAsk -->|"no"| Refused["Connection refused or response other than 200"]
    TraceOut --> DetectA["Detection: operator reads stderr<br/>no notification is sent"]
    Refused --> DetectB["Detection: probe run reports failure"]
    DetectA --> Route["Routing: no router exists<br/>same terminal, same person"]
    DetectB --> Route
    Route --> Triage["Triage per the failure-class table in 6.5.5.2"]
    Triage --> RunOne["R-1: free port 3000, then relaunch"]
    Triage --> RunTwo["R-2: confirm listener, then relaunch"]
    RunOne --> Verify["Verify: one readiness line,<br/>probe returns 200 with 14 bytes"]
    RunTwo --> Verify
    Verify --> Closed(["Incident closed by the operator"])
    TraceOut --> Orphan["No recipient at all when stdout and stderr<br/>are redirected to a file nothing watches"]
    Refused --> Orphan
    DetectA --> NoPaging["No paging, chat or email integration exists"]
    DetectB --> NoPaging
    NoPaging --> Route
```

**Figure 6.5-2 — Alert flow.** Detection is human or probe-driven, routing is the launching terminal, and recovery is an operator runbook step; the orphan branch is the case where redirection removes the only recipient.

Two properties of this flow matter for anyone relying on it. First, it is entirely synchronous with one person's attention: the process never notifies anyone, and the probe only reports to whatever runs it. Second, recovery never involves the application, because the only remedy that works is a relaunch — no state to repair, no failed dependency to wait out, no degraded mode to exit [server.js:1-14]; §6.1.4.5.

#### 6.5.6.3 Dashboard Layouts

No dashboard definition exists, and the process cannot serve one, so the layout below is the maximum panel set the system's signals can populate. It is arranged in three rows: availability, process footprint, and the panels that cannot be drawn because nothing feeds them. Each panel is labelled with its signal source, which for every drawable panel is outside the repository.

```mermaid
flowchart TB
    subgraph RowOne["Row 1 — Availability, from external probing"]
        PanelUp["Probe up or down<br/>source: GET on any path"]
        PanelRestart["Restart count<br/>source: readiness lines captured"]
        PanelStartFail["Startup failures<br/>source: non-zero exits and EADDRINUSE traces"]
    end
    subgraph RowTwo["Row 2 — Process footprint, from host sampling"]
        PanelLatency["Probe latency trend<br/>source: client round trip"]
        PanelRss["Resident memory trend<br/>source: ps sampling of the listening PID"]
        PanelThreads["Thread count<br/>source: ps sampling, expected 7"]
    end
    subgraph RowThree["Row 3 — Panels with no data source"]
        PanelTraffic["Request rate, verb mix, status mix, error ratio<br/>no server-side source exists"]
        PanelBusiness["Business and SLA panels<br/>no counter and no objective exists"]
        PanelTrace["Trace or waterfall panel<br/>no span exists to render"]
    end
    PanelUp --> Verdict["Operator reading:<br/>is the fixture serving the contract?"]
    PanelRestart --> Verdict
    PanelStartFail --> Verdict
    PanelLatency --> Verdict
    PanelRss --> Capacity["Operator reading:<br/>is the host footprint stable?"]
    PanelThreads --> Capacity
    PanelTraffic --> Gap["Declared blind spot,<br/>not a measured zero"]
    PanelBusiness --> Gap
    PanelTrace --> Gap
```

**Figure 6.5-3 — Dashboard layout.** Six drawable panels across the top two rows, each fed from outside the process, and three panels that must be shown as declared blind spots rather than as zero-valued series.

The third row carries the design rule. A dashboard that renders request rate or error ratio from this system would be plotting the monitor's own probe traffic and would look identical whether the fixture served one external request or a million, so those panels must be marked unsupported rather than wired to a fabricated source. A seventh panel set is worth adding if the operator has process control: a restarts-per-hour counter, since restarts — not requests — are the only quantity this system actually generates.

#### 6.5.6.4 Alert Threshold Matrix

No threshold is defined in the repository; the matrix below is proposed by this specification from measured behaviour, and the provenance column states what each value rests on. Thresholds are what an operator would configure in an external probe or host monitor, because nothing inside the system evaluates a condition — the source contains no branch of any kind [server.js:1-14].

| Signal | Proposed threshold | Meaning when breached | Provenance |
|---|---|---|---|
| Probe HTTP status | Any value other than `200` | The listener is serving something other than the contract — a foreign process on port `3000`, or a modified checkout | Contract at [server.js:7-9]; `200` observed for every verb, path and query string |
| Probe connection result | Refused immediately | No process is listening on `127.0.0.1:3000`; the fixture is down | observed refusal; recovery per R-2 (§6.5.5.3) |
| Probe response time | No response within 1000 ms | Event loop blocked or host stalled; 1000 ms is roughly 1,500× the slowest observed round trip, so it indicates a stall rather than load | observed 0.000273–0.000654 s over 20 sequential requests |
| Probe latency trend | Sustained above 50 ms | Investigate the host rather than the code; 50 ms is about 75× the instrumented mean and cannot arise from the handler's three statements | §2.4.2 mean of 0.063 ms; [server.js:7-9] |
| Readiness line presence | Absent within 5 s of launch | The bind never completed, so the address or port was unavailable | the line is written only from the listen callback [server.js:12-13] |
| Readiness line count | More than one per process lifetime | Output came from another process or from a modified source, since the unmodified file writes exactly one line | [server.js:13]; observed 1 line after 200 requests at 20-way concurrency |
| Process exit status | Any non-zero value | A startup fault occurred; `EADDRINUSE` is the observed case | observed exit `1` with `errno -98` |
| stderr content | Any bytes at all | Normal operation produces no stderr; bytes indicate a failure trace or a foreign writer | stderr empty in every successful run |
| Resident memory | Above 120 MB, or a monotonic rise across samples | Unexplained: the handler retains nothing between requests, so growth indicates another process or a source change | observed 47,752 → 57,868 KB; §2.4.2 records 57,968 → 61,164 KB after 2,000 requests |
| Thread count | Above 7 | Unexpected work inside the process; 7 was constant at idle and under load | probed this session with `ps -o nlwp` |

Two cautions belong with the matrix. Thresholds on latency are the weakest entries, because a client-measured round trip contains client and socket overhead that the server cannot influence, so a latency breach should be confirmed against the host before the checkout is suspected. And no threshold in the matrix can detect the failure a consumer cares about most — a wrong response body — except the status-and-body probe in the first two rows, which is why the body assertion is not optional.

| Figure | Diagram type | What it establishes | Owning sub-section |
|---|---|---|---|
| Figure 6.5-1 | Monitoring architecture flowchart | Three emitted signals feed four external observers; six instrumentation seams are absent | §6.5.6.1 |
| Figure 6.5-2 | Alert flow flowchart | Detection is human or probe-driven, routing is the terminal, recovery is a relaunch, and redirection can orphan the signal | §6.5.6.2 |
| Figure 6.5-3 | Dashboard layout flowchart | Six drawable panels, all fed from outside, and three blind spots that must not be rendered as zeros | §6.5.6.3 |
| Alert threshold matrix | Table, not a diagram | Ten operator-proposed thresholds, each with the measurement it rests on | §6.5.6.4 |


### 6.5.7 References

- `server.js` — the entire runtime and the source of every emitted signal: the core `http` import, the literal `hostname`/`port` constants, the three-statement handler returning `200` / `text/plain` / 14 bytes, and the listen callback that writes the single readiness line; basis for the applicability verdict, the logging and tracing findings, the health-check analysis and every proposed threshold (lines 1-14).
- `package.json` — manifest with zero dependency fields, no `engines` range and a placeholder `test` script; establishes that no monitoring package, logger or agent can be present, and that npm's `start` fallback explains the launch path (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3` with a single `""` root entry and no resolved packages, URLs or integrity hashes; confirms the absence of any collector, exporter or logging dependency (lines 1-13).
- `README.md` — the two-line fixture notice that establishes the project's role as a backprop-integration test target and the instruction not to modify the checkout, which bounds every remediation in §6.5.5 (lines 1-2).
- Repository root `` — the complete inventory of four tracked files and no sub-folders, establishing the absence of dashboard assets, alert rule files, runbook documents, pipeline definitions, supervisor units and infrastructure-as-code.
- Git history and branches — single commit `5313c12` ("Add files via upload"); branches `main`, `15_Dec`, `23-Oct`, `27-Oct` and `26_nov_2026` show no diff against `15_Dec`, so no monitoring asset exists on any branch.
- Cross-referenced specification sections: §2.4.2 (instrumented baseline of 15,875 requests/s, 0.063 ms mean latency, RSS 57,968 KB idle and 61,164 KB after 2,000 requests), §4.3.2 (runtime parser rejections `400` and `431`), §5.4.1 and §5.4.2 (observability and logging absences), §5.4.5 (no performance objective defined) and §5.4.6 (restart-only recovery), §6.1.1 (single-component determination), §6.1.3.1, §6.1.3.3 and §6.1.3.5 (scaling limits, resource footprint, capacity guidance), §6.1.4.5 (binary availability, no degraded mode).
- Runtime probes executed against this checkout: exactly one stdout line and empty stderr per successful launch; `200` / `text/plain` / `Content-Length: 14` for `GET`, `POST`, `PATCH` and `DELETE` and for `/`, `/healthz`, `/metrics`, `/does/not/exist` and `/?a=1`; `HEAD` returning `200` with a suppressed body; `/healthz` answered in 0.000613 s; 200 requests at 20-way concurrency all returning `200` with the log still at one line; sequential `curl` totals of 0.000273 s minimum, 0.000386 s median and 0.000654 s maximum over 20 requests; RSS 47,752 KB and 7 threads at idle, 57,868 KB and 7 threads after 200 requests; a second instance exiting `1` with `EADDRINUSE`, `errno -98`, `syscall: 'listen'`; and `SIGTERM` terminating the process with no shutdown line and the port released within one second.
- Text searches across every tracked file, used to establish absence positively rather than by omission: `counter`, `histogram`, `gauge`, `prometheus`, `exporter`, `health`, `healthz`, `readyz`, `metrics`, `traceparent`, `span`, `logger`, `winston`, `pino`, `morgan`, `sentry`, `datadog`, `newrelic`, `alert`, `dashboard`, `grafana`, `sla`, `slo`, `on-call`, `pagerduty`, `process.env`, `process.hrtime`, `setTimeout`, `setInterval`, `Date.now`, `TODO`, `FIXME`, `XXX` and `HACK` all return zero matches; `console` returns exactly one, at `server.js:13`. Log-level keywords `debug`, `info`, `warn`, `fatal`, `severity` and `level` return zero matches, and `error` appears once, in the npm placeholder test message at `package.json:7`, never in a logging call.
- No external web sources were used. Every statement in this section rests on the repository files above and on the runtime probes listed here.


## 6.6 Testing Strategy

### 6.6.1 Applicability Determination

**Detailed Testing Strategy is not applicable for this system.**

The repository holds four tracked files, one of which is executable: a 14-line `server.js` that binds `127.0.0.1:3000` and answers every request with `200`, `Content-Type: text/plain` and a 14-byte constant body [server.js:1-14]. There is no test framework, no test file, no fixture, no coverage configuration and no pipeline anywhere in the tree or in any commit on any branch, and `npm test` runs the npm-init placeholder that prints `Error: no test specified` and exits `1` [package.json:7]. The verdict rests on what the code can and cannot do, not merely on the absence of test assets: a suite has nothing to vary, nothing to stub and nothing to seed.

| Applicability criterion | Finding in this repository | Evidence |
|---|---|---|
| Executable behaviour under test | One file, one handler, three literal statements, no exports | [server.js:1-14]; `require('./server.js')` returns `{}` |
| Decision or branch to exercise | None — the source contains no `if`, `else`, `switch` or ternary | [server.js:1-14]; §5.4.3 |
| Request-derived input | None — `req` is declared and never read; method, path, headers, query and body have no effect | [server.js:6-10]; identical `200`/14 bytes observed for `GET`, `HEAD`, `POST`, `PATCH`, `DELETE` and `TRACE` on `/`, `/nope?q=1` and `/p1`–`/p20` |
| Outbound dependency to stub or mock | None — the only import is the core `http` module | [server.js:1]; zero dependency entries in [package.json:1-11], [package-lock.json:6-12] |
| Persisted state to seed, migrate or clean | None — no driver, no filesystem call, no file written | [server.js:1-14]; §6.2 |
| Second component to integrate against | None — one process, one listening socket, no peer and no broker | [server.js:12]; §6.1.1 |
| UI, markup or client asset | None — every path returns `text/plain` with a constant body | [server.js:7-9] |
| Test framework or test dependency | None declared and none locked; no `devDependencies` field exists | [package.json:1-11]; `npm ls --depth=0` reports an empty tree |
| Test asset in the tree | None — no test file, fixture, snapshot, mock, config or coverage file in any commit | root inventory; union of tracked paths across all refs |
| Effective test script | None — the placeholder exits `1` by construction | [package.json:7]; observed exit code `1` |
| CI gate that could enforce a strategy | None — no workflow, pipeline or runner configuration file | §3.6.4 |

#### 6.6.1.1 Testable Surface and Reader's Map

Each mandated area requires a substrate — an importable unit, a second component, a user journey, a pipeline, an objective. The table records what each finds here and where this section answers it.

| Required area | Substrate it needs | Verdict as built | Answered in |
|---|---|---|---|
| Unit testing | Importable units with injectable seams | No seam: loading the module binds the port as a side effect and exports nothing, so one process-level contract suite is the whole of it | §6.6.2 |
| Integration testing | Two or more components, or an external system to talk to | One boundary only — caller to fixture over loopback HTTP — and nothing inside the process to integrate | §6.6.3 |
| End-to-end testing | A journey spanning steps, plus a UI or client to drive | One request and one response, no UI; five launch-to-termination journeys exhaust the observable surface | §6.6.4 |
| Test automation | A pipeline, triggers and reporting consumers | No workflow file and no runner configuration; the built-in Node.js runner makes a suite runnable manually | §6.6.5 |
| Quality metrics | Objectives and thresholds to measure against | No coverage target, success rate, latency threshold or gate is defined in the repository | §6.6.6 |
| Diagrams | An architecture with components to relate | Two actors — the test process and the fixture process — and the signals that cross between them | §6.6.7 |

Four properties remain worth asserting exactly, because each is a promise an edit could silently break. They are the entire subject of the basic suite in §6.6.2.

| Property | Assertion that establishes it | Observed value | Evidence |
|---|---|---|---|
| Response contract | Status, content type and body bytes on any path | `200`; `text/plain` with no `charset`; body `Hello, World!` plus a newline, 14 bytes | [server.js:7-9]; header block and byte dump inspected |
| Listener identity | IPv4 loopback only on port `3000`, one instance per host | Off-host connection to the host's own address refused (`curl` exit `7`); `http://[::1]:3000/` refused; a second instance exits `1` with `EADDRINUSE` | [server.js:3-4], [server.js:12]; observed |
| Startup and exit edge | Exactly one readiness line; no shutdown output | One stdout line per launch, still one line after 20 concurrent requests; `SIGTERM` ends the process with wait status `143` and adds nothing | [server.js:12-13]; observed |
| Packaging invariants | No dependencies declared or locked | `npm ls` reports `hello_world@1.0.0` with `└── (empty)`; the lockfile has one `""` root entry and no `resolved` or `integrity` value | [package.json:1-11], [package-lock.json:6-12]; observed |

Two manifest entries are defective rather than absent, and a suite must not paper over them: `main` names `index.js`, which does not exist in the checkout [package.json:5], and `test` is the placeholder that always fails [package.json:7]. Both are recorded as defects in §2.4.5 and are re-baselined nowhere.

#### 6.6.1.2 Why a Multi-Level Strategy Would Cost More Than It Protects

1. **The activatable surface is eleven statements.** Counting non-blank lines, `server.js` contains one `require`, two constants, one `createServer` call, three response statements and one `listen` call with its logging callback [server.js:1-14]. Every level of a conventional strategy — unit, contract, integration, E2E, performance, soak, security — would point at the same three statements and assert the same three values.
2. **Determinism is total.** The response cannot vary with input, time, load or history, because the handler reads nothing and retains nothing [server.js:6-10]. Twenty concurrent requests to twenty distinct paths returned exactly one unique body of 14 bytes, so there is no flake surface for a layered strategy to defend against.
3. **The checkout is marked off-limits.** `README.md` states "test project for backprop integration. Do not touch!" [README.md:2]. Installing a runner, adding a `test/` directory or repointing the `test` script are all edits to the checkout, so everything below is documented as a proposed harness that uses only the runtime already present and is never applied to the repository as it stands.

#### 6.6.1.3 What Would Change the Verdict

The strategy becomes applicable at the first of the following. Each row names the area that would stop being a verdict and become a plan.

| Change to the system | Areas it would activate | Why |
|---|---|---|
| A request-derived response — a path, verb or header that alters the outcome | Unit (§6.6.2), API testing (§6.6.3.2) | The first branch creates an input space that needs case partitioning and a coverage target |
| An outbound call or a datastore | Integration (§6.6.3), external mocking (§6.6.3.4), performance (§6.6.4.4) | A dependency adds latency, failure modes and state a suite must control and a contract test cannot |
| A configuration surface — env-driven host or port | Environment management (§6.6.3.5), parallel execution (§6.6.5.3) | Variable ports would remove the fixed-`3000` serialization constraint recorded in §6.6.5.3 |
| A non-loopback bind or TLS termination | Security testing (§6.6.3.6), E2E (§6.6.4.1) | Reachability and transport assertions become meaningful and the off-host refusal case inverts |
| A UI, HTML body or client asset | E2E and cross-client testing (§6.6.4.1, §6.6.4.5) | A rendered surface needs automation and client coverage a `text/plain` body cannot exercise |
| A pipeline, an in-workspace test script, or a published coverage target | Automation (§6.6.5), metrics and gates (§6.6.6) | Gates need a runner and objectives that do not exist in the repository |


### 6.6.2 Unit Testing

The basic unit-testing approach uses only what the installed runtime already provides: the `node:test` runner, `node:assert/strict`, `node:child_process` to launch the fixture and `node:http` to probe it. Nothing is installed, nothing is added to the manifest, and the checkout is left byte-identical — verified by an empty `git status --porcelain` after every probe in this section.

The "unit" needs defining, because the conventional one does not exist. `server.js` exports nothing and starts listening as a side effect of being loaded: `require('./server.js')` returned `{}` and bound `127.0.0.1:3000` [server.js:12-14]. The unit of test is therefore **the process and its published behaviour**, and the only surface through which its behaviour can be observed is the HTTP response plus the two process edges (stdout on start, exit status on stop). That is a constraint of the code as written, not a preference.

#### 6.6.2.1 Frameworks and Tools

| Tool or flag | Availability in this environment | Role in the suite | Evidence |
|---|---|---|---|
| `node:test` | Built in — exports `test`, `describe`, `it`, `before`, `after`, `beforeEach`, `afterEach`, `mock`, `snapshot`, `skip`, `todo`, `only`, `run` | Suite, lifecycle hooks, built-in mock API | module loaded on Node.js `v22.23.5`; exports enumerated |
| `node:assert/strict` | Built in | All value assertions | `assert` module present; keys include `equal`, `deepEqual`, `ok`, `AssertionError` |
| `node:child_process` | Built in | `spawn` the fixture once per suite, so start and exit are real | verified by a running pattern, §6.6.2.7 |
| `node:http` | Built in | Probe client that exposes status, headers and raw body | verified requests |
| `node --test` | Built in | Discovery, execution, TAP summary, exit code | two-test run: `# tests 2`, `# pass 2`, `# fail 0`, exit `0` |
| `--test-reporter=junit` | Built in | Machine-readable report for a pipeline | produced well-formed `<testsuites>`/`<testcase>` XML, exit `0` |
| `--test-reporter=lcov` | Built in | Coverage tracefile for any lcov consumer | produced `TN:`, `SF:`, `FN:` records |
| `--experimental-test-coverage` with `--test-coverage-lines`, `--test-coverage-branches`, `--test-coverage-functions`, `--test-coverage-include` | Built in | Coverage measurement and threshold enforcement | §6.6.2.4 |
| `--test-concurrency`, `--test-shard`, `--test-timeout`, `--test-force-exit`, `--test-name-pattern`, `--test-skip-pattern`, `--test-only`, `--test-update-snapshots` | Built in | Sequencing, bounding and selecting runs | flags present in `node --help`; behaviour verified in §6.6.2.4 and §6.6.5.3 |
| Jest, Mocha, Vitest, AVA, `tap`, SuperTest, Chai, Sinon, nyc, c8, Playwright, Cypress, Puppeteer | **Not present** — no devDependency field exists and no package is locked | None; adopting one is a manifest edit | zero matches for any of these names across every tracked file; [package.json:1-11], [package-lock.json:6-12] |

One edit is a precondition for any of this to run under `npm`: the `test` script must be repointed from the placeholder to the built-in runner, for example `node --test test/`. That is a change to `package.json:7` and therefore conflicts with the README's instruction not to modify the checkout [README.md:2]; it is recorded as a proposed change and was not applied.

#### 6.6.2.2 Test Organization Structure

No test directory exists today. The proposed structure follows the four testable properties in §6.6.1.1 and separates suites by whether they own the fixed port, because that is the organising constraint (see §6.6.5.3).

| Path (proposed) | Contents | Owns port `3000` | Requirement anchor |
|---|---|---|---|
| `test/contract.test.js` | Response-contract assertions against a spawned child: status, content type, body bytes, method and path invariance | Yes — one child, one bind | F-001-RQ-001 … F-001-RQ-005 |
| `test/lifecycle.test.js` | Readiness line once, `EADDRINUSE` on a duplicate start, silent `SIGTERM`, port released | Yes — two sequential binds | F-002-RQ-001 … F-004, F-003-RQ-003, F-003-RQ-004 |
| `test/packaging.test.js` | Manifest and lockfile invariants: no dependency keys, empty `npm ls`, no `resolved`/`integrity`, stale `main`, placeholder `test` | No — reads files, starts nothing | F-004-RQ-001 … F-004-RQ-004 |
| `test/helpers/spawn-server.js` (proposed) | Readiness wait, `after`-hook termination, port-release wait — shared by the two binding suites | No — imported by them | — |

Three rules keep the layout honest for this system: one suite per process-level property rather than per source function (there are no functions to enumerate); no suite may bind `3000` concurrently with another; and no suite may import `server.js` into the runner process unless it accepts the runner-hang trade-off documented in §6.6.2.4.

#### 6.6.2.3 Mocking Strategy

There is nothing to mock. The system performs no outbound call, reads no datastore, consults no clock, reads no environment variable and generates no randomness [server.js:1-14], so every conventional mocking need is absent rather than satisfied by a stub. What remains is a single seam: the module-load side effect.

| Mocking need | Available approach in this system | Verdict |
|---|---|---|
| Downstream HTTP or service client | No client exists to intercept | Not applicable — verified zero egress [server.js:1] |
| Database, cache or queue | No driver, no connection string, no client library | Not applicable |
| Clock, timers or time zone | No `setTimeout`, `setInterval`, `Date.now` or `Date` usage in the source | Not applicable; the `Date` response header is runtime-generated and is excluded from assertions (§6.6.2.6) |
| Filesystem, environment or secrets | No `fs` call, no `process.env`, no secret in the tree; `PORT`/`HOST`/`--port` are ignored | Not applicable |
| The HTTP server itself | Do **not** stub `http.createServer` for contract assertions — that replaces the system under test with a fake and proves nothing about `server.js` | Isolate by process, not by stub |
| Observing the module's single side effect in-process | `t.mock.method(http, 'createServer')` intercepts the core-module call: verified `callCount() === 1`, followed by `t.mock.restoreAll()` | Usable when a test must prove *that* `createServer` was called; unnecessary for behaviour tests |
| A competing listener to provoke `EADDRINUSE` | Start a real second instance rather than simulating one | Verified: exit `1`, `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` |

The practical rule is therefore: **no mocks, one real child process per suite.** Process isolation supplies what a mocking framework would otherwise supply — a clean module state, a fresh bind and a genuine exit code — and it costs one `spawn` call.

#### 6.6.2.4 Code Coverage Requirements

Coverage tooling exists in the runtime and reports a different number depending on how the fixture is loaded. Both modes were measured, and the difference determines which mode a coverage target can rest on.

| Measurement mode | What is instrumented | `server.js` in the report | Runner behaviour |
|---|---|---|---|
| Black-box — `spawn` the fixture as a child | Only the code inside the runner process | Absent from the report; child-process code is invisible | Exits normally after the tests; report lists only the test file |
| In-process — `require('./server.js')` in the test | The fixture's module, because it loads inside the runner | `server.js` at `100.00` line, `100.00` branch, `100.00` funcs with `--test-coverage-include='**/server.js'` | **Never exits** without `--test-force-exit`, because the live listener keeps the event loop alive; a 10-second cap killed it with exit `124` |

| Coverage control | Verified behaviour | Consequence for this suite |
|---|---|---|
| Threshold flags `--test-coverage-lines`, `--test-coverage-branches`, `--test-coverage-functions` | A run against a partly covered module printed `Error: 66.67% branch coverage does not meet threshold of 100%.` and exited `1` | Thresholds are enforceable without any dependency |
| Accepted threshold range | `--test-coverage-lines=101` was rejected with `ERR_OUT_OF_RANGE` | Values are integers `0`–`100` |
| `--test-force-exit` | Ends the run once tests finish even with an open listener | Required for in-process mode |
| `--experimental-test-coverage` maturity | Flag carries the `experimental-` prefix in `v22.23.5` | Pin the runtime when citing coverage numbers (§6.6.6.1) |

The requirement proposed for this system is **100% line, branch and function coverage of `server.js` under the in-process mode, with `--test-force-exit`**, plus **100% execution of the contract case matrix** in §6.6.2.7. The first is trivial to reach and nearly worthless as a defect detector — a suite that changed the greeting to `Goodbye` would still report 100% — so the body assertion, not the percentage, is the real gate. The second is where the protection lives.

#### 6.6.2.5 Test Naming Conventions

| Element | Convention | Example |
|---|---|---|
| File name | `<subject>.test.js`, lower-case subject, under `test/` | `contract.test.js` |
| Suite name | `<requirement group> — <subject>` | `F-001 — response contract` |
| Test title | `<request> returns <expected observable with its value>` | `GET / returns 200 text/plain with the 14-byte greeting` |
| Case identifier | `UT-<nn>` prefix in the title for matrix traceability | `UT-04 — POST /nope with an Authorization header returns the same 14 bytes` |

Titles state the expected value rather than the mechanism, so a failing run names both the broken promise and the requirement it belongs to without the reader opening the source. The requirement identifiers are the ones fixed in §2.5, which lets a failure be traced to a line in `server.js` and to a row in the traceability matrix.

#### 6.6.2.6 Test Data Management

There are no fixtures, no seed rows, no environment files and no recordings: the only data is four expected values, each copied from a line of the source, plus a short list of runtime-generated values that must **not** be asserted.

| Data item | Value held by the suite | Rule | Source |
|---|---|---|---|
| Expected body | `Hello, World!` followed by a newline — 14 bytes | Assert the exact string **and** the byte length; a trailing newline is part of the contract | [server.js:9]; byte dump confirms 14 bytes ending `0a` |
| Expected content type | `text/plain` | Assert exact equality: no `charset` parameter is emitted | [server.js:8]; header inspection |
| Expected status | `200` | Assert the numeric status, on every verb and path tested | [server.js:7] |
| Expected target | host `127.0.0.1`, port `3000` | Hard-code from the constants; no environment override exists to vary them | [server.js:3-4] |
| Readiness string | `Server running at http://127.0.0.1:3000/` | Wait for this exact substring before the first request; never substitute a fixed sleep | [server.js:13] |
| Excluded from assertions | `Date`, `Connection`, `Keep-Alive`, stack-trace text | Runtime-generated and version-dependent; asserting them would make the suite a test of the Node.js version, not of the fixture | [server.js:1-14] sets none of them; assumption A-04 in §2.4.6 |

The exclusion list is the data-management decision that matters most. Every observed header other than `Content-Type` and `Content-Length` is added by the runtime rather than the application, so a suite that pinned them would fail on a future Node.js release while the fixture behaved identically.

#### 6.6.2.7 Example Test Patterns and Case Matrix

The verified pattern is one `before` hook that spawns the fixture and waits for the readiness line, one `after` hook that terminates it, and tests that assert the response contract. The two snippets below are the load-bearing parts; a suite built this way reported `# tests 2`, `# pass 2`, `# fail 0` in 78.98 ms.

```javascript
const child = spawn(process.execPath, ['server.js'], { stdio: 'pipe' });
await waitForLine(child.stdout, 'Server running at http://127.0.0.1:3000/');
```

```javascript
assert.equal(res.statusCode, 200);
assert.equal(res.headers['content-type'], 'text/plain');
assert.equal(body, 'Hello, World!\n'); // 14 bytes, server.js:9
```

| Case | Condition exercised | Expected observable | Requirement |
|---|---|---|---|
| UT-01 | `GET /` on a freshly started instance | `200`, `text/plain`, 14-byte body, `Content-Length: 14` | F-001-RQ-001 … 003 |
| UT-02 | `HEAD /` | `200` with the same headers and no body | F-001-RQ-005 |
| UT-03 | `POST /nope?q=1` with `Authorization`, `Cookie` and a body | Byte-identical `200`/14 response — request fields ignored | F-001-RQ-004 |
| UT-04 | `PATCH`, `DELETE`, `TRACE` on arbitrary paths | `200` and the same 14 bytes for each | F-001-RQ-004 |
| UT-05 | Two requests on one keep-alive connection | Both `200` with 14 bytes; connection reused | F-001-RQ-005 |
| UT-06 | Startup stream capture | Exactly one line, byte-identical to the literal; empty stderr | F-003-RQ-003 |
| UT-07 | Second instance while the first is bound | Exit `1`, `EADDRINUSE` on stderr, no readiness line, first instance unaffected | F-002-RQ-004 |
| UT-08 | `SIGTERM` to the running child | Process ends (wait status `143`), no shutdown line, port released | F-003-RQ-004 |
| UT-09 | Connection to the host's own address and to `[::1]` | Both refused — loopback IPv4 only | F-002-RQ-002 |
| UT-10 | Manifest and lockfile read | No dependency fields; empty `npm ls`; no `resolved`/`integrity` entry | F-004-RQ-002, F-004-RQ-003 |

Cases UT-01 to UT-09 each required a spawned or in-process instance during verification, so they exercise the source as it actually runs. UT-10 is a static read and can run in any shard without touching the port.


### 6.6.3 Integration Testing

Integration testing for this system is one boundary wide: a caller on the same host talks HTTP to the fixture over loopback. There is no second component inside the process, no service to call, no datastore to reach and no broker to publish to, so nothing can be integrated that is not already in the same 14-line file [server.js:1-14]. What follows documents that single boundary, the API assertions that verify it, and the environment rules a caller-side suite must respect.

#### 6.6.3.1 Service Integration Test Approach

| Integration boundary | Exists | How the suite exercises it | Evidence |
|---|---|---|---|
| Caller process → fixture over loopback TCP and HTTP | Yes — the only integration | Run the fixture as a real child process and probe it with a real HTTP client; no stubs, no fakes | [server.js:3], [server.js:12]; verified request/response cycle |
| Fixture → downstream HTTP service | No | Nothing to exercise; the process opens no outbound connection | [server.js:1] is the only import; zero egress observed |
| Fixture → datastore or cache | No | Nothing to seed or verify | §6.2 |
| Fixture → message broker or queue | No | No producer, no consumer, no subscription | zero dependency entries [package.json:1-11] |
| Fixture → identity provider or secret store | No | No credential is read or validated | §5.4.4 |

The approach that follows from this table is **black-box process integration**: start the fixture the way an operator or a caller would (`node server.js`), wait for the readiness line, then assert the published contract from outside. Testing it in-process with stubs would test a harness that the production path never uses, and would miss both process edges that carry real risk — the bind and the exit.

#### 6.6.3.2 API Testing Strategy

The API is a single operation with no parameters: every method and path resolves to the same handler, and `req` is never read [server.js:6-10]. The strategy is therefore an assertion matrix over one response, applied across the inputs that a caller could vary, rather than a set of endpoint cases.

| Contract attribute | Assertion | Observed value | Evidence |
|---|---|---|---|
| Status line | Exact `200` | `HTTP/1.1 200 OK` for `GET`, `HEAD`, `POST`, `PATCH`, `DELETE`, `TRACE` and `OPTIONS` | header dumps inspected |
| Content type | Exact `text/plain`, no parameters | `text/plain` — no `charset` | [server.js:8]; header dump |
| Body | Exact 14 bytes ending in a newline | `Hello, World!` plus `\n`; 14 bytes on every one of 20 concurrent distinct paths | [server.js:9]; byte dump and `wc -c` |
| Framing | `Content-Length: 14` present, `Transfer-Encoding` absent | Single non-chunked write, because `res.end` is called once | [server.js:9]; header dump |
| Header set beyond the contract | No CORS, cookie, security or cache header emitted | Only `Content-Type`, `Date`, `Connection`, `Keep-Alive` and `Content-Length` appear | `OPTIONS` with `Origin` and `Access-Control-Request-Method` returned `200` with no `Access-Control-*` header |
| Method and path invariance | Identical bytes for every verb and path tried | `POST /nope?q=1` with an Authorization header and a body returned the same `200`/14 bytes as `GET /` | observed |
| Parser-level rejections | Malformed frames answered by the runtime, not the application | `400` and `431` with `Connection: close` | §4.3.2; [server.js:1-14] has no parser code |

Two negative assertions matter as much as the positive ones. The absence of a `charset` parameter means a value that compares equal as a string is genuinely equal rather than equal-after-parsing, and the absence of `Transfer-Encoding` means the response length is knowable before the body arrives — the property a caller's byte comparison depends on.

#### 6.6.3.3 Database Integration Testing

Not applicable, and structurally so rather than by omission.

| Database test concern | Status | Evidence |
|---|---|---|
| Driver, ORM or client library to configure | None — no dependency is declared or locked | [package.json:1-11], [package-lock.json:6-12] |
| Schema, migration or seed step | None — no SQL, schema or migration file exists in any commit | root inventory; union of tracked paths across all refs |
| Connection string, pool or credential | None — no environment read, no secret in the tree | [server.js:1-14] |
| Transactional assertion or rollback | None — the handler writes nothing and retains nothing | [server.js:6-10]; §6.2 |
| Cleanup between tests | Not required — the process holds no state and opens no data file | §6.2.4 |

A suite that seeded a datastore for this fixture would be testing infrastructure the system does not have, and its teardown would have nothing to undo.

#### 6.6.3.4 External Service Mocking

Not applicable: the fixture calls nothing, so nothing needs simulating. The two non-application actors in the exchange are the operating system and the Node.js runtime, and both are used for real — the suite spawns a genuine process, binds a genuine socket and receives a genuine `SIGTERM`.

| Mocking need | Resolution in this suite | Evidence |
|---|---|---|
| Remote HTTP endpoint | None exists to stub; the process never dials out | [server.js:1]; no client, `net` or `dns` usage in the tree |
| Payment, identity or notification provider | None declared in the manifest | [package.json:1-11] |
| Clock or time service | No timer or time source is consulted | [server.js:1-14] |
| A held port, to provoke a startup failure | Start a **second real instance** rather than a fake; the observed result is exit `1` with `EADDRINUSE` | observed |
| An off-host client, to prove the loopback bind | Connect from the host's own non-loopback address; refused with `curl` exit `7` | observed |

#### 6.6.3.5 Test Environment Management

| Environment concern | Requirement for a reproducible run | Evidence |
|---|---|---|
| Runtime version | Record and pin the Node.js version used, because no `engines` range exists to constrain it | `v22.23.5` observed; `engines` absent from [package.json:1-11]; assumption A-03 |
| Installation step | None — no package is declared, so no `npm install` and no `node_modules` are needed | `npm ls --depth=0` reports an empty tree |
| Network access | None required for the suite or the fixture | zero dependencies; no outbound call |
| Port availability | Exclusive use of `127.0.0.1:3000` per host; a second bind fails rather than falling back | [server.js:3-4]; `EADDRINUSE` observed |
| Configuration | None — `PORT`, `HOST` and `--port` are all ignored by the code | §2.4.1; constants only |
| Isolation between suites | One owning suite at a time, or partition by whether a suite binds the port | §6.6.5.3 measurement |
| Teardown | `SIGTERM` the child, wait for the port to be released, then assert stdout still holds one line | wait status `143`; port free within one second |
| Workspace cleanliness | `git status --porcelain` must be empty after the run | empty after every probe in this section |
| Host capability | The parallel headroom is not the constraint; the fixed port is | 80 CPUs, `availableParallelism()` reporting `8` |

#### 6.6.3.6 Security Testing Requirements

Security verification for this system is a set of negative assertions — the suite proves that controls which do not exist are genuinely absent, and that the one control which does exist (the loopback bind) holds. Each is a one-request or one-connection check.

| Control | Test assertion | Expected result | Evidence |
|---|---|---|---|
| Network exposure | Connect from the host's non-loopback address and to `[::1]` | Both refused (`curl` exit `7`) | [server.js:3]; observed |
| Transport encryption | Attempt a TLS handshake against port `3000` | Fails as a protocol error (`curl` exit `35`, wrong version number); plaintext only | [server.js:1] imports no TLS module |
| Authentication | Send `Authorization: Bearer …` and `Cookie:` headers | Ignored; response byte-identical to an anonymous request | [server.js:6-10] reads no header |
| Authorization | Request privileged-looking paths such as `/admin/x` | Same `200`/14 bytes; no role, scope or policy exists | §5.4.4 |
| CORS | `OPTIONS` with `Origin` and `Access-Control-Request-Method` | `200` with **no** `Access-Control-*` header | observed |
| Parser hardening | Malformed request line; oversized header block | Runtime answers `400` or `431` with `Connection: close`; process keeps serving | §4.3.2; the application contributes no parser |
| Secret exposure | Text search of every tracked file for credential-shaped content | Zero matches; the only strings are the two address constants and the greeting | [server.js:1-14]; manifest and lockfile hold no secret |
| Supply chain | Verify the dependency surface | Empty tree; lockfile carries no `resolved` URL and no `integrity` hash because nothing is locked | [package-lock.json:6-12]; `npm ls` output |
| Information disclosure | Inspect stderr output on a startup failure | A full runtime stack trace including internal paths — host-local only, and the sole disclosure path | `EADDRINUSE` trace observed |
| Rate limiting | Send a burst of requests | No `429` or `503` at any rate; the process is unbounded, and the loopback bind confines the exposure to the host | observed; §2.4.4 |

One assertion must be written carefully: the loopback check belongs in the suite as a **refusal** test, not as a reachability test. A suite that only proved `127.0.0.1` answers would pass even if the bind were widened to `0.0.0.0`, which is the single most consequential regression this fixture could suffer.


### 6.6.4 End-to-End Testing

End-to-end testing collapses to five journeys, because the system has exactly one user-visible step: a caller sends a request and receives a constant response. Each journey starts and ends at process boundaries — launch, serve, terminate — and each was performed against this checkout, so the expected values below are observed rather than assumed.

#### 6.6.4.1 End-to-End Test Scenarios

| ID | Journey | Expected observable | Evidence basis |
|---|---|---|---|
| E2E-1 | Operator launches `node server.js`; caller sends `GET /`; operator sends `SIGTERM` | One readiness line on stdout; `200` with `text/plain` and 14 bytes; process ends on the signal (wait status `143`) with no shutdown output; port released | [server.js:12-14]; observed end to end |
| E2E-2 | A second instance is launched while the first is bound | Second exits `1` with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`; the first keeps serving `200`/14 bytes | observed; [server.js:12] has no `error` listener |
| E2E-3 | A caller on another host, or over IPv6 loopback, connects | Connection refused (`curl` exit `7`) in both cases; no application code runs | [server.js:3]; observed |
| E2E-4 | A malformed frame is followed by a valid request | Runtime answers `400` with `Connection: close`; the next request still returns `200`/14 bytes; stdout unchanged | §4.3.2; process survival per §5.4.3 |
| E2E-5 | Twenty callers request twenty distinct paths concurrently | Twenty `200` responses, one unique body of 14 bytes, stdout still one line | observed: 20 requests via `xargs -P 20`, one unique checksum |

Two journeys are deliberately excluded. A "greeting changes" journey cannot exist, because the body is a source literal and altering it is a code change rather than a test scenario [server.js:9]. A "recovery after failure" journey cannot exist either, because there is no supervisor, no replica and no degraded mode — recovery is an operator relaunch, documented in §5.4.6 and §6.5.5.3.

#### 6.6.4.2 UI Automation Approach

Not applicable. The system serves no markup, no script and no stylesheet: every path returns `text/plain` with a 14-byte constant body, so there is no document object model, no render tree and no screenshot target for a browser automation tool [server.js:7-9]. No bundler, JSX/TSX file, CSS asset or static directory exists in the tree to serve, and no browser automation dependency is declared.

| UI automation element | Status | Why |
|---|---|---|
| Browser driver or headless browser | None needed | No HTML is ever produced; `Content-Type` is `text/plain` for every request |
| Selector or component-object model | None possible | The body is a constant string with no structure to locate |
| Visual or screenshot regression | None possible | A 14-byte text body has no rendering variance to capture |
| Client-side state or navigation | None | No route, no cookie, no redirect and no client script |
| Closest available substitute | An HTTP client assertion | A `GET` with status, header and byte assertions covers everything a browser could observe here; a `HEAD` probe sees only headers, and observed `Content-Length` absent from the `HEAD` response, so body assertions require `GET` |

#### 6.6.4.3 Test Data Setup and Teardown

Setup and teardown are process operations, not data operations. Nothing is seeded, copied, generated or restored, because the fixture holds no state and reads no input file [server.js:1-14].

| Phase | Step | Expected result | Rationale |
|---|---|---|---|
| Setup | Check out commit `5313c12` and record `node --version` | Four files present; runtime version captured with the result | No `engines` field pins the runtime, so the version is part of the evidence (A-03) |
| Setup | Confirm port `3000` is free | No listener on `127.0.0.1:3000` | A foreign holder produces a startup failure indistinguishable from an application fault (E2E-2) |
| Setup | Spawn `node server.js` with piped stdout and stderr | Process resident | The fixture is the only artifact; there is no build or install step |
| Setup | Wait for the readiness line, then probe | Readiness string observed before the first request | A probe issued before the bind is refused even on a healthy launch, which is the main flake source (§6.6.5.6) |
| Teardown | Send `SIGTERM`, then await exit | Wait status `143`; no additional stdout | [server.js:1-14] registers no signal handler, so termination is immediate and silent |
| Teardown | Confirm the port is released, then assert workspace cleanliness | No listener on `3000`; `git status --porcelain` empty | Observed: port free within about a second; the suite must never leave the checkout modified |

No test may substitute a fixed sleep for the readiness wait. A sleep is either too short — producing an intermittent `ECONNREFUSED` — or too long, and it hides a genuine startup regression behind a passing run.

#### 6.6.4.4 Performance Testing Requirements

The repository defines no latency, throughput, memory or availability target; §2.4.2 records the same gap and supplies a measured baseline instead. Performance testing is therefore a regression check against measured behaviour, not a conformance check against a requirement.

| Metric | Measured baseline | Proposed pass criterion for a regression run | Provenance |
|---|---|---|---|
| Throughput | 15,875 requests/s at 50 concurrent connections | No absolute floor; report and compare against the previous run on the same host | §2.4.2 instrumented run of 2,000 requests |
| Mean server-side latency | 0.063 ms | Same treatment: trend only, since a three-statement handler cannot drift without a source change | §2.4.2 |
| Client-measured round trip | 0.000273 s min, 0.000386 s median, 0.000654 s max over 20 sequential requests | Fail if a single response exceeds 1000 ms, roughly 1,500× the slowest observed value | probed this section; §6.5.6.4 |
| Response correctness under load | 20 concurrent requests produced one unique 14-byte body | Fail on any non-`200` status or any body differing from the literal | observed |
| Resident memory | 47,752 KB idle → 57,868 KB after 200 requests; 57,968 KB → 61,164 KB after 2,000 | Fail on monotonic growth across repeated runs, which would indicate retained request state | §2.4.2, §6.5.4.2 |
| Thread count | 7, constant at idle and under load | Fail above 7 | §6.5.4.2 |
| Output stability | One stdout line after 2,000 requests | Fail on any additional output | §2.4.2; observed one line after 20 concurrent requests |

Three constraints shape any such run. Load must be generated from the same host over loopback, because the listener is unreachable from anywhere else [server.js:3]. Only one fixture instance can exist per host, so the load generator competes with the fixture for CPU and the numbers are client-bound rather than capacity claims. And mode-free accuracy is not available: the process exports nothing, so every number is measured by the caller and includes client and socket overhead (§6.5.3.1).

#### 6.6.4.5 Cross-Browser Testing Strategy

Not applicable: there is no browser-facing surface to test across browsers. The strategy is replaced by a protocol-and-client matrix, which is the same risk addressed for a system whose only consumer is a program.

| Client dimension | Coverage that applies | Observed behaviour | Evidence |
|---|---|---|---|
| Browser engines (Chromium, WebKit, Gecko) | Not applicable | No HTML, CSS or JavaScript is delivered; a browser would render a plain-text page from a constant string | [server.js:7-9] |
| HTTP client libraries | The relevant matrix: any HTTP/1.1 client, a `curl` CLI, and a raw socket writer | All receive `200`, `text/plain`, `Content-Length: 14` and identical bytes | observed with `curl` and with the built-in `http` client |
| HTTP method families | Method invariance is the contract, so the matrix is every verb | `GET`, `HEAD`, `POST`, `PATCH`, `DELETE`, `TRACE`, `OPTIONS` all returned `200` | observed |
| Connection reuse | Keep-alive must not change the response | `Connection: keep-alive` and `Keep-Alive: timeout=5` returned; payload unchanged across repeated requests | header dumps |
| Body suppression semantics | `HEAD` must not be treated as equal to `GET` by a client | `HEAD` returned `200` with no body and, observed, no `Content-Length` header | observed |
| Transport variants | HTTP/2, TLS, compression, redirects | None is offered, so none can be tested; the plaintext HTTP/1.1 listener is the whole surface | TLS handshake fails (`curl` exit `35`); no `Content-Encoding` or `Location` header observed |


### 6.6.5 Test Automation

No test automation exists in the repository: no workflow file, no runner configuration, no trigger, no report destination and no gate. What exists is a runtime that can execute a suite without any dependency, so the automation section documents the gap precisely and the mechanics a first pipeline would use.

#### 6.6.5.1 CI/CD Integration

| Pipeline element | Present | Evidence |
|---|---|---|
| CI platform configuration (GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure Pipelines, Travis) | None — no `.github` directory and no pipeline file of any kind | root inventory; text search across every tracked file returns zero matches for all of these |
| Test command wired into a pipeline | None — the only script is the placeholder that exits `1`, so a pipeline calling it would fail every run | [package.json:7]; observed exit code `1` |
| Report artifact upload or publication | None | no configuration exists to upload the TAP, JUnit or lcov output the runner can produce |
| Coverage gate in a pipeline | None, although the runtime can enforce one locally | §6.6.2.4 threshold behaviour |
| Branch protection or required status check | Not represented in the repository | root inventory |
| Build stage preceding tests | None — there is no build, so a pipeline would run the suite immediately after checkout | §3.6.6 |
| Delivery automation | None — delivery is a manual process start | §3.6.4 |

The ordering constraint for adopting CI is fixed: the placeholder `test` script must be replaced before any pipeline can pass [package.json:7], and that replacement is a manifest edit which the README's no-modification instruction currently forbids [README.md:2]. A pipeline added ahead of that change would report a red build on a correct checkout — the worst of both states.

#### 6.6.5.2 Automated Test Triggers

| Trigger | Available today | Proposed rule | Basis |
|---|---|---|---|
| Manual run | Yes — `node --test test/contract.test.js` works with no install | Always available; the primary trigger for the fixture | verified two-test run, exit `0` |
| Pre-commit hook | No hook file exists | Optional; skip, because a run binds the fixed port and would fail whenever another fixture instance is up | §6.6.5.3 |
| Push or pull-request gate | No workflow exists | Gate on push to `main`, serialized per host | §3.6.4; §6.6.5.3 |
| Post-change gate on `server.js` only | No mechanism exists | Re-run the contract suite whenever `server.js` or `package.json` changes; nothing else can affect behaviour | [server.js:1-14] is the whole implementation |
| Scheduled or nightly run | No scheduler exists | Not warranted: deterministic output means a nightly run would report what the last run reported | observed determinism, §6.6.1.2 |

Invocation detail that a first pipeline will hit: on the installed runtime, `node --test <directory>` fails with `Cannot find module '/…/test'` and reports one failed test with exit `1`. The suite must therefore be started with explicit file paths or a quoted glob, for example `node --test "test/*.test.js"`. The runtime also applies no default per-test timeout, so a suite that leaks a listener hangs until something kills it.

#### 6.6.5.3 Parallel Test Execution

The fixed port literal is the constraint that decides parallelism, and it was measured rather than assumed. Two test files that each load or spawn the fixture, run at the runner's default concurrency, collide on `127.0.0.1:3000`.

| Concurrency setting | Result observed | Totals | Exit |
|---|---|---|---|
| Default (test files run in parallel processes) | One file failed with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` | `# tests 2`, `# pass 1`, `# fail 1` | `1` |
| `--test-concurrency=1` | Both files passed | `# tests 2`, `# pass 2`, `# fail 0` | `0` |
| `--test-shard=<i>/<n>` | Available for suites that do not bind the port | — | flag verified present |

| Suite class | Binds `3000` | Permitted concurrency | Reason |
|---|---|---|---|
| Contract and lifecycle suites | Yes | One at a time, across files and across machines on the same host | The address and port are constants, so two binds cannot coexist [server.js:3-4] |
| Packaging and static-read suites | No | Any degree; shardable | They read `package.json` and the lockfile and start nothing |
| Host-level parallelism | Not the limiter | `--test-concurrency` above 1 helps only the non-binding suites | 80 CPUs and `availableParallelism()` of `8` were observed, against a single usable port |

Per-test parallelism inside a file helps nothing here either: the assertions are measures of one process's published behaviour, so the only ways to gain wall-clock time are to run the static suites in parallel and keep the binding suites serial. The demonstrated serial suite completed two tests in about 79 ms, which makes parallel execution a correctness hazard rather than an optimisation.

#### 6.6.5.4 Test Reporting Requirements

| Report artifact | How the built-in runner produces it | Intended consumer | Verified |
|---|---|---|---|
| TAP stream on stdout | Default reporter, no flag | A human reading a terminal, or any TAP parser | `TAP version 13`, `ok 1 …`, `# tests 2`, `# pass 2`, `# fail 0` |
| JUnit XML | `--test-reporter=junit` | CI test-result views and dashboards | produced `<?xml …?><testsuites>` with one `<testcase>` per test, exit `0` |
| lcov tracefile | `--test-reporter=lcov` | Coverage viewers and diff-coverage tooling | produced `TN:`, `SF:`, `FN:` records for the instrumented file |
| Coverage summary table | `--experimental-test-coverage` (with `--test-coverage-include` to scope it) | A reviewer judging whether the contract is exercised | per-file line, branch and function percentages with uncovered lines |
| Report routing | `--test-reporter-destination` | Writing reports to files rather than stdout | flag present in `node --help` |
| Exit status | Runner exit code | The gate itself | `0` when all tests pass, `1` on any failure or threshold breach |

No report is retained by the repository and no destination is configured, so a report exists only for the run that produced it. The one durable verification record anywhere in the repository's history is `QA_REPORT.md`, which lives on a documentation branch outside the checkout and recorded the same absence of coverage plus the manual `curl` checks it performed in place of a suite.

#### 6.6.5.5 Failed Test Handling

| Failure signature | Meaning | First action |
|---|---|---|
| Exit `1` printing `Error: no test specified` | The placeholder script ran, not a suite | Expected in the checkout as it stands; the suite must be invoked directly until the script is repointed |
| `EADDRINUSE` inside a test | Another process holds `127.0.0.1:3000` — a stale fixture, a foreign service, or a sibling suite | Free the port with the runbook in §6.5.5.3, serialise the suite, re-run |
| Assertion mismatch on status, content type or body bytes | The response contract changed — the most serious outcome, since every caller depends on those exact bytes | Verify the checkout at `5313c12` and inspect the three response lines [server.js:7-9] before treating it as a runtime fault |
| No readiness line within the expected start-up interval | The bind failed, or the child exited before listening | Read the child's stderr for the bind error; a second instance produces the `EADDRINUSE` trace |
| Run hangs with no further output | A test left the listener open and the runner has no default timeout | Add `--test-force-exit`, and close every child in an `after` hook |
| `failureType: cancelledByParent` with `# cancelled 1` | `--test-timeout` elapsed for that test | Treat as a hang, not as a wrong assumption; inspect for a leaked handle |

Three handling rules follow from the determinism established in §6.6.1.2. First, **no automatic retry**: a retry cannot fix a wrong body byte, and it would hide a genuine port conflict behind a green build. Second, **fail on the first non-zero exit** and keep the full stdout and stderr, because the failure text distinguishes environment faults from contract faults. Third, **check the workspace before blaming the code**: `git status --porcelain` empty plus `node --version` recorded makes a failure reproducible, while an unrecorded runtime makes it arguable.

#### 6.6.5.6 Flaky Test Management

The suite has no legitimate flake surface — output is invariant across verbs, paths, headers and concurrency — so every candidate flake has a named, deterministic control.

| Flake source | Control | Evidence |
|---|---|---|
| Probing before the listener is bound | Wait for the exact readiness line instead of sleeping | the line is written only from the `listen` callback [server.js:12-13] |
| Port contention with a sibling suite or a stale instance | Serialise binding suites; assert the port is free in setup | `EADDRINUSE` measured at default concurrency, clean run at `--test-concurrency=1` |
| Assertions on runtime-generated values | Exclude `Date`, `Connection`, `Keep-Alive` and trace text from assertions | §6.6.2.6; assumption A-04 |
| Ordering assumptions about concurrent responses | Compare the multiset of responses, never their order | 20 concurrent requests, one unique body |
| Host load affecting timing assertions | Assert content, not duration, in the functional suite; keep timing in the separate performance run | §6.6.4.4 separates the two concerns |
| A child left running after a failed assertion | Terminate in an `after` hook and add `--test-force-exit` as a backstop | in-process mode hung without it; a 10-second cap yielded exit `124` |
| Runtime version drift changing headers | Record the runtime with the result; assert only contract values | no `engines` field; §6.6.3.5 |

Quarantine policy: none, and none is needed. Because the cost of investigating a failure exceeds the cost of a full re-run (about 79 ms for the two-test pattern), the rule is to treat any intermittent failure as a defect in the harness rather than as a statistic to track, and to fix it before the suite is trusted in a gate.


### 6.6.6 Quality Metrics

The repository defines no quality metric: no coverage target, no success-rate requirement, no latency or memory threshold and no gate appears in any tracked file. What follows states that absence, then proposes the smallest set of metrics that is both measurable with the built-in runtime and meaningful for a 14-line fixture.

#### 6.6.6.1 Code Coverage Targets

| Scope | Proposed target | Reachability | Caveat that limits its value |
|---|---|---|---|
| `server.js` lines, branches and functions | `100` / `100` / `100` percent, measured in-process with `--test-force-exit` and `--test-coverage-include='**/server.js'` | Already met when measured: the run reported `100.00` on all three counters | The file has no branch, so the branch target is satisfied by construction |
| Contract case matrix (§6.6.2.7) | `100` percent of `UT-01` … `UT-10` executed with a non-zero assertion | Small and stable | This, not the percentage, is the gate that catches a changed greeting |
| Negative-path assertions (§6.6.3.6) | `100` percent of the security refusal cases | Each is one connection attempt | A passive suite passes if the bind is widened; only the refusal test fails |

The honest reading of coverage here is that it is trivially attainable and therefore weak. A suite with perfect coverage of `server.js` still passes if the greeting literal changes to `Goodbye`, because the change is neither a branch nor a dead line. Coverage is worth reporting for completeness; the byte-level body assertion is what actually protects the contract. It is also worth restating that black-box runs record **no** coverage for `server.js` at all — the child process is not instrumented — so a coverage gate must use the in-process mode documented in §6.6.2.4.

#### 6.6.6.2 Test Success Rate Requirements

| Requirement | Proposed value | Basis |
|---|---|---|
| Pass rate per run | `100` percent — no failed, cancelled or skipped test | The system is deterministic: 20 concurrent distinct paths produced one unique 14-byte body, and 2,000 requests produced no additional output (§6.5.4.2) |
| Retries allowed | `0` | A retry on a deterministic system converts a real defect or a port conflict into a false green (§6.6.5.5) |
| Skips allowed | `0` | Every case in the matrix is executable on any host with the runtime and a free port |
| Repeated-run stability | Identical results across consecutive runs on the same host | Nothing is cached, seeded or retained between runs |

A success rate below 100 percent is therefore diagnostic by definition: the cause is either environment (port held, wrong runtime) or a change to the contract, and §6.6.5.5 separates the two by failure signature.

#### 6.6.6.3 Performance Test Thresholds

| Metric | Threshold | Rationale | Provenance |
|---|---|---|---|
| Any single client-measured response | Fail above `1000` ms | About 1,500× the slowest observed round trip, so a breach indicates a stall rather than load | observed 0.000273–0.000654 s over 20 sequential requests |
| Sustained client-measured latency | Investigate above `50` ms | About 75× the instrumented mean, unreachable from three statements that do no work | §2.4.2 mean of 0.063 ms; [server.js:7-9] |
| Non-`200` responses in a load run | Fail on any | The handler sets `200` unconditionally | [server.js:7]; observed |
| Distinct response bodies in a load run | Fail if more than one | The body is a single literal; variation can only come from a modified checkout | [server.js:9]; observed one unique body |
| Resident memory across repeated runs | Fail on a monotonic rise | Nothing is retained per request, so growth indicates retained state or a foreign process | §2.4.2, §6.5.4.2 |
| Thread count | Fail above `7` | Constant at idle and under load | §6.5.4.2 |
| Additional stdout output during a load run | Fail on any line beyond the readiness line | Only the listen callback writes | [server.js:13]; observed one line after load |

No threshold in this table is a repository requirement: each is proposed by this specification from measured behaviour, using the load design and its constraints in §6.6.4.4. Absolute throughput and mean-latency targets are deliberately omitted, because the numbers are client-bound on the fixture's own host and cannot be compared across machines.

#### 6.6.6.4 Quality Gates

| Gate | Condition to pass | Mechanism available today | Current state |
|---|---|---|---|
| Contract gate | All contract and lifecycle cases pass, exit `0` | `node --test` on the suite | Not wired; `npm test` runs the placeholder and exits `1` |
| Coverage gate | `--test-coverage-lines=100 --test-coverage-branches=100 --test-coverage-functions=100` on `server.js` | Built-in runner; breach exits `1` with an explicit message | Not wired; verified enforcement works when invoked |
| Isolation gate | Off-host and `[::1]` connections refused; TLS handshake fails | Two connection attempts in the suite | Not wired; both refusals observed manually |
| Packaging gate | `npm ls` reports an empty tree; lockfile holds no `resolved` or `integrity` value; no dependency field present | `npm ls`, plus static reads of the two files | Manual verification only |
| Cleanliness gate | `git status --porcelain` empty after the run | Shell check | Empty after every probe in this section |
| Report gate | JUnit XML produced for the run | `--test-reporter=junit` | Not wired; verified to produce well-formed XML |

Two gates are absent as an honest statement of the system's posture: there is no performance gate (no target exists, and the measurement is host-dependent) and no dependency-vulnerability gate (nothing is depended on, so there is nothing to audit — the lockfile has no `integrity` hash to verify [package-lock.json:6-12]).

#### 6.6.6.5 Documentation Requirements

| Requirement | What it must contain | Current state |
|---|---|---|
| Requirement traceability | Each test carries a requirement identifier from §2.5, so a failure names the promise it broke | No test documentation exists; the identifiers are available and unused |
| Expected values with provenance | Every asserted value cites `file:line`, so a maintainer can re-derive it rather than trust it | Proposed; the values are single-line facts in [server.js:7-9], [server.js:12-13] |
| Environment record | Runtime version, host, and port state captured with each result, because no `engines` field pins the runtime | Not recorded anywhere in the repository |
| Run record | Command, exit code, totals and report artifact per run | Only `QA_REPORT.md` on the documentation branch recorded a manual check; nothing in the checkout does |
| Constraint statement | That the checkout must not be modified, and therefore that the suite lives outside it until that instruction changes | [README.md:2] states the constraint; no test note references it |

Documentation must not be added into the checkout while the no-modification instruction stands [README.md:2]. The practical home for a run record is the environment that executes the suite, which is also where the JUnit XML and coverage tracefile already land.

#### 6.6.6.6 Resource Requirements for Test Execution

| Resource | Requirement | Observed value | Note |
|---|---|---|---|
| Runtime | Node.js with `node:test`, `node:assert`, `node:child_process` | `v22.23.5` | No `engines` range constrains it; record the version with every result (A-03) |
| Installation | None | `npm ls` empty; no `node_modules` | The suite runs immediately after checkout |
| Network | None | zero dependencies, no egress | Neither the fixture nor the suite reaches the network |
| CPU | One core for the assertions plus one fixture process per binding suite | 80 CPUs; `availableParallelism()` `8` | Only one fixture can exist on the host at a time |
| Memory | Room for the runner and one fixture process | fixture at 47–58 MB resident with 7 threads | Measured range from §2.4.2 and §6.5.4.2 |
| Exclusive resource | TCP `127.0.0.1:3000` for the duration of each binding suite | single listener; `EADDRINUSE` on a second | [server.js:3-4] |
| Disk | The four tracked files, 342 bytes of source | 342-byte `server.js`; 247-byte lockfile; 251-byte manifest; 73-byte README | No artifacts are produced by the fixture |
| Wall time | Seconds at most | the two-test pattern ran in `78.98` ms of runner time | §6.6.2.7 |
| Permissions | Ability to bind `3000`, spawn child processes and send signals | sufficient in the inspected environment | The suite needs no elevated privilege |


### 6.6.7 Required Diagrams

The three required diagram classes are drawn below. None exists in the repository, and none can be produced by the system itself: they describe the harness this section proposes, the two processes it relates, and the four values that cross between them. Each diagram separates what exists from what is absent, so the topology and its gaps are visible in one view.

#### 6.6.7.1 Test Execution Flow

```mermaid
flowchart TD
    Start(["Operator or gate starts node --test<br/>with explicit suite paths"]) --> Discover["Runner loads each test file<br/>in its own process by default"]
    Discover --> Port{"Is 127.0.0.1:3000 free?"}
    Port -->|"no"| Blocked["Spawn fails with EADDRINUSE<br/>test reported not ok, exit 1"]
    Port -->|"yes"| Spawn["child_process.spawn node server.js<br/>stdout and stderr piped"]
    Spawn --> Wait["Wait for the exact readiness line<br/>Server running at http://127.0.0.1:3000/"]
    Wait --> Timeout{"Line seen before the bound<br/>start-up interval elapses?"}
    Timeout -->|"no"| StartFail["Startup fault<br/>read child stderr for the bind error"]
    Timeout -->|"yes"| Probe["Send GET over loopback<br/>capture status, headers, body"]
    Probe --> Assert{"Status 200, text/plain,<br/>body equals 14-byte literal?"}
    Assert -->|"match"| Pass["Test ok — TAP ok line"]
    Assert -->|"mismatch"| Fail["Test not ok — captures the received bytes"]
    Pass --> Teardown["after hook: SIGTERM the child"]
    Fail --> Teardown
    StartFail --> Teardown
    Blocked --> FreePort["Free port 3000 per runbook R-1<br/>then re-run"]
    FreePort --> Done(["Runner prints TAP or JUnit summary<br/>exit 0 only if every test passed"])
    Teardown --> Wait2["Confirm port released<br/>and git status empty"]
    Wait2 --> Done
```

**Figure 6.6-1 — Test execution flow.** One child per binding suite, a readiness-line gate instead of a sleep, contract assertions on the captured response, and teardown by signal; both failure branches end in a diagnostic action rather than a retry.

#### 6.6.7.2 Test Environment Architecture

```mermaid
flowchart LR
    subgraph RepoZone["Repository checkout — four files at commit 5313c12"]
        Src["server.js — 14 lines, the whole implementation"]
        Manifest["package.json — placeholder test script"]
        Lockfile["package-lock.json — no packages locked"]
        ReadmeNotice["README.md — do not modify the checkout"]
    end
    subgraph RunnerZone["Test process — node --test on v22.23.5"]
        Discovery["Runner and per-file process"]
        Spawner["child_process.spawn"]
        Expectations["node:assert/strict expectations"]
        Reporters["TAP default, junit or lcov reporter"]
    end
    subgraph SutZone["System under test — spawned child process"]
        Listener["HTTP listener bound to 127.0.0.1:3000"]
        Handler["Fixed handler — 200, text/plain, 14 bytes"]
        ReadyLine["One readiness line on stdout"]
        ExitStatus["Exit status on signal or bind failure"]
    end
    subgraph HostZone["Host machine"]
        Loopback["IPv4 loopback interface only"]
        Port["Exclusive TCP port 3000"]
        Signals["Process table and signal delivery"]
    end
    subgraph AbsentZone["Not present in the repository"]
        Pipeline["CI workflow or runner config"]
        CoverageSvc["Coverage service or badge"]
        BrowserGrid["Browser or device grid"]
        StubService["External stub or mock server"]
        DbFixture["Database fixture"]
    end
    Src --> Spawner
    Manifest --> Discovery
    Lockfile --> Discovery
    ReadmeNotice --> Discovery
    Discovery --> Spawner
    Spawner --> Listener
    Listener --> Handler
    ReadyLine --> Expectations
    Handler --> Expectations
    ExitStatus --> Expectations
    Expectations --> Reporters
    Listener --> Loopback
    Port --> Listener
    Signals --> Spawner
    Expectations -.->|"no workflow consumes the report"| Pipeline
    Reporters -.->|"coverage remains local"| CoverageSvc
    Handler -.->|"text/plain only, nothing to render"| BrowserGrid
    Handler -.->|"no egress to stub"| StubService
    Handler -.->|"no storage to seed"| DbFixture
```

**Figure 6.6-2 — Test environment architecture.** Two processes on one host, related by a loopback socket, a readiness line and an exit status; every dashed edge points into a component a conventional test environment would provide and this repository does not contain.

#### 6.6.7.3 Test Data Flow

```mermaid
flowchart LR
    subgraph SourceZone["Assertions derive from the source"]
        Literal["Body literal Hello, World! plus newline<br/>server.js line 9"]
        StatusLit["statusCode 200<br/>server.js line 7"]
        TypeLit["Content-Type text/plain<br/>server.js line 8"]
        BindLit["hostname and port constants<br/>server.js lines 3-4"]
        ReadyLit["Readiness template literal<br/>server.js line 13"]
    end
    subgraph ExpectedZone["Expected values held by the suite"]
        ExpBody["14 bytes, exact"]
        ExpStatus["200"]
        ExpType["text/plain, no charset"]
        ExpTarget["127.0.0.1:3000"]
        ExpReady["Exact readiness string"]
    end
    Observable["Observed values captured from the child<br/>status, headers, body bytes, stdout, exit code"]
    Compare{"Observed equals expected?"}
    Green["Test passes"]
    Red["Test fails, exit 1"]
    subgraph ExcludedZone["Deliberately not asserted"]
        DateHdr["Date header"]
        ConnHdr["Connection and Keep-Alive headers"]
        TraceText["EADDRINUSE stack-trace text"]
    end
    subgraph NoDataZone["Test data that does not exist here"]
        Fixtures["Fixture files or seed data"]
        Rows["Database rows"]
        EnvVars["Environment variables — ignored by the code"]
        Secrets["Tokens or credentials"]
    end
    Literal --> ExpBody
    StatusLit --> ExpStatus
    TypeLit --> ExpType
    BindLit --> ExpTarget
    ReadyLit --> ExpReady
    ExpBody --> Compare
    ExpStatus --> Compare
    ExpType --> Compare
    ExpTarget --> Compare
    ExpReady --> Compare
    Observable --> Compare
    Compare -->|"match"| Green
    Compare -->|"mismatch"| Red
    DateHdr -.-> ExcludedZone
    ConnHdr -.-> ExcludedZone
    TraceText -.-> ExcludedZone
    Fixtures -.-> NoDataZone
    Rows -.-> NoDataZone
    EnvVars -.-> NoDataZone
    Secrets -.-> NoDataZone
```

**Figure 6.6-3 — Test data flow.** Five expected values, each traceable to a source line, compared against values captured from the child process; the two right-hand groups are the data deliberately excluded from assertions and the data the system would need for a conventional fixture strategy.

#### 6.6.7.4 Test Strategy Matrix and Diagram Index

The matrix consolidates every case in this section: what it protects, at which level it is asserted, and which requirement it traces to.

| Case | Assertion level | What it protects | Requirement |
|---|---|---|---|
| UT-01 | Unit and contract | `200`, `text/plain`, 14-byte body on `GET /` | F-001-RQ-001 … 003 |
| UT-02 | Unit | `HEAD` returns `200` with the body suppressed | F-001-RQ-005 |
| UT-03, UT-04 | Unit and API | Method, path, header and body invariance | F-001-RQ-004 |
| UT-07 | Lifecycle | One instance per host; `EADDRINUSE` exit `1` | F-002-RQ-004 |
| UT-08 | Lifecycle | Silent immediate `SIGTERM` termination | F-003-RQ-004 |
| UT-09 | Security negative | Loopback-only reachability, IPv4 only | F-002-RQ-002 |
| UT-10 | Static packaging | Zero dependencies, nothing locked, stale `main` | F-004-RQ-002, 003 |
| E2E-1 | End to end | Full launch-serve-terminate journey | F-002-RQ-001, F-003-RQ-003 |
| E2E-4 | Resilience | Parser rejection does not stop the process | F-001-RQ-001 |
| E2E-5 | Concurrency | Deterministic body under 20-way load | F-001-RQ-004 |
| SEC-01 … SEC-10 | Security negative | No TLS, no authN, no CORS, no rate limiting, no secrets | §5.4.4; §6.6.3.6 |
| PERF-01 … PERF-05 | Performance regression | Latency, correctness under load, stable memory and output | §6.6.4.4; §6.6.6.3 |

| Figure | Diagram type | What it establishes | Owning sub-section |
|---|---|---|---|
| Figure 6.6-1 | Execution flowchart | Readiness-gated spawn, contract assertion, signal teardown, and the two diagnostic failure branches | §6.6.7.1 |
| Figure 6.6-2 | Environment architecture flowchart | Two processes on one host related by socket, stdout and exit status; five absent environment components | §6.6.7.2 |
| Figure 6.6-3 | Data flow flowchart | Five source-derived expected values, the single comparison, and the excluded and non-existent data classes | §6.6.7.3 |
| Test strategy matrix | Table, not a diagram | Twelve case groups mapped to level, protected property and requirement | §6.6.7.4 |


### 6.6.8 References

- `server.js` — the whole implementation and the source of every asserted value: the core `http` import (line 1), the `127.0.0.1` and `3000` constants (lines 3-4), the three response statements that fix status, content type and the 14-byte body (lines 7-9), and the listen callback whose template literal is the readiness line (lines 12-13). Establishes the absence of branches, request reads, exports, error handling, signal handling and logging, and therefore the applicability verdict in §6.6.1.
- `package.json` — name `hello_world`, version `1.0.0`, `main` naming a missing `index.js` (line 5), the npm-init `test` placeholder that prints `Error: no test specified` and exits `1` (line 7), and no `dependencies`, `devDependencies` or `engines` field (lines 1-11). Establishes that no test framework can be present and that the runtime version is unpinned.
- `package-lock.json` — `lockfileVersion: 3` with a single `""` root package entry and no `node_modules`, `resolved` or `integrity` value (lines 1-13). Establishes the empty dependency tree that makes dependency-vulnerability gating inapplicable.
- `README.md` — the two-line fixture notice, including the instruction not to modify the checkout (line 2), which bounds every proposed harness in this section to an unmodified repository.
- Repository root `` — the complete inventory of four tracked files and no sub-folders. Establishes the absence of a `test/` directory, fixture file, coverage configuration, `.github` workflow, pipeline file, container descriptor and infrastructure-as-code.
- Git history and branches — single source commit `5313c12` ("Add files via upload"); the union of tracked paths across every ref shows no test asset in any commit, and the documentation branch adds only `QA_REPORT.md` and `blitzy/documentation/`.
- `QA_REPORT.md` (documentation branch, not part of the checkout) — the only verification record in the repository's history: it states that no test framework, test file, fixture or coverage configuration exists, that `npm test` is the placeholder, and that the served contract was confirmed by manual `curl` requests rather than by assertions.
- Cross-referenced specification sections: §1.2.3 and §2.4.5 (no automated gate; the placeholder recorded as a maintenance defect), §2.4.1 and §2.4.6 (constant address and port, ignored environment, assumptions A-03 and A-04), §2.4.2 (measured baseline of 15,875 requests/s, 0.063 ms mean latency, RSS 61,164 KB after 2,000 requests), §2.5 (requirement identifiers `F-001-RQ-001` … `F-005-RQ-002` used in the case matrix), §3.6.4 and §3.6.6 (no CI/CD, no build step), §4.3.2 (runtime parser rejections `400` and `431`), §5.4.3 to §5.4.6 (absent error handling, loopback-only security, no SLA, restart-only recovery), §6.1.1 (single-component determination), §6.2 (no datastore, no file I/O), §6.5.3.1, §6.5.4.2, §6.5.5.3 and §6.5.6.4 (no in-process metrics, measured footprint, runbook R-1, operator thresholds).
- Runtime tooling probes on Node.js `v22.23.5` with npm `11.21.3`: `node:test` export list (`test`, `describe`, `it`, `before`, `after`, `beforeEach`, `afterEach`, `mock`, `snapshot`, `skip`, `todo`, `only`, `run`); `node:assert` presence; `node --help` flags `--test`, `--test-concurrency`, `--test-force-exit`, `--test-name-pattern`, `--test-only`, `--test-reporter`, `--test-reporter-destination`, `--test-shard`, `--test-skip-pattern`, `--test-timeout`, `--test-update-snapshots`, `--experimental-test-coverage`, `--test-coverage-lines`, `--test-coverage-branches`, `--test-coverage-functions`, `--test-coverage-exclude`, `--test-coverage-include`, `--experimental-test-isolation`, `--experimental-test-module-mocks`.
- Executed test-harness probes: a child-process contract suite (readiness-line wait, `GET` assertions) reported `# tests 2`, `# pass 2`, `# fail 0`, `78.98` ms, exit `0`; the same run with `--test-reporter=junit` produced well-formed `<testsuites>` XML and with `--test-reporter=lcov` produced `TN:`/`SF:`/`FN:` records; in-process loading of `server.js` yielded `100.00` line, branch and function coverage with `--test-coverage-include='**/server.js'` but hung without `--test-force-exit` (killed at a 10-second cap, exit `124`); a deliberate threshold breach printed `Error: 66.67% branch coverage does not meet threshold of 100%.` and exited `1`, while `--test-coverage-lines=101` was rejected with `ERR_OUT_OF_RANGE`; two binding suites at default concurrency produced `EADDRINUSE` with `# pass 1`, `# fail 1`, exit `1`, and passed under `--test-concurrency=1`; `t.mock.method(http, 'createServer')` reported `callCount() === 1`; `node --test <directory>` failed with `Cannot find module` while an explicit file path ran; `--test-timeout=2000` reported `failureType: cancelledByParent` with `# cancelled 1`.
- Runtime behaviour probes against this checkout: one readiness line per launch and empty stderr; `200` / `text/plain` / `Content-Length: 14` with body `Hello, World!` plus a newline for `GET`, and the same 14 bytes for `POST /nope?q=1` carrying an `Authorization` header and a body, and for `PATCH`, `DELETE` and `TRACE`; `HEAD` returning `200` with the body suppressed and no `Content-Length` header; `OPTIONS` with `Origin` and `Access-Control-Request-Method` returning `200` with no `Access-Control-*` header; off-host connection to `100.64.48.16:3000` refused (`curl` exit `7`) and `http://[::1]:3000/` refused (`curl` exit `7`); TLS handshake to port `3000` failing with `curl` exit `35` (wrong version number); a second instance exiting `1` with `Server running at` absent and an `EADDRINUSE` trace on stderr; `SIGTERM` ending the process with wait status `143` and no shutdown line; 20 concurrent requests to distinct paths returning one unique 14-byte body; stdout still one line after that traffic; and `git status --porcelain` empty throughout, confirming the checkout was never modified.
- Text searches across every tracked file, used to establish absence positively rather than by omission: `jest`, `mocha`, `vitest`, `tap`, `ava`, `supertest`, `chai`, `sinon`, `nyc`, `c8`, `istanbul`, `__tests__`, `.test.`, `.spec.`, `describe(`, `it(`, `assert`, `coverage`, `playwright`, `cypress`, `puppeteer`, `karma`, `jasmine`, `node:test`, `node --test`, `--experimental-test`, `github/workflows`, `.gitlab-ci`, `jenkinsfile`, `circleci`, `azure-pipelines` and `travis` all return zero matches.
- No external web sources were used. Every statement in this section rests on the four tracked files, the repository history, the specification sections cited above, and the executed probes listed here.


# 7. User Interface Design

## 7.1 Determination

**No user interface required.**

The repository defines no user interface, so this section records the absence rather than a design. The determination rests on an exhaustive inventory rather than on the absence of a search hit: the checkout holds exactly four files — `README.md`, `package.json`, `package-lock.json` and `server.js` — with no sub-folder of any kind [root inventory]. Every response the system can emit is a single 14-byte plain-text literal, and no file in the tree contains markup, a stylesheet, a template, a client-side script or a front-end dependency.

| Test performed | Scope | Result |
|---|---|---|
| File inventory | `git ls-tree -r --name-only HEAD` and a filesystem walk excluding `.git` | Four files, all first-order, no directories |
| Markup and presentation search | Recursive, case-insensitive search of every tracked file for `content-type`, `<html`, `<body`, `<style`, `class=`, `doctype`, `.css`, `.jsx`, `.tsx`, `svelte`, `bootstrap`, `tailwind`, `accessibility`, `aria-`, `responsive`, `viewport` | One hit only: `Content-Type: text/plain` [server.js:8]. No markup, stylesheet, viewport meta, ARIA attribute or CSS framework |
| Front-end asset directories | Probe for `public`, `public_html`, `static`, `assets`, `views`, `templates`, `css`, `js`, `dist`, `build`, `src`, `frontend`, `client`, `www` | None exists |
| Front-end dependency declaration | `package.json` and `package-lock.json` | Keys are exactly `name`, `version`, `description`, `main`, `scripts`, `author`, `license`; `dependencies` and `devDependencies` are absent, and the lockfile's `packages` map contains only the root `""` entry [package.json:1-11], [package-lock.json:1-13] |
| Static-serving behaviour | Live requests to `GET /index.html` and `HEAD /style.css` on the running process | Both answered `200` with `Content-Type: text/plain` and the ordinary greeting — the process has no route table, so conventional UI asset paths are indistinguishable from any other path [server.js:6-10] |

The verdict agrees with the two sections that already bound this scope: §3.2.1 records "Front-end / mobile framework — None" and "Rendering / templating — None", and §5.1.1 records the HTTP request/response contract as interface I-2 with no administrative interface of any kind. This section covers what those sections deliberately do not: the UI technologies, screens, schemas, interactions and visual design that the system does not have, and the single client-facing boundary that stands in their place ([7.4](#74-ui--backend-interaction-boundary)).

The absence is a property of the project's purpose, not a gap awaiting work. `README.md` declares the checkout a backprop integration fixture and instructs that it not be touched [README.md:1-2], and a fixture consumed by an automated harness has no human in its loop to serve.


## 7.2 Core UI Technologies

No UI technology is involved at any layer of the stack. The system's only technology selection is the Node.js core `http` module [server.js:1], and its only output encoding is `text/plain` [server.js:8].

| Category | Selection in this repository | Evidence |
|---|---|---|
| Markup language | None — the response body is a bare string literal, not a document | `res.end('Hello, World!\n')` [server.js:9] |
| Stylesheet language or preprocessor | None — no CSS, Sass, Less or styling module exists | Repository-wide search found no `.css` reference and no asset directory |
| Client-side language | None — no browser-executed script exists in the tree | The sole JavaScript file is the server program [server.js:1-14] |
| UI framework or SPA runtime | None — no React, Vue, Angular, Svelte, Solid, Lit or equivalent is declared or locked | [package.json:1-11], [package-lock.json:1-13] |
| Component or design-system library | None | Lockfile resolves zero packages [package-lock.json:6-12] |
| Templating or server-side rendering engine | None — there is no view function, no partial, no layout and no interpolation | The response is one literal written once [server.js:9] |
| Build or bundler toolchain | None — no `build` or `start` script beyond npm's implicit `node server.js` fallback; no bundler config file | `scripts` contains only the placeholder `test` entry [package.json:6-8] |
| Web font, icon set or brand asset | None | No binary asset, font file or static directory exists |
| Accessibility tooling | None | No ARIA attribute, `role`, `lang` attribute or accessibility statement appears anywhere in the tree |
| Content negotiation or MIME mapping | None — one fixed `Content-Type` is set for every request, with no charset parameter and no negotiation on `Accept` | `res.setHeader('Content-Type', 'text/plain')` [server.js:8]; observed header on every request |

What the system does use is a three-layer server stack and nothing above it: the CommonJS source file, the built-in `http` module that ships with the Node.js runtime, and the operating-system TCP socket bound to `127.0.0.1:3000` [server.js:1-12]. The server-side detail of that stack is documented in §3.2 and §5.1.

Presentation is therefore entirely delegated to the client. The project supplies bytes and a media type; whatever a caller does with those bytes — a browser rendering them in its plain-text viewer, a shell printing them, a test harness comparing them to a fixture — is the caller's decision and involves no code from this repository. That delegation is why no UI layer exists to describe: there is no project-supplied presentation logic at any point between the socket write and the caller's display.


## 7.3 UI Use Cases

No UI use case is defined, because the repository defines no human-facing goal of any kind. The only actor the project anticipates is an automated integration consumer: `README.md` states the checkout is "test project for backprop integration" [README.md:2], and nothing in the four files describes a person using the system.

| Candidate use case | Actor it would serve | UI support in the repository | Evidence |
|---|---|---|---|
| View the greeting on a screen | End user | None — no screen, no document, no navigation | [server.js:6-10]; no markup in the tree |
| Submit input and see a result | End user | None — `req` is never read, so no input can be submitted or have an effect | [server.js:6-10] |
| Navigate between pages | End user | None — one handler answers every path identically; no path is examined | Requests to `/`, `/index.html` and `/style.css` all returned the same `200 text/plain` response [server.js:6-10] |
| Recover from an error in the UI | End user | None — every request is answered `200`; there is no error response, error page or redirect | [server.js:7]; `POST /nonexistent` returned `200` |
| Observe readiness after launch | Operator | Text stdout only, not a UI | `console.log` readiness line [server.js:13] |
| Exercise the fixed response contract | Integration harness or backprop pipeline | Programmatic HTTP only; no UI exists for it | [README.md:2], [server.js:6-10] |

The single functional behaviour a human could look at is the greeting itself. Opening `http://127.0.0.1:3000/` in a browser on the host shows the fourteen-byte line `Hello, World!` plus a newline, which the browser paints with its own plain-text viewer. That is an observation of the HTTP contract, not a designed use case: no file in the repository specifies a user, a task, a screen or an outcome for a person. Functional requirements for the one behaviour that does exist are catalogued in §2.1 and §2.2, and the runtime flows behind them in §4.1.


## 7.4 UI / Backend Interaction Boundary

There is no UI-to-backend boundary because there is no UI tier to bound. What exists instead is one direct process boundary: an HTTP/1.1 request-response exchange over the loopback interface, where the caller is the browser or harness and the "backend" is the whole system. §5.1.1 records this as interface I-2; the table below records what the boundary does and does not provide to a browser.

| Boundary property | What a typical UI/backend boundary provides | What this boundary provides | Evidence |
|---|---|---|---|
| Transport and endpoint | Client fetches from a named host and route | Plain TCP on `127.0.0.1:3000`, reachable only from the local host, IPv4 only | [server.js:3-4], [server.js:12] |
| Route semantics | Distinct endpoints per resource, 404 for unknown paths | No routing: `req.url` is never read, so every path is one implicit route | [server.js:6-10]; `/html`, `/index.html` and `/style.css` all returned the identical response |
| Method semantics | `GET` reads, `POST` writes, `OPTIONS` negotiates | Method-blind: `req.method` is never read; `GET`, `POST`, `HEAD` and HTTP/1.0 requests all receive `200` | [server.js:7-9]; observed for each |
| Payload contract | Structured body (HTML document, JSON, form response) | Fixed 14-byte `text/plain` literal `Hello, World!` + newline | [server.js:8-9]; `Content-Length: 14` observed |
| Request payload handling | Parse body, validate, bind to a model | None — the request object is discarded without dereference, so no input crosses the boundary in either direction | [server.js:6-10] |
| Cross-origin access | CORS headers, preflight handling | None — no `Access-Control-Allow-Origin` header and no preflight handling; the reply is the ordinary greeting | [server.js:7-9]; observed header set contains only `Content-Type` plus runtime-added `Date`, `Connection`, `Keep-Alive`, `Content-Length` |
| Session and identity | Cookies, tokens, CSRF protection | None — no `Set-Cookie`, no authentication, no authorization, no CSRF token | [server.js:7-9]; no cookie header observed |
| Content security | CSP, `X-Content-Type-Options`, frame options | None — no security response header of any kind is set | [server.js:8] sets exactly one header |
| Caching and freshness | `ETag`, `Cache-Control`, conditional requests | None — no cache header is set; the runtime adds none | [server.js:7-9]; observed headers |
| Compression | `Content-Encoding` for text responses | None | [server.js:8] |
| Redirects and error paths | `3xx` for moves, `4xx`/`5xx` for faults | None — the handler sets `200` unconditionally, so no redirect, error page or fault response can occur once the request is framed | [server.js:7] |
| Response encoding | Declared charset for text documents | Not declared — `Content-Type: text/plain` carries no `charset` parameter, so the caller's agent infers the encoding | [server.js:8] |

```mermaid
flowchart LR
    subgraph Callers["Callers on the local host"]
        Browser["Web browser<br/>plain-text viewer"]
        Harness["curl or integration harness"]
    end
    subgraph Proc["Node.js process — server.js"]
        Listener["Listener 127.0.0.1:3000<br/>line 12"]
        Handler["Handler ignores req<br/>lines 6-10"]
        Payload["200 · Content-Type text/plain<br/>14-byte body"]
    end
    NoUi["Absent presentation tier:<br/>no document, stylesheet, client script,<br/>template, bundler or view model"]
    Browser -->|"any method, any path"| Listener
    Harness -->|"any method, any path"| Listener
    Listener --> Handler
    Handler --> Payload
    Payload -->|"identical bytes to every caller"| Browser
    Payload --> Harness
    NoUi -.->|"no layer sits between caller and process"| Listener
```

Two consequences follow for anyone intending to attach a UI later. First, the boundary carries no request-side channel at all: because the handler never dereferences `req`, a client cannot transmit a parameter, a filter, a form field or a page identifier, so any interactive screen would require a source change rather than a client-side addition. Second, the boundary is loopback-only by construction, so a browser on another machine cannot reach it; the `/` path a browser would open resolves only on the host where the process runs [server.js:3], [server.js:12]. Neither consequence is scheduled work — `README.md` forbids modifying the checkout [README.md:2], and §1.3.2 records the same scope boundary at project level.


## 7.5 UI Schemas

No UI schema exists: there is no document structure, no component contract, no view model and no client-side data shape to define. The repository contains one payload schema, and it is not a UI schema.

| Schema a UI normally defines | Present | What exists instead | Evidence |
|---|---|---|---|
| Document or page structure (DOM tree, semantic markup) | No | A single opaque string literal; the caller decides what, if anything, to render | [server.js:9] |
| Component props or view-model shape | No | No component, view function or rendering step exists | [server.js:1-14] |
| Client-side state shape | No | No client-side code exists | Only `server.js` executes [server.js:1] |
| Form or input schema with field validation | No | `req` is never read, so no field can be accepted, validated or rejected | [server.js:6-10] |
| Client-server data contract (JSON or similar) | No | The body is a fixed literal, not a serialized structure; no `JSON.stringify` call exists | [server.js:9] |
| Styling contract (design tokens, theme variables) | No | No stylesheet, token file or theme definition exists | Repository-wide search found no `.css` reference |
| Response envelope the UI would consume | Yes — but trivially | `200` + `Content-Type: text/plain` + 14 bytes `Hello, World!` + newline; constant for every request, so the payload carries no fields, no status variation and no error shape | [server.js:7-9]; observed `Content-Length: 14` |

The only structured documents in the checkout are `package.json` and `package-lock.json`. They are build metadata read exclusively by the npm CLI and never by the process, so they are not a UI schema and no browser loads them [package.json:1-11], [package-lock.json:1-13]. The database and storage schemas that would back a data-driven UI are likewise absent, as §6.2 records.

The practical consequence: because the payload schema is a constant, there is nothing for a client to parse, discriminate, paginate or validate. Any consumer — the backprop harness named in `README.md` or a browser's plain-text viewer — receives the same fourteen bytes and cannot distinguish one response from another except by the fact of having received it.


## 7.6 Screens Required

Zero screens are required. The repository contains no screen, page, view, partial, layout or asset to reference, and the definitive proof is behavioural: requests to conventional UI asset paths are answered with the same greeting as any other path, so the process cannot serve a screen even if one were added as a file.

| Screen that a UI would normally define | Present | Evidence of absence |
|---|---|---|
| Landing or home page | No | `GET /` returns `200`, `Content-Type: text/plain`, 14-byte body — no document [server.js:6-10] |
| Any named route or page | No | `GET /index.html` returned the identical `200 text/plain` 14-byte response; `req.url` is never read, so every path is the same implicit route [server.js:6-10] |
| Static asset (stylesheet, script, image) | No | `HEAD /style.css` returned `200` with `Content-Type: text/plain` and no body — no MIME mapping and no file lookup exists [server.js:8] |
| Favicon | No | No icon file exists, and a browser's automatic `/favicon.ico` request is answered by the same handler with `text/plain`, since the handler ignores `req` [server.js:6-10] |
| Error, 404 or maintenance screen | No | The handler sets `200` unconditionally, so no fault screen can be produced once a request is framed [server.js:7] |
| Form or input screen | No | No markup and no request parsing exist [server.js:6-10] |
| Administrative or configuration screen | No | No administrative interface exists anywhere in the tree (§5.1.1 records the same finding for interfaces) |
| Health, readiness or status screen | No | Readiness is signalled only as a stdout line [server.js:13] |

Exactly one surface is reachable by a human: the URL that the startup line advertises, `http://127.0.0.1:3000/` [server.js:13]. Opening it in a browser on the host produces a page consisting of a single line of text, because the browser applies its own plain-text viewer to a `text/plain` response. That page has no project-supplied structure — no document title, heading, navigation or layout — and its title bar, typography and background come from the browser, not from this repository. It is the raw HTTP contract rendered by the client, and §7.4 describes the boundary across which it arrives.

Adding a screen would therefore be a source change, not a deployment of assets: the handler would have to read `req.url`, map a path to a document, and emit `text/html` instead of its single literal — work that `README.md` forbids on this checkout [README.md:2].


## 7.7 User Interactions

No user interaction is defined, because there is no interface element to interact with. The handler never dereferences `req`, so no click, keystroke, form submission, query parameter or navigation can change what the system returns [server.js:6-10]. Every request is answered identically regardless of how it was produced.

| Interaction element a UI defines | Present | Evidence |
|---|---|---|
| Pointer or touch actions (click, hover, drag) | No | No markup or component exists to receive an event |
| Form input, submission or validation feedback | No | No form, no field and no request-body parsing [server.js:6-10] |
| Navigation or link traversal | No | Every path returns the same response, so no path leads anywhere different [server.js:7-9] |
| Keyboard interaction or focus order | No | No focusable element is served |
| Client-side state changes or live updates | No | No client script, no streaming, no WebSocket, no polling code exists |
| Success, error or loading feedback | No | No status other than `200` and no message other than the greeting exists [server.js:7] |
| Personalisation or user preference | No | No cookie, session or header is read [server.js:7-9] |

The interactions that do exist belong to the operator and to the integration harness, and all of them happen outside any interface. They are the complete set.

| Actor | Action | Observable result | Evidence |
|---|---|---|---|
| Operator | Start the process with `node server.js` (or `npm start`, which npm resolves to the same command) | One stdout line: `Server running at http://127.0.0.1:3000/` | [server.js:12-13], [package.json:6-8] |
| Operator or harness | Issue any HTTP request to `127.0.0.1:3000` | `200`, `Content-Type: text/plain`, body `Hello, World!` + newline | [server.js:6-10] |
| Operator | Stop the process with an operating-system signal | Process terminates on the runtime default, with no shutdown message | [server.js:1-14] holds no signal handler |
| Operator | Bind the same address and port a second time | `EADDRINUSE` and exit code `1`, reported by the runtime because no `error` listener is registered | [server.js:12] |

The one interaction a person can perform against a rendered surface — opening `http://127.0.0.1:3000/` in a browser and reading the greeting — is read-only by construction. It offers no control to activate and no state to change, so it cannot be described as an interaction flow. §4.1 documents the system-side request lifecycle that underlies it.


## 7.8 Visual Design Considerations

No visual design consideration applies, because the project supplies no visual surface. Design tokens, layout grids, typography scales, colour palettes, spacing systems, iconography, motion and brand assets are all absent from the checkout, and no file expresses a presentation intent of any kind: the only presentation decision in the code is the media type `text/plain` [server.js:8].

| Visual design concern | Present | Evidence and consequence |
|---|---|---|
| Colour palette or theme tokens | No | No stylesheet or token file exists; background and foreground are the client's defaults |
| Typography, font family or font scale | No | No web font is loaded and no font family is declared; the client's plain-text renderer chooses the face |
| Layout, grid or spacing system | No | No document is served, so there is nothing to lay out |
| Brand assets — logo, wordmark, imagery | No | No binary asset, image or SVG exists in the tree |
| Iconography or favicon | No | No icon file exists; a browser's `/favicon.ico` request receives `text/plain` rather than an image [server.js:6-10] |
| Responsive breakpoints or viewport declaration | No | No `<meta name="viewport">` exists; there is no viewport behaviour for the project to control |
| Motion, transition or animation | No | No client-side code exists |
| Dark mode or theming support | No | No theme mechanism exists |
| Accessibility conformance (WCAG level, contrast, focus indicators, screen-reader structure) | No requirement is stated and no implementation exists | The tree contains no accessibility statement, `lang` attribute, ARIA attribute or semantic structure |
| Character encoding declaration | No — `Content-Type: text/plain` carries no `charset` parameter | The client's agent infers the encoding [server.js:8]; the 14-byte body is pure ASCII, so no mis-decoding can occur in practice |
| Internationalisation or localisation | No | One English literal, `Hello, World!` [server.js:9]; no locale, resource bundle or RTL consideration exists |

Presentation is entirely the client's. A browser given a `text/plain` response renders the fourteen bytes with its own plain-text viewer — typically a monospace face on its own default background, with the request URL standing in for a document title because no title can be supplied. None of those attributes originates in this repository, so there is no visual specification to review, and no design system for a future screen to conform to.

Should a visual surface ever be required, three constraints would frame it rather than any existing style guide: the zero-dependency posture, which would rule out a CSS framework or component library (§3.2.1, §3.2.4); the loopback-only bind, which would confine the audience to the host itself [server.js:3]; and the repository notice instructing that the checkout not be modified [README.md:2]. No such work is planned or described in the tree.


## 7.9 References

- `server.js` — the entire runtime, and the basis for every finding in this section: the single core `http` import, the `127.0.0.1` and `3000` constants, the inline handler that sets `200`, `Content-Type: text/plain` and a 14-byte literal body without reading `req`, the `listen` call and the readiness line (lines 1-14; header set at line 8, body at line 9).
- `package.json` — npm manifest establishing zero `dependencies` and zero `devDependencies`, and therefore no UI framework, component library, bundler or styling toolchain; its keys are exactly `name`, `version`, `description`, `main`, `scripts`, `author`, `license`, and `scripts` holds only the placeholder `test` entry (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3` with a single root `""` package entry and no resolved packages, confirming that no front-end package is installed even transitively (lines 1-13).
- `README.md` — the fixture notice, `# hao-backprop-test` and "test project for backprop integration. Do not touch!", which establishes that the project anticipates no human-facing use and that the checkout must not be modified (lines 1-2).
- Repository root `` — the complete inventory of four first-order files and no sub-folders, establishing the absence of `public`, `static`, `assets`, `views`, `templates`, `css`, `dist`, `build`, `src`, `frontend` and `client` directories, and of any markup, stylesheet, font, image or icon file.
- Cross-referenced specification sections: §1.3.2 (out-of-scope record covering routing, method semantics, and response headers beyond `Content-Type` such as cookies, CORS, caching and compression), §2.1 and §2.2 (feature catalog and functional requirements for the one behaviour that exists), §3.2.1 and §3.2.4 (front-end, mobile and rendering framework selections recorded as none, with justification), §4.1 (system-side request lifecycle), §5.1.1 (interface I-2, the HTTP request/response contract, and the absence of any administrative interface), §6.2.1 (no database, schema artifact or cache tier).
- Runtime probes against the checkout that establish the absence of a UI: `GET /` returned `200`, `Content-Type: text/plain`, `Content-Length: 14` with no charset, CSP, `Set-Cookie`, CORS or cache header; a 14-byte ASCII body confirmed byte by byte; `GET /index.html` and `HEAD /style.css` each returned the same `200 text/plain` greeting, proving there is no route table, static file serving or MIME mapping.
- No external web sources were used; every statement in this section rests on the repository files above and on the probes listed.


# 8. Infrastructure

## 8.1 Determination

**Detailed Infrastructure Architecture is not applicable for this system.**

The deployable unit is one 14-line CommonJS file that opens a single loopback socket and answers every request with a constant 14-byte body [server.js:1-14]. There is no compute to provision, no network to design, no managed service to select, no cluster to schedule and no pipeline to run: the artifact is the source checkout itself, and the host that runs it already exists before the project is used. The repository holds four tracked files — `README.md`, `package.json`, `package-lock.json` and `server.js` — and none of them is a deployment descriptor.

### 8.1.1 The Finding

Every concern this chapter normally documents resolves to the same verdict, and each row is checkable in the checkout rather than inferred.

| Infrastructure concern | State as built | Evidence |
|---|---|---|
| Provisioned compute, network, storage | None. The process runs on whatever host the operator launches it from; no resource is declared, requested or provisioned | [server.js:1-14]; root inventory |
| Environment tiers (dev, staging, prod) | None. One class of environment exists: a host executing the checkout | no environment, overlay or values file in the tree |
| Container image and registry | None. No `Dockerfile`, `docker-compose`, `.dockerignore`, image reference or tag | root inventory; no such file on any ref |
| Orchestration and scheduling | None. No Kubernetes, Helm, ECS, Nomad or Swarm manifest; no supervisor unit either | root inventory |
| Artifact build and repository | None. No build script, no `dist`, no registry configuration, no publish step | [package.json:6-8] declares only a placeholder `test` script |
| CI/CD pipeline | None. Delivery is a manual process start on the host | §3.6.4 reaches the same finding for build and CI |
| Infrastructure as code | None. No Terraform, CloudFormation, Pulumi, Ansible, Chef or Puppet file | root inventory |
| Observability infrastructure | None. No agent, exporter, collector or sink; two incidental signals exist (§6.5.1) | §6.5.2, §6.5.3 |
| Secrets management | Not required and not present. The process reads no credential, environment variable or argument | text search: no `process.env`, no `process.argv` anywhere in the tree |
| Backup target and disaster-recovery site | None. There is no persistent state to back up and no second site | §8.2.4 |
| Cost metering | Not applicable. Nothing metered is consumed; no cloud account is referenced | §8.2.5 |

### 8.1.2 Evidence of Absence

The absence is established positively — by enumerating everything the repository has ever contained — rather than by failing to find a keyword.

| Artefact class | Present | Basis for the finding |
|---|---|---|
| Root inventory at HEAD (`5313c12`) | Four files, no sub-directory | `git ls-tree -r --name-only HEAD` returns exactly `README.md`, `package-lock.json`, `package.json`, `server.js` |
| Every filename ever added on any ref | Seven, of which five are documentation | `README.md`, `package.json`, `package-lock.json`, `server.js`, `QA_REPORT.md`, and two generated documents under `blitzy/documentation/` |
| Any branch or historical commit holding a container, pipeline, IaC or orchestrator file | None | all refs inspected: `main`, `15_Dec`, `23-Oct`, `27-Oct`, `26_nov_2026` and the remote documentation branch |
| Configuration surface inside the source | Three lines touch anything outside the process | `require('http')`, `server.listen(port, hostname, …)` and `console.log(…)` at [server.js:1], [server.js:12] and [server.js:13]; zero matches for `process.env`, `process.argv`, `fs.`, `dns.`, `fetch`, `axios` and `dotenv` across every tracked file |
| Ability to run as a distributed component | None | the bind is the loopback literal `127.0.0.1` [server.js:3]; a call to the host's own routable address on port 3000 was refused (`curl` exit `7`), so no off-host peer can reach the process |
| Network footprint at runtime | Zero outbound connections; one listening loopback socket | socket table inspected on the listening PID: no established outbound flow |

### 8.1.3 Why the Absence Is By Design, Not a Gap to Close

Three properties of the project make a heavier infrastructure layer actively undesirable rather than merely unnecessary.

The checkout is a fixture, not a product. `README.md` names it a backprop integration test target and instructs that it not be touched [README.md:1-2]. A fixture consumed by an automated harness is valuable precisely because its behaviour is fixed and its setup is trivial; wrapping it in an image, a pipeline and a provisioning layer would add moving parts to the thing being verified without changing a single byte of its response.

Everything the system does fits in the runtime that is already present. `server.js` requires only the built-in `http` module [server.js:1], starts in about 35 ms, and needs no install step because the manifest declares no dependency [package.json:1-11]. There is no stage of the lifecycle at which infrastructure could contribute.

No consumer exists for provisioned infrastructure. Traffic arrives on loopback only, so there is no ingress to terminate, no certificate to manage, no load balancer to configure, no autoscaler with a metric to read, and no availability target that a second instance could satisfy — a second instance on the same host cannot even start (§8.2.2).

This chapter therefore records the absence and then documents what genuinely applies: the minimal build and distribution requirements, the measured resource envelope, the cost of the only host the system needs, and diagrams that separate what exists from what does not.

### 8.1.4 How to Read This Section

| Required area | Verdict as built | Where answered |
|---|---|---|
| Deployment environment | A single unmanaged host; no tiers, no IaC, no configuration surface | [8.2](#82-deployment-environment) |
| Cloud services | Not applicable; no provider, region, SDK or managed service is referenced | [8.3](#83-cloud-services) |
| Containerization | Not applicable; no container artefact exists on any branch | [8.4](#84-containerization) |
| Orchestration | Not applicable; nothing to schedule, and no second instance is possible per host | [8.5](#85-orchestration) |
| CI/CD pipeline | Not present; build and distribution reduced to documented manual steps | [8.6](#86-cicd-pipeline) |
| Infrastructure monitoring | Host tooling only; no agent, metric or audit record | [8.7](#87-infrastructure-monitoring) |
| External dependencies | Node.js runtime, npm, the host TCP/IP stack and git — nothing else | [8.8](#88-external-dependencies) |
| Maintenance | Relaunch and runtime validation; no patching, rotation or backup | [8.9](#89-maintenance-procedures) |
| Cost | $0 as built; roughly $3–$8 per month if a dedicated host were chosen | [8.2.5](#825-cost-estimate) |
| Diagrams | Infrastructure, deployment workflow, promotion flow and network architecture | [8.10](#810-required-diagrams) |


## 8.2 Deployment Environment

The deployment environment is a single host, managed by hand, running one foreground process from a source checkout. Nothing in the repository describes or constrains that host: there is no provisioning code, no configuration file, no environment variable read and no service unit. What follows therefore records the environment as measured, then states the resource envelope an operator must accommodate, the size of the backup and recovery obligation, and the cost of the only host involved.

### 8.2.1 Target Environment Assessment

**Environment type.** The system matches none of the four conventional categories, because each presupposes a provisioning decision the project never makes.

| Environment type | Applicable | Reason |
|---|---|---|
| On-premises (managed data centre) | No | No server fleet, rack, hypervisor or deployment pipeline is defined; the process runs on whichever machine the operator launches it from |
| Cloud (single provider) | No | No cloud account, region, credential, SDK or managed service is referenced anywhere in the tree (§8.3) |
| Hybrid | No | Neither half of a hybrid pair exists; there is no on-premises estate and no cloud estate to connect |
| Multi-cloud | No | No provider is used at all, so there is nothing to distribute across providers |
| **As built** | **Unmanaged single host** | A workstation or test machine with a Node.js runtime and a loopback interface; the checkout plus `node server.js` is the complete deployment |

**Geographic distribution.** There is none, and none is possible under the current source. The process binds `127.0.0.1:3000` [server.js:3-4], so it is reachable only from the machine it runs on; a request to the same host's routable address (`100.64.48.16:3000` in the inspected environment) was refused at the TCP layer with `curl` exit `7`. There is no region, zone, availability domain, replica or failover site, and no latency objective that distribution could serve.

**Resource requirements.** Every figure below was measured on this checkout rather than estimated.

| Resource | Measured requirement | Basis |
|---|---|---|
| CPU | One core, used negligibly: 0 CPU ticks over a 5 s idle sample, then 5 ticks (50 ms) for 100 sequential requests and 36 ticks (360 ms) for 1,000 — roughly 0.36–0.5 ms per request | `/proc/<pid>/stat` sampling at `CLK_TCK=100`; §2.4.2 records 15,875 requests/s at 50 concurrent connections |
| Memory | 47.7 MB resident at idle, 59.0 MB after 1,000 requests; 7 threads; ~751 MB of virtual address space reserved by V8 | `/proc/<pid>/status` (`VmRSS`, `VmPeak`, `Threads`); §6.5.4.2 records 57.9 → 61.2 MB over a 2,000-request run |
| Disk | The checkout is 913 bytes excluding `.git` (321 KB with it); the Node.js runtime occupying `/usr/bin/node` is 120 MB | `du -sb`; `du -sh` on the runtime |
| Network | One listening TCP socket on loopback port `3000`; zero outbound connections | socket table inspected while serving; no dependency exists that would require egress |
| Privileges | None beyond an ordinary user: port `3000` is above the 1024 privileged boundary, so no root or `CAP_NET_BIND_SERVICE` is needed | [server.js:4]; the process was launched as an unprivileged user throughout |
| Operating system | Linux 6.12.105+ x86_64 in the inspected environment; any platform with a Node.js 22 runtime qualifies, because the source calls no OS-specific API | `uname -srm`; [server.js:1-14] contains no platform or path handling |

**Compliance and regulatory requirements.** None are declared, and none attach by construction of the code.

| Regime concern | Position as built | Evidence |
|---|---|---|
| Personal data protection | No obligation arises: the handler never reads the request, holds no datastore and writes nothing to disk | [server.js:6-10]; `req` is declared and unused |
| Audit logging | No audit record is produced. The process emits one untimestamped line per lifetime | [server.js:13] |
| Access control | The loopback bind is the only control; there is no authentication, session or identity concept | [server.js:3]; §6.5.3 |
| Encryption in transit | None. The service speaks plain HTTP/1.1 on loopback; TLS would require a terminator or a source change | observed response headers carry no TLS indication |
| Licence obligations | MIT, with zero third-party packages, so no transitive licence inventory exists | [package.json:10]; `npm ls --all` returns an empty tree |
| Certification claims (SOC 2, ISO 27001, PCI DSS, HIPAA, FedRAMP) | None claimed, and none evidenced | no policy, control or attestation artefact in the tree |

If the system were ever exposed beyond loopback, the audit-logging and transport-encryption rows above would have to close first; §6.5.1 records the same precondition from the observability side.

### 8.2.2 Resource Sizing Guidelines

Sizing this system is a decision about one host, because the fixed port literal prevents a second instance from starting on the same machine [server.js:3-4]. A second launch was observed to exit `1` with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`.

| Sizing tier | Compute | Memory | Disk |
|---|---|---|---|
| As built — existing workstation | None allocated; shares the host with other work | 48–59 MB resident | 913 B checkout, 120 MB runtime |
| Minimum dedicated host | 1 vCPU | 512 MB | 1 GB |
| Scaled out — N hosts | 1 vCPU each | 512 MB each | 1 GB each |

The 512 MB memory floor is not a requirement of the code — measured residency is under 60 MB — but of the runtime: V8 reserves roughly 751 MB of virtual address space, and 512 MB is the smallest instance size generally offered by the providers priced in [8.2.5](#825-cost-estimate). Any smaller allocation risks the allocator rather than the workload.

| Sizing rule | Value | Basis |
|---|---|---|
| Instances per host | Exactly 1 | fixed `127.0.0.1:3000` bind [server.js:3-4]; `EADDRINUSE` observed |
| Requests per core | ≥ 15,875 per second at 50 concurrent connections | §2.4.2 instrumented baseline |
| Memory headroom | 8–10× measured residency, insufficient to exceed a 512 MB instance | 59.0 MB after 1,000 requests |
| Disk growth | Zero; the process opens no file for writing | file descriptors observed are stdin, stdout, stderr and `/dev/null` only |
| Egress bandwidth | Zero | no outbound connection was ever established |
| Scaling unit | One host per instance; aggregate capacity is N × per-instance capacity | no clustering, worker or child-process code exists in [server.js:1-14] |

No GPU, swap tuning, connection-pool sizing or JVM-style heap flag applies. The one capacity signal worth watching is resident memory: because the handler retains nothing between requests, a monotonic rise past about 120 MB indicates a different process or a modified checkout rather than load (§6.5.6.4).

### 8.2.3 Environment Management

**Infrastructure as code.** None. No Terraform, CloudFormation, Pulumi, Ansible, Chef, Puppet, Bicep or ARM template exists in the tree or in any branch's history — a fact established by enumerating every filename ever added (§8.1.2). Provisioning is a `git` checkout plus a Node.js runtime, performed by hand.

**Configuration management.** There is no configuration surface to manage. The address and port are module-level `const` values [server.js:3-4]; the process reads no environment variable, no command-line argument and no configuration file (text search across every tracked file returns zero matches for `process.env` and `process.argv`).

| Configuration mechanism | Present | Consequence |
|---|---|---|
| Environment variables | None read | A host cannot vary behaviour without editing the source |
| Configuration or values file | None | No per-environment overlay can exist |
| Command-line arguments | None parsed | The launch command takes no parameters |
| Feature flags or toggles | None | Behaviour is fixed at the commit level |
| Secrets or credential injection | None needed and none read | No secret store, vault or key is required anywhere in the lifecycle |

The practical consequence is that **the source itself is the configuration**. Changing the listening port, the bind address or the response body is a source edit, which `README.md` prohibits on this checkout [README.md:2]. Any environment differentiation would first require introducing a configuration surface that does not exist.

**Environment promotion strategy.** No development, staging or production tier exists; there is one environment class, and the only promotable unit is a commit.

| Promotion element | Present | What stands in its place |
|---|---|---|
| Environment tiers | None | A single host running the checkout |
| Promotion trigger | None | An operator checks out the same commit elsewhere |
| Approval gate | None | No pipeline or gate exists (§8.6.3) |
| Environment-specific configuration | None possible | Behaviour is identical everywhere by construction |
| Release identifier | No tags exist (`git tag` returns none) | The commit SHA — `5313c12` at HEAD — plus the manifest version `1.0.0` [package.json:3] |

Because behaviour is derived entirely from committed source, promotion reduces to replicating a commit on another host, and no drift is possible between environments. A bare copy of `server.js` alone, placed in a directory containing no `package.json` and launched from a different working directory, printed the ordinary readiness line and served `200` with the 14-byte body — the file needs nothing beside it and no particular location.

| Derived promotion step (not repository-defined) | Action | Verification |
|---|---|---|
| 1. Record the source identity | Note the commit SHA and `node --version` on the source host | Values recorded alongside the change |
| 2. Replicate | Check out the same commit on the target host | `git log -1` shows the same SHA |
| 3. Establish the runtime | Install Node.js 22.x (nothing pins the version — §8.8) | `node --version` recorded |
| 4. Launch and validate | Start the process, then probe it | Readiness line present; `GET` returns `200` / `text/plain` / 14 bytes |

### 8.2.4 Backup and Disaster Recovery

**Nothing persistent exists to back up.** The process holds no datastore, writes no file, opens no volume and keeps no state between requests; the observable evidence is a file-descriptor set limited to stdin, stdout, stderr and `/dev/null`.

| Asset | Persistence | Backup required |
|---|---|---|
| Application source (four files) | Git, with a remote `origin` and branches `main`, `15_Dec`, `23-Oct`, `27-Oct`, `26_nov_2026` | Yes — satisfied by version control, not by a backup product |
| Node.js runtime | Reinstallable from the vendor | No |
| Process state, cache, queue | None exists | No |
| Database, object store, volume | None exists | No |
| Secrets and keys | None exists | No |
| Logs | One line per process lifetime, written to inherited stdout | No — and none is recoverable once the stream is lost |

**Recovery point and recovery time.** The recovery point is the last commit: zero data loss is inherent, because there is no data. Recovery time is dominated by obtaining a host and installing the runtime, not by the application — once Node.js is present, a launch reached readiness in about 35 ms in every measured run.

| Failure | Detection | Recovery | Residual risk |
|---|---|---|---|
| Port `3000` held by a stale copy | New launch exits `1` with `EADDRINUSE`; probes are refused or answered by the wrong process | Identify the holder, stop it, relaunch | Brief outage; a foreign process on port 3000 must be resolved by the host owner |
| Host reboot | Listener absent, probes refused | Manual relaunch — nothing restarts the process, because no service unit or supervisor exists | **Outage until a human acts; the largest infrastructure gap in the system** |
| Runtime removed or upgraded | Launch fails, or behaviour changes after an upgrade | Reinstall Node.js 22.x, then validate the response contract | Uncontrolled: no `engines` range pins the runtime (§8.8) |
| Host or disk loss | Host unreachable | Provision a new host, clone the commit, install the runtime, relaunch | None for source integrity; no state is lost because none exists |

**Redundancy is not achievable as built.** Two instances cannot coexist on one host, and a second host would not help a remote caller: the loopback bind means neither instance is reachable from off-machine. Availability beyond the local host would require a source change to the bind address or a proxy in front of the process — both outside the checkout [README.md:2].

**Derived recovery procedure.** Clone the repository at commit `5313c12`; install Node.js 22.x; confirm port `3000` is free on loopback; run `node server.js` (or `npm start`, which falls back to it); read the readiness line `Server running at http://127.0.0.1:3000/`; confirm a `GET` on any path returns `200`, `Content-Type: text/plain` and a 14-byte body. There is no restore step, no schema migration and no data reconciliation.

### 8.2.5 Cost Estimate

**As built, the incremental infrastructure cost is zero.** No cloud resource is billed, no managed service is subscribed and no licence is purchased.

| Cost line | As built | Note |
|---|---|---|
| Compute | $0 | Reuses a host that already exists; no instance is provisioned |
| Managed services, storage, egress | $0 | None consumed; zero outbound connections observed |
| Software licences | $0 | MIT licence [package.json:10], with zero third-party packages to license or audit |
| CI/CD compute | $0 | No pipeline exists (§8.6) |
| Observability tooling | $0 | No agent, exporter or SaaS monitoring account |

**Illustrative cost if a dedicated host were chosen.** The repository selects no provider, so the figures below are published list prices retrieved 2026-12-15 for the smallest generally available instance on each platform — each comfortably exceeds the measured 1 vCPU / 512 MB envelope.

| Platform and instance | vCPU / memory | Monthly list price | Note |
|---|---|---|---|
| AWS Lightsail, smallest | 2 vCPU / 512 MB / 20 GB SSD | $3.50 IPv6-only; $5.00 with public IPv4 | IPv4 is needed only if the host must be reached remotely, which the loopback bind already prevents |
| AWS EC2 `t4g.nano` (`us-east-1`, on-demand) | 2 vCPU / 0.5 GiB, Arm | $3.07 | $0.0042/hour |
| AWS EC2 `t3.nano` (`us-east-1`, on-demand) | 2 vCPU / 0.5 GiB, x86 | $3.80 | $0.0052/hour |
| Google Cloud `e2-micro` (`us-central1`) | 0.25 vCPU / 1 GiB | $6.11 | One instance per month is free in `us-central1`, `us-east1` and `us-west1` |
| Azure `B1s` (East US, pay-as-you-go, Linux) | 1 vCPU / 1 GiB | $7.59 | $0.0104/hour |
| Hetzner `CX23` | 2 vCPU / 4 GB / 40 GB NVMe | €6.53 gross, €5.49 net | Includes 19% VAT; IPv4 adds €0.50/month |

**Block storage would not be needed.** The process writes nothing, so no additional volume is required beyond the boot disk included with the instances above. For completeness, published rates retrieved 2026-12-15 are AWS EBS `gp3` at $0.08 per GB-month, Google Cloud standard persistent disk at $0.04, Azure Standard SSD `E1` at $0.30 per 4 GiB (about $0.075 per GiB-month) and Hetzner volumes at €0.057 per GB-month.

**Continuous integration, if one were authorised.** GitHub Actions is free on public repositories; private-repository allowances are now expressed as monthly compute amounts ($12 on Free, $18 on Pro and Team, $300 on Enterprise Cloud, equating to roughly 2,000, 3,000 and 50,000 Linux 2-core minutes), with $0.006 per additional Linux 2-core minute and $0.25 per GB-month for artifact storage. A single smoke-test job of under a minute per run would sit inside the smallest allowance.

| Change that would raise the estimate | What it adds | Order of magnitude |
|---|---|---|
| Exposing the service beyond loopback | A source change to the bind address, plus ingress, TLS termination and host firewall rules | One extra host or load balancer on top of the $3–$8 host |
| Adding observability | An agent or an external probe with retention | Probe minutes are negligible; a managed APM tier is not |
| Adding a pipeline | Runner minutes and artifact storage | $0–$6 per month at fixture volumes |
| Containerising | A registry and image storage | $0.25 per GB-month and upward |
| Orchestrating | A managed control plane | Tens of dollars per month — an order of magnitude above the entire workload's compute cost |

The realistic cost of running this system is therefore one small host at roughly $3–$8 per month, and $0 on the machine it already runs on. Every higher tier in the table above buys infrastructure the application would not use.


## 8.3 Cloud Services

**Cloud services are not used by this system.**

No cloud provider appears anywhere in the repository: there is no account identifier, region, availability zone, access key, SDK import, managed-service endpoint, provisioning template or billing construct in the tree, and no such file has ever been tracked on any branch (§8.1.2). The runtime confirms the same fact from the other direction — the process holds zero outbound connections, so it calls no remote API at any point in its life, and the manifest declares zero dependencies, so no cloud SDK could be imported even if one were called [package.json:1-11].

| Cloud capability class | Used | Why it is absent |
|---|---|---|
| Compute (managed VM, PaaS, serverless) | No | The process runs on the host's own Node.js runtime; no deployment target is configured or referenced |
| Networking (VPC, load balancer, managed DNS, CDN) | No | The single socket binds loopback; there is no ingress to route and no name to resolve |
| Storage (object, block, managed database) | No | The process opens no file for writing and holds no datastore |
| Identity (IAM role, identity provider, federation) | No | No credential is read; no request carries an identity |
| Observability (provider logging, metrics, tracing) | No | No agent or exporter exists; the only output is one stdout line (§6.5.3) |
| Secrets (KMS, secrets manager) | No | Nothing to protect and nothing to fetch |
| Messaging and queues | No | No producer, consumer or broker client exists |

The specification's reference default stack names AWS as a cloud platform. §3.6.6 records that item as an unimplemented reference rather than a technology choice, and the code agrees: no AWS service, region, credential or SDK is present. Nothing in the repository justifies selecting a provider, so none is selected here either.

**What would make cloud services applicable.** Any one of the following would require a provider decision this section could then document: a bind address that accepts off-host traffic, a persistent store, a managed identity, more than one instance, or a published availability objective. Until the first of those exists, a cloud architecture would describe a system other than this one.


## 8.4 Containerization

**Containerization is not used by this system.**

No container artefact of any kind exists: no `Dockerfile`, no `docker-compose.yml`, no `.dockerignore`, no image reference, tag or digest, and no registry configuration — on any branch, at any commit. The process runs directly on the host runtime, and the only isolation it has is the loopback bind [server.js:3].

| Container concern | State as built | Consequence |
|---|---|---|
| Container platform and runtime | None (no Docker, Podman, containerd or nerdctl configuration) | Nothing to build, run or push |
| Base image strategy | None — no image is referenced anywhere | No base-image patch cadence is owed |
| Image versioning and tagging | None | No artefact identity exists beyond the commit SHA |
| Build optimisation (multi-stage, layer caching) | Not applicable | There is no build step at all (§8.6.1) |
| Image security scanning (Trivy, Grype, Snyk, SBOM) | None | There is no image to scan; an SBOM of the application would list zero packages |
| Registry storage and retention | None | No repository, no retention policy, no pull credential |

**Why it is absent, and what it would take.** The artefact is containerisable in principle — one self-contained file, no dependencies, under 60 MB of resident memory — and a container would be the cheapest available way to add filesystem and process isolation. Two obstacles stand in the way, and both are facts about the checkout rather than preferences.

First, a containerised copy would still be unreachable. The bind address is the `const` literal `127.0.0.1` [server.js:3] and the process reads no environment variable, so the listener would exist only inside the container's own network namespace. Making it reachable would require editing the source, which `README.md` prohibits on this checkout [README.md:2].

Second, adding container files would itself be new scope against a repository marked off-limits. Were that authorised, the design that mirrors what already runs would be: a slim Node.js 22 base image matching the observed `v22.23.5` runtime; a single copy of `server.js`; no dependency-install layer, because `npm ci` resolves nothing (§8.6.1); an unprivileged user, because binding port `3000` needs no privilege; and an image scan with a generated SBOM as the security gate. None of it exists today, and none of it is described here as present.


## 8.5 Orchestration

**Orchestration is not used by this system, and the current source prevents it.**

| Orchestration concern | State as built | Why it is absent or impossible |
|---|---|---|
| Platform (Kubernetes, ECS, Nomad, Swarm) | None — no manifest, chart, task definition or compose file | No container or deployment descriptor exists to schedule (§8.4) |
| Cluster architecture, node pools, control plane | None | One host runs one process launched by hand |
| Deployment strategy (rolling, blue-green, canary) | None | Two versions cannot coexist on a host: both would need port `3000`, and the second bind fails with `EADDRINUSE` (observed, exit `1`). No second-port surface exists, because the port is a `const` [server.js:4] |
| Auto-scaling configuration | None | No in-process metric is exported and no request field is read, so an autoscaler would have no signal to act on; and the fixed port caps scale-up within a host at one |
| Resource allocation (requests, limits, quotas) | None | The process reads no limit or quota configuration and has no notion of a container boundary |
| Ingress, service discovery, service mesh | None | The listener is loopback-only, so there is nothing for an ingress controller or registry to route to |
| Restart policy and self-healing | None | No supervisor, unit or orchestrator restarts the process after a crash or a reboot (§8.2.4) |
| Health probes for an orchestrator to consume | Not defined, but not needed | Any path answers `200` with the constant body, so a liveness probe could be configured — there is simply no orchestrator to configure it in (§6.5.4.1) |

Orchestration exists to schedule replicas, roll them without downtime and scale them against a signal. This system has one replica, cannot host two on the same machine, and exports no signal. Even the health-probe question is moot, because there is nothing to register a probe with.

**What would make orchestration applicable.** A configurable port or a second port surface, a bind address a service mesh could front, an exported metric for a horizontal autoscaler to read, and an artefact for a scheduler to run. Each is a source or packaging change that does not exist, and each would be preceded by the containerisation work of [8.4](#84-containerization).


## 8.6 CI/CD Pipeline

No pipeline exists. The single commit `5313c12` ("Add files via upload") was placed in the repository directly, no workflow, Jenkinsfile, `.gitlab-ci.yml`, CircleCI or Azure Pipelines file has ever been tracked on any branch, and delivery reduces to an operator starting the process on a host. What a pipeline would otherwise automate is small enough to state exhaustively, so the build and distribution requirements are documented here as the manual steps that stand in its place.

### 8.6.1 Build Requirements

| Build-pipeline element | State as built | Evidence |
|---|---|---|
| Source control trigger (push, pull request, tag) | None. No workflow file exists, and no tag has ever been created | `git tag` returns none; every ref inspected (§8.1.2) |
| Build environment | Nothing provisioned. The only requirements a runner would need are a Node.js 22 runtime and the npm CLI | `node --version` → `v22.23.5`; `npm --version` → `11.21.3` |
| Dependency resolution | Nothing to resolve: zero dependencies are declared or locked | `npm ls --all` → empty tree; `npm ci --dry-run` → "up to date in 160ms" |
| Lockfile validation | Possible but empty of consequence: `lockfileVersion: 3` pins no package | [package-lock.json:1-13] |
| Compile, bundle, transpile, minify | None. The single static check available passes | `node --check server.js` exits `0` |
| Artefact generation | Undeclared, but reproducible with the platform tool | `npm pack --dry-run` produces `hello_world-1.0.0.tgz` |
| Artefact storage or registry | None. No publish script, no `.npmrc`, no registry reference | [package.json:1-11] |
| Quality gates | None effective: the only script fails by design | `npm test` prints `Error: no test specified` and exits `1` [package.json:7] |
| Lint, format, type gates | None configured; no ESLint, Prettier, EditorConfig or TypeScript configuration exists | root inventory |
| Pipeline credentials and secrets | None required, because the application reads no credential | text search: no `process.env` anywhere |

**The artefact that `npm pack` would produce.** Running the pack in dry-run mode reports a tarball of three files — `README.md` (73 B), `package.json` (251 B) and `server.js` (342 B) — with package size 553 bytes, unpacked size 666 bytes, `shasum` `151ead41a20e47c281096dfc7588962992c457b3` and integrity `sha512-6GBB8lnr3lhtQ…GPDqI0hTs3HQQ==`. `package-lock.json` is excluded by npm's defaults. The tarball is a faithful distribution of the four tracked files minus the lockfile, but it is not loadable as a library: `main` names `index.js`, which does not exist, so `server.js` is only ever executed for its side effect of listening [package.json:5].

**What a truthful quality gate would assert.** The repository defines none, so the following is derived from the contract the code implements — and each item is what a passing pipeline run would have to prove.

| Gate | Command | Pass condition |
|---|---|---|
| Syntax | `node --check server.js` | Exit `0` |
| Launch | `node server.js`, capturing stdout | Readiness line `Server running at http://127.0.0.1:3000/` appears once, in about 35 ms |
| Response contract | `curl` a `GET` on any path | `200`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!` |
| Output hygiene | Inspect the captured streams | Exactly one stdout line and empty stderr for the process lifetime |
| Shutdown | Send `SIGTERM` | Process ends, port `3000` released within a second |

The placeholder `test` script must not be wired into a pipeline as it stands: it exits `1` by design, so any build invoking `npm test` fails unconditionally.

### 8.6.2 Distribution and Deployment Procedure

**Distribution as built.** Two routes exist, neither automated. The first is a `git` checkout at commit `5313c12`, obtainable from the project's `origin` remote across branches `main`, `15_Dec`, `23-Oct`, `27-Oct` and `26_nov_2026`. The second is the file itself: a bare copy of `server.js` placed in a directory containing no `package.json`, launched from an unrelated working directory, printed the ordinary readiness line and served `200` with the 14-byte body. The single file is self-sufficient and location-independent, which is what makes hand distribution viable. The `npm pack` tarball of §8.6.1 would be a third route if a registry existed to carry it.

| Deployment strategy | Feasible | Reason |
|---|---|---|
| Blue-green | No | Two versions cannot run concurrently on one host: both require port `3000`, and the second bind fails with `EADDRINUSE` |
| Canary | No | No traffic-splitting mechanism exists, and the loopback bind admits no routed traffic to split |
| Rolling | No | A rolling update presumes more than one instance; exactly one can exist per host |
| **Recreate (as built)** | **Yes** | Stop the running copy, then start the new one — with a measurable availability gap between the two |

**Deployment procedure.** Six steps, each with the verification that ends it.

| Step | Command | Verification |
|---|---|---|
| 1. Obtain the source | `git checkout 5313c12` (or copy `server.js`) | `git log -1` shows the intended commit |
| 2. Confirm the runtime | `node --version` | A 22.x runtime; record the exact version, since nothing pins it (§8.8) |
| 3. Free the port | `lsof -ti tcp:3000 -sTCP:LISTEN` | No output; a listed PID is a stale copy or a conflict |
| 4. Launch | `node server.js`, or `npm start` via npm's fallback | One readiness line on stdout, empty stderr |
| 5. Validate | `curl -D - http://127.0.0.1:3000/` | `200`, `text/plain`, `Content-Length: 14` |
| 6. Record | Capture stdout if the run is unattended | One line per lifetime retained with its capture timestamp |

Step 3 is not optional. A live test of the recreate pattern reproduced the failure it prevents: a stale `node server.js` still holding `127.0.0.1:3000` made the new launch exit `1` with `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` and the trace `code: 'EADDRINUSE', errno: -98, syscall: 'listen'`. Killing the holder freed the port, confirmed by a refused connection (`curl` exit `7`).

**Rollback.** Rollback is a checkout of the previous commit followed by the same launch and validation steps. No data migration, schema change, cache warm-up or compensating transaction is involved, because the process holds no state. One limitation should be stated plainly: the history contains a single application commit, so there is no earlier application version to roll back to today. Rollback becomes meaningful only once the source changes.

**Post-deployment validation.** A `GET` — not a `HEAD` — on any path, asserting status `200`, `Content-Type: text/plain` and a 14-byte body. A `HEAD` probe returns `200` with the body suppressed and would therefore pass while the payload assertion went untested (§6.5.4.1). Startup failure surfaces immediately as exit `1` plus a stderr trace; normal operation produces no stderr at all, which makes any stderr output a positive failure signal.

**Release management.** No tags exist, no changelog or release note is kept, and no version bump discipline is defined. The manifest records `version` `1.0.0` [package.json:3], and the only reliable release identity is the commit SHA. A release process would have to be introduced before it could be documented; as built, a release is the act of pointing an operator at a commit.

**Environment promotion workflow.** There are no environments to promote between (§8.2.3). The promotable unit is the commit, and promotion is the act of checking that commit out on another host and repeating the validation above. Because no configuration surface exists, the same commit cannot behave differently across hosts.

### 8.6.3 Pipeline Design, If Authorised

No pipeline is implemented, and none is proposed as present. The design below is derived from what the repository would need, so that the first authorised change has a defined shape rather than an open survey.

| Stage | Command or action | Gate |
|---|---|---|
| 1. Checkout | Retrieve the repository at the target commit | Commit SHA recorded in the run log |
| 2. Runtime setup | Install Node.js 22.x | Version recorded, since the manifest pins none |
| 3. Dependency install | `npm ci` | Exit `0`; resolves nothing and fetches nothing (160 ms observed) |
| 4. Static check | `node --check server.js` | Exit `0` |
| 5. Smoke test | Launch the process, poll stdout for the readiness line, then `curl` any path | Readiness line appears once; `200`, `text/plain`, 14 bytes |
| 6. Teardown | Terminate the process, confirm the port is free | No listener on `127.0.0.1:3000` |

Two constraints govern whether this can be built. The first is that poluting the pipeline with `npm test` would make every run red until the placeholder is replaced, so stage 4 or 5 must carry the gate instead. The second is that every file the pipeline needs — a workflow definition — would be a new file in a checkout `README.md` marks off-limits [README.md:2], so authorisation on the project's part is a precondition, not a formality.

The cost of such a pipeline is negligible: one job, under a minute per run, inside the smallest private-repository allowance on GitHub Actions or free on a public repository (§8.2.5).


## 8.7 Infrastructure Monitoring

No infrastructure monitoring exists as a repository asset: there is no agent, exporter, collector, dashboard, alert rule or audit configuration, and the runtime emits one untimestamped line per process lifetime. §6.5 documents the monitoring architecture, the emitted signals and the alert threshold matrix in full and reaches the same applicability verdict for this system; this sub-section covers only the infrastructure layer and cross-references that material rather than restating it.

| Infrastructure monitoring area | Mechanism as built | Limitation |
|---|---|---|
| Resource monitoring (CPU, memory, disk, threads) | Host tooling only — `ps`, `/proc` and the socket table, read against the listening PID | Accurate at sample time, with no history, no retention and no alerting |
| Performance metrics | External probing of the response contract; measured baselines of 15,875 requests/s at 50 concurrent connections and 0.063 ms mean latency (§2.4.2), and about 0.36–0.5 ms of CPU per request | No in-process series exists; per-request values are unavailable from the service |
| Cost monitoring | Not applicable — nothing metered is consumed: no cloud resource, no egress, no storage | Were the system hosted, the provider's own billing would be the only source, and there would be nothing to attribute |
| Security monitoring | TCP-layer facts only: the loopback bind and refusals of off-host connections | No authentication events, no request log and no audit trail; activity on the host account is invisible to the process |
| Compliance auditing | One stdout line per launch, carrying no timestamp and no identity | No record of who ran which commit, when, on which runtime |

**What is actually checkable from the infrastructure layer.** Because the process publishes nothing, every actionable infrastructure check is made from outside it, and each of the following rests on a behaviour measured in this section.

| Check | How it is performed | Threshold or trigger |
|---|---|---|
| Process present after a reboot | Probe `127.0.0.1:3000`; a refused connection means no listener | Immediate on any host restart — nothing restarts the process, because no service unit exists (§8.2.4) |
| Port `3000` conflict | Attempt a bind, or inspect the listener on the port | Any second launch exits `1` with `EADDRINUSE` |
| Runtime version drift | Record `node --version` at launch | Any change from the 22.x line is unvalidated, because no `engines` range pins the runtime (§8.8) |
| Process footprint | Sample resident memory on the listening PID | Above ~120 MB, or a monotonic rise, indicates a foreign process or a modified checkout (§6.5.6.4) |
| Host disk capacity | Free space on the volume holding the runtime | About 1 GB: 120 MB of runtime plus the operating system; the application itself adds under 1 KB |

**The gap to close first.** The most consequential infrastructure defect is not a missing metric but a missing supervisor: no systemd unit, init script, process manager or restart policy exists, so a host reboot, an unhandled error or an operator closing the terminal leaves the service down with no automatic recovery and no notification (§6.5.3.4). Every other gap above is observable by a human with host access; this one is silent. Closing it requires a new file — a service unit or a supervisor configuration — which is a change to a checkout `README.md` marks off-limits [README.md:2], and is therefore a decision for the project rather than an inference from the code.


## 8.8 External Dependencies

The system has four external dependencies, all of them infrastructural: a Node.js runtime, the npm CLI that ships beside it, the host's TCP/IP stack with a loopback interface, and a `git` client to obtain the checkout. Nothing else is contacted, installed or licensed at build time or at run time, and the repository pins none of them.

| Dependency | Role | Version as built | Pinned by the repository |
|---|---|---|---|
| Node.js runtime | Executes `server.js`; supplies the built-in `http` module | v22.23.5 (observed) | No — the manifest has no `engines` field [package.json:1-11] |
| npm CLI | `start` fallback, `test`, `pack` | 11.21.3 (observed) | No — no `packageManager` field |
| Node core `http` module | HTTP/1.1 server and socket handling | Bundled with the runtime | No — tracks whichever runtime is installed |
| Host OS TCP/IP stack and loopback interface | Transport; permits the `127.0.0.1:3000` bind | Linux 6.12.105+ x86_64 (observed) | No — no OS assertion anywhere |
| `git` client and the project's `origin` remote | Obtain the checkout | Host client | No |

**Positively absent dependencies.** Each of the following would normally appear in a register like this one; none exists here, and none is reachable from the code.

| Dependency class | Status | Basis |
|---|---|---|
| Package registry (`registry.npmjs.org`) | Not contacted at build or run time | Zero dependencies declared and zero locked; `npm ci --dry-run` resolves nothing |
| DNS resolver | Never used | No `dns` module usage; no hostname is resolved anywhere in the tree |
| TLS certificates, CA bundle, terminator | Not used | Plain HTTP/1.1 on loopback; no `https` module usage, no certificate path |
| Identity provider, secret store, KMS | Not used | No credential, token or key is read; no `process.env` access exists |
| Database, broker, cache, object storage | Not used | No driver, connection string or client library is declared or locked |
| Telemetry sink, log aggregator, APM | Not used | One `console` call site and no network client of any kind (§6.5.3) |
| Time synchronisation | Not required | No timestamp is produced, validated or compared |

**Version drift is the live risk.** With no `engines` range and no locked packages, nothing constrains the runtime: any Node.js major can be installed on a host, and a major upgrade can change the HTTP parser behaviour and the keep-alive and timeout defaults the contract depends on. The observed responses carry `Keep-Alive: timeout=5` from runtime defaults, not from application code — `server.js` sets no timeout of any kind [server.js:1-14]. The pairing of Node.js 22.23.5 with npm 11.21.3 seen in the inspected environment is a property of that host, not a requirement of the repository. Recording both versions at every launch, as [8.6.2](#862-distribution-and-deployment-procedure) step 2 prescribes, is the only control available without a source change.


## 8.9 Maintenance Procedures

The maintenance burden of this system belongs almost entirely to the host, not to the application. There is nothing to patch, rotate, vacuum, back up or compact; the recurring obligation is to relaunch the process and to validate the response contract after any change to the runtime.

| Activity | Trigger or frequency | Procedure | Verification |
|---|---|---|---|
| Start | On demand | `node server.js`, or `npm start` via npm's fallback | One readiness line on stdout, empty stderr |
| Stop | On demand | Send `SIGTERM`; termination is immediate, with no drain and no shutdown message | Process absent, port `3000` released within a second |
| Restart | After any change or unexpected termination | Free port `3000` first, then launch | `GET` returns `200` with a 14-byte body |
| Recovery after a host reboot | Every reboot | Manual relaunch — nothing restarts it | Listener present on `127.0.0.1:3000` |
| Runtime upgrade | Whenever the host's Node.js changes | Record the version, launch, then validate | `200`, `text/plain`, 14 bytes |
| Dependency patching | Never for packages — none exist | Not applicable; OS and runtime patching belong to the host owner | — |
| Log rotation and retention | Not required | One line per process lifetime; the process writes no file | Captured stream holds exactly one line |
| Disk, backup, restore | Not required | The process opens no file for writing | Descriptors limited to stdin, stdout, stderr and `/dev/null` |
| Source change control | Any edit to `server.js` | Prohibited by the project's own notice [README.md:2]; requires explicit authorisation | Commit SHA recorded before and after |
| Decommission | End of use | Stop the process, delete the checkout, release the host | No listener and no residual artefact |

**Maintenance windows are unnecessary and impossible.** A restart is the only maintenance action, it completes in milliseconds, and it cannot be made seamless: two instances cannot coexist on one host, so an old and a new process cannot overlap on port `3000` (§8.6.2). The availability cost of maintenance is a single restart gap, which a caller observes as a refused connection.

**What a maintainer should record at each change.** The commit SHA, the `node --version` in force, and the result of one `GET` probe. Those three values are the complete evidence that a change left the system serving the contract it exists to serve; nothing else about the deployment is variable.


## 8.10 Required Diagrams

Four diagrams are required. None is maintained in the repository — there is no diagram source of any kind in the tree — so each is drawn here from the code and the measurements recorded above. Every diagram separates what exists (solid edges) from what does not (dashed edges), so the infrastructure topology and its absence are visible in one view.

### 8.10.1 Infrastructure Architecture

The architecture has three zones: the host, which is the entire deployment environment; the caller, which must live on the same host; and the infrastructure components that a conventional architecture diagram would show and this repository does not contain.

```mermaid
flowchart TB
    subgraph HostZone["Host — the only deployment environment"]
        Checkout["Source checkout<br/>4 files · 913 bytes<br/>commit 5313c12"]
        NodeRt["Node.js runtime v22.23.5<br/>120 MB on disk"]
        Proc["Process: node server.js<br/>7 threads · 47.7 to 59.0 MB RSS"]
        Sock["Listening socket<br/>127.0.0.1 port 3000"]
        Stdout["stdout<br/>one readiness line per launch"]
    end
    subgraph CallerZone["Caller — same host only"]
        Harness["Integration harness or operator curl"]
        HostTools["Host tooling: ps, proc, socket table"]
    end
    subgraph AbsentZone["Not present on any branch at any commit"]
        CloudSvc["Cloud account, region, managed service"]
        ImageArt["Container image and registry"]
        Orchestr["Orchestrator, cluster, service unit"]
        IaCArt["Infrastructure as code"]
        PipeArt["CI/CD pipeline and artefact store"]
        Telemetry["Metrics, logs, traces, alerting"]
    end
    Checkout --> NodeRt
    NodeRt --> Proc
    Proc --> Sock
    Proc --> Stdout
    Harness -->|"HTTP/1.1 over loopback"| Sock
    Sock -->|"200 text/plain 14 bytes"| Harness
    HostTools -.->|"samples the PID only"| Proc
    Checkout -.->|"no image is built from it"| ImageArt
    Proc -.->|"no manifest schedules it"| Orchestr
    Proc -.->|"no agent exports anything"| Telemetry
    Checkout -.->|"no workflow builds it"| PipeArt
    Proc -.->|"no account or API call"| CloudSvc
    Checkout -.->|"no provisioning code"| IaCArt
```

**Figure 8-1 — Infrastructure architecture.** One host, one runtime, one process and one loopback socket; the six dashed links mark the infrastructure components a conventional architecture would show, none of which the repository contains.

The asymmetry is the finding: every solid edge stays inside a single machine. Nothing in the architecture crosses a host boundary, so no component exists that could be provisioned, scheduled, scaled or monitored remotely.

### 8.10.2 Deployment Workflow

The deployment workflow is a manual procedure executed on the host. It branches on the two failure modes that were actually observed — a held port and an unmet runtime prerequisite — and it terminates in either a live service or a rollback.

```mermaid
flowchart TD
    Start(["Operator needs the fixture running"]) --> Obtain["Obtain the checkout at the intended commit"]
    Obtain --> NodeCheck{"Node.js 22.x available?"}
    NodeCheck -->|"no"| Install["Install the Node.js runtime<br/>record the version installed"]
    Install --> PortCheck
    NodeCheck -->|"yes"| PortCheck{"Port 3000 free on loopback?"}
    PortCheck -->|"no"| FreePort["Identify the holding process and stop it"]
    FreePort --> PortCheck
    PortCheck -->|"yes"| Launch["Launch: node server.js<br/>or npm start"]
    Launch --> BindCheck{"Bind succeeded?"}
    BindCheck -->|"no"| BindFail["Exit code 1<br/>EADDRINUSE trace on stderr"]
    BindFail --> FreePort
    BindCheck -->|"yes"| ReadyLine["Readiness line printed once<br/>about 35 ms after launch"]
    ReadyLine --> ProbeCheck{"GET any path returns 200<br/>text/plain and 14 bytes?"}
    ProbeCheck -->|"no"| Triage["Inspect stdout and stderr<br/>verify commit and runtime version"]
    Triage --> Rollback["Roll back to the previous commit<br/>and relaunch"]
    Rollback --> Launch
    ProbeCheck -->|"yes"| Live(["Live on 127.0.0.1 port 3000"])
```

**Figure 8-2 — Deployment workflow.** Recreate-style deployment with the port-conflict and validation branches; rollback is a commit change and a relaunch, with no data step.

Two properties of this workflow matter operationally. The port check must precede the launch, because a back-to-back restart without it fails deterministically rather than intermittently. And the validation branch must issue a `GET`: a `HEAD` probe returns `200` with the body suppressed and would pass while the payload went unchecked.

### 8.10.3 Environment Promotion Flow

There is no promotion flow. The single environment class, the absence of configuration, and the absence of any pipeline mean the same commit is the only promotable unit, and "promotion" is the act of replicating that commit on another host.

```mermaid
flowchart LR
    subgraph AsBuilt["As built — one environment class"]
        CommitArt["Commit 5313c12<br/>the only promotable unit"]
        HostArt["Host running the checkout"]
        VerifyArt["Validation<br/>readiness line plus GET probe"]
    end
    subgraph NotPresent["Promotion stages that do not exist"]
        DevTier["Development environment"]
        StageTier["Staging environment"]
        ProdTier["Production environment"]
        GateJob["Approval gate or promotion job"]
    end
    CommitArt --> HostArt
    HostArt --> VerifyArt
    CommitArt -.->|"no separate development tier"| DevTier
    CommitArt -.->|"no separate staging tier"| StageTier
    CommitArt -.->|"no separate production tier"| ProdTier
    DevTier -.->|"no gate can arbitrate a promotion"| GateJob
    StageTier -.-> GateJob
    GateJob -.->|"no promotion mechanism exists"| ProdTier
    VerifyArt -->|"replicate the same commit on another host"| HostArt
```

**Figure 8-3 — Environment promotion flow.** The only real path is replicate-and-validate; the four dashed stages are the promotion machinery a multi-environment system would have, none of which exists.

Because behaviour is derived entirely from committed source and no configuration surface exists, replication cannot introduce drift: two hosts running the same commit behave identically. That is the one advantage of having no environment tiers — and the reason a promotion process would add nothing until a configuration surface is introduced.

### 8.10.4 Network Architecture

The network architecture is a single loopback listener with no ingress, no egress and no dependency on name resolution or transport security.

```mermaid
flowchart TB
    subgraph HostNet["Host network namespace"]
        LocalIface["Loopback interface 127.0.0.1"]
        Listener["TCP port 3000 LISTEN<br/>unprivileged port, no root needed"]
        RoutableIface["Routable interface<br/>host address, no listener on port 3000"]
        ProcNet["node server.js<br/>zero outbound connections"]
    end
    subgraph Permitted["Permitted clients"]
        SameHostClient["Any process on the same host"]
    end
    subgraph Refused["Refused clients"]
        OffHostClient["Off-host caller to the host address port 3000<br/>connection refused, curl exit 7"]
    end
    subgraph AbsentNet["Network dependencies not present"]
        Resolver["DNS resolver"]
        Terminator["TLS terminator or certificate"]
        UpstreamSvc["Upstream API, database or broker"]
    end
    SameHostClient -->|"HTTP/1.1 request"| LocalIface
    LocalIface --> Listener
    Listener --> ProcNet
    ProcNet -->|"200 text/plain 14 bytes"| SameHostClient
    OffHostClient -.->|"no route to a loopback-bound socket"| RoutableIface
    ProcNet -.->|"never resolves a name"| Resolver
    ProcNet -.->|"plain HTTP, no handshake"| Terminator
    ProcNet -.->|"never connects outward"| UpstreamSvc
```

**Figure 8-4 — Network architecture.** One listener on loopback; the routable interface carries no listener, and the process opens no outbound connection.

| Port | Protocol | Bind address | Exposure | Privilege required |
|---|---|---|---|---|
| 3000 | TCP | `127.0.0.1` | Loopback only — reachable from the local machine and nowhere else | None: the port is above 1024, so no root or capability is needed |

| Network control | As built | Note |
|---|---|---|
| Ingress, load balancer, reverse proxy | None | There is no routed path to terminate or forward |
| Firewall rules | None defined by the repository | The loopback bind makes host firewall configuration irrelevant on the listening side; off-host packets are refused before any application code runs |
| Egress and egress filtering | None needed | Zero outbound connections were observed for the process's lifetime |
| DNS | Not used | No hostname is resolved by the application |
| TLS | Not used | Plain HTTP/1.1 on loopback; no certificate, key or terminator exists |
| Network segmentation or private link | Not applicable | A single loopback interface on a single host |

The practical reading for an operator is that the service cannot be exposed by accident and cannot be reached remotely by design. Any external access — a proxy, a port forward, a bind-address change — is a deliberate architectural change rather than a configuration toggle, which is where the responsibility for hardening, audit logging and transport encryption in [8.2.1](#821-target-environment-assessment) would begin.

| Figure | Diagram type | What it establishes | Owning sub-section |
|---|---|---|---|
| Figure 8-1 | Infrastructure architecture flowchart | One host, one process, one loopback socket; six absent infrastructure components | [8.10.1](#8101-infrastructure-architecture) |
| Figure 8-2 | Deployment workflow flowchart | Manual recreate deployment with port-conflict and validation branches | [8.10.2](#8102-deployment-workflow) |
| Figure 8-3 | Environment promotion flowchart | One environment class; replication of a commit is the only promotion path | [8.10.3](#8103-environment-promotion-flow) |
| Figure 8-4 | Network architecture flowchart | Loopback-only listener, no ingress, no egress, no DNS or TLS | [8.10.4](#8104-network-architecture) |


## 8.11 References

- `server.js` — the entire runtime and the source of every infrastructure fact in this section: the core `http` import, the `const` address and port literals that make the listener loopback-only and single-instance, the three-statement handler returning `200` / `text/plain` / 14 bytes, and the listen callback that writes the single readiness line; basis for the absence of any container, orchestration or cloud integration, and for the assertion that no configuration surface exists (lines 1-14, with the bind literals at lines 3-4 and the only write at line 13).
- `package.json` — manifest establishing that zero dependencies are declared, that no `engines` range pins the Node.js runtime, that `main` names an absent `index.js` so the packed artefact is not library-loadable, that the only script is the placeholder `test` that exits `1`, and that the licence is MIT; basis for the build pipeline analysis, the external dependency register and the cost estimate (lines 1-11).
- `package-lock.json` — `lockfileVersion: 3` with a single `""` root entry and no resolved packages, URLs or integrity hashes; establishes that no registry is contacted at build or run time and that no container, agent or SDK could be present (lines 1-13).
- `README.md` — the two-line fixture notice naming the project a backprop integration test target and instructing that the checkout not be touched; bounds every remediation, containerisation and pipeline proposal in this section (lines 1-2).
- Repository root `` — the complete inventory of four tracked files and no sub-folder, which is the primary evidence that no `Dockerfile`, compose file, workflow, IaC template, orchestrator manifest, service unit, `Procfile`, `.env` or `Makefile` exists.
- Git history and every ref — `refs/heads/15_Dec`, `refs/heads/main`, `refs/remotes/origin/15_Dec`, `origin/main`, `origin/23-Oct`, `origin/27-Oct`, `origin/26_nov_2026` and the remote documentation branch; the complete set of filenames ever added is `README.md`, `package.json`, `package-lock.json`, `server.js`, `QA_REPORT.md` and two generated documents under `blitzy/documentation/`, establishing that no infrastructure artefact has ever been tracked and that no release tag exists.
- Runtime and tooling probes executed against this checkout: `node --version` → `v22.23.5`; `npm --version` → `11.21.3`; readiness reached in about 35 ms across three launches; `/proc/<pid>/status` showing `VmRSS` 47.7 MB at idle and 59,048 kB after 1,000 requests, `VmPeak` about 751 MB and 7 threads; 22 open descriptors while listening; CPU accounting of 0 ticks over a 5 s idle sample, 5 ticks for 100 requests and 36 ticks for 1,000 at `CLK_TCK=100`; `curl` to `127.0.0.1:3000` returning `200`, `text/plain`, `Content-Length: 14`, `Connection: keep-alive`, `Keep-Alive: timeout=5`; `curl` to the host's routable address `100.64.48.16:3000` refused with exit `7`; a second instance exiting `1` with `EADDRINUSE`, `errno -98`, `syscall: 'listen'`; zero outbound connections held; and descriptors limited to stdin, stdout, stderr and `/dev/null`.
- Packaging probes: `npm pack --dry-run` producing `hello_world-1.0.0.tgz` of three files (73 B `README.md`, 251 B `package.json`, 342 B `server.js`), package size 553 bytes, unpacked 666 bytes, shasum `151ead41a20e47c281096dfc7588962992c457b3`, integrity `sha512-6GBB8lnr3lhtQ…GPDqI0hTs3HQQ==`; `npm ls --all` returning an empty tree; `npm ci --dry-run` reporting "up to date in 160ms"; `npm start` succeeding through npm's implicit `node server.js` fallback; `node --check server.js` exiting `0`; `git tag` returning no tags; and a bare copy of `server.js` with no `package.json` in a different working directory serving identically. The checkout remained unmodified throughout (`git status` clean).
- Text searches across every tracked file, used to establish absence positively: zero matches for `process.env`, `process.argv`, `fs.`, `dns.`, `fetch`, `axios` and `dotenv`; the only references to anything outside the process are `require('http')`, `server.listen(…)` and `console.log(…)` at [server.js:1], [server.js:12] and [server.js:13].
- Cross-referenced specification sections: §1.2 (four-file system description and the fixed-port limitation), §2.4.2 (instrumented baseline of 15,875 requests/s at 50 concurrent connections and 0.063 ms mean latency), §3.6.3 and §3.6.6 (containerization and CI absence, and the reference default stack recorded as unimplemented), §5.4.1 and §5.4.5 (observability absence and no performance objective), §6.5.1, §6.5.3, §6.5.4.1, §6.5.4.2 and §6.5.6.4 (monitoring applicability, emitted signals, the health-probe behaviour, memory baselines and the threshold matrix), and §7.1 (the precedent for recording a non-applicability determination).
- [web] Amazon Lightsail pricing and price feed (`aws.amazon.com/lightsail/pricing`, `aws.amazon.com/lightsail/faq`) — confirmed the smallest Linux bundle at $3.50/month IPv6-only and $5.00/month with a public IPv4 address.
- [web] Amazon EC2 on-demand price feed for US East (N. Virginia), Linux — confirmed `t4g.nano` at $0.0042/hour (~$3.07/month) and `t3.nano` at $0.0052/hour (~$3.80/month).
- [web] Google Cloud free-tier documentation and Compute Engine `e2-micro` rate listings for `us-central1` — confirmed $0.008376/hour (~$6.11/month) and one free `e2-micro` per month in `us-central1`, `us-east1` and `us-west1`.
- [web] Microsoft Azure Retail Prices API for `Standard_B1s` in East US — confirmed the Linux pay-as-you-go rate of $0.0104/hour (~$7.59/month).
- [web] Hetzner Cloud price adjustment of 15 June 2026 and deprecated-plans documentation — confirmed `CX23` at €6.53/month gross (€5.49 net) with IPv4 adding €0.50/month, and that `CX22` is no longer orderable.
- [web] Amazon EBS, Google Cloud disk and Azure managed-disk pricing pages plus the Azure Retail Prices API — confirmed block-storage rates of $0.08 per GB-month for EBS `gp3`, $0.04 for Google standard persistent disk, and $0.30 per 4 GiB for Azure Standard SSD `E1`.
- [web] GitHub Actions billing and runner-pricing documentation — confirmed free minutes on public repositories, dollar-based private allowances ($12 Free, $18 Pro and Team, $300 Enterprise Cloud, roughly 2,000 / 3,000 / 50,000 Linux 2-core minutes), $0.006 per additional Linux 2-core minute and $0.25 per GB-month for artefact storage. All prices were retrieved on 2026-12-15 and are presented as illustrative, because the repository selects no provider.


# 9. Appendices

## 9.1 Supplementary Technical Reference

This appendix holds the technical detail established during the analysis that no earlier section needed in full: exact artefact sizes and integrity values, the verbatim runtime source with a line-level role map, the manifest and lockfile key-by-key register, the captured wire framing, the identifier series used across the whole document, the register of declared-versus-actual discrepancies, and the commands that reproduce each fact. Nothing here is new behaviour. Every item restates a repository fact in a form a reviewer can check mechanically.

### 9.1.1 Artefact Register and Integrity Values

The checkout holds four files, no sub-directory, and 913 bytes of tracked content in total. The values below were produced from the working tree at commit `5313c12`.

| Path | Bytes | Lines | Role |
|---|---|---|---|
| `server.js` | 342 | 14 | The entire runtime: module load, two constants, server creation, bind, readiness line |
| `package.json` | 251 | 11 | npm manifest: identity fields and one placeholder `test` script |
| `package-lock.json` | 247 | 13 | Lockfile, `lockfileVersion: 3`, no package entry |
| `README.md` | 73 | 2 | Fixture notice: heading plus one sentence |
| **Total** | **913** | **40** | 40 inserted lines is also the size of the only commit |

`package.json` is the one file whose line count depends on how it is measured: its final byte is `}` with no trailing newline, so `git show --stat` reports 11 lines while `wc -l` reports 10 newline characters. Both readings describe the same 251 bytes.

```text
01d06517896c3daac71340634381b86bb51840352dcf63b3dcd3a49780567b43  README.md
799709b94f9f9bacef7aef7ec364e1a82a9cd1becdcbfdfffe4dd6856b7875f0  package.json
46f7913cb1848efd80561b7957eb6dcb9a182c190a31d3c81108fb2ca1454612  package-lock.json
332fc2d04eb5b8f3cb230855457af80d0dfc246f958d6e49615610d656acc2e0  server.js
```

Because there is no build step, no artefact repository and no packaging configuration, these four hashes are the complete identity of the deployable system: any change to behaviour requires a change to at least one of them [server.js:1-14], [package.json:1-11], [package-lock.json:1-13], [README.md:1-2].

### 9.1.2 Version-Control and Distribution Register

| Item | Value | Note |
|---|---|---|
| HEAD commit | `5313c12379866c8512c34d6f996526e29e3538d8` | Abbreviated `5313c12` throughout this document |
| Commit subject, author, date | `Add files via upload`, `Sandeep01Kumar`, `2026-08-03 12:51:02 +0530` | Sole commit in history; 4 files, 40 insertions |
| Tags | None | No release identity exists beyond the commit SHA |
| Local branches | `15_Dec` (checked out), `main` | No branch carries a differing tree |
| Remote-tracking refs | `origin/main`, `origin/15_Dec`, `origin/23-Oct`, `origin/27-Oct`, `origin/26_nov_2026`, plus one task-scoped branch | No ref holds a container, pipeline, IaC or configuration file |
| Origin URL | `https://github.com/Sandeep01Kumar/3-August.git` | Third project name in the tree besides the manifest and README names |
| Tracked paths | `README.md`, `package.json`, `package-lock.json`, `server.js` | `git ls-tree -r --name-only HEAD` |
| Directories | None beyond `.git` | A filesystem walk confirms a flat root |

Three distribution routes exist and none is automated. The first is a `git` checkout at commit `5313c12`. The second is a bare copy of `server.js`, which runs from any directory with no `package.json` present. The third would be the `npm pack` tarball — three files, 553 bytes packed and 666 bytes unpacked, with `package-lock.json` excluded by npm's defaults — if a registry existed to carry it. Release management, rollback targets and promotion between environments have no artefact to act on: the history contains one application commit, so there is no earlier version to roll back to until the source changes (§8.6.2).

### 9.1.3 Complete Source Listing and Line-Level Role Map

The file below is the whole of the application logic, reproduced verbatim.

```js
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello, World!\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

| Line | Element | Runtime effect |
|---|---|---|
| 1 | `const http = require('http')` | Loads the core module; the only `require` call in the repository |
| 3 | `const hostname = '127.0.0.1'` | Fixes the bind address; the sole access-control decision |
| 4 | `const port = 3000` | Fixes the port; one instance per host follows from this literal |
| 6 | `http.createServer((req, res) => {` | Creates the single server and its inline handler; `req` is declared and never read |
| 7 | `res.statusCode = 200` | Every response carries status `200`; no other code is assignable |
| 8 | `res.setHeader('Content-Type', 'text/plain')` | The only application-set header |
| 9 | `res.end('Hello, World!\n')` | The 14-byte body, written in one non-chunked write |
| 10, 14 | `});` | Close the handler arrow function and both call expressions |
| 12 | `server.listen(port, hostname, () => {` | Binds the loopback socket; an unhandled `error` event exits the process on failure |
| 13 | `console.log(...)` | The only output statement in the repository; interpolates the same two constants passed to `listen` |
| 2, 11 | Blank lines | No effect |

Two absences are worth restating at line level because a reader of the listing will look for them: there is no conditional of any kind (no `if`, `else`, `switch`, ternary, `&&` or `||`), and there is no `server.on('error')` or process-signal handler, which is why a bind collision exits with code `1` and termination prints nothing.

### 9.1.4 Manifest and Lockfile Key Register

| File | Key | Recorded value | Effect |
|---|---|---|---|
| `package.json` | `name` | `hello_world` | Canonical package identity; differs from the README heading and the remote name |
| `package.json` | `version` | `1.0.0` | Restated in the lockfile root record |
| `package.json` | `description` | `Hello world in Node.js` | Metadata only; not read at runtime |
| `package.json` | `main` | `index.js` | Names a file that does not exist, so the package is not loadable as a library |
| `package.json` | `scripts.test` | `echo "Error: no test specified" && exit 1` | The unmodified npm-init placeholder; `npm test` always fails |
| `package.json` | `author`, `license` | `hxu`, `MIT` | The only licence statement in the tree |
| `package-lock.json` | `lockfileVersion`, `requires` | `3`, `true` | Current npm lockfile format; no `dependencies` block is present |
| `package-lock.json` | `packages` | One key, `""` | The root record restates `name`, `version` and `license`; no `node_modules` key, `resolved` URL or `integrity` hash |

The manifest holds exactly seven keys. There is no `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies`, `engines`, `type`, `bin`, `files`, `private`, `repository`, `homepage`, `keywords` or `publishConfig` field, and the repository contains no `.npmrc`, `.nvmrc`, `.env`, `.editorconfig`, ESLint, Prettier or TypeScript configuration file. Those absences are what make the dependency graph empty, the runtime version unpinned and the address non-configurable.

### 9.1.5 Wire-Level Response Register

The three captures below were taken from a live process started with `node server.js` on the host's Node.js `v22.23.5` runtime. Header order is as emitted; the `Date` value is generated by the runtime at response time.

```text
GET / HTTP/1.1
HTTP/1.1 200 OK
Content-Type: text/plain
Date: <runtime-generated>
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14
```

```text
HEAD /
HTTP/1.1 200 OK
Content-Type: text/plain
Date: <runtime-generated>
Connection: keep-alive
Keep-Alive: timeout=5
```

```text
GET /anything HTTP/1.0
HTTP/1.1 200 OK
Content-Type: text/plain
Date: <runtime-generated>
Connection: close
```

| Request form | Framing chosen | Body bytes | Assertion consequence |
|---|---|---|---|
| `GET`, any path, HTTP/1.1 | Keep-alive, connection reusable 5 s, `Content-Length: 14` | 14 (`Hello, World!` + `\n`) | Can assert status, content type, length and body together |
| `HEAD`, any path | Keep-alive, `Content-Length` omitted | 0 | Returns `200` with no body and no length, so a `HEAD` probe silently skips the payload assertion |
| Any method, HTTP/1.0 | Close-delimited: `Connection: close`, no `Content-Length`, no `Keep-Alive` | 14 | The status line still reads `HTTP/1.1 200 OK` even though the request was HTTP/1.0 |

The body byte sequence, confirmed with `od -c`, is `H e l l o , _ W o r l d ! \n` — fourteen bytes, one of them a space inside the greeting and one the terminating newline. Because the handler sets only `Content-Type`, the `Date`, `Connection`, `Keep-Alive` and `Content-Length` headers are supplied by the runtime and vary with the request's HTTP version and method; a harness must therefore assert the status, content type and body rather than an exact header set (assumption A-04, §2.4.6).

### 9.1.6 Identifier Index for the Whole Specification

Every identifier family this document uses, gathered in one place so a reader can resolve a reference without searching.

| Series | Meaning | Values used | Defined in |
|---|---|---|---|
| `F-00n` | Feature identifier | `F-001` Fixed-Response HTTP Endpoint, `F-002` Loopback-Only Listener on a Fixed Port, `F-003` Process Launch and Readiness Signal, `F-004` Dependency-Free Package Manifest and Lockfile, `F-005` Fixture Identification Notice | §2.1 |
| `F-XXX-RQ-YYY` | Requirement, feature-scoped | Seventeen identifiers, `F-001-RQ-001` through `F-005-RQ-002`, all `Low` complexity | §2.2 |
| `I-n` | System boundary interface | `I-1` loopback listener, `I-2` HTTP request/response, `I-3` readiness line, `I-4` termination status, `I-5` packaging metadata | §5.1.1 |
| `F1`–`F4` | Data flow | Request ingress, response egress, readiness signal, tooling metadata | §5.1.3 |
| `T1`–`T4` | Data transformation | Parser framing, request disposal, response construction, readiness interpolation | §5.1.3 |
| `D1`–`D4` | Workflow decision point | Bind success, parser acceptance, keep-alive choice, signal arrival | §4.1.1 |
| `P-1`–`P-7` | Monitoring practice followed in place of a monitoring architecture | Readiness line, contract probe, process residence, exit status, log silence, host metrics, caller assertion | §6.5.2 |
| `R-1`–`R-4` | Operator runbook | Port held, no readiness line, output inconsistent with source, off-host refusal | §6.5.5.3 |
| `A-0n` | Assumption register, with two cited repeatedly | `A-04` runtime-generated headers must not be asserted exactly; `A-06` every legitimate caller is on the same host | §2.4.6 |
| Figure ids | Diagram catalogue | `Figure 6.4-1` to `6.4-3`, `Figure 6.5-1` to `6.5-3` | §6.4.5–§6.4.7, §6.5.6 |

```mermaid
flowchart LR
    subgraph Evidence["Repository evidence — four tracked artefacts"]
        SrcNode["server.js"]
        ManNode["package.json"]
        LockNode["package-lock.json"]
        ReadNode["README.md"]
    end
    subgraph Families["Identifier families used in this document"]
        FeatIds["F-001 to F-005 features"]
        ReqIds["F-XXX-RQ-YYY requirements"]
        IfaceIds["I-1 to I-5 interfaces"]
        FlowIds["F1 to F4 flows and T1 to T4 transformations"]
        DecIds["D1 to D4 decision points"]
        OpsIds["P-1 to P-7 practices and R-1 to R-4 runbooks"]
        AssumeIds["A-04 and A-06 assumptions"]
    end
    SrcNode --> FeatIds
    SrcNode --> IfaceIds
    SrcNode --> FlowIds
    SrcNode --> DecIds
    SrcNode --> OpsIds
    ManNode --> ReqIds
    LockNode --> ReqIds
    ReadNode --> AssumeIds
    FeatIds --> ReqIds
```

The dependency the diagram makes explicit is the one a reader needs when tracing a claim back: features derive from `server.js`, requirements derive from features plus the two packaging files, and every assumption in the document is grounded in the two lines of `README.md` that define the project's role and its no-modification constraint [README.md:1-2].

### 9.1.7 Declared-versus-Actual Discrepancy Register

| Item | Declared | Actual | Consequence |
|---|---|---|---|
| Project name | `hello_world` (manifest) | `hao-backprop-test` (README heading), `3-August` (origin URL) | The manifest name is canonical; the others are fixture and container labels |
| Entry point | `main: "index.js"` | No `index.js`; `server.js` exports nothing | The package cannot be consumed as a library; `server.js` runs only for its listening side effect |
| Start script | No `start` script declared | `npm start` works via npm's fallback to `node server.js` | Launch succeeds for a reason the manifest does not state |
| Test script | `test` key exists | Placeholder that prints `Error: no test specified` and exits `1` | No automated gate protects any requirement; wiring it into a pipeline would fail every run |
| Runtime version | No `engines` field | Observed on Node.js `v22.23.5` with npm `11.21.3` | Nothing pins the runtime; a consumer must record the version it used |
| Configuration | None declared | Address and port are source literals | A different port or address is a source edit, which `README.md` prohibits |
| Lockfile root record | Duplicates `name`, `version`, `license` | Agrees with the manifest exactly | No drift between the two files today; the duplication is a maintenance point if the version changes |
| Change constraint | `README.md` states "Do not touch!" | Later sections describe gaps whose remedies are source changes | Every remediation in this specification is proposed, not authorised [README.md:2] |

### 9.1.8 Command Reference for Re-Verification

Each row re-establishes one fact stated in this document from the checkout itself, with no dependency on the analysis that produced it.

| Fact to re-establish | Command | Expected result |
|---|---|---|
| Inventory and integrity | `git ls-tree -r --name-only HEAD` then `sha256sum` on each path | Four paths; hashes as in §9.1.1 |
| Syntax validity | `node --check server.js` | Exit `0`, no output |
| Launch and readiness | `node server.js` with stdout captured | Exactly `Server running at http://127.0.0.1:3000/`, empty stderr |
| Response contract | `curl -D - http://127.0.0.1:3000/` | `200`, `Content-Type: text/plain`, `Content-Length: 14`, body `Hello, World!` |
| Empty dependency graph | `npm ls --all`; `npm install --dry-run` | `hello_world@1.0.0` with an empty tree; `up to date`, no network fetch |
| Loopback containment | Connect to the host's non-loopback address on port `3000` | Connection refused, `curl` exit `7` |
| Single instance per host | Start a second `node server.js` with the first running | `EADDRINUSE` for `127.0.0.1:3000`, exit code `1` |
| No credential surface | Search the tree for `process.env`, `process.argv`, `fs.`, `fetch`, `https`, `tls`, `crypto` | No match in any tracked file |
| Only acronym in the source | `grep -ohE '\b[A-Z]{2,}\b' README.md package.json package-lock.json server.js` | `MIT`, twice: the manifest licence and the lockfile root record |
| Port released on termination | Send `SIGTERM`, then probe the port | Process gone, connection refused, stdout unchanged |


## 9.2 Glossary

Terms are defined as this document uses them, and each definition is anchored to the code or file that gives it meaning here. Where a term has a broader industry meaning, the definition states the narrower sense in force for this repository.

### 9.2.1 Runtime and Protocol Terms

| Term | Meaning in this document | Anchor |
|---|---|---|
| **Bind** | The act by which the process asks the operating system to attach a socket to a fixed address and port. Here it is one call, `server.listen(port, hostname, ...)`, and it either succeeds or raises an unhandled error | [server.js:12] |
| **Loopback interface** | The virtual network interface through which a host reaches itself. Binding `127.0.0.1` restricts the listener to that interface, so connections from any other machine are refused by the kernel | [server.js:3] |
| **Listener** | The bound socket plus the callback that accepts connections on it. The system has exactly one listener for its whole lifetime | [server.js:12] |
| **Inline request handler** | The anonymous `(req, res) => {…}` function passed directly to `http.createServer`. It is not a named module, cannot be imported, and runs once per accepted request | [server.js:6-10] |
| **Request object (`req`)** | The runtime's representation of the incoming request: method, URL, headers, body. Declared in the handler signature and never dereferenced, which is the structural reason the response cannot vary | [server.js:6-10] |
| **Response object (`res`)** | The runtime's handle for producing the reply. Exactly three members are used: `statusCode`, `setHeader` and `end` | [server.js:7-9] |
| **Response contract** | The complete, externally observable promise of the service: status `200`, header `Content-Type: text/plain`, body `Hello, World!` plus a newline, 14 bytes, in one non-chunked write. Nothing else is promised — no latency, uptime or recovery commitment | [server.js:7-9] |
| **Byte-identical** | Producing the same response bytes for every request, whatever the method, path, query string, headers, body or concurrency. Guaranteed here because the handler reads no request value and allocates no per-request state | [server.js:6-10] |
| **Readiness line** | The single line of standard output written from the listen callback: `Server running at http://127.0.0.1:3000/`. Because the callback fires only after a successful bind, the line is evidence that the socket is listening | [server.js:12-13] |
| **Keep-alive** | Reuse of one TCP connection for several HTTP/1.1 requests, chosen by the runtime rather than the application. Observed as `Connection: keep-alive` with `Keep-Alive: timeout=5`, and it carries no identity, so it is transport reuse and not a session | §4.1.2 |
| **Application-set header** | A header the handler sets explicitly. There is exactly one, `Content-Type`; every other header on the wire is generated by the runtime | [server.js:8] |
| **Runtime-supplied header** | A header the Node.js HTTP implementation adds: `Date`, `Connection`, `Keep-Alive`, `Content-Length`. Their presence and exact form depend on the runtime version and the request's HTTP version | §3.2.3 |
| **Close-delimited framing** | A response whose end is signalled by closing the connection instead of by `Content-Length`. Observed for HTTP/1.0 requests and for `HEAD`, neither of which carries `Content-Length` | §9.1.5 |
| **Single write** | Completing the response with one `res.end` call rather than a stream of `res.write` calls, so no `Transfer-Encoding: chunked` framing appears | [server.js:9] |
| **Status code 200** | The only status the application ever assigns. Every verb, path and query string receives it, including requests for paths such as `/healthz` that a larger system would answer differently | [server.js:7] |
| **Template literal** | The backtick string in the listen callback that interpolates the two address constants, so the announced address cannot disagree with the bound one | [server.js:13] |
| **CommonJS** | The module system in use: `require('http')` at line 1 and no `import`, no `export` and no `"type": "module"` in the manifest | [server.js:1], [package.json:1-11] |
| **Side effect, executed for** | The module is run for what it does to the outside world — opening a socket — rather than for a value it returns. `server.js` exports nothing, so `require('./server')` would start a server and yield an empty object | [server.js:14] |
| **Unhandled `error` event** | What a bind failure becomes in this code: no `server.on('error')` listener exists, so the runtime raises the error as an uncaught exception and the process exits with code `1` | [server.js:12] |
| **`EADDRINUSE`** | The socket error raised when the address and port are already bound, observed with `errno: -98` and `syscall: 'listen'`. It is the concrete meaning of "one instance per host" for this system | §2.1.3 |
| **Signal** | An operating-system termination request such as `SIGTERM` or `SIGINT`. No handler is registered, so the process ends immediately with default disposition and prints no shutdown message | [server.js:1-14] |

### 9.2.2 Packaging and Supply-Chain Terms

| Term | Meaning in this document | Anchor |
|---|---|---|
| **Manifest** | `package.json`: the seven-key file that declares project identity and the single `test` script, and is read by the npm CLI rather than by the process | [package.json:1-11] |
| **Lockfile** | `package-lock.json`: the file that records the resolved dependency tree and its integrity hashes. Here it records no package, only the root record, so nothing is pinned because nothing is installed | [package-lock.json:1-13] |
| **`lockfileVersion` 3** | The npm lockfile format written by npm 9 and later. It is the format in which a future dependency would be recorded with a `resolved` URL and an `integrity` hash rather than trusted loosely | [package-lock.json:4] |
| **Root package record** | The `""` key inside the lockfile's `packages` map. It restates the project's own name, version and licence and is the only entry the file contains | [package-lock.json:7-11] |
| **Dependency graph / transitive dependency** | The set of packages installed for a project, including those pulled in by other packages. This project's graph is empty by construction, which is why no advisory, install script or version drift can reach it | §3.3.1 |
| **Zero-dependency** | Declaring, locking, installing and importing no third-party package. The single import is the core `http` module, which ships with the runtime and is not a dependency of the project | [server.js:1] |
| **Placeholder script** | The unmodified npm-init `test` script that prints `Error: no test specified` and exits `1`. It is present as a key, absent as a quality gate, and must not be wired into a pipeline | [package.json:7] |
| **Entry point (`main`)** | The module path a consumer would load with `require('hello_world')`. It names `index.js`, which does not exist, so the declared entry point is stale and the package is executable only | [package.json:5] |
| **`npm start` fallback** | npm's behaviour of running `node server.js` when no `start` script is declared and `server.js` exists at the package root. It is why the project launches through npm despite declaring no start script | [package.json:6-8] |
| **MIT License** | The permissive licence declared in the manifest and restated in the lockfile root record. It is the only acronym-length capitalised token in the whole tree | [package.json:10] |
| **Dry run** | An npm invocation that reports what would happen without changing the tree, used here to show that installation resolves nothing and contacts no registry | §3.3.2 |

### 9.2.3 Verification and Operations Terms

| Term | Meaning in this document | Anchor |
|---|---|---|
| **Test fixture** | A target whose behaviour is fixed and whose setup is trivial, used so that a pass or failure in an automated pipeline can be attributed to the pipeline rather than to the target. This repository's stated role | [README.md:2] |
| **Oracle** | The known-correct answer a test compares against. Here it is one constant: `200`, `text/plain`, 14 bytes, for any request | [server.js:7-9] |
| **Integration harness** | The caller that exercises the fixture: any local HTTP client, script or pipeline stage that dials `127.0.0.1:3000` and asserts the contract. It holds the only record of what was sent and received | §5.1.4 |
| **Backprop integration** | The pipeline named in the README as the fixture's consumer. The repository names it and defines nothing further — no description, component or protocol for it appears in the tree | [README.md:2] |
| **Probe** | A single request issued to establish a property of the running process: liveness, contract conformance or latency. Any path works, and a `GET` is required when the body is asserted | §6.5.4.1 |
| **Liveness** | Whether the process is resident and answering. Here a successful `200` proves both, because there is no internal state in which the process answers while unhealthy | §6.5.4.1 |
| **Readiness** | Whether the service should receive traffic. Indistinguishable from liveness here: the bind precedes the log line and the handler needs no warm-up, dependency or state | §6.5.4.1 |
| **Operator** | The person who starts the process, reads its one output line and, on failure, frees the port and relaunches. The de facto owner of every incident response path | §6.5.5.2 |
| **Host** | The single machine the process runs on and the real trust boundary of the system: anything able to originate loopback traffic is inside the trust model by definition | §6.4.7 |
| **Baseline** | A measured reference value, not a target. The performance baseline is 15,875 requests/s at 50 concurrent connections with 0.063 ms mean latency; the requirement baseline is version 1.0 at commit `5313c12` | §2.4.2, §2.2.1 |
| **Assumption** | A stated premise a claim depends on, registered in §2.4.6. Two are cited repeatedly: A-04, that runtime-generated headers must not be asserted exactly, and A-06, that every legitimate caller is on the same host | §2.4.6 |
| **Determination** | The verdict a specification chapter records when a standard area does not apply to the system, together with the evidence of absence that settles it. Chapters 7 and 8 and sections 6.4 and 6.5 each open with one | §7.1, §8.1, §6.4.1, §6.5.1 |

### 9.2.4 Terms the Repository Names but Does Not Define

| Term | What the repository says | What this document therefore cannot state |
|---|---|---|
| Backprop integration | Named once, as the fixture's consumer [README.md:2] | Its protocol, its assertions and its failure semantics; all are outside the tree |
| `hao-backprop-test` | The README heading, used as the project's fixture label [README.md:1] | Whether it is a repository name, a container name or a pipeline stage name |
| `hello_world` | The manifest name and description reference [package.json:2-4] | Any behaviour beyond `Hello, World!`; the name describes the greeting, not a domain |
| `3-August` | The origin remote's repository name, §9.1.2 | Its relationship to the other two names; the manifest name remains canonical |
| "Do not touch!" | The README's instruction to leave the checkout unmodified [README.md:2] | Whether any change is authorised; every remediation proposed in this specification is therefore conditional |


## 9.3 Acronyms

The repository itself contains exactly one acronym-scale capitalised token: `MIT`, occurring twice — the manifest's `license` field and the lockfile's root record [package.json:10], [package-lock.json:10]. Every acronym below therefore comes from the specification prose that describes the system, and each row cites the section where it is used so a reader can resolve it in context.

### 9.3.1 Networking and Protocols

| Acronym | Expansion | Where used |
|---|---|---|
| **TCP** | Transmission Control Protocol | The transport under the listener; §1.3.1, §5.1.2 |
| **IP** | Internet Protocol | Transport family underlying the bind; §3.2.3 |
| **IPv4** | Internet Protocol version 4 | The address family of `127.0.0.1`, the only family the listener serves; §3.2.3, §6.4.7 |
| **IPv6** | Internet Protocol version 6 | Absent: a connection to `[::1]` was refused; §6.4.1 |
| **HTTP** | Hypertext Transfer Protocol | The only protocol the process speaks; §1.2.2, §3.2.1 |
| **HTTP/1.0** | HTTP version 1.0 | Accepted and answered close-delimited; §4.1.2, §9.1.5 |
| **HTTP/1.1** | HTTP version 1.1 | Default framing with keep-alive; §1.2.2, §9.1.5 |
| **HTTP/2** | HTTP version 2 | Absent: it lives in the separate `node:http2` module, which is not imported; §3.2.3 |
| **HTTPS** | HTTP over TLS | Absent: an HTTPS request to the listener produced no response; §3.2.3 |
| **TLS** | Transport Layer Security | Absent: plaintext only, handshake fails on the port; §6.4.4.4 |
| **mTLS** | Mutual TLS (client-certificate authentication) | Absent; §6.4.2.2 |
| **DNS** | Domain Name System | Absent: no resolver is used, `dns.` appears in no file; §3.4.1 |
| **URL** | Uniform Resource Locator | Registry and origin URLs; §3.3.2, §9.1.2 |

### 9.3.2 Application, Data and Interface

| Acronym | Expansion | Where used |
|---|---|---|
| **API** | Application Programming Interface | The implicit single-operation API; §4.1.2 |
| **REST** | Representational State Transfer | Absent as a service style; listed among absent integrations; §3.4.1 |
| **GraphQL** | Graph Query Language | Absent; §3.4.1, §5.1.3 |
| **gRPC** | gRPC Remote Procedure Calls | Absent; §5.1.3 |
| **RPC** | Remote Procedure Call | Absent; §3.4.1 |
| **JSON** | JavaScript Object Notation | Manifest and lockfile format, and any structured log format the system does *not* emit; §3.3.2, §6.5.3.2 |
| **YAML** | YAML Ain't Markup Language | Absent as a policy or configuration format; §6.4.3.2 |
| **SDK** | Software Development Kit | Any vendor client library, of which none exists; §3.4.2, §6.5.3.3 |
| **CLI** | Command-Line Interface | The npm CLI; §1.3.1, §5.1.2 |
| **UI** | User Interface | Not implemented; §7.1 |
| **HTML** | Hypertext Markup Language | Absent; §6.5.3.5, §7.1 |
| **CSS** | Cascading Style Sheets | Absent; §7.1 |
| **ARIA** | Accessible Rich Internet Applications | Absent; §7.1 |
| **JSX** | JavaScript XML | Absent; §7.1 |
| **TSX** | TypeScript JSX | Absent; §7.1 |
| **CDN** | Content Delivery Network | Absent, and impossible for a loopback listener; §3.5.3 |
| **ORM** | Object-Relational Mapper | Absent; §3.2.2 |
| **SQL** | Structured Query Language | Absent: no query is constructed from input; §6.4.8.2 |
| **DDL** | Data Definition Language | Absent: no schema or migration exists; §3.5.1 |

### 9.3.3 Security, Identity and Compliance

| Acronym | Expansion | Where used |
|---|---|---|
| **CORS** | Cross-Origin Resource Sharing | Absent: no browser-facing role, so no such header is emitted; §1.3.2 |
| **CSP** | Content Security Policy | Absent; §6.4.4.4 |
| **HSTS** | HTTP Strict Transport Security | Absent; §6.4.4.4 |
| **CSRF** | Cross-Site Request Forgery | No token exists, and no session or cookie is issued, so the attack class has no surface; §6.4.2.4 |
| **JWT** | JSON Web Token | Absent: no token is issued, parsed or validated; §6.4.2.4 |
| **HMAC** | Hash-based Message Authentication Code | Absent: no signing key or crypto call; §6.4.2.4 |
| **KDF** | Key Derivation Function | Absent: no credential store, so no derivation parameters; §6.4.2.5 |
| **MD5** | Message Digest algorithm 5 | Used only as a test-side body checksum in acceptance verification; §2.2.2 |
| **SHA** | Secure Hash Algorithm | Commit and tarball identity; §8.6.1, §9.1.1 |
| **ACL** | Access Control List | Absent: no permission catalogue exists; §6.4.3.2 |
| **RBAC** | Role-Based Access Control | Absent: no role, group or scope; §6.4.3.1 |
| **MFA** | Multi-Factor Authentication | Absent: no factor of any kind; §6.4.2.2 |
| **LDAP** | Lightweight Directory Access Protocol | Absent: no directory integration; §3.4.1 |
| **OAuth** | Open Authorization | Absent: no client registration, flow or token; §3.4.2 |
| **IdP** | Identity Provider | Absent from the architecture; §6.4.7 |
| **IAM** | Identity and Access Management | Absent: no cloud account, role or policy exists; §3.4.2 |
| **KMS** | Key Management Service | Absent: no key material to manage; §6.4.4.2 |
| **DSN** | Data Source Name | Absent: no error-tracking or datastore endpoint is configured; §3.4.1 |
| **WAF** | Web Application Firewall | Absent: nothing fronts the loopback socket; §6.4.7 |
| **DMZ** | Demilitarised Zone | Absent: no network segment exists to place the process in; §6.4.7 |
| **APM** | Application Performance Monitoring | Absent: no agent, SDK or exporter; §6.5.2 |
| **GDPR** | General Data Protection Regulation | Not triggered: no personal data is collected, stored or transferred; §6.4.4.5 |
| **PCI DSS** | Payment Card Industry Data Security Standard | Not triggered: no cardholder data exists in the system; §6.4.4.5 |
| **HIPAA** | Health Insurance Portability and Accountability Act | Not triggered: no health data exists in the system; §6.4.4.5 |
| **SOC 2** | System and Organisation Controls 2 | Not applicable: no control environment or audit trail to attest; §6.4.4.5 |
| **ISO 27001** | International Organization for Standardization standard 27001 | Not applicable, for the same reason; §6.4.4.5 |

### 9.3.4 Packaging, Delivery and Operations

| Acronym | Expansion | Where used |
|---|---|---|
| **npm** | The Node.js package manager. Officially *not* an acronym; the CLI's name is written in lower case by convention | Manifest, lockfile and launch paths throughout; §1.2.2, §5.1.2 |
| **MIT** | MIT License, from the Massachusetts Institute of Technology | The only acronym in the repository's own files; §3.3.3, §9.1.4 |
| **CI/CD** | Continuous Integration / Continuous Delivery | Absent: no pipeline file exists on any ref; §8.6 |
| **IaC** | Infrastructure as Code | Absent: no Terraform, CloudFormation, Pulumi, Ansible, Chef or Puppet file; §8.1.1 |
| **ADR** | Architecture Decision Record | Absent: decisions are recorded only in the code; §6.5.5.5 |
| **KPI** | Key Performance Indicator | None defined: no metric, target or threshold appears in the tree; §1.2.3 |
| **SLA** | Service Level Agreement | None defined; §6.5.4.4 |
| **SLO** | Service Level Objective | None defined; §6.5.4.4 |
| **OS** | Operating System | Provides the TCP stack, loopback interface and process supervision; §3.5.2, §5.1.4 |
| **PID** | Process Identifier | Used to inspect the listening process and its resources; §6.5.3.1 |
| **RSS** | Resident Set Size | The host-reported memory measure: 47,752 KB idle, 57,868 KB after 200 requests; §6.5.4.2 |
| **fd** | File descriptor | The destination of the readiness line, fd 1 of the process; §6.5.3.2 |

### 9.3.5 Unit and Token Conventions

| Token | Meaning | Where used |
|---|---|---|
| **B, KB, MB** | Byte; 1,024 bytes; 1,048,576 bytes | Artefact sizes in bytes (§9.1.1); resident memory in KB (§6.5.4.2) |
| **ms, s** | Millisecond; second | 0.063 ms mean latency; `Keep-Alive: timeout=5` seconds; §2.4.2, §9.1.5 |
| **`req` / `res`** | The request and response objects passed to the handler | Declared, and only `res` is used; [server.js:6-10] |
| **`EADDRINUSE`** | Socket error constant meaning the address is already in use — a literal token, not an acronym, observed with `errno: -98` | §2.1.3, §9.1.7 |
| **`GET`, `HEAD`, `POST`, `PATCH`, `DELETE`, `OPTIONS`, `TRACE`** | HTTP method tokens used in probes; all are answered identically | §2.2.2, §6.4.3.3, §9.1.5 |


## 9.4 References

Every entry below was consulted directly for this appendix. No external web source was used: each statement rests on a repository file, a Git or npm command run against the checkout, or a request made to a live instance started from it.

**Repository files**

- `server.js` — the entire runtime and the source of most appendix content: the single `require('http')` at line 1, the `hostname` and `port` literals at lines 3-4, the inline handler that sets status `200`, `Content-Type: text/plain` and a 14-byte body without reading `req` at lines 6-10, the `listen` call at line 12 and the readiness line at line 13; reproduced verbatim in §9.1.3 with a line-level role map. 14 lines, 342 bytes, SHA-256 `332fc2d0…acc2e0`.
- `package.json` — the seven-key manifest: `name` `hello_world`, `version` `1.0.0`, `description`, `main` naming the absent `index.js`, the placeholder `test` script, `author` `hxu` and `license` `MIT`; basis for §9.1.4 and the discrepancy register in §9.1.7. 11 lines, 251 bytes, final line unterminated, SHA-256 `799709b9…7875f0`.
- `package-lock.json` — `lockfileVersion: 3`, `requires: true`, and a `packages` map whose only key is `""`, the root record restating name, version and licence; establishes the empty dependency graph and the second occurrence of `MIT`. 13 lines, 247 bytes, SHA-256 `46f7913c…454612`.
- `README.md` — the two-line fixture notice (`# hao-backprop-test`, "test project for backprop integration. Do not touch!") that defines the project's role, supplies the glossary's undefined terms in §9.2.4 and bounds every remediation proposed in this document. 2 lines, 73 bytes, SHA-256 `01d06517…67b43`.
- Repository root `` — the complete inventory: four tracked files, no sub-directory, 913 bytes total, no `.npmrc`, `.nvmrc`, `.env`, lint, format, TypeScript, container or pipeline configuration (§9.1.1, §9.1.4).

**Git and tooling evidence**

- `git ls-tree -r --name-only HEAD`, `git show --stat HEAD`, `git log -1`, `git tag`, `git branch -a`, `git remote -v` — commit `5313c12379866c8512c34d6f996526e29e3538d8` ("Add files via upload", `Sandeep01Kumar`, 2026-08-03, 40 insertions across 4 files), zero tags, local branches `15_Dec` and `main`, the six remote-tracking refs, and the origin URL `https://github.com/Sandeep01Kumar/3-August.git` recorded in §9.1.2.
- `sha256sum`, `wc -c`, `wc -l` on all four paths, plus a check that `package.json`'s final byte is `}` — the integrity table in §9.1.1, including the line-count note that reconciles 11 lines against 10 newline characters.
- `node --version` → `v22.23.5`; `npm --version` → `11.21.3` — the runtime and CLI baseline against which the launched process was observed.
- `grep -ohE '\b[A-Z]{2,}\b'` across all four tracked files → `MIT` twice, the basis for the statement in §9.3 that the repository's only acronym is `MIT`; `grep -rn "require("` → one occurrence, `server.js:1`.

**Live process evidence**

- `node server.js` with stdout and stderr captured separately — exactly one line, `Server running at http://127.0.0.1:3000/`, and empty stderr.
- `curl -D - http://127.0.0.1:3000/` — `HTTP/1.1 200 OK`, `Content-Type: text/plain`, `Date`, `Connection: keep-alive`, `Keep-Alive: timeout=5`, `Content-Length: 14`; the header block in §9.1.5.
- `curl -I http://127.0.0.1:3000/` — `200` with `Content-Length` omitted, the `HEAD` row of §9.1.5.
- `curl --http1.0 -D - http://127.0.0.1:3000/anything` — `Connection: close`, no `Keep-Alive` and no `Content-Length`, the close-delimited framing row of §9.1.5.
- `od -c` on the captured body — `H e l l o , _ W o r l d ! \n`, 14 bytes, matching `Content-Length: 14`.
- `SIGTERM` to the launched PID followed by a probe — connection refused (`curl` exit `7`), stdout unchanged, the port released.

**Cross-referenced specification sections**

- §1.1, §1.2 — project identity, the three names, and the artefact-to-role mapping restated in §9.1.1 and §9.1.7.
- §2.1, §2.2 — the feature catalogue `F-001` to `F-005` and the `F-XXX-RQ-YYY` requirement scheme indexed in §9.1.6.
- §3.2, §3.3, §3.4, §3.5 — framework, dependency, third-party-service and storage positions that the manifest and lockfile registers in §9.1.4 summarise.
- §4.1, §5.1 — data flows `F1`–`F4`, transformations `T1`–`T4`, decision points `D1`–`D4` and interfaces `I-1`–`I-5` indexed in §9.1.6.
- §6.4, §6.5 — assumption A-04 on runtime-supplied headers, the `P-1`–`P-7` practices and the `R-1`–`R-4` runbooks, plus the measured 15,875 requests/s and 0.063 ms baseline cited in §9.2.3.
- §7.1, §8.1, §8.6 — the not-applicable determinations for user interface, infrastructure and CI/CD that the glossary's definition of "determination" refers to.


