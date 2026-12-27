---
paths:
  - "scripts/**"
  - "test/fixtures/**"
  - "examples/**"
---

# Scripts, captures and fixtures

- Each command's `index.ts` only wires its `run.ts` to the console and a real connection, so `run.test.ts` runs smoke and capture offline, against the fakes.
- `yarn smoke` exits 0 only when it connected, no `error` event came, a LIVE event arrived and the requested checks passed. `--drop-after` drops the socket through the connection's internal `_terminateSocket()`.
- The scripts read `$EULER_API_KEY`; the library reads no environment variable.
- `yarn inspect` reads payloads without any table, from the wire format: it's how a message no MIT reference describes is worked out (`messages.md`).
- Run `yarn replay` on every new capture: it is how a table is checked against real traffic.

## Captures

- A capture (version 1, `scripts/capture/fixture.ts`) holds each message's method, ids, flags and payload in base64, never cookies, the session, the API key, `internalExt` or signer ids.
- **`--anonymize` only leaves out the username.** The payloads are raw protobuf and keep viewers' names and comments, until anonymizing re-encodes them.
- They go in `captures/` (gitignored).

## Adding a fixture

Fixtures from a capture come only from the user's own LIVE, anonymized and kept small.

1. The user records it: `yarn capture <own-username> --out test/fixtures/<name>.capture.json --anonymize --seconds 60`.
2. Run `yarn test test/fixtures` once to write its snapshot (CI never writes one), and read it: it holds viewers' names and comments too.
3. Commit it with the capture.

`test/fixtures/fixtures.test.ts` replays every `*.capture.json` there through dispatch. Without one, it is skipped.
