# MSD Manuals List Topics API: pricing, parameters and code examples

`msdmanuals/list-topics` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Flist-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To build the full topic-name and URL inventory with section/chapter metadata (about 2,800 topics per edition and locale), or the topics of one section or chapter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Flist-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/list-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/list-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/list-topics", {});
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
	result, err := c.Run(ctx, "msdmanuals/list-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/list-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `start` | number |  | Offset of the first topic to return; pass next_start from the previous page.  |
| `locale` | string |  | Locale.  |
| `edition` | string |  | Edition.  |
| `chapter_id` | string |  | Sitecore item GUID of a chapter (item_id from list_chapters).  |
| `section_id` | string |  | Sitecore item GUID of a section (item_id from list_sections).  |

## Details

This API returns an inventory of MSD Manual topic articles for a given edition and locale, including topic titles, URLs, Sitecore GUIDs, and parent chapter and section metadata. It returns metadata only, omitting full article body text. Requests can filter results by section or chapter GUID and paginate using an offset parameter.

### Use cases

- Building a complete catalog of topic titles, paths, and URLs for an edition.
- Retrieving all articles belonging to a specific chapter using its chapter GUID.
- Mapping topic unique IDs and paths before retrieving full article bodies with other endpoints.
- Auditing article counts and categorization across sections within a specific locale.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/list-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chapter_id` | string | No | Sitecore item GUID of a chapter (item_id from list_chapters). |
| `edition` | string | No | Edition. |
| `locale` | string | No | Locale. |
| `section_id` | string | No | Sitecore item GUID of a section (item_id from list_sections). |
| `start` | number | No | Offset of the first topic to return; pass next_start from the previous page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chapter_id": null,
  "count": 500,
  "edition": "professional",
  "locale": "en",
  "next_start": 500,
  "observed_at_ms": 1798441656908,
  "section_id": null,
  "start": 0,
  "topics": [
    {
      "chapter": {
        "item_id": "{F9281468-CD77-4760-98EF-ED91723C2DD4}",
        "title": "Approach to the Cardiac Patient"
      },
      "item_id": "{77558934-7825-4151-8716-03B2ADBAA48F}",
      "path": "/professional/cardiovascular-disorders/approach-to-the-cardiac-patient/cardiac-auscultation",
      "section": {
        "item_id": "{9CCF980C-024F-4B72-93C3-891C76B1DAFC}",
        "title": "Cardiology"
      },
      "title": "Cardiac Auscultation",
      "unique_id": "v27888147",
      "url": "https://www.msdmanuals.com/professional/cardiovascular-disorders/approach-to-the-cardiac-patient/cardiac-auscultation"
    }
  ],
  "total": 2839
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of topics returned in the current response page. |
| `next_start` | Offset integer to provide in the start parameter of the next request to retrieve the subsequent page, or null if on the final page. |
| `total` | Total number of topics matching the query across all pages. |
| `topics[].title` | Display title of the topic or article. |
| `topics[].unique_id` | Unique topic identifier string, such as 'v27888147'. |
| `topics[].item_id` | Sitecore item GUID assigned to the topic. |
| `topics[].path` | Site-relative URL path of the article. |
| `topics[].url` | Full public URL to the topic on msdmanuals.com. |
| `topics[].chapter.title` | Title of the parent chapter containing the topic. |
| `topics[].section.item_id` | Sitecore item GUID of the parent section containing the topic. |

### Notes

- Results are sorted by path and paginated at up to 500 topics per response; pass the returned next_start value into start for the next page.
- To filter topics by hierarchy, pass GUIDs obtained from [msdmanuals/list-sections](list-sections.md) into section_id or from [msdmanuals/list-chapters](list-chapters.md) into chapter_id.
- This endpoint returns article index metadata only; retrieve full article body text using [msdmanuals/get-topic](get-topic.md).
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/list-topics.json`](../../../catalog/models/msdmanuals/list-topics.json) · Store page: https://www.sandbase.ai/model/msdmanuals/list-topics
