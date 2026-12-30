# FCCID.io RF Hardware Registry List Recent Filings API: pricing, parameters and code examples

`fccid/list-recent-filings` · data API · FCCID.io RF Hardware Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fccid-io-rf-hardware-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fccid%2Flist-recent-filings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring newly certified wireless hardware, Bluetooth/Wi-Fi devices, and recent FCC ID filings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Flist-recent-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Flist-recent-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fccid/list-recent-filings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fccid/list-recent-filings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fccid/list-recent-filings", {});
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
	result, err := c.Run(ctx, "fccid/list-recent-filings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fccid/list-recent-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum filings to return (default 20).  |
| `query` | string |  | Optional keyword filter on FCC ID, device type, or company.  |

## Details

This API lists recently published FCC ID wireless hardware filings from the fccid.io database. It accepts optional parameters to limit the number of returned records and to filter results by keyword.

### Use cases

- Tracking newly certified consumer electronics like Bluetooth headsets and Wi-Fi routers.
- Alerting on new FCC equipment authorization filings submitted by specific manufacturers.
- Auditing recent wireless device approvals for competitor intelligence and hardware releases.
- Feeding an internal hardware database with new FCC ID records and direct document links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fccid/list-recent-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum filings to return (default 20). |
| `query` | string | No | Optional keyword filter on FCC ID, device type, or company. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "2026-12-28",
      "fcc_id": "WJ5-TC570",
      "summary": "AirCast Avantronics Limited",
      "url": "https://fccid.io/WJ5-TC570"
    }
  ],
  "matched": 174,
  "returned": 20,
  "total": 174,
  "url": "https://fccid.io/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of recent FCC ID filing records. |
| `items[].date` | The filing or publication date in YYYY-MM-DD format. |
| `items[].fcc_id` | The unique alphanumeric identifier assigned by the FCC to the certified device. |
| `items[].summary` | A brief text description containing the device name, model, or manufacturer. |
| `items[].url` | The direct URL to the complete filing and documentation page on fccid.io. |
| `matched` | The total number of filings that matched the search criteria. |
| `returned` | The number of filing items returned in the current response. |
| `total` | The total count of filings available for the query. |
| `url` | The source page URL associated with the query. |

### Notes

- The default limit is 20 filings per request if the `limit` parameter is omitted.
- The `query` parameter filters against the FCC ID, device description, or manufacturer name.
- To retrieve detailed hardware specifications and exhibits for a specific filing, use the [fccid/get-fcc-id](get-fcc-id.md) API with the returned `fcc_id`.
- Data comes from FCCID.io RF Hardware Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fccid/list-recent-filings.json`](../../../catalog/models/fccid/list-recent-filings.json) · Store page: https://www.sandbase.ai/model/fccid/list-recent-filings
