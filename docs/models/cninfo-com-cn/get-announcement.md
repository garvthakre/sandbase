# Cninfo Announcement Details API: pricing, parameters and code examples

`cninfo-com-cn/get-announcement` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fget-announcement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an announcement_id from list_announcements or search_announcements and need the canonical document URL and its metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-announcement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-announcement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/get-announcement", "announcement_id": "1225114741"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/get-announcement', {'announcement_id': '1225114741'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/get-announcement", {
  "announcement_id": "1225114741"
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
	result, err := c.Run(ctx, "cninfo-com-cn/get-announcement", sandbase.Params{
		"announcement_id": "1225114741",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/get-announcement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `announcement_id` | string | yes | Pattern: ^[0-9]{6,14}$.  |
| `announcement_date` | string |  | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

The Cninfo Get Announcement API returns document metadata and download URLs for a specific disclosure by its announcement ID. It requires an announcement_id and optionally accepts an announcement_date to locate the record. Note that this endpoint returns the direct PDF link and filing attributes, not the extracted textual contents or tables of the document.

### Use cases

- Retrieve the direct PDF download link for a disclosure discovered via search endpoints.
- Verify the official publication timestamp and file size of a target company announcement.
- Collect web detail links to direct end-users to the official disclosure page on Cninfo.
- Check filing categorization codes and stock metadata for a specific bulletin ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/get-announcement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"announcement_id": "1225114741"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `announcement_date` | string | No | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `announcement_id` | string | Yes | Pattern: ^[0-9]{6,14}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adjunct_url": "finalpage/2026-04-17/1225114741.PDF",
  "announcement_date": "2026-04-17",
  "announcement_id": "1225114741",
  "announcement_time_ms": 1776355200000,
  "announcement_type": "01010503||010113||010301",
  "bulletin_status": null,
  "column_id": "250401||251302",
  "column_identify": "qw",
  "detail_url": "https://www.cninfo.com.cn/new/disclosure/detail?stockCode=600519&announcementId=1225114741&orgId=gssh0600519&announcementTime=2026-04-17",
  "file_size_kb": 1058,
  "file_type": "PDF",
  "file_url": "https://static.cninfo.com.cn/finalpage/2026-04-17/1225114741.PDF",
  "important": false,
  "observed_at_ms": 1798474747067,
  "org_id": "gssh0600519",
  "page_column": null,
  "pdf_url": "https://static.cninfo.com.cn/finalpage/2026-04-17/1225114741.PDF",
  "sec_code": "600519",
  "sec_name": "贵州茅台",
  "source_url": "https://www.cninfo.com.cn/new/announcement/bulletin_detail?announceId=1225114741&flag=false&announceTime=",
  "storage_time_ms": 1776351737000,
  "title": "贵州茅台2025年年度报告"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcement_id` | Unique numeric disclosure identifier matching the request parameter. |
| `title` | Official headline or title of the published announcement in Chinese. |
| `sec_code` | Stock ticker code of the filing company, such as 600519. |
| `sec_name` | Registered name of the security issuing the announcement. |
| `pdf_url` | Direct HTTPS URL to download the original announcement document in PDF format. |
| `announcement_date` | Publication date in YYYY-MM-DD format. |
| `announcement_time_ms` | Publication timestamp expressed in Unix epoch milliseconds. |
| `file_size_kb` | Size of the attached PDF document measured in kilobytes. |
| `detail_url` | Cninfo web portal URL for viewing the disclosure bulletin in a web browser. |
| `announcement_type` | Pipe-separated string of category codes classifying the announcement type. |

### Notes

- Obtain valid announcement IDs using [cninfo-com-cn/list-announcements](list-announcements.md) or [cninfo-com-cn/search-announcements](search-announcements.md).
- The announcement_id must be a string containing 6 to 14 digits, and announcement_date must follow the YYYY-MM-DD format.
- Querying an unknown or invalid announcement_id results in a not_found error response.
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/get-announcement.json`](../../../catalog/models/cninfo-com-cn/get-announcement.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/get-announcement
