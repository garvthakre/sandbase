# Service-Public.fr Public Office Directory API: pricing, parameters and code examples

`service-public-gouv-fr/search-directory` · data API · Service-Public.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/service-public-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=service-public-gouv-fr%2Fsearch-directory#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up contact details, addresses, phone numbers, websites, and SIRET identifiers of French public offices (mairies, prefectures, CCAS, CAF, CPAM, France Services).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fsearch-directory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fsearch-directory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "service-public-gouv-fr/search-directory"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('service-public-gouv-fr/search-directory', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("service-public-gouv-fr/search-directory", {});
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
	result, err := c.Run(ctx, "service-public-gouv-fr/search-directory", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/service-public-gouv-fr/search-directory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Optional city or location name matched against address (adresse).  |
| `limit` | number |  | Maximum records to return (default 10).  |
| `query` | string |  | Optional keyword matched against organization name (nom).  |
| `offset` | number |  | Pagination offset (default 0).  |
| `postal_code` | string |  | Optional French postal code or department prefix (e.g. 75001, 69). Pattern: ^[0-9]{2,5}$.  |
| `service_type` | string |  | Optional official pivot service type (e.g. mairie, prefecture, ccas, caf, cpam, france_services).  |

## Details

This API queries the French Public Administration Directory to return contact information, physical addresses, SIRET identifiers, and website links for government offices and public services. Requests can filter records using optional parameters such as organization keywords, city names, postal codes or department prefixes, and service type categories.

### Use cases

- Locating local town halls (mairies) or prefectures by postal code or city name.
- Retrieving official phone numbers and email contacts for social assistance agencies like CCAS or CAF.
- Looking up 14-digit SIRET registration numbers for public entities.
- Embedding direct links to official Service-Public administration directory pages within civic applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/service-public-gouv-fr/search-directory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Optional city or location name matched against address (adresse). |
| `limit` | number | No | Maximum records to return (default 10). |
| `offset` | number | No | Pagination offset (default 0). |
| `postal_code` | string | No | Optional French postal code or department prefix (e.g. 75001, 69). Pattern: ^[0-9]{2,5}$. |
| `query` | string | No | Optional keyword matched against organization name (nom). |
| `service_type` | string | No | Optional official pivot service type (e.g. mairie, prefecture, ccas, caf, cpam, france_services). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "items": [
    {
      "address": "Place de la Mairie, 77120 Mouroux",
      "category": "SL",
      "city": "Mouroux",
      "email": null,
      "id": "41b84cf9-4618-40fe-8c0e-c87c2b8a5028",
      "name": "Centre communal d'action sociale (CCAS) - Mouroux",
      "phone": "+33164038946",
      "postal_code": "77120",
      "service_types": [
        "ccas"
      ],
      "siret": "26770048200016",
      "updated_at": "2026-06-18T22:45:39+00:00",
      "url": "https://lannuaire.service-public.gouv.fr/ile-de-france/seine-et-marne/41b84cf9-4618-40fe-8c0e-c87c2b8a5028",
      "website": "https://www.ville-mouroux.fr/"
    }
  ],
  "offset": 0,
  "returned": 10,
  "total_count": 93771,
  "url": "https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?limit=10&offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of administrative records matching the search query across the entire directory. |
| `has_more` | Boolean flag indicating whether additional records exist past the current pagination offset. |
| `items[].id` | Unique UUID assigned to the administrative establishment record. |
| `items[].name` | Official name of the public administration service or office. |
| `items[].address` | Full physical street address, including city and postal code. |
| `items[].postal_code` | Five-digit French postal code where the office is located. |
| `items[].service_types[]` | Classification slug representing the functional type of office (such as ccas, mairie, or commissariat_police). |
| `items[].siret` | 14-digit French establishment identification number (SIRET), or null if not registered. |
| `items[].phone` | Telephone contact number for the facility, formatted in national or international notation. |
| `items[].updated_at` | ISO 8601 timestamp recording when the directory entry was last updated. |

### Notes

- Pagination is managed via `limit` (default 10) and `offset` (default 0).
- The `postal_code` parameter accepts 2 to 5 digits, allowing filtering by a specific postal code (e.g., 75001) or an entire department prefix (e.g., 69).
- Fields such as `email`, `website`, and `siret` will return `null` when no data is recorded for the entity.
- To find instructions and requirements for official administrative tasks linked to these offices, use [service-public-gouv-fr/search-procedures](search-procedures.md).
- Data comes from Service-Public.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/service-public-gouv-fr/search-directory.json`](../../../catalog/models/service-public-gouv-fr/search-directory.json) · Store page: https://www.sandbase.ai/model/service-public-gouv-fr/search-directory
