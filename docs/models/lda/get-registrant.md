# Lobbying Disclosure Act filings Registrant Details API: pricing, parameters and code examples

`lda/get-registrant` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fget-registrant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a registrant_id and need the registrant's record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-registrant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-registrant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/get-registrant", "registrant_id": 682}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/get-registrant', {'registrant_id': 682})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/get-registrant", {
  "registrant_id": 682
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
	result, err := c.Run(ctx, "lda/get-registrant", sandbase.Params{
		"registrant_id": 682,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/get-registrant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `registrant_id` | number | yes | Senate registrant id.  |

## Details

This API retrieves detailed record information for a single lobbying registrant using their unique Senate registrant identifier. The response provides the registrant's organization name, House identifier, business description, physical address, and designated contact person.

### Use cases

- Looking up the mailing address and direct contact officer for a specific lobbying firm.
- Cross-referencing a Senate registrant ID with its corresponding House registrant ID.
- Validating the official organization name and primary business description of a lobbying entity.
- Tracking the last modification timestamp of a registrant profile to monitor account changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/get-registrant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registrant_id": 682}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `registrant_id` | number | Yes | Senate registrant id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442545319,
  "registrant": {
    "address_1": "2001 K St NW",
    "address_2": null,
    "address_3": null,
    "address_4": null,
    "city": "WASHINGTON",
    "contact_name": "BRIAN POMPER",
    "contact_telephone": "+1 202-887-4000",
    "country": "US",
    "country_display": "United States of America",
    "description": "Law firm",
    "dt_updated": "2026-07-30T23:00:42.376033-04:00",
    "house_registrant_id": 31784,
    "id": 682,
    "name": "AKIN GUMP STRAUSS HAUER & FELD",
    "ppb_country": "US",
    "ppb_country_display": "United States of America",
    "state": "DC",
    "state_display": "District of Columbia",
    "url": "https://lda.gov/api/v1/registrants/682/",
    "zip": "20006"
  },
  "source_url": "https://lda.gov/api/v1/registrants/682/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `registrant.id` | The unique numeric Senate identifier for the lobbying registrant. |
| `registrant.house_registrant_id` | The corresponding numeric identifier assigned by the House of Representatives. |
| `registrant.name` | The full official name of the lobbying registrant. |
| `registrant.description` | Text describing the registrant's line of business or organization type. |
| `registrant.contact_name` | The full name of the designated contact individual for the registrant. |
| `registrant.contact_telephone` | The contact telephone number formatted with country code. |
| `registrant.dt_updated` | ISO 8601 timestamp with timezone offset showing when the registrant record was last modified. |
| `registrant.ppb_country` | Two-letter country code for the registrant's principal place of business. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the record was captured. |

### Notes

- The request requires a numeric `registrant_id` matching the Senate's registry ID.
- Unused address components such as `address_2` through `address_4` return `null`.
- To locate a registrant's ID by name or location, use [lda/search-registrants](search-registrants.md).
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/get-registrant.json`](../../../catalog/models/lda/get-registrant.json) · Store page: https://www.sandbase.ai/model/lda/get-registrant
