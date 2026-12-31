# Géorisques Regulated Industrial Facilities API: pricing, parameters and code examples

`georisques-gouv-fr/search-installations` · data API · Géorisques · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-orisques.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=georisques-gouv-fr%2Fsearch-installations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Seveso or ICPE-regulated industrial facilities, SIRET numbers, and inspection regimes in a French commune.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Fsearch-installations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Fsearch-installations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "georisques-gouv-fr/search-installations", "code_insee": "75056"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('georisques-gouv-fr/search-installations', {'code_insee': '75056'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("georisques-gouv-fr/search-installations", {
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
	result, err := c.Run(ctx, "georisques-gouv-fr/search-installations", sandbase.Params{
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

Same call via the path form: `POST /v1/api/georisques-gouv-fr/search-installations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `page_size` | number |  | Number of installations per page (default 20).  |
| `code_insee` | string | yes | 5-character French INSEE commune code (e.g. '75056').  |

## Details

This API retrieves classified industrial installations (ICPE) located within a specified French commune. It requires a 5-character French INSEE commune code and supports optional pagination parameters. The returned data includes establishment names, geographic coordinates, inspection regimes, Seveso statuses, and administrative identifiers.

### Use cases

- Identify high-risk Seveso industrial sites within a municipality for environmental zoning and land-use planning.
- Verify the ICPE regulatory regime and operational status of a commercial facility during corporate due diligence.
- Collect SIRET numbers and AIOT codes of local industrial facilities for environmental regulatory audits.
- Map the geographical coordinates of industrial establishments across a commune for risk proximity assessments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/georisques-gouv-fr/search-installations" \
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
| `page_size` | number | No | Number of installations per page (default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_insee": "75056",
  "continuation": {
    "has_more": true,
    "next_page": 2
  },
  "page": 1,
  "results": [
    {
      "adresse": "Ferme étang du Roi",
      "code_aiot": "0005403133",
      "code_postal": "21290",
      "commune": "Voulaines-les-Templiers",
      "etat_activite": null,
      "latitude": 48.865289,
      "longitude": 2.349556,
      "raison_sociale": "BONNARD",
      "regime": "Non ICPE",
      "siret": "83581043300028",
      "statut_seveso": null
    }
  ],
  "total_pages": 73,
  "total_results": 1457
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_insee` | The 5-character INSEE code of the queried French commune. |
| `continuation.has_more` | Boolean indicating whether additional pages of results are available. |
| `continuation.next_page` | The 1-based page index to retrieve in the subsequent request, or null if no further pages exist. |
| `total_results` | The total number of installations matching the query across all pages. |
| `results[].code_aiot` | Unique administrative identifier assigned to the installation within the French inspection database. |
| `results[].siret` | The 14-digit French business establishment identifier (SIRET) associated with the installation. |
| `results[].raison_sociale` | Legal entity or trade name operating the industrial facility. |
| `results[].regime` | Regulatory classification under French environmental law (e.g., 'Enregistrement' or 'Non ICPE'). |
| `results[].statut_seveso` | European Seveso directive risk tier of the installation, such as 'Non Seveso' or null. |
| `results[].latitude` | WGS 84 latitude coordinate of the site in decimal degrees. |

### Notes

- Requests require a valid 5-character INSEE commune code (such as '75056' for Paris) rather than a postal code.
- Pagination is handled via 'page' (default 1) and 'page_size' (default 20), with progression indicated by 'continuation.has_more' and 'continuation.next_page'.
- Fields such as 'etat_activite' and 'statut_seveso' can return null if the facility lacks a specific Seveso classification or recorded operational state.
- To evaluate overall natural and technological hazard profiles for the same commune, query [georisques-gouv-fr/get-commune-risks](get-commune-risks.md).
- Data comes from Géorisques and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/georisques-gouv-fr/search-installations.json`](../../../catalog/models/georisques-gouv-fr/search-installations.json) · Store page: https://www.sandbase.ai/model/georisques-gouv-fr/search-installations
