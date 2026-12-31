# gob.mx Agency Directory API: pricing, parameters and code examples

`gob-mx/list-agencies` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Flist-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you do not know an agency's slug (`sre`, `presidencia`, `salud`, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Flist-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Flist-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/list-agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/list-agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/list-agencies", {});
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
	result, err := c.Run(ctx, "gob-mx/list-agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/list-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring of the agency slug as printed in the sitemap index (for example `sre`, `salud`, `imss`). Omit to list every agency in the index.  |

## Details

Returns all government agencies listed in the gob.mx sitemap index, including their URL slugs, sitemap locations, and last modified timestamps. It takes an optional substring query to filter agencies by their slug identifier.

### Use cases

- Look up valid agency slugs needed to query agency-specific endpoints.
- Check when an agency's sitemap was last updated on gob.mx.
- Retrieve the direct XML sitemap URL for a specific Mexican government agency.
- Filter and discover government departments matching a partial keyword like 'salud' or 'imss'.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/list-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Case-insensitive substring of the agency slug as printed in the sitemap index (for example `sre`, `salud`, `imss`). Omit to list every agency in the index. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "lastmod": "2017-05-14T23:26:21-05:00",
      "sitemap_url": "https://www.gob.mx/sitemaps/sitemap-presidencia.xml",
      "slug": "presidencia",
      "url": "https://www.gob.mx/presidencia"
    }
  ],
  "count": 312,
  "observed_at_ms": 1798473422708,
  "query": null,
  "source_url": "https://www.gob.mx/sitemap-gobierno.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies` | List of agency records extracted from the gob.mx sitemap index. |
| `agencies[].slug` | The agency identifier string extracted from its sitemap filename, used as the agency parameter in related endpoints. |
| `agencies[].url` | The primary landing page URL for the agency on gob.mx. |
| `agencies[].sitemap_url` | The direct URL to the agency's dedicated XML sitemap file. |
| `agencies[].lastmod` | ISO 8601 formatted timestamp with timezone offset indicating when the agency sitemap was last modified. |
| `count` | Total number of agencies returned in the response matching the request. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the sitemap index was fetched. |
| `query` | The case-insensitive substring filter applied in the request, or null if all agencies were returned. |
| `source_url` | The URL of the source sitemap index file parsed for this dataset. |

### Notes

- Use the returned `agencies[].slug` values as the `agency` parameter in [gob-mx/list-archive](list-archive.md).
- Slugs match the raw sitemap index as published and do not reflect subsequent HTTP redirects (for instance, older slugs remain even if live URLs changed).
- Omit the `query` parameter entirely or pass an empty object to retrieve the complete list of agencies.
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/list-agencies.json`](../../../catalog/models/gob-mx/list-agencies.json) · Store page: https://www.sandbase.ai/model/gob-mx/list-agencies
