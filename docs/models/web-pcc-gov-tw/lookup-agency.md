# Taiwan Government e-Procurement Lookup Agency API: pricing, parameters and code examples

`web-pcc-gov-tw/lookup-agency` · data API · Taiwan Government e-Procurement · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-government-e-procurement.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-pcc-gov-tw%2Flookup-agency#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the org_id for search_tenders / search_awards when you know an agency's name, or to list the subordinate units of a parent code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Flookup-agency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-pcc-gov-tw%2Flookup-agency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-pcc-gov-tw/lookup-agency", "keyword": "新北市立聯合醫院"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-pcc-gov-tw/lookup-agency', {'keyword': '新北市立聯合醫院'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-pcc-gov-tw/lookup-agency", {
  "keyword": "新北市立聯合醫院"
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
	result, err := c.Run(ctx, "web-pcc-gov-tw/lookup-agency", sandbase.Params{
		"keyword": "新北市立聯合醫院",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-pcc-gov-tw/lookup-agency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Agency name or code keyword, e.g. 台灣電力 or 3.13.31.  |

## Details

This API searches Taiwan government procuring agencies using a name or agency code keyword. It returns matching organization names, unique agency IDs, direct links to agency notices, and flags indicating if subordinate units exist. The endpoint requires a single search string as input.

### Use cases

- Find an agency's standard org_id using its Chinese name to query tender or award records.
- Verify whether a parent government agency contains subordinate administrative departments.
- Look up the official agency name corresponding to an existing organization code.
- Retrieve direct web links to an agency's active tender notices and award announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-pcc-gov-tw/lookup-agency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "新北市立聯合醫院"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Agency name or code keyword, e.g. 台灣電力 or 3.13.31. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "awards_url": "https://web.pcc.gov.tw/prkms/tender/common/orgName/toAtm?orgId=3.82.14.1&orgName=新北市立聯合醫院",
      "has_children": false,
      "org_id": "3.82.14.1",
      "org_name": "新北市立聯合醫院",
      "tenders_url": "https://web.pcc.gov.tw/prkms/tender/common/orgName/toTpam?orgId=3.82.14.1&orgName=新北市立聯合醫院"
    }
  ],
  "keyword": "新北市立聯合醫院",
  "observed_at_ms": 1798442854657,
  "source": {
    "data_through": "2026-12-28",
    "kind": "mirror",
    "name": "pcc-api.openfun.app, g0v mirror of 政府電子採購網",
    "terms": "Mirror of web.pcc.gov.tw; reuse follows the site's 著作權聲明 (cite 政府電子採購網 as the source)",
    "url": "https://pcc-api.openfun.app/api/unit"
  },
  "source_url": "https://pcc-api.openfun.app/api/unit",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[]` | List of matching agency records found for the search query. |
| `agencies[].org_id` | Official hierarchical organization identifier code for the agency, such as '3.82.14.1'. |
| `agencies[].org_name` | Full official agency name in Traditional Chinese. |
| `agencies[].has_children` | Boolean flag indicating whether the agency has subordinate child agencies or sub-units. |
| `agencies[].tenders_url` | URL pointing to the agency's tender notices on the government procurement portal. |
| `agencies[].awards_url` | URL pointing to the agency's award notices on the government procurement portal. |
| `keyword` | The search term submitted in the query. |
| `truncated` | Boolean indicating whether the search hit the 50-row maximum result cap. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response was fetched. |

### Notes

- The `keyword` parameter accepts either an agency name (e.g., '台灣電力') or an agency code string (e.g., '3.13.31').
- Results are capped at 50 rows; check `truncated` to determine if more matches exist.
- Pass the returned `org_id` to [web-pcc-gov-tw/search-tenders](search-tenders.md) or [web-pcc-gov-tw/search-awards](search-awards.md) to filter procurement data by agency.
- Data comes from Taiwan Government e-Procurement and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-pcc-gov-tw/lookup-agency.json`](../../../catalog/models/web-pcc-gov-tw/lookup-agency.json) · Store page: https://www.sandbase.ai/model/web-pcc-gov-tw/lookup-agency
