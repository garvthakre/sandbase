# National Archives (NARA) Catalog Get 1950 Census Page API: pricing, parameters and code examples

`archives/get-1950-census-page` · data API · National Archives (NARA) Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-archives-nara-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archives%2Fget-1950-census-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing everyone on a 1950 census schedule page (a household and its neighbours) after search_1950_census, or from a pasted 1950census.archives.gov viewer link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fget-1950-census-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fget-1950-census-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archives/get-1950-census-page", "schedule_id": "6101719"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archives/get-1950-census-page', {'schedule_id': '6101719'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archives/get-1950-census-page", {
  "schedule_id": "6101719"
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
	result, err := c.Run(ctx, "archives/get-1950-census-page", sandbase.Params{
		"schedule_id": "6101719",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archives/get-1950-census-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | 1950census.archives.gov viewer URL carrying scheduleId (e.g. https://1950census.archives.gov/search/?scheduleId=6101719).  |
| `schedule_id` | string |  | Numeric schedule page id from search_1950_census.  |

## Details

This API retrieves details for a single 1950 US Census population schedule page using either its numeric schedule ID or a direct viewer URL. It returns geographic metadata, links to the original page image, and line-by-line transcribed names from both machine-learning extraction and volunteer contributions. Use it to inspect an entire census page and examine households alongside their neighbors.

### Use cases

- Inspect all neighbors and surrounding households on a specific 1950 census schedule sheet.
- Fetch high-resolution census page images using the provided IIIF image endpoint.
- Compare machine-learning OCR transcriptions against community volunteer corrections for accuracy.
- Display full population schedule details directly from a user-provided 1950census.archives.gov link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archives/get-1950-census-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"schedule_id": "6101719"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `schedule_id` | string | No | Numeric schedule page id from search_1950_census. |
| `url` | string | No | 1950census.archives.gov viewer URL carrying scheduleId (e.g. https://1950census.archives.gov/search/?scheduleId=6101719). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ai_names": [
    {
      "line": 1,
      "name": "BOKEY GLADKS"
    }
  ],
  "county": "Chittenden",
  "enumeration_district": "4-1",
  "iiif_info_url": "https://1950census.archives.gov/iiif/2/1950census%2F43290879-Vermont%2F43290879-Vermont-160937%2F43290879-Vermont-160937-0012.jpg/info.json",
  "image_url": "https://1950census.archives.gov/iiif/2/1950census%2F43290879-Vermont%2F43290879-Vermont-160937%2F43290879-Vermont-160937-0012.jpg/full/full/0/default.jpg",
  "reservation": null,
  "schedule_id": "6101719",
  "state": "Vermont",
  "state_abbr": "VT",
  "user_transcriptions": [
    {
      "line": 1,
      "name": "Gladys Gokey"
    }
  ],
  "viewer_url": "https://1950census.archives.gov/search/?scheduleId=6101719"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `schedule_id` | The unique numeric identifier for the census schedule page as a string. |
| `state` | The full name of the US state where the census schedule was recorded. |
| `county` | The county or parish name corresponding to the census enumeration sheet. |
| `enumeration_district` | The census enumeration district identifier assigned to the geographic area. |
| `image_url` | A direct URL to the full-resolution JPG image of the population schedule page. |
| `iiif_info_url` | The IIIF Image API info.json URL used for deep zooming or dynamic image rendering. |
| `ai_names[].line` | The line number on the census schedule sheet associated with the machine-extracted name. |
| `ai_names[].name` | The person's name on that line as recognized by the automated OCR model. |
| `user_transcriptions[].name` | The person's name on that line as corrected or submitted by volunteer transcribers. |
| `viewer_url` | The web URL to view this schedule page on the official NARA 1950 census portal. |

### Notes

- Accepts either a numeric `schedule_id` obtained from [archives/search-1950-census](search-1950-census.md) or a full `1950census.archives.gov` viewer URL.
- Machine-learning names (`ai_names`) may contain OCR errors; always verify entries against `image_url` or cross-reference with `user_transcriptions`.
- The `reservation` field returns `null` if the enumeration district is not located on a Native American reservation.
- Data comes from National Archives (NARA) Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archives/get-1950-census-page.json`](../../../catalog/models/archives/get-1950-census-page.json) · Store page: https://www.sandbase.ai/model/archives/get-1950-census-page
