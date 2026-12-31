# European Union Official Portal Institutions Directory API: pricing, parameters and code examples

`europa-eu/list-institutions` · data API · European Union Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-union-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europa-eu%2Flist-institutions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List official EU institutions and agencies by keyword. Retrieve titles, mandates, categories, and profile URLs with page and limit parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Flist-institutions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Flist-institutions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europa-eu/list-institutions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europa-eu/list-institutions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europa-eu/list-institutions", {});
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
	result, err := c.Run(ctx, "europa-eu/list-institutions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/europa-eu/list-institutions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based pagination index (default 0).  |
| `limit` | number |  | Maximum number of institutions to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |

## Details

This API returns a paginated directory of official European Union institutions, decentralised agencies, and advisory bodies. It accepts an optional keyword query along with limit and page parameters. Each result includes the organization's official title, institutional category, a summary of its mandate, and its profile URL.

### Use cases

- Search for specific regulatory or decentralised agencies by name or acronym, such as ESMA or Europol.
- Populate internal compliance and legal directories with verified EU institutional titles and profile links.
- Categorize EU administrative bodies by their official organizational classifications.
- Map corporate or sector-specific regulations to the responsible EU agencies and supervisory bodies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europa-eu/list-institutions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of institutions to return (default 20). |
| `page` | number | No | Zero-based pagination index (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "body_type": "Decentralised agency",
      "name": "European Securities and Markets Authority (ESMA)",
      "summary": "The European Securities and Markets Authority is an independent EU authority that protects the stability of the EU's financial system.",
      "url": "https://european-union.europa.eu/institutions-law-budget/institutions-and-bodies/search-all-eu-institutions-and-bodies/european-securities-and-markets-author..."
    }
  ],
  "page": 0,
  "source_url": "https://european-union.europa.eu/institutions-law-budget/institutions-and-bodies/search-all-eu-institutions-and-bodies_en"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of institution records returned in the current response page. |
| `page` | The zero-based page index of the current response. |
| `source_url` | The URL of the official European Union portal directory page corresponding to the query. |
| `items[]` | A list of European Union institutions, bodies, and agencies matching the search parameters. |
| `items[].name` | The official name of the EU organization, frequently including its standard acronym in parentheses. |
| `items[].body_type` | The formal organizational classification of the entity, such as 'Decentralised agency'. |
| `items[].summary` | A brief overview describing the primary role and regulatory mandate of the institution. |
| `items[].url` | The complete web URL for the institution's profile page on the official European Union portal. |

### Notes

- Pagination uses a zero-based index controlled by 'page' (defaults to 0), with 'limit' setting the page size (defaults to 20).
- The 'query' parameter filters institutions via a case-insensitive keyword search against names and summaries.
- To access data publications managed across EU institutions, see [europa-eu/search-datasets](search-datasets.md).
- Data comes from European Union Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europa-eu/list-institutions.json`](../../../catalog/models/europa-eu/list-institutions.json) · Store page: https://www.sandbase.ai/model/europa-eu/list-institutions
