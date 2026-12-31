# Publicpurchase.com Agency Directory API: pricing, parameters and code examples

`publicpurchase/list-agencies` · data API · Publicpurchase.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/publicpurchase-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=publicpurchase%2Flist-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an agency's `agency_id` for `list_agency_open_bids` or `get_agency`, or enumerate the agencies of a state or province.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=publicpurchase%2Flist-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "publicpurchase/list-agencies", "region": "WA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('publicpurchase/list-agencies', {'region': 'WA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("publicpurchase/list-agencies", {
  "region": "WA"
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
	result, err := c.Run(ctx, "publicpurchase/list-agencies", sandbase.Params{
		"region": "WA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/publicpurchase/list-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string | yes | Two-letter US state/territory or Canadian province code, e.g. `WA`, `UT`, `ON` (see `list_regions`). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns all public procurement agencies registered under a given state or province on Public Purchase, including both native and syndicated organizations. It requires a two-letter region code representing a US state, territory, or Canadian province. The response provides agency names, unique identifiers, portal URLs, and listing types.

### Use cases

- Discover an agency's unique identifier to fetch its current solicitations using publicpurchase/list-agency-open-bids.
- Compile a complete registry of local government buyers, school districts, and public authorities in a specific state.
- Determine whether an agency manages bids directly on the portal or references an external syndicated site.
- Retrieve direct URLs to an agency's public bid board and buyer home page.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/publicpurchase/list-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "WA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | Yes | Two-letter US state/territory or Canadian province code, e.g. `WA`, `UT`, `ON` (see `list_regions`). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "agency_id": "asotinco,wa",
      "home_url": "https://www.publicpurchase.com/gems/asotinco,wa/buyer/public/home",
      "kind": "native",
      "name": "Asotin County",
      "public_bids_url": "https://www.publicpurchase.com/gems/asotinco,wa/buyer/public/publicInfo",
      "syndicated_org_id": null
    }
  ],
  "count": 269,
  "observed_at_ms": 1798473354608,
  "region": "WA",
  "region_name": "Washington",
  "source_url": "https://www.publicpurchase.com/gems/global/home/getAgenciesByRegion?region=WA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[].agency_id` | Unique identifier slug for the agency, formatted as a slug like 'asotinco,wa' or with a syndicated prefix. |
| `agencies[].name` | Official display name of the public agency, school district, or municipality. |
| `agencies[].kind` | Hosting status of the agency on the platform, indicating 'native' for fully hosted agencies or syndicated for external organizations. |
| `agencies[].home_url` | URL pointing to the agency's primary buyer home page on Public Purchase. |
| `agencies[].public_bids_url` | URL to the public open-bid page where active solicitations and agency procurement notices are listed. |
| `agencies[].syndicated_org_id` | Numeric identifier assigned to syndicated agencies, or null if the agency is native. |
| `count` | Total number of agencies returned for the specified region. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the agency data was captured. |
| `region` | Two-letter region code specified in the request. |
| `region_name` | Full name of the state, province, or territory corresponding to the region code. |

### Notes

- Valid two-letter codes for the region parameter can be discovered via [publicpurchase/list-regions](list-regions.md).
- Results are returned as a single unpaginated list, with up to approximately 1,100 agencies in large regions like California.
- A known region with zero registered buyers returns a valid empty agencies array, whereas an invalid or unknown code returns a not_found error.
- Obtained agency_id values can be passed directly to [publicpurchase/list-agency-open-bids](list-agency-open-bids.md) and [publicpurchase/get-agency](get-agency.md).
- Data comes from Publicpurchase.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/publicpurchase/list-agencies.json`](../../../catalog/models/publicpurchase/list-agencies.json) · Store page: https://www.sandbase.ai/model/publicpurchase/list-agencies
