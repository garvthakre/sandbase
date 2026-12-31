# Academic Data Repositories API: pricing, parameters and code examples

`academic-data/data-repositories` · data API · Academic Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/academic-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=academic-data%2Fdata-repositories#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

List and search research data repositories by keyword across repository names and registered domains.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=academic-data%2Fdata-repositories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=academic-data%2Fdata-repositories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "academic-data/data-repositories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('academic-data/data-repositories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("academic-data/data-repositories", {});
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
	result, err := c.Run(ctx, "academic-data/data-repositories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/academic-data/data-repositories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string |  | Words from the repository name or its domain, such as zenodo or marine; every repository when left out.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

This endpoint returns records for research data repositories, including repository names, identifiers, web domains, and client types. Requests accept an optional keyword to filter by name or domain, or no parameters to browse all entries. Results return up to 20 items per page.

### Use cases

- Find data repositories associated with a specific institutional domain.
- Locate topic-specific research repositories using keyword terms.
- Compile a directory of repository identifiers and homepage URLs.
- Analyze registry additions across different client types and join years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/academic-data/data-repositories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Words from the repository name or its domain, such as zenodo or marine; every repository when left out. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "data_repositories",
  "count": 20,
  "next_page_token": "pt1.FY56nwVD0MzRfeJTr7lwzZWTpR0vci55vYcfaLz8EsucN_XFFpPRDgAY75s2EIN4uHZx_OF902pj1toDGmENkybalVW6wYXPy9sE0PK2LeOGzBVPPxntf-prJST06g8dwIcOGifafCtmOKmCWC-xXh4nh...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "academic_data",
  "results": [
    {
      "attribution": "Metadata provided by DataCite (https://datacite.org) under CC0; abstracts excluded.",
      "client_type": "periodical",
      "collected_at": "2026-12-27T14:44:33+00:00",
      "domains": "sanad.iau.ir",
      "joined_year": 2026,
      "license": "CC0-1.0",
      "name": "\"Developmental Psychology: Iranian Psychologists - روانشناسی تحولی: روانشناسان ایرانی \"",
      "platform": "academic_data",
      "rank": 1,
      "repository_id": "rhtq.rjxpkl",
      "source": "datacite",
      "symbol": "RHTQ.RJXPKL",
      "total_count": 4674,
      "updated_at": "2026-06-30T10:15:28+00:00",
      "url": "https://sanad.iau.ir/journal/jip/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].repository_id` | Unique identifier assigned to the repository. |
| `results[].name` | Official name of the research data repository or publication client. |
| `results[].client_type` | Category of the registered entity, such as repository or periodical. |
| `results[].domains` | Registered web domains linked to the repository. |
| `results[].joined_year` | Calendar year the repository entered the registry. |
| `results[].url` | Direct web address of the repository. |
| `results[].symbol` | Symbol code assigned to the repository in the registry. |
| `next_page_token` | Token string passed into page_token on the following call to retrieve the next page. |

### Notes

- Leaving the keyword parameter empty returns all repositories.
- Each request returns up to 20 repository records.
- To access subsequent pages, pass the received next_page_token into page_token while keeping other parameters identical.
- The final page of results omits next_page_token.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/academic-data/data-repositories.json`](../../../catalog/models/academic-data/data-repositories.json) · Store page: https://www.sandbase.ai/model/academic-data/data-repositories
