# Reclame Aqui Company Search API: pricing, parameters and code examples

`reclame-aqui/search-companies` · data API · Reclame Aqui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reclame-aqui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reclame-aqui%2Fsearch-companies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a company's shortname and numeric id from a name or CNPJ before calling company, company_complaints or search_complaints.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reclame-aqui%2Fsearch-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reclame-aqui%2Fsearch-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reclame-aqui/search-companies", "query": "magazine luiza"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reclame-aqui/search-companies', {'query': 'magazine luiza'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reclame-aqui/search-companies", {
  "query": "magazine luiza"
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
	result, err := c.Run(ctx, "reclame-aqui/search-companies", sandbase.Params{
		"query": "magazine luiza",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reclame-aqui/search-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Maximum number of companies to return (default 10, at most 50).  |
| `query` | string | yes | Company name, brand, previous name or CNPJ (digits only or formatted).  |

## Details

The Reclame Aqui Search Companies API returns matching company profiles based on a text search query such as a brand name, company title, or Brazilian tax ID (CNPJ). It returns identifiers including the company shortname and numeric ID, as well as reputation badges, overall review scores, solution rates, and recent complaint volumes. Each distinct profile—such as physical versus online branches of the same brand—is returned as an individual record.

### Use cases

- Resolve a company name or CNPJ into an exact shortname and company ID before fetching detailed profiles or complaints.
- Compare reputation ratings and customer resolution rates across different branches or storefronts of a single brand.
- Screen vendors or merchant partners by looking up their 6-month complaint volume and overall Reclame Aqui reputation score.
- Verify whether a business has an active Reclame Aqui listing using its standardized 14-digit CNPJ.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reclame-aqui/search-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "magazine luiza"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Company name, brand, previous name or CNPJ (digits only or formatted). |
| `size` | number | No | Maximum number of companies to return (default 10, at most 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "city": "FRANCA",
      "cnpj": "47960950000121",
      "complaints_6m": 53479,
      "created": "2008-07-28T00:01:00",
      "id": "29266",
      "logo": "https://raichu-uploads.s3.amazonaws.com/logo_magazine-luiza-loja-online_asIky4.png",
      "main_segment": {
        "shortname": "varejo",
        "title": "Varejo"
      },
      "name": "Magazine Luiza - Loja Online",
      "reputation": "GREAT",
      "score": 8.2,
      "segment": {
        "shortname": "marketplaces",
        "title": "Marketplaces"
      },
      "shortname": "magazine-luiza-loja-online",
      "solved_rate": 89.6,
      "state": "SP",
      "url": "https://www.reclameaqui.com.br/empresa/magazine-luiza-loja-online/",
      "verified": false,
      "website": "http://www.magazineluiza.com.br"
    }
  ],
  "count": 10,
  "country": "BR",
  "language": "pt-BR",
  "observed_at_ms": 1797168192749,
  "query": "magazine luiza"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].id` | Unique identifier for the company profile on Reclame Aqui, returned as a string. |
| `companies[].shortname` | URL slug and identifier used for the company profile in subsequent API calls. |
| `companies[].name` | Display name of the company or specific brand channel. |
| `companies[].cnpj` | Brazilian business tax identification number (CNPJ), unformatted or formatted. |
| `companies[].reputation` | Reclame Aqui reputation tier (e.g., GREAT, RA1000, or NO_INDEX when unrated). |
| `companies[].score` | Overall customer satisfaction score out of 10, or null if the profile lacks sufficient ratings. |
| `companies[].solved_rate` | Percentage of reported customer complaints that have been resolved, or null if uncalculated. |
| `companies[].complaints_6m` | Total count of complaints logged against this company profile in the last six months. |
| `companies[].segment.title` | Specific industry category title assigned to the business profile. |
| `count` | Total number of company results returned in the current response array. |

### Notes

- The query parameter accepts brand names, historical company names, or CNPJs with or without punctuation.
- Results can be constrained using the size parameter, which defaults to 10 and accepts a maximum value of 50.
- If no matching profiles are found, the API returns a 200 response with an empty companies list.
- Use the returned shortname or id to retrieve detailed profile data via [reclame-aqui/company](company.md) or query public feedback using [reclame-aqui/company-complaints](company-complaints.md).
- Data comes from Reclame Aqui and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reclame-aqui/search-companies.json`](../../../catalog/models/reclame-aqui/search-companies.json) · Store page: https://www.sandbase.ai/model/reclame-aqui/search-companies
