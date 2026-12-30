# Vercel List Marketplace Integrations API: pricing, parameters and code examples

`vercel/list-marketplace-integrations` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Flist-marketplace-integrations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which databases, AI, observability, auth, CMS or commerce services integrate with Vercel; product pages under /marketplace/ have no Markdown twin, so details come from the integration's own docs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-marketplace-integrations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-marketplace-integrations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/list-marketplace-integrations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/list-marketplace-integrations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/list-marketplace-integrations", {});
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
	result, err := c.Run(ctx, "vercel/list-marketplace-integrations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/list-marketplace-integrations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words, e.g. `postgres` or `feature flags`.  |
| `limit` | number |  | Results per call, 1 to 500. Defaults to 50.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |
| `section` | string |  | Section name or part of it: `Marketplace` or `External`.  |

## Details

Returns a list of third-party services and tools available in the Vercel Marketplace, such as databases, authentication providers, and monitoring platforms. Each record includes vendor details, supported product lines, categorization, and links to the integration page. Queries can be filtered by keyword and marketplace section, and paginated using numeric offsets.

### Use cases

- Find managed database integrations that support Vercel deployments.
- Discover compatible observability and logging tools by keyword search.
- Identify supported authentication and content management services.
- Retrieve direct Vercel Marketplace URLs and slugs for partner integrations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/list-marketplace-integrations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per call, 1 to 500. Defaults to 50. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `q` | string | No | Words, e.g. `postgres` or `feature flags`. |
| `section` | string | No | Section name or part of it: `Marketplace` or `External`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "integrations": [
    {
      "description": "The backend for apps and agents, built to scale on Lakebase Postgres.",
      "name": "Neon",
      "products": [
        "Neon"
      ],
      "section": "Marketplace integrations",
      "slug": "neon",
      "url": "https://vercel.com/marketplace/neon"
    }
  ],
  "listed_count": 131,
  "next_offset": 50,
  "observed_at_ms": 1798475371634,
  "query": {
    "limit": 50,
    "offset": 0,
    "q": null,
    "section": null
  },
  "sections": [
    "Marketplace integrations"
  ],
  "source_url": "https://vercel.com/marketplace.md",
  "total_count": 131
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of integration records returned in the current response. |
| `integrations[].name` | Display name of the integration or service vendor. |
| `integrations[].slug` | Unique URL-friendly identifier for the integration. |
| `integrations[].description` | Short summary of the service's functionality and purpose. |
| `integrations[].products[]` | List of specific services or features offered under the integration. |
| `integrations[].section` | Marketplace categorization, such as 'Marketplace integrations' or 'External integrations'. |
| `integrations[].url` | Direct URL to the integration profile page on Vercel. |
| `next_offset` | Numeric offset to pass into subsequent requests to fetch the next page of results. |
| `total_count` | Total number of integrations matching the query criteria. |

### Notes

- Pagination is controlled via `limit` (between 1 and 500, default 50) and `offset`; supply the `next_offset` value from the response to fetch subsequent items.
- The `q` parameter searches across integration names, descriptions, and product arrays.
- Use `section` to limit results to specific categories, such as 'Marketplace' or 'External'.
- To find preconfigured starter projects utilizing these services, use [vercel/list-templates](list-templates.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/list-marketplace-integrations.json`](../../../catalog/models/vercel/list-marketplace-integrations.json) · Store page: https://www.sandbase.ai/model/vercel/list-marketplace-integrations
