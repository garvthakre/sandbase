# The White House Presidential Document Search API: pricing, parameters and code examples

`whitehouse/search` · data API · The White House Presidential · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-white-house-presidential.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=whitehouse%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching across all White House presidential actions, executive orders, and official statements by topic or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=whitehouse%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "whitehouse/search", "query": "tariff"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('whitehouse/search', {'query': 'tariff'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("whitehouse/search", {
  "query": "tariff"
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
	result, err := c.Run(ctx, "whitehouse/search", sandbase.Params{
		"query": "tariff",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/whitehouse/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page.  |
| `query` | string | yes | Search keyword or phrase.  |
| `continuation` | string |  | Opaque continuation cursor returned by the previous page.  |

## Details

This API searches White House executive orders, presidential actions, briefings, and fact sheets matching a keyword or phrase. It requires a text query and accepts optional pagination parameters. Responses include matching document titles, official URLs, and pagination counts.

### Use cases

- Tracking executive orders and presidential actions related to trade policy or international tariffs.
- Monitoring official White House statements and fact sheets discussing specific legislation or agencies.
- Retrieving source links for recent presidential directives to verify regulatory compliance.
- Auditing presidential announcements on emerging public health or national security topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/whitehouse/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "tariff"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque continuation cursor returned by the previous page. |
| `page` | number | No | 1-based results page. |
| `query` | string | Yes | Search keyword or phrase. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "title": "Ending Certain Tariff Actions",
      "url": "https://www.whitehouse.gov/presidential-actions/2026/02/ending-certain-tariff-actions/"
    }
  ],
  "page": 1,
  "query": "tariff"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response. |
| `items[]` | A list of White House documents matching the query. |
| `items[].title` | The official title or headline of the White House release. |
| `items[].url` | The canonical URL to the full document on whitehouse.gov. |
| `page` | The 1-based page number of the returned result set. |
| `query` | The keyword or phrase used to filter the search results. |

### Notes

- Results can be paginated using either the 1-based `page` number parameter or an opaque `continuation` string from a prior response.
- To retrieve the full text or metadata of a found document, pass its URL to [whitehouse/get-document](get-document.md).
- If you need a chronological feed of all presidential actions without filtering by keyword, use [whitehouse/list-actions](list-actions.md).
- Data comes from The White House Presidential and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/whitehouse/search.json`](../../../catalog/models/whitehouse/search.json) · Store page: https://www.sandbase.ai/model/whitehouse/search
