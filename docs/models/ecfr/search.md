# eCFR (Code of Federal Regulations) Search API: pricing, parameters and code examples

`ecfr/search` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which CFR sections mention a term, optionally as the CFR stood on a past date (date) or restricted to one agency (agency_slugs from agencies).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/search", "query": "aviation"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/search', {'query': 'aviation'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/search", {
  "query": "aviation"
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
	result, err := c.Run(ctx, "ecfr/search", sandbase.Params{
		"query": "aviation",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Only content in force on this date (YYYY-MM-DD); the as-of selector. Omit for the current CFR. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 1-based page; eCFR cannot paginate past 10,000 results.  |
| `order` | string |  | Order.  |
| `query` | string | yes | Search terms; eCFR searches headings and full text.  |
| `per_page` | number |  | Per page.  |
| `agency_slugs` | array |  | Agency slugs from agencies; results currently associated with any of them.  |
| `last_modified_after` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `last_modified_before` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `last_modified_on_or_after` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `last_modified_on_or_before` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

The eCFR Search API performs full-text searches across Code of Federal Regulations headings and body text. It requires a query string and supports optional filters for specific historical dates, issuing agencies, and last-modified ranges. Each call returns matching sections or appendices alongside their structural hierarchy, match snippets, effective dates, and direct links to ecfr.gov.

### Use cases

- Locate specific CFR sections and parts that contain a defined regulatory term or phrase.
- Inspect which federal regulations were in effect on a specific past date by passing the date parameter.
- Restrict regulatory keyword searches to rules managed by specific agencies using agency slugs.
- Find section identifiers and hierarchy paths to fetch full regulatory text via the [ecfr/section](section.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "aviation"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_slugs` | array<string> | No | Agency slugs from agencies; results currently associated with any of them. |
| `date` | string | No | Only content in force on this date (YYYY-MM-DD); the as-of selector. Omit for the current CFR. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `last_modified_after` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `last_modified_before` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `last_modified_on_or_after` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `last_modified_on_or_before` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `order` | string | No | Order. |
| `page` | number | No | 1-based page; eCFR cannot paginate past 10,000 results. |
| `per_page` | number | No | Per page. |
| `query` | string | Yes | Search terms; eCFR searches headings and full text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": null,
  "description": "Changes to sections matching 'aviation'",
  "max_score": 31.110735,
  "observed_at_ms": 1798436878525,
  "order": "relevance",
  "page": 1,
  "per_page": 20,
  "query": "aviation",
  "results": [
    {
      "change_types": [],
      "ends_on": null,
      "excerpt": "the Convention on International Civil Aviation, Aircraft Accident and Incident Investigation…accidents involving international civil aviation. (2) Annex 13 p...",
      "heading": "International aviation investigations.",
      "headings": {
        "appendix": null,
        "chapter": "National Transportation Safety Board",
        "part": "Investigation Procedures",
        "section": "International aviation investigations.",
        "subchapter": null,
        "subject_group": null,
        "subpart": "Aviation Investigations",
        "subtitle": "Other Regulations Relating to Transportation",
        "title": "Transportation"
      },
      "hierarchy": {
        "appendix": null,
        "chapter": "VIII",
        "part": "831",
        "section": "831.22",
        "subchapter": null,
        "subject_group": null,
        "subpart": "B",
        "subtitle": "B",
        "title": "49"
      },
      "hierarchy_headings": {
        "appendix": null,
        "chapter": "Chapter VIII",
        "part": "Part 831",
        "section": "§ 831.22",
        "subchapter": null,
        "subject_group": null,
        "subpart": "Subpart B",
        "subtitle": "Subtitle B",
        "title": "Title 49"
      },
      "label": "§ 831.22",
      "removed": false,
      "reserved": false,
      "score": 31.110735,
      "starts_on": "2017-07-31",
      "structure_index": 71077,
      "type": "Section",
      "url": "https://www.ecfr.gov/current/title-49/section-831.22"
    }
  ],
  "source_url": "https://www.ecfr.gov/api/search/v1/results?query=aviation&order=relevance&per_page=20&page=1",
  "total_count": 10000,
  "total_pages": 500
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of matching regulatory items found across all pages. |
| `results[].label` | The formal section or unit identifier, such as § 831.22. |
| `results[].heading` | The plain-text title or heading of the matching regulatory item. |
| `results[].excerpt` | A short snippet of the section's body text showing the query term in context. |
| `results[].hierarchy` | An object containing internal numerical and roman keys for every level of the regulation, including title, subtitle, chapter, and part. |
| `results[].headings` | An object detailing the full textual names of each parent structural level from title down to part. |
| `results[].starts_on` | The ISO 8601 date (YYYY-MM-DD) on which this specific version of the regulatory text took effect. |
| `results[].ends_on` | The ISO 8601 date (YYYY-MM-DD) on which this version stopped being in effect, or null if currently active. |
| `results[].url` | The direct web URL to view the regulation on ecfr.gov. |

### Notes

- Date parameters such as date, last_modified_after, and last_modified_before must follow the YYYY-MM-DD format.
- Pagination uses 1-based page numbers and per_page limits, but the API cannot paginate past 10,000 total results.
- You can retrieve valid agency identifiers to pass into agency_slugs by querying the [ecfr/agencies](agencies.md) API.
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/search.json`](../../../catalog/models/ecfr/search.json) · Store page: https://www.sandbase.ai/model/ecfr/search
