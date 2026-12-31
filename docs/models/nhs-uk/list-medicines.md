# NHS Medicines Directory API: pricing, parameters and code examples

`nhs-uk/list-medicines` · data API · NHS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhs-uk%2Flist-medicines#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To look up NHS medicines, dosages, and side-effect guidance links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Flist-medicines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhs-uk%2Flist-medicines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhs-uk/list-medicines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhs-uk/list-medicines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhs-uk/list-medicines", {});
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
	result, err := c.Run(ctx, "nhs-uk/list-medicines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhs-uk/list-medicines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |
| `letter` | string |  | Optional single starting letter filter (a-z).  |

## Details

This API returns a list of medicines published in the NHS Medicines A-Z index, along with their URL slugs and official web links. It allows filtering by an alphabetical starting letter or a case-insensitive keyword search. Callers can also configure the maximum number of items returned using an optional limit parameter.

### Use cases

- Populating medicine autocomplete or search dropdowns with standard NHS drug names.
- Resolving brand or generic medication names to official NHS patient guidance URLs.
- Generating an alphabetical index of medicines for a healthcare directory.
- Obtaining medicine slugs and URLs to fetch full guidance pages using [nhs-uk/get-page](get-page.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhs-uk/list-medicines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `letter` | string | No | Optional single starting letter filter (a-z). |
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "name": "Aciclovir (Zovirax)",
      "slug": "aciclovir",
      "url": "https://www.nhs.uk/medicines/aciclovir/"
    }
  ],
  "letter": "",
  "query": "",
  "total_matched": 255
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of medicine items returned in this response. |
| `items[]` | A list of medicine records matching the search or filter criteria. |
| `items[].name` | The display name of the medicine, often including common brand names in parentheses. |
| `items[].slug` | The URL slug identifier for the medicine on the NHS website. |
| `items[].url` | The complete URL to the medicine's reference guide on nhs.uk. |
| `letter` | The single-letter filter applied to the request, or an empty string if omitted. |
| `query` | The keyword search query applied to the request, or an empty string if omitted. |
| `total_matched` | The total number of medicines matching the specified filters across the entire dataset. |

### Notes

- The `letter` parameter accepts a single character from a to z.
- Results default to 20 items per response unless adjusted using the `limit` parameter.
- To extract the detailed medical guide, dosage information, or side effects, supply the `url` to [nhs-uk/get-page](get-page.md).
- Data comes from NHS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhs-uk/list-medicines.json`](../../../catalog/models/nhs-uk/list-medicines.json) · Store page: https://www.sandbase.ai/model/nhs-uk/list-medicines
