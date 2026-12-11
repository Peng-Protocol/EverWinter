# ❄️ EVERWINTER

**EverWinter** is a browser-based trading suite for Bybit USDT Perpetuals executing the **Winter-Chaser** strategy. See the [Strategy Guide](StrategyBook.md) for trading logic and rationale.

---

## Files

| File | Purpose |
|---|---|
| `PseudoWinter.html` | Shorts-only simulation bot |
| `PseudoChaser.html` | Longs-only simulation bot |
| `PsychoWinter.html` | Shorts-only reactive approach standalone bot |
| `PsychoChaser.html` | Longs-only reactive approach standalone bot |
| `ChartWinter.html` | Chart and market scan tool |
| `ProofWinter.html` | Checks a PseudoWinter positions export against Bybit's k-lines and charts each entry and exit |
| `plugins/modes/EverWinter.html` | Live trading plugin for PseudoWinter |
| `plugins/modes/SunChaser.html` | Live trading plugin for PseudoChaser |
| `plugins/strategies/Breakout.html` | Proactive entry plugin for both Pseudo bots |

---

## Setup

Open any `.html` file directly in a browser. No build step, no server, no installation. Alpine.js and Bootstrap 5 are loaded from CDN — an internet connection is required on first load (cached after that).

In many countries, Bybit Global is IP-Banned, so check if you can access the Bybit website before running the bot, if not, get a VPN. 

To trade proactively, run `PseudoChaser` (longs only) or `PseudoWinter` (shorts only) with `Breakout` loaded; the same file works on both bots. See `StrategyBook.md` and `PsychoHandbook` for details on the proactive and reactive trading setups, run `PsychoWinter` (shorts only) or `PsychoChaser` (longs only) for the reactive experience. 

**Plugins:** The plugin manager is at the bottom of the Config menu. Each plugin declares `targetBot` (`pseudowinter`, `pseudochaser` or `both`), and one built for the other bot opens with a yellow ⚠ warning on its card (logged once on load). A plugin that declares `both` (any case) or nothing never shows it. ([more](#general-details))

**Load order**: EverWinter / SunChaser first (if live), then **Breakout**. Breakout needs no other plugin.

---

## EverWinter / SunChaser (Live Trading Plugins)

EverWinter turns PseudoWinter into a live short-only Bybit bot; SunChaser does the same for PseudoChaser as long-only. Both sign requests with the stored `__ew_creds`/`__sc_creds` API key and place real orders — the topbar reads **Very Real Orders** once loaded, in place of the base simulation's **No Real Orders**.

### Order Handling (Open / Close tabs)

The plugin's accordion has three tabs: **API** (credentials), **Open** and **Close**. 

**Limit** here means a limit priced through the last price by the **Limit offset** (default 0.1%), so it normally fills like a taker; a negative offset makes it passive. **Market** sends a market order (IOC for entries, reduce-only IOC for closes), and a **try** is one limit order, cancelled and repriced off a fresh last price if it doesn't fill. ([more](#general-details))

**Open and Close tabs** (the Close tab applies to every bot-initiated close: manual, runtime, bail sweeps and the post-bail re-check; exchange-native TP/SL closes are filled by the exchange and aren't affected)

| Setting | Open tab | Close tab |
|---|---|---|
| **Order type** (`ewOpenType`/`scOpenType`, `micCloseType`; default Limit) | Limit or Market entry. | Limit or Market (reduce-only) close. |
| **Limit offset** (`micOpenOffsetPct`/`micCloseOffsetPct`, default 0.1) | Distance through last price, in %. | Same. |
| **Limit tries** (`micOpenTries`/`micCloseTries`) | Default **1** (1–20): limit attempts before the fallback, or giving up. | Default **10** (1–100): reduce-only limit attempts before the fallback. |
| **Fall back to market** (`micOpenFallback`/`micCloseFallback`, default **on**) | After the limit tries go unfilled, send one market order. Off: give up and put the symbol on cooldown. | After the limit tries go unfilled, close with a reduce-only market order, repeated until flat. Off: keeps repricing the limit until the position is flat; a close never gives up. |
| **Fill timeout per try** (`micFillTimeoutMs`, default 10 s) | How long each limit try waits for a fill before it's cancelled. | n/a |
| **Cooldown after failed open** (`micFillCooldownMs`, default 15 min) | How long a symbol is skipped after an entry that placed an order but never filled. A rejected order doesn't trigger it. | n/a |
| **Reprice interval** (`micCloseRetryMs`, default 10 s) | n/a | Time between close tries. After the fallback, market closes repeat at most every 4 s. |

With the defaults, an entry that doesn't fill on its first limit goes to market, and a close that hasn't filled after ten limit tries (about 100 s) goes to market.

---

## Main Config

Changes take effect immediately and are persisted to localStorage automatically.

| Setting | What it does |
|---|---|
| **Scan Interval** (`scanMins`) | How often (minutes) the bot runs a full market scan. Controls both entry frequency and the scan bar in the UI. Can be changed while the bot is running (PseudoWinter/PseudoChaser): the interval is frozen when each cycle starts, so an edit applies from the next cycle and never fires or shifts the current one. |
| **Max Positions** (`maxPos`) | Maximum simultaneously open positions. No new entries open once this is reached. Breakout also cancels its pending bundles and single conds. and stops placing them ([Max positions](#max-positions)). |
| **Max Cond. Orders** (`maxCond`, default 30) | Maximum pending conditional-limit entries ([Conditional Orders](#conditional-orders)). Counted separately from **Max Positions**; no new cond. order is accepted once it is reached. |
| **Compact View Columns** (`compactCols`, default **2**, 1 to 6) | How many columns open positions and cond. cards use in the [compact view](#compact-view). |
| **Leverage** (`leverage`) | Position leverage. Affects order size and TP/SL prices. |
| **Min Notional** (`minNotional`) | Base margin per position in USDT. Actual order size = minNotional × leverage. |
| **Entry TP** (`entryTpRoi`, default 50%) | Take-profit ROI % target. In DCA Mode this is also the base the per-stage TP ladder scales down from (entry TP ÷ (stage+1), min 3%). |
| **Binary Mode** (`binaryModeEnabled`) | On: every position gets a take-profit and a stop-loss at entry and no DCA adds (`binaryTpPct`/`binarySlPct`, both default 50%). Off: multi-stage DCA, with add orders triggering below entry (PseudoChaser) or above it (PseudoWinter) each with a lower TP ROI target, and a stop-loss (`dcaSlPct`, default 16%) that only arms once every first-wind DCA stage has filled. The DCA controls need the `dca-long`/`dca-short` plugin (`plugins/modes/`), while the binary and DCA logic is in the base bot either way. |
| **DCA Stages** (`dcaStages`, default 1) | Number of DCA add orders (1–6 in the plugin slider), each with its own trigger slider (`dcaAddPct1` to `dcaAddPct6`, defaults 3 / 6 / 12 / 18 / 24 / 30) set as % below entry for PseudoChaser or above entry for PseudoWinter, only the selected stages' sliders appearing. Triggers always increase by stage: lowering one stops at the previous stage's trigger, and raising one pushes the later stages up. Configs saved before per-stage triggers are migrated on load/import so they keep the same trigger prices. |
| **DCA Add Notional** (`addNotional`) | Margin (USDT) added per DCA stage — separate from **Min Notional**, which only sizes the initial entry. |
| **Drawdown Throttle** (`drawdownThrottleEnabled`) | Halts new entries for `drawdownHaltHours` (default 12h, free-entry field with no upper bound) when the rolling 6h realized PnL falls below a loss threshold. The Halt tab shows the live 6h rolling PnL. Its **Clear 6hr Record** button (with confirmation) zeroes that window manually, whether or not a halt is active. |
| **Drawdown Factor** (`drawdownThrottleFactor`) | Loss threshold as a multiple of entry margin. At 0.5× with $1 margin, $0.50 of rolling losses triggers the halt. |
| **Bail on Trigger** (`drawdownBailEnabled`, default on) | When on, triggering the Drawdown Throttle halt also immediately cancels every pending cond. order and closes every open position at market (`bailAll()`) — the same sweep the manual **Bail All Positions & Cond. Orders** button runs, and what the **BAIL** trade-card badge marks. |
| **Gains Lock** (`gainsLockEnabled`) | Halts new entries for 12 hours once rolling 6h profit hits a target. Banks a winning streak before it reverses. Same 6h rolling PnL readout and **Clear 6hr Record** button as Drawdown Throttle, shown in its own section of the Halt tab. |
| **Gains Factor** (`gainsLockFactor`) | Profit target as a multiple of entry margin. Same scale as Drawdown Factor. |
| **Manual Halt** | Button (Halt tab) that blocks all new position entry indefinitely until manually lifted. Independent of Drawdown Throttle and Gains Lock — overrides both and doesn't stack with either. |
| **Ticker Cooldown** (`bulkTickerCooldownHours`) | How long the bot reuses a cached bulk ticker fetch before hitting the API again (default 12h). The bulk list only says which symbols exist. |
| **Keep Old Records** (`keepOldRecords`, default **on**) | Keeps closed trade cards until they are older than **Keep For**, instead of capping them at 50; off keeps only the newest 50 ([Closed trade storage](#closed-trade-storage)). |
| **Keep For** (`keepRecordDays`, default **7**, 1 to 90) | Shown with Keep Old Records on: how many days a closed trade card is kept before it folds into the roll-up card. |
| **Whiplash Audit** (`whiplashEnabled`) | When on, the position watcher fetches 1-minute klines near TP and near SL to confirm whether price spiked through either between watcher cycles. The SL audit (PseudoWinter 1.6.8 / PseudoChaser 1.6.9) uses the same proximity rule and 5-minute delay as the TP audit, with its own `_whiplashSlScheduled` flag, and closes at the SL price if a candle high (Winter) or low (Chaser) reached it. It aborts if the SL moved or cleared before the check ran. |
| **Whiplash Proximity** (`whiplashProximityPct`) | How close (%) to the TP or SL price triggers the kline audit. One setting drives both, and it also drives the cond. order audit against target and worst case. |
| **Max Gap Audit** (`gapMaxHours`, default **48**, 1 to 48) | The longest gap the [gap audit](#gap-audit) replays, for positions and sim cond. orders; a longer gap is capped to its last N hours and the audit logs that it was capped. PseudoWinter 1.7.0 / PseudoChaser 1.7.1. |
| **Runtime Limit** (`runtimeHours`) | Maximum position age. Forces a close at the deadline if TP hasn't been hit. |
| **Symbol Banlist** (`banlistEnabled`) | When on, symbols on the ban list are excluded from all scans. Entries expire after 7 days. |
| **Position Price Feed** (`restPollEnabled`) | When on, replaces the WebSocket price stream for open positions with periodic REST calls (use it if the WS feed returns stale prices), and exactly one source runs at a time. Pseudo bots default to on and Psycho bots to off. ([more](#general-details)) |
| **Price Poll Interval** (`restPollBaseSec`) | Base polling interval in seconds for REST mode. The interval doubles automatically when price moves less than 0.1% between ticks and resets to base on any meaningful move. Live cond. orders use the same backoff. |
| **Dispatch Every** (`schedIntervalMs`) | Minimum gap (ms, default 150) between successive background fetches dispatched from the scheduling queue. Lower = faster background data turnover, at the cost of more simultaneous requests. |
| **Max Concurrent** (`schedMaxConcurrent`) | Hard cap (default 4) on background fetches in flight at once, regardless of how many subsystems have work queued. |
| **Slice Budget** (`schedSliceMs`) | How long (ms, default 8, 2–30) a scan stage runs before handing the browser back; a hidden tab uses 40 ms. Lower = smoother page, slightly slower scans. |
| **Follow Partner Bot** (`lfFollowPartner`) | When on, this bot stops fetching bulk tickers itself and uses the bulk list the partner hands over, and it won't open a position on a ticker the leader already holds. The partner needs no toggle: it acts as leader while its heartbeat is fresh (newer than 2× **Scan Interval**), and this bot resumes scanning on its own if it goes stale. ([more](#general-details)) |
| **Config Lock** (`cfgLocked`) | Locks all config controls to prevent accidental changes. On PseudoWinter/PseudoChaser it starts locked when the bot starts (and on page load) but can be unlocked at any time, including while the bot is running; this covers every config control, including Scan Interval, Leverage, Notional, Max Positions, Force Close Runtime and Binary TP/SL, and the plugin tabs follow the same lock. On EverWinter/SunChaser it still engages automatically while the bot is running, and it also locks the Open and Close tab controls (the tabs themselves stay navigable). |

---

## Stats Menu

The stats panel shows session-level metrics since the page was last loaded or state was cleared.

| Stat | Meaning |
|---|---|
| **Session PnL** | Cumulative realized PnL from all closed trades this session. |
| **Win / Loss** | Count of profitable vs. losing closed trades. |
| **Win Skew** | Share of total PnL magnitude (all closed trades, cumulative) that came from wins — sum of winning PnL ÷ (sum of winning PnL + sum of losing PnL). Weighted by trade size, not just a count of wins vs. losses. |
| **Avg PnL** | Mean realized PnL per closed trade. |
| **Open uPnL** | Unrealized PnL across all currently open positions. |
| **Positions** | Count of open positions. |
| **Last Scan** | Timestamp of the most recent scan cycle. |
| **Persistence** | "Active" (live in-memory position count) vs. "Stored" (confirmed saved to localStorage). These should always match. |

**Persistence mismatch**: shown in red with a warning banner. It means a save failed or was overwritten, and usually clears on its own within a few seconds as the bot retries automatically. If it doesn't:
- Check the activity log for `[PST]`/`[PERSIST]` entries.
- Close any duplicate tabs of the same bot — a second tab can overwrite the first tab's saves with its own stale position count.

**Storage usage** (dropdown below Persistence, requires `plugins/analytics/Meters`): breaks this bot's localStorage footprint down to one row per data type, including genuinely shared cross-bot keys but never the partner's private state. Oversized rows show in red with a **✕** to clear that bucket (with confirmation), and **Export** downloads the breakdown as a text file. The cross-bot corridor shows as one row of in-flight packets (normally empty), and plugin sources and plugin data (see Plugin data storage) show as IndexedDB rows that sit outside the localStorage quota and aren't part of the total.

**Power usage** (dropdown below Storage usage): a rolling average and peak of how many milliseconds the app spends reacting each second. A rising figure usually means a plugin panel left open somewhere is doing more work than it needs to — closing analytics panels you're not actively watching brings it back down.

### Actions Dropdown

- **Export** — Downloads current bot state (config, positions, closed trades, ban list) as a `.json` file. Breakout's state (`boRedo`, `boClosedMark`, `boGray`, `boWhite`, plus its `boEnabled`, `boTop`, `boBottom`, `boGroups`, `boInd`, `boMirTop`, `boMirBottom`, `boInvTop`, `boInvBottom`, `boInvDef`, `boScanN`, `boValidH`, `boMaxRetry`, `boMaxBundles` and `boLifeMins` settings; pending bundles and single conds. are in `condOrders`) sits in the config and travels with it.
- **Import** — Restores state from a previously exported `.json` file: config fields merge field by field and positions are replaced wholesale. A 5s debounce prevents accidental double-imports, and config keys that no longer belong to a loaded feature are dropped. ([more](#general-details))
- **Clear Closed Trades** — Wipes the closed trades list (the cards in IndexedDB too), resets session stats, and clears the 6hr drawdown/gains-lock rolling PnL windows. Open positions are unaffected.
- **Clear All** — Full reset. All positions, trades, stats, and config are wiped (config reverts to defaults).
- **Bail All Positions & Cond. Orders** — Cancels every pending cond. order, then closes every open position at the mark price (the **BAIL** badge). Shown whenever a position or a cond. order exists, so pending cond. orders can be bailed with no position open.

### Activity Log

Timestamped entries for every significant bot event. Color coding:

- **White** — informational (scan results, entries, closes)
- **Yellow** — warnings (halts engaged, API retries)
- **Red** — errors (API failures, plugin conflicts)

Common prefixes: `[MHL]` manual halt · `[DWN]` drawdown throttle · `[GLK]` gains lock · `[PST]` (PseudoWinter) / `[PERSIST]` (PseudoChaser) save failures or recovered positions · `[BO]` Breakout events · `[CND]` cond. order events · `[SHR]` cross-bot corridor handovers and failed shares · `[AUD]` audio keepalive ([details](#audio-keepalive)).

Bulk operations (Bail, scan entry bursts) are rolled up: `_logBatchBegin()` / `_logBatchEnd(label)` buffer per-event messages into one entry. Errors always log immediately. `log(m, type, live)` takes an optional third argument; `live = true` bypasses the buffer, so live close/entry retry lines (repricing, market fallback, per-try failures, fill timeout) show as they happen instead of after the whole roll-up finishes.

The log keeps the latest 300 entries in memory and in localStorage, dropping the oldest first. Each entry has a local `HH:MM:SS` string (`t`), which is what the UI shows, and an epoch-millisecond timestamp (`ts`). `ts` lets you match a log export to position and config exports, which are timestamped in UTC epoch; `t` alone can't be tied to a date or time zone.

---

## Trades Menu

The trades panel shows a card for each closed trade, newest first, with a close-reason badge: **TP**, **SL**, **FORCE** (runtime limit), **BAIL** (drawdown throttle bail), or a plugin's own label. The simulation bots also show estimated fees on each card, and Net PnL, win/loss and the drawdown and gains windows are net of them. ([more](#general-details))

**Roll-up card**: closed trades older than **Keep For** (7 days by default) are compacted into a single roll-up card showing their net PnL, trade count, and the date range they cover; with **Keep Old Records** off, everything past the newest 50 is compacted instead. The roll-up is not a trade — it is a historical summary. In the PnL chart, the roll-up's net value acts as a baseline offset applied to every plotted point.

**PnL chart**: click the **PNL CHART** bar below the header to expand a cumulative PnL line chart, green when the net result is positive and red when negative. It only appears once at least 2 individual trades are closed. ([more](#general-details))

**CLEAR button**: removes all closed trades, resets session stats and clears the 6hr drawdown/gains-lock rolling PnL windows, after an inline "Sure? Yes / No" confirmation. ([more](#general-details))

---

## Compact View

A minimal market column for watching many positions at once (PseudoWinter 1.30.10 / PseudoChaser 1.26.10). Click the **Allocated** block in the market column's header to switch it on or off; the block shows no hover or cursor hint. The choice is saved in the bot's config (`compactView`, default off) and travels with an export.

- **Position tiles**: Open Positions become tiles styled like the cond. cards, laid out in **Compact View Columns** (`compactCols`, default 2, 1 to 6, set as a number field in the config panel). A tile shows the ticker, the side badge (▲ LONG / ▼ SHORT), the plugin and role badges and **uPnL** in its header, then a **TP** row and an **SL** row, each with the price, a thin bar and the **target ROI %** (move × leverage, as on the full card), and finally the time the position has been open. The bar fills as the mark moves from the entry toward the level, so it works the same for a long (PseudoChaser, TP above) and a short (PseudoWinter, TP below). The SL row reads `—` until a stop-loss is set (in DCA Mode, once every first-wind stage has filled). The left edge is green or red by the sign of uPnL, and a `CLOSING` or `RETRY CLOSE` badge still shows on a position that is closing. Everything else on the full card (entry, mark, leverage, margin, funding, the price ladder, the force-close countdown) is hidden.
- **Cond. section**: the [Cond. Orders](#conditional-orders) cards use the same **Compact View Columns** count.

---

## Conditional Orders

A plugin can enter through a conditional limit order instead of opening at once: `placeCondEntry({ candidate, target, worst, tag, bundle, kind })`, where `candidate` is what it would hand to `pseudoOpenShort`/`pseudoOpenLong`. Breakout enters this way only ([Edges](#edges), [The bundle](#the-bundle)). The order opens a position only when price reaches **target**, and is cancelled if price reaches **worst** first; both sit on opposite sides of the **entry** price, the last price when the order was made.

**Bundles**: orders on one ticker that pass the same `bundle` string form a bundle, which takes **one** cond. slot, shows as one card and acts as one-cancels-other (the first order to fill cancels the rest). Each order's `kind` (e.g. `top` / `bottom`) names its role in the bundle. Orders with no `bundle` behave as before: one slot and one card each, and only one per ticker.

Pending orders are listed under **Cond. Orders** in the market column, below Open Positions. A single order's card shows the ticker, side badge, plugin role badge and tag, then Entry, Target and Worst with a thin bar and the current price's distance from each; a bundle's card shows **BUNDLE · n** and the age, the shared Entry, then one row per order labelled by its `kind` (**TOP**, **BOTTOM**). **Max Cond. Orders** (default 30) counts slots (ten orders in five bundles use five), orders are saved with the bot's state and cancelled by **Bail All Positions & Cond. Orders**, and the fill is simulated on PseudoWinter/PseudoChaser but a real Bybit conditional limit order on EverWinter/SunChaser. ([more](#general-details))

---

## Breakout Plugin

Breakout is the proactive plugin: in each batch it picks tickers and puts a cond. entry on each, either at the ticker's average **top move**, or at its average **bottom move**, or both. Tops are derived from green candles (how far above their open they ran), while bottoms from red candles (how far below their open). This gives the plugin a sense of what the ticker is capable of doing and feeds realistic expectations for TP/SL. Unlike a regular entry, it waits for the ticker to reach the breakout price rather than entering immediately. Which tickers it picks is decided by one of two optional modes, [Groups](#groups) (tickers that move alike) or [Individuals](#individuals) (each ticker against its own recent candles), or by chance with both off. Breakout needs no other plugin (`plugins/strategies/Breakout.html`, settings `bo*`) but **Binary Mode must be on**. ([more](#breakout-details))

### Entry

Each scan, while a position slot is free, Breakout fills the free cond. slots: first the tickers [scheduled for another cond.](#retry), then fresh tickers that pass the [filters](#filters), taken from the [groups](#groups), from the correlated and mirrored tickers of [Individuals](#individuals), or at random with both off. A ticker holds **one** bundle or cond. at a time and takes one of the **Max bundles** (default 30) and one of the host's **Max Cond. Orders** slots, so the smaller free count wins. Per ticker the last 24 closed 1hr candles give the two moves and the order or bundle is placed at the fresh price; the bot's side only decides which way TP and SL point (PseudoChaser TP above, PseudoWinter TP below), so a Chaser buys the dip if a bottom order fills and strength if a top order fills.

### Edges

Two buttons, **Top** and **Bottom**, choose which orders a ticker gets. At least one stays on (clicking the only lit button does nothing).

| Edges on | What is placed |
|---|---|
| **Both** | The two-order [bundle](#the-bundle). |
| **One** | A single regular cond. order at that edge, with no bundle (tag `breakout`, kind `top` / `bottom`). Its worst case is **one** average move the *other* way: Top, price × (1 − bottom move); Bottom, price × (1 + top move). If the ticker gets there before the cond. fills, the host cancels it and the ticker is [scheduled for a retry](#retry). |

Defaults (`boTop` / `boBottom`): **PseudoChaser Top only, PseudoWinter Bottom only**. A saved choice is kept, and a bundle already standing keeps the edges it was made with.

### Groups

An optional entry filter: the **Groups** toggle (`boGroups`, default **on**; off = random tickers). On, a **scan** sorts a random sample of tickers into groups that move alike, and fresh entries come only from those groups (and, with [Inversion](#inversion) on, from their inverse sets).

- **The scan**: **Scan tickers** (default 100, 10 to 300) random eligible tickers get their last 24 closed 1hr candles, the [filters](#filters) run on them, and the rest are correlated. A ticker without all 24 of the same hours is skipped.
- **Similarity**: each ticker's 24 hourly moves (close against open) are correlated with every other ticker's (Pearson), **weighted by recency**: the candles are read in blocks of 4 hours and the newest block counts most (weights 6, 5, 4, 3, 2, 1 from the newest block to the oldest; `RECENT_W` and `RECENT_BLOCK` in the file), so the latest hours decide more than the hours a day ago. The weights cut the effective sample from 24 candles to about 19.
- **Grouping**: groups are a web, not a partition, so a ticker can be in several groups. The ticker with the most alike tickers (correlation of 50% or more) among those in no group yet is the **seed** and takes every ticker alike to it as a group, then the **50% rule** drops the worst fit one at a time while any member correlates under 50% with more than half of the other members (a dropped ticker in no other group later seeds its own group), repeating until every ticker is in a group. Then each ticker joins every group where it passes the same rule without pushing anyone already in the group out of it, a group wholly inside another is dropped, and a ticker that correlates with two separate clusters can still fuse them into one group.
- **Names**: groups of two or more are named in the order they form: Alpha, Beta, Gamma… Omega, then Alpha 2, Beta 2… A ticker in several groups is listed in each. A ticker that fits no group has no correlation (that takes two or more tickers), so it is not listed and is never entered (unless, with [Inversion](#inversion) on, it is in an inverse set).
- **Volume correlation**: how alike the members' volume changes are. The 24 hourly turnovers give 23 changes (the log of each hour over the one before), and a group's volume correlation is the average correlation of those changes over all its member pairs, weighted by recency like the price series. Groups are formed by price moves only.
- **Entry order**: each group of two or more is scored a third each for its size (against the largest group), its **strength** (average correlation, against the strongest; inverse correlation never counts) and its volume correlation (against the highest, a negative one counting as zero), size breaking ties. Entries come from the best group first, most strongly linked tickers first (a ticker's average correlation with the rest of its group), then the next group, and a ticker in several groups is entered once, from its best-ranked group. With no volume data the order falls back to size and strength, and retries still go first and ignore the groups.
- **Inverse sets**: for each group of two or more, the tickers that move *against* it as a whole (`con Alpha`): the members' standardised moves are added into one **combined move**, every ticker outside the group is correlated with it (recency-weighted like everything else), and a ticker joins the set when that correlation is **-50% or worse** (`CON_MAX`) **and** it is negative to **at least half** of the members, so one fluke member cannot carry it. A set takes **two or more** tickers (a single inverse ticker is not listed, up to 25 are kept, and a ticker can be in the inverse sets of several groups and in a group of its own), and the combined move amplifies weak links (5 members at 60%: a ticker averaging -45% to each member reads about -55%). The members of one set share an opponent, not a move (two tickers each -60% to a group are only about +36% to each other), so a set is not a correlation group and is not scored as one.
- **Validity**: **Validity hours** (default 4, 0 to 168) is how long a **sample** (one scan: its groups and inverse sets) is kept; 0 keeps only the newest, and at most 48 are held. A scan is taken on **every batch**, whatever the slots or limits, and joins the samples already held, and any older than Validity hours is expunged at the start of the next batch (a scan with fewer than two usable tickers adds none). Entries and the inverse table use **every sample still held**: the newest sample's order goes first, then each older sample's tickers not yet in the list, so a ticker enters once, under its newest sample (an older sample's age shows in the entry reason) and a set found an hour ago stays usable when the latest scan finds none.
- **Summaries**: under the live readout, **Positive** and **Inverse** each have a summary of the number of groups (or sets), the average tickers per group, the largest by name, the best correlation and the one favoured for entry. Positive covers the newest sample and Inverse every held sample. The favoured inverse set is the one of the best-ranked group that has one, and shows only with Inversion on.
- **Lists**: a chevron under each summary opens its list. The group list gives each group's ticker count, average correlation and volume correlation, strongest first, the highlighted row being where entries come from first; hover a name (click or tap to pin) for its tickers, each with its correlation to the rest of the group (price · volume) and its other groups. The `Inverse set` list gives the sets of **every** held sample (`con Alpha`, an older sample's set carrying its age, e.g. `con Alpha · 2h00m`) with ticker count and average correlation to the group, most inverse first, and hovering a set (click or tap to pin) shows each ticker's correlation to the group, how many members it is negative to, its strongest member link and its own groups.
- **Samples line**: the line above says when the newest sample was made, when it expires and how many are held (with the oldest one's age), and the lists survive a reload (expired samples are dropped on load).
- **Counter**: a small line under **LIVE** reads `N filtered / N remaining`: the tickers graylisted as stablecoins or illiquid against the eligible tickers still left.

- **Logs**: each scan logs one line of numbers, `Scan 100 · filtered 0 stable / 0 illiq / 1 unusable · 91 in 14 groups · inverse 2 (links 7, failed 5, best -62%) · 12 samples, oldest 3h40m of 4h`, where `inverse` is the sets found, `links` the ticker-group pairs at -50% or worse, `failed` those that missed the half-of-members rule and `best` the strongest link (`links 0` = nothing came close, `links 7, failed 7` = close but too scattered); a scan with under two usable tickers logs `Scan 100: 1 usable, no new sample`. A batch that places nothing logs why once per change of reason (`Skipped: max positions 5/5`, `Skipped: no free slot (30/30 bundles, 0 host slots)` or `Skipped: drawdown halt / gains lock`). Each placed bundle logs one short line, `SNXX: top +4.03% | TP 24.44% SL 24.16% | INV con Psi -74%` (edge moves, TP / SL ROI, `retry N`, `INV` and the group, an older sample's age last), and the host's own `[CND]` line carries the price, target and worst case.

Defaults: **on**, 100 tickers, 4 hours. With Groups on and no group of two or more in any held sample, nothing fresh is entered until a later scan finds one; retries still go. Groups and [Individuals](#individuals) are alternatives: Individuals only works with Groups off, and Groups' own settings (**Inversion**, **Validity hours**) are hidden while Groups is off.

### Inversion

An optional test feature: the **Inversion** buttons **Top** and **Bottom** (`boInvTop`, `boInvBottom`, default **Bottom** for PseudoChaser and **Top** for PseudoWinter, neither selected = off, shown with Groups on). They look like the [Edges](#edges) buttons, but each toggles freely, so both can be off. A config saved before 1.43.1 with neither selected gets that default once on load.

- **Off**: inverse correlation is **view only**. It never counts towards a group's strength or rank, and never decides which tickers are entered.
- **An edge selected**: the tickers of a group's inverse set are entered too, at the edge(s) chosen here, **independent of the regular Edges**: Top = a single top cond., Bottom = a single bottom cond., both = a bundle like every other two-edge ticker. Group rank is unchanged. A config saved with the earlier On / Off toggle (`boInvert`) is converted once: On becomes the opposite edge(s) of the regular Edges (both selected stays both), and `boInvert` is deleted.
- **Stronger correlation wins**: a ticker's positive correlation is its correlation with the combined move of the *rest* of its group (the same measure the sets use) in its best-ranked group, and its inverse correlation is the strongest of the sets it is in. The inverse wins only when it is stronger (+70% against -73% enters inverse; +70% against -65% stays positive), and a ticker in no group but in an inverse set is entered inverse. Inside a group's block its own tickers and its inverse set go together, strongest correlation first.
- **Slot balance**: neither role may crowd the other out of the cond. slots. Before each placement the standing bundles are counted by the role they were entered with (one per ticker, a bundle's two legs count once) and the role holding **fewer** goes next (a tie is random), keeping the group order inside a role and letting the other role continue when the preferred one has nobody left. Scheduled retries go first as before and count towards their role, and the slots available are still the lower of **Max bundles** and the host's free cond. slots.
- **Retries** keep the role the ticker was entered with; with both Inversion edges deselected meanwhile they are retried as normal tickers.
- **Log**: with an edge selected, each batch logs `Inversion top · 12 samples · 4 inverse sets · 12 inverse / 30 positive to enter (2 inverse ineligible)` once per change, even when no bundle can be placed. *Ineligible* = inverse tickers of the sets that are not in today's pool (already holding a bundle, graylisted, banned or held).
- **Win / loss readout**: every entry from the groups is stamped **Positive** or **Inverse** (also with Inversion off, so Positive is a baseline), and an inverse position's badge ends in **INV**. Under the group tables (always shown with Groups on, zeros until a stamped trade closes), `Closed by correlation: Positive 12W 7L (63%) · Inverse 3W 5L (38%)` counts closed Breakout trades by that stamp. Entries from random tickers (Groups off) carry no stamp.

### Individuals

An optional mode parallel to [Groups](#groups): the **Individuals** toggle (`boInd`, default **off**). Where Groups asks which tickers move alike, Individuals asks whether each ticker is behaving like itself: its latest complete 1hr candle is correlated with the 23 candles before it, and only tickers that clearly resemble (or clearly mirror) their own recent candles are entered.

- **Needs Groups off**: Individuals only works with Groups off. While Groups is on its button is locked (hover for why) and nothing of it runs; the saved choice is kept and takes effect when Groups is turned off. **Scan tickers** is shared by both modes, while **Inversion** and **Validity hours** belong to Groups and are hidden when it is off.
- **The scan**: every batch walks the shuffled pool and reads the last 24 closed 1hr candles of tickers until **Scan tickers** (default 100) of them have **passed** the [filters](#filters): stablecoin and illiquidity failures are graylisted as usual and do **not** count towards the number, and at most three times as many tickers are tried. A ticker without all 24 of the same hours, or with no green or no red candle among them, is skipped. The candles are cached per closed hour, so a ticker met again in the same hour costs no fetch. There are no samples and no validity: each batch is a new scan and only the newest is kept.
- **Correlation**: only OHLC is known, so each candle is turned into a path relative to its open, in %: `[open, first extreme, second extreme, close]`. A green candle (close at or above open) is read as open, low, high, close and a red one as open, high, low, close, the usual assumption. The **Pearson** correlation of the latest candle's path with each of the 23 earlier candles' paths is then averaged with the same [recency weights](#groups) as everywhere else (the newest hours count most), giving one figure from -100% to +100% per ticker. In practice a ticker whose earlier candles mostly look like the latest one scores high, and one whose earlier candles mostly look like its mirror image scores low. A flat latest candle, or one with less than half of the weight readable, leaves the ticker without a figure (it counts as unusable).
- **Above +50%** (`IND_CORR`) the ticker **correlates** and is entered at the regular [Edges](#edges) (a single cond., or a [bundle](#the-bundle) with both on), the most correlated first.
- **Below -50%** the ticker is **inverse**: with [Mirroring](#mirroring) on it is entered at the Mirroring edge(s), the most inverse first; with Mirroring off it is not entered.
- **In between** the ticker is avoided: it is never entered, whatever else is free.
- **Entries**: a correlated ticker is stamped **Positive** and a mirrored one **Inverse**, the same stamps [Inversion](#inversion) uses, so the entry reason reads `ind +72%` or `mirror -68%`, a mirrored position's badge ends in **INV**, [retries](#retry) keep the role, and the **slot balance** works as for Inversion (the role holding fewer standing bundles goes next). The win / loss line reads `Closed by correlation: Positive 12W 7L (63%) · Mirrored 3W 5L (38%)` and shows with Individuals on.
- **Display**: while Individuals is on its summary and table **replace** the Groups summaries and tables (there are no groups). The hint line gives how many tickers were correlated and when. The summary lists **Scanned** (`100 usable of 112 tried`), **Correlated (> +50%)** and **Inverse (< -50%)** (each with the count and the average correlation), **Avoided**, **Strongest** and **Most inverse**. A chevron opens **every ticker of the scan**, the ones that pass and the ones that fail: ticker, a bar from -100% to +100%, the correlation and its status, the correlated ones first (most correlated first), then the inverse ones (most inverse first), then the avoided ones. The status is `enter`, `mirror` (an inverse ticker with Mirroring on), `inverse` (with Mirroring off, so not entered) or `avoid`, and follows the buttons at once.
- **Log**: each scan logs one line, `Individuals 100 usable of 112 tried · filtered 4 stable / 6 illiq / 2 unusable · 31 correlated / 18 inverse / 51 avoided · best SNXX +83%`, where `usable + filtered` equals the tickers tried, and the batch line says `from individuals`.

Defaults: **off**, 100 tickers. With Individuals on and no ticker above +50% (or below -50% with Mirroring on) in the newest scan, nothing fresh is entered until a later scan finds one; retries still go.

#### Mirroring

The **Mirroring** buttons **Top** and **Bottom** (`boMirTop`, `boMirBottom`, default **Bottom** for PseudoChaser and **Top** for PseudoWinter like [Inversion](#inversion), neither selected = off, shown with Individuals on). Each toggles freely, so both can be off, and they work **independent of the regular Edges**: Top = a single top cond., Bottom = a single bottom cond., both = a bundle. With an edge selected, a ticker whose latest candle is inversely correlated (below -50%) gets its order at that **mirror break target** instead of the regular one. With Individuals on, Mirroring takes the place of Inversion's edges (the inverse machinery reads the Mirroring buttons), and Groups' Inversion buttons are hidden.

### The bundle

With both [edges](#edges) on, two cond. orders, placed through the host's `placeCondEntry` ([Conditional Orders](#conditional-orders)) as one [bundle](#conditional-orders) (`bo`, tag `breakout`). With one edge on only that order is placed, as a regular cond. with no bundle:

| Order | Target | Worst |
|---|---|---|
| **TOP** | price × (1 + top move), above the price | price × (1 − 2 × bottom move), below it |
| **BOTTOM** | price × (1 − bottom move), below the price | price × (1 + 2 × top move), above it |

- **One slot, one winner**: the pair takes one cond. slot, shows as one **BUNDLE · 2** card, and the first order to fill cancels the other.
- **Worst case (both edges)**: each order's worst level sits twice the opposite move away, beyond the other order's target, so the other order always fills first and the worst level only satisfies the host's rule that target and worst be on opposite sides of the price. If the host refuses the second order, the first is cancelled and the ticker is skipped.
- **One edge**: the worst level sits one opposite move away, so it can be reached before the order fills; the host then cancels the cond. and the ticker is [scheduled for a retry](#retry).
- **Fill and TP / SL**: the host fills it like any cond. order, opening a normal position at the target price. TP and SL are the average moves as ROI % (move × leverage), measured from the **fill** price, the same for either order: PseudoChaser TP = top move, SL = bottom move; PseudoWinter TP = bottom move, SL = top move.
- **Badge**: the position shows **TOP** or **BOTTOM** for the order that filled, plus **R1**, **R2**… for the retry number (no suffix on a first bundle) and **INV** for an [inverse](#inversion) entry.

### Hold

A bundle, or a single cond., stands for **Order life** (default 1440 min) counted from its placement, then its orders are cancelled. There is no watch and no polling: the host's own cond. watcher does the filling. An expiry is not a loss, and a ticker still [scheduled](#retry) is given a new order again.

### Retry

A ticker is scheduled for another bundle (or single cond.), built fresh from the latest 24 candles, in two cases: a Breakout position on it closes with a **net loss** (the host's result, fees and funding included), or, with one edge on, it moves one average move the **other** way before its cond. fills (the [worst case](#edges)), which cancels the cond. The next batch places the scheduled tickers first, then fills the rest from the [groups](#groups) or [Individuals](#individuals) (random with both off).

- **Until it wins, or runs out of retries**: a ticker stays scheduled until one of its Breakout positions closes at a win, and **Max retries** (`boMaxRetry`, default **0**, 0 to 99) caps it: each loss and each wrong-way cancel is one failure, and a ticker that has failed more often than the setting allows (with the default 0, one try; each retry adds one) is dropped from the schedule and the log says so. A dropped ticker is a normal ticker again and can be picked fresh later, its count starting over. Lowering the setting drops tickers already over the new limit at the next batch.
- **An unfilled bundle does not clear it**: if a retry bundle expires without filling, the ticker is bundled again.
- **Dropped** when it fails a [filter](#filters) (graylisted), the host bans it or it runs out of retries; the log says which.
- **Counter**: the live readout shows how many tickers are scheduled, and hovering the counter lists them, each with the number of new bundles it has been given since it was first scheduled.
- Retries take bundle slots like any other, so with no free slot they wait.

### Filters

Two always-on filters skip dead tickers: **Stablecoin** (the 24 candles' full span, lowest low to highest high, must be at least 1%) and **Illiquidity** (the last 3 trades must average under 12 s apart). A ticker that fails is graylisted for a week, and one that passes illiquidity is whitelisted for a week.

### Max positions

At **Max Positions**, every pending bundle or single cond. is cancelled and no new ones are placed until a slot frees up; scheduled tickers wait and are bundled once it does.

### Live readout

A small panel under the config fields; hover (PC) or tap (mobile) it for detail. **LIVE** shows the bundles standing over **Max bundles**, a **↻** counter of the tickers scheduled for another bundle (hover or tap the counter for the list, each ticker with its new-bundle count), and a blinking yellow **⚠** while Binary Mode is off. Under it, the `filtered / remaining` counter of the [filters](#filters), and with Groups on the group table (with [Individuals](#individuals) on, its summary and ticker table instead).

### Config

Each setting's explanation sits behind a circled **!** button next to it (click to show). A setting with no saved value uses its default.

| Setting | What it does |
|---|---|
| **Breakout Mode** (`boEnabled`, default on) | Master on/off. Off = no new bundles, and the pending ones are cancelled. |
| **Edges** (`boTop` / `boBottom`, default Chaser Top, Winter Bottom) | Which orders a ticker gets: both for a bundle, one for a single regular cond. At least one stays on ([Edges](#edges)). |
| **Groups** (`boGroups`, default **on**) | Enter only from groups of tickers that move alike; off = random tickers ([Groups](#groups)). |
| **Inversion** (`boInvTop`, `boInvBottom`, default **Bottom** on PseudoChaser, **Top** on PseudoWinter; neither = off) | Shown with Groups on: also enter the tickers inverse to a group at the selected edge(s), independent of the regular Edges (both: bundles); a ticker in both roles enters on its stronger correlation, and the role holding fewer standing bundles goes first ([Inversion](#inversion)). |
| **Individuals** (`boInd`, default **off**) | Works only with Groups off (locked while Groups is on): correlate each ticker's latest complete 1hr candle with its preceding 23, enter the ones above +50% at the Edges, most correlated first ([Individuals](#individuals)). |
| **Mirroring** (`boMirTop`, `boMirBottom`, default **Bottom** on PseudoChaser, **Top** on PseudoWinter; neither = off) | Shown with Individuals on: also enter the tickers whose latest candle is inverse (below -50%) at the selected edge(s), independent of the regular Edges (both: bundles); with none selected they are not entered ([Mirroring](#mirroring)). |
| **Scan tickers** (`boScanN`, default **100**, 10 to 300) | Shown with Groups or Individuals on: how many random tickers get their 24 candles fetched per scan, grouped with Groups, correlated one by one with Individuals (there only tickers that pass the filters count). |
| **Validity hours** (`boValidH`, default **4**, 0 to 168) | Shown with Groups on: how long a scan sample is kept before it is expunged. A scan joins the samples on every batch, and entries and the inverse table use all samples still held; 0 = only the newest ([Validity](#groups)). |
| **Max bundles** (`boMaxBundles`, default **30**, 1 to 100) | How many tickers hold a bundle or cond. at once, one slot each, within the host's **Max Cond. Orders**. A new value is used from the next batch. |
| **Order life** (`boLifeMins`, default **1440**) | Minutes before an unfilled bundle or cond. is cancelled. |
| **Max retries** (`boMaxRetry`, default **0**, 0 to 99) | How many times a ticker that lost or went the wrong way is bundled again before it is dropped from the schedule; 0 = no retries ([Retry](#retry)). |

The stored state is listed under [Breakout Details](#breakout-details).

---

## Randomized Outcomes

Scan timing drifts independently per tab, and Breakout draws its tickers at random each batch (with [Groups](#groups) on it draws a random sample to group, and every batch adds a sample that is kept for its validity hours; with [Individuals](#individuals) on every batch correlates a fresh random set), so two identically configured instances won't share entry triggers, exit timing, or readings. This is intentional: instances in lockstep are easier to front-run and cluster losses at the same market event.

---

## Multiplex Plugins

To save resources in single-file browser execution, the system supports **Multiplex Plugins**. A standard plugin keeps its own telemetry isolated, while a multiplex plugin hooks into the combined component built when all plugins are loaded and reads the core data directly, without wrapping parent methods. This treats the master engine as a shared database, cutting resource use and avoiding race conditions between plugins. 

---

## Trivia

Developer-level detail with no operational consequence. Included for reference.

### General Details

The details left out of the shortened Main Config, Order Handling, Trades and Multiplex Plugins entries.

#### Limit orders and tries (Open / Close tabs)

Entries sell below / buy above the last price and closes buy above / sell below it.

#### Position Price Feed

Turning it on closes the WebSocket stream, and turning it off stops the REST calls. A saved Psycho config is switched off once on first load of PsychoChaser v1.9.1 / PsychoWinter v1.12.1.

#### Follow Partner Bot

With no bulk ticker list handed over (the corridor is empty between handovers and after a reload), a follower reuses its own list while it is within **Ticker Cooldown** plus 1.5 scan intervals, else fetches one bulk list itself. Everything else stays on the leader, and the heartbeat is written once per completed scan cycle. The follower steps back down as soon as the partner returns, and the leader-held check runs at entry before any lookups.

#### Import (Actions dropdown)

The dropped keys cover both the bot and any installed plugin, and the cleanup also runs on every save.

#### Trade cards

**BAIL** cancels every pending cond. order and closes every open position immediately (a reason with no registered label shows its raw name). Fees are 0.02% maker on entry and DCA fills and 0.055% taker on the close (`FEE_MAKER_PCT`, `FEE_TAKER_PCT`), with live positions skipped. One close in three is then multiplied by a random 2–3×, skewed higher as the session win rate rises (about 2.25× on average at 0%, 2.75× at 100%), and the other two pay the flat fee.

#### Closed trade storage

Closed trade cards live in IndexedDB (`pw_v1_trades` / `pc_v1_trades`, object store `trades`, one row per card with the roll-up card included), and localStorage keeps only the cards IndexedDB hasn't confirmed yet. Writes are batched about 1.5 s after a save and flushed when the page is hidden, so a close right before a reload isn't lost.

On load the two are merged by card id, so a save from an older version, which holds every card in localStorage, moves over on its own. If IndexedDB is unavailable the bot logs a `[REC]` warning and keeps the newest 50 cards in localStorage as before. It needs PseudoWinter 1.29.0 / PseudoChaser 1.25.0.

#### Conditional orders

`placeCondEntry` refuses an order when target and worst aren't on opposite sides of the entry, the symbol already has a position or an order outside the new order's bundle, is banned or leader-held, entries are halted, or **Max Cond. Orders** (counted in slots, a bundle being one) is reached. In the simulation the order fills when the last price reaches target (including a move that crossed it between samples, the level nearer the previous sample winning if both were crossed), opening a normal position at the target or dropping the order if no slot is free, and either way the rest of its bundle is cancelled first. The whiplash check and the [gap audit](#gap-audit) replay klines to catch a level touched between samples (a target fill is back-dated to the candle, a both-levels candle going to the level nearer its open), live orders only check worst case because the exchange owns the fill, and a bundle's orders share one 6-minute kline read per ticker.

#### PnL chart

The X-axis spans from the first to the last individual closed trade at fixed spacing.

#### CLEAR button (Trades)

Yes confirms; No cancels with no change.

#### Plugin source storage

Plugin sources live in IndexedDB (`__ew_plugins_pseudowinter` / `__ew_plugins_pseudochaser`, object store `src`) and are held in memory after boot, while localStorage keeps only a manifest entry per plugin (css and slot markup aren't stored, since running the source rebuilds them). An entry stays whole until IndexedDB has returned its source on a later boot, and if IndexedDB is unavailable or silent for 4 s the app starts anyway with whole entries in localStorage. A manifest entry whose source is missing from IndexedDB is inactive and the log says to re-load its file, and removing a plugin deletes its source.

#### Plugin data storage

What plugins keep lives in the host's IndexedDB data store (`__ew_data_pseudowinter` / `__ew_data_pseudochaser`, object store `kv`), read into memory at boot so plugins still read and write synchronously, with writes reaching IndexedDB in batches. A key an older version left in localStorage moves on first read, and if IndexedDB is unavailable or silent for 6 s the store passes through to localStorage. It needs PseudoWinter 1.25.0 / PseudoChaser 1.21.0 (an older host keeps everything in localStorage), and Alpine loads only after the plugin sources are applied (`window.__pluginReady`).

#### Gap audit

When time passes with nobody watching a position or a sim cond. order, the **gap audit** replays klines over that time, and the first level touched decides it (a fill, a close at TP / SL, or a cond. order's target or worst case), as the watcher would have. A gap comes from three causes: the app was closed (audited when you press Start, `[GAP] … (restart)`), the connection dropped while the bot ran, or the page stalled (sleep, a frozen tab) (audited when data returns, `(connection gap)`).

- **Recognising a drop**: a global tracker notes the last time Bybit answered anything (any REST response from `bybit.com`, any WebSocket message), and the watchers stamp a position's `_lastSeenAt` and a cond. order's `_lastSeen` only while that answer is fresh (45 s, or three REST poll intervals if longer) **at the start of the tick**, so an outage leaves the stamps old and the first tick after it cannot erase them before the audit has looked. With the bot running, 45 s of silence logs `[NET] no Bybit data for 47s …`, and once data returns with something unseen for 60 s or more the audit runs (`[GAP] no data since 11:42:10 (47min) — connection or page was down, auditing`). Live cond. orders (`_pseudo: false`) are not counted, as the watcher never stamps them.
- **Kline interval by gap length** (`_gapInterval`): up to 30 min, 1m; over 30 min, 5m; over 1 h, 15m (Bybit has no 10-minute kline); over 6 h, 30m; 12 h or more, 1h. The gap is capped to **Max Gap Audit** first. The first partial interval of the gap is always read in 1m klines, so a coarse candle never carries price action from before the gap (a position opened mid-candle would otherwise see an earlier low as a hit); the rest is one request per ticker (at most 576 candles at 5m for 48 h, under the 1000 limit).
- **Coarse candles**: within one candle the order of events is unknown, so a position's SL is checked before its TP (a candle touching both counts as the SL), and a cond. order takes the level nearer the candle's open.
- **A failed fetch leaves the gap open**: `_gapKlines` returns `null` on an API or network failure, the position or order keeps its old stamp and the audit retries at least 30 s later while the bot runs. An empty answer (no candles) still ends the gap.
- **Functions**: `_netFresh`, `_gapSince` (the oldest unseen stamp, 0 if none), `_gapInterval`, `_gapKlines`; `pseudoAuditGap(why)` runs the cond. order audit (`_condGapAudit`) and then the positions. The whiplash audits still read 1m klines through `pseudoFetchKlines`.

#### Audio keepalive

While a bot runs, a near-silent oscillator through a Web Audio context keeps the browser from throttling a background tab; the topbar pill shows **SYNC !** when the bot is running and the context is neither running nor off (tap it to resume, the tooltip names the state). The keepalive starts first thing in the Start tap, because browsers only let a context run when it is created inside the tap, and a resume waits at most 1.5 s before rebuilding the context, falling back to a looping silent `<audio>` element if it still won't run. Only a real problem logs under `[AUD]` (a resume or tap that finds the context not running, a rebuild, the fallback, the context leaving running with the page state), the pill refreshes the moment the tab becomes visible, and if every route is blocked the pill stays up while the bot keeps running without the background protection.

#### Multiplex Plugins

The core data it reads directly is the arrays, batched API payloads and state structures, with no reassigning of parent methods. The shared database in question is the master surveillance/execution engine.

### Breakout Details

#### Top and bottom moves

The newest 25 candles are fetched (`interval=60`) and the forming one dropped; a ticker with fewer than 24 readable candles is skipped. A **green** candle (close above open) contributes `(high − open) ÷ open` to the **top move**, a **red** candle `(open − low) ÷ open` to the **bottom move**, each the mean over its candles, in %; a doji counts for neither. A ticker with no green or no red candle among the 24 is skipped.

#### Batch

Each scan, `_boBatch` runs when Breakout Mode and Binary Mode are on and entries are not halted: it syncs, applies the Max Positions guard, settles closed trades, builds the pool (USDT pairs that are not banned, held, scheduled, in `megacapExclude` or graylisted, in random order), expunges the expired samples (`_boPrune`) and, with Groups on, runs `_boGroupScan` on **every** batch, before the Max Positions and free-slot checks, so no limit stops the sampling (with Individuals on, `_boIndScan` runs there instead and its entry order replaces the groups'). The free count is **Max bundles** minus the bundles standing, capped by the host's free cond. slots; scheduled tickers (`boRedo`) go first, then the pool in random order (Groups and Individuals off), in `_boIndScan` order (Individuals on: the correlated tickers, then the mirrored ones, each stamped with `_boRole` and `_boWhy`) or in `_boSamplesOrder` order (Groups on: `_boGroupOrder` per held sample, newest first, each ticker once, stamped with `_boRole` and `_boWhy`), each placement taking the positive or inverse queue whose role holds fewer standing bundles (`_boRoleCount`). Per ticker `_boPrep` reads the candles, filters, price and leverage and `_boPlace` places the bundle or single cond., the opened position carries `_bo`, `_boEdge`, `_boTry`, `_boRole` and the move / TP / SL figures onto its closed trade, and a batch that places nothing logs why through `_boSkip`.

#### TP / SL

PseudoChaser TP = fill × (1 + top), SL = fill × (1 − bottom); PseudoWinter TP = fill × (1 − bottom), SL = fill × (1 + top), so both orders carry the same TP and SL. They are ROI %: `_tpPct` / `_slPct` = move × leverage, applied by the host at open in Binary Mode and not adjusted or clamped.

#### Settling closed trades

`_boSettle` runs in the cond. watcher and at each batch: it reads every closed trade with `_bo` set and `closedAt` newer than `boClosedMark`, oldest first, so it works whichever path closed the trade. A loss writes `boRedo[sym] = { ...prev, n, t }` (the entry being `{ n, w, t, b }`: losses so far, wrong-way cancels, new bundles given since first scheduled), a win removes it, a wrong-way cancel writes the same entry with `w` + 1, and the badge's retry number is `n` + `w` when the retry was placed. `boClosedMark` then moves to the newest `closedAt` handled and starts at the current time on first load, so trades closed before this version are not settled.

#### Filter details

Fewer than 3 trades counts as illiquid. A ticker that passes is whitelisted for a week and skips the trade fetch; the stablecoin check reads the candles already fetched and runs each time. A failed fetch neither graylists nor whitelists.

#### Group scan

`_boGroupScan(pool)` takes the first `boScanN` tickers of the shuffled pool and reads each ticker's candle record (`_boRec`), cached per closed hour in memory (`_boCache`; a miss in the first two minutes of an hour is not cached), 5 fetches at a time with a 20 s timeout. The 24 closed candles must be exactly the 24 hours before the current one, or the ticker is skipped, and stablecoin and illiquidity failures are graylisted without a log line each (the scan logs one summary, see [Logs](#groups)). The result becomes a new sample (`_boSamples`, newest first, at most 48) with its groups, inverse sets and `con` (the inverse counts `_boCluster` returns as `conStat`), and a scan with fewer than two usable tickers adds none.

The price series is each candle's `(close − open) ÷ open` and the volume series the 23 values `ln((turnover[i] + ε) ÷ (turnover[i+1] + ε))` (ε = 1% of mean turnover), each standardised with the recency weights (`recencyW(n)`: 6 to 1 by 4-hour block from the newest, scaled to sum to 1) so a weighted dot product is a correlation; a flat or unreadable series leaves the ticker out of the groups (price) or without a volume correlation (volume). `_boCluster(Z, V)` seeds the groups, prunes each with the 50% rule, runs up to 5 joining passes, drops groups wholly inside another, and for each group of two or more builds the combined move to find its inverse set (outside tickers at or below `CON_MAX` (-0.5) and negative to at least half the members). It also returns each member's correlation with the combined move of the *others* (`c`, kept per ticker in the saved rows, the positive figure Inversion compares with the inverse one), and the scan keeps sets of two or more tickers, 25 per set (`MIR_CAP`).

`_boRank(rows)` scores each group of two or more as a third each of `n ÷ max n`, `strength ÷ max strength` (average correlation) and `max(0, volume correlation) ÷ max volume correlation`, and groups of one are dropped from the saved rows after the scan. `_boGroupOrder(pool, sample)` lists each ticker once, from its best-ranked group in that sample (`_boSamplesOrder` merges the samples). With Inversion on it picks each ticker's stronger role (positive `c` in its best-ranked group against its strongest inverse set) and lists it under the group that role belongs to, strongest first.

#### Individuals scan

`_boIndScan(pool)` takes tickers from the shuffled pool in steps of at most 5 (the same concurrency as the group scan), reads each one's candle record (`_boRec`, cached per closed hour; a record that is not `ok`, meaning not the 24 hours before the current one or no green or no red candle, counts as unusable), runs `_boScreen` (stablecoin and illiquidity, graylisting silently) and stops when `boScanN` tickers have passed or three times that many were tried. `_boIndCorr(candles)` takes the candles newest first: `_boPath` builds each candle's path (`[0, L, H, C]` for close at or above open, `[0, H, L, C]` for a red one, each as % of the open, null for an unreadable candle), `_boPearson` correlates the latest path with each of the other 23, and the results are averaged with `recencyW(23)` (6 to 1 by 4-hour block, summing to 1), requiring at least half of the weight, so the figure is from -1 to +1. The scan is saved as one record (`_boInd`: layout version, time, tried, usable, stable, illiq and unusable counts, and a row `{ s, c }` per usable ticker with the symbol minus `USDT` and the correlation in % to one decimal) and returned as the entry order: tickers above `IND_CORR` (0.5) most correlated first as `pos`, then, with Mirroring on (`_boInvOn()`), tickers below minus `IND_CORR` most inverse first as `inv`. `_boIndStatus(c)` turns a stored correlation into `enter` / `mirror` / `inverse` / `avoid` at display time (so the buttons apply at once), and `_boIndRows`, `_boIndSum` and `_boIndMeta` feed the table, summary and hint line.

#### Stored state

These sit in the bot's config and travel with an export, except the saved group scan (see [localStorage Keys](#localstorage-keys)). Only the settings have controls.

| Key | Holds |
|---|---|
| **Scheduled tickers** (`boRedo`) | Symbol → `{ n, w, role, t, b }`: losses so far, wrong-way cancels so far, the role it was entered with (`pos` / `inv`), epoch ms of the last loss or wrong-way cancel, new bundles given since first scheduled. |
| **Settled mark** (`boClosedMark`) | `closedAt` of the newest closed trade already settled. |
| **Graylist / Whitelist** (`boGray` / `boWhite`) | Symbol → epoch ms, held one week. |
| **Edges** (`boTop`, `boBottom`) | Two booleans. |
| **Groups and retries** (`boGroups`, `boInvTop`, `boInvBottom`, `boInvDef`, `boScanN`, `boValidH`, `boMaxRetry`) | Three booleans and four numbers; `boInvDef` marks that the Inversion default has been applied once. |
| **Individuals** (`boInd`, `boMirTop`, `boMirBottom`) | Three booleans: Individuals on / off and the two Mirroring edges (set to the side's default on first load; neither selected = off). |
| **Bundles and conds.** (in `condOrders`) | The host's order records with tag `breakout`, kind `top` / `bottom` and a `candidate` carrying the position's stamps and `_tpPct` / `_slPct`: bundle `bo` for a pair, no bundle (and `candidate._boOne`) for a single-edge cond. |

Settings from earlier versions that this one no longer uses (`boInvert`, the Inversion on / off toggle, converted to the two edge buttons on load, `boFund` and `boChg` (entry sorting, replaced by Groups), `boBoth`, `boWhip`, `boCont`, `boFundHigh`, `boFundLow`, `boFundHi`, `boFundLo`, `boFundCull`, `boPollSec`, `boWinH`, `boBreaks`, `boWatch`, the older retry store `boRetry`, and the older scoring, flow and tally stores) are deleted from a saved config on load; `boMaxWatch` is carried over as `boMaxBundles` first. Cond. orders left by earlier versions (tags `whipsaw`, `continuation`, `whipsaw + continuation`, or `breakout` with no bundle and no `_boOne` stamp) are cancelled on load. A closed trade carrying the old `_boVol`, `_boHist`, `_boWhip` or `_boCont` fields keeps them, and they are ignored.

### Breakout Internals

- **Hooks**: `init` (config defaults including the edge defaults, cleanup, and the `registerRoleBadge` provider), the scan stage `bo-batch` (a `runScan` wrapper on a host without stages), `pseudoWatchCondOrders` (its wrapper also runs `_boSync`, `_boGuard`, `_boSettle` and `_boExpire`) and `cancelCondOrder` (a wrapper that calls `_boWrongWay` when one of its single-edge conds. is cancelled with a reason starting `worst case reached`). Declares `after: ['sunchaser', 'everwinter']`.
- **Bundles**: `_boPrep` reads the candles, moves and filters; `_boPlace` builds and places the orders (two as a bundle, or one regular cond. with one edge; with two it cancels the first if the second is refused); `_boBatch` fills the slots; `_boExpire` cancels bundles older than **Order life**; `_boGuard` cancels them all at Max Positions; `_boSync` cancels the leftovers of earlier versions and, with Breakout Mode off, the bundles. `_boIs(o)` identifies one of its orders (a bundle leg: tag `breakout`, bundle `bo`; or a single-edge cond.: tag `breakout`, no bundle, `candidate._boOne`), `_boPend()` counts the tickers holding one.
- **Retry**: `_boSettle` keeps `boRedo`; `_boWrongWay(o)` adds a wrong-way cancel to it; `_boMaxRetry()` reads the limit and `_boCapRetries(sym)` drops a ticker that is over it; `_boRedoN()` is the counter and `_boRedoTip()` the hover list.
- **Edges**: `_boEdges()` (falls back to the side's default if neither edge is on) and `_boEdgeSet(side)`.
- **Groups**: `_boGroupScan`, `_boRec`, `_boZ` / `_boZV`, `_boScreen`, `_boCluster`, `_boRank`, `_boGroupOrder`, `_boSamplesOrder`, `_boValidMs`, the samples' `_boLive` / `_boTop` / `_boPrune` / `_boAgeTxt`, `_boConTxt` / `_boSkip` (log text), `_boSnapRead` / `_boSnapWrite` / `_boSnapClear` and the table's `_boGroupRows` / `_boGroupTip` / `_boGroupMeta` / `_boMirrorRows` / `_boMirrorTip` / `_boFiltTxt`. **Inversion**: `_boInvEdges` / `_boInvOn` / `_boInvEdgeSet(side)`, `_boRoleKey(role)` (a stored role as it applies now), `_boRoleCount()` (standing bundles per role) and `_boRoleTxt()` (the win / loss line); with Individuals on `_boInvEdges()` returns the Mirroring edges instead of Inversion's, so the same code serves both. `_boSamples` holds the samples in memory (newest first) and `_boGroups` the newest. **Individuals**: `_boIndOn()` (the toggle and Groups off), `_boIndToggle()`, `_boMirEdgeSet(side)`, `_boIndScan`, `_boIndCorr`, `_boPath`, `_boPearson`, `_boIndStatus`, the table's `_boIndRows` / `_boIndSum` / `_boIndMeta`, and `_boIndRead` / `_boIndWrite` / `_boIndClear` / `_boIndKey` for the saved scan (`_boInd` in memory).
- **Badge**: `registerRoleBadge` reads `_boEdge` and `_boTry` off a position and returns **TOP** or **BOTTOM**, with **R1**, **R2**… added for a retry and **INV** for an inverse entry (`_boRole`).
- **Leverage**: `_boLev` uses `resolveEffectiveLeverage` where the host has it (PseudoWinter), else `leverage`.

### localStorage Keys

Breakout keeps its state in the bot's config (`pw_v1` / `pc_v1`), except the group scan samples and the Individuals scan, which have keys of their own so the config's storage stays small.

| Key | Contents |
|---|---|
| `pw_v1` | PseudoWinter: cfg, positions, sess, closedTrades (only the cards IndexedDB hasn't confirmed yet), bot timestamps, symbolBanlist, condOrders |
| `pw_v1_log` | PseudoWinter activity log (capped at 300 entries) |
| `__pw_plugins_v1` | PseudoWinter plugin manifest: per plugin its id, name, version, load-order and conflict metadata, `idb: true` and the source size. An entry stays whole until IndexedDB has returned its source on a later boot (see **Plugin source storage**) |
| `pc_v1` | PseudoChaser: same structure as pw_v1 |
| `pc_v1_log` | PseudoChaser activity log |
| `pw_v1_bo_groups` / `pc_v1_bo_groups` | Breakout's group scan samples: a layout version and the newest samples that fit 300 KB (older ones are left out of the save, not out of memory), each with its time, its groups (name, ticker count, average and volume correlation, each ticker's correlation and its correlation with the rest of the group as a whole), its inverse sets and its inverse counts; every sample but the newest is saved without per-ticker volume figures. Restored on load when Groups is on and the layout version matches (an older layout is dropped), with expired samples expunged; deleted when Groups is turned off; not part of an export, and a full reset leaves it (the next scan adds to it) |
| `pw_v1_bo_ind` / `pc_v1_bo_ind` | Breakout's newest Individuals scan: a layout version, the time, the tried / usable / stable / illiquid / unusable counts and one row (symbol, correlation in %) per usable ticker, around 3 KB. Restored on load when Individuals is on and the layout version matches (an older layout is dropped); deleted when Individuals is turned off, kept while Groups merely overrides it; not part of an export, and a full reset leaves it (the next scan replaces it) |
| `__pc_plugins_v1` | PseudoChaser plugin manifest, same structure as `__pw_plugins_v1` |
| IndexedDB `__ew_plugins_pseudowinter` / `__ew_plugins_pseudochaser` | Plugin sources (object store `src`, keyed by plugin id), one database per bot. Not localStorage, so outside its quota |
| IndexedDB `pw_v1_trades` / `pc_v1_trades` | Closed trade cards (object store `trades`, keyed by card id, the roll-up card included), one database per bot. Not localStorage, so outside its quota |
| `__ew_shared_v1` | Cross-tab shared registry for small caches: `watchTickers`, `klines_1h`, heartbeats (`hb_chaser`/`hb_winter`) and open symbols (`pos_chaser`/`pos_winter`). Capped at 200 KB, trimming oldest first; the large datasets move through the corridor |
| `__ew_xm_<type>_<bot>` | Corridor manifest for one in-flight handover (id, timestamp, packet count, size, checksum). Deleted when the last packet is confirmed; normally absent |
| `__ew_xp_<type>_<bot>_<n>` | One corridor packet (up to 40,000 characters), deleted once the receiver confirms it. At most 4 exist at once; normally absent |
| `__ew_xa_<type>_<bot>` | The receiver's confirmation for a handover (cumulative packets received, or a restart request), deleted by the publisher on completion. Normally absent |
| `__ew_creds` | EverWinter live plugin API credentials |
| `__sc_creds` | SunChaser live plugin API credentials |

### Cross-Tab Data Pool

Both bots share data through a small registry in `localStorage.__ew_shared_v1` (with `BroadcastChannel('ew_shared')` notices) for caches, heartbeats and open-symbol lists, and through the **corridor** for the large datasets. Registry writes are last-write-wins per data type, and either bot operates normally solo.

Each bot publishes its open-symbol list on every position open/close and once per heartbeat. A following bot checks the leader's list before opening and skips any ticker the leader holds, and the check switches itself off when the leader's heartbeat goes stale.

Most `BroadcastChannel('ew_shared')` messages follow a `_sharedWrite`/`_sharedMerge` write, though not all. `registerSharedMessageHook` is the general subscription point on the receiving end.

### The Corridor

The corridor is a handover lane, not storage, carrying `bulkTickers`. The publisher cuts a dataset's JSON into packets of up to 40,000 characters, with at most 4 in localStorage at once across all datasets. The partner copies each into memory and confirms it in `__ew_xa_<type>_<bot>`, and the publisher deletes confirmed packets and then the manifest, leaving the lane empty between handovers.

The receiver reassembles in memory, checks length and checksum, and exposes the result through `_sharedRead` (only what the partner handed over; `_sharedPubTs(type)` gives the timestamp it files it under). Consumers then overwrite their own stored data from it. The delivered copy is memory-only, so a bot that reloads has nothing until the partner's next publish.

- **Pacing**: packets are confirmed in order. Pumping is triggered by the browser's `storage` events, a 1 s timer and each heartbeat.
- **Resend**: a receiver that reloads mid-handover, or whose reassembly fails its checksum, asks for a restart and the publisher resends from packet 0 (at most 3 restarts).
- **Abandon**: no confirmation for 120 s, or no room in localStorage for a packet, abandons that handover and logs `[SHR] ⚠` once per 30 minutes per dataset. A newer publish of the same dataset supersedes an unfinished one.
- **Partner offline**: nothing is sent while the partner's heartbeat is stale, and the ledger records it as skipped.
- **Cleanup**: at init each bot removes its own leftover lane keys, the dedicated keys from an earlier build (`__ew_sh_*`) and any legacy copy of a corridor dataset still in the registry.

### Scan Scheduler Internals

- **Stages**: `runScan` calls `_scanPipeline(ctx)`, which runs the host's `tickers` stage then each plugin stage in load order (`bo-batch`). Stages share `ctx`, a plugin appends `{ id, group, run }` to `_scanStageDefs` in `transform`, and a stage returning `false` skips the rest of its group. A host without `_scanStageDefs` gets `runScan` wrapped instead.
- **Checkpoints**: loops call `if (this._scanDue()) await this._scanCp()`, which yields once `schedSliceMs` has elapsed (40 ms while hidden). The yield is a `MessageChannel` task rather than `setTimeout`, since a hidden tab clamps timers to 1 s or more.
- **Idle lane**: `_schIdle(key, fn)` queues one coalesced job per key, flushed when the pipeline ends; `_schIdleCancel(key)` drops it.
- **Config edits while running**: the lock no longer forces itself on while the bot runs, and config is read live, so a toggle flipped mid-scan can apply to the rest of that scan. Only the scan interval is frozen per cycle (`_scanTotalMs`), so editing Scan Interval never triggers an immediate scan.
- **Timing**: each scan logs one `[SCH]` line with total ms, yields, long-task count and per-stage ms. `ui.scanning` stays on through the plugin stages, so a batch that outlasts the scan interval makes the next scan skip. The extremity rebuild is still one synchronous call.
- **Queue**: every background or bulk fetch runs through a single per-bot scheduling queue (**Scan Scheduling** in Main Config), while execution-critical single-symbol calls bypass it. The scan hands control back to the browser after each time slice (**Slice Budget**), so position watching, clicks and timers run mid-scan.
- **Running both bots**: when both are open they share bulk ticker fetches and kline caches to halve API load. Either bot works normally on its own.

### Cond. Order Internals

- **Order record** (`condOrders`, saved in `pw_v1`/`pc_v1`): `id`, `symbol`, `entryPrice`, `target`, `worst`, `dir` (1 when target is above entry, -1 below), `markPrice`, `createdAt`, `tag`, `bundle` and `kind` (null outside a bundle), `candidate` (JSON copy), `_pseudo` (false for live), `_lastPx`, `_lastSeen`; live orders add `orderId` and `qty`.
- **Host hooks**: `placeCondEntry` validates and calls `_condSubmit(order)` (a no-op in the simulation), and `pseudoWatchCondOrders` runs from `pseudoWatchPositions` (one run at a time) for `_pseudo !== false` orders. The cond. card header renders `_roleBadge(o)`, and `_condPrices`, `_condHit`, `_condKlines`, `_condKlineHit`, `_condResolve`, the whiplash check / audit and `_condGapAudit` are shared with the live plugins. **Bundles**: `_condSlots()` counts orders without a bundle plus distinct `symbol|bundle` pairs (what `placeCondEntry` and the card header compare with **Max Cond. Orders**), `_condBundles()` / `_condBundleRows(b)` feed the bundle card, `_condCancelSiblings(o)` cancels the rest of a bundle (reason `bundle sibling`, called by `_condTrigger` and the live fill handlers), and `bailAll` calls `cancelAllCondOrders` first.
- **Fill**: `_condTrigger(o, at)` removes the order first, cancels the rest of its bundle, then opens through `pseudoOpenShort`/`pseudoOpenLong` with `candidate._condFill` used in place of the last price (and left off the position's copied fields). `at` back-dates `openedAt` and `_lastSeenAt`.
- **Live order**: EverWinter/SunChaser replace `_condSubmit` and `pseudoWatchCondOrders` and wrap `cancelCondOrder`; `_condSubmit` runs the entry checks, sets leverage (skipped if set within the hour) and posts `POST /v5/order/create` as a GTC Limit order, not reduce-only, with `triggerPrice` = `price` = target, `triggerBy` LastPrice and `triggerDirection` 1 or 2, qty `minNotional / target` snapped. Because the limit sits at the trigger, an entry on the continuation side (Breakout's TOP order on Chaser, BOTTOM on Winter) can trigger with price already past the limit and rest until a retrace, while the fade side fills as price moves into it. Live fills bypass `_condTrigger`, so `_ewCondFilled` / `_scCondFilled` call `_condCancelSiblings` themselves.
- **Live watcher**: one `GET /v5/order/realtime` (up to 5 pages) every `ewCondListSec` seconds (default 15, no UI; every tick while a cond. is within **Whiplash Proximity** of its trigger), a missing order being looked up in `realtime` then `order/history` and dropped after 3 polls if found in neither. `Filled` hands `avgPrice` to the open function as `_condFill` with `_condQty`, which skips the entry guards and builds TP, SL and DCA orders as usual, and a worst case cancels on the exchange (if the cancel is refused because the order filled, the position is tracked instead). Live cond. prices come from the WS feed when it has a read, otherwise one REST ticker per symbol on the same adaptive interval as open positions.

### Live-Mode Internals

- **The tab buttons always work**: every control from **Order type** down is locked while Config Lock is on (automatically while the bot runs), and settings persist in the bot's config and travel with Export / Import. Keys use the `ew` prefix on EverWinter and `sc` on SunChaser.
- **Balance**: fetched automatically the moment a valid key/secret pair is saved in the credentials panel, not only at page load.
- **Symbol banning**: a symbol is banned for a week when Bybit reports it can't be traded or it's blocked until a trading agreement is signed. Both need a manual fix on Bybit's side, so the ban is long-term rather than retried every cycle.
- **Post-bail re-check**: after a bail sweep the plugin queries the exchange for any position still open in its own direction and force-flattens it with a reduce-only close following the **Close** tab settings. This catches positions that failed to fully fill.
- **Exchange sync cadence**: the full-book `GET /v5/position/list` sync runs once before and once after each scan loop, and nowhere else, so exchange-native TP/SL and DCA fills are picked up at the next scan boundary. Entries and closes confirm their own fills with single-symbol `position/list` calls while in flight.
- **Concurrent group closes**: a live close doesn't return until the position is flat, so every multi-position close path (`bailAll` and any other multi-position close) runs its closes under `Promise.all`, each in its own try/catch so one failure doesn't abort the group. Signed requests still queue through `_scDelay`/`_ewDelay` (250 ms apart), and the `_scClosing`/`_ewClosing` guard and the host's `_closingIds` make a second close of the same position a no-op.
- **Close-record lookup**: the `pseudoClosePosition` wrapper finds the trade it just closed by position id rather than `closedTrades[0]`, since concurrent closes can insert another record while this one awaits.
- **Cycle re-entry guard**: each close schedules a `runScheduledCycle` about 500 ms later, and the plugin's wrapper returns immediately while a cycle or earlier wrapper call (`_cycleWrapBusy`) is in progress. That stops N concurrent closes from running N pre- and post-scan syncs.
- **Pre-entry check**: before each entry the plugin asks the exchange for that one symbol and skips the entry if any position is already open on it, so a new order is never stacked on a position the bot isn't tracking.
- **DCA repair**: re-places missing DCA conditional orders, and runs only in the post-scan sync. It is skipped in binary mode, for positions with no DCA orders, and for positions opened in the last 2 minutes, since order status can lag a fresh placement.
- **Live retry log lines**: the `[EW]`/`[SC]` retry messages are logged with `live = true`. Bail wraps its closes in a log batch, which would otherwise hold every non-error line until the last close succeeded.
- **Mark price ownership**: the pseudo watcher is the only writer of a live position's `markPrice`, and the sync sets it only when the position has none yet. This stops displayed prices jumping toward entry at each sync.
- **Live position prices**: the base watcher skips live positions, so the plugin reads the host's WebSocket ticker when it has one, else one REST ticker call per symbol on a throttle. The **Price Poll Interval** base is 5 s, doubling while price moves under 0.1% and capped at 60 s.

### Plugin Transform Pipeline

``
pw()  →  plugin[0].transform(def)  →  plugin[1].transform(def)  →  ...  →  Alpine
``

Each plugin's `transform(def)` receives and returns the component definition, so load order matters for method wrapping. Strategy plugins must declare `after: ['everwinter']` / `after: ['sunchaser']`, so live-trading plugins load before strategy plugins such as Breakout. The Plugin Manager shows the load order and warns about conflicts.

### Bybit API Endpoints Used

**Public**: `GET /v5/market/tickers` (bulk for the symbol universe, per symbol for Breakout's pre-entry price), `GET /v5/market/recent-trade` (Breakout's illiquidity filter), `GET /v5/market/kline` (hourly bars for Breakout's top / bottom moves and group correlations (price and turnover), 1-minute bars for the whiplash audits, 1m to 1h bars for the [gap audit](#gap-audit)), `GET /v5/market/instruments-info`. **WebSocket**: `wss://stream.bybit.com/v5/public/linear` (position price stream). **Signed (live mode)**: `GET /v5/account/wallet-balance`, `GET /v5/position/list`, `GET /v5/position/closed-pnl`, `GET /v5/order/realtime`, `GET /v5/order/history`, `POST /v5/order/create`, `POST /v5/position/trading-stop`, `POST /v5/order/cancel`, plus `GET /v5/execution/list` on the Psycho bots; signing is HMAC-SHA-256 via `crypto.subtle.sign` with a 250ms minimum gap between signed requests (plugins).

**Call cadence**: the full-book `position/list` runs only before and after each scan loop. Single-symbol `position/list` calls happen around an entry and while a close is repricing. On the Psycho bots, `execution/list` is called for a pending DCA/AMa stage once price reaches its trigger, plus one sweep of every pending stage after each scan loop to catch a wick.

---
