# DataForSEO LLM Mentions Cross-Target Metrics API: pricing, parameters and code examples

`dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Fcross_aggregated_metrics%2Flive#inspect)

**Price:** variable (reference: $0.101) · **Modes:** sync

Compare AI model mention metrics across multiple targets in a single call. Returns aggregated mention counts, estimated search volumes, and domain citation breakdowns grouped by custom aggregation keys.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.101**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Fcross_aggregated_metrics%2Flive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fai_optimization%2Fllm_mentions%2Fcross_aggregated_metrics%2Flive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live", "targets": [{"target": [{"keyword": "nike"}], "aggregation_key": "nike"}, {"target": [{"keyword": "adidas"}], "aggregation_key": "adidas"}]}'
```

**Python** ([sdk/python](../../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live', {'targets': [{'target': [{'keyword': 'nike'}], 'aggregation_key': 'nike'}, {'target': [{'keyword': 'adidas'}], 'aggregation_key': 'adidas'}]})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live", {
  "targets": [
    {
      "target": [
        {
          "keyword": "nike"
        }
      ],
      "aggregation_key": "nike"
    },
    {
      "target": [
        {
          "keyword": "adidas"
        }
      ],
      "aggregation_key": "adidas"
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
	result, err := c.Run(ctx, "dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live", sandbase.Params{
		"targets": []any{map[string]any{
			"target": []any{map[string]any{
				"keyword": "nike",
			}},
			"aggregation_key": "nike",
		}, map[string]any{
			"target": []any{map[string]any{
				"keyword": "adidas",
			}},
			"aggregation_key": "adidas",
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

Same call via the path form: `POST /v1/api/dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `targets` | array | yes | array of objects containing target entities with aggregation keys required field you can specify up to 10, but not less than 2 target sets of parameters, each with its aggregation_key;example of a targets array with…  |
| `platform` | string |  | target platform optional field possible values: chat_gpt, google default value: google Note: the data returned depends on the selected platform Note #2:chat_gpt data is available for the United States and English only  |
| `language_code` | string |  | search language code optional field if you use this field, you don't need to specify language_name; you can receive the list of available languages of the search engine with their language_code_by making a separate…  |
| `language_name` | string |  | full name of search language optional field if you use this field, you don't need to specify language_code; if you don't specify this field, the language_code with en value will be used by default; you can receive the…  |
| `location_code` | integer |  | search location code optional field if you use this field, you don't need to specify location_name you can receive the list of available locations of the search engine with their location_code by making a separate…  |
| `location_name` | string |  | full name of search location optional field if you use this field, you don't need to specify location_code if you don't specify this field, the location_code with 2840 value will be used by default; you can receive the…  |
| `internal_list_limit` | integer |  | maximum number of elements within internal arrays optional field you can use this field to limit the number of elements within the following arrays: sources_domain search_results_domain minimum value: 1 maximum value:…  |
| `initial_dataset_filters` | array |  | array of filter expressions applied before aggregation optional field you can use this array to filter expressions applied to the raw mentions database before aggregation to limit the rows contributing to the…  |

## Details

This endpoint returns aggregated LLM mention statistics, search volume metrics, and entity distributions across multiple target sets. It requires a list of 2 to 10 targets, each defined by an aggregation key and an array of domain or keyword objects. Results include per-target breakdowns as well as combined totals across all evaluated entities.

### Use cases

- Benchmark brand mention frequency against competitor brands in AI model responses.
- Evaluate domain citation rates across different product lines within AI search outputs.
- Track category and entity distributions across distinct target keyword groups.
- Compare AI search volume and citation sources between competing websites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"targets": [{"aggregation_key": "nike", "target": [{"keyword": "nike"}]}, {"aggregation_key": "adidas", "target": [{"keyword": "adidas"}]}], "platform": "chat_gpt", "location_code": 2840, "language_code": "en"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `initial_dataset_filters` | array<string> | No | array of filter expressions applied before aggregation optional field you can use this array to filter expressions applied to the raw mentions database before aggregation to limit the rows contributing to the result;you can add several filters at once (8 filters maximum) you should set a logical operator and, or between the conditions the following operators are supported: =, , in, not_in, like, not_like, ilike, not_ilike, match, not_match you can use the % operator with like and not_like to match any string of zero or more characters example: ["ai_search_volume",">","1000"]the full list of possible filters is available here. learn more about the initial dataset filters in this help center article. |
| `internal_list_limit` | integer | No | maximum number of elements within internal arrays optional field you can use this field to limit the number of elements within the following arrays: sources_domain search_results_domain minimum value: 1 maximum value: 10 default value: 5 |
| `language_code` | string | No | search language code optional field if you use this field, you don't need to specify language_name; you can receive the list of available languages of the search engine with their language_code_by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages default value: en Note: chat_gpt data is available for en onlyn |
| `language_name` | string | No | full name of search language optional field if you use this field, you don't need to specify language_code; if you don't specify this field, the language_code with en value will be used by default; you can receive the list of available languages of the search engine with their language_name by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages Note: chat_gpt data is available for English only |
| `location_code` | integer | No | search location code optional field if you use this field, you don't need to specify location_name you can receive the list of available locations of the search engine with their location_code by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages default value: 2840 Note: chat_gpt data is available for 2840 only |
| `location_name` | string | No | full name of search location optional field if you use this field, you don't need to specify location_code if you don't specify this field, the location_code with 2840 value will be used by default; you can receive the list of available locations of the search engine with their location_name by making a separate request to the https://api.dataforseo.com/v3/ai_optimization/llm_mentions/locations_and_languages Note: chat_gpt data is available for United States only |
| `platform` | string | No | target platform optional field possible values: chat_gpt, google default value: google Note: the data returned depends on the selected platform Note #2:chat_gpt data is available for the United States and English only |
| `targets` | array<object> | Yes | array of objects containing target entities with aggregation keys required field you can specify up to 10, but not less than 2 target sets of parameters, each with its aggregation_key;example of a targets array with multiple entities: [{"aggregation_key":"bmw","target":[{"domain":"en.wikipedia.org","search_filter":"exclude"},{"keyword":"m5","match_type":"partial_match","search_scope":["answer"]}]},{"aggregation_key":"mercedes","target":[{"domain":"www.mercedes-benz.com","search_filter":"exclude"},{"keyword":"GLC","match_type":"word_match"}]}] |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "items": [
      {
        "brand_entities_category": [
          {
            "ai_search_volume": 534261,
            "impressions": null,
            "key": "product",
            "mentions": 18515,
            "type": "group_element"
          }
        ],
        "brand_entities_title": [
          {
            "ai_search_volume": 63811,
            "impressions": null,
            "key": "Nike",
            "mentions": 5075,
            "type": "group_element"
          }
        ],
        "key": "nike",
        "language": [
          {
            "ai_search_volume": 2942256,
            "impressions": null,
            "key": "en",
            "mentions": 126218,
            "type": "group_element"
          }
        ],
        "location": [
          {
            "ai_search_volume": 2942256,
            "impressions": null,
            "key": "2840",
            "mentions": 126218,
            "type": "group_element"
          }
        ],
        "platform": [
          {
            "ai_search_volume": 2942256,
            "impressions": null,
            "key": "chat_gpt",
            "mentions": 126218,
            "type": "group_element"
          }
        ],
        "search_results_domain": [
          {
            "ai_search_volume": 481511,
            "impressions": null,
            "key": "www.nike.com",
            "mentions": 19015,
            "type": "group_element"
          }
        ],
        "sources_domain": [
          {
            "ai_search_volume": 535828,
            "impressions": null,
            "key": "www.nike.com",
            "mentions": 20574,
            "type": "group_element"
          }
        ]
      }
    ],
    "total": {
      "brand_entities_category": [
        {
          "ai_search_volume": 660502,
          "impressions": null,
          "key": "product",
          "mentions": 22677,
          "type": "group_element"
        }
      ],
      "brand_entities_title": [
        {
          "ai_search_volume": 63811,
          "impressions": null,
          "key": "Nike",
          "mentions": 5075,
          "type": "group_element"
        }
      ],
      "language": [
        {
          "ai_search_volume": 3523272,
          "impressions": null,
          "key": "en",
          "mentions": 150295,
          "type": "group_element"
        }
      ],
      "location": [
        {
          "ai_search_volume": 3523272,
          "impressions": null,
          "key": "2840",
          "mentions": 150295,
          "type": "group_element"
        }
      ],
      "platform": [
        {
          "ai_search_volume": 3523272,
          "impressions": null,
          "key": "chat_gpt",
          "mentions": 150295,
          "type": "group_element"
        }
      ],
      "search_results_domain": [
        {
          "ai_search_volume": 483569,
          "impressions": null,
          "key": "www.nike.com",
          "mentions": 19116,
          "type": "group_element"
        }
      ],
      "sources_domain": [
        {
          "ai_search_volume": 535828,
          "impressions": null,
          "key": "www.nike.com",
          "mentions": 20574,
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
| `[].items[].key` | The identifier corresponding to the aggregation key specified in the request. |
| `[].items[].brand_entities_category[].key` | The entity category associated with the mentions, such as product or brand. |
| `[].items[].brand_entities_category[].mentions` | The total number of mentions recorded for the target within this entity category. |
| `[].items[].brand_entities_category[].ai_search_volume` | Estimated AI search volume for queries matching mentions in this category. |
| `[].items[].sources_domain[].key` | Domain cited as a source by the AI platform for this target. |
| `[].items[].search_results_domain[].mentions` | Number of times this domain appeared in search results referenced by the AI platform. |
| `[].total.brand_entities_title[].mentions` | Combined mention count for a specific brand title across all evaluated targets. |
| `[].total.platform[].ai_search_volume` | Combined AI search volume across all targets for the selected platform. |

### Notes

- The targets array must contain between 2 and 10 items, where each target property is an array of objects specifying either domain or keyword.
- Passing bare strings or an array of strings inside target generates a type validation error.
- For chat_gpt platform requests, location is restricted to code 2840 (United States) and language to en (English).
- Results are delivered inside tasks[0].result within the response envelope, and validation errors still return HTTP 200 with error details in tasks[0].status_code.

### Pricing

Billed at the cost DataForSEO reports for the call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live.json`](../../../../../../../catalog/models/dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/ai_optimization/llm_mentions/cross_aggregated_metrics/live
