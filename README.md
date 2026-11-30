# Solar ROOP — Rooftop Opportunity & Optimization Platform

Rooftop solar decision tool for Maharashtra, Pune first. Three questions, in order:

1. **Opportunity** — what can this roof host, what does it cost after subsidy, what does it save?
2. **Optimization** — is the installed system actually generating what it should?
3. **Impact** — what has the fleet avoided in CO₂ so far?

Every rupee figure traces to a dated MERC / MNRE / MSEDCL / CEA instrument. Nothing is a round number invented for a demo. The UI states this, and each result carries the assumption-set version that produced it.

**Status:** `0.2.0-pilot` — running locally at `https://web.local/solar-roop-pilot/`. Hosting target not yet fixed.

### Portability

The calculation engine deliberately has **no WordPress dependency**: `SROOP_Calculator::calculate(array $input): array` is a pure function over an assumptions array. WordPress currently supplies three things — the page, the database, and the REST transport — and all three sit behind narrow interfaces.

That means the WordPress layer is replaceable, and this repo does not depend on it being the answer. If a full CMS proves heavier than the application justifies, the same `SROOP_Calculator` and the same assumptions file drop into a small PHP service or a static site plus a function endpoint, with `gov-research/` unchanged as the source of truth. Nothing in the tariff, subsidy, or metering logic is written against WordPress APIs.

The tradeoff is explicit: keeping the calculator framework-free costs one extra array boundary today and buys an unconstrained hosting decision later.

## Why the numbers are defensible

The calculator is not a spreadsheet with constants. Each input names its instrument, its effective date, and whether it is **sourced** or **modelled**:

| Input | Value | Source | Kind |
|---|---|---|---|
| Retail tariff, FY 2025-26 → 2029-30 | LT-I(B) slabs, fixed charges, ToD rebates | MERC Order, Case No. 75 of 2025 (25 Mar 2026) | Sourced |
| Surplus export rate | ₹2.82/kWh | MERC Generic RE Tariff, Case 1/SM/2025 and 1/SM/2026 | Sourced |
| Capital subsidy | ₹30,000/kW first 2 kW, ₹18,000/kW third, ₹78,000 cap | MNRE PM Surya Ghar guidelines (from 13 Feb 2024) | Sourced |
| Benchmark cost | ₹50,000/kW first 2 kW, ₹45,000/kW above | MNRE PM Surya Ghar guidelines | Sourced |
| Electricity duty | 16% of energy + fixed + wheeling + FAC | MSEDCL billing FAQ | Sourced |
| Grid emission factor | 0.675 kgCO₂/kWh | CEA CO₂ Baseline Database v22.0 (Aug 2026) | Sourced |
| Monthly generation | 1,450.6 kWh/kWp/yr, Pune, 14% loss | PVGIS | Modelled |
| Roof density, usable fraction | 100 sq ft/kW, 80% usable | — | Modelled |
| Self-consumption split | Monthly energy balance | — | Modelled |
| Tree equivalence | 20 kgCO₂/tree/yr | — | Modelled |

Sourced values are versioned as `mh-fy2026-27-v1` in `solar-roop/includes/assumptions.php` and marked `verified: true`. The three modelled inputs are labelled as modelling in the UI and in `gov-research/CALCULATION_MATRIX_FOR_SOLAR_ROOP.md`.

Full provenance, including instruments deliberately **not** used and values still unverified, is in [`gov-research/GOV_SOURCES_INDEX.md`](gov-research/GOV_SOURCES_INDEX.md).

## Architecture

```mermaid
flowchart LR
  subgraph browser["Browser"]
    UI["pilot.js<br/>3 modules"]
  end
  subgraph wp["WordPress"]
    SC["Shortcode<br/>[sroop_pilot]"]
    REST["REST<br/>sroop/v1"]
    CALC["SROOP_Calculator<br/>framework-free"]
    REPO["SROOP_Repository<br/>dbDelta"]
    DB[("wp_sroop_*<br/>3 tables")]
  end
  UI -->|"fetch JSON"| REST
  SC -->|"renders"| UI
  REST --> CALC
  REST --> REPO
  REPO --> DB
```

`SROOP_Calculator` has no WordPress dependency: it takes an array of assumptions and returns an array. That is the piece that moves to the Hostinger build unchanged.

## Repository layout

```
solar-roop/                     WordPress plugin (the deliverable)
├── solar-roop.php              bootstrap, activation, constants
├── includes/
│   ├── assumptions.php         versioned, effective-dated constants
│   ├── class-calculator.php    calculation engine (no WP calls)
│   ├── class-repository.php    schema + queries, dbDelta migrations
│   ├── class-rest.php          6 routes under sroop/v1
│   ├── class-shortcode.php     UI shell, mtime cache-busting
│   └── class-admin.php         admin page: assumptions + raw impact
├── assets/                     pilot.js, pilot.css
└── tests/test-calculator.php   53 framework-free checks

gov-research/                   source instruments and synthesis
├── GOV_SOURCES_INDEX.md        every source, its status and what it supports
├── MERC_TARIFF_2025_26_TO_2029_30.md
├── SOLAR_ROOFTOP_REGULATIONS_AND_METERING.md
├── PM_SURYA_GHAR_SUBSIDY_AND_PROCESS.md
├── MSEB_MSEDCL_GRID_AND_BILLING.md
├── CALCULATION_MATRIX_FOR_SOLAR_ROOP.md   input → code path → doc section
├── *.pdf                       primary instruments, as downloaded
└── extracted/*.txt             PDF text; doc citations reference these line numbers
```

## Install

Requires PHP 8.1+ and WordPress 6.x+. Developed and verified against WordPress 7.1.5.

```bash
cp -r solar-roop/. /path/to/wp-content/plugins/solar-roop/
```

Activate **Solar ROOP Pilot** in *Plugins*, then create a page containing the shortcode:

```
[sroop_pilot]
```

Activation creates three tables via `dbDelta` (`wp_sroop_calculations`, `wp_sroop_systems`, `wp_sroop_readings`) and stores `sroop_schema_version`. Schema upgrades re-run automatically when the plugin version changes.

No build step, no package manager, no external JS or CSS. The assets are hand-written and load only on the shortcode page.

### Configuration

| Constant | Default | Purpose |
|---|---|---|
| `SROOP_PILOT_PREVIEW` | `true` | Shows raw impact aggregates below the 10-contributor suppression threshold. **Set `false` before public launch.** |

## REST API

Namespace `sroop/v1`, all responses JSON.

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | Plugin version, schema version, assumption-set version |
| `GET` | `/assumptions` | Full active assumption set with source notes |
| `POST` | `/calculate` | Roof area + bill + tariff year → capacity, cost, savings, payback, CO₂ |
| `GET` | `/systems` | Systems for the calling pilot identity |
| `POST` | `/systems` | Create a system |
| `POST` | `/systems/<id>/readings` | Log a generation reading (one per date, upserted) |
| `GET` | `/systems/<id>/series` | Last 90 readings with expected generation per month |
| `GET` | `/impact` | Aggregates: calculations, systems, kWh, CO₂, trees |

Identity is a random token in `localStorage` (`sroop_pilot_id`), sent per request. This is pilot scaffolding, **not** authentication — see Limitations.

Example:

```bash
curl -s -X POST https://web.local/wp-json/sroop/v1/calculate \
  -H 'Content-Type: application/json' \
  -d '{"area_sqft":500,"monthly_bill":4000,"city":"pune","tariff_fy":"2026-27"}' | jq
```

## Verification

Run from `solar-roop/`:

```bash
php -l solar-roop.php && for f in includes/*.php tests/*.php; do php -l "$f"; done
node --check assets/pilot.js
php tests/test-calculator.php
```

Current state (2026-11-30): all PHP files lint clean, JS parses, **53 checks, 0 failures**.

The suite is deterministic and asserts exact sourced values — subsidy bands, per-FY slab totals, the 16% duty composition, net-metering vs net-billing divergence, the 78,000 cap, month-length-correct expected generation, and CO₂ at 0.675. It asserts no WordPress functions, so it runs on any PHP CLI.

Live smoke on the same date, 4 kW reference case at 500 sq ft / ₹4,000 bill:

| Output | Value |
|---|---|
| Annual generation | 5,802 kWh |
| Gross / subsidy / net cost | ₹1,90,000 / ₹78,000 / ₹1,12,000 |
| Annual savings, net metering | ₹51,827 |
| Annual savings, net billing | ₹47,588 |
| Residual annual bill | ₹1,810 |
| Payback | 25.9 months |
| Lifetime CO₂ | 97,915 kg |

## Deployment notes

- **Do not** ship `SROOP_PILOT_PREVIEW = true`.
- The three tables are created on activation. Existing site content, settings, and other plugins are untouched; the plugin owns only its tables and its page.
- Assumptions are code, not options. Changing a tariff means editing `assumptions.php`, bumping `version`, and re-running the tests — every stored result keeps the `assumptions_version` that produced it, so old calculations stay interpretable.

## Limitations

- No authentication. Pilot identity is a browser token; production needs real accounts and per-user authorization on `/systems/<id>/*`.
- Self-consumption uses a monthly energy balance, not an hourly load profile, so ToD slot pricing is not applied to savings.
- Not modelled: current FAC rate, municipal cess, Maharashtra state top-up subsidy, market (non-benchmark) install cost, Grid Support Charges (they begin only once Maharashtra rooftop capacity crosses 5,000 MW).
- Weather is a static monthly PVGIS table, not a live feed.
- No CSV or bill import for readings; no Marathi/Hindi UI; no installer quote flow.

## License

MIT.
