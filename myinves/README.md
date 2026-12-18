# MyInves n8n Workflow

n8n workflow for **[MyInves](https://github.com/AgostaGiorgio/MyInves)**. It preserves periodic portfolio snapshots and refreshes market prices and exchange rates in PostgreSQL.

## Schedule

The workflow runs at **12:00 on the 3rd and 17th of each month** through the cron expression `0 0 12 3,17 * *`. No workflow-specific timezone is set, so it uses the n8n instance default timezone.

## Workflow logic

### 1. Portfolio snapshot

Before inserting new market data, the workflow calculates current values in EUR using:

- asset quantities from `asset_readings`;
- latest prices from `asset_prices`;
- exchange rates from `exchange_rates`.

It writes individual values to `assets_history` and the aggregate portfolio value to `portfolio_history`.

The `save portfolio history` node is configured to continue through its regular output on error, so a failure in that specific save operation does not necessarily stop the following update phase.

### 2. Market-data update

The workflow retrieves and stores:

- **IWDA.AS**, **EMIM.AS** and **VWCG.XETRA** through EODHD;
- **XAU (Gold)**, converted to a per-gram price, through MetalPriceAPI;
- **AED** and **USD** exchange rates against EUR.

It maps external symbols to the internal assets named `IWDA`, `EMIM`, `VWCG` and `GOLD`, then inserts new records into `asset_prices` and `exchange_rates`.

## Required configuration

After importing:

1. Attach the **PostgreSQL** credential for the MyInves database.
2. Fill the empty `api_token` query parameter in `get IWDA`, `get EMIM` and `get VWCG` with your EODHD token.
3. Fill the empty `api_key` query parameter in `get AED, XAU, USD` with your MetalPriceAPI key.

The exported workflow intentionally keeps those values as **empty strings**. If you enter real tokens in the n8n nodes, export the workflow without committing those values again.

## Database prerequisites

The workflow does not provision the schema. These tables must already exist:

- `assets`;
- `asset_prices`;
- `exchange_rates`;
- `asset_readings`;
- `assets_history`;
- `portfolio_history`.

Asset rows must use the exact names expected by the mapping logic. `asset_readings` data is also required for assets to appear in portfolio snapshots.
