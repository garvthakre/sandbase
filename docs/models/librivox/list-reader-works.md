# LibriVox audiobooks List Reader Works API: pricing, parameters and code examples

`librivox/list-reader-works` · data API · LibriVox audiobooks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/librivox-audiobooks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=librivox%2Flist-reader-works#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Given a reader id (from get_audiobook sections[].readers[].reader_id or a https://librivox.org/reader/{id} URL) to list the projects they read, page by page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Flist-reader-works#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Flist-reader-works#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "librivox/list-reader-works", "reader_id": "5717"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('librivox/list-reader-works', {'reader_id': '5717'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("librivox/list-reader-works", {
  "reader_id": "5717"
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
	result, err := c.Run(ctx, "librivox/list-reader-works", sandbase.Params{
		"reader_id": "5717",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/librivox/list-reader-works` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Reader page URL https://librivox.org/reader/{id}. Either reader_id or url.  |
| `page` | number |  | 1-based page (default 1); pass next_page to continue.  |
| `sort` | string |  | alpha (default) or catalog_date (newest first)  |
| `reader_id` | string |  | Reader id, numeric string (e.g. 5717). Either reader_id or url. Pattern: ^[0-9]{1,9}$.  |
| `project_type` | string |  | either (default), solo or group (collaborative) projects  |

## Details

Returns a paginated list of LibriVox audiobook projects narrated by a specific reader. It requires either a numeric reader identifier or the reader's catalog profile URL. Optional parameters allow sorting by title or catalog date and filtering by solo or collaborative works.

### Use cases

- List all audiobooks narrated by a specific reader identified through [librivox/get-audiobook](get-audiobook.md).
- Filter a narrator's catalog to display only solo performance projects.
- Retrieve direct zip download links and cover art for audiobooks associated with a specific reader.
- Track newly cataloged releases for a chosen narrator by sorting works by catalog date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/librivox/list-reader-works" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reader_id": "5717"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page (default 1); pass next_page to continue. |
| `project_type` | string | No | either (default), solo or group (collaborative) projects |
| `reader_id` | string | No | Reader id, numeric string (e.g. 5717). Either reader_id or url. Pattern: ^[0-9]{1,9}$. |
| `sort` | string | No | alpha (default) or catalog_date (newest first) |
| `url` | string | No | Reader page URL https://librivox.org/reader/{id}. Either reader_id or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "next_page": 2,
  "observed_at_ms": 1798478132176,
  "page": 1,
  "project_type": "either",
  "reader_id": "5717",
  "reader_url": "https://librivox.org/reader/5717",
  "sort": "alpha",
  "source_url": "https://librivox.org/reader/get_results?primary_key=5717&search_category=reader&sub_category=&search_page=1&search_order=alpha&project_type=either",
  "total_pages": 20,
  "works": [
    {
      "author": {
        "dob": "1861",
        "dod": "1947",
        "id": "4741",
        "name": "Marshall Saunders",
        "url": "https://librivox.org/author/4741"
      },
      "cover_url": "https://archive.org/download/tilda_jane_1704_librivox/tilda_jane_1704_thumb.jpg",
      "download_size": "157MB",
      "download_url": "https://archive.org/compress/tilda_jane_1704_librivox/formats=64KBPS MP3&file=/tilda_jane_1704_librivox.zip",
      "language": "English",
      "project_type": "Collaborative",
      "result_type": null,
      "slug": "tilda-jane-by-marshall-saunders",
      "status": "Complete",
      "title": "'Tilda Jane",
      "url": "https://librivox.org/tilda-jane-by-marshall-saunders/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of audiobook works returned in the current response page. |
| `next_page` | The 1-based index of the subsequent page, or null if on the last page. |
| `total_pages` | The total number of available pagination pages for the query. |
| `works[].title` | The title of the audiobook release. |
| `works[].author.name` | The full name of the author of the recorded work. |
| `works[].project_type` | The recording format classification, indicating whether the project is Solo or Collaborative. |
| `works[].status` | The completion status of the audiobook project, such as Complete. |
| `works[].download_size` | The file size of the full audiobook zip archive, expressed with unit suffixes like MB. |
| `works[].download_url` | The direct URL to download the full audiobook recording packaged in a zip file. |
| `works[].cover_url` | The image URL for the audiobook's thumbnail cover art. |

### Notes

- You must supply either 'reader_id' (a numeric string matching '^[0-9]{1,9}$') or a full profile 'url' matching https://librivox.org/reader/{id}.
- Pagination is 1-based via the 'page' parameter; use the returned 'next_page' value to step through subsequent result sets up to 'total_pages'.
- Filter between collaborative and single-narrator books by setting 'project_type' to 'solo', 'group', or 'either'.
- Reader IDs can be obtained from the section reader listings returned by [librivox/get-audiobook](get-audiobook.md).
- Data comes from LibriVox audiobooks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/librivox/list-reader-works.json`](../../../catalog/models/librivox/list-reader-works.json) · Store page: https://www.sandbase.ai/model/librivox/list-reader-works
