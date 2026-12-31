# bioRxiv & medRxiv Published Version Details API: pricing, parameters and code examples

`biorxiv/get-published-version` · data API · bioRxiv & medRxiv · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/biorxiv-medrxiv.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biorxiv%2Fget-published-version#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a preprint DOI and want to check whether it was published in a journal and get the published DOI and journal name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biorxiv%2Fget-published-version#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biorxiv%2Fget-published-version#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biorxiv/get-published-version", "doi": "10.1101/2024.07.18.604214"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biorxiv/get-published-version', {'doi': '10.1101/2024.07.18.604214'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biorxiv/get-published-version", {
  "doi": "10.1101/2024.07.18.604214"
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
	result, err := c.Run(ctx, "biorxiv/get-published-version", sandbase.Params{
		"doi": "10.1101/2024.07.18.604214",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/biorxiv/get-published-version` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string | yes | Preprint DOI (e.g. '10.1101/2024.07.18.604214') or preprint URL.  |
| `server` | string |  | Preprint server to query (default 'biorxiv').  |

## Details

This API retrieves the peer-reviewed journal publication record linked to a bioRxiv or medRxiv preprint. It requires a preprint DOI or URL, with an optional parameter to specify the preprint server. The response provides both the original preprint details and the published paper's DOI, journal name, and publication date.

### Use cases

- Verify if a cited preprint has subsequently been published in a peer-reviewed journal.
- Update reference management databases with published journal DOIs and citation details.
- Track publication rates and outcomes for preprints associated with specific research institutions.
- Automate link redirects from preprint repositories to finalized publisher versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biorxiv/get-published-version" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.1101/2024.07.18.604214"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | Yes | Preprint DOI (e.g. '10.1101/2024.07.18.604214') or preprint URL. |
| `server` | string | No | Preprint server to query (default 'biorxiv'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "preprint_abstract": "It remains unclear why unilateral proximal carotid artery occlusion (UCAO) causes benign oligemia, without progressing to cerebral infarction, in mice, yet l...",
  "preprint_author_corresponding": "Dong-Eog Kim",
  "preprint_author_corresponding_institution": "Dongguk University Ilsan Hospital",
  "preprint_authors": "Kim, H.; Chung, J.; Kang, J. W.; Schellingerhout, D.; Lee, S. J.; Jang, H. J.; Park, I.; Kim, T.; Gwak, D.-S.; Lee, J. S.; Hong, S.-H.; Je, K.-H.; Bae, H.-J....",
  "preprint_category": "neuroscience",
  "preprint_date": "2024-07-22",
  "preprint_doi": "10.1101/2024.07.18.604214",
  "preprint_platform": "bioRxiv",
  "preprint_title": "Inhibition of nitric oxide synthase transforms carotid occlusion-mediated benign oligemia into de novo large cerebral infarction",
  "published_date": "2025-01-01",
  "published_doi": "10.7150/thno.104132",
  "published_journal": "Theranostics"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `preprint_doi` | The Digital Object Identifier (DOI) of the preprint. |
| `preprint_title` | The title of the paper as submitted to the preprint server. |
| `preprint_date` | The posting date of the preprint in YYYY-MM-DD format. |
| `preprint_category` | The academic field or subject category assigned to the preprint. |
| `preprint_author_corresponding` | The primary corresponding author listed on the preprint. |
| `published_doi` | The Digital Object Identifier (DOI) of the peer-reviewed journal article. |
| `published_journal` | The name of the peer-reviewed journal that published the paper. |
| `published_date` | The publication date of the journal article in YYYY-MM-DD format. |

### Notes

- The `doi` parameter accepts either a standard preprint DOI string (e.g., '10.1101/2024.07.18.604214') or a complete preprint URL.
- The `server` parameter defaults to 'biorxiv' and should be set to 'medrxiv' when querying medical preprints.
- To retrieve general preprint metadata without journal publication status, use [biorxiv/get-preprint](get-preprint.md).
- Data comes from bioRxiv & medRxiv and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biorxiv/get-published-version.json`](../../../catalog/models/biorxiv/get-published-version.json) · Store page: https://www.sandbase.ai/model/biorxiv/get-published-version
