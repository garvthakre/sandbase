# Homebrew List Top Installs API: pricing, parameters and code examples

`brew-sh/list-top-installs` · data API · Homebrew · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/homebrew.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brew-sh%2Flist-top-installs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering popular Homebrew packages or searching install analytics by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Flist-top-installs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brew-sh%2Flist-top-installs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brew-sh/list-top-installs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brew-sh/list-top-installs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brew-sh/list-top-installs", {});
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
	result, err := c.Run(ctx, "brew-sh/list-top-installs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brew-sh/list-top-installs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Package kind: 'formula' or 'cask'.  |
| `limit` | number |  | Maximum number of items to return (1-50).  |
| `query` | string |  | Optional case-insensitive substring filter on package name.  |
| `period` | string |  | Analytics time window.  |

## Details

This API returns installation rankings and metrics for Homebrew formulae and casks over selected time windows. It accepts optional parameters to choose the package type, time window, result count limit, and an optional name substring filter.

### Use cases

- Identify the most popular CLI tools installed via Homebrew over the last 30, 90, or 365 days.
- Filter install analytics for specific package keywords such as 'python' or 'ssl'.
- Calculate the ecosystem market share for a given application using its install percentage.
- Track top GUI macOS applications by querying install analytics specifically for casks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brew-sh/list-top-installs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Package kind: 'formula' or 'cask'. |
| `limit` | number | No | Maximum number of items to return (1-50). |
| `period` | string | No | Analytics time window. |
| `query` | string | No | Optional case-insensitive substring filter on package name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "end_date": "2026-12-28",
  "items": [
    {
      "count": 699770,
      "name": "ca-certificates",
      "percent": 1.84,
      "rank": 1,
      "url": "https://formulae.brew.sh/formula/ca-certificates"
    }
  ],
  "kind": "formula",
  "period": "30d",
  "source_url": "https://formulae.brew.sh/api/analytics/install/30d.json",
  "start_date": "2026-11-28",
  "total_count": 38059233,
  "total_matched": 25160
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].rank` | Installation ranking of the package during the specified period, starting at 1. |
| `items[].name` | Unique name identifier of the formula or cask. |
| `items[].count` | Total count of successful installations recorded within the time window. |
| `items[].percent` | Share of total installations represented by this package, expressed as a percentage. |
| `items[].url` | Web URL for the package details page on formulae.brew.sh. |
| `start_date` | Start date of the tracking window formatted as YYYY-MM-DD. |
| `end_date` | End date of the tracking window formatted as YYYY-MM-DD. |
| `total_count` | Total install events aggregated across all packages within the analytics period. |
| `total_matched` | Total number of packages matching the requested kind and query filter. |

### Notes

- The `limit` parameter accepts integers between 1 and 50.
- The `kind` parameter must be either `formula` or `cask`, defaulting to `formula` when omitted.
- Detailed metadata for discovered packages can be retrieved using [brew-sh/get-formula](get-formula.md) or [brew-sh/get-cask](get-cask.md).
- Data comes from Homebrew and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brew-sh/list-top-installs.json`](../../../catalog/models/brew-sh/list-top-installs.json) · Store page: https://www.sandbase.ai/model/brew-sh/list-top-installs
