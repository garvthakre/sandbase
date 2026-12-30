# Qasa Swedish rentals Areas API: pricing, parameters and code examples

`qasa/areas` · data API · Qasa Swedish rentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qasa-swedish-rentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qasa%2Fareas#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a Swedish city into the source search area.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Fareas#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Fareas#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qasa/areas", "city": "Stockholm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qasa/areas', {'city': 'Stockholm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qasa/areas", {
  "city": "Stockholm"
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
	result, err := c.Run(ctx, "qasa/areas", sandbase.Params{
		"city": "Stockholm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qasa/areas` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string | yes | City.  |

## Details

This API resolves Swedish city names into standardized search area identifiers used by Qasa. It accepts a single city name string and returns matching area metadata. If an area cannot be found, it returns an empty records list.

### Use cases

- Look up search area identifiers required by rental search queries.
- Normalize free-text user city inputs into recognized Swedish market locations.
- Verify whether a specific Swedish municipality is supported on the rental platform.
- Map Swedish geographic names to standardized country and region identifier strings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qasa/areas" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "Stockholm"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | Yes | City. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798473111152,
  "records": [
    {
      "city": null,
      "countryCode": "se",
      "identifier": "se/stockholm",
      "name": "Stockholm"
    }
  ],
  "source_url": "https://qasa.com/se/en/find-home"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of area records returned in the response array. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the area data was retrieved. |
| `source_url` | The Qasa search webpage URL corresponding to the lookup. |
| `records[]` | Array containing matching area location objects. |
| `records[].city` | City-level designation associated with the record, or null if not specified. |
| `records[].countryCode` | Two-letter ISO country code representing the location, such as 'se'. |
| `records[].identifier` | Platform-specific identifier path used to reference this search area in search filters. |
| `records[].name` | Display name of the resolved geographic area. |

### Notes

- Requests take a single string parameter named city, such as 'Stockholm'.
- Unknown or unsupported cities result in a count of 0 and an empty records array.
- Resolved identifier values from records[].identifier can be passed directly to [qasa/rental-search](rental-search.md) to filter rental properties.
- Data comes from Qasa Swedish rentals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qasa/areas.json`](../../../catalog/models/qasa/areas.json) · Store page: https://www.sandbase.ai/model/qasa/areas
