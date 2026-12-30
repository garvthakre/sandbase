# Poland European Legislation Identifier Get Act API: pricing, parameters and code examples

`eli-gov-pl/get-act` · data API · Poland European Legislation Identifier · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-european-legislation-identifier.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eli-gov-pl%2Fget-act#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up metadata, validity status, keywords, and official document links for a Polish legislative act by publisher code, publication year, and position.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fget-act#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fget-act#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eli-gov-pl/get-act", "pos": 10, "publisher": "DU", "year": 1918}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eli-gov-pl/get-act', {'pos': 10, 'publisher': 'DU', 'year': 1918})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eli-gov-pl/get-act", {
  "pos": 10,
  "publisher": "DU",
  "year": 1918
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
	result, err := c.Run(ctx, "eli-gov-pl/get-act", sandbase.Params{
		"pos": 10,
		"publisher": "DU",
		"year": 1918,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eli-gov-pl/get-act` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pos` | number | yes | Position number within the journal year.  |
| `year` | number | yes | Publication year.  |
| `publisher` | string | yes | Publisher code (DU or MP).  |

## Details

This API retrieves detailed metadata, legal validity status, keywords, and official document links for a specific Polish legislative act. Requests require the publisher code, publication year, and journal position number.

### Use cases

- Check whether a specific Polish act is currently active or repealed via its in-force status.
- Retrieve direct URLs to the official PDF or HTML text of a known statute or decree.
- Populate legal database records with publication dates, entry-into-force dates, and official journal citations.
- Extract assigned subject keywords to categorize and index historical or current Polish legislation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eli-gov-pl/get-act" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pos": 10, "publisher": "DU", "year": 1918}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `pos` | number | Yes | Position number within the journal year. |
| `publisher` | string | Yes | Publisher code (DU or MP). |
| `year` | number | Yes | Publication year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "act_type": "Dekret",
  "announcement_date": "1918-02-22",
  "change_date": "2020-09-23T13:37:01",
  "display_address": "Dz.U. 1918 nr 5 poz. 10",
  "eli": "DU/1918/10",
  "entry_into_force": "1918-05-15",
  "has_html": false,
  "has_pdf": true,
  "html_url": null,
  "in_force": "NOT_IN_FORCE",
  "keywords": [
    "komornicy"
  ],
  "pdf_url": "https://api.sejm.gov.pl/eli/acts/DU/1918/10/text.pdf",
  "pos": 10,
  "promulgation": "1918-05-15",
  "publisher": "DU",
  "source_url": "https://api.sejm.gov.pl/eli/acts/DU/1918/10",
  "status": "bez statusu",
  "title": "Dekret Rady Regencyjnej Królestwa Polskiego w przedmiocie przepisów dla komorników",
  "web_url": "https://eli.gov.pl/eli/DU/1918/10/ogl",
  "year": 1918
}
```

### Response fields

| Field | Meaning |
|---|---|
| `eli` | European Legislation Identifier string for the act, structured as publisher/year/position. |
| `title` | Official full title of the legal act. |
| `act_type` | Formal legal category of the document, such as Dekret, Ustawa, or Rozporządzenie. |
| `display_address` | Formatted Polish legal citation indicating journal, year, issue number, and position. |
| `in_force` | Current legal validity status code, such as NOT_IN_FORCE. |
| `announcement_date` | Date the act was formally announced, in YYYY-MM-DD format. |
| `entry_into_force` | Date on which the act took legal effect, in YYYY-MM-DD format. |
| `pdf_url` | Direct URL to download the official PDF publication, or null if unavailable. |
| `keywords[]` | Topical keyword or subject term assigned to classify the act. |

### Notes

- The publisher parameter accepts official journal codes, primarily DU (Dziennik Ustaw) or MP (Monitor Polski).
- Document availability is signaled by has_pdf and has_html booleans; when false, the corresponding URL field returns null.
- If the publication year and position are unknown, locate them first using [eli-gov-pl/search-acts](search-acts.md).
- To inspect incoming and outgoing legal relationships or amendments for the retrieved act, use [eli-gov-pl/get-references](get-references.md).
- Data comes from Poland European Legislation Identifier and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eli-gov-pl/get-act.json`](../../../catalog/models/eli-gov-pl/get-act.json) · Store page: https://www.sandbase.ai/model/eli-gov-pl/get-act
