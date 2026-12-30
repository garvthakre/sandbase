# Sejm RP & ELI Open Data API List Mps API: pricing, parameters and code examples

`sejm-gov-pl/list-mps` · data API · Sejm RP & ELI Open Data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sejm-rp-eli-open-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sejm-gov-pl%2Flist-mps#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the roster of Polish MPs for a given Sejm term (default term 10) or filtering MPs by party club or region.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Flist-mps#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Flist-mps#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sejm-gov-pl/list-mps"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sejm-gov-pl/list-mps', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sejm-gov-pl/list-mps", {});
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
	result, err := c.Run(ctx, "sejm-gov-pl/list-mps", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sejm-gov-pl/list-mps` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `club` | string |  | Optional case-insensitive parliamentary club filter (e.g. PiS, KO).  |
| `term` | number |  | Sejm parliamentary term number (default 10).  |
| `limit` | number |  | Maximum items per page (default 50, max 100).  |
| `query` | string |  | Optional case-insensitive substring match against MP name or district.  |
| `active` | boolean |  | Optional filter by active mandate status.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `voivodeship` | string |  | Optional case-insensitive voivodeship filter.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API lists Members of the Polish Parliament (Sejm) for a specified legislative term, defaulting to term 10. It returns member profiles including biographical details, political affiliation, and constituency data. Requests can be filtered by parliamentary club, voivodeship, mandate status, or text search.

### Use cases

- Auditing all active Members of Parliament representing a specific political club.
- Listing MPs elected from a particular electoral district or voivodeship.
- Searching for individual parliamentarians by name or partial district string.
- Compiling demographic and professional statistics across a legislative term.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sejm-gov-pl/list-mps" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active` | boolean | No | Optional filter by active mandate status. |
| `club` | string | No | Optional case-insensitive parliamentary club filter (e.g. PiS, KO). |
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `limit` | number | No | Maximum items per page (default 50, max 100). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `query` | string | No | Optional case-insensitive substring match against MP name or district. |
| `term` | number | No | Sejm parliamentary term number (default 10). |
| `voivodeship` | string | No | Optional case-insensitive voivodeship filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "50",
  "items": [
    {
      "active": true,
      "birth_date": "1959-01-04",
      "birth_location": "Krzeszowice",
      "club": "PiS",
      "district_name": "Kraków",
      "district_num": 13,
      "education_level": "wyższe",
      "email": "Andrzej.Adamczyk@sejm.pl",
      "first_name": "Andrzej",
      "full_name": "Andrzej Adamczyk",
      "id": 1,
      "last_name": "Adamczyk",
      "number_of_votes": 45171,
      "oath_date": "2023-11-13",
      "profession": "ekonomista",
      "second_name": "Mieczysław",
      "source_url": "https://api.sejm.gov.pl/sejm/term10/MP/1",
      "voivodeship": "małopolskie"
    }
  ],
  "limit": 50,
  "offset": 0,
  "source_url": "https://api.sejm.gov.pl/sejm/term10/MP",
  "term": 10,
  "total_count": 499
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the Member of Parliament within the term. |
| `items[].full_name` | Full name of the MP, formatted as first name followed by last name. |
| `items[].active` | Boolean indicating whether the MP currently holds an active parliamentary mandate. |
| `items[].club` | Acronym or abbreviation of the MP's parliamentary club (e.g., PiS, KO). |
| `items[].district_num` | Electoral district number where the MP was elected. |
| `items[].number_of_votes` | Total count of individual votes received by the MP in the parliamentary election. |
| `items[].oath_date` | Date the MP took the parliamentary oath, in ISO 8601 YYYY-MM-DD format. |
| `items[].source_url` | Direct URL to the official government open data resource for the specific MP. |
| `continuation` | Opaque cursor string used to retrieve the next page of results. |
| `total_count` | Total number of MPs matching the query parameters for the specified term. |

### Notes

- Pagination is controlled using `limit` (default 50, maximum 100), `offset` (default 0), or the cursor string returned in `continuation`.
- Filters such as `club`, `voivodeship`, and `query` are case-insensitive.
- Use [sejm-gov-pl/get-mp](get-mp.md) to retrieve comprehensive details for an individual MP using their `id`.
- Data comes from Sejm RP & ELI Open Data API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sejm-gov-pl/list-mps.json`](../../../catalog/models/sejm-gov-pl/list-mps.json) · Store page: https://www.sandbase.ai/model/sejm-gov-pl/list-mps
