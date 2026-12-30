# Tenders WA (tenders.wa.gov.au) Lookups API: pricing, parameters and code examples

`tenders-wa-gov-au/lookups` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Flookups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve an agency or region name to the id search_tenders / search_contracts expect.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flookups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flookups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/lookups", "list": "public_authorities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/lookups', {'list': 'public_authorities'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/lookups", {
  "list": "public_authorities"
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/lookups", sandbase.Params{
		"list": "public_authorities",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/lookups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `list` | string | yes | List.  |

## Details

This API returns reference lists of names and integer identifiers used across Western Australia's procurement search forms. It requires a single `list` parameter specifying the reference data type, such as public authorities, issuing agencies, regions, or pre-qualification levels. The returned IDs are designed for use as filter parameters in tender and contract query endpoints.

### Use cases

- Resolving a public authority or agency name to its numeric ID before querying tender listings.
- Populating region filter dropdowns with standardized location names and IDs.
- Looking up pre-qualification level IDs to filter opportunities by required supplier credentials.
- Validating and mapping agency identifiers when constructing automated contract searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/lookups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"list": "public_authorities"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `list` | string | Yes | List. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 245,
  "items": [
    {
      "id": -1,
      "name": "Any"
    }
  ],
  "list": "public_authorities",
  "observed_at_ms": 1798441919010,
  "url": "https://www.tenders.wa.gov.au/watenders/tender/search/tender-search.action?action=set_publicAuthority"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of lookup items returned in the list. |
| `items[]` | Array of lookup entries containing identifier and label pairs. |
| `items[].id` | Numeric identifier for the option, where -1 represents 'Any'. |
| `items[].name` | Human-readable name or label of the lookup entry. |
| `list` | The lookup category identifier matching the requested list parameter. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the reference data was captured. |
| `url` | The upstream web endpoint URL from which the lookup list was retrieved. |

### Notes

- Supported values for the `list` parameter include `public_authorities`, `issuing_agencies`, `regions`, and `pre_qualification_levels`.
- Each list includes an initial 'Any' sentinel entry with an `id` of `-1`.
- Returned IDs correspond to filter parameters used in [tenders-wa-gov-au/search-tenders](search-tenders.md) and [tenders-wa-gov-au/search-contracts](search-contracts.md).
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/lookups.json`](../../../catalog/models/tenders-wa-gov-au/lookups.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/lookups
