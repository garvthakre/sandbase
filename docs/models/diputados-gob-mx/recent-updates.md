# Cámara de Diputados LeyesBiblio Recent Updates API: pricing, parameters and code examples

`diputados-gob-mx/recent-updates` · data API · Cámara de Diputados LeyesBiblio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/c-mara-de-diputados-leyesbiblio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=diputados-gob-mx%2Frecent-updates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find out when a law changed recently and what the change touched, before pulling the article text; or list every DOF publication the library recorded in a given year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Frecent-updates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Frecent-updates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "diputados-gob-mx/recent-updates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('diputados-gob-mx/recent-updates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("diputados-gob-mx/recent-updates", {});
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
	result, err := c.Run(ctx, "diputados-gob-mx/recent-updates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/diputados-gob-mx/recent-updates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string |  | Keep only entries that link this law code's reform page (e.g. `lisr`, `cpeum`). Pattern: ^[A-Za-z0-9_-]{1,40}$.  |
| `year` | string |  | Four-digit year from 2004, or `ultima` (default) for the current year's page. Pattern: ^(20[0-9]{2}\|ultima)$.  |
| `query` | string |  | Keep only entries whose title or summary contains this text (case- and accent-insensitive).  |

## Details

This API returns a chronological list of legislative updates, reforms, additions, and repeals recorded by the Mexican Cámara de Diputados LeyesBiblio library for a given year or the current period. It accepts optional filters to narrow results by law identifier, search query, or target year.

### Use cases

- Monitor recently published legal reforms in the Diario Oficial de la Federación for the current year.
- Check whether a specific Mexican law has undergone updates before requesting its full article text.
- Track legislative activity regarding specific topics across titles and reform summaries using text search.
- Compile a historical audit of all regulations and laws modified during a designated calendar year back to 2004.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/diputados-gob-mx/recent-updates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | Keep only entries that link this law code's reform page (e.g. `lisr`, `cpeum`). Pattern: ^[A-Za-z0-9_-]{1,40}$. |
| `query` | string | No | Keep only entries whose title or summary contains this text (case- and accent-insensitive). |
| `year` | string | No | Four-digit year from 2004, or `ultima` (default) for the current year's page. Pattern: ^(20[0-9]{2}/ultima)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": null,
  "count": 308,
  "observed_at_ms": 1798437455435,
  "query": null,
  "source_url": "https://www.diputados.gob.mx/LeyesBiblio/actual/ultima.htm",
  "total_entries": 308,
  "updates": [
    {
      "code": "lfda",
      "date": "2026-12-18",
      "kind": "reforma",
      "summary": "LEY Federal del Derecho de Autor, se reforman los incisos a) y b) de la fracci�n I del art�culo 114 Octies y se adicionan un inciso c) a la fracci�n I del ar...",
      "title": "LEY Federal del Derecho de Autor",
      "url": "https://www.diputados.gob.mx/LeyesBiblio/ref/lfda.htm"
    }
  ],
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of legislative update entries returned in the current response. |
| `total_entries` | The total count of legislative updates available for the specified year or filter criteria. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the source library page was captured. |
| `source_url` | The exact URL of the LeyesBiblio web page from which the update entries were extracted. |
| `updates[].code` | The unique law identifier string when available (such as `lfda`), or `null` if the entry does not link to an individual reform page. |
| `updates[].date` | The publication date of the legal modification in YYYY-MM-DD format. |
| `updates[].kind` | The category of legislative action performed, such as `reforma`. |
| `updates[].summary` | A short summary describing the specific articles, clauses, or sections added, amended, or repealed. |
| `updates[].title` | The official title of the law, code, or regulation that was affected. |
| `updates[].url` | The destination URL pointing to the regulation document or reform detail page on diputados.gob.mx. |

### Notes

- The `year` parameter accepts either a four-digit year from `2004` onward or `ultima` to fetch the current year's updates.
- The `query` parameter performs case-insensitive and accent-insensitive matching across both the `title` and `summary` fields.
- Once an update identifies a modified law via `updates[].code`, detailed historical reform texts can be retrieved using [diputados-gob-mx/law-reforms](law-reforms.md), or current text via [diputados-gob-mx/law-articles](law-articles.md).
- Data comes from Cámara de Diputados LeyesBiblio and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/diputados-gob-mx/recent-updates.json`](../../../catalog/models/diputados-gob-mx/recent-updates.json) · Store page: https://www.sandbase.ai/model/diputados-gob-mx/recent-updates
