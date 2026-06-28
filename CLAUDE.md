# FX Engine — Project Context for Claude Code

## What This Is

FX Engine is a single-file HTML/CSS/JS forex execution dashboard deployed at `https://bamdadx.github.io/fx-engine/` (GitHub repo: BamdadX/fx-engine). It translates Elliott Wave analyst PDFs into actionable fresh-entry verdicts for a flat account — zero open positions, every pair evaluated from scratch each cycle.

**Brand name: FX Engine** — never use "OpenClaw" (retired).

## Architecture

- **Single file:** `index.html` — no build step, no framework, no dependencies beyond Google Fonts CDN
- **Hosting:** GitHub Pages, main branch, root directory
- **Live prices:** Frankfurter ECB API (primary) → exchangerate.host (fallback); gold via gold-api.com
- **Updates:** Manual overwrite of index.html each analyst cycle

## Data Sources

- **Primary (6-pair PDF):** EURUSD, GBPUSD, USDJPY, USDCAD, AUDUSD, USDCHF — analyst: Bamdad Ahmadipour, arrives via Telegram
- **Secondary (gold only):** XAUUSD from ElliottWaveStrategy — always a separate file, never in the main PDF
- **CRITICAL:** User has NO live positions, ever. Always evaluate from flat. Every pair = fresh entry decision.
## Visual Identity

Dark institutional trading terminal aesthetic. Bloomberg-meets-modern-SaaS.

### Fonts
```css
@import url('https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Bebas+Neue&family=DM+Sans:wght@300;400;500;700&display=swap');
```
- **Bebas Neue** — logo, pair names, sidebar numerals
- **Space Mono** — all numeric data, labels, badges, tables
- **DM Sans** — body text, notes

### Color Tokens
```css
--bg: #070b0f;
--surface: #0d1318;
--surface2: #10171e;
--border: #1e2a35;
--border2: #2a3a4a;
--text: #c8d8e8;
--muted: #506070;
--accent: #00c8ff;    /* cyan — brand accent */
--green: #00e87a;     /* buy/profit/enter */
--red: #ff3a5c;       /* sell/invalidation/too-late */
--orange: #ff8c00;    /* warning */
--yellow: #ffd600;    /* caution/conditional */
--purple: #a855f7;    /* reserve */
--elite: #ff6b00;     /* elite confidence tier */
```

### Background
Faint grid overlay: repeating linear-gradients at 44px spacing, opacity 0.018, cyan-tinted, via `body::before`.
## Fresh-Entry Verdict System (MOST IMPORTANT LOGIC)

Two independent axes, never conflated:

### Execution State
- **WAIT** — structure exists, confirmation not triggered
- **PENDING** — setup valid, awaiting retracement or trigger
- **ACTIVE** — confirmation triggered, trade is live
- **MANAGE** — trade deep in profit or advanced

### Fresh-Entry Verdict (flat-account classification)
| Verdict | CSS class | Color | When |
|---|---|---|---|
| ENTER | `fr-enter` | green | Pending order not yet triggered — placing it IS the flat-account action |
| ONLY ON DIP | `fr-cond` | yellow | Valid structure but price lifted off optimal entry — only on pullback |
| TOO LATE | `fr-late` | red | Meaningful move captured (~100+ pips); chasing = poor RR |
| NO TRADE | `fr-no` | muted | Analyst flat/waiting, or count reset with no new trigger |

**Hard rules:**
- Confirmation-First: never enter on bias alone — labeled trigger level required
- Late-Entry Filter: pips-captured vs pips-remaining math, not chart shape
- Pending-order rule: untriggered pending orders are NEVER classified as late
- Arrow shape (straight/bent) is irrelevant — only read the arrow tail (origin)
### Arrow-Origin Cross-Check (secondary)
| Tag | CSS class | Meaning |
|---|---|---|
| AT ORIGIN | `ar-close` | Arrow tail at/near current price |
| MID MOVE | `ar-mid` | Some move already happened |
| FAR ALONG | `ar-far` | Too late |
| NO ARROW | `ar-none` | No projection drawn |

## Pair Card Data Schema

Each pair = one JS object in a `PAIRS` array:

```js
{
  id: 'EURUSD',
  base: 'EUR', quote: 'USD',
  dir: 'SELL',               // BUY | SELL | WAIT
  state: 'ELITE ACTIVE',
  stateCls: 'bd-sell',       // bd-sell | bd-buy | bd-pend | bd-skip
  cardCls: 'b-elite b-sell',
  banner: '🔒 PROFIT LOCK...',
  bannerCls: 'bn-green',     // bn-green | bn-blue | bn-red | bn-orange
  conf: 93,                  // 0-100
  confCls: 'elite',          // elite | high | mid
  confColor: 'var(--elite)',
  rr: 'RR 1:10',
  dec: 5,                    // 5 for most FX, 3 for JPY, 0/2 for gold
  levels: [                  // exactly 4 [label, value, colorClass] tuples
    ['Entry (triggered)', '1.17416', 'c-blue'],
    ['NEW SL — profit lock', '1.16435', 'c-green'],
    ['Locked profit', '≈ +98 pips', 'c-green'],
    ['TP target', '1.11855', 'c-green']
  ],  keyLevel: 1.16435,
  keyLabel: 'SL',
  tp: 1.11855,
  fresh: 'TOO LATE',
  freshCls: 'fr-late',
  freshNote: 'Entry 1.17416 long gone...',
  arrow: 'FAR ALONG',
  arrowCls: 'ar-far',
  arrowNote: 'Arrow tail began at 1.1740 top...',
  note: '"Move SL even lower..."',
  dotCls: 'dt-g'             // dt-g | dt-b | dt-y | dt-o | dt-r
}
```

Gold (XAUUSD): add `noLive: true` — uses raw dollar distance, not pip math.

## Page Structure

```
TOP BAR: Logo | Clock | PDF dates (6-pair + gold separate) | Refresh
ERROR BANNER (hidden unless feed fails)
FLAT-ACCOUNT BANNER (always visible, green)
TICKER: 7 clickable tiles
TABS: Execution | PDF History | Rulebook
  EXECUTION: Cards grid (2-col) + Sidebar (Shortlist, Risk Plan, Live Feed)
  PDF HISTORY: Append-only audit trail table
  RULEBOOK: Static rule cards
FOOTER: disclaimer | PDF date / analyst
```
## Sidebar Panels
1. **Fresh Entry Shortlist** — one line per pair, icon-coded, ranked by actionability
2. **Risk Plan** — €100 fixed risk/trade, 4.5% total cap, lot sizes per pair
3. **Live Feed** — which price source succeeded, reference-not-broker disclaimer

## Live Price Feed

FX (try in order, 8s timeout):
1. `https://api.frankfurter.dev/v1/latest?base=USD&symbols=JPY,CAD,CHF,EUR,GBP,AUD`
2. `https://api.frankfurter.app/latest?from=USD&to=JPY,CAD,CHF,EUR,GBP,AUD`
3. `https://api.exchangerate.host/latest?base=USD&symbols=JPY,CAD,CHF,EUR,GBP,AUD`

Gold (separate):
1. `https://api.gold-api.com/price/XAU`
2. `https://api.exchangerate.host/latest?base=XAU&symbols=USD`

Proximity: FX = `(price - keyLevel) / pip` (pip = 0.01 JPY, 0.0001 others). Gold = raw dollars. Orange highlight within 30 pips.

**CORS note:** Must be hosted on https:// origin. Local file:// will always fail — expected.

## Confidence Bands
- 90%+ → Elite (orange `--elite`)
- 80-89% → High (green `--green`)
- 70-79% → Mid (accent `--accent`)
- 60-69% → Moderate (yellow)
- <60% → Skip

## Risk Model
- €100 fixed risk per trade
- Lot size calculated from entry-to-SL distance per pair
- Total exposure must stay below 4.5%
## Update Workflow

Each new PDF:
1. Parse levels per pair (confirmation, invalidation, TP, RR)
2. Compare delta against prior cycle
3. Re-evaluate ALL pairs from flat (never assume continuity)
4. Update PAIRS array, banners, verdicts, arrows, confidence, notes
5. Append to PDF History table (never delete old rows)
6. Update top-bar dates and sidebar
7. Validate JS syntax (`node --check`)
8. Output as index.html for GitHub Pages

Gold updates independently — has its own date in the top bar.

## What NOT To Do
- Never use "OpenClaw"
- Never invent price levels not in the analyst's chart
- Never let arrow shape influence verdicts
- Never assume user has open positions
- Never carry state forward silently without re-stating changes
- Never treat gold's absence from 6-pair PDF as a gap — it's always separate
- Never assume gold data from the main PDF — it's a different source entirely