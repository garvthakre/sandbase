# NHS Conditions Directory API: pricing, parameters and code examples

`nhs-uk/list-conditions` · data API · NHS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhs-uk%2Flist-conditions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find NHS condition pages by name, keyword, or alphabetical letter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Flist-conditions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Flist-conditions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhs-uk/list-conditions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhs-uk/list-conditions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhs-uk/list-conditions", {});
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
	result, err := c.Run(ctx, "nhs-uk/list-conditions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhs-uk/list-conditions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |
| `letter` | string |  | Optional single starting letter filter (a-z).  |

## Details

This API returns an index of health conditions listed in the NHS Health A-Z directory. It accepts optional filters for a starting letter, a keyword query, and a result limit. You can use it to locate specific NHS condition topics and retrieve their website paths.

### Use cases

- Building an alphabetical directory or browse menu for NHS health conditions.
- Autocompleting health condition names in a search bar.
- Looking up canonical NHS URLs and slugs for specific medical conditions.
- Retrieving total condition counts matching a specific disease keyword.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhs-uk/list-conditions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `letter` | string | No | Optional single starting letter filter (a-z). |
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "name": "Abdominal aortic aneurysm",
      "slug": "abdominal-aortic-aneurysm",
      "url": "https://www.nhs.uk/conditions/abdominal-aortic-aneurysm/"
    }
  ],
  "letter": "",
  "query": "",
  "total_matched": 640
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of condition items returned in the current response. |
| `items[]` | A list of health condition records matching the query parameters. |
| `items[].name` | The display title of the NHS condition. |
| `items[].slug` | The URL-safe slug identifying the condition page. |
| `items[].url` | The absolute URL to the condition guide on the NHS website. |
| `letter` | The single-letter alphabetical filter applied to the request, or an empty string if omitted. |
| `query` | The case-insensitive keyword filter applied to the request, or an empty string if omitted. |
| `total_matched` | The total number of conditions found across the entire index matching the filter criteria. |

### Notes

- The 'letter' parameter expects a single alphabetical character from a to z.
- The 'limit' parameter controls the maximum number of returned items and defaults to 20.
- To retrieve the full article content for a returned condition slug, use [nhs-uk/get-page](get-page.md).
- If you need medication guides instead of medical conditions, use [nhs-uk/list-medicines](list-medicines.md).
- Data comes from NHS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhs-uk/list-conditions.json`](../../../catalog/models/nhs-uk/list-conditions.json) · Store page: https://www.sandbase.ai/model/nhs-uk/list-conditions
