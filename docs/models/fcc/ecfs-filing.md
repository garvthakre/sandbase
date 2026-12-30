# FCC Ecfs Filing API: pricing, parameters and code examples

`fcc/ecfs-filing` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fecfs-filing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an `id_submission` from `ecfs_filings` or an ECFS URL and want the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-filing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fecfs-filing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/ecfs-filing", "id_submission": "107113027530614"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/ecfs-filing', {'id_submission': '107113027530614'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/ecfs-filing", {
  "id_submission": "107113027530614"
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
	result, err := c.Run(ctx, "fcc/ecfs-filing", sandbase.Params{
		"id_submission": "107113027530614",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/ecfs-filing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.fcc.gov/ecfs/search/search-filings/filing/{id} or /ecfs/document/{id}/{n} URL; alternative to `id_submission`.  |
| `id_submission` | string |  | ECFS submission id, e.g. `26110071483`. Pattern: ^[0-9]{5,20}$.  |

## Details

This API retrieves complete details for a single Federal Communications Commission (FCC) Electronic Comment Filing System (ECFS) record by its submission ID or direct URL. It returns metadata including filers, authors, associated legal counsel, related regulatory proceedings, and attached document download links. It requires either an `id_submission` numeric string or an equivalent ECFS web URL.

### Use cases

- Downloading public PDF attachments associated with a specific regulatory submission.
- Mapping an individual filing to its associated FCC proceedings and managing bureaus.
- Checking whether a filing is an official agency action or an external public comment.
- Extracting metadata such as submission dates, authors, and law firms for legal tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/ecfs-filing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id_submission": "107113027530614"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id_submission` | string | No | ECFS submission id, e.g. `26110071483`. Pattern: ^[0-9]{5,20}$. |
| `url` | string | No | A pasted https://www.fcc.gov/ecfs/search/search-filings/filing/{id} or /ecfs/document/{id}/{n} URL; alternative to `id_submission`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filing": {
    "authors": [
      "Wireline Competition Bureau"
    ],
    "bureaus": [
      "Wireline Competition Bureau"
    ],
    "da_number": "DA-25-613",
    "date_disseminated": "2025-07-11T17:00:00.000Z",
    "date_received": "2025-07-11T17:00:00.000Z",
    "date_submission": "2025-07-11T17:00:00.000Z",
    "documents": [
      {
        "description": null,
        "filename": "DA-25-613A1.pdf",
        "url": "https://docs.fcc.gov/public/attachments/DA-25-613A1.pdf"
      }
    ],
    "express_comment": false,
    "filers": [
      "Wireline Competition Bureau"
    ],
    "filing_status": "DISSEMINATED",
    "id_submission": "107113027530614",
    "is_action": true,
    "lawfirms": [
      "FCC"
    ],
    "proceedings": [
      {
        "bureau_code": "GN",
        "bureau_name": "General (Multiple Bureaus)",
        "description": "In Re: Delete, Delete, Delete",
        "name": "25-133"
      }
    ],
    "submission_type": "ORDER",
    "text": null,
    "url": "https://www.fcc.gov/ecfs/search/search-filings/filing/107113027530614",
    "viewing_status": "Unrestricted"
  },
  "observed_at_ms": 1798476796991
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filing.id_submission` | Unique numeric identifier string for the ECFS filing submission. |
| `filing.submission_type` | Category of the submission, such as ORDER, COMMENT, or NOTICE. |
| `filing.da_number` | Document identifier assigned by the FCC, such as DA-25-613. |
| `filing.date_submission` | Timestamp when the filing was submitted, in ISO 8601 format. |
| `filing.documents[].filename` | File name of the attached document. |
| `filing.documents[].url` | Direct HTTPS download URL for the attached document. |
| `filing.proceedings[].name` | Docket or proceeding number associated with the filing, such as 23-320. |
| `filing.proceedings[].bureau_code` | Two-letter code representing the responsible FCC bureau, such as WC or GN. |
| `filing.express_comment` | Boolean indicating whether the submission is a short-form express public comment. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- You must provide either `id_submission` (a string of 5 to 20 digits) or a valid ECFS web `url`.
- If the submission ID does not exist, the request fails with a 400 error indicating `Failed to get filing`.
- To look up submission IDs across multiple filings, search via [fcc/ecfs-filings](ecfs-filings.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/ecfs-filing.json`](../../../catalog/models/fcc/ecfs-filing.json) · Store page: https://www.sandbase.ai/model/fcc/ecfs-filing
