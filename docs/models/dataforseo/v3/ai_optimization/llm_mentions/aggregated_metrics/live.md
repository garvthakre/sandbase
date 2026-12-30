# DataForSEO LLM Mentions Aggregated Metrics API: pricing, parameters and code examples

`dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Faggregated_metrics%2Flive#inspect)

**Price:** variable (reference: $0.101) · **Modes:** sync

Retrieve aggregate citation counts, estimated AI search volumes, and cited domain breakdowns for targeted brands and keywords across AI platforms.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.101**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Faggregated_metrics%2Flive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Faggregated_metrics%2Flive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live", "target": [{"keyword": "sandbase"}]}'
```

**Python** ([sdk/python](../../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live', {'target': [{'keyword': 'sandbase'}]})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live", {
  "target": [
    {
      "keyword": "sandbase"
    }
  ]
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live", sandbase.Params{
		"target": []any{map[string]any{
			"keyword": "sandbase",
		}},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `target` | array | yes | array of objects containing target entities required field you can specify up to 10 entities (objects) in the target field one target entity can contain either one domain or one keyword and related parametersexamples:…  |
| `platform` | string |  | target platform optional field possible values: chat_gpt, google default value: google Note: the data returned depends on the selected platform Note #2:chat_gpt data is available for the United States and English only  |
| `language_code` | string |  | search language code optional field if you use this field, you don't need to specify language_name; you can receive the list of available languages of the search engine with their language_code_by making a separate…  |
| `language_name` | string |  | full name of search language optional field if you use this field, you don't need to specify language_code; if you don't specify this field, the language_code with en value will be used by default; you can receive the…  |
| `location_code` | integer |  | search location code optional field if you use this field, you don't need to specify location_name you can receive the list of available locations of the search engine with their location_code by making a separate…  |
| `location_name` | string |  | full name of search location optional field if you use this field, you don't need to specify location_code if you don't specify this field, the location_code with 2840 value will be used by default; you can receive the…  |
| `internal_list_limit` | integer |  | maximum number of elements within internal arrays optional field you can use this field to limit the number of elements within the following arrays: sources_domain search_results_domain minimum value: 1 maximum value:…  |
| `initial_dataset_filters` | array |  | array of filter expressions applied before aggregation optional field you can use this array to filter expressions applied to the raw mentions database before aggregation to limit the rows contributing to the…  |

## Details

This endpoint returns summary statistics on how often specified entities appear in assistant answers, broken down by categories, source domains, and search result domains. Requests require a target array of domain or keyword objects. Optional parameters allow filtering by platform, geographic location, and language.

### Use cases

- Measure overall visibility and citation frequency for a domain across AI assistant responses.
- Identify competitor domains that appear most frequently in source references for specific topics.
- Evaluate total AI search volume linked to specific brand entities across categories.
- Compare the presence of target keywords across supported platforms such as ChatGPT and Google.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": [{"keyword": "sandbase"}], "platform": "chat_gpt", "location_code": 2840, "language_code": "en"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `initial_dataset_filters` | array<string> | No | array of filter expressions applied before aggregation optional field you can use this array to filter expressions applied to the raw mentions database before aggregation to limit the rows contributing to the result;you can add several filters at once (8 filters maximum) you should set a logical operator and, or between the conditions the following operators are supported: =, , in, not_in, like, not_like, ilike, not_ilike, match, not_match you can use the % operator with like and not_like to match any string of zero or more characters example: ["ai_search_volume",">","1000"]the full list of possible filters is available here. learn more about the initial dataset filters in this help center article. |
| `internal_list_limit` | integer | No | maximum number of elements within internal arrays optional field you can use this field to limit the number of elements within the following arrays: sources_domain search_results_domain minimum value: 1 maximum value: 20 default value: 10 |
| `language_code` | string | No | search language code optional field if you use this field, you don't need to specify language_name; you can receive the list of available languages of the search engine with their language_code_by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages default value: en Note: chat_gpt data is available for en onlyn |
| `language_name` | string | No | full name of search language optional field if you use this field, you don't need to specify language_code; if you don't specify this field, the language_code with en value will be used by default; you can receive the list of available languages of the search engine with their language_name by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages Note: chat_gpt data is available for English only |
| `location_code` | integer | No | search location code optional field if you use this field, you don't need to specify location_name you can receive the list of available locations of the search engine with their location_code by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages default value: 2840 Note: chat_gpt data is available for 2840 only |
| `location_name` | string | No | full name of search location optional field if you use this field, you don't need to specify location_code if you don't specify this field, the location_code with 2840 value will be used by default; you can receive the list of available locations of the search engine with their location_name by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages Note: chat_gpt data is available for United States only |
| `platform` | string | No | target platform optional field possible values: chat_gpt, google default value: google Note: the data returned depends on the selected platform Note #2:chat_gpt data is available for the United States and English only |
| `target` | array<object> | Yes | array of objects containing target entities required field you can specify up to 10 entities (objects) in the target field one target entity can contain either one domain or one keyword and related parametersexamples: target array with a domain entity [{"domain": "en.wikipedia.org", "search_filter": "exclude"}] target array with a keyword entity [{"keyword": "bmw", "search_scope": ["question"], "match_type ": "partial_match"}] target array with multiple entities [{"domain": "en.wikipedia.org", "search_filter": "exclude"}, {"keyword": "bmw", "match_type ": "partial_match", "search_scope": ["answer"]}] |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "items": null,
    "total": {
      "brand_entities_category": [
        {
          "ai_search_volume": 793,
          "impressions": null,
          "key": "software",
          "mentions": 17,
          "type": "group_element"
        }
      ],
      "brand_entities_title": [
        {
          "ai_search_volume": 79,
          "impressions": null,
          "key": "SandBase",
          "mentions": 4,
          "type": "group_element"
        }
      ],
      "language": [
        {
          "ai_search_volume": 1019,
          "impressions": null,
          "key": "en",
          "mentions": 25,
          "type": "group_element"
        }
      ],
      "location": [
        {
          "ai_search_volume": 1019,
          "impressions": null,
          "key": "2840",
          "mentions": 25,
          "type": "group_element"
        }
      ],
      "platform": [
        {
          "ai_search_volume": 1019,
          "impressions": null,
          "key": "chat_gpt",
          "mentions": 25,
          "type": "group_element"
        }
      ],
      "search_results_domain": [
        {
          "ai_search_volume": 995,
          "impressions": null,
          "key": "www.sandbase.ai",
          "mentions": 24,
          "type": "group_element"
        }
      ],
      "sources_domain": [
        {
          "ai_search_volume": 995,
          "impressions": null,
          "key": "www.sandbase.ai",
          "mentions": 24,
          "type": "group_element"
        }
      ]
    }
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].total.brand_entities_category[].key` | Category assigned to the identified entity, such as software or company. |
| `[].total.brand_entities_category[].mentions` | Count of times entities in this category appeared across answers. |
| `[].total.brand_entities_category[].ai_search_volume` | Estimated total search volume for queries that produced mentions in this category. |
| `[].total.brand_entities_title[].key` | Name of the detected brand entity. |
| `[].total.search_results_domain[].key` | Domain cited in search engine results used by the assistant. |
| `[].total.search_results_domain[].mentions` | Total appearances of the domain in assistant search result citations. |
| `[].total.sources_domain[].key` | Domain referenced as an informational source in the output. |
| `[].total.platform[].key` | Name of the queried platform, such as chat_gpt or google. |

### Notes

- The target field must be an array of objects formatted as {"domain": "..."} or {"keyword": "..."}; plain string values cause request errors.
- For the chat_gpt platform, queries only support language_code 'en' and location_code 2840 (United States).
- Up to 8 initial dataset filters can be applied to narrow the contributing records prior to aggregation.
- The internal_list_limit parameter controls the maximum count of returned entries in domain arrays, accepting values from 1 to 20.

### Pricing

Billed at the cost DataForSEO reports for the call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live.json`](../../../../../../../catalog/models/dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/ai_optimization/llm_mentions/aggregated_metrics/live
