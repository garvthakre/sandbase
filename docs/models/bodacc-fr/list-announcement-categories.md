# BODACC List Announcement Categories API: pricing, parameters and code examples

`bodacc-fr/list-announcement-categories` · data API · BODACC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bodacc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bodacc-fr%2Flist-announcement-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To pick a `family` or `type` code for search_announcements, or to see how announcements are distributed across categories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Flist-announcement-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Flist-announcement-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bodacc-fr/list-announcement-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bodacc-fr/list-announcement-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bodacc-fr/list-announcement-categories", {});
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
	result, err := c.Run(ctx, "bodacc-fr/list-announcement-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bodacc-fr/list-announcement-categories` with the body above minus `model`.

## Details

This API returns reference categories and current announcement volume metrics across BODACC notice classifications. It provides codes, French labels, and totals for announcement families, notice types, and bulletin editions. The endpoint requires no input parameters.

### Use cases

- Populate category filter dropdowns and selection menus in a BODACC search interface.
- Look up valid classification codes to filter queries in search endpoints.
- Analyze the historical distribution of notices across BODACC bulletins A, B, and C.
- Retrieve the aggregate count of all published announcements across the entire database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bodacc-fr/list-announcement-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "families": [
    {
      "code": "dpc",
      "count": 26985148,
      "label": "Dépôts des comptes"
    }
  ],
  "observed_at_ms": 1798441439928,
  "publications": [
    {
      "code": "C",
      "count": 26985182
    }
  ],
  "source": "bodacc.fr",
  "total_count": 51896315,
  "types": [
    {
      "code": "annonce",
      "count": 51747517,
      "label": "Avis initial"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `families[].code` | Identifier code for the announcement family, such as dpc or creation. |
| `families[].count` | Total number of announcements categorized under this family. |
| `families[].label` | French descriptive label for the announcement family. |
| `publications[].code` | Letter code identifying the BODACC publication bulletin, such as A, B, or C. |
| `publications[].count` | Total number of announcements published in this bulletin. |
| `types[].code` | Identifier code for the notice type, such as annonce, rectificatif, or annulation. |
| `types[].count` | Total number of announcements categorized under this notice type. |
| `types[].label` | French descriptive label for the notice type. |
| `total_count` | Grand total of all announcements recorded across all categories. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when these category totals were calculated. |

### Notes

- This endpoint requires no request parameters or request body.
- Codes from `families[].code` and `types[].code` can be passed as search filters in [bodacc-fr/search-announcements](search-announcements.md).
- Category counts reflect cumulative totals across the entire publication history up to the timestamp in `observed_at_ms`.
- Data comes from BODACC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bodacc-fr/list-announcement-categories.json`](../../../catalog/models/bodacc-fr/list-announcement-categories.json) · Store page: https://www.sandbase.ai/model/bodacc-fr/list-announcement-categories
