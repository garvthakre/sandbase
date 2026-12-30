# ORCID Search Researchers API: pricing, parameters and code examples

`orcid/search-researchers` · data API · ORCID · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/orcid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=orcid%2Fsearch-researchers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find researchers and their ORCID iDs by name, institution, or topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=orcid%2Fsearch-researchers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=orcid%2Fsearch-researchers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "orcid/search-researchers", "query": "family-name:Carberry"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('orcid/search-researchers', {'query': 'family-name:Carberry'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("orcid/search-researchers", {
  "query": "family-name:Carberry"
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
	result, err := c.Run(ctx, "orcid/search-researchers", sandbase.Params{
		"query": "family-name:Carberry",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/orcid/search-researchers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rows` | number |  | Number of results (1-200, default 10).  |
| `query` | string | yes | ORCID Solr query expression, e.g. family-name:Carberry.  |
| `start` | number |  | Zero-based offset (default 0).  |

## Details

This API searches the ORCID public registry and returns matching researcher profiles with their ORCID identifiers, names, and affiliated institutions. It requires a Solr-compatible query expression and supports optional pagination parameters for offset and page size.

### Use cases

- Resolving author names from manuscript submissions to their corresponding ORCID iDs.
- Finding all registered researchers associated with a specific university or research facility.
- Disambiguating scholars who share identical given and family names.
- Looking up a researcher's ORCID identifier prior to fetching their complete bibliography.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/orcid/search-researchers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "family-name:Carberry"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | ORCID Solr query expression, e.g. family-name:Carberry. |
| `rows` | number | No | Number of results (1-200, default 10). |
| `start` | number | No | Zero-based offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "credit_name": null,
      "family_names": "Carberry",
      "given_names": "Josiah",
      "institutions": [
        "CSHL"
      ],
      "orcid": "0000-0002-1028-6941",
      "url": "https://orcid.org/0000-0002-1028-6941"
    }
  ],
  "num_found": 48,
  "query": "family-name:Carberry",
  "rows": 10,
  "start": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of researcher summary profiles matching the query criteria. |
| `items[].credit_name` | The published credit name designated by the researcher, or null if not set. |
| `items[].family_names` | The family name or surname recorded on the profile. |
| `items[].given_names` | The given or first name recorded on the profile. |
| `items[].institutions[]` | Name of an organization or institution associated with the researcher. |
| `items[].orcid` | The 16-digit hyphen-delimited unique identifier for the researcher. |
| `items[].url` | Full web URL to the public profile on orcid.org. |
| `num_found` | Total count of matching records across the entire registry. |
| `rows` | Number of records requested in the current result page. |
| `start` | Zero-based index of the first record returned in the page. |

### Notes

- The `query` parameter uses Solr syntax and supports specific field prefixes such as `family-name:` or `affiliation-org-name:`.
- Pagination is configured using `start` for the zero-based offset and `rows` for page size (1 to 200, defaults to 10).
- Once an identifier is retrieved, use [orcid/get-profile](get-profile.md) or [orcid/get-works](get-works.md) to access detailed biographical and publication records.
- Data comes from ORCID and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/orcid/search-researchers.json`](../../../catalog/models/orcid/search-researchers.json) · Store page: https://www.sandbase.ai/model/orcid/search-researchers
