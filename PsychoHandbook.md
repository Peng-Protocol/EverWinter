# Psycho Handbook

A plain-language guide to every menu, button, and setting in PsychoWinter — what it does, and why you'd reach for it.

---

## 1. The Layout

On a phone or narrow window, you get four tabs at the top: **CONFIG** (gear), **POS** (a square split into four smaller squares, one of them outlined), **TRADES** (three horizontal bars of different lengths, like a chart), and **LOG** (a pin). Tap one to switch. Only one is visible at a time. The icons are tinted to the bot's accent color: red on PsychoWinter, green on PsychoChaser.

On a desktop-sized window, the tabs disappear and three buttons show up in the top-right corner instead: **CONFIG**, **TRADES**, **LOG**, with the same icons as the tabs. These control two side panels that flank a permanent center column — **Open Positions** always sits in the middle and never moves.

Here's how the side panels work: the first panel you open takes the left slot, the second takes the right slot. Open a third, and it bumps whichever panel is in the left slot; open a fourth, and it bumps the right one. The pattern repeats — left, right, left, right — forever. Click an already-open panel's button again and it closes, handing its space back to the center column.

By default, Config sits on the left and Log sits on the right, with Trades tucked away until you ask for it.

---

## 2. Top Bar

- **PSYCHO / LIVE pill** — shows which mode you're in. Grey "PSYCHO" means pseudo (paper) trading; red "LIVE" means real orders are going out.
- **Balance** — live mode only. Your Bybit wallet balance (realized, no floating uPnL folded in). Not polled continuously — refreshed at the start of each scan cycle and after every position close, so it stays reasonably current without adding an extra call to the fast position-watch loop.
- **ON / INACTIVE pill** — whether the scan loop is currently running.
- **SYNC** — only appears if your browser has muted the background audio keepalive. Tap it to resume.

---

## 3. Config Menu

The config menu is where every dial and switch lives, organized into four collapsible sections: **Sizing**, **Scanning**, **Order Execution** and **Risk**. All four start collapsed every time the app launches; tap a section header to expand it. A few conventions hold throughout:

- **Help text hides behind "?"** — each setting's explanation sits behind a small **?** button next to its label. Tap it to show or hide the text.
- **Indentation shows the stack** — a setting nested under a toggle is indented with a guide line to its left: one step in for a sub-setting of a feature, two steps for a sub-setting of a sub-setting (Loss Absorption → Outlier Acceleration → Outlier Threshold). Indented settings only appear while their parent is on.
- **Info charts sit behind chevrons** — the DCA Ladder, AMa Ladder and TP Schedule tables are collapsed by default. Tap the header (the ▶ chevron) to open one.

### Config Lock

Every setting is **locked by default** when you open the app — this is intentional, so a stray tap doesn't change something mid-session. Look for the lock button at the bottom of the config list: **🔒 CONFIG LOCKED** / **🔓 CONFIG UNLOCKED**. Tap it to toggle. Starting the scan relocks everything, but you can unlock again while the bot is running to adjust risk settings live. A few settings stay fixed for the whole run because open positions' ladders and margin floors are built from them: Leverage, Base Notional, DCA Stages, DCA Multiplier, Entry TP ROI and the API key and secret. Stop the scan to change those.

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
| ↳ Max Record Age | Appears while Keep Old Records is on. A slider from 1 to 30 days (default 7): trades older than this fold into the Period Rollup. Moving the slider doesn't roll anything up on the spot; the change applies on the next trade close or the periodic check. |

#### DCA

Governs what happens when a position moves against you.

| Setting | What it does |
|---|---|
| Stages | How many DCA adds are queued beyond the initial entry. A slider from 1 to 7, default 3. The stage boxes on position cards follow this number. |
| Multiplier | How much bigger each successive add is than the one before it. A number field from 1.5× to 100× (default 2×). |
| Stop-Loss Distance | How far past the **last** DCA stage's trigger price the stop-loss sits, as a percent of price (not ROI). Default 3, range 0.1–50. For a short bot the SL sits above the final stage's trigger, for a long bot below it. It still only arms once the last stage has filled; before that, the card shows where it will land. The line under the field converts it to a distance from the original entry for the current ladder. Locked while the bot runs, like the rest of the DCA ladder. Replaces the old fixed rule (105% ROI on the final margin, measured from the average entry); a position with fewer stages now has a correspondingly closer SL. |
| First Order Delay | A sub-feature of DCA Delay, **off by default**. Normally Add1 rests on the book from the moment a position opens, and only later stages wait on the 5-minute delay. With this on, Add1 is held back too: it is not placed until price has blown through its trigger. The usual 5-minute count then starts, and when it settles Add1 is placed at the price of that moment (3% beyond it, never nearer than the original trigger), with the later stages shifted by the same ratio so the ladder keeps its shape. While it waits, Add1 shows as queued on the position card. Locked while the bot runs. |
| Anti-Martingale (AMa) | An alternate laddering mode — flat-sized adds as price falls, no take-profit until the final AMa stage. If the price reverses and a normal DCA add fires instead, AMa cancels and the position falls back to a regular take-profit. In live mode, every AMa stage is placed as a resting order on the exchange the moment the position opens, rather than one at a time — the whole ladder is meant to keep working even if the app is closed, since any stage can be the one that fires next. |
| ↳ AMa Orders | How many AMa stages to build. A plain numeric field (default 7) — with DAMa off, this is just the fixed order count for every new position. With DAMa on, it becomes the cap DAMa's score scales up toward, so a hot streak can't pile up an unreasonable number of resting exchange orders. |
| ↳ Dynamic Anti-Martingale (DAMa) | A sub-toggle under AMa. Instead of always building the full ladder, the order count for a new position tracks a running streak score: +1 per profitable close, −1 per loss, floored at 1. The score is global across the whole bot instance (not per-symbol), and only ever decides the count at the moment a position opens — positions already running are never resized. If nothing closes for a configurable idle window (default 6h), the score resets to 1. |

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

**Operational Balance Cap** — an optional ceiling on DCA escalation, **on by
default** ($250). The DCA ladder normally grows exponentially (each stage some
multiple of the last), which can run unbounded if price keeps moving
against you. With this on, every DCA stage is checked against your total
allocated margin minus collective floating uPnL before it's placed — if
the full-size stage would push that figure above your set balance, the
add is shrunk down to land just under it instead (1% under, by default).
If even a shrunk add would fall below the exchange's minimum order size,
that stage is skipped entirely and retried periodically — it doesn't
place a dust order. This only mediates DCA adds; AMa and Second Wind
ladders aren't affected by this cap.
- *Operational Balance* — the ceiling, in dollars. Toggle off to disable
  and let DCA escalate unbounded instead.
- *Buffer* — how far under the ceiling a shrunk add targets, as a percent (default 1, range 0.1–10).

The same balance figure sets the scale for the **Sacrifice** and **Cascade** thresholds in Risk, which are expressed as a percentage of it. With the cap off, both of those sit idle.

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

Applies to full closes the bot sends itself: manual, force close, cascade, sacrifice and similar. It doesn't apply to exchange-native TP and SL fills, which Bybit fills on its own, or to partial trims such as Loss Absorption and Outlier Deceleration, which stay market orders. **Bail All always closes at market**, whatever these are set to.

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
| Batch size | Bail All closes this many positions at once, then the next batch. Default 5, range 1–20. 1 closes strictly one at a time. A close that fails is logged and doesn't stop the rest of its batch. Cascade and Sacrifice always close one position per cycle, so they don't use it. |

With the defaults, a close that hasn't filled after ten limit tries (about 100 s) goes to market. Each close is sized from what the exchange actually holds, so a partial fill carries over to the next try. If the exchange rejects five close orders in a row, the close gives up with an error in the log and the position stays open. A long repricing close also holds up the position-watch loop while it runs, which is a reason to keep Close tries modest.

### Risk

This is the largest section — it holds the safety nets that manage a book once positions start losing. It's split below by mechanism. Each mechanism is its own option, and a setting marked ↳ is nested under the one above it.

**Force Close**

| Setting | What it does |
|---|---|
| Force Close | A hard time limit. Any position still open past this many hours gets closed regardless of anything else. Usually the Laggard mechanism fires first. |

**Laggard Check**

| Setting | What it does |
|---|---|
| Laggard Check | Designates one open position at a time as "the laggard": the one responsible for absorbing the book's collective drawdown. It closes once its own numbers clear, exiting on its own **EDa TP** (the price where its ED reaches zero) rather than the regular TP. |
| ↳ Age Mode | Picks the laggard by which position is oldest, instead of which has DCA'd the most. |
| ↳ Profit Offset | How patient the laggard's exit target is. Positive numbers widen it, negative numbers make it trigger-happy. |
| ↳ Laggard Absorption | If the laggard's numbers hit zero but it's still net negative, this bleeds the position down gradually instead of force-closing it outright, buying time for a reversal. The laggard is picked and checked every 5s alongside the rest of the position watch loop, but a cut only fires once every 5 minutes, each one trimming 5% of the laggard's remaining size until it's fully drained. |

**Loss Absorption**

| Setting | What it does |
|---|---|
| Loss Absorption | Trims the worst-losing position at market at a regular interval, which shortens every time it fires (and resets if the position recovers). Paused while a DCA add is in flight, since that add might fix the problem on its own. |
| ↳ Absorption Trigger Threshold | How deep a loss needs to be (as a multiple of base margin) to count as "deep enough" to trim. Numeric input field (0.05× steps, max 10×). Default 2.5×. |
| ↳ Outlier Acceleration | If a position's margin or loss stands out from the rest of the book, absorption locks to its fastest interval and defers any cut too large to digest cleanly in one go. |
| ↳↳ Outlier Threshold | How far a position has to stand out from the average of everything else to count as an outlier. Outlier Deceleration uses it too. |
| ↳ Accelerated Absorption | Speeds up the absorption interval progressively through the first few DCA stages, then resets and re-accelerates after a Second Wind event. |

**Outlier Deceleration**

| Setting | What it does |
|---|---|
| Outlier Deceleration | Nudges an outlier's margin up gradually each cycle, sizing it toward the book average. In live mode, this places a real market order and updates average entry from the exchange-confirmed fill (price and quantity), the same way DCA and AMa adds do — not from a pre-order price estimate. Each add still gets a short settling window afterward before another one is considered on the same position, since the exchange needs a moment to catch up before the next margin check. It uses the Outlier Threshold set under Loss Absorption → Outlier Acceleration to decide what counts as an outlier. It never regrows a position that Laggard Absorption has shed, and it waits while Loss Absorption is still trimming a position (see Cut kinds below). |

**Debt Recovery**

| Setting | What it does |
|---|---|
| Debt Recovery | A position that Loss Absorption has cut gets a personalized recovery target instead of its original take-profit: the normal target plus the loss those cuts realised, so it isn't forced to reach the original ROI to close in the green. Only Loss Absorption cuts count as debt. Laggard Absorption cuts don't (see Cut kinds below). |
| ↳ Laggard Precedence | Off by default. When on, laggard rules win over a Debt Recovery position's recovery target: if the laggard's ED is negative, its RC TP is ignored everywhere (card, hit check, exchange TP) and normal laggard handling applies: an absorption cut if Laggard Absorption is on and the laggard is in loss, otherwise an exit on its EDa TP. While ED is positive, the Debt Recovery lock holds. |

**Second Wind**

| Setting | What it does |
|---|---|
| Second Wind | **Off by default.** If the final DCA stage fills but absorption has already shrunk the position below where it "should" be at that stage, the stop-loss is delayed and the stage count is recalibrated so new adds can still queue from the current price. |

Outlier Deceleration, Debt Recovery and Second Wind are separate options from Loss Absorption — switching Loss Absorption off doesn't switch them off. Debt Recovery and Second Wind still only have something to act on once losses have actually been absorbed off a position.

**Sacrifice**

| Setting | What it does |
|---|---|
| Sacrifice | A loss tripwire on the whole book. When collective uPnL is worse than the threshold, it closes positions one at a time, worst uPnL first, until collective uPnL is back inside the threshold. One close per cycle; every cycle re-checks with the loser gone. While it's active, scans and new opens are held. Positions in Debt Recovery are the last it touches. |
| ↳ Trigger Threshold | A percentage of the Operational Balance Cap (Sizing → DCA). Default 2.5, range 0.1–100. Sacrifice runs while collective uPnL is worse than minus this share of the cap — at the default $250 cap, a floating loss of $6.25. If the cap is off, Sacrifice stays idle and the setting shows a warning. Under the field, one line estimates the margin a single position would be using by the time that loss lands: `$#.## Margin at Trigger · DCA# · -$#.## loss` — at the default 2.5 and a $250 cap, the loss reads -$6.25. It assumes one position carries the whole threshold loss on its own, then walks your DCA ladder (stages, multiplier, leverage, base notional, and the Operational Balance Cap's shrinking of adds) to find the stage that position would have reached. If a lone position's stop-loss would land before it could ever reach the threshold, the line reads `SL lands first · one position never trips` instead — Sacrifice then only trips when several positions bleed together. The line only appears while the cap is on. It's an estimate off the pure DCA ladder: loss absorption, fees and lot rounding aren't factored in, and neither is the Position Floor. |
| ↳ Position Floor | Sacrifice won't close positions if doing so would drop you below this many open at once. Default 5, range 1–20. |

**Cascade**

| Setting | What it does |
|---|---|
| Cascade | Sacrifice's mirror, for a book that's deep in profit. When collective uPnL is above the threshold, it banks winners one at a time, best uPnL first, until collective uPnL is back inside the threshold. The gains feed the laggard's payback like any other close. One close per cycle; after a close, a refill scan runs, at most once every 5 minutes. The laggard and Debt Recovery positions are never banked. |
| ↳ Trigger Threshold | A percentage of the Operational Balance Cap. Default 0.2, range 0.1–100. Cascade runs while collective uPnL is above this share of the cap — $0.50 at the default $250 cap. If the cap is off, Cascade stays idle and the setting shows a warning. |
| ↳ Close Min ROI | The profit floor a position must clear (ROI on its own margin) before Cascade may bank it. Default 3%, range 0.1–10. |

**Retired settings.** Retraction (and its threshold), Position Cascade Trigger, the PPC Escalation Multiplier, and the old multiplier-based Sacrifice and Cascade thresholds no longer exist. Anything left over from an older saved config or an imported Config file is ignored, and both new thresholds start at 2.5%.

### Bot Controls

- **START SCAN / STOP SCAN** — starts or stops the scanning loop. Disabled for live mode until an API key and secret are entered.
- **SCAN NOW** — forces an immediate scan cycle without waiting for the interval. Only available while the bot is running.

---

## 4. Positions Menu (center, always visible)

Each open position gets a card. The header row shows the ticker and any status badges: **SHORT** (direction), **DCAx** (current stage), **FORCE** (past its deadline, closing), **DEBT RECOVERY** (winning back losses that Loss Absorption cut), **2ND WIND** (recalibrated final stage), **LAGGARD** (currently the book's designated absorber).

Inside the card:
- **Entry / Mark** — current mark price, and the entry price — which, once a position has DCA'd at least once, alternates every 5 seconds between **Avg Entry** (the current averaged entry across all filled stages) and **Orig Entry** (the very first fill, before any adds). Before any DCA fires it's just a plain **Entry**, no cycling.
- **uPnL / ROI** — unrealized profit or loss, in dollars and as a percentage of margin.
- **TP / SL row** — shows whichever exit target currently governs the position: normal TP, a Debt Recovery target (**RC TP**), a laggard-adjusted target (**EDa TP** — only appears when Laggard Absorption is disabled, or while a laggard is exiting; see Nuances of Laggard Absorption below), or a live stop-loss (**SL**, which blinks once every stage has filled).
- **Margin** — capital committed to this position.
- **Funding row** — cycles through three states every five seconds: the funding fee paid or received so far, a live countdown to the position's next funding round (pulled straight from the exchange for that specific ticker, so it's accurate to whatever interval that symbol actually runs on), and the current funding rate itself — colored green when it's presently working in your favor (positive, since shorts collect on positive funding) and red when it's costing you.
- **Age** — how long the position has been open.
- **Stage boxes** — a small grid with one box for the entry (0) plus one per configured DCA stage, in two rows — so 3 stages shows 4 boxes, 7 stages shows 8. Fewer boxes means wider boxes: the grid always fills the card's width, and with an odd box count the last one spans both columns. Each box shows whether that stage is triggered, currently active, queued, or missed (AMa positions show their own AMa boxes instead). The AMa row stretches or shrinks its column count to fit however many orders that particular position has — a single-order DAMa position shows one pill filling each row, while a long streak compresses into more, narrower pills instead of overflowing. This count is fixed at the moment the position opened and won't change even if DAMa's score moves afterward (see the DAMa entry above).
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
- **TP** and **SL** prices. TP follows the same precedence as the full card (Debt Recovery target, then laggard-adjusted target, then a projected AMa target, then the normal TP). The one exception: when Laggard Precedence has lifted a laggard's Debt Recovery lock, the laggard-adjusted target wins over the RC TP. SL always shows the price, dimmed until the final stop-loss is actually armed.
- **uPnl** in dollars, green or red.
- **Margin** committed to the position.
- **Age** at the bottom left: how long the position has been open.
- **DCA stage dots** at the bottom right, one per stage — the entry plus the configured stage count, so 3 stages shows 4 dots. They use the same colors as the full card's stage boxes: a lit dot is a stage that has triggered or is armed, the current stage glows, and a hollow dot hasn't been reached. AMa positions show one dot per AMa order.

Everything else (entry and mark prices, ROI, funding, progress bar, countdowns, badges) is hidden in this view. The **Compact View Columns** slider in Config > Sizing sets how many tiles sit side by side.

A small **Peng Protocol 2026** watermark sits centered at the bottom of the Positions menu.

---

## 5. Trades Menu

A running history of closed trades, most recent first. A loss-absorption card stays pinned to the top while its underlying position is still open, since that card keeps updating as new cuts land and shouldn't get buried under unrelated closes on other positions. The moment that position closes, the card jumps to the very top as the newest result, rather than staying where its first cut was logged. Trades from the same batch event get grouped into rollup cards (Period Rollup, Force Rollup, Cascade, Swap, Funding, etc.) showing net PnL, win count, average duration, and best/worst performers for that batch, rather than flooding the list with dozens of individual lines. A **CLEAR** button wipes the closed-trade history.

**Search and paging.** A search bar at the top works like **ISOLATE** in the Positions menu: type a ticker and press Enter (or tap ISOLATE) to show only that ticker's trades, absorption cards and the rollups it appears in; tap ✕ CLEAR to go back to everything. To keep the page light, only the first 40 entries are drawn. A **more ▾** line at the bottom, with a count of how many are shown, loads 40 further each time you tap it. Isolating a ticker resets the list to its first 40.

Closed trades are stored in the browser's IndexedDB (not localStorage), separately for pseudo and live mode. Trades saved by older versions in localStorage move across automatically the first time the bot loads. If IndexedDB isn't available in your browser, the bot falls back to localStorage.

How old trades roll up depends on **Keep Old Records** (Config > Sizing):
- **On (default):** every trade stays as its own card until it is older than **Max Record Age** (7 days by default). Older trades, and older Force Rollups, fold into the single Period Rollup card. It is checked on every trade close and every 10 minutes. A trade with no recorded close time counts as old. With a busy book, 7 days can mean a long list of cards.
- **Off:** the newest 100 trades stay as individual cards and everything older folds into the Period Rollup.

Switching Keep Old Records off resumes the 100-trade cap, so the next close rolls up everything beyond the newest 100.

In live mode, the headline PnL on a closed-trade card is Bybit's own reported
figure for that close, not a locally calculated estimate. The Funding line
underneath is still the app's own running estimate of funding paid/received
over the position's life — shown separately, not added into the headline
number, since the two are tracked independently and aren't meant to be
reconciled against each other.

Each card also carries a **DCA** line listing the price of every DCA (and AMa) fill the position went through, in order. In pseudo mode these are the ladder trigger prices; in live mode they are the exchange's average fill prices. Positions that predate fill recording show their ladder trigger prices instead.

In pseudo mode, every close also pays an estimated trading fee, shown as a **Fees (est.)** line on the card and already subtracted from the headline net PnL. The entry is charged at the lower maker rate and the exit at the higher taker rate. Roughly one close in three is hit with a random 2–3× multiplier, and that chance of a heavier hit grows as your session win rate climbs. This is deliberate: a paper book that pays only flat fees flatters itself, and the multiplier keeps the sim closer to what live fills actually cost. Treat a pseudo result as credible only after fees. Live closes show no estimate, because the exchange charges the real fee.

---

## 6. Log Menu

This is the analytical sidebar — a stack of live-updating panels, followed by the activity log itself.

- **CONDITIONALS** — every position with a pending DCA order: what it's set at, what's queued behind it, and when the next one places.
- **DEBT RECOVERY** — positions currently running on a recovery target instead of their original take-profit, with how much debt they carry and how far they are from clearing it.
- **SESSION** — trade count, wins, losses, net PnL, win rate, force closes, and cascade count for the current session — plus peak and current allocation: your utilized margin adjusted for floating uPnL (a loss deepens it, a profit trims it). Peak tracks the all-time high; current shows where you sit right now. Watch peak allocation for new highs as a read on whether the bot is ever concurrently over-committing.
- **LAGGARD** — the position currently designated to absorb the book's debt, its target, and how close it is to clearing.
- **OPEN NOW** — your best and worst position by uPnL, and whichever position has DCA'd the furthest.
- **ACTIVITY LOG** — the full scrolling event log: every open, close, DCA fire, absorption cut, funding settlement, and warning, timestamped.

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

### Scans pause while Sacrifice is active

**The behaviour:** while collective uPnL is past the Sacrifice threshold, the scan opens nothing, and the check also runs between opens inside a scan cycle, so a cycle already under way stops early. Sacrifice itself closes only one position per cycle, so a deep drawdown can mean several cycles with no new entries while it works through the losers.

**Why opening can't make it worse:** a freshly opened position starts at roughly zero uPnL, so it can't tip the book over the threshold the way it could when Sacrifice keyed off allocated margin. The hold simply stops the bot adding fresh positions into a book that is already past its loss limit. Cascade has no such hold; only Sacrifice pauses scanning.

### The digestibility cap isn't user-configurable

Loss Absorption won't crystallize a loss bigger than roughly 2.5× base notional in a single cut — it defers oversized cuts rather than take them all at once. Unlike the trigger thresholds, this ceiling is a fixed internal safety clamp, not exposed as a setting.

### Sacrifice and Position Floor can disagree with a deep-red book

If collective uPnL is past the Sacrifice threshold but you're also sitting at or below your configured Position Floor, Sacrifice won't close anything — it stays "active" (blocking new scans) without actually trimming. This is intentional: the floor exists to stop Sacrifice from closing you down to nothing, but it does mean a book can sit stuck until a position closes on its own (take-profit, stop-loss, or a manual bail) or the market moves back inside the threshold.

### Sacrifice and Cascade need the Operational Balance Cap

Both thresholds are a percentage of the Operational Balance figure itself (not the buffered ceiling). With the cap turned off, or set to zero, neither can compute a threshold and both sit idle; each shows a warning under its threshold field while that's the case.

### Sacrifice doesn't spare the laggard

Sacrifice picks the position with the worst uPnL, and that is often the laggard. It will close the laggard like any other position, cutting short whatever Laggard Absorption or its EDa TP was doing. Cascade works the other way: it never banks the laggard or a Debt Recovery position.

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
not itself an indication that anything urgent went wrong. It deliberately
skips checking a position for a few seconds right after Outlier
Deceleration adds to it, since the exchange needs a moment to catch up
and would otherwise be flagged as "drifted" when it's actually just lagging.

### Exchange-side fills show up at scan boundaries

In live mode the app reads the whole book from Bybit twice per scan cycle: once just before the scan and once just after it. It does not poll in between. Take-profits, stop-losses and DCA fills that happen on the exchange are therefore reconciled at the next boundary, at most one Scan Interval later. In the meantime the position card can show stale size or entry, and the closed trade appears when the sync catches it. Closes the app sends itself, and DCA/AMa fills once price reaches the trigger, are noticed immediately.

If the scan is stopped, no sync runs at all, so anything that happens on the exchange while the bot is stopped is picked up the next time you start it.

### Absorbed Loss' impact on net PnL

An open loss-absorption card pins to the top of the trades menu and keeps updating as it absorbs, rather than sinking down among unrelated closes — but it still isn't done until the underlying position actually closes. Absorbed loss is added to net PnL as soon as it's absorbed, so read a card's full history rather than judging performance off a single cut.

### Absorption cuts carry their own estimated fees

In pseudo mode every absorption cut (Loss Absorption and Laggard Absorption) pays an estimated fee on the **cut size alone**: the entry charged at the maker rate on the size cut away, the exit at the taker rate at the cut price. The random 2–3× multiplier from Trades applies to each cut's fee the same way it does to any close. The final close then pays only on the size still open at that moment, so nothing is charged twice and nothing is charged on the whole position per cut. Cut fees come off session PnL as each cut lands, and the absorption card's **Fees (est.)** line shows the total with a cuts / final breakdown. The fees also feed the maths: the lost value behind every position's ED / EDa TP is net of each cut's fee and of each final close's fee, and Debt Recovery's debt (so the RC TP) includes the fees of Loss Absorption cuts, so a position has to win back the cost of its own cuts. Laggard Absorption cuts aren't debt, so their fees reach the book only through ED. Live mode skips all estimates, as the exchange charges the real fees.

### Cut kinds

Every absorption cut is tagged with who made it, and the three features treat the two kinds differently:

- **Loss cut** (Loss Absorption): the position carries that loss as its own debt. Debt Recovery raises its exit target by the cut loss, and the normal TP target gets the same add-on.
- **Laggard cut** (Laggard Absorption): the book carries that loss, spread over the other positions' lost value, so it is *not* the laggard's debt. A laggard that has only been laggard-cut gets no Debt Recovery target, isn't locked by it, and keeps being cut on schedule until it's drained or recovers. Its trade card marks these cuts **LAG**.
- **Outlier Deceleration** never adds margin back to a position Laggard Absorption has shed, and holds off on a position Loss Absorption is still trimming (below its trigger). Once the position recovers, deceleration can resume, and Debt Recovery re-aims the target from the new margin.

A position can carry both kinds. Only its loss cuts count toward Debt Recovery. Cuts saved before kinds existed count as loss cuts.

### Nuances of Laggard Absorption

**Important divergence from Debt Recovery:** with Laggard Absorption on (the default), the laggard's exit target stays the normal TP — its ED number only decides whether a cut or a force-close fires, it never retargets the exit. The EDa TP (a widened, laggard-specific exit target, shown as **EDa TP** in the TP/SL row) only comes into play if Laggard Absorption is turned off, letting the laggard force-close against a more patient target instead of cutting into it. Debt Recovery's target (RC TP), by contrast, always applies once Loss Absorption has cut a position, with no such toggle. The one exception is Laggard Precedence, which lets a laggard's EDa TP take over from the RC TP once its ED is negative.
  - *Why it's merged rather than a separate toggle:* this reflects a bulk-churn, cascade-oriented style of running the book — often the goal is a handful of wins across a sea of open positions to seed a cascade, and in that mode a laggard holding the book back on a widened target works against the strategy. Rather than add a second dial, EDa TP retargeting was folded into the same toggle as absorption: absorption on favors bulk churn (cut the laggard down, keep cascading), absorption off favors patience (park the laggard on a wider target and let it ride).
  - *In live mode*, when Laggard Absorption is off and EDa TP is active, it isn't a local-only number — `liveReconcileTp` mirrors it to the exchange every tick via Bybit's native take-profit (`/v5/position/trading-stop`), the same path used for normal TP, Debt Recovery's RC TP, and AMa's final-stage TP. So the laggard's real resting TP order on the exchange moves with it, matching what you'd see in simulation.

**How a laggard exits on its EDa TP**

The EDa TP is the price at which the laggard's ED would be exactly zero, worked out from the profit or loss the ticker has sat through plus the realised results of the positions closed around it. It is recalculated every tick (and again whenever another position closes), so it moves with the book. When enough profit has been banked elsewhere, the zero-ED price can sit at or beyond break-even, meaning the laggard is allowed to leave flat or slightly red.

  - *The regular TP never closes a laggard that has an EDa TP.* In simulation the EDa TP is the only target that counts for it, matching what live mode already pushes to the exchange.
  - *When ED reaches zero or below* and the laggard isn't being cut by Laggard Absorption (absorption off, or the laggard isn't in loss), it exits as a laggard close on its EDa TP: in simulation it fills at the EDa TP price, in live mode it closes reduce-only at market. There's a short grace delay first, and ED is checked again afterwards: if the price has moved back and ED is positive again, the laggard keeps running on the updated EDa TP instead of closing.
  - *With Laggard Precedence on and the laggard in Debt Recovery,* a negative ED lifts the recovery lock. The RC TP is ignored and the EDa TP is calculated and pushed to the exchange in its place. If ED goes positive again, the lock holds again and the RC TP governs.

### DAMa's score isn't the same thing as a position's order count

Once DAMa is on, the score shown in Config is a *live, constantly moving* number — it changes on every close, anywhere in the book. A specific open position's actual AMa order count, on the other hand, was locked in the instant that position opened and never changes again, even if the score moves wildly afterward. So it's normal (and not a bug) to see the Config panel's "next open uses N orders" figure disagree with the pill count on a position that's been open a while — the position is showing what the score *was* when it opened, not what it is now.

This also means a position opened right at a high streak keeps its larger order count even if the streak immediately resets to 1 afterward (idle timeout, a loss, etc.) — and conversely, a position opened at the score's floor of 1 stays a single-order AMa position for its whole life, even if the book goes on a long winning streak right after.

### An AMa position's TP shows a projected price with no percent

While an AMa position is mid-ladder (any stage before the last one fills), there's genuinely no active TP yet — that's intentional, not a bug. It shows the final AMa stage's precomputed target price with **(n/a)** in place of a percent. The price is a real number (computed from the entry price the moment the position opened), but the percent depends on the ladder actually completing — if a DCA add fires first, AMa cancels and a normal TP takes over instead, so the projection shown at stage 0 is a target, not a settled figure.

### DAMa's idle-reset check is lazy, not a timer

The 6-hour (configurable) reset isn't a background countdown — it's checked once per tick and once whenever a position opens. In practice this means the reset fires within a few seconds of the window elapsing during normal operation, but if the scan loop itself is stopped (not just idle — actually stopped), the check doesn't run at all until you start it again, so the score can sit stale past the configured window while the bot isn't running.

### Illiquidity and Stablecoin filter 

The 24-hour price change restriction in the scan loop (governing the gainer/loser pool qualification threshold via `psychoChangePct`) is **3%**. This is a hardcoded value with no config UI, it works well enough for filtering out illiquid tickers and stablecoins, though if the former prove troublesome in live mode then an additional order-count filter will be required. 