# Italian Official Gazette List Latest Acts API: pricing, parameters and code examples

`gazzettaufficiale-it/list-latest-acts` · data API · Italian Official Gazette · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/italian-official-gazette.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gazzettaufficiale-it%2Flist-latest-acts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing or filtering the latest decrees, laws, court rulings, EU regulations, regional laws, or public procurement notices published in the Italian Official Gazette.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Flist-latest-acts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gazzettaufficiale-it%2Flist-latest-acts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gazzettaufficiale-it/list-latest-acts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gazzettaufficiale-it/list-latest-acts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gazzettaufficiale-it/list-latest-acts", {});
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
	result, err := c.Run(ctx, "gazzettaufficiale-it/list-latest-acts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gazzettaufficiale-it/list-latest-acts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of acts to return (default 15).  |
| `query` | string |  | Optional case-insensitive keyword filter applied to act title and summary.  |
| `series` | string |  | Official Gazette series code: 'SG' (Serie Generale, default), 'S1' (Corte Costituzionale), 'S2' (Unione Europea), 'S3' (Regioni), 'S4' (Concorsi ed esami), or 'S5' (Contratti Pubblici).  |

## Details

This API returns the latest acts published in the Italian Official Gazette (Gazzetta Ufficiale) across its six official series feeds. It accepts an optional series identifier, a keyword search query, and a result limit to return matching legal entries.

### Use cases

- Monitoring newly published national decrees and ministerial acts in the general series.
- Tracking public procurement and tender announcements published in series S5 (Contratti Pubblici).
- Filtering regional regulations and statutory updates in series S3 by keyword.
- Receiving notifications for Constitutional Court rulings published under series S1.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gazzettaufficiale-it/list-latest-acts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of acts to return (default 15). |
| `query` | string | No | Optional case-insensitive keyword filter applied to act title and summary. |
| `series` | string | No | Official Gazette series code: 'SG' (Serie Generale, default), 'S1' (Corte Costituzionale), 'S2' (Unione Europea), 'S3' (Regioni), 'S4' (Concorsi ed esami), or 'S5' (Contratti Pubblici). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://www.gazzettaufficiale.it/rss/SG",
  "issue_description": "Gazzetta Ufficiale - Serie Generale n. 299 del 24-12-2026",
  "issue_title": "Gazzetta Ufficiale - Serie Generale - Sommario",
  "issue_url": "https://www.gazzettaufficiale.it/eli/gu/2026/12/24/299/SG/html",
  "items": [
    {
      "codice_redazionale": "26A06665",
      "published_at": "Thu, 24 Dec 2026 15:11:45 GMT",
      "summary": "Modifiche ordinarie al disciplinare di produzione della denominazione di origine protetta «Sopressa Vicentina». (26A06665)",
      "title": "MINISTERO DELL'AGRICOLTURA, DELLA SOVRANITA' ALIMENTARE E DELLE FORESTE - DECRETO 16 dicembre 2026",
      "url": "https://www.gazzettaufficiale.it/eli/id/2026/12/24/26A06665/SG"
    }
  ],
  "series": "SG"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The URL of the source RSS feed for the requested Gazette series. |
| `issue_description` | Title and number of the latest Gazette issue, including the publication date. |
| `issue_url` | Web address for the complete issue summary on the official Gazette website. |
| `series` | The Gazette series code returned by the query (e.g., 'SG', 'S1', 'S2', 'S3', 'S4', or 'S5'). |
| `items[]` | Array of published acts matching the requested series and query. |
| `items[].codice_redazionale` | Alphanumeric editorial code assigned by the Gazette to uniquely identify the act. |
| `items[].published_at` | Publication date and time formatted as an HTTP/RFC 822 date string in GMT. |
| `items[].title` | Headline of the act, typically stating the issuing authority, act type, and enactment date. |
| `items[].summary` | Brief summary or official subject description of the act. |
| `items[].url` | Direct European Legislation Identifier (ELI) URL pointing to the act on the Gazette website. |

### Notes

- Allowed values for 'series' are 'SG' (default, General Series), 'S1' (Constitutional Court), 'S2' (European Union), 'S3' (Regions), 'S4' (Competitions and Exams), and 'S5' (Public Contracts).
- The 'query' parameter filters results by checking both the title and summary fields without case sensitivity.
- The 'limit' parameter defaults to 15 acts if omitted.
- You can fetch the detailed content of a listed entry using [gazzettaufficiale-it/get-act](get-act.md) with the 'codice_redazionale'.
- Data comes from Italian Official Gazette and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gazzettaufficiale-it/list-latest-acts.json`](../../../catalog/models/gazzettaufficiale-it/list-latest-acts.json) · Store page: https://www.sandbase.ai/model/gazzettaufficiale-it/list-latest-acts
