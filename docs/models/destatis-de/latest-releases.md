# Destatis GENESIS-Online Latest Releases API: pricing, parameters and code examples

`destatis-de/latest-releases` · data API · Destatis GENESIS-Online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/destatis-genesis-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=destatis-de%2Flatest-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Track recent Destatis data publications, changed statistics, and new tables. Filter records by statistic code or release type with an optional limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Flatest-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Flatest-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "destatis-de/latest-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('destatis-de/latest-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("destatis-de/latest-releases", {});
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
	result, err := c.Run(ctx, "destatis-de/latest-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/destatis-de/latest-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Keep one release type: new statistics, updated statistics, new tables.  |
| `limit` | number |  | Limit.  |
| `statistic_code` | string |  | Keep releases of this statistic only. Pattern: ^[0-9]{5}$.  |

## Details

This API returns recent data publications from Destatis GENESIS-Online, covering newly created statistics, updated statistics, and new data tables. Each record includes the release date, statistic code, reference period, and localized descriptions. Requests can optionally be filtered by a five-digit statistic code or release type, with an optional result limit.

### Use cases

- Monitor when specific statistical series like the consumer price index receive new figures.
- Trigger automated data ingestion pipelines whenever updated monthly or quarterly periods are published.
- Track daily publications and revisions issued across the German federal statistical database.
- Identify updated table codes before pulling revised figures into local databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/destatis-de/latest-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `statistic_code` | string | No | Keep releases of this statistic only. Pattern: ^[0-9]{5}$. |
| `type` | string | No | Keep one release type: new statistics, updated statistics, new tables. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798474803793,
  "releases": [
    {
      "code": "44111",
      "description": {
        "de": "Monatsbericht im Bauhauptgewerbe",
        "en": "Monthly report on the main construction industry"
      },
      "release_date": "2026-12-22T23:00:00Z",
      "statistic_code": "44111",
      "table_code": null,
      "timeslice": {
        "de": "Okt 2026",
        "en": "2026 Oct"
      },
      "type": "AKTUALISIERTE_STATISTIKEN",
      "url": "https://genesis.destatis.de/datenbank/online/statistic/44111/details"
    }
  ],
  "total": 186
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of release entries returned in the response. |
| `total` | Total count of matching releases available. |
| `observed_at_ms` | Unix timestamp in milliseconds when the feed snapshot was recorded. |
| `releases[].statistic_code` | Five-digit identifier representing the parent statistical series. |
| `releases[].table_code` | Identifier of the updated table, or null if the release updates the statistic broadly. |
| `releases[].type` | Category of publication, such as AKTUALISIERTE_STATISTIKEN for updated statistics. |
| `releases[].release_date` | Publication timestamp formatted as an ISO 8601 UTC string. |
| `releases[].timeslice.en` | Reporting time period represented by the update in English, such as month and year. |
| `releases[].description.en` | English description or title of the released statistic or table. |
| `releases[].url` | Web link to view details for the statistic or table on GENESIS-Online. |

### Notes

- The `statistic_code` parameter requires an exact five-digit numeric string matching the pattern `^[0-9]{5}$`.
- The `type` parameter filters by release categories, such as `NEUE_STATISTIKEN` for new statistics or `AKTUALISIERTE_STATISTIKEN` for updates.
- To retrieve the raw data values for an updated table, use the table code with [destatis-de/table-data](table-data.md).
- Data comes from Destatis GENESIS-Online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/destatis-de/latest-releases.json`](../../../catalog/models/destatis-de/latest-releases.json) · Store page: https://www.sandbase.ai/model/destatis-de/latest-releases
