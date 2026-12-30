# FCC Ecfs Proceedings API: pricing, parameters and code examples

`fcc/ecfs-proceedings` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fecfs-proceedings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the docket number for a topic (`query`: `net neutrality`) or confirm a docket exists before `ecfs_filings` / `ecfs_proceeding`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-proceedings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-proceedings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/ecfs-proceedings", "docket": "17-108"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/ecfs-proceedings', {'docket': '17-108'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/ecfs-proceedings", {
  "docket": "17-108"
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
	result, err := c.Run(ctx, "fcc/ecfs-proceedings", sandbase.Params{
		"docket": "17-108",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/ecfs-proceedings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Free text matched against the proceeding description.  |
| `docket` | string |  | Exact docket name, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$.  |

## Details

This API searches FCC Electronic Comment Filing System (ECFS) proceedings (dockets) by docket name or keyword description. It returns matching proceedings with docket names, descriptions, managing bureau details, creation dates, and portal URLs. Requests accept an exact docket identifier, a free-text query string, and a result limit.

### Use cases

- Find an official FCC docket identifier using topic keywords such as 'net neutrality'.
- Verify whether a specific docket identifier exists prior to querying its filings.
- Identify the FCC bureau managing a specific regulatory proceeding.
- Retrieve direct FCC web portal links for public proceeding records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/ecfs-proceedings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket": "17-108"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `docket` | string | No | Exact docket name, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Free text matched against the proceeding description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798476797500,
  "proceedings": [
    {
      "bureau_code": "WC",
      "bureau_name": "Wireline Competition Bureau",
      "date_closed": "2099-12-31T23:59:59.999Z",
      "date_created": "2017-04-26T14:49:35.900Z",
      "description": "Restoring Internet Freedom",
      "name": "17-108",
      "recent_filing_count": null,
      "status": null,
      "total_filing_count": null,
      "url": "https://www.fcc.gov/ecfs/search/search-filings/results?q=(proceedings.name:(%2217-108%22))"
    }
  ],
  "query_url": "https://ecfsapi.fcc.gov/proceedings?name=17-108&limit=10",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of proceedings matching the search criteria. |
| `proceedings[]` | List of matching FCC proceeding docket records. |
| `proceedings[].name` | Docket identification string, such as '17-108'. |
| `proceedings[].description` | Title or subject description of the proceeding. |
| `proceedings[].bureau_code` | Short code identifying the responsible FCC bureau, such as 'WC'. |
| `proceedings[].bureau_name` | Full name of the FCC bureau overseeing the docket. |
| `proceedings[].date_created` | ISO 8601 UTC timestamp indicating when the proceeding was opened. |
| `proceedings[].date_closed` | ISO 8601 UTC timestamp indicating when the proceeding closed or placeholder date if still active. |
| `proceedings[].url` | Direct URL to the public search results page for the proceeding on the FCC ECFS website. |

### Notes

- When provided, the `docket` parameter must match the pattern `^[A-Za-z0-9][A-Za-z0-9-]{1,19}$`.
- If a queried docket name does not exist, the API returns an empty `proceedings` array with `total` set to 0 rather than an error response.
- Use the proceeding `name` returned here to retrieve specific public submissions with [fcc/ecfs-filings](ecfs-filings.md) or docket details with [fcc/ecfs-proceeding](ecfs-proceeding.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/ecfs-proceedings.json`](../../../catalog/models/fcc/ecfs-proceedings.json) · Store page: https://www.sandbase.ai/model/fcc/ecfs-proceedings
