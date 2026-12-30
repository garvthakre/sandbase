# Microsoft Ad Library Ads Search API: pricing, parameters and code examples

`microsoft-ad-library/ads-search` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microsoft-ad-library%2Fads-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List the Bing search ads an advertiser ran in the EU and EEA, or ads whose copy matches some words: headline, description, display and destination URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fads-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fads-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microsoft-ad-library/ads-search", "advertiserId": "4295018816"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microsoft-ad-library/ads-search', {'advertiserId': '4295018816'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microsoft-ad-library/ads-search", {
  "advertiserId": "4295018816"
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
	result, err := c.Run(ctx, "microsoft-ad-library/ads-search", sandbase.Params{
		"advertiserId": "4295018816",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microsoft-ad-library/ads-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Ads per page, 1 to 24. The API defaults to 12.  |
| `skip` | number |  | Ads to skip, for the next page.  |
| `endDate` | string |  | Only ads that served on or before this date, YYYY-MM-DD.  |
| `startDate` | string |  | Only ads that served on or after this date, YYYY-MM-DD.  |
| `searchText` | string |  | Words in the ad copy.  |
| `advertiserId` | string |  | Advertiser id from advertisers/search.  |
| `countryCodes` | string |  | Comma-separated EU or EEA country values from the docs, such as 72 for Germany or 66,72 for France and Germany. Not ISO codes.  |

## Details

This API searches and returns Bing search ads served across the EU and EEA using an advertiser ID, ad copy keywords, date ranges, or country identifiers. Each record provides the ad's headline, description, display URL, destination URL, and advertiser details, along with a total count of matching ads. It does not return impressions or serving dates directly in the list.

### Use cases

- Count the total volume of Bing search ads an advertiser has run across European markets.
- Search competitor ad copy and headlines for specific promotional keywords or brand names.
- Extract destination landing page URLs to map out an advertiser's paid search funnel.
- Audit historical ad creative variations served within a specific date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microsoft-ad-library/ads-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"advertiserId": "4295018816"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advertiserId` | string | No | Advertiser id from advertisers/search. |
| `searchText` | string | No | Words in the ad copy. |
| `startDate` | string | No | Only ads that served on or after this date, YYYY-MM-DD. |
| `endDate` | string | No | Only ads that served on or before this date, YYYY-MM-DD. |
| `countryCodes` | string | No | Comma-separated EU or EEA country values from the docs, such as 72 for Germany or 66,72 for France and Germany. Not ISO codes. |
| `top` | number | No | Ads per page, 1 to 24. The API defaults to 12. |
| `skip` | number | No | Ads to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "@odata.context": "https://adlibrary.api.bingads.microsoft.com/api/v1/$metadata#Ads",
  "@odata.count": 36,
  "value": [
    {
      "AdId": 82738628275660,
      "AdvertiserId": 4295018816,
      "AdvertiserName": "Lovable Italy S.R.L.",
      "AssetJson": "",
      "Description": "Scopri l'abbigliamento intimo Lovable per sentirti bene.. Scopri i nuovissimi arrivi Lovable®.",
      "DestinationUrl": "http://www.lovable.it",
      "DisplayUrl": "www.lovable.it",
      "Title": "Intimo Donna - Novità Donna - L'Atelier Collection"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `value[].AdId` | Unique integer identifier for the specific ad. |
| `value[].AdvertiserId` | Unique integer identifier for the advertiser account. |
| `value[].AdvertiserName` | Legal or registered name of the business running the ad. |
| `value[].Title` | Headline text displayed in the search advertisement. |
| `value[].Description` | Body copy and promotional text displayed in the search advertisement. |
| `value[].DisplayUrl` | Visible domain or URL path presented to the user within the ad. |
| `value[].DestinationUrl` | Full landing page web address navigated to when the ad is clicked. |

### Notes

- Pagination is controlled using 'top' (between 1 and 24, default 12) and 'skip' (offset count).
- The 'countryCodes' parameter requires proprietary numeric country identifiers (such as 72 for Germany) rather than ISO alpha codes.
- Date parameters 'startDate' and 'endDate' require the YYYY-MM-DD format.
- Detailed delivery metrics like impression counts and serving dates are omitted from search results; retrieve them using [microsoft-ad-library/ads-get](ads-get.md).
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microsoft-ad-library/ads-search.json`](../../../catalog/models/microsoft-ad-library/ads-search.json) · Store page: https://www.sandbase.ai/model/microsoft-ad-library/ads-search
