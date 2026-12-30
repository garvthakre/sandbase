# B3 listed companies and indices Index Portfolio API: pricing, parameters and code examples

`b3-com-br/index-portfolio` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Findex-portfolio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To get an index's composition; page through with `page` (default 120 rows covers IBOV in one call).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Findex-portfolio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Findex-portfolio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/index-portfolio", "index": "IBOV"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/index-portfolio', {'index': 'IBOV'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/index-portfolio", {
  "index": "IBOV"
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
	result, err := c.Run(ctx, "b3-com-br/index-portfolio", sandbase.Params{
		"index": "IBOV",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/index-portfolio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `index` | string | yes | Index acronym, e.g. `IBOV`.  |
| `page_size` | number |  | Rows per page; B3 returns an empty page above 120.  |
| `portfolio` | string |  | `theoretical`: current four-month portfolio; `day`: today's portfolio by sector with accumulated participation; `preview`: next rebalancing preview.  |

## Details

This API returns the constituents, theoretical quantities, and weighting percentages of indices listed on B3, such as IBOV, IBRX, or IFIX. It requires an index ticker acronym and accepts optional parameters for portfolio view type and pagination settings.

### Use cases

- Retrieve the current constituent weights and theoretical share counts for the Ibovespa (IBOV) index.
- Monitor upcoming quarterly rebalancing changes by querying the preview portfolio.
- Track daily sector allocations and accumulated sector weights using the day portfolio view.
- Calculate index divisor adjustments using the reported index reductor and total theoretical quantity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/index-portfolio" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"index": "IBOV"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | string | Yes | Index acronym, e.g. `IBOV`. |
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Rows per page; B3 returns an empty page above 120. |
| `portfolio` | string | No | `theoretical`: current four-month portfolio; `day`: today's portfolio by sector with accumulated participation; `preview`: next rebalancing preview. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "constituents": [
    {
      "asset": "AMBEV S/A",
      "code": "ABEV3",
      "participation_accumulated_pct": null,
      "participation_accumulated_pct_text": null,
      "participation_pct": 2.45,
      "participation_pct_text": "2,450",
      "sector": null,
      "theoretical_quantity": 4043349180,
      "theoretical_quantity_text": "4.043.349.180",
      "type": "ON"
    }
  ],
  "country": "BR",
  "index": "IBOV",
  "next_page": null,
  "observed_at_ms": 1798474766685,
  "page": 1,
  "page_size": 120,
  "portfolio": "theoretical",
  "source": "b3.com.br",
  "total_pages": 1,
  "total_records": 76,
  "totals": {
    "date": null,
    "participation_pct": 100,
    "participation_pct_text": "100,000",
    "reductor": 14030907.03256302,
    "reductor_text": "14.030.907,03256302",
    "theoretical_quantity": 93803750400,
    "theoretical_quantity_text": "93.803.750.400"
  },
  "url": "https://sistemaswebb3-listados.b3.com.br/indexPage/theorical/IBOV?language=pt-br"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `constituents[].code` | The trading ticker symbol of the constituent asset on B3. |
| `constituents[].asset` | The company or fund name associated with the constituent stock. |
| `constituents[].type` | The share classification, such as common (ON) or preferred (PN), including governance tags like NM. |
| `constituents[].theoretical_quantity` | The total number of shares of the asset included in the theoretical portfolio calculation. |
| `constituents[].participation_pct` | The asset's relative weight in the index represented as a percentage from 0 to 100. |
| `totals.reductor` | The index divisor value used to calculate the index level from total market capitalization. |
| `totals.theoretical_quantity` | The sum of all theoretical share quantities across all constituents in the index. |
| `total_records` | The total count of constituent assets in the selected index portfolio. |

### Notes

- The `portfolio` parameter accepts `theoretical` for the active four-month composition, `day` for daily sector-grouped allocations, or `preview` for upcoming rebalancing drafts.
- The `page_size` parameter supports up to 120 items per request; setting it higher returns an empty page from B3.
- To look up valid index acronyms or see available index listings, use the [b3-com-br/stock-indices](stock-indices.md) API.
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/index-portfolio.json`](../../../catalog/models/b3-com-br/index-portfolio.json) · Store page: https://www.sandbase.ai/model/b3-com-br/index-portfolio
