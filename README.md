# Decentralized Prediction Contests on Nostr

A draft NIP and reference-implementation tracker for **structured prediction
contests** on Nostr — sport-agnostic, game-agnostic. WM/EM football pools,
esports brackets, F1 season tipping, chess-tournament side-pools, election
prediction contests.

**Spec status:** `v0.1.0 draft` — not yet submitted to
[`nostr-protocol/nips`](https://github.com/nostr-protocol/nips). Looking for
feedback and a second independent implementation before opening the PR.

**Reserved kind range:** `30210` – `30219`
(checked free against `nostr-protocol/nips/README.md` as of 2026-05-28).

---

## TL;DR

A prediction contest is a parameterized rule-set, a roster of participants, a
sequence of matches/rounds, per-round predictions tied to deterministic
scoring, an oracle-supplied result, and a cumulative leaderboard that
resolves to prize distribution.

Existing Nostr primitives cover **either** discrete polling (NIP-88) **or**
financial settlement (DLC, NIP-99 abandoned). This proposal fills the gap
**between** poll-style voting and DLC-style settlement.

| Kind  | Name                       | Status   |
|-------|----------------------------|----------|
| 30210 | Prediction Contest            | v0.1 ✅  |
| 30211 | Prediction                 | v0.1 ✅  |
| 30212 | Match Result               | v0.1 ✅  |
| 30213 | Match Fixture              | v0.1 ✅  |
| 30214 | Roster Entry               | reserved |
| 30215 | Leaderboard Snapshot       | reserved |
| 30216 | Oracle Attestation         | reserved |
| 30217 | Payout Receipt             | reserved |
| 30218 | Dispute                    | reserved |
| 30219 | League / Season Container  | reserved |

→ Full schemas in [`SPEC.md`](SPEC.md).
→ JSON examples in [`examples/`](examples/).
→ Known implementations in [`IMPLEMENTATIONS.md`](IMPLEMENTATIONS.md).
→ Version history in [`CHANGELOG.md`](CHANGELOG.md).

---

## Why this NIP

Today, every prediction-contest app on Nostr reinvents its own kind-encoding —
they can't talk to each other. A user in client A can't see contests created
in client B; a third-party leaderboard tool can't aggregate across apps;
new clients have to clone an entire stack to participate.

Standardizing the event schema unlocks:

- **Cross-client interoperability**: tip in client A, view in client B
- **Third-party tools**: independent leaderboards, oracle attestation
  services, dispute viewers
- **Auditability**: anyone can verify a contest's full history from the
  event chain, without trusting any single backend
- **Sport-agnostic re-use**: the same kinds work for football, chess,
  F1, esports, elections, board games

---

## Reference Implementation

[**Kickstr**](https://kickstr.einundzwanzig.dev) — Elixir/Phoenix, Cashu-backed,
implements kinds `30210/30211/30212/30213` in production. WM 2026 football
pool launches 2026-06-11 against this schema.

- Source: https://github.com/razue/kickstr
- Reference modules: `lib/kickstr/games.ex`, `lib/kickstr/games/{prediction,result,fixture}.ex`
- Spec-pinned commit: see [`IMPLEMENTATIONS.md`](IMPLEMENTATIONS.md)

A second independent reference implementation is actively being sought
(see [`IMPLEMENTATIONS.md`](IMPLEMENTATIONS.md) — open to coordinating).

---

## Status & Roadmap

| Phase | Description                                              | Status        |
|-------|----------------------------------------------------------|---------------|
| 0     | Spec drafted (v0.1.0)                                    | ✅ 2026-05-15 |
| 1     | Community validation (NIP-23 post, GitHub issues, talks) | 🟡 in progress |
| 2     | Spec scope-cut for PR (drop reserved kinds, keep 4 core) | ⏳ planned    |
| 3     | PR to `nostr-protocol/nips`                              | ⏳ planned    |
| 4     | Post-merge: tag-naming migration, v0.2 (reserved kinds)  | ⏳ planned    |

---

## Discussions & Feedback

- **GitHub Issues**: please open one for any concrete spec critique, naming
  questions, sport-coverage gaps, or kind-range concerns
- **Nostr long-form post**: see [`DISCUSSIONS.md`](DISCUSSIONS.md) for the
  NIP-23 announcement event and reply thread
- **Direct contact**: nostr-DM to the spec editor — pubkey listed in
  [`SPEC.md`](SPEC.md) header

---

## License

[CC0 / Public Domain](LICENSE) — matching the `nostr-protocol/nips`
license policy.
