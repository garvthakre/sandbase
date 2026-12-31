# crates.io Download Statistics API: pricing, parameters and code examples

`crates/get-downloads` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-downloads#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Chart or compare recent download activity; `search_crates` and `get_crate` already carry all-time and 90-day totals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-downloads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-downloads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-downloads", "name": "syn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-downloads', {'name': 'syn'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-downloads", {
  "name": "syn"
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
	result, err := c.Run(ctx, "crates/get-downloads", sandbase.Params{
		"name": "syn",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/get-downloads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$.  |
| `version` | string |  | Exact version string as published (e.g. `1.0.229`). Pattern: ^[0-9A-Za-z.+-]+$.  |

## Details

Returns daily download statistics and totals over a 90-day window for a specified crate or version. It requires a crate name and accepts an optional exact version string to scope the results. When requested for an entire crate, it also provides a download breakdown for the top versions.

### Use cases

- Plotting a crate's daily download trajectory over the trailing 90 days.
- Evaluating the adoption rate of a specific new version compared to older releases.
- Auditing recent traffic shifts across a crate's top five published versions.
- Comparing recent 90-day download momentum between alternative crates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-downloads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "syn"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$. |
| `version` | string | No | Exact version string as published (e.g. `1.0.229`). Pattern: ^[0-9A-Za-z.+-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "crate": "syn",
  "days": [
    {
      "date": "2026-09-30",
      "downloads": 10687655
    }
  ],
  "end_date": "2026-12-28",
  "observed_at_ms": 1798477963350,
  "per_version": [
    {
      "downloads": 144439700,
      "version": "3.0.10",
      "version_id": 3756967
    }
  ],
  "source_url": "https://crates.io/api/v1/crates/syn/downloads?include=versions",
  "start_date": "2026-09-30",
  "total": 1224526954,
  "version": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crate` | The exact name of the requested crate as a string. |
| `start_date` | The earliest UTC calendar date included in the 90-day metrics window, formatted as YYYY-MM-DD. |
| `end_date` | The most recent UTC calendar date included in the metrics window, formatted as YYYY-MM-DD. |
| `total` | Total count of downloads recorded across the entire 90-day window. |
| `days[].date` | The UTC calendar date for the specific daily download count, formatted as YYYY-MM-DD. |
| `days[].downloads` | The integer number of downloads recorded on that specific calendar day. |
| `per_version[].version` | The semantic version string for one of the crate's top-downloaded versions in this period. |
| `per_version[].downloads` | Total downloads attributed to this specific version during the 90-day window. |
| `version` | The specific version string filtered by the request, or null if querying crate-level downloads. |

### Notes

- Crate names are case-sensitive, and hyphens and underscores are treated as distinct characters.
- For crate-level requests, the `per_version` list reports up to the five most-downloaded versions, grouping remaining versions into an aggregate count.
- If you only require aggregate all-time or standard 90-day download counts without daily time-series data, consider using [crates/get-crate](get-crate.md) or [crates/search-crates](search-crates.md).
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-downloads.json`](../../../catalog/models/crates/get-downloads.json) · Store page: https://www.sandbase.ai/model/crates/get-downloads
