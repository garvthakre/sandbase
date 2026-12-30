# Office of the US Trade Representative List Free Trade Agreements API: pricing, parameters and code examples

`ustr/list-free-trade-agreements` · data API · Office of the US Trade Representative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-us-trade-representative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ustr%2Flist-free-trade-agreements#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing bilateral and regional US Free Trade Agreements such as USMCA, KORUS, and CAFTA-DR.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Flist-free-trade-agreements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Flist-free-trade-agreements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ustr/list-free-trade-agreements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ustr/list-free-trade-agreements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ustr/list-free-trade-agreements", {});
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
	result, err := c.Run(ctx, "ustr/list-free-trade-agreements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ustr/list-free-trade-agreements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter by agreement name or slug.  |

## Details

This API retrieves a list of US Free Trade Agreements (FTAs) documented by the Office of the US Trade Representative. It takes an optional string query parameter to filter agreements by name or slug and returns matching agreements with their names, URL slugs, and official links.

### Use cases

- Populate directory listings of active US bilateral and regional trade deals.
- Look up the official USTR webpage URL for a specific trade pact such as USMCA or KORUS.
- Verify the standardized slug identifier used for a particular trade agreement.
- Filter trade agreements matching a specific country or regional keyword.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ustr/list-free-trade-agreements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter by agreement name or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 14,
  "items": [
    {
      "name": "Australian FTA",
      "slug": "australian-fta",
      "url": "https://ustr.gov/trade-agreements/free-trade-agreements/australian-fta"
    }
  ],
  "source_url": "https://ustr.gov/trade-agreements/free-trade-agreements"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total integer count of free trade agreements returned in the response. |
| `items` | Array of free trade agreement summary objects matching the query. |
| `items[].name` | Official text name of the free trade agreement. |
| `items[].slug` | URL-friendly text identifier representing the trade agreement. |
| `items[].url` | Full HTTPS URL pointing to the trade agreement's directory page on ustr.gov. |
| `source_url` | Full HTTPS URL of the USTR directory page from which this list is compiled. |

### Notes

- The optional query parameter performs a case-insensitive search matching against the agreement name or slug.
- An empty JSON request body returns all available free trade agreements without filtering.
- You can use the agreement URLs or identifiers to locate specific legal texts with [ustr/get-document](get-document.md).
- Data comes from Office of the US Trade Representative and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ustr/list-free-trade-agreements.json`](../../../catalog/models/ustr/list-free-trade-agreements.json) · Store page: https://www.sandbase.ai/model/ustr/list-free-trade-agreements
