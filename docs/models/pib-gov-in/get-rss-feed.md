# Press Information Bureau India Get RSS Feed API: pricing, parameters and code examples

`pib-gov-in/get-rss-feed` · data API · Press Information Bureau India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/press-information-bureau-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pib-gov-in%2Fget-rss-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To poll the lightweight PIB XML/RSS feed for the latest press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Fget-rss-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Fget-rss-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pib-gov-in/get-rss-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pib-gov-in/get-rss-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pib-gov-in/get-rss-feed", {});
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
	result, err := c.Run(ctx, "pib-gov-in/get-rss-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pib-gov-in/get-rss-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter on item title.  |
| `lang_id` | number |  | Language ID (default 1 = English; 2 = Hindi; 3 = Urdu).  |
| `region_id` | number |  | PIB regional office ID (default 3 = PIB Delhi; same IDs as list_releases).  |

## Details

This API fetches and parses the official Press Information Bureau (PIB) RSS feed, returning recent press release titles, IDs, and links. It accepts optional parameters to filter results by language, regional office, keyword query, and item count.

### Use cases

- Polling the central government feed for newly published press releases.
- Monitoring official statements by specific keywords across headlines.
- Tracking localized releases by specifying PIB regional office identifiers.
- Extracting press release IDs (PRIDs) to retrieve full article text with downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pib-gov-in/get-rss-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang_id` | number | No | Language ID (default 1 = English; 2 = Hindi; 3 = Urdu). |
| `limit` | number | No | Maximum items to return (default 20, max 100). |
| `query` | string | No | Optional case-insensitive substring filter on item title. |
| `region_id` | number | No | PIB regional office ID (default 3 = PIB Delhi; same IDs as list_releases). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel_title": "Press Information Bureau",
  "items": [
    {
      "prid": "2355782",
      "title": "Prime Minister condoles loss of lives in a mishap in Kurnool district, Andhra Pradesh",
      "url": "https://pib.gov.in/PressReleaseIframePage.aspx?PRID=2355782"
    }
  ],
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channel_title` | Title of the source RSS feed channel, typically "Press Information Bureau". |
| `items` | List of press release entries extracted from the RSS feed. |
| `items[].prid` | Unique press release identifier represented as a numeric string. |
| `items[].title` | Full headline or title of the press release. |
| `items[].url` | Direct URL to view the press release on the official PIB website. |
| `total` | Total count of press release items returned in the response. |

### Notes

- Defaults to English (`lang_id=1`), PIB Delhi (`region_id=3`), and 20 items (maximum allowed is 100).
- The `query` parameter executes an optional case-insensitive substring filter against release titles.
- Use the returned `items[].prid` with [pib-gov-in/get-release](get-release.md) to fetch full release content and attachments.
- Data comes from Press Information Bureau India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pib-gov-in/get-rss-feed.json`](../../../catalog/models/pib-gov-in/get-rss-feed.json) · Store page: https://www.sandbase.ai/model/pib-gov-in/get-rss-feed
