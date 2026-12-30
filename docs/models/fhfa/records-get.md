# FHFA House Price Index datasets Records Get API: pricing, parameters and code examples

`fhfa/records-get` · data API · FHFA House Price Index datasets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fhfa-house-price-index-datasets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fhfa%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull a single FHFA House Price Index record by dataset name and source record ID. Access index values, geography details, and period metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fhfa/records-get", "dataset": "master", "source_record_id": "traditional|purchase-only|quarterly|CA|2026|2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fhfa/records-get', {'dataset': 'master', 'source_record_id': 'traditional|purchase-only|quarterly|CA|2026|2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fhfa/records-get", {
  "dataset": "master",
  "source_record_id": "traditional|purchase-only|quarterly|CA|2026|2"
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
	result, err := c.Run(ctx, "fhfa/records-get", sandbase.Params{
		"dataset": "master",
		"source_record_id": "traditional|purchase-only|quarterly|CA|2026|2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fhfa/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string | yes | Dataset.  |
| `source_record_id` | string | yes | master `hpi_type\|hpi_flavor\|frequency\|place_id\|yr\|period`; annual_* `{dataset}\|{geo code}\|{year}`; quarterly_zip3 `quarterly_zip3\|{zip3}\|{year}\|{quarter}`; annual_tract `annual_tract\|{tract}\|{year}`.  |

## Details

This API retrieves a single House Price Index (HPI) record from an FHFA dataset by its unique source record identifier. It requires the dataset name and a structured composite ID that specifies the series attributes, geography, and time period.

### Use cases

- Fetch quarterly purchase-only house price index values for a specific state and period.
- Retrieve annual index values for an individual census tract for a designated year.
- Compare seasonally adjusted and non-seasonally adjusted index values for a specific housing market.
- Look up full record metadata for an identifier obtained from [fhfa/records-list](records-list.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fhfa/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "master", "source_record_id": "traditional|purchase-only|quarterly|CA|2026|2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | Yes | Dataset. |
| `source_record_id` | string | Yes | master `hpi_type/hpi_flavor/frequency/place_id/yr/period`; annual_* `{dataset}/{geo code}/{year}`; quarterly_zip3 `quarterly_zip3/{zip3}/{year}/{quarter}`; annual_tract `annual_tract/{tract}/{year}`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "master",
  "observed_at_ms": 1798477130435,
  "publication_id": "master:2026M09:a90f6cd7967d",
  "record": {
    "annual_change_pct": null,
    "dataset": "master",
    "developmental": false,
    "frequency": "quarterly",
    "geo_id": "state:CA",
    "geo_level": "state",
    "hpi_1990_base": null,
    "hpi_2000_base": null,
    "hpi_flavor": "purchase-only",
    "hpi_nsa": 423.49,
    "hpi_sa": 417.94,
    "hpi_type": "traditional",
    "index_type": "traditional:purchase-only",
    "note": null,
    "period": "2026Q2",
    "period_number": 2,
    "place_id": "CA",
    "place_name": "California",
    "publication_id": "master:2026M09:a90f6cd7967d",
    "retrieved_at": "2026-12-28T16:58:49Z",
    "rstderr": null,
    "source_record_id": "traditional|purchase-only|quarterly|CA|2026|2",
    "source_url": "https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv",
    "state_abbr": "CA",
    "year": 2026
  },
  "retrieved_at": "2026-12-28T16:58:49Z",
  "source_url": "https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The name of the queried dataset, such as master or annual_tract. |
| `publication_id` | Identifier representing the publication version and release batch of the source dataset. |
| `record.source_record_id` | Pipe-delimited string identifying the index type, flavor, frequency, location, year, and period. |
| `record.hpi_nsa` | The non-seasonally adjusted house price index value as a decimal. |
| `record.hpi_sa` | The seasonally adjusted house price index value as a decimal. |
| `record.period` | The formatted period label of the record, such as 2026Q2. |
| `record.place_name` | The geographic location name associated with the record, such as California. |
| `record.geo_id` | Prefixed geographic identifier specifying the level and code, such as state:CA. |
| `retrieved_at` | ISO 8601 timestamp indicating when the underlying file was accessed. |

### Notes

- The source_record_id must follow the format required by the dataset, such as hpi_type|hpi_flavor|frequency|place_id|yr|period for master or annual_tract|{tract}|{year} for tract datasets.
- Queries against the annual_zip5 dataset are not supported and return an error with the issue code hand_off_only.
- An identifier that does not match any row in the dataset returns a not_found error.
- Record identifiers can be discovered or generated in bulk using [fhfa/records-list](records-list.md).
- Data comes from FHFA House Price Index datasets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fhfa/records-get.json`](../../../catalog/models/fhfa/records-get.json) · Store page: https://www.sandbase.ai/model/fhfa/records-get
