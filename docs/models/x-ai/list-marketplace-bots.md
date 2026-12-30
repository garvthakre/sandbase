# xAI List Marketplace Bots API: pricing, parameters and code examples

`x-ai/list-marketplace-bots` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Flist-marketplace-bots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find ready-made Grok Bots for a job or browse a marketplace category before reading one with get_bot_listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-marketplace-bots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-marketplace-bots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/list-marketplace-bots"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/list-marketplace-bots', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/list-marketplace-bots", {});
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
	result, err := c.Run(ctx, "x-ai/list-marketplace-bots", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/list-marketplace-bots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text to match.  |
| `url` | string |  | A grok.com/marketplace or category URL (or its x.ai/bot/marketplace form).  |
| `category` | string |  | Category slug, e.g. `engineering`.  |

## Details

This API lists bots published on the Grok Bot marketplace, including their author, description, import links, and category tags. Requests can be sent empty to retrieve the general directory or filtered by category slug, search keywords, or marketplace URL.

### Use cases

- Discover pre-configured Grok bots for specific roles like engineering, sales, or operations.
- Search for bots created by specific authors or matching target keywords.
- Retrieve the list of valid marketplace categories and their URL slugs.
- Collect bot slugs to query detailed bot instructions using [x-ai/get-bot-listing](get-bot-listing.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/list-marketplace-bots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug, e.g. `engineering`. |
| `q` | string | No | Case-insensitive text to match. |
| `url` | string | No | A grok.com/marketplace or category URL (or its x.ai/bot/marketplace form). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bots": [
    {
      "author": "Lauren Tan",
      "description": "Designs high-quality Grok Bots. Asks a few preference questions, then creates them with CreateAgent. Coding bots get the poteto-mode bar (one job, unslopped,...",
      "import_url": "https://x.ai/bot/_jOdbfkB16zxu7MRcmReE",
      "name": "dr eggbot",
      "sections": [
        "Featured"
      ],
      "slug": "dr-eggbot-v2",
      "url": "https://grok.com/marketplace/bots/dr-eggbot-v2"
    }
  ],
  "categories": [
    {
      "name": "From Grok Bot Team",
      "slug": "from-grok-bot-team",
      "url": "https://grok.com/marketplace/from-grok-bot-team"
    }
  ],
  "category": null,
  "count": 33,
  "observed_at_ms": 1798475059581,
  "query": {
    "q": null
  },
  "url": "https://grok.com/marketplace"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bots[].name` | The public display name of the bot. |
| `bots[].author` | The name of the creator or team who published the bot. |
| `bots[].description` | A short summary of the bot's purpose and functionality, or null if omitted. |
| `bots[].import_url` | The direct URL for importing the bot into an x.ai account. |
| `bots[].slug` | The unique URL identifier for the bot listing. |
| `bots[].sections[]` | Marketplace tags or collections featuring the bot, such as "Featured". |
| `categories[].slug` | Category identifier that can be passed into the request's category parameter. |
| `count` | The total number of bots returned in the current response. |
| `observed_at_ms` | The timestamp when the marketplace snapshot was recorded, in Unix milliseconds. |

### Notes

- The `category` parameter accepts standard slugs including `engineering`, `sales`, `marketing`, `design`, `personal`, `recruiting-people`, `product`, `operations`, and `from-grok-bot-team`.
- The `q` parameter performs a case-insensitive search across bot names, author names, and descriptions.
- Detailed bot configurations and prompts can be fetched using the returned `slug` with [x-ai/get-bot-listing](get-bot-listing.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/list-marketplace-bots.json`](../../../catalog/models/x-ai/list-marketplace-bots.json) · Store page: https://www.sandbase.ai/model/x-ai/list-marketplace-bots
