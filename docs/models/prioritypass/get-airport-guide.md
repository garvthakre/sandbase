# Priority Pass lounge directory, Get Airport Guide API: pricing, parameters and code examples

`prioritypass/get-airport-guide` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Fget-airport-guide#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Terminal-level guidance for an airport that has a Priority Pass guide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-airport-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-airport-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/get-airport-guide", "slug": "london-heathrow"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/get-airport-guide', {'slug': 'london-heathrow'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/get-airport-guide", {
  "slug": "london-heathrow"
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
	result, err := c.Run(ctx, "prioritypass/get-airport-guide", sandbase.Params{
		"slug": "london-heathrow",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/get-airport-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Guide slug, e.g. london-heathrow. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `locale` | string |  | Site locale prefix; default en-GB.  |

## Details

This API retrieves a detailed guide for a specific airport, including its IATA code, location, hero image, and terminal-by-terminal text content. It requires an airport guide slug and optionally accepts a locale identifier to return localized content.

### Use cases

- Displaying terminal-specific descriptions and overviews in travel booking applications.
- Enriching flight itinerary details with local airport navigation notes for passengers.
- Populating offline travel guides with structured airport and terminal information.
- Supplying terminal context to customer support agents resolving passenger wayfinding inquiries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/get-airport-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "london-heathrow"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Site locale prefix; default en-GB. |
| `slug` | string | Yes | Guide slug, e.g. london-heathrow. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport_code": "LHR",
  "airport_location": "London, United Kingdom",
  "image_url": "https://images.ctfassets.net/8xe045a85o8w/UtojkVEMyFgYnIjM9Olh1/406b4db0d8e8b4b39ea82ca8e7c7109b/Airport-Guides-London-Heathrow.webp",
  "locale": "en-GB",
  "name": "Heathrow Airport Guide | London Heathrow",
  "observed_at_ms": 1798473127273,
  "sections": [
    {
      "text": "About London Heathrow Airport (LHR)\n\nLondon Heathrow Airport (LHR), often searched as \"LHR London Heathrow\" and \"Heathrow London Airport\", is the UK's larges...",
      "title": "Overview"
    }
  ],
  "slug": "london-heathrow",
  "url": "https://www.prioritypass.com/en-GB/airport-guides/london-heathrow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airport_code` | The 3-letter IATA code identifying the airport. |
| `airport_location` | The city and country where the airport is situated, formatted as a string. |
| `image_url` | Direct URL to the guide's featured banner or header image. |
| `locale` | The locale code of the returned content, such as 'en-GB'. |
| `name` | The full title of the airport guide. |
| `observed_at_ms` | The timestamp indicating when the guide data was captured, in milliseconds since the Unix epoch. |
| `sections[]` | A list containing individual topic sections of the airport guide, such as the general overview or terminal-specific information. |
| `sections[].title` | The heading of the guide section, such as 'Overview' or 'Terminal 2'. |
| `sections[].text` | The plain-text content of the section with original formatting converted into newlines. |
| `url` | The canonical URL to the web page for this airport guide. |

### Notes

- The `slug` parameter must match the hyphenated format `^[a-z0-9]+(-[a-z0-9]+)*$` and can be derived from the `airport_guide_url` field returned by [prioritypass/list-airport-lounges](list-airport-lounges.md).
- If the `locale` parameter is not provided, it defaults to `en-GB`.
- Rich text in guide sections is flattened into plain text containing standard `\n` newline characters.
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/get-airport-guide.json`](../../../catalog/models/prioritypass/get-airport-guide.json) · Store page: https://www.sandbase.ai/model/prioritypass/get-airport-guide
