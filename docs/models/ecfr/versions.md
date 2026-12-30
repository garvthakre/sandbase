# eCFR (Code of Federal Regulations) Versions API: pricing, parameters and code examples

`ecfr/versions` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fversions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see when a section changed and which dates to pass to section for each historical version, or to list everything amended in a part since a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fversions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fversions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/versions", "title": "2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/versions', {'title': '2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/versions", {
  "title": "2"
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
	result, err := c.Run(ctx, "ecfr/versions", sandbase.Params{
		"title": "2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `part` | string |  | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `title` | string | yes | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$.  |
| `chapter` | string |  | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `section` | string |  | Section number such as '48.105'; part is derived from it when omitted. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `subpart` | string |  | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `appendix` | string |  | Appendix.  |
| `subtitle` | string |  | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `subchapter` | string |  | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `issue_date_on` | string |  | Only versions issued on this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issue_date_gte` | string |  | Only versions issued on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issue_date_lte` | string |  | Only versions issued on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns the version history of Code of Federal Regulations (CFR) sections and appendices, detailing issue dates, amendment dates, and whether changes were substantive or removals. It requires a CFR title number and optionally accepts filters for hierarchy levels (such as part, subpart, or section) and issue date ranges.

### Use cases

- Identify exact historical issue dates to retrieve past text versions using [ecfr/section](section.md).
- Audit all sections within a specific part that were amended after a given date.
- Track when a specific regulatory section was removed or repealed.
- Monitor substantive versus non-substantive regulatory revisions across a CFR title over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appendix` | string | No | Appendix. |
| `chapter` | string | No | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `issue_date_gte` | string | No | Only versions issued on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issue_date_lte` | string | No | Only versions issued on or before this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issue_date_on` | string | No | Only versions issued on this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page` | number | No | Page. |
| `part` | string | No | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `section` | string | No | Section number such as '48.105'; part is derived from it when omitted. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `subchapter` | string | No | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `subpart` | string | No | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `subtitle` | string | No | Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `title` | string | Yes | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "appendix": null,
    "chapter": null,
    "issue_date_gte": null,
    "issue_date_lte": null,
    "issue_date_on": null,
    "part": null,
    "section": null,
    "subchapter": null,
    "subpart": null,
    "subtitle": null
  },
  "latest_amendment_date": "2026-12-18",
  "latest_issue_date": "2026-12-18",
  "observed_at_ms": 1798436886509,
  "page": 1,
  "per_page": 1000,
  "result_count": 3391,
  "source_url": "https://www.ecfr.gov/api/versioner/v1/versions/title-2.json?",
  "title": 2,
  "total_pages": 4,
  "versions": [
    {
      "amendment_date": "2016-11-28",
      "identifier": "1.100",
      "issue_date": "2016-11-28",
      "name": "§ 1.100 Content of this title.",
      "part": "1",
      "removed": false,
      "subpart": "A",
      "substantive": true,
      "title": "2",
      "type": "section",
      "url": "https://www.ecfr.gov/on/2016-11-28/title-2/section-1.100"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result_count` | Total number of version records matching the specified query filters. |
| `total_pages` | Total number of result pages available at 1,000 entries per page. |
| `versions[].identifier` | Section or appendix number identifier, such as '1.100'. |
| `versions[].name` | Full display heading of the section or appendix, including the section symbol and title text. |
| `versions[].issue_date` | Date the specific version took effect or was published, formatted as YYYY-MM-DD. |
| `versions[].amendment_date` | Date of the underlying regulatory amendment associated with this version, formatted as YYYY-MM-DD. |
| `versions[].substantive` | Boolean flag indicating whether the version change was substantive rather than an editorial or technical correction. |
| `versions[].removed` | Boolean flag indicating whether the section or appendix was removed in this version. |
| `versions[].url` | Direct URL to view this specific historical version on the eCFR website. |

### Notes

- Results are paginated at 1,000 entries per page; supply the `page` parameter to navigate across pages.
- Date filters (`issue_date_gte`, `issue_date_lte`, `issue_date_on`) require the format `YYYY-MM-DD`.
- Querying an entire title without hierarchy filters like `part` or `section` can yield thousands of records spanning multiple pages.
- Use the `issue_date` from these results to query historical regulatory text in [ecfr/section](section.md).
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/versions.json`](../../../catalog/models/ecfr/versions.json) · Store page: https://www.sandbase.ai/model/ecfr/versions
