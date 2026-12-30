# Sejm RP & ELI Open Data API Get Mp API: pricing, parameters and code examples

`sejm-gov-pl/get-mp` · data API · Sejm RP & ELI Open Data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sejm-rp-eli-open-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sejm-gov-pl%2Fget-mp#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving detailed biographical, electoral, and parliamentary club information for one Sejm MP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fget-mp#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fget-mp#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sejm-gov-pl/get-mp", "id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sejm-gov-pl/get-mp', {'id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sejm-gov-pl/get-mp", {
  "id": 10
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
	result, err := c.Run(ctx, "sejm-gov-pl/get-mp", sandbase.Params{
		"id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sejm-gov-pl/get-mp` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Numeric MP identifier within the term (e.g. 1).  |
| `term` | number |  | Sejm parliamentary term number (default 10).  |

## Details

The Sejm RP & ELI Open Data API Get Mp endpoint returns biographical, parliamentary, and electoral details for an individual Member of the Polish Parliament. It requires the MP's numeric identifier and an optional parliamentary term number, which defaults to 10.

### Use cases

- Displaying detailed profile pages for individual deputies on a civic tracking website.
- Analyzing voter turnout and vote counts won by specific parliamentarians in their constituencies.
- Verifying parliamentary club affiliation, profession, and education levels of seated members.
- Accessing official parliamentary email addresses for constituent communications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sejm-gov-pl/get-mp" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Numeric MP identifier within the term (e.g. 1). |
| `term` | number | No | Sejm parliamentary term number (default 10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": true,
  "birth_date": "1964-09-01",
  "birth_location": "Tarnów",
  "club": "KO",
  "district_name": "Tarnów",
  "district_num": 15,
  "education_level": "wyższe",
  "email": "Urszula.Augustyn@sejm.pl",
  "first_name": "Urszula",
  "full_name": "Urszula Augustyn",
  "id": 10,
  "last_name": "Augustyn",
  "number_of_votes": 27047,
  "oath_date": "2023-11-13",
  "profession": "dziennikarz",
  "second_name": null,
  "source_url": "https://api.sejm.gov.pl/sejm/term10/MP/10",
  "voivodeship": "małopolskie"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `active` | Boolean flag indicating whether the member is currently serving in parliament. |
| `birth_date` | The MP's date of birth in ISO 8601 YYYY-MM-DD format. |
| `club` | Code or abbreviation of the parliamentary club or political group the MP belongs to. |
| `district_num` | The numeric identifier of the electoral district represented by the MP. |
| `email` | Official parliamentary email address assigned to the MP. |
| `full_name` | The full name of the parliamentarian, combining first and last name. |
| `id` | Unique numeric identifier of the MP within the specified parliamentary term. |
| `number_of_votes` | The total count of individual votes received by the MP in the parliamentary election. |
| `oath_date` | The date the MP took the parliamentary oath, in YYYY-MM-DD format. |
| `voivodeship` | The Polish administrative region (province) corresponding to the MP's electoral district. |

### Notes

- The MP identifier is provided as a number via the `id` parameter.
- The `term` parameter accepts an integer representing the Sejm session and defaults to 10 if omitted.
- To obtain valid MP identifiers for a given term, use [sejm-gov-pl/list-mps](list-mps.md).
- Data comes from Sejm RP & ELI Open Data API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sejm-gov-pl/get-mp.json`](../../../catalog/models/sejm-gov-pl/get-mp.json) · Store page: https://www.sandbase.ai/model/sejm-gov-pl/get-mp
