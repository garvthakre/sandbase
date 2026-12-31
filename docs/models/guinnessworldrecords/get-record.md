# Guinness World Records Entry Details API: pricing, parameters and code examples

`guinnessworldrecords/get-record` · data API · Guinness World Records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/guinness-world-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=guinnessworldrecords%2Fget-record#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the official holder, measurement, location, date, and description of a specific Guinness World Record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=guinnessworldrecords%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "guinnessworldrecords/get-record", "slug": "tallest-man-ever"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('guinnessworldrecords/get-record', {'slug': 'tallest-man-ever'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("guinnessworldrecords/get-record", {
  "slug": "tallest-man-ever"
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
	result, err := c.Run(ctx, "guinnessworldrecords/get-record", sandbase.Params{
		"slug": "tallest-man-ever",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/guinnessworldrecords/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Record slug from search_records or URL (e.g. 'tallest-man-ever', '67503-tallest-tribe').  |

## Details

This API retrieves comprehensive details for a specific Guinness World Record entry, including the record holder, verified metric, event date, location, and full summary. It requires a single record slug parameter to identify the target record. You can obtain valid slugs from web URLs or search results.

### Use cases

- Displaying verified record metrics and holder names in trivia apps or knowledge cards.
- Importing complete record descriptions and contextual history into research databases.
- Validating specific record achievements, dates, and geographic locations for media coverage.
- Embedding direct source URLs and verified summaries on sports and entertainment fan sites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/guinnessworldrecords/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "tallest-man-ever"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Record slug from search_records or URL (e.g. 'tallest-man-ever', '67503-tallest-tribe'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facts": {
    "What": "272 centimetre(s)",
    "When": "27 June 1940",
    "Where": "United States (Alton, Illinois)",
    "Who": "Robert Wadlow"
  },
  "meta_description": "This record is for the tallest man ever. This record does not have to be for live applicants. This record is measured in centimetres to the nearest 0.001 cm....",
  "slug": "tallest-man-ever",
  "source_url": "https://www.guinnessworldrecords.com/world-records/tallest-man-ever",
  "summary": "The tallest man in medical history for whom there is irrefutable evidence is Robert Pershing Wadlow (USA) (born 6:30 a.m. in Alton, Illinois, USA on 22 Febru...",
  "title": "Tallest man ever",
  "url": "https://www.guinnessworldrecords.com/world-records/tallest-man-ever",
  "what": "272 centimetre(s)",
  "when_date": "27 June 1940",
  "where_location": "United States (Alton, Illinois)",
  "who": "Robert Wadlow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official display title of the world record. |
| `slug` | The unique URL slug identifying the record entry. |
| `who` | The name of the individual, team, or entity holding the record. |
| `what` | The measurement or accomplishment value, including unit of measurement (e.g., '272 centimetre(s)'). |
| `when_date` | The date or time period when the record was officially set or verified. |
| `where_location` | The geographic location where the record was achieved, typically formatted as country and locality. |
| `summary` | The detailed narrative description explaining the context, history, and verification details of the record. |
| `source_url` | The full canonical URL for the official Guinness World Records entry page. |

### Notes

- The `slug` parameter accepts standard hyphenated path slugs as well as prefixed numeric identifiers (for example, 'tallest-man-ever' or '67503-tallest-tribe').
- Measurement metrics in `what` and `facts.What` are returned as combined text strings containing both the numeric value and the unit label.
- You can find valid slugs for specific topics or titles by using [guinnessworldrecords/search-records](search-records.md).
- Data comes from Guinness World Records and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/guinnessworldrecords/get-record.json`](../../../catalog/models/guinnessworldrecords/get-record.json) · Store page: https://www.sandbase.ai/model/guinnessworldrecords/get-record
