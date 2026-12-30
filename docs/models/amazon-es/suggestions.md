# Amazon Spain Suggestions API: pricing, parameters and code examples

`amazon-es/suggestions` · data API · Amazon Spain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-spain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-es%2Fsuggestions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Keyword autocomplete for the Amazon.es search box: the KEYWORD suggestions Amazon returns for a prefix (value, ref tag and a ready search URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fsuggestions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fsuggestions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-es/suggestions", "prefix": "microcorrientes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-es/suggestions', {'prefix': 'microcorrientes'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-es/suggestions", {
  "prefix": "microcorrientes"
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
	result, err := c.Run(ctx, "amazon-es/suggestions", sandbase.Params{
		"prefix": "microcorrientes",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-es/suggestions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum suggestions to request (Amazon's own search box asks for 11).  |
| `prefix` | string | yes | The partial search text, as typed in the Amazon.es search box.  |

## Details

This API returns keyword autocomplete suggestions from the Amazon Spain (Amazon.es) search bar. It requires a partial query prefix string and accepts an optional limit parameter to cap the result count. Each response provides suggested keyword strings along with matching Amazon.es search URLs.

### Use cases

- Powering real-time search autocomplete bars for Spanish e-commerce shopping tools.
- Discovering high-demand long-tail keywords and search phrasing used on Amazon.es.
- Tracking search intent shifts by observing which terms Amazon suggests for competitive brand names.
- Generating direct Amazon.es search links based on common buyer search completions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-es/suggestions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "microcorrientes"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum suggestions to request (Amazon's own search box asks for 11). |
| `prefix` | string | Yes | The partial search text, as typed in the Amazon.es search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alias": "aps",
  "count": 10,
  "country": "ES",
  "observed_at_ms": 1798473866478,
  "prefix": "microcorrientes",
  "suggestions": [
    {
      "ref_tag": "nb_sb_ss_mvt-t11-ranker_1_15",
      "search_url": "https://www.amazon.es/s?k=microcorrientes+facial",
      "type": "KEYWORD",
      "value": "microcorrientes facial"
    }
  ],
  "url": "https://completion.amazon.es/api/2017/suggestions?limit=11&prefix=microcorrientes&suggestion-type=KEYWORD&page-type=Gateway&alias=aps&site-variant=desktop&ve..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestions returned in the current response. |
| `country` | The two-letter ISO country code for the marketplace, which is 'ES'. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds indicating when the suggestion data was retrieved. |
| `prefix` | The search prefix string submitted in the request. |
| `suggestions[].value` | The recommended search query text completion. |
| `suggestions[].type` | The category type of the suggestion, typically 'KEYWORD'. |
| `suggestions[].ref_tag` | Amazon internal reference tag associated with selecting this specific suggestion. |
| `suggestions[].search_url` | The full Amazon.es search URL corresponding to the suggested keyword query. |
| `url` | The upstream Amazon completion request URL including all query parameters. |

### Notes

- Unrecognized or obscure search prefixes that yield no results return an empty `suggestions` array and a `count` of 0.
- The `limit` parameter controls the maximum suggestions requested, defaulting to 11 to match standard Amazon.es web search behavior.
- To retrieve search results or product lists for any returned suggestion `value`, use [amazon-es/search](search.md).
- Data comes from Amazon Spain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-es/suggestions.json`](../../../catalog/models/amazon-es/suggestions.json) · Store page: https://www.sandbase.ai/model/amazon-es/suggestions
