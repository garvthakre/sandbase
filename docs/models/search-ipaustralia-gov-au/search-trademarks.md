# IP Australia trade mark search Trademarks API: pricing, parameters and code examples

`search-ipaustralia-gov-au/search-trademarks` · data API · IP Australia trade mark search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ip-australia-trade-mark-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-ipaustralia-gov-au%2Fsearch-trademarks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with a word, brand, owner name or trade mark number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fsearch-trademarks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-ipaustralia-gov-au%2Fsearch-trademarks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-ipaustralia-gov-au/search-trademarks", "query": "vegemite"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-ipaustralia-gov-au/search-trademarks', {'query': 'vegemite'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-ipaustralia-gov-au/search-trademarks", {
  "query": "vegemite"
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
	result, err := c.Run(ctx, "search-ipaustralia-gov-au/search-trademarks", sandbase.Params{
		"query": "vegemite",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-ipaustralia-gov-au/search-trademarks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page (the site's p= parameter); 100 marks per page.  |
| `sort` | string |  | Sort field exactly as the site's sortBy= value: ID (trade mark number), STATUS_PRIORITY,ID (status), TEXT_DESCRIPTION_EXACT,ID (words), PRIORITY_DATE,ID, RENEWAL_DUE_DATE,ID, IR_INDICATOR,ID (international…  |
| `query` | string | yes | Words, an owner name or a trade mark number; or a pasted search.ipaustralia.gov.au/trademarks/search/quick/result?q= URL.  |
| `descending` | boolean |  | Sort descending (the site's '-' prefix on sortBy).  |

## Details

This API executes quick searches against the Australian trade mark register, matching queries against brand names, applicant names, and registration numbers. It returns paginated lists of trade marks with their classification numbers, current legal status, registered owners, and direct register URLs, alongside aggregate counts by status. Requests require a text search query and accept optional pagination and sorting parameters.

### Use cases

- Look up existing Australian trade mark registrations by brand name or keyword.
- Check all trade marks owned by a specific company or individual.
- Verify the current registration and renewal status of a known trade mark number.
- Assess initial naming conflicts before filing a new trade mark application in Australia.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-ipaustralia-gov-au/search-trademarks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "vegemite"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `descending` | boolean | No | Sort descending (the site's '-' prefix on sortBy). |
| `page` | number | No | 0-based page (the site's p= parameter); 100 marks per page. |
| `query` | string | Yes | Words, an owner name or a trade mark number; or a pasted search.ipaustralia.gov.au/trademarks/search/quick/result?q= URL. |
| `sort` | string | No | Sort field exactly as the site's sortBy= value: ID (trade mark number), STATUS_PRIORITY,ID (status), TEXT_DESCRIPTION_EXACT,ID (words), PRIORITY_DATE,ID, RENEWAL_DUE_DATE,ID, IR_INDICATOR,ID (international registration). Omit for the site's default order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "first_index": 1,
  "last_index": 49,
  "next_page": null,
  "observed_at_ms": 1798437042768,
  "page": 0,
  "page_size": 100,
  "query": "vegemite",
  "results": [
    {
      "classes": [
        "29"
      ],
      "detail_url": "https://search.ipaustralia.gov.au/trademarks/search/view/37184",
      "image_description": null,
      "image_url": null,
      "number": "37184",
      "owners": [
        "Bega Cheese Limited"
      ],
      "status": "Registered",
      "status_detail": "Renewal due",
      "words": "VEGEMITE"
    }
  ],
  "source_url": "https://search.ipaustralia.gov.au/trademarks/search/quick/result?q=vegemite&p=0",
  "status_counts": {
    "never_registered": 11,
    "pending": 1,
    "registered": 26,
    "removed": 11
  },
  "total": 49
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of matching trade marks found across the entire register. |
| `page` | Current zero-based page number returned. |
| `status_counts.registered` | Count of matching trade marks currently registered. |
| `results[].number` | Unique registration or application number assigned by IP Australia. |
| `results[].words` | Text content or word mark representation of the trade mark. |
| `results[].classes` | List of Nice classification numbers under which the trade mark is filed. |
| `results[].status` | Broad legal status of the mark, such as 'Registered' or 'Pending'. |
| `results[].status_detail` | Specific procedural status description, such as 'Registered/protected' or 'Renewal due'. |
| `results[].owners` | List of individuals or corporate entities holding the trade mark. |
| `results[].detail_url` | Direct URL to the full record on the IP Australia public register website. |

### Notes

- Pagination uses 0-based indexing with `page` returning up to 100 trade marks per request.
- The `query` field accepts plain text keywords, company names, trade mark IDs, or a full quick search URL from search.ipaustralia.gov.au.
- For detailed filtering by date, class, or mark kind, use [search-trademarks-advanced](search-trademarks-advanced.md).
- To retrieve the complete filing history and specifications for a single mark, pass `results[].number` to [get-trademark](get-trademark.md).
- Data comes from IP Australia trade mark search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-ipaustralia-gov-au/search-trademarks.json`](../../../catalog/models/search-ipaustralia-gov-au/search-trademarks.json) · Store page: https://www.sandbase.ai/model/search-ipaustralia-gov-au/search-trademarks
