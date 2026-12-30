# Mevzuat Turkey Search Legislation API: pricing, parameters and code examples

`mevzuat-gov-tr/search-legislation` · data API · Mevzuat Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mevzuat-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mevzuat-gov-tr%2Fsearch-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Turkish official legislation by keyword, legislation number, or type (Kanun, KHK, CumhurbaskanligiKararnameleri, etc.).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mevzuat-gov-tr%2Fsearch-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mevzuat-gov-tr%2Fsearch-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mevzuat-gov-tr/search-legislation", "query": "iş kanunu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mevzuat-gov-tr/search-legislation', {'query': 'iş kanunu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mevzuat-gov-tr/search-legislation", {
  "query": "iş kanunu"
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
	result, err := c.Run(ctx, "mevzuat-gov-tr/search-legislation", sandbase.Params{
		"query": "iş kanunu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mevzuat-gov-tr/search-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of results to return (1-50).  |
| `query` | string |  | Search phrase in legislation title or text (e.g. 'iş kanunu').  |
| `start` | number |  | 0-based offset for pagination.  |
| `search_in` | string |  | Search in title ('Baslik') or full text ('Metin').  |
| `legislation_no` | string |  | Optional exact legislation number (e.g. '4857').  |
| `legislation_type` | string |  | Legislation category.  |

## Details

This API searches Turkish official legislation including laws, presidential decrees, regulations, and communiques. It queries legislation by text phrases, exact legislation numbers, and category filters. Responses return matching records with publication dates, official gazette metadata, and direct portal links.

### Use cases

- Looking up Turkish laws and amendments by official legislation number.
- Searching legislation titles or full text for specific legal terms and keywords.
- Retrieving Official Gazette publication dates and numbers for regulatory filings.
- Obtaining direct links to official legislation documents on mevzuat.gov.tr.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mevzuat-gov-tr/search-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iş kanunu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `legislation_no` | string | No | Optional exact legislation number (e.g. '4857'). |
| `legislation_type` | string | No | Legislation category. |
| `limit` | number | No | Maximum number of results to return (1-50). |
| `query` | string | No | Search phrase in legislation title or text (e.g. 'iş kanunu'). |
| `search_in` | string | No | Search in title ('Baslik') or full text ('Metin'). |
| `start` | number | No | 0-based offset for pagination. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "legislation_type": "Kanun",
  "query": "iş kanunu",
  "results": [
    {
      "enactment_date": "10.09.2014",
      "legislation_type": "Kanunlar",
      "mevzuat_no": "6552",
      "mevzuat_tur": 1,
      "official_gazette_date": "11.09.2014",
      "official_gazette_no": "29116 (Mükerrer)",
      "tertip": "5",
      "title": "İŞ KANUNU İLE BAZI KANUN VE KANUN HÜKMÜNDE KARARNAMELERDE DEĞİŞİKLİK YAPILMASI İLE BAZI ALACAKLARIN YENİDEN YAPILANDIRILMASINA DAİR KANUN",
      "url": "https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6552&MevzuatTur=1&MevzuatTertip=5"
    }
  ],
  "total_count": 5,
  "total_returned": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `legislation_type` | The category of legislation queried, such as 'Kanun'. |
| `query` | The search term or phrase supplied in the request. |
| `total_count` | Total number of legislation records matching the search criteria. |
| `total_returned` | Number of legislation items included in the current response. |
| `results[].mevzuat_no` | Official legislation identifier number as a string. |
| `results[].title` | Full official title of the legislation document. |
| `results[].enactment_date` | Date the legislation was accepted or enacted, formatted as DD.MM.YYYY. |
| `results[].official_gazette_date` | Publication date in the Official Gazette, formatted as DD.MM.YYYY. |
| `results[].official_gazette_no` | Official Gazette issue number, including duplicate edition indicators if applicable. |
| `results[].url` | Direct URL to view the full legislation text on mevzuat.gov.tr. |

### Notes

- Pagination is controlled using the 'start' offset parameter (0-indexed) and the 'limit' parameter, which accepts values between 1 and 50.
- Use 'search_in' with either 'Baslik' to search document titles or 'Metin' to search the complete text body.
- You can retrieve the full text or detailed structure of an individual record using the [mevzuat-gov-tr/get-legislation](get-legislation.md) API with the returned metadata.
- Data comes from Mevzuat Turkey and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mevzuat-gov-tr/search-legislation.json`](../../../catalog/models/mevzuat-gov-tr/search-legislation.json) · Store page: https://www.sandbase.ai/model/mevzuat-gov-tr/search-legislation
