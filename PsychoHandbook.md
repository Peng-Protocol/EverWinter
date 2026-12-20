# Psycho Handbook

A plain-language guide to every menu, button, and setting in PsychoWinter — what it does, and why you'd reach for it.

---

## 1. The Layout

On a phone or narrow window, you get four tabs at the top: **CONFIG** (gear), **POS** (a square split into four smaller squares, one of them outlined), **TRADES** (three horizontal bars of different lengths, like a chart), and **LOG** (a pin). Tap one to switch. Only one is visible at a time. The icons are tinted to the bot's accent color: red on PsychoWinter, green on PsychoChaser.

On a desktop-sized window, the tabs disappear and three buttons show up in the top-right corner instead: **CONFIG**, **TRADES**, **LOG**, with the same icons as the tabs. These control two side panels that flank a permanent center column — **Open Positions** always sits in the middle and never moves.

Here's how the side panels work: the left slot is always preferred. A newly opened panel takes the left slot if it is free, otherwise the right slot. If both are taken, it replaces the left one. Click an already-open panel's button again and it closes, handing its space back to the center column.

By default, Config sits on the left and Log sits on the right, with Trades tucked away until you ask for it.

---

## 2. Top Bar

- **PSYCHO / LIVE pill** — shows which mode you're in. Grey "PSYCHO" means pseudo (paper) trading; red "LIVE" means real orders are going out.
- **Balance** — live mode only. Your Bybit wallet balance (realized, no floating uPnL folded in). Not polled continuously — refreshed at the start of each scan cycle and after every position close, so it stays reasonably current without adding an extra call to the fast position-watch loop.
- **ON / INACTIVE pill** — whether the scan loop is currently running.
- **SYNC** — only appears if your browser has muted the background audio keepalive. Tap it to resume.

---

## 3. Config Menu

The config menu is where every dial and switch lives, organized into three collapsible sections: **Sizing**, **Scanning** and **Order Execution**. All three start collapsed every time the app launches; tap a section header to expand it. A few conventions hold throughout:

- **Help text hides behind "?"** — each setting's explanation sits behind a small **?** button next to its label. Tap it to show or hide the text.
- **Indentation shows the stack** — a setting nested under a toggle is indented with a guide line to its left: one step in for a sub-setting of a feature, two steps for a sub-setting of a sub-setting (Anti-Martingale → Dynamic Anti-Martingale → Reset After). Indented settings only appear while their parent is on.
- **Info charts sit behind chevrons** — the DCA Ladder, AMa Ladder and TP Schedule tables are collapsed by default. Tap the header (the ▶ chevron) to open one.

### Config Lock

Every setting is **locked by default** when you open the app — this is intentional, so a stray tap doesn't change something mid-session. Look for the lock button at the bottom of the config list: **🔒 CONFIG LOCKED** / **🔓 CONFIG UNLOCKED**. Tap it to toggle. Starting the scan relocks everything, but you can unlock again while the bot is running to adjust settings live. A few settings stay fixed for the whole run because open positions' ladders and margin floors are built from them: Leverage, Base Notional, DCA Stages, DCA Multiplier, Entry TP ROI and the API key and secret. Stop the scan to change those.

### Sizing

Everything about how big positions are, how they scale, and where they exit. It is split into four groups.

#### Position Sizing

| Setting | What it does |
|---|---|
| Leverage | Leverage applied to every position. |
| Base Notional | The size of the very first entry on a new position. Every DCA add scales up from this. |
| Max Positions | The ceiling on how many positions can be open at once. Scanning pauses automatically when you hit it. |

The **DCA Ladder** table underneath shows exactly what each stage will cost at your current settings — trigger price, notional, margin, and running total — before you commit to anything. It is collapsed behind a chevron by default, and also lists the add-trigger percentages.

#### Display & History

| Setting | What it does |
|---|---|
| Compact View Columns | A slider from 1 to 8 (default 3): how many tiles sit side by side in the compact position view. Fewer columns give wider tiles, more columns fit more positions on screen. See the Positions Menu section. |
| Keep Old Records | **On by default.** Changes how closed trades roll up in the Trades menu: instead of keeping a fixed number of recent trades, trades are kept as individual cards until they are older than a set number of days. See the Trades Menu section. |
| ↳ Max Record Age | Appears while Keep Old Records is on. A slider from 1 to 30 days (default 7): trades older than this fold into the Period Rollup. Moving the slider doesn't roll anything up on the spot; the change applies on the next trade close. |

#### DCA

Governs what happens when a position moves against you.

| Setting | What it does |
|---|---|
| Stages | How many DCA adds are queued beyond the initial entry. A slider from 1 to 7, default 3. The stage boxes on position cards follow this number. |
| Multiplier | How much bigger each successive add is than the one before it. A number field from 1.5× to 100× (default 2×). |
| Stop-Loss Distance | How far past the **last** DCA stage's trigger price the stop-loss sits, as a percent of price (not ROI). Default 3, range 0.1–50. For a short bot the SL sits above the final stage's trigger, for a long bot below it. It still only arms once the last stage has filled; before that, the card shows where it will land. The line under the field converts it to a distance from the original entry for the current ladder. Locked while the bot runs, like the rest of the DCA ladder. Replaces the old fixed rule (105% ROI on the final margin, measured from the average entry); a position with fewer stages now has a correspondingly closer SL. |
| Delay Multiplier | Minutes of DCA delay per stage: once a stage fills, the next one is placed after *filled stage × multiplier* minutes (default 5, range 1–240, so 5, 10, 15…). First Order Delay counts as stage 1. A queued stage that price has already passed is bumped 3% and retried after *attempts × multiplier* minutes. A change applies to timers started afterwards. |
| Force Close | A hard time limit, 6–72 hours (default 48). Any position still open past it is closed regardless of anything else. |
| First Order Delay | A sub-feature of DCA Delay, **off by default**. Normally Add1 rests on the book from the moment a position opens, and only later stages wait on the DCA delay. With this on, Add1 is held back too: it is not placed until price has blown through its trigger. The stage 1 delay count then starts, and when it settles Add1 is placed at the price of that moment (3% beyond it, never nearer than the original trigger), with the later stages shifted by the same ratio so the ladder keeps its shape. While it waits, Add1 shows as queued on the position card. Locked while the bot runs. |
| Anti-Martingale (AMa) | On by default. An alternate laddering mode — adds as price falls, no take-profit until the final AMa stage. If the price reverses and a normal DCA add fires instead, AMa cancels and the position falls back to a regular take-profit. In live mode, only the next AMa stage rests on the exchange; claiming a stage arms the next one one ladder step from the current price (not from the entry), so unplaced stages don't hold Operational Balance. The next stage is armed when the app sees the fill, so a closed app can miss it. |
| ↳ AMa Orders | How many AMa stages to build. A plain numeric field (default 7) — with DAMa off, this is just the fixed order count for every new position. With DAMa on, it becomes the cap DAMa's count scales up toward, so a run of deep closes can't pile up an unreasonable number of resting exchange orders. |
| ↳ Escalation Multiplier | Sizes each AMa stage as Base Notional × multiplier^stage, like the DCA multiplier. Default 1x keeps the adds flat; DAMa uses it too. |
| ↳ Dynamic Anti-Martingale (DAMa) | A sub-toggle under AMa. Instead of always building the full ladder, the AMa order count for a new position follows the **Win Skew**: over the last 40 closed positions, all the profit divided by all the profit plus all the loss, as a percent (50% if nothing has been won or lost yet). Each position counts at its net PnL — single trades, and loss-absorption cards once closed at their combined PnL; roll-ups and still-open absorption cards are ignored. Above 95% the position gets the whole AMa Orders cap; from 95% down to 5% the count scales evenly down to 1 order; below 5% it gets no AMa at all and opens as a normal DCA position with its usual TP. With fewer than 3 positions closed it uses 1 AMa order. The skew is global across the bot instance (not per-symbol), and only ever decides the count at the moment a position opens — positions already running are never resized. Config shows the current Win Skew and what the next open will use. On by default. |
| ↳ Close Best AMa on Flip | A sub-toggle under AMa, on by default. Whenever a position flips from AMa to DCA (a DCA add fires and cancels its AMa), the best *other* position still in AMa — the one with the highest uPnL — stops laddering: its remaining AMa orders are aborted (cancelled on the exchange in live mode) and its normal TP is set, the same fixed USDT target off its initial margin (fee floor included) that any position gets. That target is the minimum; if the position is already past it, it closes straight away instead. One position per flip. Its close is recorded as a normal TP close, flagged as an AMa close, so the `#AMa #AMa` search includes it. If a DCA then fires on that position, it goes back to being an ordinary DCA position. |

Under the AMa settings, the **AMa Ladder** table (behind its own chevron) lays out each AMa stage the same way the DCA Ladder does.

In live mode, DCA and AMa adds rest on Bybit as real conditional (trigger)
orders rather than being watched for locally — the exchange enforces the
add and fires it even if this tab is closed or your connection drops. The
CONDITIONALS panel (see the Log Menu section) still shows the same
information either way.

Because the exchange fires those orders, the app only has to notice that
one filled. It does that by checking Bybit's execution history, and it only
asks once price has reached that stage's trigger. After every scan loop it
also checks every pending stage once, to catch a wick that touched a
trigger and came back between position-watch ticks. Binary-style positions
with no DCA or AMa orders make no such checks at all.

**Operational Balance Cap** — an optional ceiling on how much balance the bot
commits, **on by default** ($500). Usage is the sum of three things: margin in
open positions, margin in resting conditional orders (DCA and AMa), and
unrealized losses. Profit never offsets it. The buffered ceiling is the
balance minus the buffer (10% by default, so $450 on $500). The buffer only sets
where adds start being shrunk or held and where Scaling Down starts. It never
triggers a bail; only the Operational Balance itself does.

- **New entries:** a scan stops opening once a new position (base order, Add1
  and the first AMa stage) wouldn't fit under the ceiling.
- **Bail for room:** if a scan is blocked by the ceiling while total uPnL is positive, the best-PnL position is closed at market, then the next best, until a new entry fits or total uPnL is no longer positive.
- **DCA adds:** every stage is checked before it's placed. If the full stage
  would cross the ceiling, it's shrunk to land just under it. If even a
  shrunk add falls below the exchange's minimum order size, the stage is held
  and retried every 30 seconds instead of placing a dust order. A held stage
  shows **Bal. Excd** on the position card, compact tile and CONDITIONALS panel.
- **Losses in the buffer:** if net unrealized losses push usage over the buffered
  ceiling, Scaling Down trims or closes positions until usage is back under it. It never
  trims your last open position this way.
- **Balance bail:** only if usage is still over the Operational Balance after
  Scaling Down has done what it can (or with Scaling Down off, as soon as it goes
  over). The scan is switched off and every position is closed at market. This
  applies even while the scan is stopped.

- *Operational Balance* — the ceiling, in dollars. Toggle off to disable
  and let DCA escalate unbounded instead.
- *Buffer* — how far under the Operational Balance entries, DCA adds and Scaling Down hold usage, as a percent (default 10, range 0.1–10).

Help-text wording (behind the **?** buttons) throughout this section is bot-specific: Chaser's copy describes long-side mechanics (adds trigger below entry, AMa scales into price rises), Winter's describes the short-side mirror — cleaned up after some leftover short-biased phrasing survived Chaser's initial port.

#### Take Profit

| Setting | What it does |
|---|---|
| Entry TP ROI | The return-on-margin target for the take-profit order, before any DCA adds happen. |
| Whiplash Proximity | Pseudo-mode only. When price gets this close to target, a delayed check runs to make sure a fast move didn't tag the target without the app noticing. |

The **TP Schedule** table (behind a chevron, collapsed by default) shows the target ROI and price-move percentage for every stage.

### Scanning

This is the entry logic: what the bot looks for and how often it looks.

| Setting | What it does |
|---|---|
| Change Threshold | How big a 24h price swing (up or down) a ticker needs before it qualifies as a candidate. |
| Per Cycle | How many qualifying tickers get randomly picked each scan. |
| Scan Interval | How often a new scan cycle runs. |
| Re-entry Cooldown | How long a symbol stays off-limits after one of its positions closes. |
| Ticker Cache | Reuses the last full market fetch instead of re-pulling everything every cycle — safe to leave on since the change threshold doesn't need fresh-to-the-second data. |
| REST Polling | Fetches position prices over REST instead of the live price feed. **On by default** (v1.13.3 / v1.10.3 and later). Only one source runs at a time: with this on, position prices come from REST polling and the WebSocket is closed; turning it off closes the REST calls and prices come from the WebSocket feed alone, which costs almost no bandwidth. Turn it off if you'd rather run on the WebSocket. While it's on, each symbol is polled at the base interval and backs off (up to 60 s) while its price is flat. The default only applies to a config that has never saved this setting; a saved choice is kept. |
| WS fallback | Not a setting. If the WebSocket hasn't updated a symbol for 60 s (quiet tickers can go that long), that symbol is fetched over REST, at most one round per 60 s. |

### Order Execution

This section holds the **Mode** switches at the top, followed by the settings for how live orders are sent. It follows Config Lock like every other section.

#### Mode

| Setting | What it does |
|---|---|
| Live Trading | Off = pseudo mode, phantom capital, no API key needed. On = real orders placed on Bybit — requires an API key and secret. |
| API Key / Secret | Your Bybit credentials. Only needed for live mode. |
| Testnet | Routes live orders to Bybit's testnet instead of the real exchange. |

#### Order Routing

Controls how live orders are sent. It only matters in live mode; pseudo mode ignores it. Winter sells to open and buys to close; Chaser mirrors that.

**Limit** here means a limit order priced *through* the last price by an offset, so it normally fills like a market order. A positive offset is through the price (marketable); a negative offset sits passively inside it. **Market** sends a market order. A **try** is one limit order: it waits for a fill, then gets cancelled and re-sent at a fresh last price.

**Open**

| Setting | What it does |
|---|---|
| Limit entry / Market entry | Toggle. Default Limit. |
| Limit offset | Distance through last price, in %. Default 0.1, range −2 to 5. |
| Limit tries | Limit orders to attempt before the fallback (or giving up). Default 1, range 1–20. |
| Fill timeout per try | How long each try waits for a fill before it's cancelled. Default 10 s, range 2–120 s. |
| Fall back to market | After the limit tries go unfilled, send one market order. Default on. Off: give up on the entry. |
| Cooldown after failed open | How long a symbol is skipped after an entry that placed an order but never filled. Default 15 min, 0–240. A rejected order doesn't trigger it. |

An entry also checks the exchange first. If Bybit already shows a position on that symbol, the entry is skipped and logged, so the app never stacks an order on a position it isn't tracking.

**Close**

Applies to full closes the bot sends itself: manual, force close and similar. It doesn't apply to exchange-native TP and SL fills, which Bybit fills on its own. **Bail All always closes at market**, whatever these are set to.

| Setting | What it does |
|---|---|
| Limit close / Market close | Toggle. Default Limit (reduce-only). |
| Limit offset | Distance through last price, in %. Default 0.1, range −2 to 5. |
| Limit tries | Reduce-only limit orders before the fallback. Default 10, range 1–100. |
| Reprice interval | Time between tries. Default 10 s, range 2–120 s. After the fallback, market closes repeat at most every 4 s. |
| Fall back to market | After the limit tries go unfilled, close with a reduce-only market order, repeated until flat. Default on. Off: keeps repricing the limit until the position is flat. |

**Group closes**

| Setting | What it does |
|---|---|
| Batch size | Bail All closes this many positions at once, then the next batch. Default 5, range 1–20. 1 closes strictly one at a time. A close that fails is logged and doesn't stop the rest of its batch. |

With the defaults, a close that hasn't filled after ten limit tries (about 100 s) goes to market. Each close is sized from what the exchange actually holds, so a partial fill carries over to the next try. If the exchange rejects five close orders in a row, the close gives up with an error in the log and the position stays open. A long repricing close also holds up the position-watch loop while it runs, which is a reason to keep Close tries modest.

### Bot Controls

- **Scaling Down** (under Operational Balance Cap, on by default) — closes positions at market in two cases: when a DCA on an open position would be shrunk or paused (it closes others until the add fits at full size), and when losses push usage into the buffer (it closes until usage is back under the buffered ceiling). **Best positions first** (default) starts with the highest uPnL and moves on to losers from the smallest loss; **Worst positions first** starts with the largest loss. If closing everything else still wouldn't make a DCA fit, nothing is closed for it. New entries are then blocked until usage, plus every queued next DCA, leaves room for a new one. These closes show as `trim` in Trades. **Mode** defaults to Book wide, which first trims one base margin at a time across positions and closes them only once none can be reduced further.
- **Margin Leveling** (on by default) — the bot works out the average margin of the open positions. Any position whose margin is past that average by more than 100% (adjustable) is cut: once every 15 minutes (adjustable) that it stays past it, 25% of its margin (adjustable) is closed at market, but never less than one base margin and never so much that less than one base margin is left. The clock starts when the position first goes past the average, restarts after each cut, and resets if the position drops back under. It does not matter whether the position is in profit or loss. Each cut is added to the position's absorption card (marked `LVL`), the position's TP is re-targeted to its smaller margin, and it needs at least 3 open positions to ever trigger at the default 100% (with fewer, no position can be more than double the average). In live mode, resting DCA orders keep the size they were placed with. While a cut is pending on a position, its card's Margin line alternates every 5 seconds between the margin and an orange countdown with the PnL the cut would realize — the loss it absorbs shows negative (e.g. `Abs -$0.12 · 12:34`). The countdown only appears once the watcher has noticed the position is past the limit, so it can lag the moment it crossed by a watcher pass. Hovering TOP DCA in the Stats menu shows a small popup with the average margin, the highest position's margin and the cut limit, coloured orange when that position is over the limit and will be cut, green when it is not, grey when the feature is off or fewer than 2 positions are open.
- **Cap usage** — the Conditionals header in Stats shows current and peak usage: open margin, resting conditionals and net unrealized loss. Clear Stats resets the peak.
- **START SCAN / STOP SCAN** — starts or stops the scanning loop, meaning new entries. While the app is open, open positions are still watched and, in live mode, synced with the exchange whether or not the scan is running. Disabled for live mode until an API key and secret are entered.
- **SCAN NOW** — forces an immediate scan cycle without waiting for the interval. Only available while the bot is running.

---

## 4. Positions Menu (center, always visible)

Each open position gets a card. The header row shows the ticker and any status badges: **SHORT** (direction), **DCAx** (current stage), **FORCE** (past its deadline, closing).

Inside the card:
- **Entry / Mark** — current mark price, and the entry price — which, once a position has DCA'd at least once, alternates every 5 seconds between **Avg Entry** (the current averaged entry across all filled stages) and **Orig Entry** (the very first fill, before any adds). Before any DCA fires it's just a plain **Entry**, no cycling.
- **uPnL / ROI** — unrealized profit or loss, in dollars and as a percentage of margin.
- **TP / SL row** — shows the take-profit, or a live stop-loss (**SL**, which blinks once every stage has filled).
- **Margin** — capital committed to this position.
- **Funding row** — cycles through three states every five seconds: the funding fee paid or received so far, a live countdown to the position's next funding round (pulled straight from the exchange for that specific ticker, so it's accurate to whatever interval that symbol actually runs on), and the current funding rate itself — colored green when it's presently working in your favor (positive, since shorts collect on positive funding) and red when it's costing you.
- **Age** — how long the position has been open.
- **Stage boxes** — a small grid with one box for the entry (0) plus one per configured DCA stage, in two rows — so 3 stages shows 4 boxes, 7 stages shows 8. Fewer boxes means wider boxes: the grid always fills the card's width, and with an odd box count the last one spans both columns. Each box shows whether that stage is triggered, currently active, queued, or missed (AMa positions show their own AMa boxes instead). The AMa row stretches or shrinks its column count to fit however many orders that particular position has — a single-order DAMa position shows one pill filling each row, while a high average compresses into more, narrower pills instead of overflowing. This count is fixed at the moment the position opened and won't change even if DAMa's score moves afterward (see the DAMa entry above).
- **Progress bar** — visual read on how close price is to the next stage boundary.
- Below the card: a DCA-retry countdown (if one is pending) and a running countdown to this position's forced close deadline.

The header above the cards gives you:
- A **PnL / DCA / Mgn** sort toggle to reorder the list.
- The current open count against your max.
- Collective **uPnL**, total **allocated** margin, and — while running — a countdown to the next scan. The **allocated** text is also a semi-secret switch for the compact view (below).
- A ticker search box with an **ISOLATE** button to filter the list down to one symbol.

### Compact view

Click the **allocated** text in the header to turn every position card into a short tile, and click it again to go back. The choice is remembered between sessions. The idea is a minimal view that fits many more positions on screen at once. The sort toggle and the ISOLATE filter still apply.

Each tile shows:
- The ticker.
- **TP** and **SL** prices. TP shows the current target, or the projected AMa target while an AMa ladder is mid-way. SL always shows the price, dimmed until the final stop-loss is actually armed.
- **uPnl** in dollars, green or red.
- **Margin** committed to the position.
- **Age** at the bottom left: how long the position has been open.
- **DCA stage dots** at the bottom right, one per stage — the entry plus the configured stage count, so 3 stages shows 4 dots. They use the same colors as the full card's stage boxes: a lit dot is a stage that has triggered or is armed, the current stage glows, and a hollow dot hasn't been reached. AMa positions show one dot per AMa order.

Everything else (entry and mark prices, ROI, funding, progress bar, countdowns, badges) is hidden in this view. The **Compact View Columns** slider in Config > Sizing sets how many tiles sit side by side.

A small **Peng Protocol 2026** watermark sits centered at the bottom of the Positions menu.

---

## 5. Trades Menu

A running history of closed trades, most recent first. Trades from the same batch event get grouped into rollup cards (Period Rollup, Force Rollup, Swap, Funding, etc.) showing net PnL, win count, average duration, and best/worst performers for that batch, rather than flooding the list with dozens of individual lines. A **CLEAR** button wipes the closed-trade history.

**Search.** Type in the bar at the top and press Enter (or tap ISOLATE); tap ✕ CLEAR to go back to everything.

- A ticker shows that ticker's trades and the rollups it appears in.
- `#DCA0`, `#DCA1` and so on show only trades that closed at that DCA stage.
- `#cut` shows every loss absorption card (the card a position gets once any of it has been cut away). `#cut #pending` keeps only the cards whose position is still open, `#cut #closed` only the finished ones. `#pending` or `#closed` on their own mean the same as with `#cut`.
- `#win` and `#loss` show only positions that closed net positive or net negative. A trade that closed at exactly zero is in neither.
- `#AMa1`, `#AMa2` and so on show only trades whose highest AMa stage was that number. Add `#AMa` to keep every trade that closed while still in AMa (closed on the AMa take-profit, on the TP set by Close Best AMa on Flip, or closed some other way after at least one AMa fill and with no DCA ever firing). Add `#AMa` twice, `#AMa #AMa`, to keep only the successful AMa trades — closed on AMa in profit. `#DCa` instead keeps the ones that reached an AMa stage but closed with DCA. `#AMa2 #AMa`, `#AMa2 #AMa #AMa` and `#AMa2 #DCa` split the AMa2 trades those ways. Each also works on its own, across all AMa stages. A trade that closed in AMa shows its AMa stage (for example `AMa3 · TP`) where other trades show their DCA stage, and its reason is whatever really closed it — a TP, a bail and so on, never "AMa". The stage always follows how the position actually closed: closed on an AMa target (or still in AMa) shows the AMa stage; if it reached an AMa stage but a DCA fired and took over, it shows the DCA stage instead. Loss absorption cards follow the same rule — being cut or leveled never changes which stage a close shows.

Terms can be combined with spaces (`#DCA2 #loss`), and capitals don't matter. Rollup cards only keep totals for a mix of positions, so `#` searches leave them out.

**Pages.** Each page holds up to 40 entries, newest first. The **▲** and **▼** buttons above and below the list move to newer or older pages, and each only shows when there is a page in that direction. A new search starts on page 1.

Closed trades are stored in the browser's IndexedDB (not localStorage), separately for pseudo and live mode. Trades saved by older versions in localStorage move across automatically the first time the bot loads. If IndexedDB isn't available in your browser, the bot falls back to localStorage.

How old trades roll up depends on **Keep Old Records** (Config > Sizing):
- **On (default):** every trade stays as its own card until it is older than **Max Record Age** (7 days by default). Older trades, and older Force Rollups, fold into the single Period Rollup card, but only when a new trade closes, and only one record per close: the oldest expired record is folded in and the rest wait for later closes. Nothing rolls up on a timer, when the bot loads, or when old records or an export are loaded, so a stale history stays as it is until trades start closing again. A trade with no recorded close time counts as old. With a busy book, 7 days can mean a long list of cards.
- **Off:** the newest 100 trades stay as individual cards and everything older folds into the Period Rollup.

Switching Keep Old Records off resumes the 100-trade cap, so the next close rolls up everything beyond the newest 100.

In live mode, the headline PnL on a closed-trade card is Bybit's own reported
figure for that close, not a locally calculated estimate. The Funding line
underneath is still the app's own running estimate of funding paid/received
over the position's life — shown separately, not added into the headline
number, since the two are tracked independently and aren't meant to be
reconciled against each other.

Each card also carries a **DCA** line listing the price of every DCA fill the position went through, in order, and, for positions that had AMa adds, an **AMa** line right under it listing the price of every AMa fill the same way. The DCA line shows only DCA fills and the AMa line only AMa fills; a line is left out when there is nothing to list. In pseudo mode these are the ladder trigger prices; in live mode they are the exchange's average fill prices. Positions that predate fill recording show their ladder trigger prices instead.

In pseudo mode, every close also pays an estimated trading fee, shown as a **Fees (est.)** line on the card and already subtracted from the headline net PnL. The entry is charged at the lower maker rate and the exit at the higher taker rate. Roughly one close in three is hit with a random 2–3× multiplier, and that chance of a heavier hit grows as your session win rate climbs. This is deliberate: a paper book that pays only flat fees flatters itself, and the multiplier keeps the sim closer to what live fills actually cost. Treat a pseudo result as credible only after fees. Live closes show no estimate, because the exchange charges the real fee.

---

## 6. Log Menu

This is the analytical sidebar — a stack of live-updating panels, followed by the activity log itself.

- **CONDITIONALS** — every position with a pending DCA order or an AMa ladder: what it's set at, what's queued behind it, and when the next one places. AMa positions list first with their unlocked stage (AMa 2/7) and next AMa order. Inside the dropdown, a row of tall blocks shows how many positions sit at each DCA level and, below it in green, each AMa level. A block lights up when a position sits there, brighter the more it holds; empty levels stay hollow. The summary's common line shows the most common DCA stage or the most common AMa stage, whichever leads.
- **SESSION** — trade count, wins, losses, net PnL, win rate, force closes for the current session — plus peak and current allocation: your utilized margin adjusted for floating uPnL (a loss deepens it, a profit trims it). Peak tracks the all-time high; current shows where you sit right now. Watch peak allocation for new highs as a read on whether the bot is ever concurrently over-committing. The **Session** timer underneath starts at your first START SCAN and keeps counting while you hold positions, including time with the app closed. It halts after 2 Scan Intervals with no positions, no scans and no closes, works out that point afterwards if the app was asleep, and carries on when activity resumes. The circular-arrow button beside it (which restarts it from zero), Clear Stats or CLEAR ALL reset it. Each mode, pseudo and live, has its own.
- **OPEN NOW** — your best and worst position by uPnL, and whichever position has DCA'd the furthest.
- **ACTIVITY LOG** — the full scrolling event log: every open, close, DCA fire, funding settlement, and warning, timestamped.

### Danger Zone

Sits above the Activity Log so it's never scrolled out of view when opened.

- **Export ▾** — three separate downloads:
  - *Config* — just your settings, for backing up or transferring a setup.
  - *Positions* — open positions, closed-trade history, session stats, and the peak-allocation record.
  - *Activity Log* — the full event log as a plain-text file.
- **Import State** — loads a previously exported Config or Positions file back in.
- **Clear Stats** — wipes session stats and trade history. Peak Allocation is left untouched, since it's meant to be a durable record.
- **CLEAR ALL** — a full wipe: positions, trades, stats, logs, and the peak-allocation record. Cannot be undone.
- **Reset Config** — restores every setting to its default and saves it. Live Trading, Testnet and your API key and secret are kept, so a reset can't strand you in the wrong mode or wipe your credentials. Positions, trades and stats are untouched (that's Clear Stats and CLEAR ALL). New defaults added by an update only reach an existing install this way; saved settings are otherwise kept as they are. Disabled while the scan is running.
- **BAIL ALL POSITIONS** — closes every open position immediately at market, for profit or loss, ignoring the Order Execution close settings. Only appears when you have positions open.

---

## 7. A Note on Modes

Pseudo and Live are tracked completely separately — separate positions, trade history, session stats, and peak-allocation record. Flipping the Live Trading toggle saves whichever mode you're leaving and loads the other's saved state. Estimated fees apply only in pseudo mode; live mode relies on the exchange's own figures.

---

## 8. Known Quirks & Safeguards

A few behaviours worth understanding, since they're easy to mistake for bugs.

### Funding countdown accuracy depends on the exchange, not the app

The funding countdown shown on each position card is only as fresh as the last time that symbol's funding time was fetched from the exchange. It's seeded once when a position opens and only re-synced after that round actually settles — so if a symbol's funding schedule changed mid-position (rare, but exchanges do this occasionally), the countdown won't reflect that until the next settlement.

### A "margin mismatch" warning in the log isn't necessarily a bug

Each time live mode syncs with Bybit (before and after every scan loop), it
compares what Bybit actually holds for each open position against what the
app's own bookkeeping expects, and logs a warning if they drift apart by
more than a few percent. This is a
detection mechanism, not an auto-corrector — nothing gets changed
automatically when it fires. Most of the time this means a fill landed at
a slightly different size or price than assumed and is worth a look; it's
not itself an indication that anything urgent went wrong.

### Exchange-side fills show up at scan boundaries

In live mode the app reads the whole book from Bybit twice per scan cycle: once just before the scan and once just after it. It does not poll in between. Take-profits, stop-losses and DCA fills that happen on the exchange are therefore reconciled at the next boundary, at most one Scan Interval later. In the meantime the position card can show stale size or entry, and the closed trade appears when the sync catches it. Closes the app sends itself, and DCA/AMa fills once price reaches the trigger, are noticed immediately.

With the scan stopped the app keeps syncing, once when it opens and then every Scan Interval. Nothing runs while the app is closed. Browsers only allow the background keepalive to start after you have tapped or pressed a key in the app at least once.

### Timers can fire a little late

Countdowns shown in the app — DCA Delay, the DCA retry timer, the Margin Leveling countdown and similar — can run out a few seconds before the action actually happens, and a new countdown (such as a cut timer) can appear a little after the moment its condition was met. This is a known quirk, not a fault. All of them are checked by the position watcher, which works through the open positions one after another and, in live mode, makes several exchange calls for each. A timer that expires mid-pass is acted on when the watcher reaches that position, and a pass that is still running ignores new triggers until it finishes (a pass stuck on a slow exchange call can hold up new ones for up to 30 seconds). The delay grows with the number of open positions and with slow exchange responses,, but the action still happens once the watcher gets to it.

### DAMa's count isn't the same thing as a position's order count

The "next open uses N orders" figure in Config moves as positions close, because the Win Skew of the closed positions moves with them. A specific open position's actual AMa order count, on the other hand, was locked in the instant that position opened and never changes again. So it's normal (and not a bug) to see Config's figure disagree with the pill count on a position that's been open a while — the position is showing what the count *was* when it opened.

Since the count comes from the last 40 individual closed-trade records, records that have been folded into a roll-up no longer count, so after a quiet stretch with Keep old records on the count can fall back to 1 until 3 new closes are in.

### An AMa position's TP shows a projected price with no percent

While an AMa position is mid-ladder (any stage before the last one fills), there's genuinely no active TP yet — that's intentional, not a bug. It shows the final AMa stage's precomputed target price with **(n/a)** in place of a percent. The price is a real number (computed from the entry price the moment the position opened), but the percent depends on the ladder actually completing — if a DCA add fires first, AMa cancels and a normal TP takes over instead, so the projection shown at stage 0 is a target, not a settled figure.

### Illiquidity and Stablecoin filter 

The 24-hour price change restriction in the scan loop (governing the gainer/loser pool qualification threshold via `psychoChangePct`) is **3%**. This is a hardcoded value with no config UI, it works well enough for filtering out illiquid tickers and stablecoins, though if the former prove troublesome in live mode then an additional order-count filter will be required. 