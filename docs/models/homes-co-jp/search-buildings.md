# LIFULL HOME'S Search Buildings API: pricing, parameters and code examples

`homes-co-jp/search-buildings` · data API · LIFULL HOME'S · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lifull-home-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=homes-co-jp%2Fsearch-buildings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search buildings in Japan by address or name keyword. Get building identifiers, transit access, year built, layout types, and active listing statuses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fsearch-buildings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fsearch-buildings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "homes-co-jp/search-buildings", "keyword": "フィオーネ亀有"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('homes-co-jp/search-buildings', {'keyword': 'フィオーネ亀有'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("homes-co-jp/search-buildings", {
  "keyword": "フィオーネ亀有"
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
	result, err := c.Run(ctx, "homes-co-jp/search-buildings", sandbase.Params{
		"keyword": "フィオーネ亀有",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/homes-co-jp/search-buildings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1-based (the site's ?page= parameter).  |
| `sort` | string |  | Site sort order: recommend (おすすめ順), newdate (更新順), period (newest built first), address (grouped by address).  |
| `keyword` | string | yes | Address (prefecture/city/town/block, Japanese) or building name; must contain a non-whitespace character.  |
| `open_only` | boolean |  | Only buildings with a current listing (the site's 募集中のみ switch, cond[open]=1).  |

## Details

This API searches the LIFULL HOME'S building database using a Japanese street address or building name. It returns summary records containing building identifiers, addresses, transit access, year built, layout types, and active listing statuses.

### Use cases

- Resolve a Japanese address or building name into an archive building identifier.
- Locate buildings in a specific block or neighborhood that currently have available vacancies.
- Retrieve basic structural specifications such as layout types, floor-area ranges, and construction year.
- Compare walking times to the nearest train stations across buildings matching a project or property name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/homes-co-jp/search-buildings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "フィオーネ亀有"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Address (prefecture/city/town/block, Japanese) or building name; must contain a non-whitespace character. |
| `open_only` | boolean | No | Only buildings with a current listing (the site's 募集中のみ switch, cond[open]=1). |
| `page` | number | No | Result page, 1-based (the site's ?page= parameter). |
| `sort` | string | No | Site sort order: recommend (おすすめ順), newdate (更新順), period (newest built first), address (grouped by address). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "buildings": [
    {
      "access": "亀有駅 徒歩10分",
      "address": "足立区中川1丁目12-1",
      "area_text": "16.02m2～16.1m2",
      "building_id": "48701552",
      "built_text": "2026年5月（築1年）",
      "currently_listed": true,
      "layout": "1R",
      "listing_kinds": [
        "賃貸"
      ],
      "name": "フィオーネ亀有",
      "property_type": "マンション",
      "url": "https://www.homes.co.jp/archive/b-48701552/"
    }
  ],
  "keyword": "フィオーネ亀有",
  "next_page": null,
  "observed_at_ms": 1798476519576,
  "open_only": false,
  "page": 1,
  "sort": "recommend",
  "source_url": "https://www.homes.co.jp/archive/list/search/?keyword=%E3%83%95%E3%82%A3%E3%82%AA%E3%83%BC%E3%83%8D%E4%BA%80%E6%9C%89",
  "total": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buildings[]` | List of building records matching the keyword search. |
| `buildings[].building_id` | Archive building identifier string used for detailed property lookups. |
| `buildings[].name` | Official name of the building. |
| `buildings[].address` | Street address including ward/city, district, and block number. |
| `buildings[].access` | Nearest station name and estimated walking time in minutes. |
| `buildings[].area_text` | Floor area range across units in the building, formatted in square meters. |
| `buildings[].built_text` | Year and month of construction, including relative building age or completion status. |
| `buildings[].currently_listed` | Boolean flag indicating whether any unit in the building is currently listed for rent or sale. |
| `buildings[].property_type` | Property classification category, such as mansion (マンション). |
| `total` | Total number of buildings found matching the search criteria. |

### Notes

- Search matches substrings; entering a block address returns both the target building and any neighboring properties whose address contains that string.
- Results are paginated using the 1-based `page` parameter, with `next_page` returning `null` when no further pages exist.
- Set `open_only` to `true` to filter results strictly to buildings that have current listings.
- Use the returned `building_id` with [homes-co-jp/get-building](get-building.md) to fetch complete building details.
- Data comes from LIFULL HOME'S and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/homes-co-jp/search-buildings.json`](../../../catalog/models/homes-co-jp/search-buildings.json) · Store page: https://www.sandbase.ai/model/homes-co-jp/search-buildings
