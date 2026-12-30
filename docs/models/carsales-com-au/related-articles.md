# carsales.com.au Related Articles API: pricing, parameters and code examples

`carsales-com-au/related-articles` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Frelated-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent carsales editorial coverage of a vehicle; takes display names (`Toyota`, `RAV4`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Frelated-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Frelated-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/related-articles", "make": "toyota", "model_param": "RAV4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/related-articles', {'make': 'toyota', 'model_param': 'RAV4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/related-articles", {
  "make": "toyota",
  "model_param": "RAV4"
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
	result, err := c.Run(ctx, "carsales-com-au/related-articles", sandbase.Params{
		"make": "toyota",
		"model_param": "RAV4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/related-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make display name, e.g. `Toyota`.  |
| `model_param` | string | yes | Model display name, e.g. `RAV4`.  |

## Details

This API returns editorial articles—including news, reviews, and comparisons—associated with a specific vehicle make and model on carsales.com.au. Requests require the display names for the vehicle make and model. Each record includes the article headline, content type, publication date, lead image URL, and canonical article link.

### Use cases

- Display professional car reviews and news articles alongside vehicle listings on an automotive portal.
- Monitor recent media and safety evaluation coverage for specific car models.
- Present vehicle comparison articles to shoppers researching model alternatives.
- Build content widgets featuring automotive news headlines and thumbnail images.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/related-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "toyota", "model_param": "RAV4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make display name, e.g. `Toyota`. |
| `model_param` | string | Yes | Model display name, e.g. `RAV4`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 16,
  "country": "AU",
  "items": [
    {
      "display_date": "December 22nd",
      "headline": "The car reviews Australians are reading most",
      "id": "ED-ITM-153798",
      "image_count": 8,
      "image_url": "https://editorial.pxcrush.net/carsales/general/editorial/2026-denza-b5-vs-toyota-prado-10-dhs1.jpg?pxc_method=crop&height=294&width=440",
      "type": "News",
      "url": "https://www.carsales.com.au/editorial/details/the-car-reviews-australians-are-reading-most-153798/",
      "video_count": 0
    }
  ],
  "make": "toyota",
  "model": "RAV4",
  "observed_at_ms": 1798474361451,
  "title": "Related Articles"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of editorial articles returned for the requested vehicle. |
| `items[].id` | Unique article identifier, typically prefixed with ED-ITM-. |
| `items[].headline` | Headline or title of the editorial article. |
| `items[].type` | Category of the article, such as News. |
| `items[].display_date` | Human-readable publication date string, formatted without a year. |
| `items[].image_url` | Direct URL to the article's lead hero image. |
| `items[].image_count` | Total number of photos included in the article gallery. |
| `items[].url` | Full web address to the article on carsales.com.au. |
| `items[].video_count` | Total number of videos embedded in the article. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |

### Notes

- Valid input strings for make and model can be retrieved using [carsales-com-au/list-makes](list-makes.md) and [carsales-com-au/list-models](list-models.md).
- The model request parameter is named `model_param`, whereas the returned payload labels it as `model`.
- Dates in `items[].display_date` are formatted text strings (e.g., 'December 22nd') rather than ISO 8601 timestamps.
- The response contains an unpaginated list of matching articles for the specified vehicle.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/related-articles.json`](../../../catalog/models/carsales-com-au/related-articles.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/related-articles
