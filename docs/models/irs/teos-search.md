# IRS Teos Search API: pricing, parameters and code examples

`irs/teos-search` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fteos-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a charity or exempt organization and its EIN, see which TEOS databases list it, or enumerate organizations by name fragment in a state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fteos-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fteos-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/teos-search", "query": "1040"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/teos-search', {'query': '1040'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/teos-search", {
  "query": "1040"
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
	result, err := c.Run(ctx, "irs/teos-search", sandbase.Params{
		"query": "1040",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/teos-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `by` | string |  | Default: `ein` when the query is nine digits, else `name`.  |
| `city` | string |  | City.  |
| `page` | number |  | 0-based page; default 0.  |
| `rows` | number |  | Page size; default 25.  |
| `query` | string | yes | Organization name (TEOS matches on words) or an EIN (nine digits, optionally NN-NNNNNNN).  |
| `state` | string |  | USPS code (incl. AA/AE/AP and territories). Pattern: ^[A-Za-z]{2}$.  |
| `cursor` | string |  | Continuation from a previous page (the next page number); overrides `page`.  |
| `country` | string |  | Two-letter TEOS country code; default US for name searches, none for EIN searches. Pattern: ^[A-Za-z]{2}$.  |
| `database` | string |  | Default `all` (searchAll).  |

## Details

This API searches the IRS Tax Exempt Organization Search (TEOS) databases by organization name or Employer Identification Number (EIN). It returns matching tax-exempt entities along with their location, EIN, and the specific TEOS databases that list them. Requests require a search query and accept optional filters for target database, city, state, and country.

### Use cases

- Find an organization's EIN from a full or partial organization name.
- Verify whether a non-profit is currently listed in Pub 78 deductible organizations or the auto-revocation list.
- List tax-exempt entities operating within a specific city or state.
- Collect organization EINs to retrieve filed return PDFs and determination letters using irs/teos-get.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/teos-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "1040"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `by` | string | No | Default: `ein` when the query is nine digits, else `name`. |
| `city` | string | No | City. |
| `country` | string | No | Two-letter TEOS country code; default US for name searches, none for EIN searches. Pattern: ^[A-Za-z]{2}$. |
| `cursor` | string | No | Continuation from a previous page (the next page number); overrides `page`. |
| `database` | string | No | Default `all` (searchAll). |
| `page` | number | No | 0-based page; default 0. |
| `query` | string | Yes | Organization name (TEOS matches on words) or an EIN (nine digits, optionally NN-NNNNNNN). |
| `rows` | number | No | Page size; default 25. |
| `state` | string | No | USPS code (incl. AA/AE/AP and territories). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "by": "name",
  "count": 56,
  "database": "all",
  "filters": {
    "city": null,
    "country": "US",
    "state": null
  },
  "items": [
    {
      "city": "Broken Arrow",
      "country": "US",
      "databases": [
        "pub78"
      ],
      "dba": null,
      "detail_url": "https://apps.irs.gov/app/eos/details/?ein=850491846",
      "ein": "850491846",
      "ein_formatted": "85-0491846",
      "name": "1040 Africa Missions Inc.",
      "state": "OK"
    }
  ],
  "next_page": 1,
  "page": 0,
  "query": "1040",
  "retrieved_at": "2026-12-28T06:58:15Z",
  "returned": 25,
  "rows": 25,
  "source_url": "https://apps.irs.gov/teos/searchAll/orgName?orgName=1040&country=US&rows=25&page=0&sortBy=name&flow=asc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of tax-exempt organizations matching the query. |
| `items[].name` | Official legal name of the organization. |
| `items[].ein` | Nine-digit unhyphenated Employer Identification Number. |
| `items[].ein_formatted` | Employer Identification Number formatted as NN-NNNNNNN. |
| `items[].databases[]` | Specific TEOS database containing records for this organization, such as pub78, determination_letters, or epostcard. |
| `items[].city` | City of the organization's registered address. |
| `items[].state` | Two-letter USPS state or territory code of the organization's address. |
| `items[].detail_url` | IRS web URL for the organization's TEOS profile page. |
| `next_page` | Zero-based index of the subsequent page of results, or null if no further pages exist. |

### Notes

- The search type (`by`) defaults automatically to `ein` when the query contains nine digits, and to `name` otherwise.
- Pagination is zero-based using `page` and configured with `rows` (25, 50, or 100); passing `cursor` overrides `page`.
- Location filters (`city`, `state`, `country`) are supported only when searching all databases, Pub 78, auto-revocation lists, or e-Postcards.
- Pass the returned EIN to [irs/teos-get](teos-get.md) to download returns and full filing records.
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/teos-search.json`](../../../catalog/models/irs/teos-search.json) · Store page: https://www.sandbase.ai/model/irs/teos-search
