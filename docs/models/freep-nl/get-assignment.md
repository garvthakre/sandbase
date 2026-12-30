# Freep interim assignments Get Assignment API: pricing, parameters and code examples

`freep-nl/get-assignment` · data API · Freep interim assignments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freep-interim-assignments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freep-nl%2Fget-assignment#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The full description, deadline, source posting and requirements of an assignment found through list_assignments or search_assignments, or from a pasted freep.nl/opdracht URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fget-assignment#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Fget-assignment#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freep-nl/get-assignment", "slug": "project-management-officer-26"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freep-nl/get-assignment', {'slug': 'project-management-officer-26'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freep-nl/get-assignment", {
  "slug": "project-management-officer-26"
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
	result, err := c.Run(ctx, "freep-nl/get-assignment", sandbase.Params{
		"slug": "project-management-officer-26",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freep-nl/get-assignment` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An assignment page URL, `https://www.freep.nl/opdracht/<slug>` (query string and fragment ignored). Exactly one of `slug` and `url`.  |
| `slug` | string |  | Assignment slug from list_assignments / search_assignments, e.g. `ai-developer-1` (kebab-case, numeric suffix for duplicates). Exactly one of `slug` and `url`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |

## Details

This API retrieves full details for a single Dutch interim assignment using either its unique slug or its Freep opdracht URL. The returned payload includes the assignment status, organization, location, hourly rates, dates, description in both HTML and plain text, and a breakdown of all evaluation criteria.

### Use cases

- Fetch full assignment descriptions and requirements after discovering slugs via [freep-nl/search-assignments](search-assignments.md).
- Extract structured candidate criteria and evaluation weights to match profiles against job postings.
- Monitor closing dates and status updates for specific public sector or commercial contracts.
- Retrieve the original broker platform link and posting URL for automated submission workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freep-nl/get-assignment" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "project-management-officer-26"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Assignment slug from list_assignments / search_assignments, e.g. `ai-developer-1` (kebab-case, numeric suffix for duplicates). Exactly one of `slug` and `url`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `url` | string | No | An assignment page URL, `https://www.freep.nl/opdracht/<slug>` (query string and fragment ignored). Exactly one of `slug` and `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.freep.nl/v1/assignment/project-management-officer-26/",
  "closing_date": "2027-01-08T09:00:00+01:00",
  "company_logo": "https://freepapi-assets.s3.amazonaws.com/media/logos/None/Ministerie_van_Defensie.jpg",
  "company_name": "Ministerie van Defensie",
  "created_date": "2026-12-28T12:15:38.390304+01:00",
  "criteria": [
    {
      "content": "Kandidaat heeft bij voorkeur een afgeronde HBO/WO opleiding.",
      "id": 1094787,
      "skip": false,
      "type": "wish",
      "weight": null,
      "weight_number": null
    }
  ],
  "criteria_count": 7,
  "description_html": "<p>&nbsp;</p>\r\n<p><strong>Opdrachtomschrijving</strong> <br />1. Wat is de uitdaging van de inlenende partij? <br />Monitoren, vastleggen en bewaken van proj...",
  "description_text": "Opdrachtomschrijving\n1. Wat is de uitdaging van de inlenende partij?\nMonitoren, vastleggen en bewaken van projecten.\n2. Wat is de doelstelling en scope van d...",
  "deta": true,
  "end_date": "2028-10-30",
  "extension": "0",
  "hours": 32,
  "id": 108373,
  "location_name": "Nederland",
  "location_province": "Utrecht",
  "observed_at_ms": 1798476495843,
  "rate_max": "0",
  "rate_max_eur": null,
  "rate_min": "0",
  "rate_min_eur": null,
  "required_count": 2,
  "segment": "Administratief Secretarieel",
  "slug": "project-management-officer-26",
  "source_platform": "Striive",
  "source_url": "https://partner.vertage.com/inbox/all/398645",
  "start_date": "2027-03-01",
  "status": "open",
  "title": "Project management officer",
  "url": "https://www.freep.nl/opdracht/project-management-officer-26",
  "wish_count": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | Unique kebab-case identifier for the assignment, often ending with a numeric suffix. |
| `title` | Job title or role name for the assignment. |
| `company_name` | Name of the hiring organization or government department. |
| `closing_date` | Submission deadline timestamp in ISO 8601 format with timezone offset. |
| `hours` | Contracted work hours per week as an integer. |
| `criteria[].type` | Classification of the evaluation criterion, indicating whether it is mandatory (`required`) or a preference (`wish`). |
| `criteria[].content` | Full text of the qualification requirement or desired skill. |
| `rate_max_eur` | Maximum stated hourly rate converted to numeric euros, or null if unlisted. |
| `source_url` | Direct URL to the external broker platform or hiring desk posting. |
| `description_text` | Complete assignment overview and scope rendered as plain text. |

### Notes

- You must provide exactly one parameter: either `slug` or the full `url` (e.g., `https://www.freep.nl/opdracht/<slug>`).
- If the provided slug does not match an existing record, the API returns a 404 error with a `Niet gevonden.` message.
- Use [freep-nl/list-assignments](list-assignments.md) or [freep-nl/search-assignments](search-assignments.md) to find slugs before requesting full assignment details.
- Data comes from Freep interim assignments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freep-nl/get-assignment.json`](../../../catalog/models/freep-nl/get-assignment.json) · Store page: https://www.sandbase.ai/model/freep-nl/get-assignment
