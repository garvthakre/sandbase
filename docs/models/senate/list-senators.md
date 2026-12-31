# US Senate Current Senators API: pricing, parameters and code examples

`senate/list-senators` · data API · US Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=senate%2Flist-senators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up current US Senators, their party, state, Senate class, bioguide ID, office address, phone, contact form, and website.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=senate%2Flist-senators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=senate%2Flist-senators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "senate/list-senators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('senate/list-senators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("senate/list-senators", {});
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
	result, err := c.Run(ctx, "senate/list-senators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/senate/list-senators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `party` | string |  | Optional party affiliation filter (D, R, or I).  |
| `query` | string |  | Optional case-insensitive keyword filter matching senator name, state, or bioguide ID.  |
| `state` | string |  | Optional 2-letter US state postal code (e.g. MD, CA, TX, NY).  |

## Details

This API returns a roster of current United States Senators alongside their contact details, office locations, party affiliations, and Bioguide IDs. All request parameters are optional, allowing users to retrieve all senators or filter results by state, political party, or search keywords.

### Use cases

- Populating constituent service directories with official Capitol Hill office addresses, phone numbers, and contact forms.
- Mapping senator names to unique Bioguide IDs to link external legislative records and datasets.
- Displaying congressional delegation rosters filtered by two-letter state abbreviations.
- Grouping sitting senators by party affiliation or Senate election class for political research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/senate/list-senators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `party` | string | No | Optional party affiliation filter (D, R, or I). |
| `query` | string | No | Optional case-insensitive keyword filter matching senator name, state, or bioguide ID. |
| `state` | string | No | Optional 2-letter US state postal code (e.g. MD, CA, TX, NY). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "party": null,
  "query": null,
  "senators": [
    {
      "address": "374 Russell Senate Office Building Washington DC 20510",
      "bioguide_id": "A000382",
      "contact_url": "https://www.alsobrooks.senate.gov/contact/",
      "first_name": "Angela D.",
      "last_name": "Alsobrooks",
      "member_full": "Alsobrooks (D-MD)",
      "party": "D",
      "phone": "(202) 224-4524",
      "senate_class": "Class I",
      "state": "MD",
      "website": "https://alsobrooks.senate.gov/"
    }
  ],
  "source_url": "https://www.senate.gov/general/contact_information/senators_cfm.xml",
  "state": null,
  "total_matches": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_matches` | Total count of senators matching the supplied filter criteria. |
| `senators[].bioguide_id` | Unique alphanumeric identifier assigned by the Biographical Directory of the United States Congress. |
| `senators[].member_full` | Full display name formatted with the senator's last name, party code, and state. |
| `senators[].party` | Single-letter political party code, such as D for Democrat or R for Republican. |
| `senators[].state` | Two-letter US postal code for the senator's state. |
| `senators[].senate_class` | Electoral class designation indicating the senator's six-year term cycle. |
| `senators[].address` | Physical room and building address of the senator's Washington, D.C. office. |
| `senators[].phone` | Official Washington, D.C. office telephone number. |
| `senators[].contact_url` | Web address of the senator's official online contact form. |
| `senators[].website` | URL of the senator's official senate.gov homepage. |

### Notes

- The state filter requires a standard two-letter postal code (for example, MD, CA, or TX).
- Passing an empty request body returns all 100 current senators.
- To analyze legislative activity for retrieved members, use [senate/list-roll-call-votes](list-roll-call-votes.md) and [senate/get-roll-call-vote](get-roll-call-vote.md).
- Data comes from US Senate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/senate/list-senators.json`](../../../catalog/models/senate/list-senators.json) · Store page: https://www.sandbase.ai/model/senate/list-senators
