# Changelog

Changes to the public data and documentation that API users should know about. Dates and times are UTC.

## New routes

### 2026-12-20 — MCP: five more tools, registry listing 1.1.0

- The MCP server now exposes a tool for every public read route: `model_rankings` (`/rankings`), `market_index` (`/index`), `new_models` (`/new-models`), `model_retirements` (`/retirements`) and `trending_models` (`/trending`), on top of the nine existing ones. Fourteen read-only tools in all.
- `model_rankings` answers in a compact form by default (without each leaderboard's score distribution); pass `detail: "full"` for it.
- Registry listing updated to version 1.1.0 (description now mentions rankings and the market index).

### 2026-12-03 — MCP: provider ranking and GPU tools in the registry listing

- The MCP server exposes nine read-only tools: `search_models`, `cheapest`, `compare_providers`, `price_history`, `estimate_cost`, `provider_ranking`, `list_gpus`, `gpu_rentals` and `self_host_or_api`.
- `cheapest`, `compare_providers`, `gpu_rentals` and `self_host_or_api` answer in a compact form by default; pass `detail: "full"` for the complete answer.
- Registry listing updated to version 1.0.4 (description now mentions GPU rental prices).

### 2026-10-06 — Self-host or API, and GPU rental prices

- `GET /self-host` (and the MCP tool `self_host_or_api`): is it cheaper to rent GPUs and run an open-weights model yourself, or to use the cheapest API offer? An estimate, hardware rental only. How the answer is built: [docs/self-host.md](docs/self-host.md).
- `GET /gpus` and `GET /gpu-rentals` (and the MCP tools `list_gpus` and `gpu_rentals`): rental prices of GPUs by the hour, one block per tier, never compared across tiers.
- The three routes share the per-IP rate limit of `/cheapest`, `/history` and `/resellers`.

## Changes to existing routes

### 2026-12-19 — `spot` is a non-standard tier, hidden by default

- Offers on interruptible capacity (`spot`) are now a non-standard tier, like `flex` and `batch`: `tier` can be `spot`,
  and such offers are hidden by default in `/cheapest` and `/resellers` (counted in `hidden_tiers`, reason code `tier_hidden`).
- Add them with `include_tiers=spot`, `include_tiers=flex,batch,spot` or `include_tiers=all`. The model suffix `:spot` is
  accepted, like `:flex`, `:batch` and `:priority`. The `include_tiers` parameter of the MCP tools `cheapest` and
  `compare_providers` takes the same values.
- Documentation brought in line with the live API: the per-IP limit without a key is 20 requests per minute (300 with a
  free key) on `/cheapest`, `/history`, `/resellers`, `/rankings`, `/models`, `/index`, `/trending`, `/provider-ranking`,
  `/self-host`, `/gpus` and `/gpu-rentals`; `/cheapest` and `/resellers` can answer with a response up to 30 minutes old
  (`Age` and `X-InferIndex-Computed-At` headers); `/history?series=cheapest` goes back up to 400 days (1,500 with
  `granularity=week`); `/trending` is refreshed every hour; `/new-models`, `/retirements` and `/provider-ranking` are
  documented; new offer signals and exclusion reason codes are listed; the market index methodology covers versions 1.3
  and 1.4 and the `frontier_top` family.

## Data corrections

### 2026-09-26 — qwen/qwen3.8-omni-flash, Alibaba Cloud list price (output)

- **What was wrong:** the output price of Alibaba Cloud's own offer was published as 0.016 USD per 1M tokens
  (standard deployment) and 0.014 (Global deployment). The correct prices are 0.47 and 0.382. Input prices
  (0.15 and 0.113) were correct.
- **Cause:** on Alibaba Cloud's pricing page, the cached-input price column was read as the output price.
- **Period:** from 2026-09-22 20:11 to 2026-09-25 around 10:30, when the offer was flagged stale.
- **Impact:** during that period, `/cheapest` returned the Global offer (0.113 input / 0.014 output) as the
  cheapest for this model, and the daily series of `/history?series=cheapest` selected it on 2026-09-23 and
  2026-09-24.
- **Fix:** the page is read correctly since 2026-09-25 23:50. The price history, including those two days, was
  corrected on 2026-09-26 00:05 and now shows 0.47 and 0.382.
- **Not affected:** the market index (no value was computed or published from these prices).
