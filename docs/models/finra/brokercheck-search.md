# FINRA bond, equity short Brokercheck Search API: pricing, parameters and code examples

`finra/brokercheck-search` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbrokercheck-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a firm's or broker's CRD number first; then call brokercheck_detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbrokercheck-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbrokercheck-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/brokercheck-search", "kind": "firm", "query": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/brokercheck-search', {'kind': 'firm', 'query': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/brokercheck-search", {
  "kind": "firm",
  "query": "AAPL"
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
	result, err := c.Run(ctx, "finra/brokercheck-search", sandbase.Params{
		"kind": "firm",
		"query": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/brokercheck-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | firm or individual.  |
| `nrows` | number |  | Nrows.  |
| `query` | string | yes | Name, part of a name, or a CRD number.  |
| `start` | number |  | Start.  |

## Details

This API searches FINRA BrokerCheck for registered broker-dealer firms or individuals using a name or CRD number. It returns matching entities along with their CRD numbers, registration status, disclosure indicators, and employer affiliations. Requests require specifying the search target type and the text query, with optional pagination controls.

### Use cases

- Look up a firm or representative by name to retrieve their Central Registration Depository (CRD) identifier.
- Verify whether an individual is currently registered as a broker or investment adviser.
- Check whether a brokerage firm or broker has recordable disclosure flags on file.
- Obtain a CRD number to look up comprehensive regulatory histories using the [BrokerCheck Detail](brokercheck-detail.md) endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/brokercheck-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "firm", "query": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | firm or individual. |
| `nrows` | number | No | Nrows. |
| `query` | string | Yes | Name, part of a name, or a CRD number. |
| `start` | number | No | Start. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "kind": "firm",
  "next_start": null,
  "nrows": 12,
  "observed_at_ms": 1798474718251,
  "query": "AAPL",
  "results": [],
  "source": "api.brokercheck.finra.org/search/firm",
  "start": 0,
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `kind` | The entity type searched, either 'firm' or 'individual'. |
| `query` | The text string or CRD number submitted in the search request. |
| `results` | A list of matching firm or individual records returned by the query. |
| `total` | The total number of records matching the search query across all pages. |
| `nrows` | The maximum number of records requested per page. |
| `start` | The zero-based record offset applied to this page of results. |
| `next_start` | The offset value required to fetch the next page of results, or null if no further records exist. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the search was executed. |
| `source` | The underlying FINRA BrokerCheck endpoint URL used to fulfill the search. |

### Notes

- The `kind` parameter must be specified as either 'firm' or 'individual'.
- Pagination is handled using `start` for the zero-based offset and `nrows` for the page size, with `next_start` showing the offset for the next page.
- If no entities match the provided query, `results` returns an empty array and `total` is 0.
- Once you retrieve a CRD number from this search, use [BrokerCheck Detail](brokercheck-detail.md) to view full registration details and disclosure histories.
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/brokercheck-search.json`](../../../catalog/models/finra/brokercheck-search.json) · Store page: https://www.sandbase.ai/model/finra/brokercheck-search
