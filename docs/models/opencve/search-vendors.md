# OpenCVE Search Vendors API: pricing, parameters and code examples

`opencve/search-vendors` · data API · OpenCVE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencve.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencve%2Fsearch-vendors#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding OpenCVE vendor slugs to filter vulnerabilities by vendor.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fsearch-vendors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fsearch-vendors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencve/search-vendors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencve/search-vendors', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencve/search-vendors", {});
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
	result, err := c.Run(ctx, "opencve/search-vendors", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencve/search-vendors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (default 1).  |
| `limit` | number |  | Maximum number of vendors to return (default 20, max 100).  |
| `query` | string |  | Optional vendor name search (e.g. 'openssl', 'microsoft').  |

## Details

This API searches and lists software and hardware vendors indexed in OpenCVE, returning their unique slugs, product counts, and web feed links. It accepts an optional text query to match vendor names, along with pagination parameters.

### Use cases

- Find vendor slugs to use as filters when searching for vulnerabilities in opencve/search-cves.
- Check the total count of tracked products for a specific hardware or software vendor.
- Populate autocomplete dropdowns for vendor selection in security inventory tools.
- Retrieve direct OpenCVE web feed URLs for vendor-specific CVE tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencve/search-vendors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of vendors to return (default 20, max 100). |
| `page` | number | No | Page number (default 1). |
| `query` | string | No | Optional vendor name search (e.g. 'openssl', 'microsoft'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "cves_url": "https://app.opencve.io/cve/?vendor=*",
      "name": "*",
      "product_count": 20,
      "slug": "*"
    }
  ],
  "page": 1,
  "query": null,
  "source_url": "https://app.opencve.io/vendors/?"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of vendor records returned in the current page. |
| `items[]` | The list of vendor objects matching the search criteria. |
| `items[].name` | The display name of the software or hardware vendor. |
| `items[].slug` | The unique, URL-safe vendor identifier used in OpenCVE queries. |
| `items[].product_count` | The total number of cataloged products associated with this vendor. |
| `items[].cves_url` | The full web URL to the vendor's CVE feed on OpenCVE. |
| `page` | The current page number of the result set. |
| `query` | The search term applied to filter vendor names, or null if omitted. |
| `source_url` | The OpenCVE web page URL corresponding to the requested query. |

### Notes

- Results default to 20 items per page and can be increased up to a maximum limit of 100 via the `limit` parameter.
- When `query` is omitted, the API lists all indexed vendors in default alphabetical order.
- Use the vendor identifier found in `items[].slug` to filter vulnerability lookups in [opencve/search-cves](search-cves.md).
- Data comes from OpenCVE and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencve/search-vendors.json`](../../../catalog/models/opencve/search-vendors.json) · Store page: https://www.sandbase.ai/model/opencve/search-vendors
