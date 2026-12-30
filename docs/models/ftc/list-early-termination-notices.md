# Federal Trade Commission List Early Termination Notices API: pricing, parameters and code examples

`ftc/list-early-termination-notices` · data API · Federal Trade Commission · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-trade-commission.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ftc%2Flist-early-termination-notices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring HSR antitrust merger clearance early termination notices published by the FTC.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-early-termination-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-early-termination-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ftc/list-early-termination-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ftc/list-early-termination-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ftc/list-early-termination-notices", {});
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
	result, err := c.Run(ctx, "ftc/list-early-termination-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ftc/list-early-termination-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum notices per page (default 20, max 100).  |
| `query` | string |  | Optional substring filter on notice title, party name, or summary.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `continuation` | string |  | Opaque pagination token from a previous response.  |

## Details

This API retrieves Hart-Scott-Rodino (HSR) merger early termination notices published by the Federal Trade Commission (FTC). It returns notice titles, transaction identifiers, publication dates, and summary snippets for granted terminations. Requests accept optional parameters for substring search filtering and pagination.

### Use cases

- Tracking antitrust merger clearances granted to specific acquiring or acquired entities.
- Monitoring daily or weekly FTC early termination activity for M&A deal intelligence.
- Alerting legal and compliance teams when an HSR waiting period is terminated early.
- Archiving historical merger transaction clearance records published by the FTC.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ftc/list-early-termination-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque pagination token from a previous response. |
| `limit` | number | No | Maximum notices per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional substring filter on notice title, party name, or summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "HSR Early Termination Notices",
  "items": [
    {
      "guid": "340504 at https://www.ftc.gov",
      "notice_id": "20270063",
      "published_at": "Tue, 22 Dec 2026 14:13:17 +0000",
      "summary": "20270063: TransDigm Group Incorporated; Woodward, Inc. Date December 21, 2026 bjames@ftc.gov December 22, 2026 | 9:13AM Transaction Number 20270063 Acquiring...",
      "title": "20270063: TransDigm Group Incorporated; Woodward, Inc.",
      "url": "https://www.ftc.gov/legal-library/browse/early-termination-notices/20270063"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://www.ftc.gov/feeds/hsr-early-termination-notices.xml",
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The title of the FTC notification feed, such as 'HSR Early Termination Notices'. |
| `items[].guid` | A unique identifier string assigned to the feed item. |
| `items[].notice_id` | The FTC transaction or notice identifier number for the merger filing. |
| `items[].published_at` | The publication date and time of the notice formatted as an RFC 2822 timestamp. |
| `items[].summary` | A text summary of the notice detailing the transaction number, involved parties, and FTC timestamps. |
| `items[].title` | The notice title, typically containing the transaction ID and names of the involved parties. |
| `items[].url` | The direct URL to the notice details page on the FTC website. |
| `limit` | The maximum number of items returned in the response page. |
| `offset` | The zero-based index offset applied to the current result page. |
| `total` | The total count of notices matching the query criteria. |

### Notes

- Results can be paginated using either offset and limit (default 20, maximum 100) or an opaque continuation token.
- The query parameter performs a case-insensitive substring search across the notice title, party names, and summary text.
- For broader FTC announcements and regulatory actions, refer to [ftc/list-press-releases](list-press-releases.md).
- Data comes from Federal Trade Commission and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ftc/list-early-termination-notices.json`](../../../catalog/models/ftc/list-early-termination-notices.json) · Store page: https://www.sandbase.ai/model/ftc/list-early-termination-notices
