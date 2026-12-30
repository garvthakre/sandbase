# Home Assistant Integrations Registry Search Integrations API: pricing, parameters and code examples

`home-assistant/search-integrations` · data API · Home Assistant Integrations Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/home-assistant-integrations-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-assistant%2Fsearch-integrations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search the Home Assistant registry for integration records and count totals filtered by keyword query, integration type, IoT class, and quality scale.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fsearch-integrations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fsearch-integrations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-assistant/search-integrations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-assistant/search-integrations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-assistant/search-integrations", {});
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
	result, err := c.Run(ctx, "home-assistant/search-integrations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-assistant/search-integrations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum integrations to return (default 20, max 100).  |
| `query` | string |  | Case-insensitive substring matching domain, title, or description.  |
| `iot_class` | string |  | Exact IoT class filter (e.g. 'Local Push', 'Local Polling', 'Cloud Polling', 'Cloud Push').  |
| `quality_scale` | string |  | Exact quality scale filter (e.g. 'platinum', 'gold', 'silver', 'bronze').  |
| `integration_type` | string |  | Exact integration type filter (e.g. 'hub', 'device', 'service', 'virtual').  |

## Details

This API searches the Home Assistant integrations registry and returns matching integration records alongside registry count totals. It accepts optional filters for keyword search, integration category, IoT communication class, and verified quality tier.

### Use cases

- Discovering local-only integrations that communicate over Local Push or Local Polling.
- Searching for integrations matching a specific brand, protocol, or device name.
- Filtering for high-standard components rated at gold or platinum quality scale.
- Listing all hub, service, or virtual integration types available in the platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-assistant/search-integrations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `integration_type` | string | No | Exact integration type filter (e.g. 'hub', 'device', 'service', 'virtual'). |
| `iot_class` | string | No | Exact IoT class filter (e.g. 'Local Push', 'Local Polling', 'Cloud Polling', 'Cloud Push'). |
| `limit` | number | No | Maximum integrations to return (default 20, max 100). |
| `quality_scale` | string | No | Exact quality scale filter (e.g. 'platinum', 'gold', 'silver', 'bronze'). |
| `query` | string | No | Case-insensitive substring matching domain, title, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "integrations": [
    {
      "description": "Connect and control your 3 Day Blinds devices using the Motionblinds integration",
      "docs_url": "https://www.home-assistant.io/integrations/3_day_blinds/",
      "domain": "3_day_blinds",
      "integration_type": "virtual",
      "iot_class": "Local Push",
      "quality_scale": null,
      "title": "3 Day Blinds"
    }
  ],
  "total_matched": 1598,
  "total_registry": 1598
}
```

### Response fields

| Field | Meaning |
|---|---|
| `integrations[]` | List of integration records matching the filter criteria. |
| `integrations[].domain` | Unique internal identifier for the integration component. |
| `integrations[].title` | Human-readable display name of the integration. |
| `integrations[].description` | Short explanation of the integration's purpose and functionality. |
| `integrations[].docs_url` | Full URL pointing to the official documentation on home-assistant.io. |
| `integrations[].integration_type` | Structural classification of the integration, such as hub, device, service, or virtual. |
| `integrations[].iot_class` | Device communication mode, such as Local Push, Local Polling, Cloud Push, or Cloud Polling. |
| `integrations[].quality_scale` | Official code quality rating tier such as bronze, silver, gold, platinum, or null if unrated. |
| `total_matched` | Total number of integrations matching the provided query and filters. |
| `total_registry` | Total count of integrations available across the entire registry. |

### Notes

- The limit parameter controls the returned item count, defaulting to 20 with a maximum of 100.
- The query string runs a case-insensitive substring match against the title, domain, and description fields.
- To view full configuration details for a domain found in the results, use [home-assistant/get-integration](get-integration.md).
- To view overall registry metrics and counts by IoT class or quality tier, use [home-assistant/get-registry-summary](get-registry-summary.md).
- Data comes from Home Assistant Integrations Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-assistant/search-integrations.json`](../../../catalog/models/home-assistant/search-integrations.json) · Store page: https://www.sandbase.ai/model/home-assistant/search-integrations
