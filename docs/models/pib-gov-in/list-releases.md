# Press Information Bureau India List Releases API: pricing, parameters and code examples

`pib-gov-in/list-releases` · data API · Press Information Bureau India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/press-information-bureau-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pib-gov-in%2Flist-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To browse or filter Government of India press releases from PIB Delhi, National or regional PIB offices, for the latest day or a given date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Flist-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Flist-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pib-gov-in/list-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pib-gov-in/list-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pib-gov-in/list-releases", {});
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
	result, err := c.Run(ctx, "pib-gov-in/list-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pib-gov-in/list-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Optional IST day to list, YYYY-MM-DD (e.g. '2026-12-16'), from 2017 to today. Omit for the latest day with releases. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Maximum releases to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter on release title or ministry.  |
| `lang_id` | number |  | Language ID (default 1 = English; 2 = Hindi; 3 = Urdu).  |
| `ministry` | string |  | Optional case-insensitive substring filter on ministry/department name.  |
| `region_id` | number |  | PIB regional office ID from PIB's region selector (default 3 = PIB Delhi; 48 = National, 1 = Mumbai, 5 = Hyderabad, 6 = Chennai, 17 = Chandigarh, 19 = Kolkata, 20 = Bengaluru, 22 = Ahmedabad, 37 = Lucknow; others: 21,…  |

## Details

This API returns official Government of India press releases published on the Press Information Bureau (PIB) portal for a single IST calendar day. Users can query the latest available releases or specify a target date between 2017 and today. Results can be filtered by regional office ID, language ID, ministry name, or keyword query.

### Use cases

- Monitor daily official announcements and press releases issued by specific Indian ministries.
- Track regional government communications published by PIB offices such as Mumbai, Chennai, or Kolkata.
- Search for releases containing specific policy or program keywords for a given date.
- Retrieve unique press release identifiers (`prid`) for further content extraction using downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pib-gov-in/list-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Optional IST day to list, YYYY-MM-DD (e.g. '2026-12-16'), from 2017 to today. Omit for the latest day with releases. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `lang_id` | number | No | Language ID (default 1 = English; 2 = Hindi; 3 = Urdu). |
| `limit` | number | No | Maximum releases to return (default 20, max 100). |
| `ministry` | string | No | Optional case-insensitive substring filter on ministry/department name. |
| `query` | string | No | Optional case-insensitive substring filter on release title or ministry. |
| `region_id` | number | No | PIB regional office ID from PIB's region selector (default 3 = PIB Delhi; 48 = National, 1 = Mumbai, 5 = Hyderabad, 6 = Chennai, 17 = Chandigarh, 19 = Kolkata, 20 = Bengaluru, 22 = Ahmedabad, 37 = Lucknow; others: 21, 23, 24, 30-36, 38-46). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-28",
  "lang_id": 1,
  "region_id": 3,
  "releases": [
    {
      "ministry": "Prime Minister's Office",
      "prid": "2355782",
      "title": "Prime Minister condoles loss of lives in a mishap in Kurnool district, Andhra Pradesh",
      "url": "https://www.pib.gov.in/PressReleasePage.aspx?PRID=2355782"
    }
  ],
  "total": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The IST date for which releases are listed, formatted as YYYY-MM-DD. |
| `lang_id` | The numeric ID corresponding to the language of the releases (such as 1 for English or 2 for Hindi). |
| `region_id` | The numeric ID corresponding to the PIB regional office (such as 3 for PIB Delhi or 48 for National). |
| `releases` | An array of press release summary objects matching the query parameters. |
| `releases[].ministry` | The name of the government ministry or department that issued the press release. |
| `releases[].prid` | The unique press release identifier string assigned by PIB. |
| `releases[].title` | The headline or title of the press release. |
| `releases[].url` | The full canonical URL to view the press release on the official PIB portal. |
| `total` | The total number of press release items returned in the response. |

### Notes

- Dates must follow the `YYYY-MM-DD` pattern from 2017 to today; omitting the date returns the most recent day with published releases.
- The `limit` parameter controls the number of returned releases, defaulting to 20 with a maximum of 100.
- You can use the `prid` value from each release to fetch the full press release text with [pib-gov-in/get-release](get-release.md).
- Data comes from Press Information Bureau India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pib-gov-in/list-releases.json`](../../../catalog/models/pib-gov-in/list-releases.json) · Store page: https://www.sandbase.ai/model/pib-gov-in/list-releases
