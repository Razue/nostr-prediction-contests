# Implementations

Known implementations of the Decentralized Prediction Contests spec
(KICKSTR-NIP-01). Listed in order of first production deployment.

To add your implementation: open a PR against this file with a row in the
table below plus a short section describing the implementation.

---

## Production

| Project | Kinds supported | Sport(s) | Language / Stack | Status |
|---------|----------------|----------|------------------|--------|
| [Kickstr](https://kickstr.einundzwanzig.dev) | `30210`, `30211`, `30212`, `30213` | football | Elixir / Phoenix LiveView / Cashu | live 2026-05-23, WM 2026 launch 2026-06-11 |

---

## In Development

_None listed yet._

**A second independent reference implementation is actively being sought.**
The `nostr-protocol/nips` PR process typically expects two independent
implementations before a NIP is taken seriously for merge.

If you are building (or have considered building) a prediction-contest client
or service on Nostr — esports brackets, chess tournament pools, election
predictor games, F1 tipping, etc. — please reach out:

- Open a GitHub Issue in this repo
- Reply on the NIP-23 announcement thread on nostr (see [`DISCUSSIONS.md`](DISCUSSIONS.md))
- Nostr-DM to the spec editor (pubkey listed in [`SPEC.md`](SPEC.md))

Implementations can be partial — even a read-only viewer that renders
`30210` contests and `30211` tips from a relay subscription counts as
demonstration that the schema works across codebases.

---

## Kickstr

**URL:** https://kickstr.einundzwanzig.dev
**Source:** https://github.com/razue/kickstr
**Spec-pinned commit:** _filled when v0.1.0-stable tag is cut on this repo_

Phoenix LiveView app, embedded SQLite for local relay + payments,
Cashu-backed entry fees and prize payouts. Public Nostr relays:
`relay.damus.io`, `relay.nostr.band`, `nos.lol`.

**Kind-implementation modules:**

- `30210` Contest — `lib/kickstr/games.ex`
- `30211` Prediction — `lib/kickstr/games/prediction.ex`
- `30212` Result — `lib/kickstr/games/result.ex`
- `30213` Fixture — `lib/kickstr/games/fixture.ex`
- Publishing helpers — `lib/kickstr/nostr.ex`
- Subscription filters — `lib/kickstr/nostr/filter.ex`

**Production-test schedule:**

- 2026-05-23/24 — Premier League MD38 live (`30210/30211/30212` smoke test)
- 2026-06-11 → 2026-07-19 — FIFA World Cup 2026 (full lifecycle, 104 matches)
