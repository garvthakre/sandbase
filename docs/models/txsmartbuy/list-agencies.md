# Texas SmartBuy ESBD Agency Directory API: pricing, parameters and code examples

`txsmartbuy/list-agencies` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Flist-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolving an agency name to the agency_number search_solicitations and search_awards take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Flist-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Flist-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/list-agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/list-agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/list-agencies", {});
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
	result, err := c.Run(ctx, "txsmartbuy/list-agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/list-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring to filter agency names (e.g. 'Health').  |

## Details

This API returns the list of Texas state agencies and SmartBuy member organizations registered on the Electronic State Business Daily (ESBD). It provides the agency name, internal system ID, and official agency number for each organization. Requests accept an optional substring query to filter agencies by name, or an empty request body to return the full list.

### Use cases

- Look up an agency number by keyword to use as a filter in solicitation searches.
- Populate an agency selection dropdown in a state procurement monitoring tool.
- Map informal or user-submitted Texas department names to standardized ESBD agency records.
- Retrieve agency identifiers required to filter contract queries in the awards search API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/list-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring to filter agency names (e.g. 'Health'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "agency_id": "7942",
      "agency_number": "221",
      "name": "1st Court Of Appeals - 221"
    }
  ],
  "count": 414,
  "observed_at_ms": 1798441737446,
  "query": null,
  "total": 414
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[]` | List of agency records matching the request criteria. |
| `agencies[].agency_id` | Internal numeric identifier for the agency record within the ESBD database. |
| `agencies[].agency_number` | Official state agency number used to filter searches for solicitations and awards. |
| `agencies[].name` | Full display name of the agency, which typically includes the agency number as a suffix. |
| `count` | The number of agency items returned in this response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the agency data was retrieved. |
| `query` | The search string applied to filter agency names, or null if no query was provided. |
| `total` | Total count of agencies matching the provided query. |

### Notes

- Sending an empty request object (`{}`) returns all approximately 414 agencies.
- The `query` parameter performs an unanchored, case-insensitive substring match across agency names.
- Use the returned `agency_number` values to target specific organizations in [txsmartbuy/search-solicitations](search-solicitations.md) and [txsmartbuy/search-awards](search-awards.md).
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/list-agencies.json`](../../../catalog/models/txsmartbuy/list-agencies.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/list-agencies
