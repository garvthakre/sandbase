# Oracle Cloud Infrastructure price list Source Status API: pricing, parameters and code examples

`apexapps-oracle/source-status` · data API · Oracle Cloud Infrastructure price list · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oracle-cloud-infrastructure-price-list.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apexapps-oracle%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a collection to learn the current publication and hash, or to check whether the price list moved since the last snapshot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apexapps-oracle%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apexapps-oracle/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apexapps-oracle/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apexapps-oracle/source-status", {});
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
	result, err := c.Run(ctx, "apexapps-oracle/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apexapps-oracle/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `currency` | string |  | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$.  |

## Details

This endpoint returns status metadata for the Oracle Cloud Infrastructure (OCI) price list for a specified currency, including publication timestamps, file size, item counts, and a canonical content hash. It requires an optional 3-letter ISO 4217 currency code, defaulting to USD if omitted.

### Use cases

- Check if the OCI price list has updated since your last sync before fetching the full dataset.
- Track changes in total product counts and pricing tier counts across releases.
- Verify the integrity and exact version of downloaded price list files using the SHA-256 content hash.
- Audit the publication frequency and update timestamps of regional currency price lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apexapps-oracle/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | ISO 4217 currency of the price slice, e.g. `USD`, `EUR`, `JPY` (case-insensitive; default `USD`). Oracle published 50 currencies on 2026-10-17; a code it does not post fails with `not_found`. Pattern: ^[A-Za-z]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "491b3974a9d2f0cb791a4f7e98473ed6a37c20d06e9aada283860fa40c0876e2",
  "currency": "USD",
  "files": [
    {
      "format": "json",
      "name": "price list (USD)",
      "url": "https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/?currencyCode=USD"
    }
  ],
  "item_count": 669,
  "observed_at_ms": 1798475699648,
  "priced_item_count": 669,
  "publication_id": "2026-12-10T17:15:23.037Z",
  "published_at": "2026-12-10T17:15:23.037Z",
  "record_count": 728,
  "retrieved_at": "2026-12-28T16:34:59Z",
  "segment_key": "currency",
  "size_bytes": 201239,
  "source_url": "https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/?currencyCode=USD"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | The SHA-256 hexadecimal hash calculated across the canonical items in the price list. |
| `currency` | The 3-letter ISO 4217 currency code applied to the pricing data. |
| `files[].url` | Direct download URL for the raw price list file. |
| `item_count` | Total count of individual products published in the price list. |
| `publication_id` | Identifier for the release version, formatted as an ISO 8601 UTC timestamp. |
| `published_at` | ISO 8601 UTC timestamp indicating when Oracle posted this version of the price list. |
| `record_count` | Total number of pricing tier records contained within the price list. |
| `size_bytes` | Uncompressed file payload size measured in bytes. |

### Notes

- The `currency` parameter expects a case-insensitive 3-letter ISO 4217 code matching pattern `^[A-Za-z]{3}$`; unsupported codes return a `not_found` error.
- Because the underlying data source does not provide consistent ETags or delta feeds, poll this status endpoint to detect updates before retrieving full records via [apexapps-oracle/records-list](records-list.md).
- Response timestamps `publication_id`, `published_at`, and `retrieved_at` are formatted as ISO 8601 UTC strings, while `observed_at_ms` provides Unix epoch time in milliseconds.
- Data comes from Oracle Cloud Infrastructure price list and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apexapps-oracle/source-status.json`](../../../catalog/models/apexapps-oracle/source-status.json) · Store page: https://www.sandbase.ai/model/apexapps-oracle/source-status
