# Géorisques Natural Disaster Declarations API: pricing, parameters and code examples

`georisques-gouv-fr/list-catnat` · data API · Géorisques · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-orisques.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=georisques-gouv-fr%2Flist-catnat#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Auditing historical flood, drought, storm, or landslide disaster declarations for a French commune.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Flist-catnat#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Flist-catnat#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "georisques-gouv-fr/list-catnat", "code_insee": "75056"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('georisques-gouv-fr/list-catnat', {'code_insee': '75056'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("georisques-gouv-fr/list-catnat", {
  "code_insee": "75056"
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
	result, err := c.Run(ctx, "georisques-gouv-fr/list-catnat", sandbase.Params{
		"code_insee": "75056",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/georisques-gouv-fr/list-catnat` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `page_size` | number |  | Number of decrees per page (default 20).  |
| `code_insee` | string | yes | 5-character French INSEE commune code (e.g. '75056').  |

## Details

This API retrieves official French natural disaster decrees (arrêtés CatNat) recognized for a given commune. It requires a 5-character INSEE commune code and accepts optional pagination parameters to navigate through historical declarations.

### Use cases

- Evaluating past flood, drought, or storm disaster declarations for property risk assessments.
- Verifying CatNat insurance claim eligibility based on officially published municipal decrees.
- Auditing historical natural hazard frequency across municipal boundaries for urban planning.
- Enriching real estate listings with historical climate hazard declaration records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/georisques-gouv-fr/list-catnat" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code_insee": "75056"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code_insee` | string | Yes | 5-character French INSEE commune code (e.g. '75056'). |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Number of decrees per page (default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_insee": "75056",
  "continuation": {
    "has_more": false,
    "next_page": null
  },
  "page": 1,
  "results": [
    {
      "code_national_catnat": "INTE0100460A",
      "date_debut_evt": "06/07/2001",
      "date_fin_evt": "07/07/2001",
      "date_publication_arrete": "06/08/2001",
      "date_publication_jo": "11/08/2001",
      "libelle_commune": "Paris",
      "libelle_risque_jo": "Inondations et/ou Coulées de Boue"
    }
  ],
  "total_pages": 1,
  "total_results": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_insee` | The 5-character French INSEE code identifying the queried commune. |
| `page` | The current 1-based page number returned in the response. |
| `total_pages` | The total number of available pagination pages for the query. |
| `total_results` | The total count of disaster decree records matching the specified commune code. |
| `continuation.has_more` | Boolean indicator showing whether additional pages of decrees exist. |
| `results[].code_national_catnat` | The official national identification code for the CatNat decree. |
| `results[].date_debut_evt` | Start date of the natural disaster event, formatted as DD/MM/YYYY. |
| `results[].date_fin_evt` | End date of the natural disaster event, formatted as DD/MM/YYYY. |
| `results[].date_publication_jo` | Date the decree was published in the French Official Journal (Journal Officiel), formatted as DD/MM/YYYY. |
| `results[].libelle_risque_jo` | Official hazard classification description as stated in the Journal Officiel (e.g., 'Sécheresse' or 'Inondations et/ou Coulées de Boue'). |

### Notes

- Requires a valid 5-character INSEE commune code passed via the `code_insee` parameter.
- Results are paginated using 1-based `page` indexing and configurable `page_size` (default 20).
- Event and publication dates are formatted as DD/MM/YYYY strings.
- To review general regulatory risk zoning for the same commune, query [georisques-gouv-fr/get-commune-risks](get-commune-risks.md).
- Data comes from Géorisques and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/georisques-gouv-fr/list-catnat.json`](../../../catalog/models/georisques-gouv-fr/list-catnat.json) · Store page: https://www.sandbase.ai/model/georisques-gouv-fr/list-catnat
