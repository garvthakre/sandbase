# FCC ECFS Filings API: pricing, parameters and code examples

`fcc/ecfs-filings` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fecfs-filings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for anything filed in an FCC docket: comments, ex parte notices, orders.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/ecfs-filings", "docket": "17-108"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/ecfs-filings', {'docket': '17-108'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/ecfs-filings", {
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
	result, err := c.Run(ctx, "fcc/ecfs-filings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/fcc/ecfs-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `filer` | string |  | Filer name, matched by the API's `filers.name` field, e.g. `Verizon`.  |
| `limit` | number |  | Filings per page (the ECFS UI uses 25).  |
| `query` | string |  | Free text searched across the filing (Lucene syntax is passed through).  |
| `docket` | string |  | Docket / proceeding name, e.g. `17-108` or `RM-11862`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$.  |
| `offset` | number |  | Offset of the first filing; pass `next_offset` from the previous page.  |
| `date_to` | string |  | Latest `date_disseminated` (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string |  | Earliest `date_disseminated` (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `actions_only` | boolean |  | Only Commission or bureau actions (`is_action:1`).  |

## Details

Searches FCC Electronic Comment Filing System (ECFS) filings, returning matching public comments, orders, and official notices across proceedings. Queries can be filtered by docket identifier, filer name, free-text keywords, dissemination date range, or restricted exclusively to official Commission and bureau actions.

### Use cases

- Track newly submitted public comments and ex parte notices within a specific regulatory docket like 17-108.
- Monitor official FCC Commission and bureau actions published within a defined date range.
- Retrieve filings submitted by a particular organization or corporate entity across all proceedings.
- Locate specific submission IDs to inspect detailed document metadata using related FCC endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/ecfs-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket": "17-108"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `actions_only` | boolean | No | Only Commission or bureau actions (`is_action:1`). |
| `date_from` | string | No | Earliest `date_disseminated` (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Latest `date_disseminated` (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `docket` | string | No | Docket / proceeding name, e.g. `17-108` or `RM-11862`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$. |
| `filer` | string | No | Filer name, matched by the API's `filers.name` field, e.g. `Verizon`. |
| `limit` | number | No | Filings per page (the ECFS UI uses 25). |
| `offset` | number | No | Offset of the first filing; pass `next_offset` from the previous page. |
| `query` | string | No | Free text searched across the filing (Lucene syntax is passed through). |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filings": [
    {
      "authors": [],
      "bureaus": [],
      "da_number": null,
      "date_disseminated": "2026-12-11T16:00:27.575Z",
      "date_received": "2026-12-11T01:51:57.483Z",
      "date_submission": "2026-12-11T01:51:57.483Z",
      "documents": [],
      "express_comment": true,
      "filers": [
        "JUAN DAVILA CAMARILLO"
      ],
      "filing_status": "DISSEMINATED",
      "id_submission": "26110087018",
      "is_action": false,
      "lawfirms": [],
      "proceedings": [
        {
          "bureau_code": "WC",
          "bureau_name": "Wireline Competition Bureau",
          "description": "Restoring Internet Freedom",
          "name": "17-108"
        }
      ],
      "submission_type": "COMMENT",
      "text": null,
      "url": "https://www.fcc.gov/ecfs/search/search-filings/filing/26110087018",
      "viewing_status": "Unrestricted"
    }
  ],
  "limit": 10,
  "lucene_query": "(proceedings.name:(\"17-108\"))",
  "next_offset": 10,
  "observed_at_ms": 1798476795771,
  "offset": 0,
  "query_url": "https://ecfsapi.fcc.gov/filings?q=%28proceedings.name%3A%28%2217-108%22%29%29&limit=10&offset=0&sort=date_disseminated%2CDESC",
  "total": 23982075
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filings` | List of filing objects matching the search criteria. |
| `filings[].id_submission` | Unique string identifier for the filing submission. |
| `filings[].date_disseminated` | ISO 8601 UTC timestamp when the filing was processed and publicly disseminated. |
| `filings[].filers[]` | Name of an individual or entity that submitted the filing. |
| `filings[].proceedings[].name` | Identifier of the docket or proceeding, such as 17-108. |
| `filings[].is_action` | Boolean flag indicating whether the submission is an official Commission or bureau action. |
| `filings[].url` | Direct URL to view the filing on the public FCC ECFS website. |
| `next_offset` | Integer offset value to pass into subsequent requests for the next page of results, or null on the last page. |
| `total` | Total number of matching filings across all pages, or null when not returned. |

### Notes

- Date filters `date_from` and `date_to` accept calendar dates formatted as YYYY-MM-DD.
- Pagination is handled using `limit` and `offset`; pass `next_offset` into the next request until it returns null.
- Filings can be further investigated by passing `filings[].id_submission` into [fcc/ecfs-filing](ecfs-filing.md), while proceeding details can be fetched using [fcc/ecfs-proceeding](ecfs-proceeding.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/ecfs-filings.json`](../../../catalog/models/fcc/ecfs-filings.json) · Store page: https://www.sandbase.ai/model/fcc/ecfs-filings
