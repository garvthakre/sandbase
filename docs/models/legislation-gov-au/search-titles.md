# Federal Register of Legislation Search Titles API: pricing, parameters and code examples

`legislation-gov-au/search-titles` · data API · Federal Register of Legislation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register-of-legislation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-au%2Fsearch-titles#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Australian Acts, legislative instruments, notifiable instruments, or gazettes by title or status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Fsearch-titles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-au%2Fsearch-titles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-au/search-titles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-au/search-titles', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-au/search-titles", {});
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
	result, err := c.Run(ctx, "legislation-gov-au/search-titles", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-au/search-titles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional enactment/making year filter.  |
| `limit` | number |  | Maximum items per page ($top, default 20, max 100).  |
| `query` | string |  | Optional case-insensitive title substring filter (e.g. privacy act 1988).  |
| `offset` | number |  | Zero-based item offset ($skip, default 0).  |
| `status` | string |  | Optional legal status filter.  |
| `in_force` | boolean |  | Optional boolean filter on isInForce.  |
| `collection` | string |  | Optional legislation collection filter.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API searches Australian Commonwealth legislation records hosted on the Federal Register of Legislation. It returns metadata for matching titles including registration dates, in-force statuses, unique identifiers, and canonical legislation URLs. All search parameters—such as text query, collection type, year, and in-force status—are optional.

### Use cases

- Find Australian Acts or legislative instruments matching a specific title substring.
- Retrieve all Commonwealth legislation enacted or made in a given calendar year.
- Filter legislation by active legal status, such as identifying all currently in-force Acts.
- Locate official register identifiers to query detailed records via other endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-au/search-titles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | No | Optional legislation collection filter. |
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `in_force` | boolean | No | Optional boolean filter on isInForce. |
| `limit` | number | No | Maximum items per page ($top, default 20, max 100). |
| `offset` | number | No | Zero-based item offset ($skip, default 0). |
| `query` | string | No | Optional case-insensitive title substring filter (e.g. privacy act 1988). |
| `status` | string | No | Optional legal status filter. |
| `year` | number | No | Optional enactment/making year filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "as_made_registered_at": "2013-01-22T23:32:48.7600000",
      "collection": "Act",
      "id": "C1901A00001",
      "is_in_force": false,
      "is_principal": true,
      "legislation_url": "https://www.legislation.gov.au/C1901A00001",
      "making_date": "1901-06-25T00:00:00",
      "name": "Consolidated Revenue",
      "number": 1,
      "series_type": "Act",
      "status": "Repealed",
      "sub_collection": null,
      "year": 1901
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.prod.legislation.gov.au/v1/titles?%24orderby=id+asc&%24top=20&%24skip=0&%24count=true",
  "total_count": 133310
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string token used as a cursor to request the next page of results. |
| `items[].id` | The unique Commonwealth legislation identifier, such as C1901A00001. |
| `items[].name` | The official title or name of the legislation. |
| `items[].collection` | The category of the legal document, such as Act. |
| `items[].is_in_force` | A boolean indicating whether the legislation is currently in effect. |
| `items[].status` | The current legal status of the document, such as InForce or Repealed. |
| `items[].making_date` | The ISO 8601 date and time when the legislation was made or received royal assent. |
| `items[].legislation_url` | The public web address of the legislation on legislation.gov.au. |
| `total_count` | The total number of titles matching the query criteria across all pages. |

### Notes

- Pagination is controlled using the `offset` and `limit` parameters, or by passing the returned `continuation` token into subsequent requests.
- The `limit` parameter defaults to 20 and supports a maximum value of 100.
- Pass the retrieved `items[].id` into [legislation-gov-au/get-title](get-title.md) to fetch detailed metadata for a specific title, or [legislation-gov-au/list-versions](list-versions.md) to view its revision history.
- Data comes from Federal Register of Legislation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-au/search-titles.json`](../../../catalog/models/legislation-gov-au/search-titles.json) · Store page: https://www.sandbase.ai/model/legislation-gov-au/search-titles
