# bioRxiv & medRxiv Preprint Metadata API: pricing, parameters and code examples

`biorxiv/get-preprint` · data API · bioRxiv & medRxiv · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/biorxiv-medrxiv.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=biorxiv%2Fget-preprint#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a bioRxiv or medRxiv DOI and need its title, authors, abstract, category, license, JATS XML link and version history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=biorxiv%2Fget-preprint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=biorxiv%2Fget-preprint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "biorxiv/get-preprint", "doi": "10.1101/2024.12.31.630767"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('biorxiv/get-preprint', {'doi': '10.1101/2024.12.31.630767'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("biorxiv/get-preprint", {
  "doi": "10.1101/2024.12.31.630767"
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
	result, err := c.Run(ctx, "biorxiv/get-preprint", sandbase.Params{
		"doi": "10.1101/2024.12.31.630767",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/biorxiv/get-preprint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string | yes | Preprint DOI (e.g. '10.1101/2024.12.31.630767') or bioRxiv/medRxiv content URL.  |
| `server` | string |  | Preprint server to query (default 'biorxiv').  |

## Details

This API retrieves complete metadata and revision history for a single preprint published on bioRxiv or medRxiv. It requires a preprint DOI or content URL, along with an optional server parameter to designate the host platform.

### Use cases

- Fetching the full abstract and author list of a preprint by its DOI.
- Obtaining the direct JATS XML source URL for automated text mining and structured parsing.
- Reviewing the chronological posting dates and updates across all submitted versions of a study.
- Checking whether a preprint has been linked to a peer-reviewed journal publication DOI.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/biorxiv/get-preprint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.1101/2024.12.31.630767"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | Yes | Preprint DOI (e.g. '10.1101/2024.12.31.630767') or bioRxiv/medRxiv content URL. |
| `server` | string | No | Preprint server to query (default 'biorxiv'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "doi": "10.1101/2024.12.31.630767",
  "latest": {
    "abstract": "Epilepsy is a debilitating neurological disorder characterized by recurrent seizures, affecting millions of patients worldwide. Retrospective studies in Temp...",
    "author_corresponding": "Alberto Javier Ramos",
    "author_corresponding_institution": "CONICET",
    "authors": "Gomez Cuautle, D. D.; Rossi, A. R.; Villarreal, A.; D Alessio, L.; Ramos, A. J.",
    "category": "neuroscience",
    "date": "2025-01-01",
    "doi": "10.1101/2024.12.31.630767",
    "jatsxml_url": "https://www.biorxiv.org/content/early/2025/01/01/2024.12.31.630767.source.xml",
    "license": "cc_no",
    "published_doi": null,
    "server": "bioRxiv",
    "title": "Persistent DNA methylation and downregulation of homeostatic genes in astrocytes after pilocarpine-induced status epilepticus: Implications for epileptogenesis",
    "type": "new results",
    "version": 1
  },
  "server": "biorxiv",
  "versions": [
    {
      "abstract": "Epilepsy is a debilitating neurological disorder characterized by recurrent seizures, affecting millions of patients worldwide. Retrospective studies in Temp...",
      "author_corresponding": "Alberto Javier Ramos",
      "author_corresponding_institution": "CONICET",
      "authors": "Gomez Cuautle, D. D.; Rossi, A. R.; Villarreal, A.; D Alessio, L.; Ramos, A. J.",
      "category": "neuroscience",
      "date": "2025-01-01",
      "doi": "10.1101/2024.12.31.630767",
      "jatsxml_url": "https://www.biorxiv.org/content/early/2025/01/01/2024.12.31.630767.source.xml",
      "license": "cc_no",
      "published_doi": null,
      "server": "bioRxiv",
      "title": "Persistent DNA methylation and downregulation of homeostatic genes in astrocytes after pilocarpine-induced status epilepticus: Implications for epileptogenesis",
      "type": "new results",
      "version": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The Digital Object Identifier (DOI) of the queried preprint. |
| `server` | The preprint repository name, such as 'biorxiv' or 'medrxiv'. |
| `latest.title` | The title of the most recently posted version of the preprint. |
| `latest.abstract` | The full abstract text of the latest version. |
| `latest.authors` | A semicolon-separated string of author names. |
| `latest.date` | The posting date of the latest version in YYYY-MM-DD format. |
| `latest.jatsxml_url` | Direct URL to download the preprint full text in JATS XML format. |
| `latest.published_doi` | The DOI of the journal-published version, or null if not yet linked. |
| `latest.version` | The sequential integer version number of the latest submission. |
| `versions[].date` | The date when a specific revision was posted, in YYYY-MM-DD format. |

### Notes

- The 'doi' field accepts either raw DOIs (such as '10.1101/2024.12.31.630767') or complete bioRxiv/medRxiv article URLs.
- The 'server' parameter defaults to 'biorxiv'; set this to 'medrxiv' when querying medical preprints.
- To look up publication details when a preprint transitions to a journal, see [biorxiv/get-published-version](get-published-version.md).
- Data comes from bioRxiv & medRxiv and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/biorxiv/get-preprint.json`](../../../catalog/models/biorxiv/get-preprint.json) · Store page: https://www.sandbase.ai/model/biorxiv/get-preprint
