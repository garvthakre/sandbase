# Lobbying Disclosure Act filings Client Details API: pricing, parameters and code examples

`lda/get-client` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fget-client#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a client_id and need that client record and its registrant.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-client#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-client#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/get-client", "client_id": 52683}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/get-client', {'client_id': 52683})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/get-client", {
  "client_id": 52683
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
	result, err := c.Run(ctx, "lda/get-client", sandbase.Params{
		"client_id": 52683,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/get-client` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `client_id` | number | yes | Client id (one registrant-client relationship).  |

## Details

This API retrieves a single lobbying client record using its unique numeric client identifier. It returns client details such as legal name, operational description, location, effective relationship date, and the associated registrant organization.

### Use cases

- Verify the principal place of business and registration status for a specific lobbying client.
- Identify which lobbying firm or registrant represents a client under a given relationship ID.
- Check whether a client is categorized as a government entity or self-representing organization.
- Enrich client records discovered via search endpoints with full address and registrant details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/get-client" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client_id": 52683}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `client_id` | number | Yes | Client id (one registrant-client relationship). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client": {
    "client_government_entity": null,
    "client_id": 52683,
    "client_self_select": false,
    "country": "US",
    "country_display": "United States of America",
    "effective_date": "2022-07-15",
    "general_description": "Technology company",
    "id": 52683,
    "name": "GOOGLE CLIENT SERVICES LLC",
    "ppb_country": "US",
    "ppb_country_display": "United States of America",
    "ppb_state": "CA",
    "ppb_state_display": "California",
    "registrant": {
      "address_1": "555 12th Street NW",
      "address_2": "Suite 1100",
      "address_3": null,
      "address_4": null,
      "city": "Washington",
      "contact_name": "KENISHA RUSSELL",
      "contact_telephone": "+1 202-434-7310",
      "country": "US",
      "country_display": "United States of America",
      "description": "Government relations consulting firm",
      "dt_updated": "2026-07-30T09:02:35.483554-04:00",
      "house_registrant_id": 33962,
      "id": 25603,
      "name": "ML STRATEGIES, LLC",
      "ppb_country": "US",
      "ppb_country_display": "United States of America",
      "state": "DC",
      "state_display": "District of Columbia",
      "url": "https://lda.gov/api/v1/registrants/25603/",
      "zip": "20004"
    },
    "state": "CA",
    "state_display": "California",
    "url": "https://lda.gov/api/v1/clients/52683/"
  },
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442530322,
  "source_url": "https://lda.gov/api/v1/clients/52683/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `client.id` | Unique integer identifier for the client record. |
| `client.name` | Official legal name of the lobbying client organization or individual. |
| `client.general_description` | Text summary describing the client's industry or business activities. |
| `client.effective_date` | Date the client representation began, formatted as YYYY-MM-DD. |
| `client.client_government_entity` | Flag indicating whether the client is a government entity, or null if not applicable. |
| `client.ppb_state` | Two-letter state or territory code for the client's principal place of business. |
| `client.registrant.id` | Unique integer identifier for the lobbying registrant representing this client. |
| `client.registrant.name` | Name of the lobbying organization or firm registered to lobby on behalf of the client. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the record was retrieved from the source database. |

### Notes

- The request requires a single numeric client_id; non-numeric values are not accepted.
- If you need to discover a client's ID by name or location, use [lda/search-clients](search-clients.md).
- To view broader registration details and all other clients represented by the registrant, query [lda/get-registrant](get-registrant.md) using client.registrant.id.
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/get-client.json`](../../../catalog/models/lda/get-client.json) · Store page: https://www.sandbase.ai/model/lda/get-client
