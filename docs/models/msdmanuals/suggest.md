# MSD Manuals Suggest API: pricing, parameters and code examples

`msdmanuals/suggest` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To expand a partial word into the site's own search terms before calling search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/suggest", "prefix": "анем"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/suggest', {'prefix': 'анем'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/suggest", {
  "prefix": "анем"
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
	result, err := c.Run(ctx, "msdmanuals/suggest", sandbase.Params{
		"prefix": "анем",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Locale.  |
| `prefix` | string | yes | Prefix.  |
| `edition` | string |  | Edition.  |

## Details

The MSD Manuals Suggest API returns autocomplete search terms matching a partial text string from the specified edition's index. It requires a search prefix and accepts parameters for edition and locale.

### Use cases

- Populating live autocomplete suggestions in a search box as a user types medical queries.
- Resolving partial words into standardized medical terms before querying full text search.
- Guiding users toward recognized clinical topics and condition names.
- Evaluating whether medical search terms exist in a specific language locale.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "анем"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `edition` | string | No | Edition. |
| `locale` | string | No | Locale. |
| `prefix` | string | Yes | Prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "edition": "professional",
  "locale": "en",
  "observed_at_ms": 1798441662704,
  "prefix": "анем",
  "suggestions": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of suggestion items returned in the response array. |
| `edition` | The MSD Manuals edition used to retrieve suggestions, such as professional. |
| `locale` | The language or regional locale code applied to the search index, such as en. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the response was generated. |
| `prefix` | The input text prefix evaluated by the suggester engine. |
| `suggestions` | A list containing the suggested autocomplete terms matching the query prefix. |

### Notes

- If no terms match the prefix within the specified edition and locale, `suggestions` returns an empty array and `count` is 0.
- Prefixes support Unicode characters, but matches depend on content availability for the selected `locale`.
- Completed terms can be forwarded to [msdmanuals/search](search.md) to retrieve matching topics and full search results.
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/suggest.json`](../../../catalog/models/msdmanuals/suggest.json) · Store page: https://www.sandbase.ai/model/msdmanuals/suggest
