# Eastmoney A-share market data API: 3 endpoints with pricing and code examples

Call 3 Eastmoney A-share market data endpoints through SandBase with one API key: no separate account, one balance, the same request format for every endpoint. Each page has the input schema, the price and curl / Python / TypeScript / Go examples.

| Endpoint | What it does | Price |
|---|---|---|
| [`eastmoney/a-share-limit-pool`](../models/eastmoney/a-share-limit-pool.md) | Which Chinese stocks hit limit-up or limit-down today or on a recent day, how strongly they are sealed, consecutive limit-up streaks (连板),… | variable (reference: $0.002) |
| [`eastmoney/a-share-market-breadth`](../models/eastmoney/a-share-market-breadth.md) | How the Chinese stock market is doing today: how many A-shares rose or fell, how many hit limit-up or limit-down, the up/down distribution. | variable (reference: $0.002) |
| [`eastmoney/a-share-money-flow`](../models/eastmoney/a-share-money-flow.md) | Where money moved in a Chinese stock: main-force or institutional net inflow, big-order versus retail flow by day, for a code such as… | variable (reference: $0.002) |

## Quick start

[Preview `eastmoney/a-share-limit-pool` and its catalog price](https://sandbaseai.github.io/cli/catalog/#filters=q=eastmoney%2Fa-share-limit-pool) without an API key or a model call.

The curl command below sends a live request and may incur charges.

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eastmoney/a-share-limit-pool", "kind": "limit_up"}'
```

Get a key at [sandbase.ai](https://www.sandbase.ai/console). Back to [all platforms](README.md).
