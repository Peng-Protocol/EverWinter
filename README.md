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
| `plugins/modes/EverWinter.html` | Live trading plugin for PseudoWinter |
| `plugins/modes/SunChaser.html` | Live trading plugin for PseudoChaser |
| `plugins/strategies/Breakout.html` | Proactive entry plugin for both Pseudo bots |

---

## Setup

Open any `.html` file directly in a browser. No build step, no server, no installation. Alpine.js and Bootstrap 5 are loaded from CDN — an internet connection is required on first load (cached after that).

In many countries, Bybit Global is IP-Banned, so check if you can access the Bybit website before running the bot, if not, get a VPN. 

To trade proactively, run `PseudoChaser` (longs only) or `PseudoWinter` (shorts only) with `Breakout` loaded; the same file works on both bots. See `StrategyBook.md` and `PsychoHandbook` for details on the proactive and reactive trading setups, run `PsychoWinter` (shorts only) or `PsychoChaser` (longs only) for the reactive experience. 

**Plugins:** The plugin manager is at the bottom of the Config menu. Each plugin declares `targetBot` (`pseudowinter`, `pseudochaser` or `both`). A plugin built for the other bot can be opened but its card will show a yellow ⚠ warning (also logged once on load). A plugin that declares `both` (any case), or declares nothing, never shows the warning. ([more](#general-details))

**Load order**: EverWinter / SunChaser first (if live), then **Breakout**. Breakout needs no other plugin.

---

## EverWinter / SunChaser (Live Trading Plugins)

EverWinter turns PseudoWinter into a live short-only Bybit bot; SunChaser does the same for PseudoChaser as long-only. Both sign requests with the stored `__ew_creds`/`__sc_creds` API key and place real orders — the topbar reads **Very Real Orders** once loaded, in place of the base simulation's **No Real Orders**.

### Order Handling (Open / Close tabs)

The plugin's accordion has three tabs: **API** (credentials), **Open** and **Close**. 

**Limit** here means a limit priced through the last price by the **Limit offset** (default 0.1%), so it normally fills like a taker; a negative offset makes it passive. **Market** sends a market order (IOC for entries, reduce-only IOC for closes). A **try** is one limit order, cancelled and repriced off a fresh last price if it doesn't fill. ([more](#general-details))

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
| **Leverage** (`leverage`) | Position leverage. Affects order size and TP/SL prices. |
| **Min Notional** (`minNotional`) | Base margin per position in USDT. Actual order size = minNotional × leverage. |
| **Entry TP** (`entryTpRoi`, default 50%) | Take-profit ROI % target. In DCA Mode this is also the base the per-stage TP ladder scales down from (entry TP ÷ (stage+1), min 3%). |
| **Binary Mode** (`binaryModeEnabled`) | On: every position gets a take-profit and a stop-loss at entry and no DCA adds (`binaryTpPct`/`binarySlPct`, both default 50%). Off: multi-stage DCA. Add orders trigger below entry (PseudoChaser) or above it (PseudoWinter), each with a lower TP ROI target, and the stop-loss (`dcaSlPct`, default 16%) only arms once every first-wind DCA stage has filled. The DCA config controls need the `dca-long`/`dca-short` plugin (`plugins/modes/`); the binary and DCA logic itself is in the base bot either way. |
| **DCA Stages** (`dcaStages`, default 1) | Number of DCA add orders (1–6 in the plugin slider). Each stage has its own trigger slider (`dcaAddPct1`mic`dcaAddPct6`, defaults 3 / 6 / 12 / 18 / 24 / 30), set as % below entry for PseudoChaser or above entry for PseudoWinter, and only the sliders for selected stages appear. Triggers always increase by stage: lowering one stops at the previous stage's trigger, and raising one pushes the later stages up. Configs saved before per-stage triggers (a fixed 1.5%, then +3% per stage for non-3 stage counts) are migrated on load/import so they keep the same trigger prices. |
| **DCA Add Notional** (`addNotional`) | Margin (USDT) added per DCA stage — separate from **Min Notional**, which only sizes the initial entry. |
| **Drawdown Throttle** (`drawdownThrottleEnabled`) | Halts new entries for `drawdownHaltHours` (default 12h, free-entry field with no upper bound) when the rolling 6h realized PnL falls below a loss threshold. The Halt tab shows the live 6h rolling PnL. Its **Clear 6hr Record** button (with confirmation) zeroes that window manually, whether or not a halt is active. |
| **Drawdown Factor** (`drawdownThrottleFactor`) | Loss threshold as a multiple of entry margin. At 0.5× with $1 margin, $0.50 of rolling losses triggers the halt. |
| **Bail on Trigger** (`drawdownBailEnabled`, default on) | When on, triggering the Drawdown Throttle halt also immediately cancels every pending cond. order and closes every open position at market (`bailAll()`) — the same sweep the manual **Bail All Positions & Cond. Orders** button runs, and what the **BAIL** trade-card badge marks. |
| **Gains Lock** (`gainsLockEnabled`) | Halts new entries for 12 hours once rolling 6h profit hits a target. Banks a winning streak before it reverses. Same 6h rolling PnL readout and **Clear 6hr Record** button as Drawdown Throttle, shown in its own section of the Halt tab. |
| **Gains Factor** (`gainsLockFactor`) | Profit target as a multiple of entry margin. Same scale as Drawdown Factor. |
| **Manual Halt** | Button (Halt tab) that blocks all new position entry indefinitely until manually lifted. Independent of Drawdown Throttle and Gains Lock — overrides both and doesn't stack with either. |
| **Ticker Cooldown** (`bulkTickerCooldownHours`) | How long the bot reuses a cached bulk ticker fetch before hitting the API again (default 12h). The bulk list only says which symbols exist. |
| **Whiplash Audit** (`whiplashEnabled`) | When on, the position watcher fetches 1-minute klines near TP and near SL to confirm whether price spiked through either between watcher cycles. The SL audit (PseudoWinter 1.6.8 / PseudoChaser 1.6.9) uses the same proximity rule and 5-minute delay as the TP audit, with its own `_whiplashSlScheduled` flag, and closes at the SL price if a candle high (Winter) or low (Chaser) reached it. It aborts if the SL moved or cleared before the check ran. |
| **Whiplash Proximity** (`whiplashProximityPct`) | How close (%) to the TP or SL price triggers the kline audit. One setting drives both, and it also drives the cond. order audit against target and worst case. |
| **Max Gap Audit** (`gapMaxHours`, default **48**, 1 to 48) | The longest gap the [gap audit](#gap-audit) replays. A longer gap is capped to its last N hours, and the audit logs that it was capped. It applies to positions and sim cond. orders. PseudoWinter 1.7.0 / PseudoChaser 1.7.1. |
| **Runtime Limit** (`runtimeHours`) | Maximum position age. Forces a close at the deadline if TP hasn't been hit. |
| **Symbol Banlist** (`banlistEnabled`) | When on, symbols on the ban list are excluded from all scans. Entries expire after 7 days. |
| **Position Price Feed** (`restPollEnabled`) | When on, replaces the WebSocket price stream for open positions with periodic REST calls; use it if the WS feed returns stale prices. Exactly one source runs at a time. Pseudo bots default to on and Psycho bots to off. ([more](#general-details)) |
| **Price Poll Interval** (`restPollBaseSec`) | Base polling interval in seconds for REST mode. The interval doubles automatically when price moves less than 0.1% between ticks and resets to base on any meaningful move. Live cond. orders use the same backoff. |
| **Dispatch Every** (`schedIntervalMs`) | Minimum gap (ms, default 150) between successive background fetches dispatched from the scheduling queue. Lower = faster background data turnover, at the cost of more simultaneous requests. |
| **Max Concurrent** (`schedMaxConcurrent`) | Hard cap (default 4) on background fetches in flight at once, regardless of how many subsystems have work queued. |
| **Slice Budget** (`schedSliceMs`) | How long (ms, default 8, 2–30) a scan stage runs before handing the browser back; a hidden tab uses 40 ms. Lower = smoother page, slightly slower scans. |
| **Follow Partner Bot** (`lfFollowPartner`) | When on, this bot stops fetching bulk tickers itself and uses the bulk list the partner hands over. The partner needs no toggle: it acts as leader while its heartbeat is fresh (newer than 2× **Scan Interval**), and this bot resumes scanning on its own if it goes stale. It also won't open a position on a ticker the leader already holds. ([more](#general-details)) |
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

- **Export** — Downloads current bot state (config, positions, closed trades, ban list) as a `.json` file. Breakout's state (`boRedo`, `boClosedMark`, `boGray`, `boWhite`, plus its `boEnabled`, `boTop`, `boBottom`, `boGroups`, `boInvTop`, `boInvBottom`, `boScanN`, `boValidH`, `boMaxRetry`, `boMaxBundles` and `boLifeMins` settings; pending bundles and single conds. are in `condOrders`) sits in the config and travels with it.
- **Import** — Restores state from a previously exported `.json` file: config fields merge field by field and positions are replaced wholesale. A 5s debounce prevents accidental double-imports, and config keys that no longer belong to a loaded feature are dropped. ([more](#general-details))
- **Clear Closed Trades** — Wipes the closed trades list, resets session stats, and clears the 6hr drawdown/gains-lock rolling PnL windows. Open positions are unaffected.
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

The trades panel shows a card for each closed trade, newest first, with a close-reason badge: **TP**, **SL**, **FORCE** (runtime limit), **BAIL** (drawdown throttle bail). Reasons added by other plugins show their own label. The simulation bots also show estimated fees on each card, and Net PnL, win/loss and the drawdown and gains windows are net of them. ([more](#general-details))

**Roll-up card**: when the closed trades list exceeds 50 entries, the oldest are compacted into a single roll-up card showing their net PnL, trade count, and the date range they cover. The roll-up is not a trade — it is a historical summary. In the PnL chart, the roll-up's net value acts as a baseline offset applied to every plotted point.

**PnL chart**: click the **PNL CHART** bar below the header to expand a cumulative PnL line chart, green when the net result is positive and red when negative. It only appears once at least 2 individual trades are closed. ([more](#general-details))

**CLEAR button**: removes all closed trades, resets session stats, and clears the 6hr drawdown/gains-lock rolling PnL windows. It asks for an inline confirmation ("Sure? Yes / No") before anything is deleted. ([more](#general-details))

---

## Conditional Orders

A plugin can enter through a conditional limit order instead of opening at once: `placeCondEntry({ candidate, target, worst, tag, bundle, kind })`, where `candidate` is what it would hand to `pseudoOpenShort`/`pseudoOpenLong`. Breakout enters this way only: one two-order bundle per ticker with both edges on, or one regular cond. with one edge on ([Edges](#edges), [The bundle](#the-bundle)). The order opens a position only when price reaches **target**; if price reaches **worst** (the worst case) first, it is cancelled. Target and worst sit on opposite sides of the **entry** price, the last price when the order was made.

**Bundles**: orders on one ticker that pass the same `bundle` string form a bundle. A bundle takes **one** cond. slot however many orders it holds, shows as one card, and acts as one-cancels-other: the first order to fill cancels the rest. Each order's `kind` (e.g. `top` / `bottom`) names its role in the bundle. Orders with no `bundle` behave as before, one slot and one card each, and only one per ticker.

Pending orders are listed under **Cond. Orders** in the market column, below Open Positions. A single order's card header shows the ticker, the side badge, a plugin role badge where the placing plugin stamps one and the order's tag; the body shows Entry, Target and Worst with a thin bar and the distance of the current price from each. A bundle's card follows the single ones: the header shows the ticker, the side badge, **BUNDLE · n**, the tag and the age, and the body shows the shared Entry, then one row per order labelled by its `kind` (**TOP**, **BOTTOM**) with its price, bar and distance. **Max Cond. Orders** (default 30) counts slots, so ten orders in five bundles use five. Orders are saved with the bot's state and are cancelled by **Bail All Positions & Cond. Orders**. On PseudoWinter/PseudoChaser the fill is simulated; on EverWinter/SunChaser the order is a real Bybit conditional limit order. ([more](#general-details))

---

## Breakout Plugin

Breakout is the proactive plugin, and it makes no prediction. Each batch it picks tickers and puts a cond. entry on each: one **above** the price at the ticker's average **top move**, one **below** it at its average **bottom move**, or both (green candles, how far above their open they ran; red candles, how far below their open). The **Top** and **Bottom** buttons choose the edges: **PseudoChaser defaults to Top only and PseudoWinter to Bottom only**, and with both on the two conds form a **bundle**. Tickers are picked at random, or, with **Groups** on, from groups of tickers whose hourly moves are alike, ranked by group size, correlation strength and volume correlation; the optional **Inversion** edge buttons (Top / Bottom) also enter the tickers that move *against* a group, at the edge(s) chosen. The cond. stands for **Order life**, the order that fills opens a normal position on the bot's side, and TP and SL come from the same two averages. A ticker is scheduled for **another cond.** when a Breakout position **closes at a loss**, or when, with one edge on, the ticker moves one average move the other way before its cond. fills, and it keeps being retried until one of its positions closes at a win or it runs out of **Max retries** (default 0, so by default a ticker is not retried). There is no volume watch, no candle colour, no long / short skew and no stand down or other regime stopgap; the filters and, with Groups on, the groups decide which tickers enter, and the ticker's own last 24 hourly candles set the levels. One file for both bots (`plugins/strategies/Breakout.html`, settings `bo*`), no other plugin needed, and **Binary Mode must be on** (with it off, nothing is placed). ([more](#breakout-details))

### Entry

Each scan, while a position slot is free, Breakout fills the free slots: first the tickers [scheduled for another cond.](#retry), then fresh tickers that pass the [filters](#filters), taken from the [groups](#groups) (random with Groups off). A ticker holds **one** bundle or cond. at a time and takes one of the **Max bundles** (default 30) and one of the host's **Max Cond. Orders** slots (a bundle counts once, however many orders it holds), so the smaller free count wins. Per ticker the last 24 closed 1hr candles give the two moves, the filters run, and the order or bundle is placed at the fresh price. The bot's side only decides which way TP and SL point (PseudoChaser TP above, PseudoWinter TP below): the entry is the bot's own direction whichever order fills, so a Chaser buys the dip if a bottom order fills and buys strength if a top order fills.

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
- **Grouping**: groups are a web, not a partition, so a ticker can be in several groups. The ticker with the most alike tickers (correlation of 50% or more) among those in no group yet is the **seed**: it takes every ticker alike to it as a group, then the **50% rule** drops the worst fit, one at a time, while any member correlates under 50% with more than half of the other members (the seed correlates with all of them, so it stays). A ticker dropped this way that is in no other group seeds a group of its own later, and this repeats until every ticker is in a group. Then each ticker joins every group where it passes the same rule (correlating 50% or more with at least half of its members) and nobody already in the group falls out of the rule because of it, whatever other groups it is in. A group wholly inside another group is dropped. A ticker that correlates with two separate clusters can still fuse them into one group, because the rule counts a ticker's cluster mates and the hub together.
- **Names**: groups of two or more are named in the order they form: Alpha, Beta, Gamma… Omega, then Alpha 2, Beta 2… A ticker in several groups is listed in each. A ticker that fits no group has no correlation (that takes two or more tickers), so it is not listed and is never entered (unless, with [Inversion](#inversion) on, it is in an inverse set).
- **Volume correlation**: how alike the members' volume changes are. The 24 hourly turnovers give 23 changes (the log of each hour over the one before), and a group's volume correlation is the average correlation of those changes over all its member pairs, weighted by recency like the price series. Groups are formed by price moves only.
- **Entry order**: each group of two or more is scored a third each for its size (against the largest group), its **strength** (against the strongest) and its volume correlation (against the highest; a negative one counts as zero), size breaking ties. Strength is the group's average correlation; inverse correlation never counts towards it. Entries come from the best group first, most strongly linked tickers first (a ticker's average correlation with the rest of its group), then the next group; a ticker in several groups is entered once, from the best-ranked group it is in. With no volume data the order falls back to size and strength. Retries still go first and ignore the groups.
- **Inverse sets**: for each group of two or more, the tickers that move *against* it as a whole (`con Alpha`). The group's members' standardised moves are added into one **combined move**, and every ticker outside the group is correlated with it (recency-weighted like everything else). A ticker joins the set when that correlation is **-50% or worse** (`CON_MAX`) **and** it correlates negatively with **at least half** of the members, so one fluke member cannot carry it. A set takes **two or more** tickers: a single inverse ticker is not listed, and there is no table of ticker pairs or group pairs. Using the combined move amplifies weak links (for 5 members at 60%, a ticker averaging -45% to each member reads about -55%), where multiplying correlations through one member would shrink them. A ticker can be in the inverse sets of several groups and in a group of its own as well. The members of one set share an opponent, not a move: two tickers that are each -60% to a group are only about +36% to each other, so a set is not a correlation group and is not scored as one. Up to 25 tickers per set are kept.
- **Validity**: **Validity hours** (default 4, 0 to 168) is how long a **sample** is kept. A sample is one scan: its groups and inverse sets. A scan is taken on **every batch**, whatever the slots or limits (Max bundles, Max Positions and the host's cond. slots never stop it), and joins the samples already held; a sample older than Validity hours is expunged at the start of the next batch. Entries and the inverse table use **every sample still held**: the newest sample's order goes first, then each older sample's tickers that are not in the list yet, so a ticker enters once, under its newest sample (an older sample's age shows in the entry reason). A set found an hour ago therefore stays usable even when the latest scan finds none. 0 = only the newest sample is kept. At most 48 samples are held at once, and a scan with fewer than two usable tickers adds no sample.
- **Group table**: under the live readout, each group with its ticker count, average correlation and volume correlation, strongest correlation first; the highlighted row is the group entries come from first. Hover a group name (click or tap to pin it open until you click elsewhere) for its tickers, each with its correlation to the rest of the group (price · volume) and the other groups it is also in. The `Inverse set` table below lists each set (`con Alpha`) with its ticker count and average correlation to the group, most inverse first; hover a set (click or tap to pin) for its tickers, each with its correlation to the group, how many members it is negative to, its strongest single member link and the groups it is in itself. The group table shows the newest sample, and the line above it says when that sample was made, when it expires and how many samples are held (with the oldest one's age). The `Inverse set` table lists the sets of **every** held sample, newest first, an older sample's set carrying its age in the name (`con Alpha · 2h00m`). The tables are kept across a reload (expired samples are dropped on load).
- **Counter**: a small line under **LIVE** reads `N filtered / N remaining`: the tickers graylisted as stablecoins or illiquid against the eligible tickers still left.

- **Logs**: each scan logs one line of numbers, `Scan 100 · filtered 0 stable / 0 illiq / 1 unusable · 91 in 14 groups · inverse 2 (links 7, failed 5, best -62%) · 12 samples, oldest 3h40m of 4h`. `inverse` is the sets found; `links` the ticker-group pairs at -50% or worse, `failed` how many of those fell short of the half-of-members rule and `best` the strongest link, so an empty inverse table can be told from a fault (`inverse 0 (links 0 …)` = nothing came close; `links 7, failed 7` = close but too scattered). A scan with under two usable tickers logs `Scan 100: 1 usable, no new sample`. A batch that places nothing logs why, once per change of reason: `Skipped: max positions 5/5`, `Skipped: no free slot (30/30 bundles, 0 host slots)` or `Skipped: drawdown halt / gains lock`. Each placed bundle logs one short line, `SNXX: top +4.03% | TP 24.44% SL 24.16% | INV con Psi -74%` (the edge moves, TP / SL ROI, `retry N` on a retry, `INV` and the group for an inverse entry, an older sample's age last); the host's own `[CND]` line carries the price, target and worst case.

Defaults: **on**, 100 tickers, 4 hours. With Groups on and no group of two or more in any held sample, nothing fresh is entered until a later scan finds one; retries still go.

### Inversion

An optional test feature: the **Inversion** buttons **Top** and **Bottom** (`boInvTop`, `boInvBottom`, default **neither selected = off**, shown with Groups on). They look like the [Edges](#edges) buttons, but each toggles freely, so both can be off.

- **Off**: inverse correlation is **view only**. It never counts towards a group's strength or rank, and never decides which tickers are entered.
- **An edge selected**: the tickers of a group's inverse set are entered too, at the edge(s) chosen here, **independent of the regular Edges**: Top = a single top cond., Bottom = a single bottom cond., both = a bundle like every other two-edge ticker. Group rank is unchanged. A config saved with the earlier On / Off toggle (`boInvert`) is converted once: On becomes the opposite edge(s) of the regular Edges (both selected stays both), and `boInvert` is deleted.
- **Stronger correlation wins**: a ticker's positive correlation is its correlation with the combined move of the *rest* of its group (the same measure the sets use) in the best-ranked group it is in; its inverse correlation is the strongest of the sets it is in. The inverse wins only when it is stronger (+70% against -73% enters inverse; +70% against -65% stays positive). A ticker in no group but in an inverse set is entered inverse. Inside a group's block, its own tickers and its inverse set go together, strongest correlation first.
- **Slot balance**: neither role may crowd the other out of the cond. slots. Before each placement the standing bundles are counted by the role they were entered with (one per ticker, a bundle's two legs count once); the role holding **fewer** goes next, so once one role holds more than half the stamped slots the other goes first, and a tie is picked at random. Inside a role the group order is kept, and when the preferred role has nobody left to enter the other continues so no slot is wasted. Scheduled retries go first as before and count towards their role. The slots available are still the lower of **Max bundles** and the host's free cond. slots.
- **Retries** keep the role the ticker was entered with; with both Inversion edges deselected meanwhile they are retried as normal tickers.
- **Log**: with an edge selected, each batch logs `Inversion top · 12 samples · 4 inverse sets · 12 inverse / 30 positive to enter (2 inverse ineligible)` once per change, even when no bundle can be placed. *Ineligible* = inverse tickers of the sets that are not in today's pool (already holding a bundle, graylisted, banned or held).
- **Win / loss readout**: every entry from the groups is stamped **Positive** or **Inverse** (also with Inversion off, so Positive is a baseline). Under the group tables (always shown with Groups on, zeros until a stamped trade closes), `Closed by correlation: Positive 12W 7L (63%) · Inverse 3W 5L (38%)` counts closed Breakout trades by that stamp. Entries from random tickers (Groups off) carry no stamp. An inverse position's badge ends in **INV**.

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

A ticker is scheduled for another bundle (or single cond.), built fresh from the latest 24 candles, in two cases: a Breakout position on it closes with a **net loss** (the host's result, fees and funding included), or, with one edge on, it moves one average move the **other** way before its cond. fills (the [worst case](#edges)), which cancels the cond. The next batch places the scheduled tickers first, then fills the rest from the [groups](#groups) (random with Groups off).

- **Until it wins, or runs out of retries**: a ticker stays scheduled until one of its Breakout positions closes at a win. **Max retries** (`boMaxRetry`, default **0**, 0 to 99) caps it: each loss and each wrong-way cancel is one failure, and once a ticker has failed more often than Max retries allows (with the default 0 a ticker gets one try, and each retry allowed adds one more) it is dropped from the schedule and the log says so. 0 = no retries. A dropped ticker is a normal ticker again and can be picked fresh later, its count starting over. Lowering the setting drops tickers already over the new limit at the next batch.
- **An unfilled bundle does not clear it**: if a retry bundle expires without filling, the ticker is bundled again.
- **Dropped** when it fails a [filter](#filters) (graylisted), the host bans it or it runs out of retries; the log says which.
- **Counter**: the live readout shows how many tickers are scheduled, and hovering the counter lists them, each with the number of new bundles it has been given since it was first scheduled.
- Retries take bundle slots like any other, so with no free slot they wait.

### Filters

Two always-on filters skip dead tickers: **Stablecoin** (the 24 candles' full span, lowest low to highest high, must be at least 1%) and **Illiquidity** (the last 3 trades must average under 12 s apart). A ticker that fails is graylisted for a week, and one that passes illiquidity is whitelisted for a week.

### Max positions

At **Max Positions**, every pending bundle or single cond. is cancelled and no new ones are placed until a slot frees up; scheduled tickers wait and are bundled once it does.

### Live readout

A small panel under the config fields; hover (PC) or tap (mobile) it for detail. **LIVE** shows the bundles standing over **Max bundles**, a **↻** counter of the tickers scheduled for another bundle (hover or tap the counter for the list, each ticker with its new-bundle count), and a blinking yellow **⚠** while Binary Mode is off. Under it, the `filtered / remaining` counter of the [Groups](#groups) filter, and with Groups on the group table.

### Config

Each setting's explanation sits behind a circled **!** button next to it (click to show). A setting with no saved value uses its default.

| Setting | What it does |
|---|---|
| **Breakout Mode** (`boEnabled`, default on) | Master on/off. Off = no new bundles, and the pending ones are cancelled. |
| **Edges** (`boTop` / `boBottom`, default Chaser Top, Winter Bottom) | Which orders a ticker gets: both for a bundle, one for a single regular cond. At least one stays on ([Edges](#edges)). |
| **Groups** (`boGroups`, default **on**) | Enter only from groups of tickers that move alike; off = random tickers ([Groups](#groups)). |
| **Inversion** (`boInvTop`, `boInvBottom`, default **neither = off**) | Shown with Groups on: also enter the tickers inverse to a group at the selected edge(s), independent of the regular Edges (both: bundles); a ticker in both roles enters on its stronger correlation, and the role holding fewer standing bundles goes first ([Inversion](#inversion)). |
| **Scan tickers** (`boScanN`, default **100**, 10 to 300) | Shown with Groups on: how many random tickers get their 24 candles fetched and grouped per scan. |
| **Validity hours** (`boValidH`, default **4**, 0 to 168) | Shown with Groups on: how long a scan sample is kept before it is expunged. A scan joins the samples on every batch, and entries and the inverse table use all samples still held; 0 = only the newest ([Validity](#groups)). |
| **Max bundles** (`boMaxBundles`, default **30**, 1 to 100) | How many tickers hold a bundle or cond. at once, one slot each, within the host's **Max Cond. Orders**. A new value is used from the next batch. |
| **Order life** (`boLifeMins`, default **1440**) | Minutes before an unfilled bundle or cond. is cancelled. |
| **Max retries** (`boMaxRetry`, default **0**, 0 to 99) | How many times a ticker that lost or went the wrong way is bundled again before it is dropped from the schedule; 0 = no retries ([Retry](#retry)). |

The stored state is listed under [Breakout Details](#breakout-details).

---

## Randomized Outcomes

Scan timing drifts independently per tab, and Breakout draws its tickers at random each batch (with [Groups](#groups) on it draws a random sample to group, and every batch adds a sample that is kept for its validity hours), so two identically configured instances won't share entry triggers, exit timing, or readings. This is intentional: instances in lockstep are easier to front-run and cluster losses at the same market event.

---

## Multiplex Plugins

To save resources in single-file browser execution, the system supports **Multiplex Plugins**. A standard plugin keeps its own telemetry isolated, while a multiplex plugin hooks into the combined component built when all plugins are loaded and reads the core data directly, without wrapping parent methods. This treats the master engine as a shared database, cutting resource use and avoiding race conditions between plugins. ([more](#general-details))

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

#### Conditional orders

`placeCondEntry` refuses an order when target and worst aren't on opposite sides of the entry, the symbol already has a position or an order outside the new order's bundle, is banned or leader-held, entries are halted, or **Max Cond. Orders** (counted in slots, a bundle being one) is reached. In the simulation the order fills when the last price reaches target (including a move that crossed it between samples, the level nearer the previous sample winning if both were crossed), opening a normal position at the target or dropping the order if no slot is free; either way the rest of its bundle is cancelled first. The whiplash check and the gap audit replay recent 1-minute klines to catch a level touched between samples (a target fill is back-dated to the candle, a both-levels candle goes to the level nearer its open), while live orders only check worst case because the exchange owns the fill. Audits of a bundle's orders share one 6-minute kline read per ticker.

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

- **Recognising a drop**: a global tracker notes the last time Bybit answered anything (any REST response from `bybit.com`, any WebSocket message). The watchers stamp a position's `_lastSeenAt` and a cond. order's `_lastSeen` only while that answer is fresh (45 s, or three REST poll intervals if that is longer) **at the start of the tick**, so an outage leaves the stamps old and the first tick after it cannot erase them before the audit has looked. With the bot running, 45 s of silence logs `[NET] no Bybit data for 47s …`; once data returns and something has gone unseen for 60 s or more, the audit runs: `[GAP] no data since 11:42:10 (47min) — connection or page was down, auditing`. Live cond. orders (`_pseudo: false`) are not counted, as the watcher never stamps them.
- **Kline interval by gap length** (`_gapInterval`): up to 30 min, 1m; over 30 min, 5m; over 1 h, 15m (Bybit has no 10-minute kline); over 6 h, 30m; 12 h or more, 1h. The gap is capped to **Max Gap Audit** first. The first partial interval of the gap is always read in 1m klines, so a coarse candle never carries price action from before the gap (a position opened mid-candle would otherwise see an earlier low as a hit); the rest is one request per ticker (at most 576 candles at 5m for 48 h, under the 1000 limit).
- **Coarse candles**: within one candle the order of events is unknown, so a position's SL is checked before its TP (a candle touching both counts as the SL), and a cond. order takes the level nearer the candle's open.
- **A failed fetch leaves the gap open**: `_gapKlines` returns `null` on an API or network failure, the position or order keeps its old stamp and the audit retries at least 30 s later while the bot runs. An empty answer (no candles) still ends the gap.
- **Functions**: `_netFresh`, `_gapSince` (the oldest unseen stamp, 0 if none), `_gapInterval`, `_gapKlines`; `pseudoAuditGap(why)` runs the cond. order audit (`_condGapAudit`) and then the positions. The whiplash audits still read 1m klines through `pseudoFetchKlines`.

#### Audio keepalive

While a bot runs, a near-silent oscillator through a Web Audio context keeps the browser from throttling a background tab. The topbar status pill shows **SYNC !** when the bot is running and the context is neither running nor off; its tooltip names the state, and tapping it runs a resume. The keepalive starts first thing in the Start tap, before any await, because browsers only let a context run when it is created inside the tap. A resume waits at most 1.5 s (`resume()` can stay pending on a context the browser will not start), then rebuilds the context; if it is still not running, a looping silent `<audio>` element plays instead and the pill reads that element's state. Only a real problem logs under `[AUD]`: a resume or tap that finds the context not running, a rebuild, the fallback, and the context leaving running (with the page state, e.g. `Audio context went suspended (page hidden)`). A context that is already running when the tab becomes visible is resumed silently, and a tap on the pill then logs one line saying so. The pill is refreshed the moment the tab becomes visible, before any scan or position check. If every route is blocked (a browser or extension setting that blocks page audio) the pill stays up; the bot itself keeps running and only the background protection is lost.

#### Multiplex Plugins

The core data it reads directly is the arrays, batched API payloads and state structures, with no reassigning of parent methods. The shared database in question is the master surveillance/execution engine.

### Breakout Details

#### Top and bottom moves

The newest 25 candles are fetched (`interval=60`) and the forming one dropped; a ticker with fewer than 24 readable candles is skipped. A **green** candle (close above open) contributes `(high − open) ÷ open` to the **top move**, a **red** candle `(open − low) ÷ open` to the **bottom move**, each the mean over its candles, in %; a doji counts for neither. A ticker with no green or no red candle among the 24 is skipped.

#### Batch

Each scan, `_boBatch` runs when Breakout Mode is on, Binary Mode is on and entries are not halted. It syncs, applies the Max Positions guard, settles closed trades, builds the pool, expunges the expired samples and runs the group scan (a new sample) when Groups is on, and returns at Max Positions. The free count is **Max bundles** minus the bundles standing, capped by the host's free cond. slots (`maxCond` minus slots in use). Scheduled tickers (`boRedo`) go first, skipping any that already hold a position or an order; a failed read leaves the ticker scheduled, while a ticker in `boGray` or banned by the host is dropped. The pool is the bulk list (USDT pairs, not banned, held, scheduled, in `megacapExclude` or graylisted) in a random order. With Groups off the rest are taken from it in that order; with Groups on they come from `_boSamplesOrder`, which runs `_boGroupOrder` on each held sample, newest first (its groups ranked by `_boRank`, each group's tickers that are still in the pool), and lists each ticker once, under its newest sample. The scan (`_boGroupScan`) runs on **every** batch, before the Max Positions and free-slot checks, so no limit stops the sampling (only Breakout Mode off, Binary Mode off, a drawdown halt or a gains lock end the batch before it); `_boPrune` expunges the samples past `boValidH` just before it. A batch that places nothing logs why through `_boSkip` (once per change of reason), and with an Inversion edge selected the batch logs the samples, inverse sets and inverse / positive left (once per change). Attempts are capped at 3× the remaining slots, and the batch log line ends with `, from groups` when Groups is on (with Inversion on also `, standing N positive / N inverse`). `_boGroupOrder` stamps each entry with `_boRole` (`pos` / `inv`) and `_boWhy`; the batch then fills two queues, positive and inverse, each in group order, and every placement takes the queue whose role holds fewer standing bundles (`_boRoleCount`, a tie at random, an empty queue hands over to the other), with Inversion off everything is in the positive queue. Per ticker `_boPrep` reads the candles, runs the filters, reads a fresh price and the leverage, and `_boPlace` places the bundle, or the single cond. when one edge is on. The position opened from a fill carries `_bo`, `_boEdge` (`top` / `bottom`), `_boTry` (1 for a first bundle, losses + wrong-way cancels + 1 for a retry), `_boRole` (`pos` / `inv`, none for a random ticker), `_boOne` (on the cond.'s candidate when only one edge is on), `_boTopPct`, `_boBotPct`, `_tpPct` and `_slPct`, copied onto its closed trade, which is what the badge reads.

#### TP / SL

PseudoChaser TP = fill × (1 + top), SL = fill × (1 − bottom); PseudoWinter TP = fill × (1 − bottom), SL = fill × (1 + top), so both orders carry the same TP and SL. They are ROI %: `_tpPct` / `_slPct` = move × leverage, applied by the host at open in Binary Mode and not adjusted or clamped.

#### Settling closed trades

`_boSettle` runs in the cond. watcher and at each batch. It reads every closed trade with `_bo` set and `closedAt` newer than `boClosedMark`, oldest first (period roll-up entries are skipped), so it works whichever path closed the trade. `isWin` false: the ticker gets `boRedo[sym] = { ...prev, n, t }`, the entry being `{ n, w, t, b }`: `n` counts its losses so far, `w` its wrong-way cancels, and `b` the new bundles it has been given since it was first scheduled; `isWin` true removes the entry. `boClosedMark` then moves to the newest `closedAt` handled; on first load it starts at the current time, so trades closed before this version are not settled. Placing a retry bundle raises `b`; the badge's retry number is `n` + `w` at the time it was placed. A wrong-way cancel (see Internals) writes the same entry with `w` + 1 and leaves `n` and `b` alone.

#### Filter details

Fewer than 3 trades counts as illiquid. A ticker that passes is whitelisted for a week and skips the trade fetch; the stablecoin check reads the candles already fetched and runs each time. A failed fetch neither graylists nor whitelists.

#### Group scan

`_boGroupScan(pool)` takes the first `boScanN` tickers of the shuffled pool. Candle records (`_boRec`) are cached per closed hour (`_boCache`, memory only), so a ticker is fetched once an hour however often it is scanned or placed; a miss in the first two minutes of an hour is not cached, since the candle may just be late. Fetches run 5 at a time with a 20 s timeout each. The 24 closed candles must be the 24 hours before the current one, with none missing, or the ticker is skipped, so every correlation compares the same hours. Scan stablecoin and illiquidity filter failures are graylisted without a log line each; the scan logs one summary line (see [Logs](#groups)). Its result becomes a new sample (`_boSamples`, newest first, at most 48), carrying the groups, the inverse sets and `con`, the inverse counts (links at `CON_MAX` or worse, links that failed the half-of-members rule, sets of one dropped, the strongest link) that `_boCluster` returns as `conStat`. A scan with fewer than two usable tickers adds no sample.

The price series is each candle's `(close − open) ÷ open`, the volume series the 23 values `ln((turnover[i] + ε) ÷ (turnover[i+1] + ε))` with ε = 1% of the mean turnover (volume where turnover is missing), each standardised with the recency weights (`recencyW(n)`: a value's weight is its 4-hour block's weight, 6 to 1 from the newest block, scaled to add up to 1) so that the weighted dot product of two series is their correlation. A flat or unreadable series leaves the ticker out of the groups (price) or without a volume correlation (volume). `_boCluster(Z, V)` seeds the groups and prunes each with the 50% rule, then runs up to 5 joining passes (a ticker joins a group when it passes the rule and nobody already in it falls out of it because of the join; each group keeps its members' below-50% counts up to date, so a join is a check, not a recount), drops groups wholly inside another, and, for each group of two or more, builds the combined move (the members' standardised series added up) to find its inverse set: every outside ticker correlated with it at or below `CON_MAX` (-0.5) and negative with at least half of the members. It also returns each member's correlation with the combined move of the *others* (`c`, kept per ticker in the saved rows), the positive figure that Inversion compares with a ticker's inverse one. The scan keeps sets of two or more tickers, 25 per set (`MIR_CAP`).

`_boRank(rows)` scores each group of two or more as a third each of `n ÷ max n`, `strength ÷ max strength` and `max(0, volume correlation) ÷ max volume correlation`. A group's strength is its average correlation. Groups of one are not kept: they are dropped from the saved rows after the scan. `_boGroupOrder(pool, sample)` lists each ticker once, from its best-ranked group in that sample (`_boSamplesOrder` merges the samples); with Inversion on it picks each ticker's stronger role (positive `c` in its best-ranked group against its strongest inverse set) and lists it under the group that role belongs to, strongest first.

#### Stored state

These sit in the bot's config and travel with an export, except the saved group scan (see [localStorage Keys](#localstorage-keys)). Only the settings have controls.

| Key | Holds |
|---|---|
| **Scheduled tickers** (`boRedo`) | Symbol → `{ n, w, role, t, b }`: losses so far, wrong-way cancels so far, the role it was entered with (`pos` / `inv`), epoch ms of the last loss or wrong-way cancel, new bundles given since first scheduled. |
| **Settled mark** (`boClosedMark`) | `closedAt` of the newest closed trade already settled. |
| **Graylist / Whitelist** (`boGray` / `boWhite`) | Symbol → epoch ms, held one week. |
| **Edges** (`boTop`, `boBottom`) | Two booleans. |
| **Groups and retries** (`boGroups`, `boInvTop`, `boInvBottom`, `boScanN`, `boValidH`, `boMaxRetry`) | Three booleans and three numbers. |
| **Bundles and conds.** (in `condOrders`) | The host's order records with tag `breakout`, kind `top` / `bottom` and a `candidate` carrying the position's stamps and `_tpPct` / `_slPct`: bundle `bo` for a pair, no bundle (and `candidate._boOne`) for a single-edge cond. |

Settings from earlier versions that this one no longer uses (`boInvert`, the Inversion on / off toggle, converted to the two edge buttons on load, `boFund` and `boChg` (entry sorting, replaced by Groups), `boBoth`, `boWhip`, `boCont`, `boFundHigh`, `boFundLow`, `boFundHi`, `boFundLo`, `boFundCull`, `boPollSec`, `boWinH`, `boBreaks`, `boWatch`, the older retry store `boRetry`, and the older scoring, flow and tally stores) are deleted from a saved config on load; `boMaxWatch` is carried over as `boMaxBundles` first. Cond. orders left by earlier versions (tags `whipsaw`, `continuation`, `whipsaw + continuation`, or `breakout` with no bundle and no `_boOne` stamp) are cancelled on load. A closed trade carrying the old `_boVol`, `_boHist`, `_boWhip` or `_boCont` fields keeps them, and they are ignored.

### Breakout Internals

- **Hooks**: `init` (config defaults including the edge defaults, cleanup, and the `registerRoleBadge` provider), the scan stage `bo-batch` (a `runScan` wrapper on a host without stages), `pseudoWatchCondOrders` (its wrapper also runs `_boSync`, `_boGuard`, `_boSettle` and `_boExpire`) and `cancelCondOrder` (a wrapper that calls `_boWrongWay` when one of its single-edge conds. is cancelled with a reason starting `worst case reached`). Declares `after: ['sunchaser', 'everwinter']`.
- **Bundles**: `_boPrep` reads the candles, moves and filters; `_boPlace` builds and places the orders (two as a bundle, or one regular cond. with one edge; with two it cancels the first if the second is refused); `_boBatch` fills the slots; `_boExpire` cancels bundles older than **Order life**; `_boGuard` cancels them all at Max Positions; `_boSync` cancels the leftovers of earlier versions and, with Breakout Mode off, the bundles. `_boIs(o)` identifies one of its orders (a bundle leg: tag `breakout`, bundle `bo`; or a single-edge cond.: tag `breakout`, no bundle, `candidate._boOne`), `_boPend()` counts the tickers holding one.
- **Retry**: `_boSettle` keeps `boRedo`; `_boWrongWay(o)` adds a wrong-way cancel to it; `_boMaxRetry()` reads the limit and `_boCapRetries(sym)` drops a ticker that is over it; `_boRedoN()` is the counter and `_boRedoTip()` the hover list.
- **Edges**: `_boEdges()` (falls back to the side's default if neither edge is on) and `_boEdgeSet(side)`.
- **Groups**: `_boGroupScan`, `_boRec`, `_boZ` / `_boZV`, `_boScreen`, `_boCluster`, `_boRank`, `_boGroupOrder`, `_boSamplesOrder`, `_boValidMs`, the samples' `_boLive` / `_boTop` / `_boPrune` / `_boAgeTxt`, `_boConTxt` / `_boSkip` (log text), `_boSnapRead` / `_boSnapWrite` / `_boSnapClear` and the table's `_boGroupRows` / `_boGroupTip` / `_boGroupMeta` / `_boMirrorRows` / `_boMirrorTip` / `_boFiltTxt`. **Inversion**: `_boInvEdges` / `_boInvOn` / `_boInvEdgeSet(side)`, `_boRoleKey(role)` (a stored role as it applies now), `_boRoleCount()` (standing bundles per role) and `_boRoleTxt()` (the win / loss line). `_boSamples` holds the samples in memory (newest first) and `_boGroups` the newest.
- **Badge**: `registerRoleBadge` reads `_boEdge` and `_boTry` off a position and returns **TOP** or **BOTTOM**, with **R1**, **R2**… added for a retry and **INV** for an inverse entry (`_boRole`).
- **Leverage**: `_boLev` uses `resolveEffectiveLeverage` where the host has it (PseudoWinter), else `leverage`.

### localStorage Keys

Breakout keeps its state in the bot's config (`pw_v1` / `pc_v1`), except the group scan samples, which have a key of their own so the config's storage stays small.

| Key | Contents |
|---|---|
| `pw_v1` | PseudoWinter: cfg, positions, sess, closedTrades, bot timestamps, symbolBanlist, condOrders |
| `pw_v1_log` | PseudoWinter activity log (capped at 300 entries) |
| `__pw_plugins_v1` | PseudoWinter plugin manifest: per plugin its id, name, version, load-order and conflict metadata, `idb: true` and the source size. An entry stays whole until IndexedDB has returned its source on a later boot (see **Plugin source storage**) |
| `pc_v1` | PseudoChaser: same structure as pw_v1 |
| `pc_v1_log` | PseudoChaser activity log |
| `pw_v1_bo_groups` / `pc_v1_bo_groups` | Breakout's group scan samples: a layout version and the newest samples that fit 300 KB (older ones are left out of the save, not out of memory), each with its time, its groups (name, ticker count, average and volume correlation, each ticker's correlation and its correlation with the rest of the group as a whole), its inverse sets and its inverse counts; every sample but the newest is saved without per-ticker volume figures. Restored on load when Groups is on and the layout version matches (an older layout is dropped), with expired samples expunged; deleted when Groups is turned off; not part of an export, and a full reset leaves it (the next scan adds to it) |
| `__pc_plugins_v1` | PseudoChaser plugin manifest, same structure as `__pw_plugins_v1` |
| IndexedDB `__ew_plugins_pseudowinter` / `__ew_plugins_pseudochaser` | Plugin sources (object store `src`, keyed by plugin id), one database per bot. Not localStorage, so outside its quota |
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
- **Host hooks**: `placeCondEntry` validates and calls `_condSubmit(order)`, a no-op in the simulation, and `pseudoWatchCondOrders` runs from `pseudoWatchPositions` (one run at a time) for `_pseudo !== false` orders. The cond. card header renders `_roleBadge(o)`, so a role-badge provider can read the order and its `candidate`. `_condPrices`, `_condHit`, `_condKlines`, `_condKlineHit`, `_condResolve`, `_condWhiplashCheck`/`_condWhiplashAudit` and `_condGapAudit` are shared with the live plugins. **Bundles**: `_condSlots()` counts orders without a bundle plus distinct `symbol|bundle` pairs and is what `placeCondEntry` and the card header compare with **Max Cond. Orders**; `_condBundles()` and `_condBundleRows(b)` feed the bundle card; `_condCancelSiblings(o)` cancels the rest of `o`'s bundle (reason `bundle sibling`) and is called by `_condTrigger` right after it removes the order and by the live plugins' fill handlers; `_condKlinesRecent(sym)` shares the whiplash audit's kline read. `bailAll` calls `cancelAllCondOrders` first.
- **Fill**: `_condTrigger(o, at)` removes the order first, cancels the rest of its bundle, then opens through `pseudoOpenShort`/`pseudoOpenLong` with `candidate._condFill` used in place of the last price (and left off the position's copied fields). `at` back-dates `openedAt` and `_lastSeenAt`.
- **Live order**: EverWinter/SunChaser replace `_condSubmit` and `pseudoWatchCondOrders` and wrap `cancelCondOrder`. `_condSubmit` runs the entry checks (the position check reads the symbol set from the last pre-scan position sync while it is fresh, and only falls back to a per-symbol `position/list`), sets leverage (skipped when the same value was set for that ticker within the hour) and posts `POST /v5/order/create` as a GTC Limit order, not reduce-only, with `triggerPrice` = `price` = target, `triggerBy` LastPrice and `triggerDirection` 1 or 2. Qty is `minNotional / target` snapped. Because the limit sits at the trigger, an entry on the continuation side (Chaser at the top, Winter at the bottom; where Breakout's TOP order sits on Chaser and its BOTTOM order on Winter) can trigger with price already past the limit and rest until a retrace, while the fade side (where the other order of a Breakout bundle sits) fills as price moves into it. Live fills bypass `_condTrigger`, so `_ewCondFilled` / `_scCondFilled` call `_condCancelSiblings` themselves.
- **Live watcher**: one `GET /v5/order/realtime` (up to 5 pages) every `ewCondListSec` seconds (default 15, no UI; every tick while a cond. is within **Whiplash Proximity** of its trigger), with a missing order looked up in `realtime` then `order/history` and dropped after 3 polls if found in neither. `Filled` hands `avgPrice` to the open function as `_condFill` with `_condQty`, which skips the entry guards, then builds TP, SL and DCA orders as usual. Worst case cancels on the exchange, and if the cancel is refused because the order filled, the position is tracked instead. Live cond. prices come from the WS feed when it has a read, otherwise one REST ticker per symbol on the same adaptive interval as open positions (**Price Poll Interval** doubling while flat, 60 s cap, back to base near a trigger).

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
