# DataForSEO Bing Keyword Suggestions for URL API: pricing, parameters and code examples

`dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live` · data API · DataForSEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../../../../docs/platforms/dataforseo.md) · [Browse by type](../../../../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dataforseo%2Fv3%2Fkeywords_data%2Fbing%2Fkeyword_suggestions_for_url%2Flive#inspect)

**Price:** variable (reference: $0.09) · **Modes:** sync

Look up Bing keyword suggestions for a single webpage URL. Returns search terms and confidence scores based on the content of the target page.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.09**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fkeywords_data%2Fbing%2Fkeyword_suggestions_for_url%2Flive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dataforseo%2Fv3%2Fkeywords_data%2Fbing%2Fkeyword_suggestions_for_url%2Flive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live", "target": "https://www.nike.com/running"}'
```

**Python** ([sdk/python](../../../../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live', {'target': 'https://www.nike.com/running'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live", {
  "target": "https://www.nike.com/running"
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
	result, err := c.Run(ctx, "dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live", sandbase.Params{
		"target": "https://www.nike.com/running",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `target` | string | yes | target URL of the webpage to scan for possible keywords required field maximum length: 2000 characters  |
| `language_code` | string |  | search engine language code required field if you don’t specify language_name if you use this field, you don’t need to specify language_name you can receive the list of available languages with their language_code by…  |
| `language_name` | string |  | Full name of the search engine language. Required if language_code is not supplied; either language_name or language_code is sufficient.  |
| `exclude_brands` | boolean |  | determines whether the results exclude brand keywords optional field  |

## Details

This endpoint scans a target webpage URL and returns Bing search queries relevant to its content along with confidence scores. It requires a webpage URL and either a language code or language name. Users can also specify whether to exclude brand-related terms from the suggestions.

### Use cases

- Discover initial search terms for search engine optimization when starting with a product page.
- Extract non-branded search queries from competitor landing pages to identify content gaps.
- Generate relevant keywords for Bing advertising campaigns directly from destination URLs.
- Cluster search terms by language for localized e-commerce catalog pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": "https://www.nike.com/running", "language_code": "en"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exclude_brands` | boolean | No | determines whether the results exclude brand keywords optional field |
| `language_code` | string | No | search engine language code required field if you don’t specify language_name if you use this field, you don’t need to specify language_name you can receive the list of available languages with their language_code by making a separate request to https://api.dataforseo.com/v3/keywords_data/bing/keyword_suggestions_for_url/languages example: en |
| `language_name` | string | No | Full name of the search engine language. Required if language_code is not supplied; either language_name or language_code is sufficient. |
| `target` | string | Yes | target URL of the webpage to scan for possible keywords required field maximum length: 2000 characters |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "confidence_score": 1,
    "keyword": "nike running gear and accessories"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].confidence_score` | Numerical score indicating the degree of relevance or confidence for the suggested keyword. |
| `[].keyword` | Suggested search query associated with the content of the target webpage. |

### Notes

- The target parameter requires a valid webpage URL up to 2000 characters in length.
- Either language_code or language_name must be provided to scope suggestions by language.
- Set exclude_brands to true to omit branded terms from the results.
- Rejected requests still return HTTP 200, so check the status_code field in tasks[0] to confirm a successful outcome.

### Pricing

Billed at the cost DataForSEO reports for the call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live.json`](../../../../../../../catalog/models/dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live.json) · Store page: https://www.sandbase.ai/model/dataforseo/v3/keywords_data/bing/keyword_suggestions_for_url/live
