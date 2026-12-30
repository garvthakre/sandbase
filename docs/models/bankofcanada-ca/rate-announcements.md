# Bank of Canada Rate Announcements API: pricing, parameters and code examples

`bankofcanada-ca/rate-announcements` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Frate-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Bank of Canada interest rate announcements, target overnight rates, basis point shifts, and press summaries with an optional record limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Frate-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Frate-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/rate-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/rate-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/rate-announcements", {});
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
	result, err := c.Run(ctx, "bankofcanada-ca/rate-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/rate-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Announcements to return. Default 8 (about one year).  |

## Details

This API retrieves scheduled policy interest rate announcements from the Bank of Canada in reverse chronological order. It extracts the announcement date, full text summary, rate decision, basis point change, and target overnight rate from recent press releases. Requests accept an optional parameter to limit the number of records returned.

### Use cases

- Track whether recent Bank of Canada rate meetings resulted in a rate hike, cut, or hold.
- Display the current policy interest rate alongside recent historical changes on financial dashboards.
- Ingest official central bank announcement summaries and press release links for market commentary.
- Monitor basis point shifts over the past year to analyze monetary policy trends.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/rate-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Announcements to return. Default 8 (about one year). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "change_bps": 25,
      "date": "2026-12-09",
      "decision": "hike",
      "published_at": "2026-12-09T09:47:11+00:00",
      "summary": "The Bank of Canada today increased its target for the overnight rate by 25 basis points to 2.75%, with the Bank Rate at 3% and the deposit rate at 2.70%.",
      "target_rate_percent": 2.75,
      "title": "Bank of Canada raises the policy rate by 25 basis points to 2¾%",
      "url": "https://www.bankofcanada.ca/2026/12/fad-press-release-2026-12-09/"
    }
  ],
  "attribution": "Source: Bank of Canada",
  "feed_exhausted": false,
  "items_scanned": 30,
  "observed_at_ms": 1798474916987,
  "pages_scanned": 3,
  "returned": 8,
  "source_url": "https://www.bankofcanada.ca/content_type/press-releases/feed/",
  "terms_url": "https://www.bankofcanada.ca/terms/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].date` | The date of the rate announcement in YYYY-MM-DD format. |
| `announcements[].decision` | The policy rate action taken by the central bank, such as 'hike', 'cut', or 'hold'. |
| `announcements[].change_bps` | The change to the target overnight rate expressed in basis points. |
| `announcements[].target_rate_percent` | The resulting target overnight policy rate expressed as an annual percentage. |
| `announcements[].summary` | A brief summary of the policy announcement, including the target, bank, and deposit rates. |
| `announcements[].url` | The direct URL to the official press release on the Bank of Canada website. |
| `returned` | The number of announcement entries included in the response. |
| `pages_scanned` | The number of press release feed pages evaluated to compile the results. |
| `feed_exhausted` | A boolean indicating whether the scanner reached the end of all available feed pages. |

### Notes

- The optional `limit` parameter controls how many announcements to return and defaults to 8 (approximately one year of policy decisions).
- The service scans up to 15 feed pages to locate policy announcements, stopping early once the requested limit is satisfied or the feed is exhausted.
- For ongoing numerical rate series rather than announcement press releases, use [bankofcanada-ca/policy-rate](policy-rate.md).
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/rate-announcements.json`](../../../catalog/models/bankofcanada-ca/rate-announcements.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/rate-announcements
