# Google Cloud SKU list prices Source Status API: pricing, parameters and code examples

`cloudbilling-googleapis/source-status` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a collection run, to see whether the SKU group catalog changed; to list the group slugs use sku_groups.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/source-status", {});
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/source-status` with the body above minus `model`.

## Details

This endpoint returns status and version metadata for the Google Cloud SKU groups index, including content hash fingerprints, timestamps, and total group counts. It requires no request parameters. Use it as a lightweight check to determine whether the SKU catalog has updated before executing larger scraping or extraction jobs.

### Use cases

- Verify whether the upstream SKU group index has been modified before launching an update pipeline.
- Detect catalog additions or removals by tracking changes in the total group count.
- Compare the SHA-256 content hash against previously recorded hashes to avoid redundant catalog downloads.
- Record catalog publication timestamps for billing data provenance and audit trails.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "1059aa11ad06f0511af44e6c158b399f8e4f448ff1df95de63c1ee5021ede787",
  "group_count": 621,
  "observed_at_ms": 1798475646071,
  "price_versioning": "none: the SKU browser exposes no effective date; records carry the UTC collection day as publication_id",
  "publication_id": "sku-groups:1059aa11ad06f051",
  "published_at": "2026-12-28T11:53:59Z",
  "retrieved_at": "2026-12-28T16:34:06Z",
  "size_bytes": 750784,
  "source_url": "https://cloud.google.com/skus/sku-groups"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | SHA-256 hash calculated across all sorted SKU group slugs in the index. |
| `group_count` | The total number of SKU groups listed in the index. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when this source status was recorded. |
| `price_versioning` | A text note detailing how catalog and record versioning is assigned for SKU price data. |
| `publication_id` | A composite identifier containing the catalog type and the leading characters of the content hash. |
| `published_at` | ISO 8601 UTC timestamp reflecting the Last-Modified header from the source URL. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the index was fetched. |
| `size_bytes` | Total size of the fetched index payload in bytes. |
| `source_url` | The URL of the public Google Cloud SKU groups page that was evaluated. |

### Notes

- The request body is empty and requires no parameters.
- To retrieve the actual SKU group identifiers when a hash change is detected, call [cloudbilling-googleapis/sku-groups](sku-groups.md).
- Upstream price records lack formal effective dates; versioning relies on the UTC collection date reported in the publication identifier.
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/source-status.json`](../../../catalog/models/cloudbilling-googleapis/source-status.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/source-status
