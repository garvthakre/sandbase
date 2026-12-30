# Cleveland Museum of Art Open Access Search Exhibitions API: pricing, parameters and code examples

`clevelandart/search-exhibitions` · data API · Cleveland Museum of Art Open Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cleveland-museum-of-art-open-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clevelandart%2Fsearch-exhibitions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find past or current exhibitions with opening/closing dates, organizer, and venues.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-exhibitions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-exhibitions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clevelandart/search-exhibitions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clevelandart/search-exhibitions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clevelandart/search-exhibitions", {});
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
	result, err := c.Run(ctx, "clevelandart/search-exhibitions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clevelandart/search-exhibitions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `skip` | number |  | Skip.  |
| `limit` | number |  | Limit.  |
| `title` | string |  | Exhibition title substring, e.g. Impressionism.  |
| `organizer` | string |  | Organizer name substring.  |
| `continuation` | string |  | Continuation.  |

## Details

This API retrieves records of past and current exhibitions from the Cleveland Museum of Art. It accepts optional search filters for exhibition title and organizer substrings, as well as pagination parameters like limit, skip, and continuation tokens.

### Use cases

- Looking up the opening and closing dates for historical art exhibitions.
- Searching for past exhibitions organized by a specific institution.
- Filtering exhibitions by topic or movement keywords such as Impressionism.
- Cataloging the host venues associated with touring museum shows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clevelandart/search-exhibitions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation. |
| `limit` | number | No | Limit. |
| `organizer` | string | No | Organizer name substring. |
| `skip` | number | No | Skip. |
| `title` | string | No | Exhibition title substring, e.g. Impressionism. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "closing_date": "1951-09-30T04:00:00",
      "id": 311898,
      "opening_date": "1951-06-20T04:00:00",
      "organizer": "The Cleveland Museum of Art",
      "title": "35th Anniversary Exhibition",
      "venues": [
        "The Cleveland Museum of Art"
      ]
    }
  ],
  "limit": 10,
  "skip": 0,
  "source_url": "https://openaccess-api.clevelandart.org/api/exhibitions/?limit=10&skip=0",
  "total": 5730
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the exhibition record. |
| `items[].title` | Full title of the exhibition. |
| `items[].organizer` | Name of the institution or museum that organized the exhibition. |
| `items[].opening_date` | Opening date and time formatted as an ISO 8601 string. |
| `items[].closing_date` | Closing date and time formatted as an ISO 8601 string. |
| `items[].venues[]` | List of venue names hosting the exhibition. |
| `total` | Total number of exhibitions matching the query. |
| `limit` | Maximum number of exhibition records returned in the response. |
| `skip` | Number of records bypassed before beginning the result set. |
| `source_url` | Full URL used to retrieve the exhibition dataset. |

### Notes

- Both the `title` and `organizer` parameters accept partial substring queries.
- Pagination is controlled using the numeric `limit` and `skip` fields or the `continuation` string.
- To look up related items or artists from these collections, query [clevelandart/search-artworks](search-artworks.md) or [clevelandart/search-creators](search-creators.md).
- Data comes from Cleveland Museum of Art Open Access and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clevelandart/search-exhibitions.json`](../../../catalog/models/clevelandart/search-exhibitions.json) · Store page: https://www.sandbase.ai/model/clevelandart/search-exhibitions
