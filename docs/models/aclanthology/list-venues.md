# ACL Anthology List Venues API: pricing, parameters and code examples

`aclanthology/list-venues` · data API · ACL Anthology · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/acl-anthology.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aclanthology%2Flist-venues#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering ACL Anthology venue slugs (such as acl, emnlp, naacl, cl, tacl) for list_venue_volumes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-venues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aclanthology%2Flist-venues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aclanthology/list-venues"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aclanthology/list-venues', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aclanthology/list-venues", {});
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
	result, err := c.Run(ctx, "aclanthology/list-venues", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aclanthology/list-venues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum venues to return (default 50, max 100).  |
| `query` | string |  | Optional case-insensitive filter on venue slug, acronym, or name.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `continuation` | string |  | Offset cursor from a previous page.  |

## Details

This API returns a paginated list of conferences, journals, and workshops cataloged in the ACL Anthology. It accepts optional pagination parameters and a query string to filter venues by name, acronym, or slug.

### Use cases

- Find the venue slug for a conference like ACL or EMNLP to query its publication history.
- Search for specific workshops by acronym or partial title.
- Audit the total number of proceedings volumes published under each venue.
- Populate selection menus with standardized ACL Anthology venue identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aclanthology/list-venues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Offset cursor from a previous page. |
| `limit` | number | No | Maximum venues to return (default 50, max 100). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `query` | string | No | Optional case-insensitive filter on venue slug, acronym, or name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "50",
  "items": [
    {
      "acronym": "CrowdMT",
      "name": "1st Workshop on Open Community-Driven Machine Translation",
      "slug": "crowdmt",
      "url": "https://aclanthology.org/venues/crowdmt/",
      "volume_count": 1
    }
  ],
  "offset": 0,
  "source_url": "https://aclanthology.org/venues/",
  "total_count": 551
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Cursor string representing the offset to pass in a subsequent request to fetch the next page of results. |
| `offset` | Zero-based integer index indicating the starting position of the current page. |
| `total_count` | Total number of venues matching the query criteria. |
| `source_url` | URL to the official ACL Anthology venues directory. |
| `items[].slug` | Unique lower-case identifier for the venue, used in volume search endpoints. |
| `items[].name` | Full official name of the conference, workshop, or journal. |
| `items[].acronym` | Commonly recognized short abbreviation or acronym for the venue. |
| `items[].url` | Web address of the venue landing page on the ACL Anthology website. |
| `items[].volume_count` | Total count of publication volumes associated with the venue. |

### Notes

- The `limit` parameter defaults to 50 items and allows a maximum of 100 items per request.
- Pagination can be controlled either by passing the zero-based `offset` number or the cursor string from `continuation`.
- The `query` parameter performs a case-insensitive search across the venue's slug, acronym, and full name.
- You can pass the retrieved `items[].slug` into [aclanthology/list-venue-volumes](list-venue-volumes.md) to list individual proceedings volumes.
- Data comes from ACL Anthology and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aclanthology/list-venues.json`](../../../catalog/models/aclanthology/list-venues.json) · Store page: https://www.sandbase.ai/model/aclanthology/list-venues
