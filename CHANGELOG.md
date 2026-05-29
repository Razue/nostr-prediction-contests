# Changelog — KICKSTR-NIP-01 / Decentralized Prediction Contests

All notable changes to the specification are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

---

## [Unreleased]

Tracking pending changes before the next versioned spec release. Items
here are candidates — not yet committed semantics.

### Candidates for v0.1.1 (editorial)

- Expand sport-specific content examples for `chess`, `f1`, `esports_lol`
  (currently only `football` is concrete)
- Tighten `outcome` tag enum for football (`home_win` / `away_win` /
  `draw` / `pending` / `void` — replace free-form values)
- Clarify replacement semantics when a `30210` contest changes
  `entry_fee` mid-flight

### Candidates for v0.2 (additive)

- Specify schemas for reserved kinds `30214` – `30219`
- Encrypted-prediction variant (NIP-44 content) — content-level convention,
  no new kind

---

## [0.1.0] — 2026-05-15

### Added

- **Initial draft** of the specification
- Specifies core kinds:
  - `30210` — Prediction Contest (addressable)
  - `30211` — Prediction (parameterized-replaceable)
  - `30212` — Match Result (parameterized-replaceable)
  - `30213` — Match Fixture (parameterized-replaceable)
- Reserves extension block `30214` – `30219` for v0.2:
  - `30214` Roster Entry, `30215` Leaderboard Snapshot,
    `30216` Oracle Attestation, `30217` Payout Receipt,
    `30218` Dispute, `30219` League / Season Container
- Sport-agnostic content schema via `sport_type` tag discriminator
- Lifecycle example (football WM 2026 game)
- Trust-model guidance: single-oracle, K-of-N attestations, disputes
- Relation table to existing NIPs (NIP-01, NIP-15, NIP-22, NIP-33, NIP-52,
  NIP-53, NIP-56, NIP-57, NIP-58, NIP-60/61, NIP-88)

### Reference Implementation at v0.1.0

- Kickstr — kinds `30210`, `30211`, `30212`, `30213` shipped to production
  on https://kickstr.einundzwanzig.dev
