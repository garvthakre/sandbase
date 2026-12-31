# DataCite Repository Client Details API: pricing, parameters and code examples

`datacite/get-client` · data API · DataCite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datacite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datacite%2Fget-client#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Inspect a DataCite repository client's name, symbol, type, active status, and domains.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fget-client#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fget-client#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datacite/get-client", "id": "cern.zenodo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datacite/get-client', {'id': 'cern.zenodo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datacite/get-client", {
  "id": "cern.zenodo"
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
	result, err := c.Run(ctx, "datacite/get-client", sandbase.Params{
		"id": "cern.zenodo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datacite/get-client` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | DataCite client id, e.g. cern.zenodo.  |

## Details

This API returns profile and configuration metadata for a DataCite repository client. It requires a single client identifier string provided in the request body. Returned data includes the client's formal name, symbol, active status, website URL, establishment year, and authorized domains.

### Use cases

- Verify that a DataCite repository client account is active before attempting DOI operations.
- Check the list of registered domains authorized to resolve DOIs for a given repository.
- Map a lowercase client ID to its formal uppercase DataCite symbol and display name.
- Audit repository client profiles to confirm their primary website URLs and founding years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datacite/get-client" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "cern.zenodo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | DataCite client id, e.g. cern.zenodo. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client_type": "repository",
  "domains": [
    "openaire.cern.ch"
  ],
  "id": "cern.zenodo",
  "is_active": true,
  "name": "Zenodo",
  "symbol": "CERN.ZENODO",
  "url": "https://zenodo.org/",
  "year": 2013
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique client identifier string, typically formatted as a provider prefix followed by a repository name. |
| `name` | The display name of the repository client. |
| `symbol` | The uppercase DataCite symbol assigned to the client account. |
| `client_type` | The operational category of the client, such as repository. |
| `is_active` | Boolean indicating whether the repository client account is currently active. |
| `domains[]` | An array of fully qualified domain names authorized for this repository client. |
| `url` | The primary homepage URL of the repository client. |
| `year` | The four-digit calendar year when the client account was created. |

### Notes

- The client identifier passed in the id field is typically lowercase and period-delimited (for example, cern.zenodo).
- To look up individual DOI records created by a client, use [datacite/get-doi](get-doi.md).
- To query and filter DOIs across DataCite repositories, use [datacite/search-dois](search-dois.md).
- Data comes from DataCite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datacite/get-client.json`](../../../catalog/models/datacite/get-client.json) · Store page: https://www.sandbase.ai/model/datacite/get-client
