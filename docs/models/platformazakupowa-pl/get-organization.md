# Platforma Zakupowa Organization Details API: pricing, parameters and code examples

`platformazakupowa-pl/get-organization` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Fget-organization#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a REGON seen in list_organizations or a tender issuer to the buyer's registry details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-organization#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fget-organization#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/get-organization", "regon": "670110416"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/get-organization', {'regon': '670110416'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/get-organization", {
  "regon": "670110416"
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
	result, err := c.Run(ctx, "platformazakupowa-pl/get-organization", sandbase.Params{
		"regon": "670110416",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/get-organization` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `regon` | string | yes | REGON, 9 or 14 digits. Pattern: ^[0-9]{9}([0-9]{5})?$.  |

## Details

Returns profile and registry details for a single contracting authority indexed on Platforma Ofertowa. It takes a Polish National Business Registry number (REGON) as a query input. The payload includes legal identifiers, full address details, geographic coordinates, and public portal links.

### Use cases

- Look up legal registry details (such as NIP or KRS) for an organization identified in tender search results.
- Verify buyer address information and NUTS3 statistical territorial coding before submitting a bid.
- Map contracting authority locations using geographic latitude and longitude coordinates.
- Resolve a REGON discovered through [platformazakupowa-pl/list-organizations](list-organizations.md) to its full profile and official web portal link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/get-organization" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"regon": "670110416"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `regon` | string | Yes | REGON, 9 or 14 digits. Pattern: ^[0-9]{9}([0-9]{5})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apartment_number": null,
  "city": "Radom",
  "community": "Radom",
  "country": "Polska",
  "created_at": "2025-09-30 06:19:10",
  "district": "Radom",
  "id": "000402b3-6961-4172-ab39-6bbcb4f13477",
  "is_active": true,
  "krs": null,
  "latitude": 51.4062662,
  "longitude": 21.1660395,
  "name": "WODOCIĄGI MIEJSKIE W RADOMIU SPÓŁKA Z OGRANICZONĄ ODPOWIEDZIALNOŚCIĄ",
  "nip": "7960101560",
  "nuts3": "PL921",
  "observed_at_ms": 1798437982344,
  "postal_code": "26-600",
  "property_number": "4",
  "region": "MAZOWIECKIE",
  "regon": "670110416",
  "street": "ul. Filtrowa",
  "type": "p",
  "url": "https://platformaofertowa.pl/pl/metaorganizations/details/670110416"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Internal unique identifier for the organization profile formatted as a UUID string. |
| `name` | Official registered legal name of the organization. |
| `regon` | Polish statistical business identification number (REGON) consisting of 9 or 14 digits. |
| `nip` | Polish tax identification number (NIP) for the organization. |
| `nuts3` | Standard European Nomenclature of Territorial Units for Statistics level 3 regional code (e.g., 'PL921'). |
| `latitude` | Geographic latitude coordinate of the organization's address in decimal degrees. |
| `longitude` | Geographic longitude coordinate of the organization's address in decimal degrees. |
| `is_active` | Boolean flag indicating whether the contracting authority account is currently active. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when this record was observed or indexed. |
| `url` | Direct URL to the organization's public detail page on the platformaofertowa.pl portal. |

### Notes

- The `regon` parameter must be a string containing exactly 9 or 14 numeric digits matching the regex `^[0-9]{9}([0-9]{5})?$`.
- Optional registry fields such as `krs` and address components like `apartment_number` return `null` when not recorded.
- Use [platformazakupowa-pl/list-buyer-proceedings](list-buyer-proceedings.md) to retrieve tenders and procurement proceedings published by the resolved organization.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/get-organization.json`](../../../catalog/models/platformazakupowa-pl/get-organization.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/get-organization
