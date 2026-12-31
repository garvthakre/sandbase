# JobMedley Japan Occupation Directory API: pricing, parameters and code examples

`job-medley/list-occupations` · data API · JobMedley Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobmedley-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=job-medley%2Flist-occupations#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List JobMedley healthcare and welfare occupations, slugs, and current job counts. Filter roles by Japanese keyword query and limit results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Flist-occupations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=job-medley%2Flist-occupations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "job-medley/list-occupations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('job-medley/list-occupations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("job-medley/list-occupations", {});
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
	result, err := c.Run(ctx, "job-medley/list-occupations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/job-medley/list-occupations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum occupations to return (default 100).  |
| `query` | string |  | Optional case-insensitive substring filter matched against occupation slug or Japanese name (e.g. 'ans', '看護', '医師').  |

## Details

This API returns healthcare, medical, dental, welfare, childcare, and beauty occupation categories available on JobMedley, including their slugs, Japanese titles, and current job counts. It accepts an optional substring filter and a result limit. You can use the returned slugs to target specific professions in search queries.

### Use cases

- Find valid occupation slugs like 'dr' or 'ans' to configure downstream job search parameters.
- Track macro-level job opening volumes across different Japanese healthcare and welfare roles.
- Search for specific medical or nursing roles using Japanese keyword queries.
- Populate dynamic occupation selection menus and filter lists in recruitment dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/job-medley/list-occupations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum occupations to return (default 100). |
| `query` | string | No | Optional case-insensitive substring filter matched against occupation slug or Japanese name (e.g. 'ans', '看護', '医師'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "job_count": 792,
      "name": "医師",
      "slug": "dr",
      "url": "https://job-medley.com/dr/"
    }
  ],
  "returned": 61,
  "total_matched": 61,
  "url": "https://job-medley.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of occupation category objects matching the request criteria. |
| `items[].job_count` | Current number of active job listings available for this occupation. |
| `items[].name` | Official Japanese name of the occupation category. |
| `items[].slug` | Short unique identifier for the occupation, used in URLs and search filters. |
| `items[].url` | Full URL to the occupation's category page on JobMedley. |
| `returned` | Number of occupation records returned in this response. |
| `total_matched` | Total number of occupations matching the query filter. |
| `url` | Source page URL from which the occupation directory was gathered. |

### Notes

- The `query` parameter performs a case-insensitive substring match against both the category slug and its Japanese name.
- The `limit` parameter defaults to 100 if not specified.
- Use the values in `slug` as occupation filters when calling [job-medley/search-jobs](search-jobs.md).
- Data comes from JobMedley Japan and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/job-medley/list-occupations.json`](../../../catalog/models/job-medley/list-occupations.json) · Store page: https://www.sandbase.ai/model/job-medley/list-occupations
