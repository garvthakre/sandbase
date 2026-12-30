# Breezy HR career portals Get Position API: pricing, parameters and code examples

`breezy/get-position` · data API · Breezy HR career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/breezy-hr-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=breezy%2Fget-position#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a position id or friendly_id from list_positions or get_board, or a pasted https://<slug>.breezy.hr/p/<friendly_id> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Fget-position#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=breezy%2Fget-position#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "breezy/get-position", "position_id": "c2d5a77c7a82", "slug": "kickstart-accounting-inc"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('breezy/get-position', {'position_id': 'c2d5a77c7a82', 'slug': 'kickstart-accounting-inc'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("breezy/get-position", {
  "position_id": "c2d5a77c7a82",
  "slug": "kickstart-accounting-inc"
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
	result, err := c.Run(ctx, "breezy/get-position", sandbase.Params{
		"position_id": "c2d5a77c7a82",
		"slug": "kickstart-accounting-inc",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/breezy/get-position` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL https://<slug>.breezy.hr/p/<friendly_id>[/apply]. Exactly one of url or slug+position_id. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr/p/[^/?#]+.  |
| `slug` | string |  | The employer's Breezy slug (board subdomain). With position_id; or give url instead. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `position_id` | string |  | The position's id (a7612743257c) or friendly_id (a7612743257c-business-tax-associate) from list_positions. Pattern: ^[A-Fa-f0-9]{8,24}(-[A-Za-z0-9._~%-]*)?$.  |

## Details

Returns detailed job posting data from a Breezy HR career portal, including job descriptions, salary ranges, and application form field requirements. It accepts either a combination of the company slug and position ID or a direct posting URL.

### Use cases

- Extract full job descriptions in both plain text and HTML formats for job boards or aggregators.
- Inspect application form requirements to determine which candidate fields and documents are required, optional, or hidden.
- Retrieve compensation details such as pay period, currency, and displayed salary ranges.
- Check remote work policies and primary office locations assigned to a posting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/breezy/get-position" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"position_id": "c2d5a77c7a82", "slug": "kickstart-accounting-inc"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `position_id` | string | No | The position's id (a7612743257c) or friendly_id (a7612743257c-business-tax-associate) from list_positions. Pattern: ^[A-Fa-f0-9]{8,24}(-[A-Za-z0-9._~%-]*)?$. |
| `slug` | string | No | The employer's Breezy slug (board subdomain). With position_id; or give url instead. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted posting URL https://<slug>.breezy.hr/p/<friendly_id>[/apply]. Exactly one of url or slug+position_id. Pattern: ^https?://[A-Za-z0-9-]+\.breezy\.hr/p/[^/?#]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_form": {
    "address": "hidden",
    "cover_letter": "optional",
    "education": "optional",
    "email_address": "required",
    "headline": "optional",
    "name": "required",
    "phone_number": "optional",
    "preferred_location": "hidden",
    "profile_photo": "optional",
    "questionnaire_in_experience": true,
    "resume": "required",
    "salary": "hidden",
    "summary": "optional",
    "work_history": "optional"
  },
  "apply_url": "https://kickstart-accounting-inc.breezy.hr/p/c2d5a77c7a82-multi-client-bookkeeper-entry-level/apply",
  "candidate_type": "all",
  "category": {
    "id": "finance",
    "name": "Finance"
  },
  "company": {
    "description": null,
    "logo_url": "https://gallery-cdn.breezy.hr/0e0f8a60-246f-4b4f-a028-c886ff97063d/Kickstart final marks 2026 2.ai 6.png",
    "name": "Kickstart Accounting, Inc.",
    "slug": "kickstart-accounting-inc",
    "url": "http://www.kickstartaccountingco.com/"
  },
  "department": null,
  "description_html": "<p><strong><u>About You:</u></strong></p>\n<ul><li>You are dedicated to delivering high-quality services.</li><li>You are an ingenious problem solver and love...",
  "description_text": "About You:\n- You are dedicated to delivering high-quality services.\n- You are an ingenious problem solver and love to flex your critical thinking muscles.\n- ...",
  "employment_type": {
    "id": "fullTime",
    "name": "Full-Time"
  },
  "experience": null,
  "first_publish_date": "2026-06-29T20:57:02.767Z",
  "friendly_id": "c2d5a77c7a82-multi-client-bookkeeper-entry-level",
  "id": "c2d5a77c7a82",
  "last_publish_date": "2026-06-29T20:57:02.767Z",
  "location": {
    "city": null,
    "country_code": "US",
    "country_name": "United States",
    "id": "dcb8db04cdb2",
    "is_remote": true,
    "name": "United States",
    "primary": true,
    "remote_label": "Fully remote, no location restrictions",
    "remote_type": "remote",
    "state_code": null,
    "state_name": null,
    "street_address": null
  },
  "locations": [
    {
      "city": null,
      "country_code": "US",
      "country_name": "United States",
      "id": "dcb8db04cdb2",
      "is_remote": true,
      "name": "United States",
      "primary": true,
      "remote_label": "Fully remote, no location restrictions",
      "remote_type": "remote",
      "state_code": null,
      "state_name": null,
      "street_address": null
    }
  ],
  "observed_at_ms": 1798442091302,
  "questionnaire_version": null,
  "questions": [],
  "salary": {
    "currency_code": "USD",
    "currency_symbol": "$",
    "display": "$15 – $18 / hour",
    "period_id": "hourly",
    "period_name": "Hourly"
  },
  "slug": "kickstart-accounting-inc",
  "state": "published",
  "title": "Multi-Client Bookkeeper (Entry-Level)",
  "url": "https://kickstart-accounting-inc.breezy.hr/p/c2d5a77c7a82-multi-client-bookkeeper-entry-level"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique hexadecimal identifier for the position. |
| `friendly_id` | The URL-friendly slug containing the position ID and job title. |
| `title` | The job posting title as displayed on the portal. |
| `description_text` | The full text description of the job posting without HTML markup. |
| `location.is_remote` | A boolean indicating whether the primary position location is remote. |
| `locations[]` | An array of all physical or remote locations associated with the posting. |
| `application_form` | A map of application field names to their required status, such as 'required', 'optional', or 'hidden'. |
| `first_publish_date` | The ISO 8601 timestamp representing when the job posting was first published. |

### Notes

- Requests must provide either a single 'url' parameter or both 'slug' and 'position_id'.
- Identifiers can be acquired using [breezy/list-positions](list-positions.md) or [breezy/get-board](get-board.md).
- The 'position_id' parameter accepts both the raw hex ID and the hyphenated 'friendly_id'.
- Data comes from Breezy HR career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/breezy/get-position.json`](../../../catalog/models/breezy/get-position.json) · Store page: https://www.sandbase.ai/model/breezy/get-position
