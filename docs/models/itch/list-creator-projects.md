# itch.io List Creator Projects API: pricing, parameters and code examples

`itch/list-creator-projects` · data API · itch.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/itch-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=itch%2Flist-creator-projects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List all games, assets, and projects published by a specific itch.io creator with pricing, active sales, and metadata using their profile subdomain.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=itch%2Flist-creator-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=itch%2Flist-creator-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "itch/list-creator-projects", "creator": "kaylousberg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('itch/list-creator-projects', {'creator': 'kaylousberg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("itch/list-creator-projects", {
  "creator": "kaylousberg"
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
	result, err := c.Run(ctx, "itch/list-creator-projects", sandbase.Params{
		"creator": "kaylousberg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/itch/list-creator-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `creator` | string | yes | Creator subdomain, e.g. kaylousberg for https://kaylousberg.itch.io/. Pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$`.  |

## Details

This API returns all projects hosted on a specified itch.io creator's profile page, including pricing, sale details, and metadata. It requires a single parameter: the creator's itch.io subdomain.

### Use cases

- Cataloging an individual developer's portfolio to analyze their distribution of free and paid titles.
- Tracking active discounts and promotional campaign URLs across a creator's releases.
- Collecting project IDs for a specific publisher to look up further details using [itch/get-project](get-project.md).
- Monitoring new project additions or updates made by an asset creator or game studio.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/itch/list-creator-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"creator": "kaylousberg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `creator` | string | Yes | Creator subdomain, e.g. kaylousberg for https://kaylousberg.itch.io/. Pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 39,
  "creator": "kaylousberg",
  "name": "Kay Lousberg",
  "observed_at_ms": 1798474128279,
  "projects": [
    {
      "creator": {
        "name": "Kay Lousberg",
        "url": "https://kaylousberg.itch.io",
        "user_id": "779955"
      },
      "game_id": "3722247",
      "genre": null,
      "has_gif": false,
      "platforms": [],
      "price_note": "Pay $99 or more for this Complete KayKit",
      "price_text": "$99",
      "rating": null,
      "sale_tag": "-34%",
      "sale_url": "https://itch.io/s/239201/winter-sale-2026-complete-kaykit-collection",
      "short_text": "The full collection of all current and future KayKit assets!",
      "thumbnail": "https://img.itch.zone/aW1nLzM0MTI2MTcwLnBuZw==/315x250%23c/i%2FV29A.png",
      "title": "The Complete KayKit",
      "url": "https://kaylousberg.itch.io/kaykit-complete"
    }
  ],
  "url": "https://kaylousberg.itch.io/",
  "user_id": "779955"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of projects listed on the creator's profile page. |
| `creator` | The itch.io subdomain of the creator. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the profile data was recorded. |
| `projects[].game_id` | Unique numeric ID string identifying the project on itch.io. |
| `projects[].title` | Display name of the project. |
| `projects[].price_text` | Base display price formatted with currency symbol, or null if free or pay-what-you-want. |
| `projects[].price_note` | Descriptive text explaining purchase conditions or minimum suggested payment. |
| `projects[].sale_tag` | Active discount percentage string, or null if the item is not currently on sale. |
| `projects[].url` | Direct URL to the project's itch.io page. |

### Notes

- The `creator` parameter must be the subdomain only (for example, `kaylousberg` from `https://kaylousberg.itch.io/`).
- Results include every project from the profile without pagination.
- To retrieve expanded game metadata such as file downloads or full descriptions, use [itch/get-project](get-project.md).
- Data comes from itch.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/itch/list-creator-projects.json`](../../../catalog/models/itch/list-creator-projects.json) · Store page: https://www.sandbase.ai/model/itch/list-creator-projects
