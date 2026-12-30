# Epoch AI Search Gpu Clusters API: pricing, parameters and code examples

`epoch/search-gpu-clusters` · data API · Epoch AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epoch-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=epoch%2Fsearch-gpu-clusters#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding AI data center clusters, GPU counts, H100-equivalent compute, power capacity, and hardware costs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fsearch-gpu-clusters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fsearch-gpu-clusters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "epoch/search-gpu-clusters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('epoch/search-gpu-clusters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("epoch/search-gpu-clusters", {});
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
	result, err := c.Run(ctx, "epoch/search-gpu-clusters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/epoch/search-gpu-clusters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of clusters to return (default 20, max 100).  |
| `owner` | string |  | Optional owner substring filter (e.g. xAI, Meta, Microsoft, Google).  |
| `query` | string |  | Optional search keywords matched against cluster name, owner, location, country, and chip type.  |
| `status` | string |  | Optional status filter (e.g. Existing, Planned).  |
| `country` | string |  | Optional country substring filter.  |
| `chip_type` | string |  | Optional primary chip type substring filter (e.g. H100, H200, B200, TPU).  |
| `min_h100_equivalents` | number |  | Optional minimum H100-equivalent compute threshold.  |

## Details

This API searches and returns records of AI GPU clusters and supercomputers tracked by Epoch AI. It accepts optional filters including cluster owner, country, chip type, operational status, minimum compute threshold, and general keywords.

### Use cases

- Track large-scale AI data center deployments by specific operators like Meta, xAI, or Microsoft.
- Identify top supercomputing clusters globally exceeding a target threshold of H100-equivalent compute.
- Analyze power capacity and estimated hardware costs across planned and operational GPU clusters.
- Filter AI compute infrastructure by country to map geographic distribution of hardware.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/epoch/search-gpu-clusters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chip_type` | string | No | Optional primary chip type substring filter (e.g. H100, H200, B200, TPU). |
| `country` | string | No | Optional country substring filter. |
| `limit` | number | No | Maximum number of clusters to return (default 20, max 100). |
| `min_h100_equivalents` | number | No | Optional minimum H100-equivalent compute threshold. |
| `owner` | string | No | Optional owner substring filter (e.g. xAI, Meta, Microsoft, Google). |
| `query` | string | No | Optional search keywords matched against cluster name, owner, location, country, and chip type. |
| `status` | string | No | Optional status filter (e.g. Existing, Planned). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "clusters": [
    {
      "certainty": "Confirmed",
      "chip_quantity_primary": 200000,
      "chip_type_primary": "NVIDIA H100 SXM5 80GB",
      "country": "United States of America",
      "first_operational_date": "2025-07-22",
      "h100_equivalents": 275795.85649723833,
      "hardware_cost_usd": null,
      "location": "3231 Riverport Rd, Memphis, TN 38109",
      "name": "xAI Colossus Memphis Phase 3",
      "owner": "xAI",
      "power_capacity_mw": 352.352,
      "reference_url": "https://archive.ph/oHQSA",
      "sector": "Private",
      "status": "Existing",
      "total_ai_chips": 230000
    }
  ],
  "query": null,
  "source_url": "https://epoch.ai/data/gpu_clusters.csv",
  "total_matches": 482
}
```

### Response fields

| Field | Meaning |
|---|---|
| `clusters[].name` | The official or common name of the GPU cluster or supercomputer facility. |
| `clusters[].owner` | The organization or company that owns or operates the cluster. |
| `clusters[].status` | The deployment state of the cluster, such as 'Existing' or 'Planned'. |
| `clusters[].chip_type_primary` | The primary accelerator model used in the cluster, such as 'NVIDIA H100 SXM5 80GB'. |
| `clusters[].total_ai_chips` | The total count of all AI accelerator chips deployed in the cluster. |
| `clusters[].h100_equivalents` | The aggregate compute performance of the cluster normalized to NVIDIA H100 GPU equivalents. |
| `clusters[].power_capacity_mw` | The estimated or reported electrical power capacity of the cluster in megawatts. |
| `clusters[].hardware_cost_usd` | The estimated hardware expenditure for the cluster in US dollars, or null if unestimated. |
| `clusters[].first_operational_date` | The date when the cluster first came online, in YYYY-MM-DD format. |
| `total_matches` | The total count of clusters in the database matching the provided query filters. |

### Notes

- The `limit` parameter controls how many records are returned, with a default of 20 and a maximum of 100.
- Filters such as `owner`, `country`, and `chip_type` perform substring matching against their respective fields.
- To research the specific AI systems trained on these compute clusters, see [epoch/search-models](search-models.md) or [epoch/get-model](get-model.md).
- Data comes from Epoch AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/epoch/search-gpu-clusters.json`](../../../catalog/models/epoch/search-gpu-clusters.json) · Store page: https://www.sandbase.ai/model/epoch/search-gpu-clusters
