# MSD Manuals List Chapters API: pricing, parameters and code examples

`msdmanuals/list-chapters` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Flist-chapters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To enumerate chapters and get chapter_id values for list_topics, or to see how many topics each chapter holds.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-chapters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-chapters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/list-chapters", "edition": "professional", "locale": "ru", "section_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/list-chapters', {'edition': 'professional', 'locale': 'ru', 'section_id': '{75BD1A09-EC72-4352-90F2-A250E0040B01}'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/list-chapters", {
  "edition": "professional",
  "locale": "ru",
  "section_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}"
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
	result, err := c.Run(ctx, "msdmanuals/list-chapters", sandbase.Params{
		"edition": "professional",
		"locale": "ru",
		"section_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/list-chapters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Locale.  |
| `edition` | string |  | Edition.  |
| `section_id` | string |  | Sitecore item GUID of a section (item_id from list_sections), with or without braces, any case.  |

## Details

This API retrieves a list of chapters for a specified MSD Manuals edition and locale, with an optional filter for a specific parent section. Each entry includes identifiers, chapter titles, URL paths, parent section details, and topic counts. A single call returns all matching chapters without requiring pagination.

### Use cases

- Collect chapter identifiers to pass as filters into [msdmanuals/list-topics](list-topics.md).
- Audit the volume of medical topics organized under each chapter across different manual editions.
- Map out the hierarchical navigation structure between sections and individual chapters.
- Extract localized URLs and path slugs for specific medical chapters in different languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/list-chapters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"edition": "professional", "locale": "ru", "section_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `edition` | string | No | Edition. |
| `locale` | string | No | Locale. |
| `section_id` | string | No | Sitecore item GUID of a section (item_id from list_sections), with or without braces, any case. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chapters": [
    {
      "item_id": "{F0CDDAA9-5A9D-4A95-BA20-D5B671EBC5DC}",
      "path": "/professional/гематология/амилоидоз",
      "section": {
        "item_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}",
        "title": "Гематология"
      },
      "title": "Амилоидоз",
      "topic_count": 1,
      "unique_id": "v991406_ru",
      "url": "https://www.msdmanuals.com/ru/professional/%D0%B3%D0%B5%D0%BC%D0%B0%D1%82%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F/%D0%B0%D0%BC%D0%B8%D0%BB%D0%BE%D0%B8%D0%B4%D0%B..."
    }
  ],
  "count": 18,
  "edition": "professional",
  "locale": "ru",
  "observed_at_ms": 1798442943706,
  "section_id": "{75BD1A09-EC72-4352-90F2-A250E0040B01}",
  "total": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chapters[].item_id` | The Sitecore item GUID assigned to the chapter, enclosed in curly braces. |
| `chapters[].unique_id` | The localized unique identifier string for the chapter. |
| `chapters[].title` | The display name of the chapter in the requested locale. |
| `chapters[].path` | The internal relative URL path for the chapter. |
| `chapters[].url` | The fully qualified web URL pointing to the chapter page. |
| `chapters[].topic_count` | The integer count of topics contained within the chapter. |
| `chapters[].section.item_id` | The GUID of the parent section to which this chapter belongs. |
| `chapters[].section.title` | The localized title of the parent section. |
| `total` | The total number of chapter records returned in the response array. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The section_id parameter accepts GUID strings with or without surrounding curly braces in any case, which can be retrieved from [msdmanuals/list-sections](list-sections.md).
- When section_id is omitted, the API returns the complete chapter inventory for the edition and locale (typically around 430 chapters) in a single request without pagination.
- The response returns an empty chapters array and a count of 0 if no chapters match the given section GUID or edition parameters.
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/list-chapters.json`](../../../catalog/models/msdmanuals/list-chapters.json) · Store page: https://www.sandbase.ai/model/msdmanuals/list-chapters
