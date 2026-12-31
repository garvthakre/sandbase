# Publicpurchase.com Agency Details API: pricing, parameters and code examples

`publicpurchase/get-agency` · data API · Publicpurchase.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/publicpurchase-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=publicpurchase%2Fget-agency#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve an agency id (or a pasted agency page URL) to the agency's identity and links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Fget-agency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Fget-agency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "publicpurchase/get-agency", "agency_id": "asotinco,wa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('publicpurchase/get-agency', {'agency_id': 'asotinco,wa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("publicpurchase/get-agency", {
  "agency_id": "asotinco,wa"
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
	result, err := c.Run(ctx, "publicpurchase/get-agency", sandbase.Params{
		"agency_id": "asotinco,wa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/publicpurchase/get-agency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively, a pasted agency page URL (https://www.publicpurchase.com/gems/bellevue,wa/buyer/public/home or .../gems/buyer/public/home?syndicatedOrgId=6252&region=UT).  |
| `agency_id` | string |  | Agency id from `list_agencies`: a native slug such as `bellevue,wa`, or `syndicated:6252,ut` for an agency hosted elsewhere. Pattern: ^([A-Za-z0-9][A-Za-z0-9_.-]*\|syndicated:[0-9]+),[A-Za-z]{2}$.  |

## Details

Returns profile information, portal URLs, and regional metadata for a specific public agency on Public Purchase. It requires either an agency identifier or a direct Public Purchase agency home page URL as input. The response includes the agency's official website, logo URL, geographic region, and portal links.

### Use cases

- Resolve a pasted Public Purchase agency portal URL to a standardized agency identifier.
- Retrieve an agency's official external website and logo image to populate vendor directory profiles.
- Determine whether an agency operates natively on Public Purchase or as a syndicated external organization.
- Direct users to the public procurement portal links for a specific municipality or county.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/publicpurchase/get-agency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency_id": "asotinco,wa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Agency id from `list_agencies`: a native slug such as `bellevue,wa`, or `syndicated:6252,ut` for an agency hosted elsewhere. Pattern: ^([A-Za-z0-9][A-Za-z0-9_.-]*/syndicated:[0-9]+),[A-Za-z]{2}$. |
| `url` | string | No | Alternatively, a pasted agency page URL (https://www.publicpurchase.com/gems/bellevue,wa/buyer/public/home or .../gems/buyer/public/home?syndicatedOrgId=6252&region=UT). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_id": "asotinco,wa",
  "home_url": "https://www.publicpurchase.com/gems/asotinco,wa/buyer/public/home",
  "kind": "native",
  "logo_url": "https://www.publicpurchase.com/gems/docviewer/logo/341783/50129965",
  "name": "Asotin County",
  "observed_at_ms": 1798476660509,
  "open_bids_login_required": true,
  "public_bids_url": "https://www.publicpurchase.com/gems/asotinco,wa/buyer/public/publicInfo",
  "region": "WA",
  "region_name": "Washington",
  "source_url": "https://www.publicpurchase.com/gems/asotinco,wa/buyer/public/home",
  "syndicated_org_id": null,
  "website_url": "http://co.asotin.wa.us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency_id` | Identifier for the agency, formatted as a native slug with a state code or as a syndicated organization ID. |
| `name` | Official name of the agency. |
| `kind` | Agency hosting type, such as native. |
| `region` | Two-letter state or region abbreviation. |
| `region_name` | Full name of the state or region. |
| `website_url` | URL of the agency's official public website, or null if unpublished. |
| `logo_url` | URL pointing to the agency's uploaded logo image, or null if not provided. |
| `public_bids_url` | Public Purchase portal URL for the agency's public procurement information. |
| `open_bids_login_required` | Boolean flag indicating whether viewing open bids directly on the agency home page requires a supplier login. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the agency record was retrieved. |

### Notes

- Provide either `agency_id` (matching patterns like `asotinco,wa` or `syndicated:6252,ut`) or a full agency home page `url`.
- Unrecognized agency identifiers or invalid portal URLs return a `not_found` error.
- The agency home page open bid table requires authentication; use [publicpurchase/list-agency-open-bids](list-agency-open-bids.md) to fetch open solicitations without a supplier login.
- Agency IDs can be discovered by state or territory using [publicpurchase/list-agencies](list-agencies.md).
- Data comes from Publicpurchase.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/publicpurchase/get-agency.json`](../../../catalog/models/publicpurchase/get-agency.json) · Store page: https://www.sandbase.ai/model/publicpurchase/get-agency
