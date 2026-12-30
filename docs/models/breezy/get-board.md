# Breezy HR career portals Get Board API: pricing, parameters and code examples

`breezy/get-board` · data API · Breezy HR career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/breezy-hr-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=breezy%2Fget-board#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To verify a slug, read the employer's profile, or learn the department and location values to filter list_positions with.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Fget-board#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Fget-board#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "breezy/get-board", "slug": "carlson-home-photography"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('breezy/get-board', {'slug': 'carlson-home-photography'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("breezy/get-board", {
  "slug": "carlson-home-photography"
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
	result, err := c.Run(ctx, "breezy/get-board", sandbase.Params{
		"slug": "carlson-home-photography",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/breezy/get-board` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted URL on <slug>.breezy.hr; the slug is taken from the host. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr(/\|$).  |
| `slug` | string |  | The employer's Breezy slug (board subdomain). Exactly one of slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |

## Details

Returns an employer's Breezy HR job board profile, metadata, filter categories, and active positions as displayed on their public career portal. The endpoint requires either the company's Breezy subdomain slug or a complete Breezy job board URL.

### Use cases

- Validate whether an employer's Breezy HR job board slug is active and public.
- Fetch available department and location names to use as filter parameters in [breezy/list-positions](list-positions.md).
- Extract an employer's public branding details such as name, tagline, headline, and external website.
- Inspect the total count and summary list of current open roles for a company.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/breezy/get-board" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "carlson-home-photography"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | The employer's Breezy slug (board subdomain). Exactly one of slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted URL on <slug>.breezy.hr; the slug is taken from the host. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr(//$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://carlson-home-photography.breezy.hr/",
  "description_html": null,
  "description_text": null,
  "filters": {
    "countries": [],
    "departments": [],
    "locations": [],
    "remote_options": []
  },
  "headline": "Come work with us.",
  "logo_url": null,
  "name": "Carlson Home Photography",
  "observed_at_ms": 1798442088267,
  "open_positions": 0,
  "positions": [],
  "slug": "carlson-home-photography",
  "social_links": [],
  "tagline": "We're looking for great people to join our growing team.",
  "website": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The subdomain identifier for the employer's Breezy board. |
| `name` | The official company name displayed on the career portal. |
| `headline` | The main greeting or title header shown on the board home page. |
| `tagline` | The promotional subtitle text appearing beneath the board headline. |
| `open_positions` | The total count of currently open job postings listed on the board. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the board data was retrieved. |

### Notes

- Provide exactly one lookup parameter: either `slug` (alphanumeric with optional hyphens) or `url` (pointing to a `<slug>.breezy.hr` host).
- Works successfully even when an employer has zero open jobs, returning `open_positions` as 0 and `positions` as an empty array.
- Department and location strings retrieved in `filters` can be passed directly to [breezy/list-positions](list-positions.md) to query filtered job lists.
- Data comes from Breezy HR career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/breezy/get-board.json`](../../../catalog/models/breezy/get-board.json) · Store page: https://www.sandbase.ai/model/breezy/get-board
