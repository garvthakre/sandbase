# DOI Resolution Details API: pricing, parameters and code examples

`doi/resolve` · data API · DOI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/doi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=doi%2Fresolve#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You hold a DOI (or a doi.org link) and want its canonical landing URL, its registration agency and the raw handle record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=doi%2Fresolve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=doi%2Fresolve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "doi/resolve", "doi": "10.1038/nature12373"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('doi/resolve', {'doi': '10.1038/nature12373'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("doi/resolve", {
  "doi": "10.1038/nature12373"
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
	result, err := c.Run(ctx, "doi/resolve", sandbase.Params{
		"doi": "10.1038/nature12373",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/doi/resolve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string |  | A DOI name such as `10.1038/nature12373`; `doi:` and `https://doi.org/...` forms are accepted.  |
| `url` | string |  | A pasted `https://doi.org/10.xxxx/...` (or dx.doi.org) link; exactly one of `doi` or `url`.  |

## Details

The DOI Resolve API resolves a DOI identifier into its canonical target landing URL, associated registration agency, and complete Handle System record entries. It requires either a DOI identifier or a formatted doi.org web URL as input.

### Use cases

- Determining the direct publisher or repository landing URL for a DOI without following browser redirects.
- Identifying the registration agency responsible for managing a specific DOI, such as Crossref or DataCite.
- Inspecting underlying Handle System records, including administration handles, permissions, and TTL settings.
- Validating DOI formats and normalizing them into canonical HTTPS links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/doi/resolve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.1038/nature12373"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | No | A DOI name such as `10.1038/nature12373`; `doi:` and `https://doi.org/...` forms are accepted. |
| `url` | string | No | A pasted `https://doi.org/10.xxxx/...` (or dx.doi.org) link; exactly one of `doi` or `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "doi": "10.1038/nature12373",
  "doi_url": "https://doi.org/10.1038/nature12373",
  "handle": "10.1038/nature12373",
  "observed_at_ms": 1797262265069,
  "registration_agency": "Crossref",
  "source_url": "https://doi.org/api/handles/10.1038/nature12373",
  "url": "https://www.nature.com/articles/nature12373",
  "value_count": 3,
  "values": [
    {
      "format": "string",
      "index": 1,
      "timestamp": "2023-05-18T18:13:47Z",
      "ttl": 86400,
      "type": "URL",
      "value": "https://www.nature.com/articles/nature12373"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The normalized DOI identifier. |
| `url` | The resolved target destination URL where the DOI redirects. |
| `registration_agency` | The name of the DOI registration agency managing the identifier. |
| `observed_at_ms` | The resolution timestamp in milliseconds since the Unix epoch. |
| `values[].index` | The numeric index assigned to this record within the Handle System. |
| `values[].type` | The record type identifier, such as URL or HS_ADMIN. |
| `values[].ttl` | The record time-to-live caching interval, specified in seconds. |
| `values[].value` | The payload of the handle entry, returned as a string or an administrative object. |

### Notes

- Requests must include exactly one of the `doi` or `url` parameters.
- The `doi` parameter accepts standard identifiers (`10.xxxx/...`), `doi:` URI schemes, or full `https://doi.org/...` URLs.
- To retrieve published document metadata rather than routing records, use [doi/metadata](metadata.md), or inspect registration agencies via [doi/registration-agency](registration-agency.md).
- Data comes from DOI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/doi/resolve.json`](../../../catalog/models/doi/resolve.json) · Store page: https://www.sandbase.ai/model/doi/resolve
