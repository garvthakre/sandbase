# Service-Public.fr Search Procedures API: pricing, parameters and code examples

`service-public-gouv-fr/search-procedures` · data API · Service-Public.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/service-public-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=service-public-gouv-fr%2Fsearch-procedures#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding official French government procedures, online forms, simulators, or démarches en ligne by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fsearch-procedures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fsearch-procedures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "service-public-gouv-fr/search-procedures", "query": "passeport"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('service-public-gouv-fr/search-procedures', {'query': 'passeport'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("service-public-gouv-fr/search-procedures", {
  "query": "passeport"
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
	result, err := c.Run(ctx, "service-public-gouv-fr/search-procedures", sandbase.Params{
		"query": "passeport",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/service-public-gouv-fr/search-procedures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 15).  |
| `query` | string | yes | Search keyword in French (e.g. passeport, impots, carte grise).  |
| `portal` | string |  | Target portal: particuliers (default) or entreprendre (businesses).  |
| `type_filter` | string |  | Optional filter by online tool or form type.  |

## Details

This API searches French administrative procedures, online services (téléservices), Cerfa forms, simulators, and templates across the official Service-Public portals. It requires a French keyword query and accepts optional parameters to specify the target portal, filter by tool type, or adjust the result limit.

### Use cases

- Locate official French online forms and Cerfa documents matching a user's search term.
- Retrieve direct links to government simulators and administrative appointment booking portals.
- Help citizens find step-by-step procedures for official identity documents like passports or ID cards.
- Direct business owners to relevant registration and tax procedures on the entreprendre portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/service-public-gouv-fr/search-procedures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "passeport"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 15). |
| `portal` | string | No | Target portal: particuliers (default) or entreprendre (businesses). |
| `query` | string | Yes | Search keyword in French (e.g. passeport, impots, carte grise). |
| `type_filter` | string | No | Optional filter by online tool or form type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "category": "Démarches en ligne",
      "id": "R49796",
      "title": "Déclarer la réception de son passeport",
      "url": "https://www.service-public.gouv.fr/particuliers/vosdroits/R49796"
    }
  ],
  "portal": "particuliers",
  "query": "passeport",
  "returned": 15,
  "total_count": 18,
  "url": "https://www.service-public.gouv.fr/particuliers/recherche?keyword=passeport"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of procedures, forms, or online tools matching the search query. |
| `items[].id` | Official alphanumeric identifier assigned to the administrative procedure or resource. |
| `items[].title` | Title of the administrative procedure, service, or form in French. |
| `items[].category` | Classification of the item, such as 'Démarches en ligne' or 'Outils de recherche'. |
| `items[].url` | Canonical web address to the procedure page on service-public.gouv.fr. |
| `portal` | Target audience portal searched, either 'particuliers' or 'entreprendre'. |
| `query` | Search keyword string submitted in the request. |
| `returned` | Number of result items included in the current response. |
| `total_count` | Total number of matching procedures found across the selected portal. |
| `url` | Full web search URL on service-public.gouv.fr corresponding to the query. |

### Notes

- Search queries must be submitted in French (e.g., 'passeport', 'carte grise').
- Results default to 15 items and can be adjusted using the 'limit' parameter.
- Use 'portal' to switch between citizen services ('particuliers') and business procedures ('entreprendre').
- To look up local administrative offices or contact details instead of procedures, use the [service-public-gouv-fr/search-directory](search-directory.md) API.
- Data comes from Service-Public.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/service-public-gouv-fr/search-procedures.json`](../../../catalog/models/service-public-gouv-fr/search-procedures.json) · Store page: https://www.sandbase.ai/model/service-public-gouv-fr/search-procedures
