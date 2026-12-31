# OpenReview Venue Details API: pricing, parameters and code examples

`openreview/get-venue` · data API · OpenReview · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openreview.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openreview%2Fget-venue#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a venue id from list_venues or a `venue_id` from search results into its name, dates and public-submission policy, or check which venue ids to filter search results by.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fget-venue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openreview%2Fget-venue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openreview/get-venue", "venue_id": "TMLR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openreview/get-venue', {'venue_id': 'TMLR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openreview/get-venue", {
  "venue_id": "TMLR"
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
	result, err := c.Run(ctx, "openreview/get-venue", sandbase.Params{
		"venue_id": "TMLR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openreview/get-venue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A venue page URL, https://openreview.net/group?id={venue_id}. Exactly one of `venue_id` or `url`.  |
| `venue_id` | string |  | Venue group id, e.g. `ICLR.cc/2025/Conference`, `NeurIPS.cc/2024/Conference`, `TMLR`.  |

## Details

This API retrieves metadata and configuration details for an OpenReview venue, including its official title, contact information, website, and paper submission invitation paths. It accepts either a venue group ID or a full venue page URL as input. Attributes that have not been configured by the venue administrator return as null.

### Use cases

- Resolve a venue ID from openreview/list-venues into its full title, contact email, and official website.
- Lookup the submission invitation identifier needed to track or query papers submitted to a venue.
- Inspect venue workflow configurations, such as custom names used for reviews, decisions, and reviewer roles.
- Identify status-specific sub-venue IDs to filter accepted, rejected, or withdrawn papers in openreview/search-submissions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openreview/get-venue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"venue_id": "TMLR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | A venue page URL, https://openreview.net/group?id={venue_id}. Exactly one of `venue_id` or `url`. |
| `venue_id` | string | No | Venue group id, e.g. `ICLR.cc/2025/Conference`, `NeurIPS.cc/2024/Conference`, `TMLR`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accept_decision_options": null,
  "area_chairs_name": null,
  "contact": "tmlr-editors@jmlr.org",
  "created_at_ms": 1643140323260,
  "dates": null,
  "decision_name": null,
  "desk_rejected_venue_id": null,
  "domain": "TMLR",
  "host": "TMLR",
  "id": "TMLR",
  "instructions": null,
  "location": null,
  "meta_review_name": null,
  "modified_at_ms": 1796871675485,
  "observed_at_ms": 1798442810226,
  "parent": null,
  "public_desk_rejected_submissions": null,
  "public_submissions": null,
  "public_withdrawn_submissions": null,
  "rejected_venue_id": null,
  "review_name": null,
  "reviewers_name": null,
  "source_url": "https://api2.openreview.net/groups?id=TMLR",
  "start_date": null,
  "start_date_ms": null,
  "submission_invitation": "TMLR/-/Submission",
  "submission_venue_id": null,
  "subtitle": "TMLR",
  "title": "Transactions on Machine Learning Research",
  "url": "https://openreview.net/group?id=TMLR",
  "website": "jmlr.org/tmlr",
  "withdrawn_venue_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique OpenReview group identifier for the venue. |
| `title` | Full human-readable name of the conference or journal. |
| `subtitle` | Short name or acronym associated with the venue. |
| `contact` | Primary contact email address for venue organizers or editors. |
| `website` | Official external web address for the venue. |
| `submission_invitation` | The OpenReview invitation path used for new paper submissions to this venue. |
| `created_at_ms` | Unix timestamp in milliseconds when the venue group was created. |
| `modified_at_ms` | Unix timestamp in milliseconds when the venue record was last modified. |
| `source_url` | Underlying OpenReview API URL used to retrieve this venue's group record. |

### Notes

- Provide exactly one lookup parameter: either `venue_id` (e.g., `TMLR`, `NeurIPS.cc/2024/Conference`) or `url`.
- Passing an unknown or invalid venue identifier results in a `not_found` error.
- Venues configure different levels of detail; journals such as TMLR leave conference-specific fields (such as dates, location, and review stage names) as null.
- Use IDs discovered in this response to filter submissions in [openreview/search-submissions](search-submissions.md) or list other venues with [openreview/list-venues](list-venues.md).
- Data comes from OpenReview and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openreview/get-venue.json`](../../../catalog/models/openreview/get-venue.json) · Store page: https://www.sandbase.ai/model/openreview/get-venue
