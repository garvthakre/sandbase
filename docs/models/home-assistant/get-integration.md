# Home Assistant Integrations Registry Get Integration API: pricing, parameters and code examples

`home-assistant/get-integration` · data API · Home Assistant Integrations Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/home-assistant-integrations-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-assistant%2Fget-integration#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Look up a Home Assistant integration by domain slug to retrieve metadata, IoT class, quality scale rating, and official documentation links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fget-integration#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fget-integration#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-assistant/get-integration", "domain": "mqtt"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-assistant/get-integration', {'domain': 'mqtt'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-assistant/get-integration", {
  "domain": "mqtt"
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
	result, err := c.Run(ctx, "home-assistant/get-integration", sandbase.Params{
		"domain": "mqtt",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-assistant/get-integration` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `domain` | string | yes | Integration domain slug (e.g. 'mqtt') or Home Assistant integration URL.  |

## Details

This API returns metadata and documentation details for a single Home Assistant integration. It requires an exact integration domain slug or a documentation URL. The response provides categorical details including the IoT communication class, quality scale rating, and integration type.

### Use cases

- Checking whether an integration communicates locally or via the cloud using its IoT class.
- Displaying official documentation links and setup descriptions for installed integrations.
- Evaluating an integration's code maturity and testing level via its quality scale rating.
- Resolving a Home Assistant documentation URL into its canonical domain slug and metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-assistant/get-integration" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain": "mqtt"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | Yes | Integration domain slug (e.g. 'mqtt') or Home Assistant integration URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Instructions on how to set up MQTT within Home Assistant.",
  "docs_url": "https://www.home-assistant.io/integrations/mqtt/",
  "domain": "mqtt",
  "integration_type": "service",
  "iot_class": "Local Push",
  "quality_scale": "platinum",
  "title": "MQTT"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `description` | Short summary explaining the purpose and setup overview of the integration. |
| `docs_url` | Full URL to the official Home Assistant integration documentation page. |
| `domain` | Unique slug identifier for the integration within Home Assistant. |
| `integration_type` | Functional category classification assigned to the integration, such as service. |
| `iot_class` | Communication pattern used by the integration, such as Local Push or Cloud Polling. |
| `quality_scale` | Code standards and feature completeness tier assigned to the integration, such as platinum. |
| `title` | Human-readable display name of the integration. |

### Notes

- The domain parameter accepts either a short slug like 'mqtt' or a complete documentation URL like 'https://www.home-assistant.io/integrations/mqtt/'.
- If you do not have the exact slug or URL, use [home-assistant/search-integrations](search-integrations.md) to discover candidates.
- To view overall registry metrics and counts across all available integrations, use [home-assistant/get-registry-summary](get-registry-summary.md).
- Data comes from Home Assistant Integrations Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-assistant/get-integration.json`](../../../catalog/models/home-assistant/get-integration.json) · Store page: https://www.sandbase.ai/model/home-assistant/get-integration
