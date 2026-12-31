# GOV.UK Organisation Directory API: pricing, parameters and code examples

`gov-uk/list-organisations` · data API · GOV.UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-uk%2Flist-organisations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find an organisation's slug for search's organisation filter, or to see which body superseded a closed one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Flist-organisations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-uk%2Flist-organisations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-uk/list-organisations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-uk/list-organisations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-uk/list-organisations", {});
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
	result, err := c.Run(ctx, "gov-uk/list-organisations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-uk/list-organisations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Page number (next_cursor from an earlier call); default 1. Pattern: ^[1-9][0-9]{0,4}$.  |

## Details

This API lists all ministerial departments, agencies, public bodies, and courts on GOV.UK, including both active and closed entities. Each item returns official names, unique slugs, status flags, and links to parent, child, or successor organisations. Requests accept an optional pagination cursor to browse through the directory.

### Use cases

- Look up an organisation slug to use as a filter when querying gov-uk/search.
- Identify which replacement department superseded a closed government agency.
- Map reporting hierarchies between parent ministries and their subordinate public bodies.
- Track changes to public body operational statuses and official department names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-uk/list-organisations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Page number (next_cursor from an earlier call); default 1. Pattern: ^[1-9][0-9]{0,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "licence": "Open Government Licence v3.0 (most GOV.UK content; a page names any exception): https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "next_cursor": "2",
  "observed_at_ms": 1798437481249,
  "organisations": [
    {
      "acronym": null,
      "child_slugs": [],
      "closed_status": "changed_name",
      "content_id": "4dfe21ee-acfa-4fc1-9513-cc764e814205",
      "format": "Other",
      "parent_slugs": [],
      "slug": "academy-for-justice-commissioning",
      "status": "closed",
      "superseding_slugs": [
        "academy-for-social-justice-commissioning"
      ],
      "title": "Academy for Justice Commissioning",
      "updated_at": "2025-07-30T14:24:11Z",
      "url": "https://www.gov.uk/government/organisations/academy-for-justice-commissioning"
    }
  ],
  "page": 1,
  "pages": 64,
  "source_url": "https://www.gov.uk/api/organisations?page=1",
  "total": 1274
}
```

### Response fields

| Field | Meaning |
|---|---|
| `organisations[].slug` | The unique, URL-safe identifier for the organisation on GOV.UK. |
| `organisations[].title` | The full official name of the organisation. |
| `organisations[].status` | The operational state of the organisation, such as "live" or "closed". |
| `organisations[].closed_status` | The reason or categorization for closure (e.g., "changed_name"), or null if active. |
| `organisations[].parent_slugs[]` | Slugs of the parent organisations that oversee or house this body. |
| `organisations[].superseding_slugs[]` | Slugs of newer organisations that took over the responsibilities of a closed body. |
| `organisations[].content_id` | The GOV.UK UUID representing the organisation document. |
| `organisations[].updated_at` | The timestamp when the record was last modified, formatted as an ISO 8601 string. |
| `next_cursor` | The string value to supply in the cursor parameter for the next page of results. |
| `total` | The total count of organisations available across all pages. |

### Notes

- Pass the value from `next_cursor` into the `cursor` parameter to request the subsequent page.
- Each page contains up to 20 organisation records.
- Slugs retrieved from `organisations[].slug` can be used to scope queries in [gov-uk/search](search.md).
- Data comes from GOV.UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-uk/list-organisations.json`](../../../catalog/models/gov-uk/list-organisations.json) · Store page: https://www.sandbase.ai/model/gov-uk/list-organisations
