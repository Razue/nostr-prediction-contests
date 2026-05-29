KICKSTR-NIP-01
==============

Decentralized Prediction Contests
------------------------------

`draft` `optional` `independent`

**Version:** 0.1.0
**Status:** Draft — independent NIP, not (yet) submitted to nostr-protocol/nips
**Specification Repo:** https://github.com/razue/nostr-prediction-contests
**Editor:** Kickstr Project (https://github.com/razue/kickstr)
**Date:** 2026-05-15
**License:** Public Domain (matching nostr-protocol/nips license policy)

## Abstract

This NIP defines a sport- and game-agnostic event schema for **structured
prediction contests** on Nostr. A prediction contest is a multi-round
competition in which participants forecast the outcome of scheduled events
(football matches, esports rounds, chess tournaments, F1 races, board-game
sessions, election results, etc.) and earn points according to a
deterministic scoring rule. Predictions are settled against an oracle
(external API, dedicated attester, or contest-creator) and prize pools may
optionally be distributed via Cashu, Lightning, or other payment channels.

This NIP fills a gap not covered by:

- **NIP-88 (Polls, kind `1068/1018`)** — single-question multiple-choice
  voting; no concept of point-based scoring across N rounds, no contest state.
- **NIP-99 (Prediction Markets, PR #517)** — abandoned 2023; financial
  share-trading scope, not contest-style prediction contests.
- **NIP-88 DLCs (PR #919)** — Bitcoin-native settlement primitive (oracle
  signing); orthogonal layer to contest organization.
- **NIP-52 (Calendar)** — scheduled events with no predictive layer.
- **NIP-53 (Live Activities)** — viewing/streaming layer, not prediction.

## Motivation

Existing Nostr primitives cover **either** discrete polling (NIP-88) **or**
financial settlement (DLC/NIP-99). Neither captures the lifecycle of a
structured prediction contest: a parameterized rule-set, a roster of
participants, a sequence of matches/rounds, per-round predictions tied to
deterministic scoring, an oracle-supplied result, and a cumulative
leaderboard that resolves to prize distribution.

By standardizing this layer, multiple independent clients can interoperate
on the same prediction-contest data — a Kickstr user could join a football
contest created in any compatible client; a chess-tournament app could
reuse the same kinds with sport-specific outcome serialization in the
event content.

## Reserved Kind Range

This NIP reserves a contiguous block of **10 kinds** in the `30000–39999`
**addressable / parameterized-replaceable** range:

| Range            | Status                | Purpose                          |
|------------------|-----------------------|----------------------------------|
| `30210`–`30219`  | **Reserved**          | Decentralized Prediction Contests   |

The block is allocated as follows. Kinds `30210`–`30213` are specified
in this v0.1 document and ship in the reference implementation; kinds
`30214`–`30219` are reserved for the v0.2 extension layer (semantics
sketched in §2 below; final schemas before any production use).

| Kind     | Name                       | Replaceability                   |
|----------|----------------------------|----------------------------------|
| `30210`  | Prediction Contest            | addressable                      |
| `30211`  | Prediction                 | parameterized-replaceable        |
| `30212`  | Match Result               | parameterized-replaceable        |
| `30213`  | Match Fixture              | parameterized-replaceable        |
| `30214`  | Roster Entry               | parameterized-replaceable        |
| `30215`  | Leaderboard Snapshot       | parameterized-replaceable        |
| `30216`  | Oracle Attestation         | parameterized-replaceable        |
| `30217`  | Payout Receipt             | parameterized-replaceable        |
| `30218`  | Dispute                    | parameterized-replaceable        |
| `30219`  | League / Season Container  | addressable                      |

## 1. Core Events (specified in v0.1)

### 1.1 Kind `30210`: Prediction Contest

**Replaceability:** addressable (NIP-01 §"Kinds") — `(kind, pubkey, d-tag)`
tuple is unique on conformant relays. Older versions MAY be discarded.

**`d` tag value:** a stable contest identifier chosen by the creator,
typically a UUIDv4. This identifier remains constant across contest updates
(name change, rule amendment, status transition).

**Content:** JSON document with non-tag-indexed metadata.

```jsonc
{
  "kind": 30210,
  "pubkey": "<creator_pubkey_hex>",
  "created_at": 1747094400,
  "content": "{\"name\":\"WM 2026 Tippspiel\",\"description\":\"...\",\"prize_distribution\":{\"first\":50,\"second\":30,\"third\":10,\"platform_fee\":10},\"rules\":{\"exact_score\":3,\"correct_tendency\":1,\"penalty_bonus\":1},\"logo_url\":\"https://...\"}",
  "tags": [
    ["d",                  "<game_id_uuid>"],
    ["sport_type",         "football"],
    ["tournament",         "wm2026"],
    ["match_format",       "groups+knockout"],
    ["entry_fee",          "2500"],
    ["entry_fee_currency", "sat"],
    ["max_players",        "100"],
    ["start_date",         "1749672000"],
    ["end_date",           "1752868800"],
    ["cashu_mint",         "https://mint.example.com"],
    ["status",             "open"],
    ["t",                  "kickstr"]
  ],
  "sig": "..."
}
```

**Required tags:**

- `d` — stable game id (UUIDv4 RECOMMENDED).
- `sport_type` — free-form lowercase identifier
  (`football`, `basketball`, `chess`, `f1`, `esports_lol`, `esports_cs`,
  `tennis`, `darts`, `boxing`, `election`, …).
- `start_date`, `end_date` — Unix seconds.
- `status` — one of `open` (joinable), `active` (running, no new joins),
  `closed` (finished), `cancelled`.

**Optional tags:**

- `tournament` — sport-specific identifier (`wm2026`, `nba_2026_finals`,
  `lol_worlds_2026`).
- `match_format` — `knockout` / `league` / `groups+knockout` /
  `round_robin` / `season`.
- `entry_fee` + `entry_fee_currency` — fee amount and unit. `currency`
  defaults to `sat`.
- `max_players` — soft cap.
- `cashu_mint` — recommended mint URL when entry-fee uses Cashu.
- `t` — at minimum `["t", "kickstr"]` for ecosystem discovery. Additional
  topic tags allowed.

**Special cases:** Rule changes during a running contest are handled by
re-publishing this event under the same `d` value with an updated
`content.rules`. By NIP-33 the new event replaces the old. Clients that
need an audit trail of rule changes can subscribe to all versions before
they are replaced or rely on the v0.2 `30213+`-layer audit kinds.

### 1.2 Kind `30211`: Prediction

**Replaceability:** parameterized-replaceable. Per `(pubkey, kind, d-tag)`
only the latest event survives on a conformant relay.

**`d` tag value:** the `match_id` (the scheduled match this prediction
covers). A user's later prediction for the same match overwrites the
earlier one — this is the desired UX, "users can change their tip until
kick-off".

```jsonc
{
  "kind": 30211,
  "pubkey": "<user_pubkey_hex>",
  "created_at": 1747094400,
  "content": "{\"home_score\":2,\"away_score\":1,\"notes\":\"Mbappé wird Top-Scorer\"}",
  "tags": [
    ["d",          "<match_id>"],
    ["e",          "<game_id>"],
    ["match",      "<match_id>"],
    ["sport_type", "football"],
    ["outcome",    "home_win"]
  ],
  "sig": "..."
}
```

**Required tags:**

- `d` — `match_id`.
- `e` — `game_id` (the `d` value of the parent `kind:30210` event).
- `match` — duplicates `d` for tag-filter query convenience (`#match`).
- `sport_type` — duplicated from parent contest for cross-contest queries.

**Required content fields:**

- Sport-specific outcome serialization. Football uses
  `home_score`/`away_score` integers. Chess uses
  `{"result":"1-0"|"0-1"|"1/2"}`. Esports uses
  `{"map_winners":[...]}`. The content SHOULD be parseable
  by a sport-specific deserializer; the tag-level `outcome` is OPTIONAL
  but RECOMMENDED for quick filtering.

**Bracket-style predictions:** A user MAY publish a single bracket-wide
prediction by using `d = "<game_id>:bracket"` (a non-match-id `d`-value
that the creator's rules opt into) and a content schema describing the
full tournament tree. This is a content-level convention; no separate
kind is allocated.

### 1.3 Kind `30212`: Match Result

**Replaceability:** parameterized-replaceable. `d` = `match_id`.

```jsonc
{
  "kind": 30212,
  "pubkey": "<oracle_pubkey_hex>",
  "created_at": 1747180800,
  "content": "{\"home_score\":2,\"away_score\":1,\"half_time\":{\"home\":1,\"away\":0},\"duration\":\"REGULAR\",\"winner\":\"HOME\"}",
  "tags": [
    ["d",          "<match_id>"],
    ["e",          "<game_id>"],
    ["match",      "<match_id>"],
    ["sport_type", "football"],
    ["status",     "finished"],
    ["source",     "football-data.org"]
  ],
  "sig": "..."
}
```

**Required content fields:**

- Sport-specific full result. Football example includes `duration` so
  scoring engines can apply penalty-shootout-aware tendency rules
  (a `PENALTY_SHOOTOUT` winner is "draw after regular time" — sport-rule
  detail).
- `status` tag — `finished` / `cancelled` / `postponed` / `awarded`.
- `source` tag — provenance string (free-form). For multi-oracle setups
  see Kind `30216` below.

**Match cancellation:** A cancelled match is signalled by publishing
this event with `status=cancelled` and a content payload that documents
the reason. Predictions tied to the cancelled `match_id` MUST be excluded
from point totals; refund flow is implementation-defined.

### 1.4 Kind `30213`: Match Fixture

**Replaceability:** parameterized-replaceable. `d` = `match_id`.

Canonical schedule entry for a single match, published by an **oracle**
rather than a user or contest creator. Provides a single source of truth
for the scheduled time, teams, competition, and stage. Many `30210`
contests may reference the same fixtures; stage transitions
(group → knockout) republish the same `d` with an updated `stage` tag.

```jsonc
{
  "kind": 30213,
  "pubkey": "<oracle_pubkey_hex>",
  "created_at": 1747094400,
  "content": "{\"home\":\"GER\",\"away\":\"FRA\",\"venue\":\"Allianz Arena\",\"group\":\"A\"}",
  "tags": [
    ["d",            "<match_id>"],
    ["competition",  "wm2026"],
    ["stage",        "GROUP_STAGE"],
    ["starts",       "1812135600"],
    ["sport_type",   "football"],
    ["t",            "kickstr"]
  ],
  "sig": "..."
}
```

**Required tags:**

- `d` — `match_id`, the canonical identifier for this fixture.
- `competition` — tournament identifier; matches the `tournament` tag on
  `30210` contests that consume these fixtures (e.g., `wm2026`).
- `starts` — kick-off / start time, Unix seconds.
- `sport_type` — discriminator for content parsing.

**Optional tags:**

- `stage` — round/stage within the competition. Recommended values for
  football: `GROUP_STAGE`, `LAST_32`, `LAST_16`, `QUARTER_FINALS`,
  `SEMI_FINALS`, `THIRD_PLACE`, `FINAL`. Sport-agnostic placeholders for
  league formats: `REGULAR_SEASON`, `PLAYOFFS`.

**Required content fields:**

- `home`, `away` — participant identifiers (team codes, player names,
  whatever the sport uses).

**Optional content fields:**

- `venue`, `group`, plus arbitrary sport-specific metadata (referee,
  weather, broadcast info, …).

**Trust model:** A single oracle signs the fixture; clients trust by
known-pubkey allowlist or by waiting for `K-of-N` matching `30216`
attestations (see §2). Multiple oracles MAY publish fixtures for the
same `match_id` from different pubkeys without collision (different
`(pubkey, kind, d)` tuples). The consuming contest declares which oracle(s)
it trusts in its rules content.

## 2. Extension Events (reserved `30214`–`30219`, v0.2)

Reserved for future versions. Implementations MUST NOT use these kinds
outside this NIP's scope. The current planned semantics follow; final
schemas SHALL be specified in `v0.2` of this document before publication
of any production-shipping implementation that uses them.

### 2.1 `30214` — Roster Entry

Proof of contest participation. Carries the user's join-time, optional
Cashu burn-proof reference for the entry fee, and signature by the joining
user. `d` = `<game_id>:<user_pubkey>`. Lets independent clients verify
"who paid to join Contest X" without trusting any single database.

### 2.2 `30215` — Leaderboard Snapshot

Cached point standings, addressable per contest + round. Saves clients from
recomputing the full point-sum across all `30211`/`30212` pairs.
`d` = `<game_id>:round:<N>` where `N` is the matchday or round number.
Schema includes per-user rank, points, and tie-breaker fields.

### 2.3 `30216` — Oracle Attestation

Independent third-party attestation of a match outcome — complementary
to the contest's primary `30212` result. Allows trust-minimization: if `K`
out of `N` oracles attest to the same outcome, clients MAY treat that
outcome as confirmed without trusting any single oracle.
`d` = `<oracle_pubkey>:<match_id>`. The attestation MUST reference the
`30212` event (`e` tag).

### 2.4 `30217` — Payout Receipt

Proof of prize distribution. Published by the contest's payment processor
(usually the creator's signer). Carries the recipient `p` tag, amount,
currency, and payment-instrument identifier
(Cashu token id / Lightning payment hash / on-chain txid).
`d` = `<game_id>:<recipient_pubkey>`.

### 2.5 `30218` — Dispute

User-raised challenge to a `30212` result, `30216` attestation, or
`30217` payout. Carries a reason string, optional URL evidence list, and
references the disputed event. Does **not** auto-resolve — drives a UI
prompt to the contest creator/community.
`d` = `<disputed_event_id>:<disputer_pubkey>`.

### 2.6 `30219` — League / Season Container

Multi-contest container. Groups N `30210` contests into a season (e.g.,
"Bundesliga 2026 Season" → 34 weekly matchday-games). Carries an
aggregated season-leaderboard scoring rule that combines per-contest
standings into a season ranking. `d` = `<season_id_uuid>`.

## 3. Lifecycle Example (football game)

```
T+0   Creator publishes 30210 Contest            (d = <game_uuid>)
T+0   Creator publishes 30214 own Roster      (auto-join as participant)
T+1d  Alice publishes 30214 Roster            (pays entry fee)
T+1d  Bob publishes 30214 Roster
T+2d  Oracle publishes 30213 Fixtures (×104 matches for WM 2026)
T+10d Alice publishes 30211 Prediction        (d = match_id_GER_FRA)
T+10d Bob publishes 30211 Prediction          (d = match_id_GER_FRA)
T+11d Alice updates 30211 Prediction          (same d, replaces previous tip)
T+12d Match plays
T+12d Oracle publishes 30212 Result           (d = match_id_GER_FRA)
T+12d Oracle publishes 30216 Attestation      (independent confirmation)
T+12d Creator publishes 30215 Leaderboard     (d = <game_uuid>:round:1)
…     repeat for each match
T+38d Final match settled, season concluded
T+38d Creator publishes 30217 Payout          (per winner)
```

## 4. Implementation Guidance

### 4.1 NIP-33 Replacement Semantics

Per NIP-01, a missing `d` tag on a `30000–39999` kind is **equivalent to
`d=""`**. Implementations MUST handle this — events without an explicit
`d` tag from the same `(pubkey, kind)` collide under the empty-string key.

### 4.2 Sport-Specific Content

The `sport_type` tag is the discriminator for parsing event `content`.
Implementations parsing predictions/results for an unknown sport SHOULD
gracefully degrade (display raw JSON) rather than reject.

### 4.3 Oracle Trust Model

A single `30212` event carries the trust of its `pubkey`. To raise the
trust floor:

- The `30210` contest MAY specify a list of expected oracle pubkeys in its
  `rules` content.
- Clients MAY treat a result as "confirmed" only when `K` independent
  `30216` attestations agree.
- Disputes (`30218`) provide a community-driven escalation path.

### 4.4 Backward Compatibility

Implementations MUST treat unknown tags as opaque and SHOULD NOT fail
parsing on unrecognized tag values. New tag types added in later
revisions of this NIP will follow the same OPTIONAL/RECOMMENDED policy.

### 4.5 Privacy

Predictions are public signed events — they leak the user's preferences
and behavioral patterns. Implementations that handle sensitive
prediction contexts (regulatory environments, employer pools) SHOULD
warn users; an encrypted-prediction variant is out of scope for v0.1
but is a candidate for a future revision (likely a content-level
convention rather than a new kind, to preserve the contiguous block).

### 4.6 Cross-Posting to Public Relays

Implementations SHOULD broadcast all event kinds to public relays in
addition to any local relay, so that participants using independent
clients can view contest state. Hub-and-spoke architectures (local-relay
first, public-relay async) are RECOMMENDED for latency.

## 5. Reference Implementations

The canonical list of implementations is maintained in
[`IMPLEMENTATIONS.md`](IMPLEMENTATIONS.md) of this repository.

At the time of writing:

- [**Kickstr**](https://github.com/razue/kickstr) — Elixir/Phoenix,
  Cashu-backed, implements kinds `30210/30211/30212/30213` in production.
  Live at https://kickstr.einundzwanzig.dev. Reference modules:
  - `lib/kickstr/games.ex` — Prediction Contest (`30210`)
  - `lib/kickstr/games/prediction.ex` — Prediction (`30211`)
  - `lib/kickstr/games/result.ex` — Match Result (`30212`)
  - `lib/kickstr/games/fixture.ex` — Match Fixture (`30213`)
  - `lib/kickstr/nostr.ex` — `publish_*` convenience functions
  - `lib/kickstr/nostr/filter.ex` — NIP-conformant subscription filters

A second independent reference implementation is actively being sought —
contributions welcome via PR or GitHub Issue.

## 6. Relation to Other NIPs

| NIP | Relation                                                              |
|-----|-----------------------------------------------------------------------|
| NIP-01 | Used: event format, `d`-tag semantics, kind ranges                 |
| NIP-15 | Independent: marketplace is orthogonal (goods vs. predictions)     |
| NIP-22 | Compatible: comments on a contest/prediction reuse generic kind `1111` |
| NIP-33 | Folded into NIP-01 as addressable-event semantics; this NIP relies on it |
| NIP-52 | Independent: calendar is scheduled-event metadata, no prediction layer |
| NIP-53 | Independent: live activities cover streaming, not prediction       |
| NIP-56 | Compatible: dispute (`30218`) is domain-specific; abuse reports stay on `kind:1984` |
| NIP-57 | Compatible: prize payouts MAY use zap receipts referenced from `30217` |
| NIP-58 | Compatible: contest achievements MAY be granted as standard badges    |
| NIP-60/61 | Compatible: Cashu token references in `30214`/`30217`           |
| NIP-88 (Polls) | Independent: single-question voting vs. multi-round contests   |
| NIP-88 (DLCs, draft) | Complementary: DLC oracle attestations MAY be referenced from `30216` |

## 7. Open Questions (v0.1 → v0.2 roadmap)

1. **Encrypted predictions** — should `30211` support optional NIP-44
   payload encryption so predictions stay private until oracle settles?
   Use cases: employer pools, gambling-restricted jurisdictions.
2. **Cross-contest leaderboards** — does `30219` League fully cover
   season-aggregation, or do we need a separate per-user career-stats kind?
3. **Match-fixture multi-source** — v0.1 allows multiple oracles to publish
   `30213` for the same `match_id` from distinct `pubkey`s; the consumer
   resolves trust via the parent `30210` contest's oracle allowlist. Open:
   should there be a recommended chain marker (`e`-tag referencing a
   "preferred" sibling fixture) to declare canonical lineage when oracles
   disagree, or is content-level inspection sufficient?
4. **Dispute resolution protocol** — `30218` raises a flag; should there
   be a corresponding `30218`-like "resolution" event that the creator
   publishes to close a dispute, or is content-update on the disputed
   event sufficient?

## Changelog

- **0.1.0 (2026-05-15)** — Initial draft. Specifies core kinds
  `30210/30211/30212/30213` (in production reference implementation) and
  reserves the extension block `30214–30219`.
