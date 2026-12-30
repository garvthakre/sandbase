# CNIL France Data Protection Authority List Sanctions API: pricing, parameters and code examples

`cnil-fr/list-sanctions` · data API · CNIL France Data Protection Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnil-france-data-protection-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnil-fr%2Flist-sanctions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Researching CNIL GDPR fines, injunctions, enforcement trends, and Legifrance deliberation links by year or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Flist-sanctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Flist-sanctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnil-fr/list-sanctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnil-fr/list-sanctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnil-fr/list-sanctions", {});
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
	result, err := c.Run(ctx, "cnil-fr/list-sanctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnil-fr/list-sanctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional 4-digit year filter (e.g. 2026, 2025).  |
| `limit` | number |  | Maximum sanctions to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter across entity type, breaches, and decision.  |

## Details

This API lists published GDPR enforcement sanctions issued by France's Data Protection Authority (CNIL). It returns details such as decision dates, targeted entity categories, cited legal breaches, fine amounts or injunctions, and links to official Legifrance deliberations. Requests accept optional parameters for keyword matching, year filtering, and result limits.

### Use cases

- Track historical GDPR penalty amounts and enforcement actions issued by the CNIL.
- Monitor specific categories of data protection breaches across French telecommunications and other industries.
- Retrieve direct Legifrance deliberation URLs to read the full legal texts of enforcement decisions.
- Analyze annual trends and sanction frequencies for data protection compliance research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnil-fr/list-sanctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum sanctions to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive keyword filter across entity type, breaches, and decision. |
| `year` | number | No | Optional 4-digit year filter (e.g. 2026, 2025). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "breaches": "Durée de conservation Défaut de sécurité des données Obligation de communiquer une violation de données aux personnes concernées",
      "date": "08/01/2026",
      "decision": "Amende administrative de 27 millions d'euros et injonction Voir la délibération",
      "deliberation_url": "https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000053352594",
      "entity_type": "OPÉRATEUR DE TÉLÉPHONIE MOBILE",
      "year": 2026
    }
  ],
  "source_url": "https://www.cnil.fr/fr/les-sanctions-prononcees-par-la-cnil"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of sanction records returned in the current response. |
| `source_url` | The official CNIL webpage URL from which the sanctions list was retrieved. |
| `items[]` | Array of sanction enforcement records. |
| `items[].breaches` | Text summary in French listing the primary legal and regulatory violations identified by the CNIL. |
| `items[].date` | Date the sanction or decision was issued, formatted as DD/MM/YYYY. |
| `items[].decision` | Description of the penalty or enforcement measure, including administrative fine amounts and injunctions. |
| `items[].deliberation_url` | Direct URL to the official deliberation document on Legifrance, or null if no link is published. |
| `items[].entity_type` | Classification or business sector of the sanctioned organization or individual. |
| `items[].year` | Four-digit calendar year in which the sanction was pronounced. |

### Notes

- The `limit` parameter defaults to 25 and allows a maximum value of 100 records per request.
- The `query` filter searches case-insensitively across the entity type, breaches, and decision text fields.
- To track related regulatory announcements and legal updates from the authority, use [cnil-fr/list-news](list-news.md).
- Data comes from CNIL France Data Protection Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnil-fr/list-sanctions.json`](../../../catalog/models/cnil-fr/list-sanctions.json) · Store page: https://www.sandbase.ai/model/cnil-fr/list-sanctions
