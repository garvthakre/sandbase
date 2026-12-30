# eCFR (Code of Federal Regulations) Agencies API: pricing, parameters and code examples

`ecfr/agencies` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fagencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find an agency's slug for search's agency_slugs filter, or to see which CFR chapters an agency owns.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fagencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fagencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/agencies", {});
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
	result, err := c.Run(ctx, "ecfr/agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against name, short_name, display_name and slug of parents and children. A parent whose children match is kept with only the matching children.  |

## Details

This API returns a directory of United States federal agencies and sub-agencies alongside the Code of Federal Regulations (CFR) titles, chapters, and parts they administer. It accepts an optional search query string to filter agencies by name, acronym, or slug. When called without parameters, it returns the complete index of parent and child agencies.

### Use cases

- Look up agency slugs to filter regulatory query results in search endpoints.
- Map specific federal agencies to the CFR titles and chapters they have authority over.
- Display a complete hierarchical tree of federal departments and their subordinate agencies.
- Retrieve direct web links to agency regulation landing pages on ecfr.gov.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring matched against name, short_name, display_name and slug of parents and children. A parent whose children match is kept with only the matching children. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "cfr_references": [
        {
          "cfr_reference": "1 CFR Chapter III",
          "chapter": "III",
          "part": null,
          "subchapter": null,
          "subtitle": null,
          "title": 1,
          "url": "https://www.ecfr.gov/current/title-1/chapter-III"
        }
      ],
      "children": [],
      "display_name": "Administrative Conference of the United States",
      "name": "Administrative Conference of the United States",
      "short_name": "ACUS",
      "slug": "administrative-conference-of-the-united-states",
      "sortable_name": "Administrative Conference of the United States",
      "url": "https://www.ecfr.gov/agencies/administrative-conference-of-the-united-states"
    }
  ],
  "count": 153,
  "observed_at_ms": 1798436879600,
  "query": null,
  "source_url": "https://www.ecfr.gov/api/admin/v1/agencies.json",
  "total_count": 153
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[].name` | The standard official name of the federal agency. |
| `agencies[].short_name` | The common acronym or abbreviated name for the agency, such as ACUS or SIGAR. |
| `agencies[].slug` | The URL-safe string identifier representing the agency. |
| `agencies[].cfr_references[].cfr_reference` | The formatted text reference specifying the CFR title and chapter or part, such as '1 CFR Chapter III'. |
| `agencies[].cfr_references[].title` | The integer number of the CFR title governed by the agency. |
| `agencies[].cfr_references[].chapter` | The Roman numeral string indicating the chapter assigned to the agency within the title. |
| `count` | The number of top-level agency records returned in the response array. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the agency dataset was fetched. |

### Notes

- Agency slugs returned by this endpoint can be used to filter document results in [ecfr/search](search.md).
- The `query` parameter matches substrings against the agency name, short name, display name, and slug in a case-insensitive manner.
- If a query matches a child agency, the parent agency is included in the output with only the matching child records.
- The API does not paginate results; sending an empty body returns the full directory of parent agencies and their children in one payload.
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/agencies.json`](../../../catalog/models/ecfr/agencies.json) · Store page: https://www.sandbase.ai/model/ecfr/agencies
