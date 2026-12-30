# CVE Program CVE Services Recent Changes API: pricing, parameters and code examples

`cve/recent-changes` · data API · CVE Program CVE Services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cve-program-cve-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cve%2Frecent-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the CVEs published or changed recently (today, the last 24 hours, October 19 to 23), not one known id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cve%2Frecent-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cve%2Frecent-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cve/recent-changes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cve/recent-changes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cve/recent-changes", {});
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
	result, err := c.Run(ctx, "cve/recent-changes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cve/recent-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Last UTC day, inclusive; at most 7 days after from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | First UTC day, YYYY-MM-DD, within the last 30 days. Give with to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `hours` | number |  | Window ending now, in hours. Default 24. Mutually exclusive with from/to.  |
| `limit` | number |  | Rows per page, default 100.  |
| `change` | string |  | all (default), new (newly published) or updated.  |
| `cursor` | string |  | next_cursor from a previous page; it keeps that page's window.  |

## Details

This API returns CVEs that were newly published or updated in the official CVE List across a designated time window. You can query either a recent hourly interval up to 168 hours or a date range of up to 7 UTC days within the last 30 days. Optional parameters allow filtering by change type and paging through results.

### Use cases

- Monitor newly published vulnerabilities added to the CVE List over the last 24 hours.
- Detect updates made to existing CVE entries across a specific UTC calendar week.
- Track incoming CVE releases before they are processed or scored by the NVD.
- Collect direct links to newly modified cvelistV5 raw record JSON files for automated ingestion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cve/recent-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `change` | string | No | all (default), new (newly published) or updated. |
| `cursor` | string | No | next_cursor from a previous page; it keeps that page's window. |
| `from` | string | No | First UTC day, YYYY-MM-DD, within the last 30 days. Give with to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hours` | number | No | Window ending now, in hours. Default 24. Mutually exclusive with from/to. |
| `limit` | number | No | Rows per page, default 100. |
| `to` | string | No | Last UTC day, inclusive; at most 7 days after from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "changes": [
    {
      "change": "updated",
      "cve_id": "CVE-2026-50386",
      "cve_org_url": "https://www.cve.org/CVERecord?id=CVE-2026-50386",
      "date_updated": "2026-12-28T15:50:23.545Z",
      "record_url": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/50xxx/CVE-2026-50386.json"
    }
  ],
  "complete": true,
  "covered_from": "2026-12-27T16:18:25.956Z",
  "log_newest": "2026-12-28T15:50:24.488Z",
  "next_cursor": "100.1798388887254.1798475287254",
  "notice": "Copyright © 1999-2026, The MITRE Corporation. CVE is a trademark and the CVE logo is a registered trademark of The MITRE Corporation. CVE Usage: MITRE hereby...",
  "observed_at_ms": 1798475287398,
  "source_url": "https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/deltaLog.json",
  "total": 1288,
  "window": {
    "change": "all",
    "from": "2026-12-27T16:28:07.254Z",
    "to": "2026-12-28T16:28:07.254Z"
  },
  "windows_scanned": 130
}
```

### Response fields

| Field | Meaning |
|---|---|
| `changes[]` | Array of CVE records that were added or modified during the queried time window. |
| `changes[].change` | The type of event recorded for the entry, either 'new' or 'updated'. |
| `changes[].cve_id` | The standard CVE identifier assigned to the vulnerability, such as 'CVE-2026-50386'. |
| `changes[].cve_org_url` | Direct URL to view the vulnerability entry on the official CVE website. |
| `changes[].date_updated` | ISO 8601 timestamp recording when this change was published to the CVE List. |
| `changes[].record_url` | Direct URL to the raw JSON record of the CVE in the official cvelistV5 repository. |
| `next_cursor` | Opaque pagination token to pass into the cursor parameter to fetch the next page of results. |
| `total` | Total number of CVE changes found across the entire selected time window. |
| `window.from` | ISO 8601 timestamp marking the start of the evaluated time window. |
| `window.to` | ISO 8601 timestamp marking the end of the evaluated time window. |

### Notes

- Use the 'hours' parameter for rolling windows up to 168 hours (defaults to 24), or use 'from' and 'to' (YYYY-MM-DD) for fixed ranges of up to 7 days within the past 30 days.
- The 'hours' parameter is mutually exclusive with the 'from' and 'to' parameters.
- Pass the 'next_cursor' value into 'cursor' on subsequent calls to retain the original query window and navigate pages.
- To retrieve the full details of an identified vulnerability, pass its identifier to [cve/cve-record](cve-record.md).
- Data comes from CVE Program CVE Services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cve/recent-changes.json`](../../../catalog/models/cve/recent-changes.json) · Store page: https://www.sandbase.ai/model/cve/recent-changes
