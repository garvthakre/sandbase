# U.S. CPSC (cpsc.gov) Get Recall API: pricing, parameters and code examples

`cpsc/get-recall` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Fget-recall#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full notice behind a url from list_recalls, latest_recalls or search_site, or a pasted cpsc.gov/Recalls/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fget-recall#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Fget-recall#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/get-recall", "url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/get-recall', {'url': 'https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/get-recall", {
  "url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"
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
	result, err := c.Run(ctx, "cpsc/get-recall", sandbase.Params{
		"url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/get-recall` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Notice URL on cpsc.gov or www.cpsc.gov (https://www.cpsc.gov/Recalls/2027/...), or just its path (/Recalls/2027/...).  |

## Details

This API retrieves the full details of a specific consumer product recall notice from cpsc.gov. It requires the target notice's cpsc.gov URL or path, returning structured information including product names, hazards, remedies, injuries, supply chain entities, and image galleries.

### Use cases

- Fetch complete hazard descriptions and remedy instructions for recall notices discovered via search.
- Extract manufacturer, importer, and retailer details to cross-reference product liability across multiple suppliers.
- Display high-resolution product imagery and official consumer contact instructions within an e-commerce compliance portal.
- Track incident counts, injury reports, and total affected unit volumes for product safety risk assessments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/get-recall" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Notice URL on cpsc.gov or www.cpsc.gov (https://www.cpsc.gov/Recalls/2027/...), or just its path (/Recalls/2027/...). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "consumer_contact": {
    "email": "recall@vulyplay.com",
    "phone": "8333338888",
    "text": "Vuly Play Group toll-free at 833-333-8888 from 10 a.m. to 7 p.m. ET, Monday through Friday, email at recall@vulyplay.com or online at Vulyplay.com/en-US/seat...",
    "website": "http://www.vulyplay.com/en-US/seat-swing-recall"
  },
  "description": "This recall involves Vuly Play’s home playground equipment: the Vuly Max 2.1 swing sets and the Quest 2.1 monkey bar playsets. Only the sets’ swing seat, sol...",
  "distributors": null,
  "fields": [
    {
      "label": "Name of Product",
      "value": "Vuly Play Max 2.1 Swing Sets and Quest 2.1 Monkey Bar Playsets"
    }
  ],
  "hazard": "The swing’s seats in the playground equipment can detach, posing a risk of serious injury from fall hazard.",
  "images": [
    {
      "caption": "Recalled Vuly Play swing, sold individually and as part of the Vuly Max 2.1 swing set and the Vuly Quest 2.1 monkey bar playset.",
      "url": "https://www.cpsc.gov/s3fs-public/styles/recall_product/public/American1.gif?VersionId=08dZHx9rQKZNmHrfWaPtNDJj_y5aqu8c&itok=hufsCdMp"
    }
  ],
  "importers": null,
  "incidents_injuries": "American Play has received 381 reports worldwide, including 230 in the United States, of the swing’s seat detaching from the playground. The incidents result...",
  "manufactured_in": "China",
  "manufacturers": null,
  "name_of_product": "Vuly Play Max 2.1 Swing Sets and Quest 2.1 Monkey Bar Playsets",
  "node_id": 67967,
  "observed_at_ms": 1798442813226,
  "recall_date": "2026-12-17",
  "recall_number": "27-137",
  "related_recalls": [
    {
      "description": "The seats, metal carabiners or quick links, or webbing straps of the recalled swing seats can break during use, posing a risk of serious injury due to fall h...",
      "title": "Pacearth Direct Recalls PACEARTH Swing Seats Due to Risk of Serious Injury from Fall Hazard",
      "url": "https://www.cpsc.gov/Recalls/2027/Pacearth-Direct-Recalls-PACEARTH-Swing-Seats-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"
    }
  ],
  "remedy": "Consumers should stop using the swing’s seats immediately and contact Vuly Play for a free replacement swing seat, including shipping and swing removal instr...",
  "remedy_options": [
    "Replace"
  ],
  "retailers": "Vuly Play Group, dba American Play LLC, of Los Angeles, California",
  "sold_at": null,
  "source_url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard",
  "title": "American Play Recalls Vuly Play Children’s Playground Equipment Due to Risk of Serious Injury from Fall Hazard",
  "units": "About 9,236 (In addition, about 1,278 were sold in Canada)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `recall_number` | Official CPSC recall identification code, formatted as a two-digit year prefix followed by a sequential number. |
| `recall_date` | Publication date of the recall notice in ISO 8601 YYYY-MM-DD format. |
| `hazard` | Summary statement describing the specific defect and associated injury risks. |
| `units` | Estimated total volume of affected items sold or distributed, often including regional breakdowns. |
| `consumer_contact` | Contact options for consumers to claim remedies, including phone numbers, email addresses, and support websites. |
| `images[].url` | Direct URL to a hosted product image associated with the recall. |
| `fields[]` | Array of raw key-value pairs representing every titled section displayed on the original notice page. |
| `related_recalls[].url` | Full cpsc.gov URL to another recall notice related by product category or hazard type. |

### Notes

- The url parameter accepts either a full URL (such as https://www.cpsc.gov/Recalls/...) or an absolute path (/Recalls/...).
- URLs for this endpoint can be sourced programmatically using [cpsc/list-recalls](list-recalls.md) or [cpsc/latest-recalls](latest-recalls.md).
- Entity fields such as distributors, importers, manufacturers, and sold_at evaluate to null when the original notice omits them.
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/get-recall.json`](../../../catalog/models/cpsc/get-recall.json) · Store page: https://www.sandbase.ai/model/cpsc/get-recall
