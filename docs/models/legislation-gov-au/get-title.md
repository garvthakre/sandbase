# Federal Register of Legislation Title Details API: pricing, parameters and code examples

`legislation-gov-au/get-title` · data API · Federal Register of Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register-of-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-au%2Fget-title#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting status, making date, series number, originating bill URI, and name/status history for a known Federal Register title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Fget-title#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Fget-title#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-au/get-title", "id": "C2004A03712"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-au/get-title', {'id': 'C2004A03712'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-au/get-title", {
  "id": "C2004A03712"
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
	result, err := c.Run(ctx, "legislation-gov-au/get-title", sandbase.Params{
		"id": "C2004A03712",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-au/get-title` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Register title ID (e.g. C2004A03712) or legislation.gov.au title URL.  |

## Details

This API retrieves metadata for an individual Australian Commonwealth legislation title using its register ID or canonical website URL. It returns legal status flags, registration and making dates, numbering details, and reference links to parliamentary bill records.

### Use cases

- Checking whether an Australian Act or statutory rule is currently in force.
- Retrieving the Parliament of Australia originating bill URI and making date for legal research.
- Verifying official legislative citations, including title name, series year, and act number.
- Checking if a principal Act has commenced amendments that are not yet incorporated into the current text.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-au/get-title" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "C2004A03712"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Register title ID (e.g. C2004A03712) or legislation.gov.au title URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_made_registered_at": "2005-01-01T00:00:00",
  "collection": "Act",
  "has_commenced_unincorporated_amendments": false,
  "id": "C2004A03712",
  "is_in_force": true,
  "is_principal": true,
  "legislation_url": "https://www.legislation.gov.au/C2004A03712",
  "making_date": "1988-12-14T00:00:00",
  "name": "Privacy Act 1988",
  "number": 119,
  "optional_series_number": null,
  "originating_bill_uri": "https://parlinfo.aph.gov.au/parlInfo/search/display/display.w3p;query=Id%3A\"legislation%2Fbillshistorical%2FHBILL198790V2100004\"",
  "publish_comments": null,
  "series_type": "Act",
  "source_url": "https://api.prod.legislation.gov.au/v1/titles('C2004A03712')",
  "status": "InForce",
  "sub_collection": null,
  "year": 1988
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique register identifier for the legislation title (for example, C2004A03712). |
| `name` | Official short title of the legislation, including its year of enactment. |
| `status` | Operational status string indicating whether the item is active, such as InForce. |
| `is_in_force` | Boolean flag indicating whether the law is currently enforceable. |
| `making_date` | ISO 8601 timestamp representing the date the instrument was made or received royal assent. |
| `number` | Sequential number assigned to the Act or statutory rule within its calendar year. |
| `year` | Calendar year in which the Act or statutory rule was passed or made. |
| `has_commenced_unincorporated_amendments` | Boolean indicating whether amendments that have commenced have yet to be integrated into the compiled text. |
| `originating_bill_uri` | URL linking to the ParlInfo historical record for the bill that produced this legislation. |

### Notes

- The `id` parameter accepts either an alphanumeric register ID (such as `C2004A03712`) or a full `legislation.gov.au` title URL.
- Fields such as `optional_series_number` and `sub_collection` return null when not applicable to the given title type.
- To locate a title ID by keyword or topic, use [legislation-gov-au/search-titles](search-titles.md).
- To view point-in-time compilations and individual text releases for this title, query [legislation-gov-au/list-versions](list-versions.md).
- Data comes from Federal Register of Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-au/get-title.json`](../../../catalog/models/legislation-gov-au/get-title.json) · Store page: https://www.sandbase.ai/model/legislation-gov-au/get-title
