# Football-Data.co.uk Football Leagues List Leagues API: pricing, parameters and code examples

`football-data-co-uk/football-leagues-list-leagues` · data API · Football-Data.co.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/football-data-co-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-data-co-uk%2Ffootball-leagues-list-leagues#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use first to discover league_page slugs (such as englandm.php or china.php) before calling list_seasons.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-leagues-list-leagues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-leagues-list-leagues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-data-co-uk/football-leagues-list-leagues"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-data-co-uk/football-leagues-list-leagues', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-data-co-uk/football-leagues-list-leagues", {});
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
	result, err := c.Run(ctx, "football-data-co-uk/football-leagues-list-leagues", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-data-co-uk/football-leagues-list-leagues` with the body above minus `model`.

## Details

This API returns a catalog of all 27 supported countries and their corresponding league page identifiers, split into main European competitions and additional global competitions. It takes no input parameters and serves as a directory for locating specific leagues.

### Use cases

- Find the required league_page slug for a specific country before querying its available seasons.
- Check whether a country's data is categorized under main European leagues or extra global leagues.
- Build a dynamic dropdown or navigation menu of supported countries and leagues.
- Audit the complete list of available national football datasets across the platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-data-co-uk/football-leagues-list-leagues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "extra_leagues": [
    {
      "country": "Argentina",
      "label": "Argentina Football Results",
      "league_page": "argentina.php",
      "url": "https://football-data.co.uk/argentina.php"
    }
  ],
  "main_leagues": [
    {
      "country": "England",
      "label": "England Football Results",
      "league_page": "englandm.php",
      "url": "https://football-data.co.uk/englandm.php"
    }
  ],
  "observed_at_ms": 1798475782382,
  "source_url": "https://football-data.co.uk/data.php",
  "total_count": 27
}
```

### Response fields

| Field | Meaning |
|---|---|
| `extra_leagues[]` | List of global and secondary leagues that typically offer multi-season aggregated data files. |
| `extra_leagues[].country` | Name of the country hosting the league. |
| `extra_leagues[].league_page` | Identifier slug for the league's landing page, used as an input parameter for downstream endpoints. |
| `main_leagues[]` | List of primary European leagues that provide detailed per-season match statistics. |
| `main_leagues[].label` | Display title associated with the country's football results page. |
| `main_leagues[].url` | Direct URL to the country's league index page. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the league directory was captured. |
| `total_count` | Total number of distinct country entries returned across both main and extra league groups. |

### Notes

- This endpoint requires no request parameters or body payload.
- Pass the `league_page` value obtained here into [football-data-co-uk/football-leagues-list-seasons](football-leagues-list-seasons.md) to retrieve season-specific CSV files.
- Results are categorized into `main_leagues` (detailed European data) and `extra_leagues` (broader global coverage) rather than returned as a flat list.
- Data comes from Football-Data.co.uk and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-data-co-uk/football-leagues-list-leagues.json`](../../../catalog/models/football-data-co-uk/football-leagues-list-leagues.json) · Store page: https://www.sandbase.ai/model/football-data-co-uk/football-leagues-list-leagues
