# Arizona Registrar of Contractors Search Contractors API: pricing, parameters and code examples

`azroc-my-site/search-contractors` · data API · Arizona Registrar of Contractors · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arizona-registrar-of-contractors.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azroc-my-site%2Fsearch-contractors#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a contractor and the `license_id` of each of its licenses; then call get_license for the full record, bonds and complaints.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fsearch-contractors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fsearch-contractors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azroc-my-site/search-contractors", "query": "Sunstate Plumbing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azroc-my-site/search-contractors', {'query': 'Sunstate Plumbing'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azroc-my-site/search-contractors", {
  "query": "Sunstate Plumbing"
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
	result, err := c.Run(ctx, "azroc-my-site/search-contractors", sandbase.Params{
		"query": "Sunstate Plumbing",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azroc-my-site/search-contractors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Arizona city of the licensee (e.g. 'Flagstaff').  |
| `query` | string |  | Business name, person name ('First Last') or ROC license number ('084810' or 'ROC 084810'). Optional when classifications or city is given.  |
| `cursor` | string |  | `next_cursor` of the previous page (an offset into the same search).  |
| `page_size` | number |  | Accounts per page (client-side paging over the full server result).  |
| `classifications` | array |  | License classifications to filter by, spelled as list_classifications returns them (e.g. 'C-37 Plumbing').  |

## Details

This API queries the Arizona Registrar of Contractors (ROC) database to return contractor business accounts, their associated personnel, and all held licenses. Searches require at least one filter criterion: a text query (business name, individual name, or ROC license number), a list of license classifications, or an Arizona city. It returns matching business accounts grouped with their active or inactive licenses and license IDs.

### Use cases

- Locate a contractor's internal license ID using their company name or 6-digit ROC license number.
- Find all licensed contractors holding specific trade classifications within a particular Arizona city.
- Identify key personnel, officers, and qualifying parties tied to an Arizona contractor account.
- Verify whether a contractor holds active, suspended, or expired licenses across multiple trade classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azroc-my-site/search-contractors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Sunstate Plumbing"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Arizona city of the licensee (e.g. 'Flagstaff'). |
| `classifications` | array<string> | No | License classifications to filter by, spelled as list_classifications returns them (e.g. 'C-37 Plumbing'). |
| `cursor` | string | No | `next_cursor` of the previous page (an offset into the same search). |
| `page_size` | number | No | Accounts per page (client-side paging over the full server result). |
| `query` | string | No | Business name, person name ('First Last') or ROC license number ('084810' or 'ROC 084810'). Optional when classifications or city is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accounts": [
    {
      "account_id": "001t000000MIrY7AAL",
      "address": "Peoria, AZ, 85345",
      "contacts": [
        {
          "name": "Bonnie Wilson",
          "role": "Officer"
        }
      ],
      "dba_name": null,
      "licenses": [
        {
          "classification": "C-37 Plumbing",
          "license_id": "a0ot0000000NcO3AAK",
          "license_number": "ROC 084810",
          "qp_exempt": true,
          "qualifying_party": null,
          "source_url": "https://azroc.my.site.com/AZRoc/s/contractor-search?licenseId=a0ot0000000NcO3AAK",
          "status": "Active"
        }
      ],
      "name": "Sunstate Plumbing Inc",
      "phone": "(623) 937-4258"
    }
  ],
  "city": null,
  "classifications": null,
  "next_cursor": null,
  "observed_at_ms": 1798442599374,
  "offset": 0,
  "query": "Sunstate Plumbing",
  "source_url": "https://azroc.my.site.com/AZRoc/s/contractor-search",
  "total_accounts": 1,
  "total_licenses": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accounts[].account_id` | Unique alphanumeric identifier for the contractor's business account record. |
| `accounts[].name` | Legal registered business name of the contracting company. |
| `accounts[].contacts[].role` | Official capacity of the associated individual, such as Officer. |
| `accounts[].licenses[].license_id` | Unique alphanumeric identifier for the specific license record, used to retrieve full license details. |
| `accounts[].licenses[].license_number` | State-assigned license number, formatted with the prefix followed by six digits (e.g., 'ROC 084810'). |
| `accounts[].licenses[].status` | Current standing of the license, such as Active, Suspended, Revoked, or Expired. |
| `accounts[].licenses[].classification` | License trade classification code and title, such as 'C-37 Plumbing'. |
| `total_accounts` | Total number of contractor accounts matching the search criteria across all pages. |
| `next_cursor` | Pagination token representing the offset for the next page of results, or null if on the last page. |

### Notes

- At least one of `query`, `classifications`, or `city` must be supplied; requests with no matching records return an empty `accounts` list.
- Classification strings must match the standard naming returned by [azroc-my-site/list-classifications](list-classifications.md), and matching includes broader family variants (e.g., filtering by 'C-42' also returns 'CR-42').
- Pagination is handled client-side via `page_size` and `cursor`, re-querying the source for subsequent pages.
- Use the returned `licenses[].license_id` to fetch detailed disciplinary actions, bonding information, and history via [azroc-my-site/get-license](get-license.md).
- Data comes from Arizona Registrar of Contractors and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azroc-my-site/search-contractors.json`](../../../catalog/models/azroc-my-site/search-contractors.json) · Store page: https://www.sandbase.ai/model/azroc-my-site/search-contractors
