# PS Auction Sales Directory API: pricing, parameters and code examples

`psauction-se/list-auctions` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Flist-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovering which auctions (bankruptcy estates, divestments, surplus sales) are open or recently closed on psauction.se before drilling into one with list_auction_items.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Flist-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Flist-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/list-auctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/list-auctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/list-auctions", {});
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
	result, err := c.Run(ctx, "psauction-se/list-auctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/list-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `ended` | boolean |  | List ended auctions (`isEnded=1`) instead of current ones.  |
| `limit` | number |  | Auctions per page (client-side slice of the full calendar).  |
| `language` | string |  | Language.  |
| `bankruptcy` | boolean |  | Apply the API's `bankruptcy=1` filter (bankruptcy-estate auctions).  |

## Details

Returns the PS Auction calendar containing active auctions or recently closed auctions with published results. Accepts optional filters for bankruptcy estate sales, ended status, language, and pagination settings. Each auction record includes identification numbers, closing schedules, item counts, locations, and direct URLs.

### Use cases

- Discover active liquidation and surplus sales to retrieve auction IDs for lot-level inspection.
- Monitor upcoming closing dates across all active auctions on psauction.se.
- Filter exclusively for bankruptcy estate auctions across Swedish regions.
- Track recently concluded auctions to analyze historical auction outcomes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/list-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bankruptcy` | boolean | No | Apply the API's `bankruptcy=1` filter (bankruptcy-estate auctions). |
| `ended` | boolean | No | List ended auctions (`isEnded=1`) instead of current ones. |
| `language` | string | No | Language. |
| `limit` | number | No | Auctions per page (client-side slice of the full calendar). |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "auction_number": 71727,
      "category": "Profma AB i konkurs",
      "closing_day": "2026-12-29",
      "description_html": "<p><u>Inga reservationspriser.</u></p>\n\n<p>Auktionen inneh&aring;ller bland annat stork&ouml;ks- och restaurangutrustning fr&aring;n Profma AB:s konkursbo. H...",
      "ends_at": "2026-12-29T15:19:00+00:00",
      "free_shipping": false,
      "id": 71777,
      "image_url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/thumb_10868215_auction_image_fixed_480x340.png?t=1797852018",
      "is_bankruptcy": false,
      "is_ended": false,
      "location": "51250 Svenljunga",
      "no_reserve": false,
      "object_count": 51,
      "slug": "profma-ab-i-konkurs-17",
      "title": "Profma AB i konkurs",
      "url": "https://psauction.se/auction/71727/profma-ab-i-konkurs-17"
    }
  ],
  "bankruptcy": false,
  "closing_days": 13,
  "count": 50,
  "ended": false,
  "language": "sv",
  "next_page": 2,
  "observed_at_ms": 1798474309064,
  "page": 1,
  "page_size": 50,
  "total": 124
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].auction_number` | The public identifier of the auction, used as an input parameter for item listing endpoints. |
| `auctions[].title` | The display name or title of the auction. |
| `auctions[].closing_day` | The calendar date when the auction finishes, formatted as YYYY-MM-DD. |
| `auctions[].ends_at` | The exact closing timestamp in ISO 8601 format with UTC offset. |
| `auctions[].object_count` | The total number of individual lots or items available in the auction. |
| `auctions[].location` | The postal code and city where the auction items are located. |
| `auctions[].is_bankruptcy` | Boolean flag indicating whether the auction represents a bankruptcy estate liquidation. |
| `auctions[].url` | The direct web URL to the auction page on psauction.se. |
| `total` | The total count of auctions matching the filter parameters. |
| `next_page` | The page index to supply in the request to fetch the next slice of results, or null if on the last page. |

### Notes

- Set `ended` to true to query completed auctions rather than currently active events.
- Set `bankruptcy` to true to restrict results solely to bankruptcy estate liquidations.
- Pagination fields `page` and `limit` control client-side slicing over the full matching auction calendar.
- Pass `auctions[].auction_number` into [psauction-se/list-auction-items](list-auction-items.md) to retrieve individual lots within an auction.
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/list-auctions.json`](../../../catalog/models/psauction-se/list-auctions.json) · Store page: https://www.sandbase.ai/model/psauction-se/list-auctions
