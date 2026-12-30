# International Labour Organization List Areas API: pricing, parameters and code examples

`ilo/list-areas` · data API · International Labour Organization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-labour-organization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ilo%2Flist-areas#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List ILOSTAT reference areas, ISO3 codes, geographic regions, and income classifications with optional search query and limit filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Flist-areas#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Flist-areas#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ilo/list-areas"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ilo/list-areas', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ilo/list-areas", {});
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
	result, err := c.Run(ctx, "ilo/list-areas", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ilo/list-areas` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum areas to return (default 50).  |
| `query` | string |  | Optional case-insensitive filter matching area code or name (e.g. United States, Japan, Brazil).  |

## Details

This API lists official ILOSTAT reference areas, including countries and territories, along with their ISO3 codes, geographical regions, and income groups. It accepts an optional text filter to search by area name or code, as well as an optional limit parameter to control the number of returned results.

### Use cases

- Look up ISO3 reference area codes required to query labor statistics via the indicator endpoints.
- Map standardized country names to their corresponding ILO geographic regions and income classifications.
- Populate country and region selection menus in reporting tools and dashboards.
- Validate custom country lists against official ILOSTAT reference area definitions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ilo/list-areas" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum areas to return (default 50). |
| `query` | string | No | Optional case-insensitive filter matching area code or name (e.g. United States, Japan, Brazil). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "code": "AFG",
      "ilo_region": "Asia and the Pacific",
      "income_group": "Low income",
      "name": "Afghanistan"
    }
  ],
  "source_url": "https://rplumber.ilo.org/metadata/toc/ref_area/?lang=en&format=.json",
  "total_matched": 327
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of reference area records matching the request criteria. |
| `items[].code` | Three-letter ISO3 alpha code for the country or territory, such as 'AFG' or 'ALB'. |
| `items[].ilo_region` | Name of the ILO geographic region the area belongs to, such as 'Asia and the Pacific' or 'Africa'. |
| `items[].income_group` | Income classification group assigned to the area, such as 'Low income' or 'Upper-middle income'. |
| `items[].name` | Full standard English name of the reference area or country. |
| `source_url` | Direct URL to the upstream ILOSTAT metadata endpoint used to retrieve the dataset. |
| `total_matched` | Total count of reference areas in the catalog that match the supplied query. |

### Notes

- The 'query' parameter is case-insensitive and matches substrings within both the area code and name fields.
- The 'limit' parameter defaults to 50 items if not explicitly provided in the request.
- Use the returned 'items[].code' values to set reference area filters when querying [ilo/get-indicator-data](get-indicator-data.md).
- Data comes from International Labour Organization and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ilo/list-areas.json`](../../../catalog/models/ilo/list-areas.json) · Store page: https://www.sandbase.ai/model/ilo/list-areas
