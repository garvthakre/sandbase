# California Legislative Information Bill API: pricing, parameters and code examples

`leginfo-legislature-ca/bill` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fbill#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a bill_id (from bill_search or the site) and need what the bill says.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/bill", "bill_id": "202520260AB2793"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/bill', {'bill_id': '202520260AB2793'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/bill", {
  "bill_id": "202520260AB2793"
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/bill", sandbase.Params{
		"bill_id": "202520260AB2793",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/bill` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_id` | string | yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$.  |

## Details

This API retrieves the current text and legislative metadata for a specific California bill using its site bill identifier. It returns the Legislative Counsel's digest, plain-text enacting language, procedural digest keys, chapter information, version milestones, and links to official documents. To query the endpoint, supply a formatted `bill_id` representing the legislative session and measure.

### Use cases

- Extract the active statutory text and Legislative Counsel's summary for an enacted or pending California bill.
- Check key procedural requirements including vote thresholds, fiscal committee triggers, and appropriation flags.
- Retrieve the designated chapter number and publication timestamp for chaptered legislation.
- Obtain direct URLs to official bill PDFs and related legislative status or analysis tabs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/bill" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bill_id": "202520260AB2793"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bill_id` | string | Yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bill_id": "202520260AB2793",
  "chapter": "CHAPTER 409",
  "current_version_id": "20250AB279397CHP",
  "date_published": "09/21/2026 09:00 PM",
  "digest": "Existing law, the Gambling Control Act, provides for the licensure and regulation of various legalized gambling activities and establishments by the Californ...",
  "digest_keys": {
    "appropriation": "NO",
    "fiscal_committee": "NO",
    "local_program": "NO",
    "vote": "MAJORITY"
  },
  "measure": "AB-2793",
  "observed_at_ms": 1798437097015,
  "pdf_url": "https://leginfo.legislature.ca.gov/faces/billPdf.xhtml?bill_id=202520260AB2793&version=20250AB279397CHP",
  "session": "2025-2026",
  "source_url": "https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260AB2793",
  "tabs": {
    "analysis": "https://leginfo.legislature.ca.gov/faces/billAnalysisClient.xhtml?bill_id=202520260AB2793",
    "history": "https://leginfo.legislature.ca.gov/faces/billHistoryClient.xhtml?bill_id=202520260AB2793",
    "status": "https://leginfo.legislature.ca.gov/faces/billStatusClient.xhtml?bill_id=202520260AB2793",
    "votes": "https://leginfo.legislature.ca.gov/faces/billVotesClient.xhtml?bill_id=202520260AB2793"
  },
  "text": "The people of the State of California do enact as follows:\nSECTION 1. Section 19800 of the Business and Professions Code is amended to read:\n19800. This chap...",
  "title": "An act to amend Sections 19800 and 19812 of the Business and Professions Code, relating to gambling.",
  "topic": "California Gambling Control Commission.",
  "versions": [
    {
      "date": "2026-09-20",
      "stage": "Chaptered",
      "version_id": "20250AB279397CHP"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_id` | The unique site bill identifier combining the session years, measure type, and measure number. |
| `chapter` | The assigned statutory chapter designation if the bill has been enacted, or null if unchaptered. |
| `digest` | The plain-text summary of existing law and proposed statutory revisions written by the Legislative Counsel. |
| `digest_keys.vote` | The legislative vote threshold required to pass the bill, such as 'MAJORITY'. |
| `digest_keys.fiscal_committee` | A string flag indicating whether the bill must be referred to a fiscal committee ('YES' or 'NO'). |
| `text` | The complete plain-text enacting language and amended code sections for the current version of the bill. |
| `pdf_url` | The direct URL to the official PDF publication for the current version of the bill. |
| `versions[].stage` | The legislative stage reached by a specific version, such as 'Introduced', 'Enrolled', or 'Chaptered'. |
| `versions[].date` | The publication date of the specific bill version, formatted as YYYY-MM-DD. |

### Notes

- The required `bill_id` parameter follows the format of an eight-digit session year range, followed by '0', a measure code, and measure number (for example, `202520260AB2793`), which can be obtained via [leginfo-legislature-ca/bill-search](bill-search.md).
- Only the current version's text is returned in the response; historical versions are listed in `versions[]` by ID, stage, and date, but their full text is not addressable by this endpoint.
- To track legislative progress and roll call results for the same bill, use [leginfo-legislature-ca/bill-history](bill-history.md) and [leginfo-legislature-ca/bill-votes](bill-votes.md).
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/bill.json`](../../../catalog/models/leginfo-legislature-ca/bill.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/bill
