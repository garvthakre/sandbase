# California Legislative Information Bill Search API: pricing, parameters and code examples

`leginfo-legislature-ca/bill-search` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fbill-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need bills about a topic in a given session; take bill_id from a result into bill, bill_status, bill_history or bill_votes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/bill-search", "keyword": "civil discovery"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/bill-search', {'keyword': 'civil discovery'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/bill-search", {
  "keyword": "civil discovery"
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/bill-search", sandbase.Params{
		"keyword": "civil discovery",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/bill-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 10 bills per page.  |
| `keyword` | string | yes | Words to search for in bill text, e.g. 'civil discovery'. The site matches all words.  |
| `session_year` | string |  | Session as the site codes it: two consecutive years, e.g. '20252026' (default), '20232024', down to '19992000'. Pattern: ^(19\|20)[0-9]{2}(20)[0-9]{2}$.  |

## Details

This API searches the full text of California legislative bills within a given legislative session using keyword matching. It requires a search keyword and accepts optional session year and page number parameters. Responses include total match counts, pagination metadata, and bill records containing bill identifiers, author slugs, and matching text snippets.

### Use cases

- Identify California bills addressing specific regulatory topics such as civil discovery or healthcare mandates.
- Collect bill identifiers to fetch detailed status updates, vote tallies, or full bill text from related endpoints.
- Inspect contextual snippets to evaluate how specific terms are framed in active legislation.
- Track legislative activity across legislative sessions by querying past session years back to 1999.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/bill-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "civil discovery"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Words to search for in bill text, e.g. 'civil discovery'. The site matches all words. |
| `page` | number | No | Result page, 10 bills per page. |
| `session_year` | string | No | Session as the site codes it: two consecutive years, e.g. '20252026' (default), '20232024', down to '19992000'. Pattern: ^(19/20)[0-9]{2}(20)[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "keyword": "civil discovery",
  "observed_at_ms": 1798437096951,
  "page": 1,
  "pages": 116,
  "results": [
    {
      "author": "zbur",
      "bill_id": "202520260AB1930",
      "measure": "AB-1930",
      "snippet": "... to civil law. Abortion or gender-affirming health care services: subpoenas, discovery requests, or other...",
      "source_url": "https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB1930"
    }
  ],
  "session_year": "20252026",
  "source_url": "https://leginfo.legislature.ca.gov/faces/billSearchClient.xhtml?session_year=20252026&keyword=civil+discovery&house=Both&author=All&lawCode=All",
  "total": 1153
}
```

### Response fields

| Field | Meaning |
|---|---|
| `keyword` | The search query string matched against the bill text. |
| `page` | The current page number of the returned results. |
| `pages` | The total number of available result pages. |
| `total` | The total count of bills matching the keyword search across the session. |
| `session_year` | The eight-digit legislative session year identifier, formatted as two consecutive years. |
| `results[].bill_id` | The unique identifier for the bill, composed of the session year and the measure code. |
| `results[].measure` | The chamber and bill number, such as AB-1930 for an Assembly bill or SB-1192 for a Senate bill. |
| `results[].author` | The surname slug of the primary legislative author in lowercase. |
| `results[].snippet` | A short excerpt from the bill text highlighting the matched search terms. |
| `results[].source_url` | The direct web URL to the official California Legislative Information bill text page. |

### Notes

- Results are returned in fixed increments of 10 bills per page.
- The session_year parameter requires an eight-digit string representing two consecutive years between 19992000 and 20252026, defaulting to 20252026.
- Pass results[].bill_id into [leginfo-legislature-ca/bill](bill.md) to fetch the full text or [leginfo-legislature-ca/bill-status](bill-status.md) to monitor legislative progress.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/bill-search.json`](../../../catalog/models/leginfo-legislature-ca/bill-search.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/bill-search
