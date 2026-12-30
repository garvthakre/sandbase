# Colorado Secretary of State Filings API: pricing, parameters and code examples

`sos-state-co-us/filings` · data API · Colorado Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/colorado-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sos-state-co-us%2Ffilings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need due dates, filed documents or the event timeline for an entity_id from `search` or `entity`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Ffilings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sos-state-co-us%2Ffilings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sos-state-co-us/filings", "entity_id": "20201707433"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sos-state-co-us/filings', {'entity_id': '20201707433'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sos-state-co-us/filings", {
  "entity_id": "20201707433"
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
	result, err := c.Run(ctx, "sos-state-co-us/filings", sandbase.Params{
		"entity_id": "20201707433",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sos-state-co-us/filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based history page (about 20 rows per page, oldest first).  |
| `entity_id` | string | yes | 11-digit Colorado SOS ID number. Pattern: ^[0-9]{11}$.  |

## Details

This API retrieves the historical filing timeline and public document links for a Colorado business entity. It requires an 11-digit Colorado Secretary of State entity ID, with an optional page number. Responses include filing events, effective timestamps, direct PDF document links, and parsed periodic report due dates.

### Use cases

- Downloading official PDF copies of corporate documents such as formation statements and amendments.
- Tracking periodic report deadlines to verify ongoing corporate compliance.
- Constructing an entity's chronological history of filings and administrative actions.
- Validating filing numbers and effective dates during corporate due diligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sos-state-co-us/filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "20201707433"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | string | Yes | 11-digit Colorado SOS ID number. Pattern: ^[0-9]{11}$. |
| `page` | number | No | 1-based history page (about 20 rows per page, oldest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "entity_id": "20201707433",
  "filings": [
    {
      "comment": null,
      "date_filed": "2020-08-18",
      "date_posted": "2020-08-18",
      "document_id": "20201707433",
      "document_url": "https://www.sos.state.co.us/biz/ViewImage.do?masterFileId=20201707433&fileId=20201707433",
      "effective_at": "2020-08-18T13:51",
      "event": "Statement of Foreign Entity Authority",
      "periodic_report_due": null
    }
  ],
  "latest_periodic_report_due": "2026-10-31",
  "name": "Palantir Technologies Inc.",
  "observed_at_ms": 1798473473682,
  "page": 1,
  "pages": 1,
  "source_url": "https://www.sos.state.co.us/biz/BusinessEntityHistory.do?quitButtonDestination=BusinessEntityDetail&pi1=1&nameTyp=ENT&masterFileId=20201707433&entityId2=2020...",
  "total": 17
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filings[].event` | The title or action type of the filing, such as a report or authority statement. |
| `filings[].effective_at` | The ISO 8601 date and time when the filing legally took effect. |
| `filings[].document_url` | Direct URL to view or download the filed PDF document, or null if no document was generated. |
| `filings[].comment` | Raw explanatory text associated with the filing row, such as notice of an upcoming periodic report deadline. |
| `filings[].periodic_report_due` | The periodic report deadline parsed from the comment field, in YYYY-MM-DD format. |
| `latest_periodic_report_due` | The latest periodic report due date listed on the current page, formatted as YYYY-MM-DD. |
| `total` | The total count of historical filing events recorded for this entity. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the filing data was retrieved. |

### Notes

- The `entity_id` must be an 11-digit string matching pattern `^[0-9]{11}$`, which can be retrieved via [sos-state-co-us/search](search.md) or [sos-state-co-us/entity](entity.md).
- Results return approximately 20 rows per page in chronological order starting from oldest; increment the 1-based `page` parameter to view subsequent entries.
- Filing records do not include officer or director lists; filed PDFs name only the person causing delivery of the document.
- Data comes from Colorado Secretary of State and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sos-state-co-us/filings.json`](../../../catalog/models/sos-state-co-us/filings.json) · Store page: https://www.sandbase.ai/model/sos-state-co-us/filings
