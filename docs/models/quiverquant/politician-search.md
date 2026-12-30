# Quiver Quantitative Politician Search API: pricing, parameters and code examples

`quiverquant/politician-search` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fpolitician-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a name like 'Pelosi' to a bioguide_id before calling politician_trades.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fpolitician-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fpolitician-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/politician-search", "query": "BlackRock"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/politician-search', {'query': 'BlackRock'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/politician-search", {
  "query": "BlackRock"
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
	result, err := c.Run(ctx, "quiverquant/politician-search", sandbase.Params{
		"query": "BlackRock",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/politician-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of members to return (default 20).  |
| `query` | string | yes | Case-insensitive substring of the member's name, or an exact bioguide id.  |

## Details

This endpoint searches for members of the United States Congress by name or Bioguide ID. It returns matching politician records with identifiers, party affiliations, congressional chambers, districts, and trading profile links. Requests require a search query string and accept an optional limit parameter.

### Use cases

- Look up a congressperson's Bioguide ID by name before querying trade disclosures with [quiverquant/politician-trades](politician-trades.md).
- Identify whether a politician serves in the House or Senate alongside their state and district.
- Power an autocomplete or typeahead search input for politician trading dashboards.
- Standardize free-form politician names from external datasets against official Bioguide identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/politician-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "BlackRock"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of members to return (default 20). |
| `query` | string | Yes | Case-insensitive substring of the member's name, or an exact bioguide id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matched": 0,
  "members": [],
  "observed_at_ms": 1798474618237,
  "query": "BlackRock",
  "returned": 0,
  "source_url": "https://www.quiverquant.com/congresstrading/",
  "total_members": 2601
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | The total number of congressional members matching the query. |
| `members` | The list of politician records matching the search query. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data snapshot was recorded. |
| `query` | The search string or Bioguide ID submitted in the request. |
| `returned` | The number of member records returned in this specific response payload. |
| `source_url` | The Quiver Quantitative source webpage for congressional trading data. |
| `total_members` | The total number of congressional members currently tracked in the database. |

### Notes

- The `query` parameter supports case-insensitive substrings of a politician's name or an exact Bioguide identifier.
- If no member matches the query, `members` returns an empty array with `matched` and `returned` set to 0.
- Use the `limit` parameter to adjust the number of returned records (defaults to 20).
- Obtain a member's `bioguide_id` through this endpoint to query individual trading records in [quiverquant/politician-trades](politician-trades.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/politician-search.json`](../../../catalog/models/quiverquant/politician-search.json) · Store page: https://www.sandbase.ai/model/quiverquant/politician-search
