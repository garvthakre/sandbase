# State Bar of California Attorney Search Get Attorney API: pricing, parameters and code examples

`apps-calbar-ca/get-attorney` · data API · State Bar of California Attorney Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/state-bar-of-california-attorney-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-calbar-ca%2Fget-attorney#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Verify a specific California attorney's license status and discipline record once you have a bar_number from search_attorneys, a supervising_attorney_bar_number from search_provisional_lawyers, or a profile URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fget-attorney#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-calbar-ca%2Fget-attorney#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-calbar-ca/get-attorney", "bar_number": "159601"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-calbar-ca/get-attorney', {'bar_number': '159601'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-calbar-ca/get-attorney", {
  "bar_number": "159601"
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
	result, err := c.Run(ctx, "apps-calbar-ca/get-attorney", sandbase.Params{
		"bar_number": "159601",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-calbar-ca/get-attorney` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bar_number` | string | yes | State Bar number (digits, e.g. 213293) or a profile URL https://apps.calbar.ca.gov/attorney/Licensee/Detail/213293.  |

## Details

This API retrieves a licensee profile from the State Bar of California registry. It accepts a bar number or a direct registry profile URL and returns contact details, license status, educational background, discipline history, and State Bar Court cases.

### Use cases

- Verify whether a California attorney is active and eligible to practice law.
- Review formal discipline records, administrative actions, and associated State Bar Court case numbers.
- Retrieve direct links to public State Bar Court PDF documents for an attorney's proceedings.
- Collect official contact information, including address of record, phone, fax, and decoded email address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-calbar-ca/get-attorney" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bar_number": "159601"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bar_number` | string | Yes | State Bar number (digits, e.g. 213293) or a profile URL https://apps.calbar.ca.gov/attorney/Licensee/Detail/213293. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Tam Nguyen & Associates, 1091 Woodminster Dr, San Jose, CA 95121",
  "admission_date": "6/8/1992",
  "bar_number": "159601",
  "cla_sections": [],
  "consumer_alert": "This attorney is disbarred from the practice of law. As a result, the attorney is ineligible to practice law in California. The State Bar posts consumer aler...",
  "court_cases": [
    {
      "case_number": "14-O-5978",
      "description": "Stipulation",
      "document_url": "https://apps.calbar.ca.gov/courtDocs/14-O-05978-3.pdf",
      "effective_date": "3/1/2017"
    }
  ],
  "email": "lsnguyentam@gmail.com",
  "fax": "408-993-0527",
  "full_name": "Tam Nguyen",
  "history": [
    {
      "administrative_action": null,
      "case_numbers": [],
      "date": "Present",
      "discipline": null,
      "license_status": "Disbarred"
    }
  ],
  "languages_attorney": [],
  "languages_staff": [],
  "law_school": "Lincoln Law Sch of San Jose; San Jose CA",
  "license_status": "Disbarred",
  "observed_at_ms": 1798473341777,
  "phone": "408-876-8766",
  "self_reported_practice_areas": [],
  "source_url": "https://apps.calbar.ca.gov/attorney/Licensee/Detail/159601",
  "status_note": "This licensee is prohibited from practicing law in California by order of the California Supreme Court.",
  "website": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bar_number` | The official State Bar of California identifier assigned to the licensee. |
| `license_status` | Current practicing status of the attorney, such as 'Active' or 'Disbarred'. |
| `status_note` | Official registry explanation describing the implications or authority behind the current license status. |
| `consumer_alert` | Advisory text posted by the State Bar when specific discipline, disbarment, or eligibility restrictions apply. |
| `admission_date` | Date the attorney was admitted to the State Bar of California, formatted as M/D/YYYY. |
| `court_cases[].document_url` | Direct URL to official court documents in PDF format filed in State Bar Court proceedings. |
| `history[].discipline` | Disciplinary action imposed on that date, such as 'Disbarment' or 'Ordered inactive'. |
| `history[].case_numbers[]` | Array of State Bar Court case identifiers tied to a specific historical status change or disciplinary event. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the profile data was retrieved. |

### Notes

- You can provide either a numeric bar number string (e.g., '159601') or a full State Bar profile URL as the `bar_number` parameter.
- If a bar number is invalid, not found, or withheld by the registry, the lookup resolves to `not_found`.
- Bar numbers can be discovered using [apps-calbar-ca/search-attorneys](search-attorneys.md) or [apps-calbar-ca/search-provisional-lawyers](search-provisional-lawyers.md).
- Data comes from State Bar of California Attorney Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-calbar-ca/get-attorney.json`](../../../catalog/models/apps-calbar-ca/get-attorney.json) · Store page: https://www.sandbase.ai/model/apps-calbar-ca/get-attorney
