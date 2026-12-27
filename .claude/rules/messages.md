---
paths:
  - "src/codec/**"
  - "src/events/**"
  - "src/routes/**"
  - "src/dispatch.ts"
  - "scripts/inspect/**"
  - "scripts/smoke/describe/**"
  - "PROTOCOL.md"
---

# LIVE messages

The clean-room rule (Licensing in `AGENTS.md`) says what may be read for a message's names, types and field numbers.

## Tables

- A table (`src/codec/messages/<group>/`) is a `defineSchema<T>()` call keyed by the payload's properties. The compiler checks that every property has a field of the matching kind, and that optional properties are nested messages, so a table can't be stubbed: it must cover every property of its type.
- Fields a table doesn't list are skipped when decoding.

## Adding a message type

1. Its event in `WebcastEventMap` and `WebcastEvent` (`src/events/index.ts`) and in its group in `src/routes/groups.ts`.
2. The payload type in `src/events/<group>.ts`: field numbers from the `.proto`, `common?: Common` first, and a frozen constant per enum field, added to the pinned export list in `src/index.test.ts` and to the README's constants.
3. The table in `src/codec/messages/<group>/<name>.ts` (or a `tail.ts` entry for a message with a few scalars), and in the group's `index.ts` registry.
4. Its test next to it, with the six steps of the existing tests: `fields.*` bytes with "not read" neighbours, empty → defaults, an encoder round trip, `unknownFields()` at every level, hand-assembled hex the encoder reproduces, out-of-order and 64-bit cases.
5. Its route in `src/routes/<group>.ts` (`forward` for a plain one) and its row in the group's route test.
6. A sample line in `scripts/smoke/describe/<group>.ts` when the generic one won't do.
7. `PROTOCOL.md`: "LIVE messages" and "Routing", and what traffic must confirm in its group's Open items.
8. Its row in the README's events table.

## A message no MIT reference numbers

One that `raw` shows with no event is derived from traffic:

1. Capture a LIVE where it comes (`yarn capture`) and read its wire shape with `yarn inspect <capture> --method <name>`.
2. Look its field names and types up in the types-only package. Without names for its fields, a message stays on `raw` and gets an open item.
3. Read a field only with evidence: a value that matches something the library already decodes in the same capture (a battle id, a user id, a gift's id, price or image), or an unambiguous match between the wire shape and a name and type there. Leave the rest unread.
4. The table's tests use made-up bytes shaped like the observed ones, never bytes from a capture. Check the table against every real sample with `yarn replay` (no decode error, plausible values in `--samples`).
5. Give it a "Derived from traffic" entry in `PROTOCOL.md`: the captures by date and size only, and each field's evidence and confidence, sure or likely.
