# US Department of Justice API List Press Releases API: pricing, parameters and code examples

`justice/list-press-releases` · data API · US Department of Justice API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-department-of-justice-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justice%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving DOJ press releases, enforcement announcements, indictments, settlements, or filtering them by title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justice%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justice%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justice/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justice/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justice/list-press-releases", {});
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
	result, err := c.Run(ctx, "justice/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justice/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page number (default 0).  |
| `sort` | string |  | Field to sort results by (default: date).  |
| `limit` | number |  | Results per page (pagesize, default 20, max 50).  |
| `title` | string |  | Optional title substring filter (parameters[title]).  |
| `direction` | string |  | Sort direction: DESC (newest first, default) or ASC.  |
| `continuation` | string |  | Opaque page cursor returned by a previous call.  |

## Details

This API retrieves official press releases, enforcement actions, and announcements published by the United States Department of Justice. Users can query entries with optional filters for title keywords, page offset, result limits, and sort criteria.

### Use cases

- Monitor newly filed federal indictments and plea agreements across US Attorney Offices.
- Track enforcement actions and civil settlements involving specific corporate or individual fraud cases.
- Index DOJ environmental, antitrust, or national security announcements by topic.
- Archive historical press statements published by specific DOJ components such as the FBI or DEA.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justice/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor returned by a previous call. |
| `direction` | string | No | Sort direction: DESC (newest first, default) or ASC. |
| `limit` | number | No | Results per page (pagesize, default 20, max 50). |
| `page` | number | No | Zero-based page number (default 0). |
| `sort` | string | No | Field to sort results by (default: date). |
| `title` | string | No | Optional title substring filter (parameters[title]). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "1",
  "items": [
    {
      "body": "Gainesville, Florida – Lizbeth Martinez Rodriguez, 27, has been indicted in federal court for one count of conspiracy to commit wire fraud and one count of u...",
      "changed_at": "2026-12-28T09:20:23-05:00",
      "components": [
        "Federal Bureau of Investigation (FBI)"
      ],
      "created_at": "2026-12-28T08:50:33-05:00",
      "number": null,
      "published_epoch": 1798459200,
      "teaser": "Gainesville, Florida – Lizbeth Martinez Rodriguez, 27, has been indicted in federal court for one count of conspiracy to commit wire fraud and one count of u...",
      "title": "Texas Woman Faces Federal Charges For Wire Fraud Conspiracy and Unlicensed Money Transmitting",
      "topics": [
        "Fraud"
      ],
      "url": "https://www.justice.gov/usao-ndfl/pr/texas-woman-faces-federal-charges-wire-fraud-conspiracy-and-unlicensed-money",
      "uuid": "7cf57571-b8af-49b3-b329-5e2c018d0238"
    }
  ],
  "limit": 20,
  "page": 0,
  "source_url": "https://www.justice.gov/api/v1/press_releases.json?pagesize=20&page=0&sort=date&direction=DESC",
  "total_count": 278255
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque token or page identifier used to fetch the subsequent set of records. |
| `items[].title` | The headline of the press release. |
| `items[].body` | The full text or extended excerpt of the press release announcement. |
| `items[].components[]` | The DOJ agencies, divisions, or US Attorney Offices associated with the release. |
| `items[].topics[]` | Categorical tags assigned to the release, such as Fraud or Drug Trafficking. |
| `items[].published_epoch` | The publication date and time represented as a Unix epoch timestamp in seconds. |
| `items[].url` | The canonical URL to the original press release on justice.gov. |
| `total_count` | The total number of press releases matching the query criteria. |

### Notes

- Pagination is handled via zero-based indexing using the 'page' parameter or through the opaque 'continuation' string.
- Results per page are controlled by 'limit', which defaults to 20 and supports up to 50 items.
- Results default to sorting by 'date' in 'DESC' order (newest first).
- To search informal departmental updates and commentary instead of official statements, see [justice/list-blog-entries](list-blog-entries.md).
- Data comes from US Department of Justice API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justice/list-press-releases.json`](../../../catalog/models/justice/list-press-releases.json) · Store page: https://www.sandbase.ai/model/justice/list-press-releases
