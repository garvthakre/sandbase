# Cito Mma Search API: pricing, parameters and code examples

`cito/mma-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fmma-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find a fighter or event across PFL, Bellator, ONE, RIZIN, PRIDE, Strikeforce and other non-UFC promotions by name, for mma/fighter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fmma-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/mma-search", "q": "fedor"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/mma-search', {'q': 'fedor'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/mma-search", {
  "q": "fedor"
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
	result, err := c.Run(ctx, "cito/mma-search", sandbase.Params{
		"q": "fedor",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/mma-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as fedor.  |

## Details

This API searches for mixed martial arts fighters and events across non-UFC promotions such as PFL, Bellator, ONE, RIZIN, and PRIDE. It requires a search string submitted via the q parameter. The response returns an array of matching entities with their unique slugs, nicknames, and types, alongside the total count of matches.

### Use cases

- Look up a fighter's slug by name to query their full record in cito/mma-fighter.
- Power an autocomplete search bar for non-UFC mixed martial arts competitors and cards.
- Verify whether a regional or international fighter has a cross-referenced UFC profile slug.
- Locate event identifiers for specific historical cards across past promotions like PRIDE or Strikeforce.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/mma-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "fedor"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as fedor. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "results": [
    {
      "name": "Fedor Babich",
      "nickname": null,
      "slug": "fedor-babich",
      "type": "fighter",
      "ufcFighterSlug": null
    }
  ],
  "total": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[]` | List of fighter and event entities matching the search query. |
| `results[].name` | Full name of the fighter or title of the event. |
| `results[].nickname` | Official ring or cage nickname of the fighter, or null if none is recorded. |
| `results[].slug` | URL-safe unique identifier for the fighter or event. |
| `results[].type` | Entity type of the search hit, such as fighter. |
| `results[].ufcFighterSlug` | Associated UFC fighter slug if the competitor has crossed over, or null if unavailable. |
| `total` | Total number of matching results found for the given search query. |

### Notes

- Search queries are passed as a string in the q request property.
- Use the retrieved slug values with [cito/mma-fighter](mma-fighter.md) and [cito/mma-fighter-fights](mma-fighter-fights.md) to fetch comprehensive fighter statistics and histories.
- If no fighters or events match the search term, results is an empty array and total is 0.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/mma-search.json`](../../../catalog/models/cito/mma-search.json) · Store page: https://www.sandbase.ai/model/cito/mma-search
