# Azure retail pricing List Services API: pricing, parameters and code examples

`azure-microsoft/list-services` · data API · Azure retail pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azure-retail-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azure-microsoft%2Flist-services#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover which Azure service a pricing question is about and its pricing page URL; the slug is the calculator's service identifier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-services#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azure-microsoft%2Flist-services#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azure-microsoft/list-services"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azure-microsoft/list-services', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azure-microsoft/list-services", {});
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
	result, err := c.Run(ctx, "azure-microsoft/list-services", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azure-microsoft/list-services` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against name, slug, description and keywords.  |
| `category` | string |  | Category slug (`compute`, `storage`, `ai-machine-learning`, ...); see `categories` in the output. Pattern: ^[a-z0-9-]+$.  |

## Details

Returns the Azure pricing calculator service catalogue, listing all Azure products that have dedicated pricing pages along with their categories and documentation links. It accepts an optional category slug filter and a text query to match against service names, slugs, descriptions, and keywords. When no parameters are provided, it returns the full catalogue of services and available categories.

### Use cases

- Look up the official pricing and documentation URLs for a specific Azure product.
- Retrieve the canonical service slug needed to query specific pricing APIs.
- Map Azure services to their functional categories like compute, storage, or networking.
- Search across service descriptions and keywords to identify which Azure product addresses a specific technical requirement.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azure-microsoft/list-services" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug (`compute`, `storage`, `ai-machine-learning`, ...); see `categories` in the output. Pattern: ^[a-z0-9-]+$. |
| `query` | string | No | Case-insensitive substring matched against name, slug, description and keywords. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Popular",
      "service_count": 9,
      "slug": "featured"
    }
  ],
  "count": 156,
  "observed_at_ms": 1798475703451,
  "services": [
    {
      "categories": [
        "featured"
      ],
      "description": "Provision Windows and Linux VMs in seconds",
      "documentation_url": "https://learn.microsoft.com/en-us/azure/virtual-machines/",
      "keywords": [
        "series"
      ],
      "name": "Virtual Machines",
      "pricing_url": "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/",
      "product_url": "https://azure.microsoft.com/en-us/products/virtual-machines/",
      "slug": "virtual-machines"
    }
  ],
  "source_url": "https://azure.microsoft.com/api/v2/pricing/categories/calculator/?culture=en-us&discount=mca"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of services returned in the response matching the criteria. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the service catalogue data was captured. |
| `categories[].slug` | The identifier for a service category, usable in the request's category parameter. |
| `categories[].service_count` | The total number of Azure services associated with this category. |
| `services[].slug` | The unique identifier slug used for the service in the Azure pricing calculator. |
| `services[].name` | The official display name of the Azure service. |
| `services[].pricing_url` | The URL to the official Azure pricing details webpage for the service. |
| `services[].documentation_url` | The URL to the official Microsoft Learn documentation for the service. |
| `services[].keywords[]` | A search keyword or alternate term associated with the service. |

### Notes

- The category parameter requires lowercase hyphenated strings conforming to the pattern ^[a-z0-9-]+$, matching slugs found in categories[].slug.
- Search via the query parameter is case-insensitive and evaluates substrings across the name, slug, description, and keywords fields.
- Queries that yield no matches return a valid response with an empty services array and a count of 0.
- To search granular SKU rates once you have identified a service, use [azure-microsoft/search-retail-prices](search-retail-prices.md).
- Data comes from Azure retail pricing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azure-microsoft/list-services.json`](../../../catalog/models/azure-microsoft/list-services.json) · Store page: https://www.sandbase.ai/model/azure-microsoft/list-services
