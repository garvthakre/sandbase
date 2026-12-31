# Service-Public.fr Guide Details API: pricing, parameters and code examples

`service-public-gouv-fr/get-guide` · data API · Service-Public.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/service-public-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=service-public-gouv-fr%2Fget-guide#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Extracting the title, verification date, breadcrumbs, full procedure text, online service links, and legal references from a Service-Public vosdroits page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fget-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Fget-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "service-public-gouv-fr/get-guide", "id": "F14929"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('service-public-gouv-fr/get-guide', {'id': 'F14929'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("service-public-gouv-fr/get-guide", {
  "id": "F14929"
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
	result, err := c.Run(ctx, "service-public-gouv-fr/get-guide", sandbase.Params{
		"id": "F14929",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/service-public-gouv-fr/get-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Service-Public document ID (e.g. F14929, N360, R49796). Pattern: ^[A-Za-z][0-9]{1,10}$.  |
| `url` | string |  | Full service-public.gouv.fr or entreprendre.service-public.gouv.fr URL. Pattern: ^https?://.  |
| `portal` | string |  | Portal to resolve id against (default particuliers).  |
| `max_chars` | number |  | Maximum body characters to return (default 12000).  |

## Details

This API retrieves the full content of French administrative procedure sheets, topic dossiers, or online service pages from Service-Public.fr. It accepts either an official document identifier (such as F14929, N360, or R49796) or a full page URL.

### Use cases

- Extracting step-by-step instructions and required documents for specific French administrative procedures.
- Retrieving direct links to official online services and portals for public administrative requests.
- Checking the legal references and Légifrance articles backing a public administration guide.
- Verifying the publication date and departmental verification status of an administrative fact sheet.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/service-public-gouv-fr/get-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "F14929"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Service-Public document ID (e.g. F14929, N360, R49796). Pattern: ^[A-Za-z][0-9]{1,10}$. |
| `max_chars` | number | No | Maximum body characters to return (default 12000). |
| `portal` | string | No | Portal to resolve id against (default particuliers). |
| `url` | string | No | Full service-public.gouv.fr or entreprendre.service-public.gouv.fr URL. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "À l'étranger\n\nLa démarche par étapes\n\n1Choisir le lieu où vous ferez la démarche et, en général, prendre rendez-vous\n\nLe lieu de la demande ne dépend pas de ...",
  "breadcrumb": [
    "Accueil"
  ],
  "chars": 11149,
  "id": "F14929",
  "legal_references": [
    {
      "title": "Code général des impôts : articles 953 à 955",
      "url": "https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006179981/"
    }
  ],
  "modified_date": "2026-04-08",
  "online_services": [
    {
      "id": "R63716",
      "title": "Rechercher un rendez-vous pour une demande de passeport",
      "url": "https://www.service-public.gouv.fr/particuliers/vosdroits/R63716"
    }
  ],
  "summary": "Pour demander un passeport, il faut se rendre dans une mairie équipée avec les documents justificatifs. Une pré-demande peut être faite sur internet.",
  "title": "Passeport d'un majeur : première demande",
  "truncated": false,
  "url": "https://www.service-public.gouv.fr/particuliers/vosdroits/F14929",
  "verified_at": "Vérifié le 08 avril 2026 - Service Public / Direction de l'information légale et administrative (Premier ministre), Ministère chargé de l'intérieur"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique Service-Public document identifier, such as F14929. |
| `title` | The primary heading or title of the administrative procedure sheet. |
| `summary` | A brief introductory synopsis explaining the procedure. |
| `body` | The full textual content and instructions for the procedure. |
| `chars` | The total character count of the returned body text. |
| `truncated` | Boolean flag indicating whether the body was truncated by the max_chars parameter. |
| `modified_date` | The ISO 8601 date (YYYY-MM-DD) when the document was last updated. |
| `online_services[].url` | The direct URL to an associated online procedure or form. |
| `legal_references[].url` | The external URL pointing to the legal source on Légifrance. |
| `breadcrumb[]` | An ordered list of navigation path categories leading to this document. |

### Notes

- You must specify the target document using either the `id` pattern (`^[A-Za-z][0-9]{1,10}$`) or a complete `url`.
- Use `max_chars` to constrain the length of the `body` field; when truncated, the `truncated` field is set to `true`.
- To find document identifiers prior to fetching, search for administrative guides using [service-public-gouv-fr/search-procedures](search-procedures.md).
- Data comes from Service-Public.fr and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/service-public-gouv-fr/get-guide.json`](../../../catalog/models/service-public-gouv-fr/get-guide.json) · Store page: https://www.sandbase.ai/model/service-public-gouv-fr/get-guide
