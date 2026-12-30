# CNIL France Data Protection Authority Get Article API: pricing, parameters and code examples

`cnil-fr/get-article` · data API · CNIL France Data Protection Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnil-france-data-protection-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnil-fr%2Fget-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a specific cnil.fr GDPR guidance page or announcement.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnil-fr/get-article", "url": "https://www.cnil.fr/fr/decisions-automatisees-quelles-regles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnil-fr/get-article', {'url': 'https://www.cnil.fr/fr/decisions-automatisees-quelles-regles'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnil-fr/get-article", {
  "url": "https://www.cnil.fr/fr/decisions-automatisees-quelles-regles"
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
	result, err := c.Run(ctx, "cnil-fr/get-article", sandbase.Params{
		"url": "https://www.cnil.fr/fr/decisions-automatisees-quelles-regles",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnil-fr/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Canonical https://www.cnil.fr/... URL.  |

## Details

This API retrieves the full text and metadata of an article published on the official French Data Protection Authority (CNIL) website. It requires a single parameter, the canonical URL of the target guidance, news, or enforcement page.

### Use cases

- Extracting full GDPR compliance guidelines for ingestion into internal legal knowledge bases.
- Ingesting the full text of regulatory announcements identified through news or sanction feeds.
- Archiving official CNIL statements and regulatory interpretations for audit and compliance tracking.
- Powering legal research tools that index French data protection authority publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnil-fr/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.cnil.fr/fr/decisions-automatisees-quelles-regles"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Canonical https://www.cnil.fr/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "11 décembre 2026\n\nVous utilisez un logiciel pour trier des candidatures, attribuer des aides ou orienter des usagers ? Le RGPD encadre les décisions prises s...",
  "summary": "Décisions automatisées : comprendre le champ d’application de l’article 22 du RGPD Les algorithmes peuvent être utilisés pour classer des dossiers, calculer ...",
  "title": "Algorithmes et décisions : comment savoir si les règles relatives aux décisions automatisées s’appliquent ?",
  "url": "https://www.cnil.fr/fr/decisions-automatisees-quelles-regles"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline or title of the published CNIL article. |
| `summary` | A brief overview or abstract summarizing the article contents. |
| `body` | The full text content of the article, formatted with newline characters between paragraphs and sections. |
| `url` | The canonical URL of the CNIL page that was fetched. |

### Notes

- The input `url` must be a valid, canonical URL starting with `https://www.cnil.fr/`.
- Target article URLs can be obtained from listing endpoints such as [cnil-fr/list-news](list-news.md) or [cnil-fr/list-sanctions](list-sanctions.md).
- Content in `body` is provided as clean plain text with section headings and paragraphs separated by newlines.
- Data comes from CNIL France Data Protection Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnil-fr/get-article.json`](../../../catalog/models/cnil-fr/get-article.json) · Store page: https://www.sandbase.ai/model/cnil-fr/get-article
