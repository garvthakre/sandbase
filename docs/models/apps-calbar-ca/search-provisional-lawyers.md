# State Bar of California Attorney Search Provisional Lawyers API: pricing, parameters and code examples

`apps-calbar-ca/search-provisional-lawyers` · data API · State Bar of California Attorney Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/state-bar-of-california-attorney-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-calbar-ca%2Fsearch-provisional-lawyers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Verify a provisionally licensed lawyer (license numbers look like PL-492436) or list the provisional lawyers a supervising attorney is responsible for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fsearch-provisional-lawyers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fsearch-provisional-lawyers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-calbar-ca/search-provisional-lawyers", "query": "PL-492436"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-calbar-ca/search-provisional-lawyers', {'query': 'PL-492436'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-calbar-ca/search-provisional-lawyers", {
  "query": "PL-492436"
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
	result, err := c.Run(ctx, "apps-calbar-ca/search-provisional-lawyers", sandbase.Params{
		"query": "PL-492436",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-calbar-ca/search-provisional-lawyers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Server-side sort field; default is the site's order.  |
| `query` | string | yes | Lawyer name (or part), PL- license number, or supervising attorney name.  |
| `page_size` | number |  | Page size.  |
| `sort_direction` | string |  | Sort direction.  |

## Details

This API searches the State Bar of California's Provisionally Licensed Lawyer registry for law graduates authorized to practice under supervision. It accepts a search query such as a provisional license number, full or partial lawyer name, or supervising attorney name, along with pagination and sorting parameters. Each result returns license identifiers, approval dates, contact details, employer information, and supervising attorney records.

### Use cases

- Verify the status and approval date of a California provisional license using a PL-prefixed number.
- Retrieve all provisionally licensed lawyers practicing under a designated supervising attorney.
- Confirm current employer and public work contact details for a provisionally licensed legal professional.
- Extract supervising attorney bar numbers to cross-reference their full profiles using related lookup tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-calbar-ca/search-provisional-lawyers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "PL-492436"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Lawyer name (or part), PL- license number, or supervising attorney name. |
| `sort` | string | No | Server-side sort field; default is the site's order. |
| `sort_direction` | string | No | Sort direction. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "observed_at_ms": 1798473342387,
  "page": 1,
  "page_size": 10,
  "query": "PL-492436",
  "results": [
    {
      "approval_date": "2020-11-24",
      "employer_address": "Pending, Pending",
      "employer_name": "Pending",
      "first_name": "Sebastian",
      "last_name": "Bendeck",
      "license_number": "PL-492436",
      "middle_name": "Caballero",
      "name": "Bendeck, Sebastian Caballero",
      "status": "Pending",
      "supervising_attorney_bar_number": "332498",
      "supervising_attorney_detail_url": "https://apps.calbar.ca.gov/attorney/Licensee/Detail/332498",
      "supervising_attorney_name": "Pending",
      "work_email": null,
      "work_phone": "916-584-9453"
    }
  ],
  "source_url": "https://apps.calbar.ca.gov/provisional/",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].license_number` | The provisional law license identifier issued by the State Bar, starting with the 'PL-' prefix. |
| `results[].name` | Full legal name of the provisionally licensed lawyer, formatted as last name, first name, middle name. |
| `results[].status` | Current registration standing of the licensee, such as 'Pending' or active. |
| `results[].approval_date` | Date the provisional license was approved, formatted as YYYY-MM-DD. |
| `results[].employer_name` | Name of the firm, agency, or organization where the provisional lawyer is employed. |
| `results[].supervising_attorney_bar_number` | California State Bar member number of the attorney supervising the provisional lawyer. |
| `results[].supervising_attorney_detail_url` | URL pointing to the supervising attorney's official profile page on the California State Bar website. |
| `results[].work_phone` | Public office phone number for the licensee, typically formatted as standard US telephone digits with dashes. |
| `page` | Current page number returned in the paginated response. |
| `total` | Total count of provisional lawyer records matching the query criteria. |

### Notes

- Provisional license numbers typically follow the format `PL-######`.
- Pagination is controlled using `page` and `page_size`, while `next_page` indicates if further records exist.
- The returned `supervising_attorney_bar_number` can be passed to [apps-calbar-ca/get-attorney](get-attorney.md) to retrieve the supervising lawyer's complete bar record.
- Data comes from State Bar of California Attorney Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-calbar-ca/search-provisional-lawyers.json`](../../../catalog/models/apps-calbar-ca/search-provisional-lawyers.json) · Store page: https://www.sandbase.ai/model/apps-calbar-ca/search-provisional-lawyers
