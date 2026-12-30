# Facebook Group Search API: pricing, parameters and code examples

`facebook/group-search` · data API · Facebook · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/facebook.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fgroup-search#inspect)

**Price:** $0.028571 per call · **Modes:** sync

Search Facebook groups by keyword. Returns matching group IDs, UI layout trees, and pagination cursors.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fgroup-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fgroup-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/group-search", "keyword": "photography"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/group-search', {'keyword': 'photography'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/group-search", {
  "keyword": "photography"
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
	result, err := c.Run(ctx, "facebook/group-search", sandbase.Params{
		"keyword": "photography",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/group-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | The end_cursor from the previous response at data.data.search_query.combined_results.page_info. Omit for the first page.  |
| `keyword` | string | yes | The search term for finding Facebook groups.  |

## Details

This API returns Facebook group search results matching a query keyword. Results include internal group identifiers, native rendering template bundles, and search filter definitions. Callers provide a search keyword and an optional cursor string for paginating through additional pages.

### Use cases

- Discover community groups matching specific interest keywords.
- Collect group identifiers for ongoing social monitoring workflows.
- Identify local and public groups relevant to target topics.
- Evaluate search filter options available for group queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/group-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "photography"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | The search term for finding Facebook groups. |
| `cursor` | string | No | The end_cursor from the previous response at data.data.search_query.combined_results.page_info. Omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "search_query": {
      "cache_id": "3002932038072448863",
      "combined_results": {
        "corrected_query": null,
        "degradation_level": null,
        "edges": [
          {
            "logging_unit_id": "browse_rl:c4cf2418-a927-4c92-a068-ed3f33898c63",
            "module_role": "ENTITY_GROUPS",
            "native_template_result_ids": [
              "668669093781334"
            ],
            "native_template_split_views": [],
            "native_template_view": {
              "bloks_root_component": {
                "gql_variables": "...",
                "root_component": "..."
              },
              "data_diff_content_id": null,
              "data_diff_item_id": null,
              "logging_id": "{\"callsite\":\"{\\\"product\\\":\\\"search_results_page\\\",\\\"feature\\\":\\\"ENTITY_GROUPS\\\",\\\"oncall\\\":\\\"search_product\\\"}\",\"push_phase\":\"C3\",\"version\":1,\"request_id\":\"A...",
              "native_template_bundles": [],
              "unique_id": "aoowyb3fi8:0"
            },
            "node": null,
            "node_story": null,
            "result_decoration": null,
            "result_display_styles": [],
            "result_role": "ENTITY_GROUPS",
            "see_more_query": null,
            "story_decoration": null
          }
        ],
        "has_hcm": false,
        "has_iem_triggered": false,
        "is_cache_hit": null,
        "page_info": {
          "end_cursor": "{\"page_number\":0,\"flow_cursors_serialized\":{\"INTERNAL_DEBUG_MODULE\":\"{}\",\"SEARCH_CONTROLS_INTERCEPT\":\"{}\",\"INTEGRITY\":\"{\\\"has_more_results\\\":false,\\\"processe...",
          "has_next_page": true,
          "has_previous_page": false,
          "start_cursor": null
        },
        "speller_confidence": "NONE",
        "speller_nt_view": null
      },
      "filter_type_sets": [
        {
          "filters": [
            {
              "filter_shortcut": null,
              "main_filter": {
                "cache_id": "-248793498850818071",
                "current_value": null,
                "custom_value": "...",
                "default_option_text": "Anywhere",
                "exclude_from_filter_bar": false,
                "exclude_from_filters_dialog": false,
                "filter_icon": "BUILDING_CITY",
                "filter_set_key": null,
                "filter_values": "...",
                "handle": null,
                "id": "Z3NxZjp7IjAiOiJicm93c2VfaW5zdGFudF9maWx0ZXIiLCIxIjoia2V5d29yZHNfZ3JvdXBzKHBob3RvZ3JhcGh5KSIsIjMiOiIzMWE3MTQ5ZC01MzVmLTQ0ZWQtODA5Ny1jNzg1NTNiMjBmYzciLCJjdXN0b21fdmFsdWUiOiJCcm93c2VHcm91cHNDaXR5SW5zdGFudEZpbHRlckN1c3RvbVZhbHVlIn0=",
                "implicit_values": "...",
                "name": "filter_groups_location",
                "pill_button_type": "CHOICE",
                "search_place_holder": "Find a city",
                "tab_display_style": null,
                "text": "City"
              }
            }
          ]
        }
      ],
      "logging_unit_id": "browse_serp:5bba2ba5-a20a-45dc-aa22-862783618c46",
      "query_function": "keywords_groups(photography)"
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.search_query.query_function` | The internal search query function executed for the keyword. |
| `data.search_query.combined_results.edges[].module_role` | The categorical role of the search result item, such as ENTITY_GROUPS. |
| `data.search_query.combined_results.edges[].native_template_result_ids[]` | The unique identifiers for the groups returned in this result card. |
| `data.search_query.combined_results.edges[].native_template_view.unique_id` | Unique identifier for the native UI template component. |
| `data.search_query.combined_results.page_info.end_cursor` | Cursor token passed to subsequent requests to fetch the next page of results. |
| `data.search_query.combined_results.page_info.has_next_page` | Boolean flag indicating whether additional result pages exist. |
| `data.search_query.filter_type_sets[].filters[].main_filter.name` | Internal identifier for an available search filter, such as location or public groups. |
| `data.search_query.filter_type_sets[].filters[].main_filter.text` | User-facing label for the search filter. |

### Notes

- Supply the search term in the keyword parameter; omit cursor on the initial query.
- Pass the end_cursor string from page_info into cursor to load following pages when has_next_page is true.
- Group IDs are found inside the native_template_result_ids array of each result edge.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/group-search.json`](../../../catalog/models/facebook/group-search.json) · Store page: https://www.sandbase.ai/model/facebook/group-search
