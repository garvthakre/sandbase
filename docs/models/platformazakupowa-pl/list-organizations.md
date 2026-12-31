# Platforma Zakupowa Organization Directory API: pricing, parameters and code examples

`platformazakupowa-pl/list-organizations` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Flist-organizations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate buyers; follow `regon` into get_organization.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Flist-organizations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Flist-organizations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/list-organizations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/list-organizations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/list-organizations", {});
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
	result, err := c.Run(ctx, "platformazakupowa-pl/list-organizations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/list-organizations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Pass the previous call's `next_offset` to continue.  |

## Details

This API retrieves a paginated directory of Polish public contracting authorities and buyers from Platforma Ofertowa. It returns organizational details including official names, Polish business and tax IDs (REGON, NIP, KRS), postal addresses, and geographic coordinates. The endpoint accepts optional pagination parameters specifying the item limit and offset.

### Use cases

- Compiling a comprehensive master index of Polish contracting authorities for supplier compliance checks.
- Mapping public procurement authorities by region using geographic coordinates and NUTS-3 codes.
- Resolving company names to official Polish business identifiers such as REGON and NIP.
- Discovering organization REGON identifiers to feed downstream tender and proceeding lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/list-organizations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Pass the previous call's `next_offset` to continue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count_all": 25695,
  "country": "PL",
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798437984564,
  "offset": 0,
  "organizations": [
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
      "postal_code": "26-600",
      "property_number": "4",
      "region": "MAZOWIECKIE",
      "regon": "670110416",
      "street": "ul. Filtrowa",
      "type": "p",
      "url": "https://platformaofertowa.pl/pl/metaorganizations/details/670110416"
    }
  ],
  "source_url": "https://platformaofertowa.pl/pl/metaorganizations/list"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count_all` | The total number of organizations available in the directory. |
| `next_offset` | The offset value to pass in the subsequent request to retrieve the next page of records. |
| `organizations[].id` | Internal UUID for the organization record. |
| `organizations[].name` | The official registered name of the contracting organization. |
| `organizations[].regon` | The 9-digit or 14-digit Polish national business registry number (REGON). |
| `organizations[].nip` | The 10-digit Polish tax identification number (NIP). |
| `organizations[].nuts3` | NUTS-3 territorial classification code corresponding to the organization's location. |
| `organizations[].latitude` | Geographic latitude coordinate of the organization's address in decimal degrees. |
| `organizations[].longitude` | Geographic longitude coordinate of the organization's address in decimal degrees. |

### Notes

- Pagination is controlled using the `limit` and `offset` request parameters; pass the returned `next_offset` value into subsequent requests to iterate through the directory.
- You can pass the returned `regon` value into [platformazakupowa-pl/get-organization](get-organization.md) to view detailed profile data for a specific buyer.
- To view active and historical tenders published by a specific authority, pass the buyer identifier into [platformazakupowa-pl/list-buyer-proceedings](list-buyer-proceedings.md).
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/list-organizations.json`](../../../catalog/models/platformazakupowa-pl/list-organizations.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/list-organizations
