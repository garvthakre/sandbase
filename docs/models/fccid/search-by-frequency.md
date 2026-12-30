# FCCID.io RF Hardware Registry Search by Frequency API: pricing, parameters and code examples

`fccid/search-by-frequency` · data API · FCCID.io RF Hardware Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fccid-io-rf-hardware-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fccid%2Fsearch-by-frequency#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search FCC ID certified wireless devices by radio frequency spectrum. Query registered hardware using lower and upper frequency bounds in MHz.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fsearch-by-frequency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fsearch-by-frequency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fccid/search-by-frequency", "lower_mhz": 2400, "upper_mhz": 2483.5}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fccid/search-by-frequency', {'lower_mhz': 2400, 'upper_mhz': 2483.5})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fccid/search-by-frequency", {
  "lower_mhz": 2400,
  "upper_mhz": 2483.5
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
	result, err := c.Run(ctx, "fccid/search-by-frequency", sandbase.Params{
		"lower_mhz": 2400,
		"upper_mhz": 2483.5,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fccid/search-by-frequency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum devices to return (default 20).  |
| `lower_mhz` | number | yes | Lower frequency bound in MHz (e.g. 2400).  |
| `upper_mhz` | number | yes | Upper frequency bound in MHz (e.g. 2483.5).  |

## Details

This API retrieves FCC ID certified wireless devices that operate within a designated radio frequency spectrum. It accepts a lower and upper frequency threshold in MHz along with an optional result limit.

### Use cases

- Identifying certified consumer hardware operating in the 2.4 GHz ISM band.
- Auditing spectrum compliance and certified transmitters in designated RF frequency blocks.
- Researching competitor devices certified within a specific cellular or Wi-Fi channel range.
- Mapping registered RF equipment operating across local sub-GHz IoT bands.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fccid/search-by-frequency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lower_mhz": 2400, "upper_mhz": 2483.5}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum devices to return (default 20). |
| `lower_mhz` | number | Yes | Lower frequency bound in MHz (e.g. 2400). |
| `upper_mhz` | number | Yes | Upper frequency bound in MHz (e.g. 2483.5). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company": "Zhongshan Xinghe Lighting Co.,Ltd",
      "date": "2026-12-23",
      "description": "LED fan light",
      "fcc_id": "2BZKB-XH1504",
      "frequency": "2.402 GHz",
      "url": "https://fccid.io/2BZKBXH1504"
    }
  ],
  "lower_mhz": 2400,
  "returned": 20,
  "total": 250,
  "upper_mhz": 2483.5,
  "url": "https://fccid.io/frequency-explorer?lower=2400&upper=2483.5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of certified wireless devices matching the requested frequency range. |
| `items[].company` | Name of the applicant company or manufacturer holding the FCC grant. |
| `items[].date` | Date the equipment authorization was granted, formatted as YYYY-MM-DD. |
| `items[].description` | Device equipment description or product category submitted to the FCC. |
| `items[].fcc_id` | Unique FCC identifier assigned to the certified device. |
| `items[].frequency` | Operating transmission frequency or frequency range of the device. |
| `items[].url` | Direct link to the public device details page on FCCID.io. |
| `returned` | Number of records returned in the current response payload. |
| `total` | Total count of certified devices matched across the specified frequency span. |

### Notes

- Both `lower_mhz` and `upper_mhz` must be expressed as numbers in megahertz (MHz).
- The default maximum number of returned items is 20, configurable via the `limit` parameter.
- To look up full regulatory documentation and test reports for a returned device, use [fccid/get-fcc-id](get-fcc-id.md).
- Data comes from FCCID.io RF Hardware Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fccid/search-by-frequency.json`](../../../catalog/models/fccid/search-by-frequency.json) · Store page: https://www.sandbase.ai/model/fccid/search-by-frequency
