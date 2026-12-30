# MSD Manuals List Sections API: pricing, parameters and code examples

`msdmanuals/list-sections` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Flist-sections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to discover the section hierarchy and the section_id values that filter list_chapters and list_topics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-sections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-sections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/list-sections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/list-sections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/list-sections", {});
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
	result, err := c.Run(ctx, "msdmanuals/list-sections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/list-sections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Site locale (URL prefix and content language). en is served without a prefix.  |
| `edition` | string |  | professional = MSD Manual Professional Version; home = Consumer Version.  |

## Details

This API retrieves all top-level medical sections for a specified edition and locale of the MSD Manuals. It accepts an edition type (professional or home) and a language locale code to return approximately 26 core sections. Each section entry includes its titles, stable identifiers, and page links necessary for deeper navigation.

### Use cases

- Build a top-level medical category menu for a health education portal.
- Retrieve section item IDs to query down-level content via [msdmanuals/list-chapters](list-chapters.md).
- Collect section identifiers to filter specific medical domains in [msdmanuals/list-topics](list-topics.md).
- Generate direct links and preview thumbnails for MSD Manual medical sections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/list-sections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `edition` | string | No | professional = MSD Manual Professional Version; home = Consumer Version. |
| `locale` | string | No | Site locale (URL prefix and content language). en is served without a prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 26,
  "edition": "professional",
  "locale": "en",
  "observed_at_ms": 1798441660223,
  "sections": [
    {
      "item_id": "{729FD0F3-9098-43D6-8AA6-BE5AD9FEBC46}",
      "path": "/professional/immunology-allergic-disorders",
      "thumbnail_url": "https://www.msdmanuals.com/-/media/manual/images/immune_032715_sm.jpg?thn=1&h=500&w=500",
      "title": "Allergy and Immunology",
      "unique_id": "v878840",
      "url": "https://www.msdmanuals.com/professional/immunology-allergic-disorders"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of top-level sections returned in the response array. |
| `edition` | The edition returned, matching the requested input such as 'professional' or 'home'. |
| `locale` | The language and regional locale code of the returned content, such as 'en'. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the section data was observed. |
| `sections[].item_id` | Sitecore GUID enclosed in curly braces used as a filter in chapter and topic endpoints. |
| `sections[].path` | Relative URL path of the section page on the MSD Manuals website. |
| `sections[].thumbnail_url` | Direct HTTPS URL to the section preview image. |
| `sections[].title` | Display title of the medical section. |
| `sections[].unique_id` | Stable Vasont content identifier for the section, prefixed with 'v'. |
| `sections[].url` | Full canonical HTTPS URL to the section on the MSD Manuals website. |

### Notes

- Valid values for `edition` are 'professional' and 'home'.
- The `sections[].item_id` values serve as the primary section identifier for filtering in [msdmanuals/list-chapters](list-chapters.md) and [msdmanuals/list-topics](list-topics.md).
- The API returns the entire flat list of approximately 26 top-level sections in a single response without pagination.
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/list-sections.json`](../../../catalog/models/msdmanuals/list-sections.json) · Store page: https://www.sandbase.ai/model/msdmanuals/list-sections
