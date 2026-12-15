## Missing test coverage

- The only test entry point is the `test` script, and its command is the npm-init placeholder [package.json:6-8]; there is no runner, no test directory and no test-dependency field anywhere in the manifest [package.json:1-11].
- Running it prints its own echo, `Error: no test specified`, and exits `1`, so `npm test` fails by design on every run and no automated check can pass against this checkout as it stands.
- No test asset exists at all — a zero-match search of all four tracked paths for every common runner, assertion and coverage token found no test, spec, fixture, snapshot or coverage file — so neither the fixed response contract [server.js:7-9] nor the loopback bind [server.js:3-4, 12] has an automated assertion behind it.

## Success response

```text
$ curl -s -i http://127.0.0.1:3000/
HTTP/1.1 200 OK
Content-Type: text/plain
Date: Tue, 15 Dec 2026 08:03:05 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 14

Hello, World!
$ curl -s -o "$SCRATCH/body.txt" -w 'status=%{http_code} type=%{content_type} bytes=%{size_download}\n' http://127.0.0.1:3000/
status=200 type=text/plain bytes=14
```

- **Status is `200` on `GET /`** — observed `HTTP/1.1 200 OK` and `status=200`, fixed by `res.statusCode = 200` [server.js:7].
- **Content type is plain text** — observed `Content-Type: text/plain` with no `charset` parameter, fixed by `res.setHeader('Content-Type', 'text/plain')` [server.js:8].
- **Body is the greeting** — `Hello, World!` followed by a newline, 14 bytes, fixed by `res.end('Hello, World!\n')` [server.js:9]; the request's "Hello World" describes that literal, which carries a comma, an exclamation mark and the trailing newline, only `statusCode` and `Content-Type` belong to the application — `Date`, `Connection`, `Keep-Alive` and `Content-Length` are added by the runtime — and the second request agrees with the first on all three values because the handler reads nothing from `req` [server.js:6-10].
- **Runtime** — the check ran on the installed `node v22.24.0` with `npm 10.9.9`, read once with no install, no isolated environment and no second version; nothing in the repository pins it, since the manifest declares no `engines` field [package.json:1-11].

## Untested error paths

- **Exercised** — an unrouted path, the 404 condition: `GET /does-not-exist` returned `status=200` and the same 14 bytes, body and trailing newline intact, because the handler never inspects the path [server.js:6-10] and there is no 404 branch to test.
- **Untested** — port conflicts and startup with the port already held: no second instance was started, so `EADDRINUSE` was not provoked.
- **Untested** — signal handling: the probe's stop at the end of the run is not asserted, so graceful shutdown, `SIGTERM`, `SIGINT`, `SIGHUP` and the exit status all remain untested.
- **Untested as an error path** — npm script failures: the placeholder script was run because the first section requires the coverage probe, not to provoke a failure, so no npm-script failure mode is covered.
- **Untested** — the rest of the method × path matrix and the transport conditions not attempted: non-`GET` methods, other paths, malformed framing, and non-loopback or IPv6 connections were not exercised.
