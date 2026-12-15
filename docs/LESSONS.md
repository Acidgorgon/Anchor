# Lessons from real integrations

What we learned putting Anchor into Acid's own games: a football manager sim, a football match game and a
ski racing game. It is for anyone moving a live game onto Anchor or working on Anchor itself. Dates are
when the lesson was learned.

Anchor is the saving member of the Harbor family: [Current](https://acidgorgon.github.io/Current/)
(networking), [Ripple](https://acidgorgon.github.io/Ripple/) (state sync), Anchor (saving),
[Tide](https://acidgorgon.github.io/Tide/) (motion) and [Lighthouse](https://acidgorgon.github.io/Lighthouse/)
(profiling).

## 1. Design rules for the library

- **Data safety first.** Acid's order of asks: keep ProfileStore's session locking, load every existing
  ProfileStore save unchanged, then performance, then features (2026-11-16).
- **Very easy syntax.** Three lines for a normal game (`Anchor.new`, `Bind`, `Update`). Studio test modes
  are options on `Anchor.new`, not extra modules (see [Studio test options](./guide/studio-testing.md)).
- **Stock-compatible by default.** The default `Compat` format and the lock protocol match stock
  ProfileStore, so stock servers and Anchor servers can share keys during a rollout. Anything that breaks
  that (the `Compact` format) is opt-in and must make old servers fail loudly, never wipe (see
  [Save formats](./guide/save-formats.md)).
- **Wrap, never replace, `profile.Data`.** Ripple wraps the same plain table in place; Anchor never swaps
  it out. Trade patches apply through Ripple states with `{ Live = ... }` so clients see them (agreed with
  Ripple 2026-11-16; see [Using with Ripple](./guide/ripple.md)).
- **Dupe-proof trades.** A player leaving mid-trade must never cause a rollback or a dupe (Acid's ask).
- **Made with Claude notice.** README and docs home keep the short notice: "**Made with Claude.** Most of
  Anchor was written with [Claude](https://claude.ai), Anthropic's AI, to speed up my own Roblox workflow.
  Issues and pull requests are welcome." README: a `> [!NOTE]` alert after the intro. Docs home: a
  `::: tip Made with Claude` block right after the frontmatter. Every Harbor library and every docs rebuild
  keeps it (Acid 2026-11-16).
- **License.** Apache-2.0, because the core is a port of ProfileStore (Apache-2.0). Keep `NOTICE`.

## 2. Decisions and why

### Trades: two-phase escrow, not forward redo

The first design wrote a durable intent on player A, then applied the patch to B and redid it on failure.
Review broke it: B could spend the items while the trade was still in flight. The shipped design is a
two-phase escrow with one decision key per trade in the `AnchorTx` store (see [Trades](./guide/trades.md))
(2026-11-16). Any change to trades needs the same kind of adversarial review: "what if this player leaves,
or spends, right now?"

### Compact is opt-in, per game

`Compact` made a large football-manager-shaped save 112 KB -> 39 KB, but costs about 2.3 ms of Luau per
save, and stock servers cannot read it. The football manager sim shipped on `Compat`; switching a live
game to `Compact` is the owner's explicit call, never a default.

## 3. Integration lessons

### Match the existing keys exactly

Existing games rarely use Anchor's default key prefix. The football manager sim used `PLAYER_<UserId>`;
set `KeyPrefix = "PLAYER_"` (or `Bind({ Key = fn })`) and the same store names before the first test,
or every player loads a fresh template. Check store names too: that game used one store name live and
another in Studio.

### Order: Current, then Ripple, then Anchor

In the football manager sim the three libraries went in in that order, lowest risk first, each with its
own test. Anchor came last because a bad save is the hardest thing to undo (2026-11-16).

### Start under the old service, Studio only

The football match game first put Anchor **under** its existing data service and only in Studio (a switch
like `AnchorOutsideStudio = false`). Game code did not change; only the storage underneath did. Turn it on
outside Studio only after a clean test, and only with the owner's word.

### Know when you touch real saves

- In Studio, use `Mock = true` (or the game's own mock store). Check what your game's data script really
  does in Studio before you claim "Studio uses the test store": one game picked its mock with
  `RunService:IsStudio()`, so Studio never touched real data.
- A **published** test place in the same universe reads and writes the **real** saves. Decide that on
  purpose before a playtest.
- Places that share saves (a menu place and a match place) must move to Anchor together, or at least both
  stay on `Compat`. The football match game held Anchor back for this reason.

### Data outside the profile

Leaderboards (OrderedDataStores) and side stores (career stats, formations, event data) are raw DataStores,
not profiles. Anchor does not cover them. List them before migrating so nobody assumes they are now
session-locked.

### Testing the lock hand-off

A stock server and an Anchor server in one Studio session load the same key with the same JobId, so the
live hand-off between them cannot be tested in Studio. Test it offline with the mock (two servers with
different ids), as the test suite does.

### Turn it on behind a switch

Each Harbor game put Anchor behind a switch (for example `LibsConfig.Anchor`, plus `AnchorFormat =
"Compat"`). All switches off must equal the live game exactly. To undo, set the switch back to false.

## 4. Open issues

- Save cost has only been measured in Luau. Roblox's C++ JSON encode of the save was not measured in Studio
  yet, so the real per-save numbers for `Compat` vs `Compact` are still open.
- The real save size of a big live profile has not been measured; the 112 KB figure is a benchmark profile
  shaped like the football manager sim's, not a live save.
