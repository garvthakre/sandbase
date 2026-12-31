# CORE Open Access Research Data Provider Details API: pricing, parameters and code examples

`core-ac-uk/get-data-provider` · data API · CORE Open Access Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/core-open-access-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=core-ac-uk%2Fget-data-provider#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when looking up details and OAI-PMH endpoint information for a known CORE data provider ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fget-data-provider#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fget-data-provider#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "core-ac-uk/get-data-provider", "provider_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('core-ac-uk/get-data-provider', {'provider_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("core-ac-uk/get-data-provider", {
  "provider_id": 10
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
	result, err := c.Run(ctx, "core-ac-uk/get-data-provider", sandbase.Params{
		"provider_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/core-ac-uk/get-data-provider` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `provider_id` | number | yes | Numeric CORE data provider ID (e.g. 144 for arXiv).  |

## Details

This API retrieves metadata for a single CORE data provider, such as an institutional repository or journal platform. It requires a numeric provider ID as input. The response includes the provider's institutional affiliation, contact details, web addresses, and OAI-PMH harvesting endpoints.

### Use cases

- Retrieve the OAI-PMH base URL to configure automated metadata harvesting from a specific repository.
- Resolve a repository ID found in research papers to its parent institution name and Research Organization Registry (ROR) identifier.
- Verify administrative contact information and homepage URLs for indexed research repositories.
- Validate the country of origin and provider type for an institutional data source.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/core-ac-uk/get-data-provider" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"provider_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `provider_id` | number | Yes | Numeric CORE data provider ID (e.g. 144 for arXiv). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country_code": "GB",
  "email": "repository@bradford.ac.uk",
  "homepage_url": "https://bradscholars.brad.ac.uk",
  "id": 10,
  "institution_name": "University of Bradford",
  "name": "Bradford Scholars",
  "oai_pmh_url": "https://bradscholars.brad.ac.uk/server/oai/request",
  "provider_type": "REPOSITORY",
  "ror_id": "https://ror.org/02a8cv967"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier assigned to the data provider in CORE. |
| `name` | Official name of the repository or data provider. |
| `institution_name` | Name of the academic institution or organization hosting the repository. |
| `country_code` | Two-letter ISO country code of the provider's host institution. |
| `homepage_url` | Web address of the data provider's main website. |
| `oai_pmh_url` | Endpoint URL used for harvesting metadata via the OAI-PMH protocol. |
| `provider_type` | Classification of the data source, such as REPOSITORY or JOURNAL. |
| `ror_id` | Persistent Research Organization Registry URI identifying the host institution. |
| `email` | Administrative contact email address associated with the repository. |

### Notes

- The input provider_id must be a valid numeric ID.
- This endpoint returns a single JSON object rather than an array or paginated list.
- If you do not know the numeric provider ID, search for repositories by name or URL using [core-ac-uk/search-data-providers](search-data-providers.md).
- Data comes from CORE Open Access Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/core-ac-uk/get-data-provider.json`](../../../catalog/models/core-ac-uk/get-data-provider.json) · Store page: https://www.sandbase.ai/model/core-ac-uk/get-data-provider
