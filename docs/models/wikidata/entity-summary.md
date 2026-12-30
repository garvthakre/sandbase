# Wikidata Entity Summary API: pricing, parameters and code examples

`wikidata/entity-summary` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Fentity-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Score how established a set of entities is (how many statements, identifiers, Wikipedia sitelinks, how often the item is viewed) before fetching full detail, or compare several candidates from `search_entities`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fentity-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Fentity-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/entity-summary", "ids": ["Q312", "Q95"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/entity-summary', {'ids': ['Q312', 'Q95']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/entity-summary", {
  "ids": [
    "Q312",
    "Q95"
  ]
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
	result, err := c.Run(ctx, "wikidata/entity-summary", sandbase.Params{
		"ids": []any{"Q312", "Q95"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/entity-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | array | yes | 1 to 50 entity ids.  |
| `pageview_days` | number |  | Days of page views to return, 1-60 (default 7). The current day is null (not yet aggregated).  |

## Details

Returns high-level metadata, content counts, and recent traffic metrics for up to 50 Wikidata entity or property IDs in a single call. Each entry includes the English label, description, aliases, primary image file, sitelink and statement totals, and daily page views. The endpoint requires an array of entity IDs and accepts an optional day count for page view history.

### Use cases

- Compare prominence metrics across multiple candidate entities returned by search queries.
- Screen for well-developed items by checking statement and sitelink totals before requesting complete claim graphs.
- Track daily view volume over a 1 to 60-day window to detect spikes in interest for given concepts.
- Display preview cards featuring basic labels, descriptions, and Commons image filenames for lists of entities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/entity-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ids": ["Q312", "Q95"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ids` | array<string> | Yes | 1 to 50 entity ids. |
| `pageview_days` | number | No | Days of page views to return, 1-60 (default 7). The current day is null (not yet aggregated). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "entities": [
    {
      "aliases": [
        "Apple (company)"
      ],
      "description": "American multinational technology company based in Cupertino, California",
      "id": "Q312",
      "identifier_count": 216,
      "label": "Apple Inc.",
      "last_revision_id": 2589931212,
      "page_id": 499,
      "page_image": "Apple_park_cupertino_2019.jpg",
      "pageviews": {
        "2026-12-21": 66,
        "2026-12-22": 342,
        "2026-12-23": 148,
        "2026-12-24": 39,
        "2026-12-25": 11,
        "2026-12-26": 9,
        "2026-12-27": null
      },
      "pageviews_total": 615,
      "sitelink_count": 185,
      "statement_count": 1231,
      "touched": "2026-12-28T05:38:18Z",
      "url": "https://www.wikidata.org/wiki/Q312"
    }
  ],
  "missing_ids": [],
  "observed_at_ms": 1798442319961,
  "source_url": "https://www.wikidata.org/w/api.php?action=query&prop=pageprops%7Centityterms%7Cpageviews%7Cinfo&titles=Q312%7CQ95&wbetterms=label%7Cdescription%7Calias&pvipd..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entities[].id` | Wikidata entity or property identifier. |
| `entities[].statement_count` | Total count of claims and statements defined on the entity. |
| `entities[].identifier_count` | Total count of external authority identifiers linked to the entity. |
| `entities[].sitelink_count` | Number of connected Wikimedia project pages, including language-specific Wikipedia editions. |
| `entities[].page_image` | Filename of the primary representative image stored on Wikimedia Commons. |
| `entities[].pageviews` | Map of UTC dates (YYYY-MM-DD) to daily page view counts on wikidata.org, where the unaggregated current day is null. |
| `entities[].pageviews_total` | Sum of all recorded page views across the queried date range. |
| `entities[].touched` | ISO 8601 UTC timestamp showing when the entity page was last updated or cached. |

### Notes

- Accepts between 1 and 50 entity IDs per request via the ids array parameter.
- The pageview_days parameter accepts an integer from 1 to 60 (defaulting to 7).
- If none of the supplied IDs exist, the API returns a not_found error; otherwise, valid entities appear in entities and nonexistent IDs appear in missing_ids.
- To find matching IDs by keyword or retrieve complete claim data, see [wikidata/search-entities](search-entities.md) and [wikidata/get-entity](get-entity.md).
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/entity-summary.json`](../../../catalog/models/wikidata/entity-summary.json) · Store page: https://www.sandbase.ai/model/wikidata/entity-summary
