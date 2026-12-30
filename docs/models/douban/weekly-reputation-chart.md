# Douban Weekly Movie Reputation Chart API: pricing, parameters and code examples

`douban/weekly-reputation-chart` · data API · Douban · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/douban.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=douban%2Fweekly-reputation-chart#inspect)

**Price:** $0.014286 per call (free daily quota) · **Modes:** sync

List ranked films from Douban's current weekly movie reputation chart alongside the chart release date. Takes no input parameters.

## Pricing

- **$0.014286 per call** (USD)
- Free quota: 100 calls/day per organization (shared across free-quota APIs).

[Check eligibility and remaining calls](https://sandbaseai.github.io/cli/api-quota/?model=douban%2Fweekly-reputation-chart) · [查询适用条件和剩余额度](https://sandbaseai.github.io/cli/zh/api-quota/?model=douban%2Fweekly-reputation-chart)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=douban%2Fweekly-reputation-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=douban%2Fweekly-reputation-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "douban/weekly-reputation-chart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('douban/weekly-reputation-chart', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("douban/weekly-reputation-chart", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "douban/weekly-reputation-chart", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/douban/weekly-reputation-chart` with the body above minus `model`.

## Details

This endpoint retrieves the current weekly movie reputation rankings from Douban. It provides the chart reference date and ranked film links without requiring query parameters. Users can monitor top-rated theatrical and streaming titles on a weekly schedule.

### Use cases

- Track top-rated films trending on Douban each week for entertainment newsletters.
- Aggregate weekly movie recommendation links into personal watchlist applications.
- Monitor audience reception shifts across recently released movies over time.
- Build automated weekly alerts for newly ranked cinema releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/douban/weekly-reputation-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Notes

- Requires no request parameters or payload body.
- Returns the active week's reputation chart as displayed on the platform.
- Pagination and historical chart queries are not supported.

### Pricing

$0.014286 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/douban/weekly-reputation-chart.json`](../../../catalog/models/douban/weekly-reputation-chart.json) · Store page: https://www.sandbase.ai/model/douban/weekly-reputation-chart
