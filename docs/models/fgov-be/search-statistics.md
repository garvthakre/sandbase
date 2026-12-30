# Belgium Federal Government Search Statistics API: pricing, parameters and code examples

`fgov-be/search-statistics` · data API · Belgium Federal Government · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/belgium-federal-government.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fgov-be%2Fsearch-statistics#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Belgian federal statistical datasets (demographics, economy, VAT closures, bankruptcies, real estate) and their BeSTAT view IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fgov-be%2Fsearch-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fgov-be%2Fsearch-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fgov-be/search-statistics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fgov-be/search-statistics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fgov-be/search-statistics", {});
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
	result, err := c.Run(ctx, "fgov-be/search-statistics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fgov-be/search-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum views to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter on statistical view name.  |
| `locale` | string |  | Optional language filter (en, fr, nl, or de).  |

## Details

This API searches Belgian federal statistical datasets published in Statbel BeSTAT and returns their metadata. It accepts an optional text search term, a language filter, and a page limit. Each record includes dataset names, publication timestamps, and unique identifiers required for fetching the underlying data.

### Use cases

- Locating statistical dataset IDs for demographic, real estate, or economic indicators in Belgium.
- Filtering available Statbel data tables by language code (Dutch, French, German, or English).
- Retrieving view IDs to query detailed metrics using the [fgov-be/get-statistic-data](get-statistic-data.md) API.
- Building an automated catalog index of official Belgian public statistical tables.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fgov-be/search-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum views to return (default 20, max 100). |
| `locale` | string | No | Optional language filter (en, fr, nl, or de). |
| `query` | string | No | Optional case-insensitive keyword filter on statistical view name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "data_source_id": "89cf1b74-dc88-4a76-a215-a25dffed7f37",
      "id": "0a4656d6-af4d-4990-b327-cee0770cb8a7",
      "last_publish_date": 1766488832681,
      "locale": "de",
      "name": "Index der Anzahl der Immobilientransaktionen nach Region (2015=100), letzte 8 Quartale"
    }
  ],
  "total_matching": 1377
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of statistical view records returned in the current response. |
| `total_matching` | The total count of statistical views that match the search criteria. |
| `items[]` | A list of statistical view objects matching the query parameters. |
| `items[].id` | The unique UUID identifier of the statistical view, used to fetch its underlying data. |
| `items[].data_source_id` | The unique UUID identifier of the parent data source container. |
| `items[].name` | The official title or description of the statistical view in the specified locale. |
| `items[].locale` | The two-letter language code of the dataset title, such as 'en', 'fr', 'nl', or 'de'. |
| `items[].last_publish_date` | The last publication timestamp for the dataset, expressed in Unix milliseconds. |

### Notes

- The `limit` parameter defaults to 20 and can be set to a maximum of 100.
- The `locale` parameter only accepts 'en', 'fr', 'nl', or 'de'.
- Statistical view IDs from `items[].id` can be queried in [fgov-be/get-statistic-data](get-statistic-data.md) to retrieve tabular figures and time-series data.
- Data comes from Belgium Federal Government and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fgov-be/search-statistics.json`](../../../catalog/models/fgov-be/search-statistics.json) · Store page: https://www.sandbase.ai/model/fgov-be/search-statistics
