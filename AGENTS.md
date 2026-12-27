# AGENTS.md

## Project

`@tokioapp/connector` is a Node library that connects to a TikTok LIVE and emits every LIVE message type as a typed event, with reconnects, typed errors and lazy decoding. It is written from scratch, MIT-licensed, ESM only, and has one runtime dependency, `ws`. Published to npm as `@tokioapp/connector`; repository `tokio-app/connector`. Tokio, the Electron app at `../tokio`, uses it.

Stack: Node >= 24, TypeScript 7, `ws`, Vitest (on Vite 7), Yarn 1. No Zod or protobuf runtime: the wire codec is hand-written.

## Commands

```sh
yarn build             # tsc -p tsconfig.build.json: dist/ (JS and .d.ts, no maps)
yarn clean             # delete dist/ and coverage/
yarn test              # vitest run (yarn test:watch to watch)
yarn test:coverage     # vitest with a coverage report in coverage/ (text + lcov)
yarn typecheck         # tsc --noEmit over src/, test/, scripts/, examples/ and vitest.config.ts
yarn lint              # oxlint --type-aware
yarn format            # prettier --write . (yarn format:check only checks)
yarn reference         # download the MIT reference copies into reference/ (needs network)
yarn example <user>    # watch a LIVE from the terminal (examples/live.ts; opt-in, needs network)
yarn smoke <user>      # connect to a real LIVE, print what happens, exit 0 when it works (opt-in, needs network)
yarn capture <user>    # record a LIVE's raw messages into a fixture (opt-in, needs network)
yarn inspect <capture> # print a capture's fields, read without any table (offline)
yarn replay <capture>  # replay a capture through dispatch and print the events and decode errors (offline)
```

The `verify` skill says which checks a change needs. The scripts list their flags with `--help`; `.claude/rules/scripts.md` holds the rest.

- `yarn smoke` and `yarn capture` need the network and a LIVE: ask the user before running them.
- Captures, and what `yarn inspect` and `yarn replay` print from them, hold viewers' names and comments: they never go into the repository. The one exception is an anonymized fixture of the user's own LIVE (`.claude/rules/scripts.md`).
- `@typescript/typescript6` stays installed as a fallback (`tsc6`): switch `build` to it only if TypeScript 7 emits a wrong `dist/index.d.ts`.

## Agent models

- **Planning:** Opus 5.5 at high effort. Be 90–95% confident in the plan before implementing or handing off; otherwise keep reading code or ask the user.
- **Implementation subagents:** Opus 5.5 at xhigh effort. Use max for cross-cutting or protocol-critical work: the wire codec, the WebSocket session and the connection's state machine, dispatch, the public API, and anything licensing-sensitive.

## Layout

- `src/index.ts`: the public exports, the only entry point
- `src/connection.ts`: `TikTokLiveConnection` (connect, reconnect with backoff, disconnect); `src/ws/`: one socket's lifetime and its frames
- `src/dispatch.ts` and `src/routes/`: decoded messages to events (dedupe, history, lazy decoding)
- `src/events/`: `WebcastEventMap`, the payload types and the constants of their enum fields
- `src/codec/`: the protobuf wire codec, with one table per message in `messages/`
- `src/http/`, `src/room/`, `src/signer/`: requests to TikTok, the room and gift lookups, the `Signer` interface and `EulerSigner`
- `test/`: setup, `helpers/` (fakes and builders) and `fixtures/`
- `scripts/`: one folder per command, `lib/` shared by them
- `PROTOCOL.md`: the protocol the code implements

The four groups (chat, gift, link, room) each own their files in `src/events/`, `src/codec/messages/`, `src/routes/` and `scripts/smoke/describe/`, so work on one group never touches another's. `src/routes/groups.ts` says which events each group owns.

Generated or downloaded, don't edit: `dist/`, `coverage/`, `reference/` (the MIT reference copies, see Licensing). The package ships only `dist/`, `THIRD_PARTY_NOTICES.md`, `LICENSE`, `README.md` and `package.json`.

## Topic rules

Notes for one area live in `.claude/rules/<topic>.md`. Claude Code loads each one when it reads or edits a file its `paths` match.

**Other agents:** these rules don't load on their own. Before you read or edit files a rule's `paths` match, read that rule.

- `messages.md`: message tables, adding a message type, and working one out from traffic
- `scripts.md`: what the scripts must keep, captures, and adding a fixture

## Licensing

The library is MIT and must stay clean-room. Treat this as part of every change.

- **The clean-room rule.** The only reference is `reference/` (`tiktok-live-connector` 2.4.0 and `tiktok-live-proto` 0.2.3, both MIT, at the commits `yarn reference` pins). Never read `../tokio/node_modules/tiktok-live-connector` or `../tokio/node_modules/tiktok-live-proto`: they are the AGPL versions (2.4.3 / 0.2.4). The same goes for any later version or commit of those projects, on npm, on GitHub or in `reference/src/` (don't fetch or check out other commits there). In the same repository, the MIT types-only package `targets/typescript/tiktok-live-proto-full-types/` may be read for the names, types and enum values of messages the `.proto` sources lack; it has no field numbers (its fields are sorted alphabetically on purpose), and none may be inferred from its order. Inside the TikTok-Webcast-Protobuf repository, `targets/typescript/tiktok-live-proto-full/` is off-limits: its package.json declares `UNLICENSED` (`@eulerstream/tiktok-live-proto-full`, Euler Stream's private package, restricted to its members), so the repository's MIT license doesn't cover it. `yarn reference` deletes it after the checkout and fails when any package.json left under `reference/` isn't MIT (`scripts/reference/licenses.ts`); never restore it or read it elsewhere. No code is copied: read the references to understand the protocol, then write the code yourself. Message tables are written by hand with only the fields the library needs, not transcribed from the `.proto` files. The credit lives in `THIRD_PARTY_NOTICES.md`.
- A message no MIT reference numbers is worked out from traffic, field by field, with its evidence recorded in `PROTOCOL.md`: `.claude/rules/messages.md` says how.
- Euler Stream's public docs (<https://www.eulerstream.com/docs>) are the source for `EulerSigner`.
- **Adding a runtime dependency needs the user's OK.** `ws` is the only one. Dev dependencies need a license check; copyleft (GPL, AGPL, LGPL, MPL, EUPL, CC BY-SA) needs the user's OK too. `vite` (Vitest's peer) stays on 7: Vite 8 depends on `lightningcss`, which is MPL-2.0. The `add-dependency` skill has the steps.
- Keep `THIRD_PARTY_NOTICES.md` in sync: the reference versions and commits, the runtime dependency, and the Services list when the library talks to a new service.

## Protocol

- `PROTOCOL.md` is the spec. Each fact cites its source in `reference/` or Euler's docs, and its Open items list what still needs a capture or a smoke run. Change it together with the code, and check new facts against those sources.
- TikTok changes things without notice. The `clientParams` and `headers` options override the defaults in `src/http/params.ts`, so an app can work around a change before a release: keep every param and header in that one file so they stay overridable.
- Public payloads are JSON-safe: 64-bit ids are decimal strings, 64-bit counters are numbers (checked as safe integers), and no `bigint` reaches the public API.

## Testing

- Vitest. Tests sit next to the code as `*.test.ts`; shared fakes live in `test/helpers`.
- Tests never touch the network, and neither does CI: use `FakeSigner`, the fake TikTok server (`fakeTikTok.ts`) and stubbed `fetch`. Keep real-timer tests short (50–200 ms values, `vi.waitFor`).
- Build protobuf bytes with `test/helpers/encoder.ts`: `encodeMessage(schema, value)` for fixtures, and `fields.*` (explicit field numbers, independent of the schemas) to check a table's field numbers against the `.proto`.
- `restoreMocks` and `unstubGlobals` are on: mocks and stubbed globals reset after each test.
- `yarn test:coverage` fails below the thresholds in `vitest.config.ts`; CI runs it on Linux.

## CI and releases

- `ci.yml` checks pull requests and `main` on Linux and Windows.
- `publish.yml` publishes to npm and GitHub when a `v<version>` tag is pushed. To release, use the `release` skill (`/release`).
- The user sets up the GitHub repository and npm trusted publishing (package `@tokioapp/connector`, repository `tokio-app/connector`, workflow `publish.yml`). Never push without asking.

## Conventions

- Run `yarn format` on files you touch, and fix lint warnings in code you touch. Files use LF line endings.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `feat!:`), enforced by a husky hook. Don't bypass hooks. No `Co-Authored-By` or "Generated with" lines in commits.
- ESM with `NodeNext` resolution: relative imports end in `.js`. Type-only imports use `import type` (`verbatimModuleSyntax`).
- Keep the public event names and payload fields stable; Tokio and other apps depend on them. A breaking change is a `feat!:` and a new minor (0.x) or major version.
- Fallible internals throw `ConnectorError` subclasses with a `code`; the connection decides whether to retry from `retryable`.
- `npx fallow health` (also `dead-code`, `dupes`) reports import cycles, dead code and duplication.

## Skills

Procedures live in `.claude/skills/<name>/SKILL.md`. Claude Code offers each one as `/<name>`.

**Other agents:** before doing one of these tasks, read its `SKILL.md`.

- `release`: publish a version to npm, only when the user asks
- `verify`: run the checks a change needs
- `add-dependency`: add, upgrade or remove a package, with the license checks

When a procedure changes, update its skill with it.
