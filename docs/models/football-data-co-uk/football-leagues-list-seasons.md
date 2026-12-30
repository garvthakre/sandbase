# Football-Data.co.uk Football Leagues List Seasons API: pricing, parameters and code examples

`football-data-co-uk/football-leagues-list-seasons` · data API · Football-Data.co.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/football-data-co-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-data-co-uk%2Ffootball-leagues-list-seasons#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to discover valid season_code and div_code values (main leagues) or extra_code values (extra leagues) before fetching match CSVs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-leagues-list-seasons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-data-co-uk%2Ffootball-leagues-list-seasons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-data-co-uk/football-leagues-list-seasons", "league_page": "argentina.php"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-data-co-uk/football-leagues-list-seasons', {'league_page': 'argentina.php'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-data-co-uk/football-leagues-list-seasons", {
  "league_page": "argentina.php"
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
	result, err := c.Run(ctx, "football-data-co-uk/football-leagues-list-seasons", sandbase.Params{
		"league_page": "argentina.php",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-data-co-uk/football-leagues-list-seasons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league_page` | string | yes | Country page filename or URL from list_leagues, e.g. englandm.php, spainm.php, or china.php.  |

## Details

This endpoint returns the available seasons, divisions, and CSV file links for a specific country league page. It requires a `league_page` parameter, such as a filename obtained from the league listing. The response categorizes the page as either a main or extra league and provides identifiers and paths for downloading match data.

### Use cases

- Discovering valid league codes needed to query extra league match data.
- Listing available season and division options for primary European leagues before requesting matches.
- Obtaining direct CSV URLs for bulk ingestion of country-level match archives.
- Checking the last update date of match records for a specific country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-data-co-uk/football-leagues-list-seasons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_page": "argentina.php"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_page` | string | Yes | Country page filename or URL from list_leagues, e.g. englandm.php, spainm.php, or china.php. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "extra_files": [
    {
      "code": "ARG",
      "csv_path": "new/ARG.csv",
      "label": "ARG",
      "url": "https://football-data.co.uk/new/ARG.csv"
    }
  ],
  "kind": "extra",
  "last_updated": "15/12/26",
  "league_page": "argentina.php",
  "observed_at_ms": 1798475785532,
  "seasons": [],
  "source_url": "https://football-data.co.uk/argentina.php"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `kind` | Category of the league page, such as 'extra' for standalone single-file leagues or 'main' for standard multi-season leagues. |
| `league_page` | The country page filename provided in the request. |
| `last_updated` | Date string in DD/MM/YY format indicating when the league page files were last updated. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when this league information was checked. |
| `source_url` | Direct URL to the country page on football-data.co.uk. |
| `seasons` | Array of season and division metadata; empty for extra league pages. |
| `extra_files` | Array of available CSV files for extra leagues. |
| `extra_files[].code` | Short code identifying the league, used as the extra_code parameter in match queries. |
| `extra_files[].csv_path` | Relative server path to the league's CSV file. |
| `extra_files[].url` | Complete URL to download the league's CSV file. |

### Notes

- Obtain valid `league_page` filenames by first calling [football-data-co-uk/football-leagues-list-leagues](football-leagues-list-leagues.md).
- When `kind` is 'extra', the `seasons` array is empty and files are provided in `extra_files`; the reverse applies for main league pages.
- Values found in `extra_files[].code` can be used directly with [football-data-co-uk/football-matches-get-extra-league-matches](football-matches-get-extra-league-matches.md).
- Data comes from Football-Data.co.uk and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-data-co-uk/football-leagues-list-seasons.json`](../../../catalog/models/football-data-co-uk/football-leagues-list-seasons.json) · Store page: https://www.sandbase.ai/model/football-data-co-uk/football-leagues-list-seasons
