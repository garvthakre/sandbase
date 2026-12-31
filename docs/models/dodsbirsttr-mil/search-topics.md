# DoD SBIR/STTR topics Keyword Search API: pricing, parameters and code examples

`dodsbirsttr-mil/search-topics` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Fsearch-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find topics and their deadlines; take topic_id into get_topic or get_topic_questions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fsearch-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fsearch-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/search-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/search-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/search-topics", {});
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/search-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/search-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page; default 0. Resume with the returned next_page.  |
| `size` | number |  | Rows per page, 1-100; default 25.  |
| `sort` | string |  | Order of results; default topic_code_asc.  |
| `query` | string |  | Free text matched against topic number, title and keywords (e.g. `hypersonic`, `N241-032`). Omit or null for no text filter.  |
| `statuses` | array |  | Topic release statuses to include. Default: open and pre_release for the default cycle scope; all three when cycle_names or all_cycles is given.  |
| `all_cycles` | boolean |  | Search every solicitation cycle since 1983 (about 33,000 topics). Cannot be combined with cycle_names.  |
| `components` | array |  | Component ids from list_filter_values (ARMY, NAVY, USAF, DARPA, MDA, ...). The site applies this filter loosely (rows of other components can appear; a `component_filter_not_strict` warning says how many); filter on…  |
| `cycle_names` | array |  | Solicitation cycle names from list_solicitations (e.g. DOD_SBIR_2024_P1_C1). Default `openTopics`, the site's alias for the cycles currently open or in pre-release. Cannot be combined with all_cycles.  |
| `focus_area_ids` | array |  | Focus area (modernization priority) ids from list_filter_values.  |
| `release_numbers` | array |  | Restrict to these release numbers within the selected cycles.  |
| `technology_area_ids` | array |  | Technology area ids from list_filter_values.  |

## Details

This endpoint searches DoD SBIR and STTR topics and returns list-level metadata including dates, solicitation details, evaluation phases, and document links. It accepts optional filters such as keywords, defense components, solicitation cycles, technology areas, and status designations. By default, it retrieves currently open and pre-release topics without returning full descriptive texts.

### Use cases

- Identify open or upcoming DoD research topics matching a specific technical keyword like hypersonics.
- Track submission deadlines, pre-release periods, and Q&A closing dates for Army or Navy solicitations.
- Collect `topic_id` values to fetch complete proposal descriptions and requirements in subsequent requests.
- Monitor newly published solicitation topics across specific technology focus area IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/search-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `all_cycles` | boolean | No | Search every solicitation cycle since 1983 (about 33,000 topics). Cannot be combined with cycle_names. |
| `components` | array<string> | No | Component ids from list_filter_values (ARMY, NAVY, USAF, DARPA, MDA, ...). The site applies this filter loosely (rows of other components can appear; a `component_filter_not_strict` warning says how many); filter on each row's `component` when exactness matters. |
| `cycle_names` | array<string> | No | Solicitation cycle names from list_solicitations (e.g. DOD_SBIR_2024_P1_C1). Default `openTopics`, the site's alias for the cycles currently open or in pre-release. Cannot be combined with all_cycles. |
| `focus_area_ids` | array<number> | No | Focus area (modernization priority) ids from list_filter_values. |
| `page` | number | No | 0-based page; default 0. Resume with the returned next_page. |
| `query` | string | No | Free text matched against topic number, title and keywords (e.g. `hypersonic`, `N241-032`). Omit or null for no text filter. |
| `release_numbers` | array<number> | No | Restrict to these release numbers within the selected cycles. |
| `size` | number | No | Rows per page, 1-100; default 25. |
| `sort` | string | No | Order of results; default topic_code_asc. |
| `statuses` | array<string> | No | Topic release statuses to include. Default: open and pre_release for the default cycle scope; all three when cycle_names or all_cycles is given. |
| `technology_area_ids` | array<number> | No | Technology area ids from list_filter_values. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "filters": {
    "components": [],
    "cycle_names": [
      "openTopics"
    ],
    "focus_area_ids": [],
    "release_numbers": [],
    "sort": "topic_code_asc",
    "statuses": [
      "open"
    ],
    "technology_area_ids": []
  },
  "next_page": 1,
  "observed_at_ms": 1798473523114,
  "page": 0,
  "query": null,
  "size": 25,
  "source_url": "https://www.dodsbirsttr.mil/topics/api/public/topics/search?searchParam=%7B%22component%22%3Anull%2C%22components%22%3Anull%2C%22modernizationPriorities%22%3...",
  "topics": [
    {
      "close_date": "2027-03-31T16:00:00Z",
      "cmmc_level": "Level 1",
      "command": "ASA(ALT)",
      "component": "ARMY",
      "cycle_name": "DOD_SBIR_2026_P1_CBX",
      "instruction_documents": [
        {
          "file_name": "ARMY_SBIR_26BX_R3_v2.pdf",
          "type": "COMPONENT_FINAL_DOCUMENT_UPLOAD",
          "updated_at": "2026-10-29T14:47:28Z",
          "upload_id": 1886667,
          "version": 2
        }
      ],
      "open_date": "2027-03-02T13:00:00Z",
      "phases": [
        {
          "label": "D2PII",
          "phase": "D2"
        }
      ],
      "pre_release_end": "2027-03-02T13:00:00Z",
      "pre_release_start": "2026-06-03T12:00:00Z",
      "program": "SBIR",
      "qa_end": "2026-12-09T17:00:00Z",
      "qa_open": false,
      "qa_start": "2026-06-03T12:00:00Z",
      "qa_status": "NOT_STARTED",
      "question_count": 4,
      "release_number": 3,
      "solicitation_number": "26.BX",
      "solicitation_title": "DoW SBIR 2026 CSO",
      "source_url": "https://www.dodsbirsttr.mil/topics/api/public/topics/16b78fc07a594cf3829915cd1efddf7c_86521/details",
      "status": "Pre-Release",
      "title": "xTech|Kinetic Reach Competition",
      "topic_code": "ARM26BX03-DP007",
      "topic_id": "16b78fc07a594cf3829915cd1efddf7c_86521"
    }
  ],
  "total": 134
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of topics matching the applied search filters. |
| `next_page` | The zero-based index for the next page of results, or null if on the final page. |
| `topics[].topic_id` | Unique string identifier for the topic, used for single-topic lookups. |
| `topics[].topic_code` | Official alphanumeric DoD topic code (e.g., ARM26BX03-DP007). |
| `topics[].title` | The title of the SBIR or STTR topic. |
| `topics[].component` | The defense branch or defense agency sponsoring the topic, such as ARMY or NAVY. |
| `topics[].status` | Current release state of the topic, such as Pre-Release or Open. |
| `topics[].close_date` | Proposal submission deadline formatted as an ISO 8601 UTC timestamp. |
| `topics[].instruction_documents[].upload_id` | Numeric ID associated with the specific downloadable instruction document. |
| `topics[].phases[].label` | The program phase designation allowed under this topic, such as I, II, or D2PII. |

### Notes

- Pagination is 0-based via `page` and configured with `size` (ranging from 1 to 100 results per page, defaulting to 25).
- Filter IDs for `components`, `focus_area_ids`, and `technology_area_ids` can be retrieved via [dodsbirsttr-mil/list-filter-values](list-filter-values.md).
- The `components` filter is loosely matched by the source platform; verify the `component` field on each returned topic row if strict separation is required.
- Full topic bodies and requirement descriptions are not returned here; use the extracted `topic_id` with [dodsbirsttr-mil/get-topic](get-topic.md) to view complete descriptions.
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/search-topics.json`](../../../catalog/models/dodsbirsttr-mil/search-topics.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/search-topics
