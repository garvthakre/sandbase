# UK Health and Safety Executive List Safety Bulletins API: pricing, parameters and code examples

`hse-gov-uk/list-safety-bulletins` · data API · UK Health and Safety Executive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-health-and-safety-executive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hse-gov-uk%2Flist-safety-bulletins#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recent or archived UK workplace safety bulletins, equipment hazard alerts, and affected industries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Flist-safety-bulletins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Flist-safety-bulletins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hse-gov-uk/list-safety-bulletins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hse-gov-uk/list-safety-bulletins', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hse-gov-uk/list-safety-bulletins", {});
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
	result, err := c.Run(ctx, "hse-gov-uk/list-safety-bulletins", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hse-gov-uk/list-safety-bulletins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum bulletins to return (default 20).  |
| `query` | string |  | Optional keyword filter across topic, bulletin number, and industry.  |
| `archive` | boolean |  | When true, fetch the bulletins archive instead of recent bulletins (default false).  |

## Details

This API lists workplace safety alerts, equipment hazard notices, and industry warnings published by the UK Health and Safety Executive (HSE). It accepts optional parameters to filter by keyword, toggle between recent and archived notices, and limit the total number of records returned.

### Use cases

- Auditing industrial equipment against active UK safety notices and recall warnings.
- Monitoring new regulatory safety bulletins affecting specific sectors such as offshore drilling or high-voltage electrical work.
- Researching historical safety alerts and hazard patterns using the archive parameter.
- Filtering notices by keyword to identify compliance obligations for specific plant or machinery types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hse-gov-uk/list-safety-bulletins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `archive` | boolean | No | When true, fetch the bulletins archive instead of recent bulletins (default false). |
| `limit` | number | No | Maximum bulletins to return (default 20). |
| `query` | string | No | Optional keyword filter across topic, bulletin number, and industry. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "bulletin_number": "ED03-2026",
      "date": "09/2026",
      "industry": "Offshore installation duty holders, suppliers and manufacturers of offshore elevated cabins such as ‘pedestal mounted crane cabins’ and ‘elevated control cab...",
      "topic": "Offshore - Elevated cabin floor windows",
      "url": "https://www.hse.gov.uk/safetybulletins/offshore-elevated-cabin-floor-windows.htm"
    }
  ],
  "returned": 20,
  "total_matched": 25,
  "url": "https://www.hse.gov.uk/safetybulletins/recent-bulletins.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of HSE safety bulletins matching the query parameters. |
| `items[].bulletin_number` | Unique identification code assigned to the bulletin by HSE. |
| `items[].date` | Publication date of the bulletin formatted as MM/YYYY. |
| `items[].industry` | Description of the target industries, duty holders, or equipment operators affected by the alert. |
| `items[].topic` | Summary title of the safety issue or specific machinery involved. |
| `items[].url` | Full URL to the official HTML notice on the HSE website. |
| `returned` | Count of bulletin records included in the current response. |
| `total_matched` | Total count of bulletins matching the search criteria across the selected archive state. |
| `url` | Source URL on the HSE website that supplied the returned dataset. |

### Notes

- Set `archive` to true to query past alerts; it defaults to false to return only active and recent bulletins.
- The `limit` parameter controls the number of results returned, defaulting to 20.
- Use the `query` string to perform a free-text search across topic titles, bulletin identifiers, and industry descriptions.
- To retrieve full article contents for a specific notice, pass the bulletin identifier to [hse-gov-uk/get-safety-bulletin](get-safety-bulletin.md).
- Data comes from UK Health and Safety Executive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hse-gov-uk/list-safety-bulletins.json`](../../../catalog/models/hse-gov-uk/list-safety-bulletins.json) · Store page: https://www.sandbase.ai/model/hse-gov-uk/list-safety-bulletins
