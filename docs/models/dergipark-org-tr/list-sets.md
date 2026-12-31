# DergiPark Journal Sets API: pricing, parameters and code examples

`dergipark-org-tr/list-sets` · data API · DergiPark · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dergipark.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dergipark-org-tr%2Flist-sets#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering DergiPark journal setSpec codes (such as mulkiye, adyumbd) to filter list_records.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Flist-sets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dergipark-org-tr%2Flist-sets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dergipark-org-tr/list-sets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dergipark-org-tr/list-sets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dergipark-org-tr/list-sets", {});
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
	result, err := c.Run(ctx, "dergipark-org-tr/list-sets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dergipark-org-tr/list-sets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum sets to return from the page (default 50, max 100).  |
| `continuation` | string |  | OAI-PMH resumptionToken from a previous page.  |

## Details

This API lists Turkish academic journal sets published on DergiPark, providing human-readable journal titles and their corresponding OAI-PMH set specification codes. It accepts an optional result limit and a continuation token for pagination. The returned codes can be used to filter article searches to individual publications.

### Use cases

- Discovering journal set codes to filter article harvesting queries in dergipark-org-tr/list-records.
- Building a searchable directory of academic journals hosted on the DergiPark platform.
- Mapping human-readable journal names to machine-readable repository identifiers.
- Verifying if a specific Turkish academic journal is available in the OAI-PMH repository.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dergipark-org-tr/list-sets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | OAI-PMH resumptionToken from a previous page. |
| `limit` | number | No | Maximum sets to return from the page (default 50, max 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "eyJwYXJhbXMiOnsidmVyYiI6Ikxpc3RTZXRzIiwibWV0YWRhdGFQcmVmaXgiOm51bGwsImZyb20iOm51bGwsInVudGlsIjpudWxsLCJzZXQiOm51bGwsImlkZW50aWZpZXIiOm51bGx9LCJsYXN0U29ydCI6W...",
  "sets": [
    {
      "set_name": "Mülkiye Dergisi",
      "set_spec": "mulkiye"
    }
  ],
  "source_url": "https://dergipark.org.tr/api/public/oai/?verb=ListSets",
  "total_in_page": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An encoded resumption token string used to retrieve the next page of results. |
| `sets` | A list of objects representing academic journal sets indexed in DergiPark. |
| `sets[].set_name` | The official display name or title of the academic journal. |
| `sets[].set_spec` | The unique short identifier for the journal set used for OAI-PMH filtering. |
| `source_url` | The upstream DergiPark OAI-PMH endpoint URL queried to generate the response. |
| `total_in_page` | The integer count of journal sets returned in the current response page. |

### Notes

- The `limit` parameter defines the number of sets returned per page, defaulting to 50 with a maximum of 100.
- Pagination is handled by passing the string from `continuation` as the `continuation` parameter in the next request.
- Use the values from `sets[].set_spec` to target specific journals when calling [dergipark-org-tr/list-records](list-records.md).
- Data comes from DergiPark and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dergipark-org-tr/list-sets.json`](../../../catalog/models/dergipark-org-tr/list-sets.json) · Store page: https://www.sandbase.ai/model/dergipark-org-tr/list-sets
