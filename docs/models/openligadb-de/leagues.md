# OpenLigaDB Leagues API: pricing, parameters and code examples

`openligadb-de/leagues` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Fleagues#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use first when you do not know a competition's shortcut or which seasons OpenLigaDB holds: query bundesliga with season 2026 lists bl1, bl2 and similar.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fleagues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fleagues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/leagues"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/leagues', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/leagues", {});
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
	result, err := c.Run(ctx, "openligadb-de/leagues", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openligadb-de/leagues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Leagues to return.  |
| `query` | string |  | Text to find in the league shortcut or name, case-insensitive with ß and ss alike, such as bundesliga, 3. Liga, pokal or bl1.  |
| `sport` | string |  | Sport as OpenLigaDB names it, in German, matched case-insensitively with ß and ss alike: Fußball (football, soccer), Frauenfußball, Eishockey, Handball, Basketball, Football (American football) or Test.  |
| `season` | number |  | Season start year, such as 2026 for 2026/27; omit for every season.  |

## Details

Returns a list of available leagues and seasons, ordered newest season first. It accepts optional filters for a text query, season start year, sport, and a result limit. Use this endpoint to find the shortcut and season parameters needed by other league-level endpoints.

### Use cases

- Discover the official shortcut identifier for a specific tournament or division.
- List all historical and active seasons recorded for a particular league.
- Filter available competitions by sport name, such as Fußball or Eishockey.
- Verify whether a competition exists before requesting its match schedules or standings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/leagues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Leagues to return. |
| `query` | string | No | Text to find in the league shortcut or name, case-insensitive with ß and ss alike, such as bundesliga, 3. Liga, pokal or bl1. |
| `season` | number | No | Season start year, such as 2026 for 2026/27; omit for every season. |
| `sport` | string | No | Sport as OpenLigaDB names it, in German, matched case-insensitively with ß and ss alike: Fußball (football, soccer), Frauenfußball, Eishockey, Handball, Basketball, Football (American football) or Test. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "leagues": [
    {
      "league_id": 5989,
      "name": "BL12027",
      "season": 2027,
      "shortcut": "bl12027",
      "sport": "Fußball",
      "sport_id": 1
    }
  ],
  "observed_at_ms": 1798475978995,
  "source_url": "https://api.openligadb.de/getavailableleagues",
  "total": 853
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | Data license and attribution statement from OpenLigaDB. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the league data was retrieved. |
| `source_url` | The OpenLigaDB endpoint URL used to retrieve the underlying data. |
| `total` | Total number of leagues matching the query criteria. |
| `leagues[].league_id` | Unique integer identifier for the specific league and season instance. |
| `leagues[].name` | Full display name of the league or competition. |
| `leagues[].season` | Starting year of the season as a four-digit integer (e.g., 2026 for the 2026/27 season). |
| `leagues[].shortcut` | String code used to reference the league in subsequent API requests. |
| `leagues[].sport` | Sport name in German, such as Fußball, Test, or Eishockey. |
| `leagues[].sport_id` | Numeric identifier representing the sport category. |

### Notes

- Seasons are identified by their start year; for example, inputting 2026 targets the 2026/27 season.
- The returned `shortcut` and `season` values can be passed directly to [openligadb-de/matches](matches.md) and [openligadb-de/table](table.md).
- Sport filters must use the German term (e.g., 'Fußball' or 'Eishockey'), and text searches match case-insensitively treating 'ß' and 'ss' as equivalent.
- If no leagues match the query parameters, `leagues` returns an empty array.
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/leagues.json`](../../../catalog/models/openligadb-de/leagues.json) · Store page: https://www.sandbase.ai/model/openligadb-de/leagues
