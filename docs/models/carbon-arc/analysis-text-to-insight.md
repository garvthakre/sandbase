# Carbon Arc Analysis Text to Insight API: pricing, parameters and code examples

`carbon-arc/analysis-text-to-insight` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fanalysis-text-to-insight#inspect)

**Price:** variable (reference: $2) · **Modes:** sync

Answer a natural-language analytical question against Carbon Arc's hosted data panels and internal document archive (1000 credits per successful call).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (2 * Math.max(1.0, Math.min(1.0, (output.data?.metadata?.frameworks != nil ? len(output.data.metadata.frameworks) : 1) * 1.0)))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fanalysis-text-to-insight#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fanalysis-text-to-insight#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/analysis-text-to-insight", "question": "Show Walmart monthly card spend in 2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/analysis-text-to-insight', {'question': 'Show Walmart monthly card spend in 2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/analysis-text-to-insight", {
  "question": "Show Walmart monthly card spend in 2024"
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
	result, err := c.Run(ctx, "carbon-arc/analysis-text-to-insight", sandbase.Params{
		"question": "Show Walmart monthly card spend in 2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carbon-arc/analysis-text-to-insight` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `question` | string | yes | Natural-language analytical question naming both an entity/scope and a specific metric or archive document topic (alias: 'query'). Do not pass entity_id, insight_id, or filters here. Use only geographic/dimensional…  |

## Details

The MCP tool result: content blocks, and structuredContent when the server sends it.

### When to use

Answer a natural-language analytical question against Carbon Arc's hosted data panels and internal document archive (1000 credits per successful call).

Pass a single `question` string (alias: `query`). Do not pass `entity_id`, `insight_id`, `filters`, or `limit` to this tool; put the company/entity, metric, date range, and breakdown directly in `question`.

Returns markdown tables for quantitative metrics (card spend, foot traffic, app downloads, web traffic, rankings, trends) or cited narrative analysis from Carbon Arc's ingested archive (SEC 10-K/10-Q filings, earnings transcripts, company/market news, bull/bear theses). Does not browse the live web.

Supported query shapes and examples:
- timeseries (default): { question: "Show Walmart monthly card spend in 2024" }
- summary: { question: "Total card spend for Walmart and Target in Q1 2024" }
- ranking: { question: "Top 10 retailers by card spend in 2024" }
- ranking_timeseries: { question: "Show monthly card spend trends for the top 5 retailers in 2024" }
- list: { question: "What platforms had advertising spend for Walmart in 2024?" }
- archive docs: { question: "What did Walmart management say about margin pressure on the last earnings call?" }

Supported and unsupported breakdowns (check before calling):
Breakdowns vary by metric, and a request for an unsupported one fails. `discovery/discover_frameworks` (0 credits) lists the geographies, date grains, filters and date range for an entity and metric. `discovery/data_library` returns dataset-level `geographic_availability`, which can differ from what one metric supports.
- US card spend (insight 626, 2019-Present): US national, State, DMA, CBSA and Zip Code. No City (city-level card spend requests fail).
- EU card spend: Country only (no city, state, or zip).
- Foot traffic (insight 45862, 2019-Present): US national, State, DMA and CBSA, plus Zip Code for some brands. No City or Venue.
- App downloads and users: Country and US only.
- Web traffic (insight 379): Worldwide, Country, US, State, DMA, CBSA and Zip Code.

For an exact state, metro or date range, use `analysis/framework_to_insight`: it takes them as fields instead of reading them from the question.

When to use another Carbon Arc tool first (0 credits):
- Check available entities, metrics, and breakdowns: `discovery/search_entities`, `discovery/search_insights`, then `discovery/discover_frameworks`.
- Check dataset coverage, history, and `geographic_availability`: `discovery/data_library` or `discovery/ontology`.
- Look up named events (earnings, macro, calendar) before referencing them in `question`: `events/search_events`.

To avoid validation errors: always include both a named entity/scope and a specific metric or document topic (bare entity names like "Walmart" are rejected), use only geographic and dimensional breakdowns supported by the target dataset, and bound date ranges/granularity (for example monthly over 1 year rather than multi-year daily) so results stay within size limits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/analysis-text-to-insight" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "Show Walmart monthly card spend in 2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `question` | string | Yes | Natural-language analytical question naming both an entity/scope and a specific metric or archive document topic (alias: 'query'). Do not pass entity_id, insight_id, or filters here. Use only geographic/dimensional breakdowns supported by the dataset (for example US, State, DMA, CBSA or Zip Code for US card spend, not City). Examples: 'Show Walmart monthly card spend in 2024', 'Top 10 retailers by card spend in 2024', 'What did Walmart management say about margin pressure on the last earnings call?' |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": "\n            ### Detailed Results\n            - **Entities:** Walmart (retailer)\n            - **Insights:** Credit Card Spend\n            - **Data Asset:** ...",
  "metadata": {
    "frameworks": [
      {
        "available_aggregate_options": [
          "sum"
        ],
        "available_date_resolutions": [
          "day"
        ],
        "available_location_resolutions": [
          "us"
        ],
        "data_cutoff_constraint_implemented": "False",
        "data_cutoff_implemented_end_date": "2024-12-31",
        "default_date_range_applied": "False",
        "entities": [
          {
            "entity_domain": null,
            "entity_domain_label": null,
            "entity_id": 28368,
            "entity_label": "Walmart",
            "entity_representation": "retailer"
          }
        ],
        "framework_request": {
          "aggregate": "sum",
          "entities": [
            {
              "carc_id": 28368,
              "representation": "retailer"
            }
          ],
          "filters": {
            "date_range": {
              "end_date": "2024-12-31",
              "start_date": "2024-01-01"
            },
            "date_resolution": "month",
            "filters": {},
            "location_resolution": "us"
          },
          "insight": {
            "insight_id": 626
          }
        },
        "insights": [
          {
            "insight_id": 626,
            "insight_label": "Credit Card Spend",
            "insight_type": null,
            "insight_type_label": null,
            "last_data_refresh": "2026-12-28T18:34:02",
            "subject_id": null,
            "subject_key": null,
            "subject_label": null,
            "topic_id": null,
            "topic_key": null,
            "topic_label": null
          }
        ],
        "last_data_refresh": "2026-12-28T18:34:02",
        "table_max_date_constraint_implemented": "False"
      }
    ],
    "queue_wait_seconds": 0
  },
  "system_instructions": "CRITICAL: When presenting these results to the user, you MUST display the complete response starting from the '### Detailed Results' header. This includes th..."
}
```

### Notes

- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$2 per analysis call returned, up to 1 per call ($2). Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/analysis-text-to-insight.json`](../../../catalog/models/carbon-arc/analysis-text-to-insight.json) · Store page: https://www.sandbase.ai/model/carbon-arc/analysis-text-to-insight
