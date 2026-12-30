# Eastmoney data center API: 9 endpoints with pricing and code examples

Call 9 Eastmoney data center endpoints through SandBase with one API key: no separate account, one balance, the same request format for every endpoint. Each page has the input schema, the price and curl / Python / TypeScript / Go examples.

| Endpoint | What it does | Price |
|---|---|---|
| [`data-eastmoney/announcements`](../models/data-eastmoney/announcements.md) | Get corporate announcements and regulatory filings for an A-share stock by security code, including notice titles, timestamps, and direct… | variable (reference: $0.01) |
| [`data-eastmoney/broker-branch-rankings`](../models/data-eastmoney/broker-branch-rankings.md) | Most active broker seats; chain `dept_code` into broker_branch_trades. | variable (reference: $0.01) |
| [`data-eastmoney/broker-branch-trades`](../models/data-eastmoney/broker-branch-trades.md) | Follow a broker seat from leaderboard_stock (`dept_code`) across time. | variable (reference: $0.01) |
| [`data-eastmoney/leaderboard-daily`](../models/data-eastmoney/leaderboard-daily.md) | Which stocks made the 龙虎榜 on a given day. | variable (reference: $0.01) |
| [`data-eastmoney/leaderboard-stock`](../models/data-eastmoney/leaderboard-stock.md) | After leaderboard_daily, to see which broker branches bought and sold. | variable (reference: $0.01) |
| [`data-eastmoney/leaderboard-stock-history`](../models/data-eastmoney/leaderboard-stock-history.md) | How often and when a stock has been on the leaderboard; chain each `trade_date` into leaderboard_stock. | variable (reference: $0.01) |
| [`data-eastmoney/leaderboard-stock-rankings`](../models/data-eastmoney/leaderboard-stock-rankings.md) | Which stocks are most frequently on the 龙虎榜 recently. | variable (reference: $0.01) |
| [`data-eastmoney/quote`](../models/data-eastmoney/quote.md) | Price and trading data for known codes. | variable (reference: $0.01) |
| [`data-eastmoney/search-securities`](../models/data-eastmoney/search-securities.md) | Start here when you only know a company name or a partial code; then call quote, leaderboard_stock_history or announcements with the… | variable (reference: $0.01) |

## Quick start

[Preview `data-eastmoney/announcements` and its catalog price](https://sandbaseai.github.io/cli/catalog/#filters=q=data-eastmoney%2Fannouncements) without an API key or a model call.

The curl command below sends a live request and may incur charges.

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/announcements", "code": "000504"}'
```

Get a key at [sandbase.ai](https://www.sandbase.ai/console). Back to [all platforms](README.md).
