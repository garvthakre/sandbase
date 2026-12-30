# Comeet job boards Company API: pricing, parameters and code examples

`comeet/company` · data API · Comeet job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comeet-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comeet%2Fcompany#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To confirm a Comeet board exists and inspect company metadata, open role count, and department/location facets before listing jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fcompany#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fcompany#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comeet/company", "company": "xsightlabs", "company_uid": "46.00C"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comeet/company', {'company': 'xsightlabs', 'company_uid': '46.00C'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comeet/company", {
  "company": "xsightlabs",
  "company_uid": "46.00C"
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
	result, err := c.Run(ctx, "comeet/company", sandbase.Params{
		"company": "xsightlabs",
		"company_uid": "46.00C",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comeet/company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted Comeet career board URL (https://www.comeet.com/jobs/<company>/<company_uid>). Provide either url or company + company_uid. Pattern: ^https?://.  |
| `company` | string |  | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$.  |
| `company_uid` | string |  | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$.  |

## Details

This API retrieves metadata, branding, and role distribution metrics for a company career board hosted on Comeet (Spark Hire Recruit). It requires either the full board URL or the combination of the company slug and company UID.

### Use cases

- Verify that an employer's Comeet career board is active before querying open roles.
- Retrieve official branding assets such as brand colors and company logo URLs.
- Track hiring activity and department-level headcount expansion using position counts.
- Extract company overview text and primary website domains for employer profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comeet/company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "xsightlabs", "company_uid": "46.00C"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$. |
| `company_uid` | string | No | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$. |
| `url` | string | No | Pasted Comeet career board URL (https://www.comeet.com/jobs/<company>/<company_uid>). Provide either url or company + company_uid. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://www.comeet.com/jobs/xsightlabs/46.00C",
  "brand_color": "#1ba3cc",
  "company": "xsightlabs",
  "company_picture_url": "https://comeet-euw-app.s3.amazonaws.com/1612/d90eafbfde49d9c7fec054ee0ebfcca253c866e4",
  "company_uid": "46.00C",
  "departments": [
    {
      "count": 24,
      "name": "R&D"
    }
  ],
  "description_html": "<p><b></b></p><p><span><b>Xsight Labs</b> is building the open, programmable silicon that powers cloud and AI infrastructure. Our X-Series Ethernet switches ...",
  "description_text": "Xsight Labs is building the open, programmable silicon that powers cloud and AI infrastructure. Our X-Series Ethernet switches deliver 12.8 Tbps at sub-700ns...",
  "domains": [
    "XsightLabs.com"
  ],
  "location": "Israel",
  "locations": [
    {
      "count": 17,
      "country": "IL",
      "name": "Israel, Givatayim"
    }
  ],
  "logo_url": "https://www.comeet.co/pub/xsightlabs/46.00C/logo?size=medium&last-modified=1614772033",
  "logos": {
    "medium": "https://www.comeet.co/pub/xsightlabs/46.00C/logo?size=medium&last-modified=1614772033",
    "original": "https://www.comeet.co/pub/xsightlabs/46.00C/logo?size=original&last-modified=1614772033",
    "small": "https://www.comeet.co/pub/xsightlabs/46.00C/logo?size=small&last-modified=1614772033"
  },
  "name": "Xsight Labs",
  "observed_at_ms": 1798476533774,
  "privacy_policy_url": "https://xsightlabs.com/privacy-policy",
  "source": "comeet.com",
  "source_url": "https://www.comeet.com/jobs/xsightlabs/46.00C",
  "total_positions": 32,
  "website": "www.xsightlabs.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the employer. |
| `company_uid` | The unique identifier assigned to the employer in the Comeet board URL. |
| `total_positions` | The total number of currently published open positions on the board. |
| `departments[].name` | The name of the functional department or business unit. |
| `departments[].count` | The number of active job openings associated with the specific department. |
| `locations[].country` | The two-letter ISO country code for the job location. |
| `locations[].count` | The count of open positions located in that specific geographic location. |
| `logos.medium` | URL pointing to the medium-sized version of the company logo. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the board data was retrieved. |

### Notes

- You must provide either the full career board `url` or both `company` and `company_uid`.
- To retrieve individual job postings for a verified company board, use [comeet/jobs](jobs.md) or inspect specific listings via [comeet/job](job.md).
- Data comes from Comeet job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comeet/company.json`](../../../catalog/models/comeet/company.json) · Store page: https://www.sandbase.ai/model/comeet/company
