# Platforma Zakupowa List Buyer Proceedings API: pricing, parameters and code examples

`platformazakupowa-pl/list-buyer-proceedings` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Flist-buyer-proceedings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List what one contracting authority is buying or has bought; slugs come from get_proceeding.buyer.slug or search_tenders.buyer_slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Flist-buyer-proceedings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Flist-buyer-proceedings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/list-buyer-proceedings", "buyer_slug": "copernicus"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/list-buyer-proceedings', {'buyer_slug': 'copernicus'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/list-buyer-proceedings", {
  "buyer_slug": "copernicus"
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
	result, err := c.Run(ctx, "platformazakupowa-pl/list-buyer-proceedings", sandbase.Params{
		"buyer_slug": "copernicus",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/list-buyer-proceedings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a buyer profile URL https://platformazakupowa.pl/pn/{slug}[/...].  |
| `page` | number |  | Page.  |
| `sort` | string |  | Order by end date.  |
| `query` | string |  | Text filter over number and title.  |
| `status` | string |  | `active` (default) or `ended`.  |
| `buyer_slug` | string |  | Buyer profile slug, the `{slug}` of https://platformazakupowa.pl/pn/{slug}. Pattern: ^[A-Za-z0-9_.-]{1,80}$.  |

## Details

This API returns active or ended procurement proceedings published by a specific contracting authority on platformazakupowa.pl. It requires either a buyer profile slug or a profile URL, with optional parameters to filter by text, change status, order by end date, and paginate through results. Responses include proceeding identifiers, titles, formal modes, deadlines, and direct transaction links.

### Use cases

- Monitor all active tenders and requests for quotation released by a specific public buyer.
- Audit historical purchases and closed procurement procedures for a given contracting entity.
- Filter a buyer's proceedings by title or case number to find specific equipment or service tenders.
- Collect proceeding URLs for automated bidding and document extraction pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/list-buyer-proceedings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"buyer_slug": "copernicus"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buyer_slug` | string | No | Buyer profile slug, the `{slug}` of https://platformazakupowa.pl/pn/{slug}. Pattern: ^[A-Za-z0-9_.-]{1,80}$. |
| `page` | number | No | Page. |
| `query` | string | No | Text filter over number and title. |
| `sort` | string | No | Order by end date. |
| `status` | string | No | `active` (default) or `ended`. |
| `url` | string | No | Alternatively a buyer profile URL https://platformazakupowa.pl/pn/{slug}[/...]. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "buyer_slug": "copernicus",
  "country": "PL",
  "last_page": 2,
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1798442687091,
  "page": 1,
  "proceedings": [
    {
      "division": null,
      "ends_at": "2026-12-28 08:29",
      "id": 1430927,
      "mode": "Zapytanie ofertowe",
      "number": null,
      "title": "Wałki rehabilitacyjne, podkładki,półwałki",
      "type": 1,
      "type_source": "supply",
      "url": "https://platformazakupowa.pl/transakcja/1430927"
    }
  ],
  "query": null,
  "source_url": "https://platformazakupowa.pl/pn/copernicus/proceedings?tab=active&page=1",
  "status": "active",
  "timezone": "Europe/Warsaw",
  "total_items": 28
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buyer_slug` | The unique URL slug identifying the buyer profile on platformazakupowa.pl. |
| `total_items` | The total count of proceedings matching the specified status and query criteria. |
| `page` | The current results page number. |
| `proceedings[].id` | Unique integer identifier for the proceeding. |
| `proceedings[].title` | The headline title or subject of the procurement proceeding. |
| `proceedings[].number` | Internal reference or case number assigned to the proceeding, or null if not set. |
| `proceedings[].mode` | The procurement legal procedure or mode, such as 'Zapytanie ofertowe'. |
| `proceedings[].ends_at` | Offer submission deadline formatted as YYYY-MM-DD HH:MM in the Europe/Warsaw timezone. |
| `proceedings[].type_source` | Broad category of the tender, such as 'supply'. |
| `proceedings[].url` | Direct link to the proceeding page on platformazakupowa.pl. |

### Notes

- You must supply either `buyer_slug` or a profile `url`; slugs can be retrieved from [platformazakupowa-pl/search-tenders](search-tenders.md) or [platformazakupowa-pl/get-proceeding](get-proceeding.md).
- Results are paginated at 20 items per page; check `next_page` or `last_page` to coordinate further requests.
- The `status` parameter accepts either `active` (default) for open listings or `ended` for completed tenders.
- Optional keyword filtering is performed via the `query` parameter against proceeding titles and case numbers.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/list-buyer-proceedings.json`](../../../catalog/models/platformazakupowa-pl/list-buyer-proceedings.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/list-buyer-proceedings
