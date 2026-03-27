# @nostrability/fuzz

Schema-guided fuzz testing for Nostr events. Generates valid, edge-case, and intentionally broken events from [@nostrability/schemata](https://github.com/nostrability/schemata) schemas to test client and relay robustness.

## Approach

**Two modes, cleanly separated:**

### 1. Test vector corpus (static fixtures)

A schema-guided generator produces a downloadable corpus of JSON files: valid events, edge cases, and broken variants. Any relay or client can test against these.

Mutation strategies per kind schema:
- Field deletion (remove each required field)
- Type mutation (swap string/number/array/null)
- Constraint violation (exceed maxLength, violate minItems, break pattern)
- Tag mutations (wrong tag name, missing positions, extra items)
- Content mutations (violate minLength/maxLength/pattern/enum)
- Boundary values (empty string, 0, -1, MAX_SAFE_INTEGER)

Uses [schemata-codegen](https://github.com/nostrability/schemata-codegen)'s planner to know exactly which constraints exist per kind, then breaks one at a time.

**Tracking: [#1](https://github.com/nostrability/fuzz/issues/1)**

### 2. Active fuzzer (opt-in, local only)

A WebSocket harness that sends corpus events to a relay and checks responses against expected NIP-01 behavior.

Safety constraints (non-negotiable defaults):
- **localhost only** unless explicitly overridden with `--allow-remote`
- **Rate-limited** (10 events/second default)
- **Ephemeral keys** (no relay pollution)
- **Clean shutdown** (CLOSE all subscriptions)

Produces a structured JSON report: which events were accepted/rejected, whether the relay's response matched expectations, latency per event.

**Tracking: [#2](https://github.com/nostrability/fuzz/issues/2)**

## Why is nostrability/schemata suitable for fuzz testing? 

[Schemata](https://github.com/nostrability/schemata) provides 177 kind schemas with full structural definitions. A schema-guided fuzzer generates events that are *almost* valid but break one constraint at a time. This is more effective than random byte mutation. Each invalid event isolates exactly one failure, making it easy to diagnose what a relay or client handles incorrectly.

## Status

Early planning. See the issues above for detailed specs.

## License

[GPL-3.0-or-later](LICENSE)
