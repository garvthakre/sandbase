# Epoch AI Model Directory API: pricing, parameters and code examples

`epoch/search-models` · data API · Epoch AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epoch-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=epoch%2Fsearch-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding AI models with training compute, parameter counts, hardware, and release dates from Epoch AI.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "epoch/search-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('epoch/search-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("epoch/search-models", {});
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
	result, err := c.Run(ctx, "epoch/search-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/epoch/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 20, max 100).  |
| `query` | string |  | Optional search keywords matched against model name, organization, domain, and task.  |
| `domain` | string |  | Optional domain substring filter (e.g. Language, Vision, Multimodal, Biology).  |
| `country` | string |  | Optional organization country substring filter (e.g. United States, China, France).  |
| `max_year` | number |  | Optional maximum publication year.  |
| `min_year` | number |  | Optional minimum publication year.  |
| `open_weights` | boolean |  | Optional filter for open-weight models.  |
| `organization` | string |  | Optional organization substring filter (e.g. OpenAI, Anthropic, Google DeepMind).  |
| `frontier_only` | boolean |  | When true, query the Frontier AI Models dataset instead of all Notable AI Models.  |

## Details

This API searches and filters Epoch AI's dataset of Notable or Frontier AI models. It returns model specifications including parameter counts, estimated training compute, publication dates, and developer organizations based on optional keyword queries and attribute filters. All parameters are optional, allowing broad catalog retrieval or targeted filtering by domain, country, or year.

### Use cases

- Tracking historical training compute trends across major language and vision models.
- Filtering for open-weights models released by specific organizations within a given publication year range.
- Identifying AI systems developed within particular countries across multimodal and language domains.
- Retrieving source announcement links and technical specifications for notable AI models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/epoch/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Optional organization country substring filter (e.g. United States, China, France). |
| `domain` | string | No | Optional domain substring filter (e.g. Language, Vision, Multimodal, Biology). |
| `frontier_only` | boolean | No | When true, query the Frontier AI Models dataset instead of all Notable AI Models. |
| `limit` | number | No | Maximum number of models to return (default 20, max 100). |
| `max_year` | number | No | Optional maximum publication year. |
| `min_year` | number | No | Optional minimum publication year. |
| `open_weights` | boolean | No | Optional filter for open-weight models. |
| `organization` | string | No | Optional organization substring filter (e.g. OpenAI, Anthropic, Google DeepMind). |
| `query` | string | No | Optional search keywords matched against model name, organization, domain, and task. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "notable",
  "models": [
    {
      "country": "France,United States of America",
      "domain": "Language,Multimodal,Vision",
      "frontier_model": null,
      "link": "https://mistral.ai/news/mistral-5/\nhttps://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview",
      "model": "Mistral 5 Nano Preview",
      "open_weights": true,
      "organization": "Mistral AI,Nvidia",
      "parameters": 95200000000,
      "publication_date": "2026-12-17",
      "training_compute_flop": 8.44e+23,
      "training_hardware": null
    }
  ],
  "query": null,
  "source_url": "https://epoch.ai/data/notable_ai_models.csv",
  "total_matches": 1119
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The name of the queried Epoch AI dataset subset, such as 'notable'. |
| `total_matches` | The total number of models matching the search criteria. |
| `source_url` | The direct URL to the source dataset CSV file from Epoch AI. |
| `models[].model` | The official name of the AI model. |
| `models[].organization` | Comma-separated list of organizations and companies that developed the model. |
| `models[].publication_date` | The release or publication date of the model in YYYY-MM-DD format. |
| `models[].parameters` | Total count of model parameters as an integer, or null if undisclosed. |
| `models[].training_compute_flop` | Estimated total floating-point operations (FLOP) used to train the model, expressed in scientific notation. |
| `models[].open_weights` | Boolean flag indicating whether the model weights are publicly available. |
| `models[].link` | One or more URLs linking to model announcements or repository pages, separated by newlines. |

### Notes

- Results default to 20 models per response, with a maximum limit of 100 configured via the 'limit' parameter.
- Fields like 'parameters', 'training_compute_flop', 'training_hardware', and 'frontier_model' will be null when data is not disclosed or verified.
- Set 'frontier_only' to true to restrict results exclusively to Frontier AI models instead of the default Notable AI Models dataset.
- To retrieve detailed specifications for a specific model identified through search, use [epoch/get-model](get-model.md).
- Data comes from Epoch AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/epoch/search-models.json`](../../../catalog/models/epoch/search-models.json) · Store page: https://www.sandbase.ai/model/epoch/search-models
