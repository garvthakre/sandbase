# Freep interim assignments List Staffingdesks API: pricing, parameters and code examples

`freep-nl/list-staffingdesks` · data API · Freep interim assignments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freep-interim-assignments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freep-nl%2Flist-staffingdesks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which public-sector organisations post interim assignments, through which broker and on which platform, by province or organisation type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Flist-staffingdesks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Flist-staffingdesks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freep-nl/list-staffingdesks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freep-nl/list-staffingdesks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freep-nl/list-staffingdesks", {});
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
	result, err := c.Run(ctx, "freep-nl/list-staffingdesks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freep-nl/list-staffingdesks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Filter by organisation type (case-insensitive, trimmed): Gemeente, Ministerie, Provincie, Waterschap, ZBO, GGD instelling, Politie en brandweer, Onderwijs, Regionaal samenwerkingsorgaan, Adviescolleges, Overige (see…  |
| `cursor` | string |  | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page.  |
| `province` | string |  | Filter desks by province (case-insensitive, trimmed), e.g. `Utrecht`.  |
| `page_size` | number |  | Items per page (default 50, max 200).  |

## Details

This API returns the directory of Dutch public-sector hiring desks (inhuurdesks) tracked by Freep, including organisation names, locations, types, managing brokers, and underlying tender platforms. It accepts optional filter parameters for province and organisation type, alongside offset-based pagination controls.

### Use cases

- Identify which procurement platform and software supplier a specific municipality uses for contingent staffing.
- List all public hiring desks operating within a given Dutch province.
- Analyze the distribution of hiring desks across public sector types such as Gemeenten, Waterschappen, and ZBOs.
- Retrieve portal links, branding logos, and broker details for public organisation hiring desks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freep-nl/list-staffingdesks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page. |
| `page_size` | number | No | Items per page (default 50, max 200). |
| `province` | string | No | Filter desks by province (case-insensitive, trimmed), e.g. `Utrecht`. |
| `type` | string | No | Filter by organisation type (case-insensitive, trimmed): Gemeente, Ministerie, Provincie, Waterschap, ZBO, GGD instelling, Politie en brandweer, Onderwijs, Regionaal samenwerkingsorgaan, Adviescolleges, Overige (see `available_types`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_provinces": [
    {
      "count": 49,
      "name": "Utrecht"
    }
  ],
  "available_types": [
    {
      "count": 142,
      "name": "Gemeente"
    }
  ],
  "count": 50,
  "directory_total": 232,
  "listing_url": "https://api.freep.nl/v1/staffingdesk",
  "next_cursor": "50",
  "observed_at_ms": 1798473100077,
  "offset": 0,
  "province": null,
  "staffingdesks": [
    {
      "broker": null,
      "id": 57,
      "location": "Etten-Leur",
      "logo": "https://freepapi-assets.s3.amazonaws.com/media/logos/None/logo_ettenleur.png",
      "organisation": "Gemeente Ettenleur",
      "platform": {
        "id": 17,
        "name": "Flex West Brabant",
        "supplier": "Netive"
      },
      "province": "Noord-Brabant",
      "slug": "gemeente-ettenleur",
      "type": "Gemeente"
    }
  ],
  "total_count": 232,
  "type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `directory_total` | Total count of hiring desks contained in the entire directory. |
| `next_cursor` | Opaque continuation cursor for retrieving the next page of results, or null when at the end of the list. |
| `available_provinces[].name` | Name of a Dutch province present in the directory. |
| `available_types[].name` | Name of an organisation category present in the directory, such as Gemeente or Regionaal samenwerkingsorgaan. |
| `staffingdesks[].organisation` | Official name of the hiring public-sector organisation. |
| `staffingdesks[].location` | City or municipality where the organisation is based. |
| `staffingdesks[].type` | Category of the organisation, matching values from available_types. |
| `staffingdesks[].platform.name` | Name of the procurement or tender portal used by the desk. |
| `staffingdesks[].platform.supplier` | Software vendor or provider operating the portal, such as Netive or Solutionsfactory. |
| `staffingdesks[].logo` | Direct URL to the organisation's logo image. |

### Notes

- Pagination is configured via `page_size` (default 50, maximum 200) and `cursor`, using the value supplied by `next_cursor`.
- The `province` and `type` parameters are case-insensitive and can be matched against the facets provided in `available_provinces` and `available_types`.
- To view active interim opportunities published by these hiring desks, use [freep-nl/list-assignments](list-assignments.md) or [freep-nl/search-assignments](search-assignments.md).
- Data comes from Freep interim assignments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freep-nl/list-staffingdesks.json`](../../../catalog/models/freep-nl/list-staffingdesks.json) · Store page: https://www.sandbase.ai/model/freep-nl/list-staffingdesks
