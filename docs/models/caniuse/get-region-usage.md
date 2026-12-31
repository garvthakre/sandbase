# Can I use Regional Browser Usage API: pricing, parameters and code examples

`caniuse/get-region-usage` · data API · Can I use · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/can-i-use.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=caniuse%2Fget-region-usage#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get browser market share statistics and version adoption percentages by country using a two-letter ISO-3166 alpha-2 region code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-region-usage#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-region-usage#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "caniuse/get-region-usage", "region": "US"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('caniuse/get-region-usage', {'region': 'US'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("caniuse/get-region-usage", {
  "region": "US"
});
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
	result, err := c.Run(ctx, "caniuse/get-region-usage", sandbase.Params{
		"region": "US",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/caniuse/get-region-usage` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string | yes | Two-letter ISO-3166 alpha-2 country code (e.g. US, DE, GB).  |

## Details

This API returns browser market share statistics for a designated country, broken down by browser client and individual browser versions. It requires a two-letter ISO-3166 alpha-2 country code in the request. The output provides total usage percentages alongside detailed version adoption data for the most recent reporting period.

### Use cases

- Select target browser versions for testing based on regional user traffic.
- Generate localized Browserslist configurations for geographically targeted web applications.
- Track desktop versus mobile browser dominance within specific regional markets.
- Assess the audience impact of deprecating legacy browser versions in a target country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/caniuse/get-region-usage" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "US"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | Yes | Two-letter ISO-3166 alpha-2 country code (e.g. US, DE, GB). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_date": "2026-12-03",
  "browsers": [
    {
      "browser": "chrome",
      "top_versions": [
        {
          "usage_percent": 6.74172,
          "version": "157"
        }
      ],
      "total_usage_percent": 32.091
    }
  ],
  "id": "US",
  "month": "2026-11",
  "name": "United States"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Two-letter ISO-3166 alpha-2 code for the requested country or region. |
| `name` | Full name of the requested country or region. |
| `month` | The reporting period for the browser share data in YYYY-MM format. |
| `access_date` | The date the dataset was retrieved or published, in YYYY-MM-DD format. |
| `browsers[].browser` | Short code identifying the browser engine or platform (e.g., chrome, and_chr, ios_saf). |
| `browsers[].total_usage_percent` | Total market share percentage for this browser across all versions in the specified region. |
| `browsers[].top_versions[].version` | Specific release version or version span of the browser. |
| `browsers[].top_versions[].usage_percent` | Market share percentage recorded for this specific browser version. |

### Notes

- The region parameter accepts standard two-letter ISO-3166 alpha-2 country codes (e.g., US, DE, GB).
- Usage metrics are expressed as decimal percentages representing share of total traffic.
- Cross-reference version support with [caniuse/get-feature](get-feature.md) to calculate local audience coverage for specific web APIs.
- Data comes from Can I use and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/caniuse/get-region-usage.json`](../../../catalog/models/caniuse/get-region-usage.json) · Store page: https://www.sandbase.ai/model/caniuse/get-region-usage
