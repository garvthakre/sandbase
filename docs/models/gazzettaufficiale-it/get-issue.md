# Italian Official Gazette Issue Table of Contents API: pricing, parameters and code examples

`gazzettaufficiale-it/get-issue` · data API · Italian Official Gazette · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/italian-official-gazette.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gazzettaufficiale-it%2Fget-issue#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting the full table of contents of a specific Gazzetta Ufficiale issue.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Fget-issue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Fget-issue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gazzettaufficiale-it/get-issue", "url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gazzettaufficiale-it/get-issue', {'url': 'https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gazzettaufficiale-it/get-issue", {
  "url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html"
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
	result, err := c.Run(ctx, "gazzettaufficiale-it/get-issue", sandbase.Params{
		"url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gazzettaufficiale-it/get-issue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | ELI issue summary URL (e.g. 'https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html').  |

## Details

This API retrieves the full table of contents for a specific issue of the Italian Official Gazette (Gazzetta Ufficiale). It takes an ELI issue summary URL as input and returns a list of all acts published within that issue along with their identifiers, titles, and detail links.

### Use cases

- Extracting all legislative decrees and presidential orders published in a specific issue of the Gazzetta Ufficiale.
- Mapping redational codes (codice redazionale) to complete act titles for archival indexing.
- Collecting direct detail URLs for batch processing through downstream legal parsers.
- Auditing daily or periodic publications to track government announcements released on a specific date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gazzettaufficiale-it/get-issue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | ELI issue summary URL (e.g. 'https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acts": [
    {
      "codice_redazionale": "26G00250",
      "publication_date": "2026-12-17",
      "title": "DECRETO DEL PRESIDENTE DELLA REPUBBLICA 16 luglio 2026, n. 233",
      "url": "https://www.gazzettaufficiale.it/atto/serie_generale/caricaDettaglioAtto/originario?atto.dataPubblicazioneGazzetta=2026-12-17&atto.codiceRedazionale=26G00250..."
    }
  ],
  "url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/17/293/SG/html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `url` | The ELI issue summary URL requested for the lookup. |
| `acts` | An array containing every act published in the specified gazette issue. |
| `acts[].codice_redazionale` | The official editorial identifier assigned to the act within the issue. |
| `acts[].publication_date` | The date the act was published, formatted as YYYY-MM-DD. |
| `acts[].title` | The formal title and heading of the published legal act. |
| `acts[].url` | The direct URL to view the complete original text of the act on the Gazzetta Ufficiale website. |

### Notes

- The input `url` must be a valid ELI issue summary web address matching the standard pattern (e.g., `https://www.gazzettaufficiale.it/eli/gu/YYYY/MM/DD/ISSUE/SERIES/html`).
- Individual act details from `acts[].url` or `acts[].codice_redazionale` can be fetched using [gazzettaufficiale-it/get-act](get-act.md).
- If an issue contains no published acts or the target URL points to an unindexed gazette, the `acts` array will be empty.
- Data comes from Italian Official Gazette and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gazzettaufficiale-it/get-issue.json`](../../../catalog/models/gazzettaufficiale-it/get-issue.json) · Store page: https://www.sandbase.ai/model/gazzettaufficiale-it/get-issue
