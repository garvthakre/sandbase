# Home Assistant Integrations Registry Get Registry Summary API: pricing, parameters and code examples

`home-assistant/get-registry-summary` · data API · Home Assistant Integrations Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/home-assistant-integrations-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-assistant%2Fget-registry-summary#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

When you want aggregate statistics across all Home Assistant integrations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fget-registry-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-assistant%2Fget-registry-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-assistant/get-registry-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-assistant/get-registry-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-assistant/get-registry-summary", {});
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
	result, err := c.Run(ctx, "home-assistant/get-registry-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-assistant/get-registry-summary` with the body above minus `model`.

## Details

This endpoint returns aggregate metrics for all integrations in the Home Assistant registry. It provides an overall integration count along with category breakdowns by integration type, IoT communication class, and quality scale. The request does not require any parameters.

### Use cases

- Building an analytics dashboard to display the composition of the Home Assistant integration ecosystem.
- Measuring the distribution of local communication methods compared to cloud-dependent protocols.
- Evaluating how many integrations meet defined quality scale standards across the registry.
- Tracking the breakdown between standalone devices, hubs, and core integrations over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-assistant/get-registry-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "by_integration_type": [
    {
      "count": 336,
      "name": "device"
    }
  ],
  "by_iot_class": [
    {
      "count": 493,
      "name": "Local Polling"
    }
  ],
  "by_quality_scale": [
    {
      "count": 745,
      "name": "unspecified"
    }
  ],
  "total_integrations": 1598
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_integrations` | Total count of integrations tracked in the registry. |
| `by_integration_type[]` | List of integration type categories paired with their integration counts. |
| `by_integration_type[].name` | Identifier for the integration classification type, such as device, integration, or hub. |
| `by_integration_type[].count` | Number of integrations matching this integration type. |
| `by_iot_class[]` | List of IoT communication classes paired with their integration counts. |
| `by_iot_class[].name` | Communication pattern used by the integration, such as Local Polling, Cloud Polling, or Local Push. |
| `by_iot_class[].count` | Number of integrations assigned to this IoT communication class. |
| `by_quality_scale[]` | List of quality scale ratings paired with their integration counts. |
| `by_quality_scale[].name` | Quality scale tier assigned to the integration, such as unspecified, legacy, or internal. |
| `by_quality_scale[].count` | Number of integrations assigned to this quality scale tier. |

### Notes

- No query parameters, path variables, or request body fields are required.
- All counts are pre-aggregated across the entire active integrations registry.
- To query individual integration records matching specific criteria, use [home-assistant/search-integrations](search-integrations.md) or retrieve individual details via [home-assistant/get-integration](get-integration.md).
- Data comes from Home Assistant Integrations Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-assistant/get-registry-summary.json`](../../../catalog/models/home-assistant/get-registry-summary.json) · Store page: https://www.sandbase.ai/model/home-assistant/get-registry-summary
