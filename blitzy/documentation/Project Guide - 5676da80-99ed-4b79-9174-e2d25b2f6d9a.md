# 1. Executive Summary

## 1.1 Project Overview

This project was a read-only quality check of the `hello_world` Node.js fixture, a loopback server that answers every request with a fixed greeting. Its deliverable, `QA_REPORT.md`, is a one-page, three-section report: what the repository offers as a test entry point, whether `GET /` returns the expected status and greeting, and which error paths remain untested. No code, manifest, lockfile or configuration changed; no dependency, framework or CI was added. The reader now holds an evidence-backed statement of the server's contract and of the absent protection around it.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 82% Complete
    "Completed Work (4.5h)" : 4.5
    "Remaining Work (1h)" : 1
```

| Metric | Hours |
|---|---|
| Total Hours | 5.5 |
| Completed Hours (Baseline: Human with agentic-assist) | 4.5 |
| Remaining Hours | 1.0 |

4.5 ÷ 5.5 = 81.8%, reported as **82% complete**. Every hour counted is scoped to the deliverable and to publishing it.

## 1.3 Key Accomplishments

- [x] `QA_REPORT.md` — the only new file: 40 lines, three prescribed sections.
- [x] Contract confirmed live: `200`, `text/plain` with no charset, a 14-byte `Hello, World!` body.
- [x] Branchless behaviour: an unrouted path returns the identical body.
- [x] Coverage position evidenced: the only entry point exits 1; no test asset exists.
- [x] Thirteen `path:line` citations across all four source files.
- [x] Read-only guarantee: four tracked files byte-identical to the base commit.
- [x] Dependency surface untouched: no packages, no `node_modules`, lockfile unchanged.
- [x] Four untested error conditions named rather than probed.

## 1.4 Critical Unresolved Issues

Seven items remain open: five of the thirteen conditions and checks the report accounts for — four error-path conditions and the absent automated assertion — plus two sign-off caveats. The unexercised conditions cannot be closed while the no-edit and no-dependency constraints stand.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| No automated assertion stands behind the served contract, the loopback bind or the readiness line | Any edit to `server.js` changes the documented behaviour silently | Repository owner | Next decision point |
| Port-conflict startup (`EADDRINUSE`) never exercised; the process aborts on an unhandled `'error'` event when port 3000 is held | A second instance dies with a stack trace instead of a clear failure message | Repository owner | Next decision point |
| Signal handling and exit status never exercised | Shutdown semantics are undocumented; in-flight requests may be dropped | Repository owner | Next decision point |
| npm-script failure modes never exercised as error paths | The placeholder's by-design failure is indistinguishable from a real one by exit code alone | Repository owner | Next decision point |
| Rest of the method × path matrix and transport conditions never exercised (non-`GET`, other paths, malformed framing, non-loopback or IPv6) | Client assumptions about non-`GET` or malformed requests are unverified | Repository owner | Next decision point |
| The evidence block is one host's transcript and its capture path is the shell variable `$SCRATCH` | A reader cannot paste the second command verbatim, and the recorded `Date` and runtime digits belong to that host | QA reviewer | Before the report is treated as an artefact of record |
| Section 1 says the search covered "all four tracked paths" while five are tracked, and the page renders at the top of the one-page band | Wording reads as four of five; rendered density leaves no headroom | Documentation owner | Next documentation pass |

## 1.5 Access Issues

No access issues identified. The work needed only the installed Node.js runtime and loopback port `127.0.0.1:3000`; no credential, external service or route was required.

## 1.6 Recommended Next Steps

1. **[High]** Reproduce the recorded evidence in the target environment: bind a capture directory in place of `$SCRATCH`, refresh the `Date` header, the runtime digits and the five-path wording (0.5 h).
2. **[Medium]** Decide whether the served contract should gain automated protection; nothing fails today if it changes.
3. **[Medium]** Decide the port-conflict behaviour: handle the socket `'error'` event, or keep the abort as intended.
4. **[Low]** Read the page as it renders and settle its density (0.5 h).
5. **[Low]** Correct `package.json`'s `main`, which names an absent `index.js`, or keep `node server.js` as the documented start.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Live probe sequence and evidence capture | 1.0 | One run of the agreed sequence: workspace baseline, one `npm test`, one runtime read, captures written outside the checkout, one start behind the readiness line, three HTTP requests, one stop, one post-stop refusal attempt and a closing workspace check. |
| Response-contract and header-attribution evidence | 0.5 | Status line, full header set, byte-exact body with its trailing newline, and the split between the two application-set values and the headers the runtime adds. |
| Coverage position | 0.75 | The placeholder script's message and exit code, plus a zero-match search for every common runner, assertion and coverage token across the four source files. |
| Source citations | 0.75 | 13 `path:line` citations covering all four tracked files, each checked against its source and written to carry the claim it supports. |
| Deliverable authoring | 1.0 | Three sections, twelve one-line bullets, the single command block and the three-row assertion table that ties each asserted value to the line fixing it. |
| Form and constraint conformance pass | 0.25 | Confirmation that none of the ruled-out forms appears and that the element counts and one-page ceiling hold. |
| Tree-integrity proof | 0.25 | Baseline against post-probe workspace comparison, plus the per-file proof that the four tracked files carry their committed bytes. |
| **Total** | **4.5** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Evidence reproduction in the target environment: bound capture directory in place of `$SCRATCH`, refreshed `Date` header and runtime digits, and the five-path wording in section 1 | 0.5 | High |
| Wording and rendered-density sign-off pass over the delivered page | 0.5 | Low |
| **Total** | **1.0** | |

The two rows above are the whole of the remaining effort: 4.5 hours completed plus 1.0 hour remaining gives 5.5 total project hours, and 4.5 ÷ 5.5 = 81.8%, stated throughout as 82%. The four conditions the report leaves untested (port conflict, signals, npm-script failure modes, the rest of the method × path matrix) and the missing automated coverage behind the served contract are not costed here: closing any of them requires the no-edit and no-dependency constraints to be lifted first, so they are stated as decisions rather than as work this project still owes.

# 3. Test Results

The repository declares no test framework and holds no test file, so the numbers below are the checks actually executed against the delivered tree and the running server. They were run on the installed runtime (Node v22.24.0, npm 10.9.9, curl 8.21.0) from the repository root.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Automated test suite | npm (`npm test`) | 0 | 0 | 0 | 0% — no coverage tooling configured anywhere | The repository's only entry point is a placeholder that prints `Error: no test specified` and exits 1, so no automated test exists to pass or fail and nothing guards the application's behaviour. |
| HTTP response contract | `curl.exe` 8.21.0, direct probe | 3 requests | 3 | 0 | n/a | `GET /` answers `200` with `text/plain` (no charset) and the byte-exact 14-byte `Hello, World!` body on every request, with `Content-Length: 14`. |
| Unrouted-path behaviour | `curl.exe` 8.21.0 | 1 request | 1 | 0 | n/a | `GET /does-not-exist` returns the same `200` and a body byte-identical to `/` (equal SHA-256), so the handler is branchless and no 404 path exists. |
| Server lifecycle and teardown | PowerShell process and socket inspection | 4 checks | 4 | 0 | n/a | The process binds `127.0.0.1:3000` only, writes its readiness line after the socket is bound, and leaves no listener behind when stopped. |
| Install, dependency and syntax gate | `npm ci`, `node --check` | 3 commands | 3 | 0 | n/a | Zero packages resolve, no `node_modules` directory is created, the lockfile is untouched and `server.js` parses with no syntax error. |
| Document structure census | PowerShell pattern census over `QA_REPORT.md` | 7 checks | 7 | 0 | n/a | Three prescribed headings in order, twelve one-line bullets in a 3/4/5 split, one command block, a three-row assertion table, and none of the ruled-out forms. |
| Citation resolution | Manual re-read of each citation against its source | 13 citations | 13 | 0 | n/a | Every `path:line` citation lands inside its file and states the fact it is attached to. |
| Test-asset search | `Select-String` token sweep | 21 tokens over 4 files | 21 (0 matches each) | 0 | n/a | No runner, assertion library, coverage tool, fixture, snapshot or CI configuration exists anywhere in the tracked tree. |

**Not Covered**

- **Port-conflict startup (`EADDRINUSE`), signal handling and exit status, npm-script failure modes, and the remaining method × path matrix** (non-`GET` methods, other paths, malformed HTTP framing, non-loopback and IPv6 connections) are named in the report and were exercised by no check. That abstention is the agreed scope, not an omission: the request fixed the probe budget at a couple of requests and asked for the rest to be recorded as untested.
- **`server.js`'s behaviour when the port is already held** has no test and no runtime check of its own. Before relying on a clean failure, start a second instance while port 3000 is occupied and confirm what it prints and what exit code it returns.
- **The served contract, the loopback bind, the readiness line and the report's prose** have no automated assertion behind them and cannot acquire one without a runner the repository does not have. The document's accuracy rests on the citation census and on re-reading each claim against its source, both listed above.
- **No browser or UI surface exists**, so no end-to-end or rendered-interface test applies to this project.

# 4. Runtime Validation & UI Verification

Every flow below was driven against a live `node server.js` process from the repository root, with the readiness line used as the gate before the first request and the process stopped at the end.

- ✅ **`GET /`** — `HTTP/1.1 200 OK`, `Content-Type: text/plain` with no charset parameter, `Content-Length: 14`, body `Hello, World!` terminated by a single LF (hex `48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21 0a`).
- ✅ **Repeat `GET /`** — identical status, content type and byte count; the numeric probe returned `status=200 type=text/plain bytes=14` both times.
- ✅ **`GET /does-not-exist`** — `status=200 type=text/plain bytes=14` with a body byte-identical to `/` (matching SHA-256), confirming there is no 404 branch to reach.
- ✅ **Startup and readiness** — one 41-byte line, `Server running at http://127.0.0.1:3000/`, written from the `listen` callback after the socket was bound; stderr stayed at zero bytes for the process's whole lifetime.
- ✅ **Bind scope** — a single listener on `127.0.0.1:3000` owned by the started process, with no wildcard or IPv6 bind and no other socket opened.
- ✅ **Teardown** — the process exits and leaves no listener on port 3000; a subsequent connection attempt is refused.
- ✅ **`npm start`** — npm's implicit default start script launches `node server.js`, prints the same readiness line and serves the same contract.
- ⚠ **Test entry point** — `npm test` prints `Error: no test specified` and exits 1 by construction; recorded as the coverage finding rather than a runtime fault.
- ⚠ **Port-conflict path** — never exercised as a check. When observed incidentally, a second instance exited 1 printing `Error: listen EADDRINUSE: address already in use 127.0.0.1:3000` from an unhandled `'error'` event while the first instance kept serving `200`.

Never exercised at runtime: port-conflict startup as a deliberate check, signal handling and exit status, npm-script failure modes, non-`GET` methods, other paths, malformed HTTP framing, and non-loopback or IPv6 connections. The application makes no outbound call, reaches no datastore and has no UI, so there is no external integration, queue or screen to drive and no browser or desktop evidence applies.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable / Requirement | Benchmark | Status | Progress |
|---|---|---|---|
| Single new file `QA_REPORT.md` at the repository root, nothing else written | Deliverable definition | ✅ Pass | 100% |
| Three sections with the prescribed headings, in order | Report shape | ✅ Pass | 100% |
| Twelve one-line bullets in a 3 / 4 / 5 split | Element count | ✅ Pass | 100% |
| One inline command block holding both `GET /` commands | Evidence placement | ✅ Pass | 100% |
| Three-row assertion table tying each asserted value to the line that fixes it | Response documentation | ✅ Pass | 100% |
| Response contract verified against the live server | Claim accuracy | ✅ Pass | 100% |
| Runtime recorded once, from the installed runtime only | Environment discipline | ✅ Pass | 100% |
| Error paths: one exercised, four named untested, no severity, identifier or fix | Error-path reporting | ✅ Pass | 100% |
| All four source files cited at their locators (13 citations) | Traceability | ✅ Pass | 100% |
| Read-only guarantee: four tracked files byte-identical to the base commit `5313c12` | Repository integrity | ✅ Pass | 100% |
| No dependency, lockfile line, test framework, runner configuration or CI added | Dependency surface | ✅ Pass | 100% |
| Brevity: one page or less, a few bullets per section | Documentation standard | ⚠ Pass with caveat | 90% |

## 5.2 AAP & Rule Divergences and Gaps

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| The deliverable specification summarises the second section as one command block and four bullets | The block, a three-row assertion table and four bullets (`QA_REPORT.md:9-32`) | The section's own ordering specification names that table between the block and the bullets; the two statements conflict and the more specific one governs | Five extra lines; the file still totals 40 lines, well inside one page | None required; a human may still choose to trim |
| The runtime bullet is illustrated with Node v22.23.5 and npm 11.21.3 | `node v22.24.0` and `npm 10.9.9` (`QA_REPORT.md:32`) | The recorded values come from the installed runtime, which the environment instructions pin and forbid replacing; the specification itself defers the value to the machine | None — the delivered digits are the host's truth | None |
| The post-stop refusal attempt is expected to return client exit code 7 | The attempt was made and listener absence proven, but the client returned exit 28 on this host (reproduced on a port the check never uses), with 7 seen on one later pass | Client and operating-system behaviour outside the repository; a closed loopback port yields a connect timeout here rather than a refusal code | None on the deliverable, which makes no claim about exit codes | Judge teardown by socket state and process liveness, not by the client's exit code |
| The test-asset search covers the repository's tracked paths | Section 1 states the search covered "all four tracked paths" (`QA_REPORT.md:5`) while the tree now tracks five | The search necessarily ran over the four source files that existed before the report did | Wording only; no test asset exists among any of the five files | Refresh the phrase in the next documentation pass (0.5 h) |
| Brevity: a few bullet points per section, one page or less | Twelve bullets of 176-436 characters that render to roughly a full page | Twelve bullets are a fixed count and the citations those bullets must carry are required by the source scope, so shortening trades one hard count for another | Legibility; no factual or structural defect | A human decision on the wording and density pass (0.5 h) |

**Section 2's assertion table.** The delivered page documents the response in three ways: a command block showing what the client saw, a three-row table tying each asserted value to the line in `server.js` that fixes it, and four bullets covering greeting wording, header attribution, the agreeing repeat request and the runtime. The summary of the specification budgets the section as a block and four bullets, while the section's own ordering names the table. The table is what makes the document auditable line by line — `server.js:7` for the status, `:8` for the content type, `:9` for the body — so it was kept, at a cost of five lines inside a 40-line file that still fits the one-page ceiling. A reader who prefers the slimmer shape can drop the table and fold its three values back into bullets without touching any other section; nothing else depends on it.

**The post-stop refusal exit code.** The step exists to prove that no listener survived the stop, and that property is established here by direct observation: zero listeners on port 3000, no listening socket in the connection table, and a client that cannot connect. The exit code the client returns for a closed loopback port is a property of `curl` and the operating system, not of this repository — the same code appears on a port this project never uses. Any future check should assert on socket state and process liveness rather than on the exit code, or it will fail on a host where the client reports a different number.

**"All four tracked paths".** The sentence describes a search that ran across the four source files — `server.js`, `package.json`, `package-lock.json`, `README.md` — before the report itself was written. Now that the report is the fifth tracked file, the phrase reads more narrowly than the fact it states, although the fact holds for all five: no runner, assertion, coverage, fixture or snapshot asset exists anywhere in the tree. The refresh is a one-line edit and is costed into the remaining hours; it changes no claim.

**Rendered density.** The document meets the one-page ceiling by the measure the specification sets — twelve bullets, each on a single source line, one command block — but eleven of the twelve bullets run between 176 and 436 characters, so the rendered page fills its allowance with almost no headroom. The cause is structural: section 1 is fixed at three bullets, and each of those bullets has to carry the citations that prove the coverage position. Trimming further would drop a required citation or break the twelve-bullet count, so the choice between a denser page and a relaxed element budget belongs to whoever owns the document next.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| Nothing automated asserts the `200` / `text/plain` / 14-byte contract, the loopback bind or the readiness line, so any edit to `server.js` changes the documented behaviour silently | Technical | High | High | Decide in a new work item whether to lift the no-dependency rule and add a runner with those three assertions plus CI wiring | Open |
| `server.js` installs no socket `'error'` handler, so starting the process while port 3000 is held aborts it with an unhandled `EADDRINUSE` and a stack trace | Operational | Medium | Medium | Settle the port before starting, or add the handler in a new work item; the owner must take that decision first | Open |
| Host and port are hardcoded module constants with no environment or flag override, so only one instance can exist per host and the app cannot be placed behind a proxy or in a container that binds elsewhere | Integration | Medium | High | Introduce `HOST`/`PORT` overrides in a new work item; until then treat the endpoint as fixed at `127.0.0.1:3000` | Open |
| Every method and every path returns `200` with the greeting, so no 404 or method rejection exists and any client or probe reading status alone treats a mistyped URL as success | Security | Medium | High | Accept as documented handler behaviour, or add routing and a 404 branch in a new work item; probe health by body or by a known path, not by status alone | Open |
| Nothing pins the runtime — no `engines`, `.nvmrc` or package manager field — so runtime-added headers and any behaviour detail track whatever Node version is deployed | Technical | Low | Medium | Pin an `engines` range if the fixture ever ships beyond its current host; the recorded v22.24.0 is otherwise unenforced | Open |
| Logging is a single unlabelled startup line with no timestamp, level or request identifier, and graceful shutdown is unobservable on Windows, so incidents cannot be correlated and in-flight requests may be dropped on stop | Operational | Low | High | Accept for a fixture of this size, or add structured logging and a shutdown hook in a new work item | Open |
| The report's evidence block is one host's transcript with its capture path left as the shell variable `$SCRATCH`, so a reader cannot paste the second command verbatim and PowerShell 5.1 resolves `curl` to `Invoke-WebRequest` | Operational | Low | Medium | The evidence-reproduction task in the remaining hours; use `curl.exe` and bind the capture directory before running the block | Open |
| `package.json`'s `main` names an `index.js` the checkout does not contain, so `node .` fails with `Cannot find module` while the documented `node server.js` works | Technical | Low | Medium | Correct `main`, or keep `node server.js` as the only documented start command and note the mismatch | Open |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (4.5h)" : 4.5
    "Remaining Work (1h)" : 1
```

**Remaining work by category**

| Category | Hours |
|---|---|
| Evidence reproduction in the target environment | 0.5 |
| Wording and rendered-density sign-off | 0.5 |
| **Total** | **1.0** |

**Priority distribution of the remaining work**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Remaining Work by Priority
    "High priority (0.5h)" : 0.5
    "Low priority (0.5h)" : 0.5
```

**Status at a glance**

| Dimension | Value |
|---|---|
| AAP requirements met | 28 of 28 (27 fully, 1 with a documented brevity caveat) |
| Files added by this work | 1 (`QA_REPORT.md`) |
| Files modified or deleted | 0 |
| Declared third-party dependencies | 0 |
| Automated tests in the repository | 0 |
| Open items carried into the next release | 7 |

# 8. Summary & Recommendations

**What was delivered and verified.** `QA_REPORT.md` is at the repository root as the only new file, 40 lines in length, with three sections at the prescribed headings, twelve one-line bullets in a 3/4/5 split, a single command block and a three-row assertion table. Every claim in it was checked against the running server and against the four files it cites: `GET /` returns `200` with `text/plain` (no charset) and the byte-exact 14-byte `Hello, World!` body; a repeat request agrees; an unrouted path returns the same body because the handler never reads the request; and the process writes one readiness line, binds loopback only and leaves nothing listening when stopped. The repository itself is untouched apart from the report — all four pre-existing tracked files carry their committed bytes, no dependency was added, no lockfile line changed.

**Where the project stands against its scope.** Twenty-eight requirements were checked one by one and all are met, one of them with a documented caveat on rendered density. On the hours measure the work is **82% complete**: 4.5 hours delivered against a 5.5-hour total, with one hour remaining. That remaining hour is not unfinished delivery — it is the sign-off work a document of record needs: reproducing the recorded evidence in the target environment so the block's `Date` header, runtime digits and capture path are fresh where it will be read, and a pass over wording and density so the page renders with headroom.

**What is genuinely open.** Five of the thirteen conditions and checks the report accounts for remain open, and all five are deliberate: port-conflict startup, signal handling and exit status, npm-script failure modes, and the rest of the method × path matrix were named untested rather than provoked, and nothing automated stands behind the served contract, the bind or the readiness line. None of them can be closed while the checkout must not be edited and no dependency may be added, so they are decisions for the next cycle rather than debts on this one. The two caveats on the document's evidence and wording are the only items with hours attached.

**Critical path to production.** For this deliverable, production is publication: reproduce the evidence block where it will be read (0.5 h), then read the page once as it renders and settle its density (0.5 h). Beyond the deliverable, the repository's own path to a production posture is a separate decision: add a runner that asserts the contract, the bind and the readiness line; give the process a clean failure when the port is held; make host and port configurable; and decide whether unrouted paths should answer 404 instead of the greeting. Each of those is blocked by the current no-edit and no-dependency constraints and none is costed into this project's remaining hours.

**Assessment.** Ready for handover as a documentation deliverable: accurate, fully cited, read-only in effect, and honest about what it did not test.

| Metric | Value |
|---|---|
| AAP-scoped completion | 82% (4.5 h of 5.5 h) |
| Requirements met | 28 of 28 (1 with a caveat) |
| Checks executed and passed | 52 of 52 across eight areas |
| Automated tests in the repository | 0 |
| Open items | 7 (5 unexercised conditions, 2 sign-off caveats) |
| Remaining effort | 1.0 h |

# 9. Development Guide

Every command below was run from the repository root on the target host and produced the output quoted with it. The shell is Windows PowerShell 5.1; on that shell `curl` is an alias of `Invoke-WebRequest`, so every HTTP command spells the client `curl.exe`.

**System prerequisites**

- Node.js 22.x on the PATH (verified: `v22.24.0`); npm 10.x (verified: `10.9.9`). No version manager is installed and none is needed.
- No database, cache, message queue, container runtime or cloud credential is required, and nothing in the repository references one.
- One host-wide resource: port `3000` on the loopback interface. The bind is hardcoded, so only one instance can hold it at a time.

**Environment setup**

There is nothing to configure. The server reads no environment variable, no `.env` file and no command-line flag; host and port are module constants. No secrets or credentials are needed.

**Install dependencies**

```powershell
$env:CI='true'
npm ci --no-audit --no-fund
```

Expected output: `up to date in ~370ms`, exit code 0, and **no `node_modules` directory is created** — the lockfile resolves zero packages. `npm install --no-audit --no-fund` behaves identically. Verify with `Test-Path .\node_modules`, which returns `False`.

**Build and static check**

There is no build step, no transpiler and no bundler. The only static check available is the syntax check:

```powershell
node --check server.js
```

Expected: exit code 0 with no output.

**Start the server**

```powershell
node server.js
```

Expected first line on stdout, written from the `listen` callback once the socket is bound:

```text
Server running at http://127.0.0.1:3000/
```

`npm start` also works, through npm's implicit default start script, and prints `> hello_world@1.0.0 start` / `> node server.js` before the same readiness line. Gate anything that follows on that exact line rather than on a fixed sleep: the line is written only after the bind succeeds.

**Verify it works**

```powershell
curl.exe -s -i http://127.0.0.1:3000/
```

Expected response:

```text
HTTP/1.1 200 OK
Content-Type: text/plain
Date: <current date and time in GMT>
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14

Hello, World!
```

Numeric form, which needs no header parsing:

```powershell
curl.exe -s -o body.txt -w 'status=%{http_code} type=%{content_type} bytes=%{size_download}' http://127.0.0.1:3000/
```

Expected: `status=200 type=text/plain bytes=14`, and `body.txt` holds 14 bytes ending in `0a`.

**Example usage**

```powershell
curl.exe -s -w 'status=%{http_code} bytes=%{size_download}' http://127.0.0.1:3000/does-not-exist
```

Expected: `status=200 bytes=14` — the same answer as `/`, because the handler never inspects the request. This is the documented behaviour, not a fault: there is no 404 branch anywhere in `server.js`.

**Stop the server**

Stop the process you started, then confirm the port is free:

```powershell
$p = (Get-NetTCPConnection -LocalPort 3000 -State Listen -ErrorAction SilentlyContinue).OwningProcess
if ($p) { Stop-Process -Id $p -Force }
Get-NetTCPConnection -LocalPort 3000 -State Listen -ErrorAction SilentlyContinue
```

Expected: no listener reported. Terminate only a process you started — several checkouts may share this host, and the port belongs to whichever process bound it.

**Run the project's test entry point**

```powershell
npm test
```

Expected: `Error: no test specified` and exit code 1. This is the npm-init placeholder at `package.json:7`, it fails on every run by design, and it is the subject of the report's first section. Do not weaken it and do not add a framework as a substitute; it is not a gate and not an environment failure.

**Troubleshooting**

- **`Error: listen EADDRINUSE: address already in use 127.0.0.1:3000`** — the port is held. The process has no socket `'error'` handler, so it exits 1 with an unhandled `'error'` event and a stack trace while the first instance keeps serving. Find the owner with `(Get-NetTCPConnection -LocalPort 3000 -State Listen).OwningProcess`; if it is yours, stop it; if it is not, wait for it rather than killing it.
- **`Error: Cannot find module '…\index.js'`** — you ran `node .` or a tool that honours `package.json`'s `main`, which names an `index.js` the checkout does not contain. Start with `node server.js`.
- **`curl : The term 'curl' is not recognized` or unexpected object output** — PowerShell 5.1 aliases `curl` to `Invoke-WebRequest`. Use `curl.exe`.
- **A refusal probe returns exit code 28 instead of 7** — on this host a closed loopback port yields a connect timeout. Judge "nothing is listening" by the socket table and by process liveness, not by the client's exit code.
- **`npm test` exits 1** — expected; see the test entry point section. It is not a broken install.
- **The server exits with no output** — check that nothing else holds port 3000; a failed bind never reaches the readiness line because the line is written from the `listen` callback.

# 10. Appendices

**A. Command Reference**

| Purpose | Command | Expected result |
|---|---|---|
| Install (idempotent) | `$env:CI='true'; npm ci --no-audit --no-fund` | `up to date`, exit 0, no `node_modules` |
| Syntax check | `node --check server.js` | exit 0, no output |
| Start | `node server.js` (or `npm start`) | `Server running at http://127.0.0.1:3000/` |
| Full response | `curl.exe -s -i http://127.0.0.1:3000/` | `HTTP/1.1 200 OK`, `text/plain`, `Content-Length: 14`, body `Hello, World!` |
| Numeric probe | `curl.exe -s -o body.txt -w 'status=%{http_code} type=%{content_type} bytes=%{size_download}' http://127.0.0.1:3000/` | `status=200 type=text/plain bytes=14` |
| Unrouted path | `curl.exe -s -w 'status=%{http_code} bytes=%{size_download}' http://127.0.0.1:3000/does-not-exist` | `status=200 bytes=14` |
| Port owner | `(Get-NetTCPConnection -LocalPort 3000 -State Listen).OwningProcess` | the owning pid |
| Stop | `Stop-Process -Id <pid> -Force` | no listener on port 3000 |
| Test entry point | `npm test` | `Error: no test specified`, exit 1 (by design) |
| Tree state | `git status --porcelain` | empty |
| Traceability | `git diff --name-status 5313c12 HEAD` | `A  QA_REPORT.md` only |

**B. Port Reference**

| Port | Interface | Bound by | Notes |
|---|---|---|---|
| 3000 | `127.0.0.1` only | `server.js:3-4, 12` | Hardcoded constants; no `PORT` override. Single-holder per host: a second instance aborts with `EADDRINUSE`. Not reachable from another machine. |

**C. Key File Locations**

| Path | Role |
|---|---|
| `QA_REPORT.md` | The deliverable: three-section quality report, 40 lines / 4,059 bytes. |
| `server.js` | The whole implementation: 14 lines — one `http` import, loopback and port constants, one branchless handler, one `listen` with the readiness line. |
| `package.json` | Manifest: 7 keys, no dependency or `engines` field, the npm-init placeholder `test` script at line 7, `main` naming an absent `index.js` at line 5. |
| `package-lock.json` | Lockfile version 3 with a `packages` map whose only entry is the `""` root; no resolved URL, no integrity hash. |
| `README.md` | Fixture notice at line 2: "test project for backprop integration. Do not touch!" |

**D. Technology Versions**

| Component | Version | Source |
|---|---|---|
| Node.js | v22.24.0 | `node --version` on the target host |
| npm | 10.9.9 | `npm --version` on the target host |
| curl | 8.21.0 (Windows, libcurl 8.21.0) | `curl.exe --version` |
| Shell | Windows PowerShell 5.1 | host default shell |
| Third-party packages | none | manifest and lockfile both empty of dependencies |
| Build, lint, test, CI tooling | none | no configuration of any kind in the tree |

**E. Environment Variable Reference**

| Variable | Used | Effect |
|---|---|---|
| `PORT` | No | Ignored — the port is the constant `3000` in `server.js`. |
| `HOST` / `HOSTNAME` | No | Ignored — the host is the constant `127.0.0.1`. |
| `NODE_ENV` | No | Not read by any code path. |
| `CI` | Only for the install command | Does not affect the application; `$env:CI='true'` just keeps npm non-interactive. |

No secret, credential, connection string or service endpoint is required by this project, and none is referenced anywhere in the tree.

**F. Developer Tools Guide**

- **Install:** `npm ci` is idempotent and resolves nothing from the network beyond the registry metadata for a dependency-free package; it completes in well under a second and creates no `node_modules`.
- **Static analysis:** `node --check` is the only check available. There is no linter configuration, no type checker and no formatter in the tree.
- **Tests:** there are none. The single `test` script is the npm-init placeholder and exits 1 by construction; treat it as the documented coverage finding rather than as a gate.
- **Continuous integration:** none configured. Nothing runs on a push, so the response contract is protected only by reading `server.js` and by the manual probes above.
- **Editor expectations:** the files use CRLF line endings; `QA_REPORT.md` is UTF-8 without a byte-order mark.

**G. Glossary**

| Term | Meaning in this project |
|---|---|
| Fixture | The `hello_world` package: a 14-line server kept deliberately minimal, carrying a notice not to be modified. |
| Readiness line | The single stdout line `Server running at http://127.0.0.1:3000/`, written from the `listen` callback once the socket is bound. |
| Branchless handler | The request callback that never reads `req`, so status, content type and body are identical for every method and path. |
| Unrouted path | A path the server has no route for; here it answers `200` with the greeting because no routing exists. |
| Placeholder test script | The npm-init `echo "Error: no test specified" && exit 1` entry, the repository's only automation entry point. |
| One-run evidence | A single probe transcript recorded on one host, whose runtime-added headers and version digits describe that host rather than the repository. |
| Assertion table | The three-row mapping from an asserted value, to what was observed, to the line in `server.js` that fixes it. |
| Tree integrity | The property that the four pre-existing tracked files keep their committed bytes and only the report is added. |
