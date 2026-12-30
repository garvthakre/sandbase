# French Company Search Near Point API: pricing, parameters and code examples

`recherche-entreprises/search-near-point` · data API · Recherche d'entreprises · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recherche-d-entreprises.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recherche-entreprises%2Fsearch-near-point#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find French companies and establishments within a radius of latitude and longitude coordinates. Filter results by NAF activity code or section.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recherche-entreprises%2Fsearch-near-point#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recherche-entreprises%2Fsearch-near-point#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recherche-entreprises/search-near-point", "lat": 10, "long": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recherche-entreprises/search-near-point', {'lat': 10, 'long': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recherche-entreprises/search-near-point", {
  "lat": 10,
  "long": 10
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
	result, err := c.Run(ctx, "recherche-entreprises/search-near-point", sandbase.Params{
		"lat": 10,
		"long": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recherche-entreprises/search-near-point` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number | yes | Latitude (WGS84) of the centre point.  |
| `long` | number | yes | Longitude (WGS84) of the centre point.  |
| `page` | number |  | Page number (1-based). Pass `next_page` from the previous answer. page * per_page may not exceed 10,000.  |
| `per_page` | number |  | Results per page, 1-25 (API cap).  |
| `naf_codes` | array |  | Main activity of the legal unit, NAF rév. 2 / APE codes such as 70.10Z (7010Z accepted); any of them matches. The API applies it to the unit, not to the establishment in the radius (each matching establishment reports…  |
| `radius_km` | number |  | Search radius in km, up to 50.  |
| `naf_sections` | array |  | NAF sections of the main activity: A agriculture, B mining, C manufacturing, D energy, E water/waste, F construction, G wholesale/retail trade, H transport, I accommodation/food, J information/communication, K…  |
| `sort_by_size` | boolean |  | true: order by company size (number of establishments) instead of relevance.  |

## Details

Returns French legal units that operate at least one establishment within a designated radius of a geographic coordinate point, up to 50 km. Each result includes the full company record along with the specific establishments located inside the search radius. The query requires latitude and longitude coordinates and supports filtering by primary NAF activity codes or sections.

### Use cases

- Identify all restaurant companies operating physical branches within 1 km of a prospective business site.
- Map corporate headquarters and management offices located within a specific commercial business district.
- Analyze competitive density for retail and grocery chains around a target neighborhood.
- Verify the presence of active commercial establishments near an infrastructure project.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recherche-entreprises/search-near-point" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lat": 10, "long": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lat` | number | Yes | Latitude (WGS84) of the centre point. |
| `long` | number | Yes | Longitude (WGS84) of the centre point. |
| `naf_codes` | array<string> | No | Main activity of the legal unit, NAF rév. 2 / APE codes such as 70.10Z (7010Z accepted); any of them matches. The API applies it to the unit, not to the establishment in the radius (each matching establishment reports its own naf_code). |
| `naf_sections` | array<string> | No | NAF sections of the main activity: A agriculture, B mining, C manufacturing, D energy, E water/waste, F construction, G wholesale/retail trade, H transport, I accommodation/food, J information/communication, K finance/insurance, L real estate, M professional/scientific/technical (incl. head offices 70.10Z), N administrative support, O public administration, P education, Q health/social, R arts/recreation, S other services, T households, U extraterritorial. |
| `page` | number | No | Page number (1-based). Pass `next_page` from the previous answer. page * per_page may not exceed 10,000. |
| `per_page` | number | No | Results per page, 1-25 (API cap). |
| `radius_km` | number | No | Search radius in km, up to 50. |
| `sort_by_size` | boolean | No | true: order by company size (number of establishments) instead of relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "notice": "Source: API Recherche d'entreprises (DINUM, annuaire-entreprises.data.gouv.fr), compiled from INSEE Sirene, INPI RNE and other French public registers; Licen...",
  "observed_at_ms": 1797150601541,
  "page": 1,
  "per_page": 10,
  "results": [],
  "source_url": "https://recherche-entreprises.api.gouv.fr/near_point?lat=10&long=10&radius=5&page=1&per_page=10",
  "total_pages": 0,
  "total_results": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current page number returned in the response (1-based). |
| `per_page` | The number of company records requested per page, up to a maximum of 25. |
| `total_pages` | The total number of available result pages matching the search criteria. |
| `total_results` | The total count of French legal units matching the coordinate and radius filters. |
| `next_page` | The integer page number to retrieve in the next request, or null if no further pages exist. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the query was executed. |
| `source_url` | The underlying upstream query URL generated to fetch the result set. |

### Notes

- Coordinates must be provided as WGS84 decimal degrees using `lat` and `long`, with an optional `radius_km` capped at 50 km.
- Activity filters (`naf_codes` and `naf_sections`) apply to the overall legal unit's primary activity, not necessarily the individual establishment inside the radius.
- Pagination supports up to 25 items per page (`per_page`), and the product of `page` and `per_page` cannot exceed 10,000.
- To look up an individual entity by its SIREN identifier instead of geographic proximity, use [recherche-entreprises/get-company](get-company.md).
- Data comes from French Company Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recherche-entreprises/search-near-point.json`](../../../catalog/models/recherche-entreprises/search-near-point.json) · Store page: https://www.sandbase.ai/model/recherche-entreprises/search-near-point
