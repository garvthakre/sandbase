# IRS Source Status API: pricing, parameters and code examples

`irs/source-status` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before or between records_list runs, to learn the latest tax year per table and whether the publication changed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/source-status", "table": "state"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/source-status', {'table': 'state'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/source-status", {
  "table": "state"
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
	result, err := c.Run(ctx, "irs/source-status", sandbase.Params{
		"table": "state",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `table` | string | yes | state: Historic Table 2 by state and AGI stub; county / county_noagi: county income data with and without AGI stubs; zip / zip_noagi: ZIP code data with and without AGI stubs; cbsa: metropolitan and micropolitan…  |
| `tax_year` | number |  | Four-digit tax year. Omitted: the latest year the IRS index page links for that table.  |

## Details

This API returns metadata and change-detection details for IRS Statistics of Income (SOI) data files, including the resolved source file URL, file size, publication timestamp, record counts, and CRC32 checksums. It requires an SOI table name and optionally accepts a specific four-digit tax year.

### Use cases

- Check for new or revised SOI publications before scheduling batch data ingestion jobs.
- Identify the most recent available tax year published by the IRS for a given geographic table.
- Verify file integrity and detect upstream content modifications using the CRC32 checksum.
- Obtain the direct CSV or ZIP source download URL resolved from IRS index pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"table": "state"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `table` | string | Yes | state: Historic Table 2 by state and AGI stub; county / county_noagi: county income data with and without AGI stubs; zip / zip_noagi: ZIP code data with and without AGI stubs; cbsa: metropolitan and micropolitan statistical areas by AGI stub. |
| `tax_year` | number | No | Four-digit tax year. Omitted: the latest year the IRS index page links for that table. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amount_unit": "thousands_usd",
  "content_hash": "crc32:c9eca3d2",
  "file_url": "https://www.irs.gov/pub/irs-soi/23in55cmcsv.csv",
  "index_url": "https://www.irs.gov/statistics/soi-tax-stats-historic-table-2",
  "latest_tax_year": 2023,
  "member": null,
  "publication_id": "state:2023:c9eca3d2",
  "published_at": "2026-08-21T14:12:00Z",
  "record_count": 594,
  "retrieved_at": "2026-12-28T06:58:11Z",
  "size_bytes": 757078,
  "source_release_id": "2026-08-21T14:12:00Z crc32:c9eca3d2",
  "table": "state",
  "tax_year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `table` | The SOI dataset identifier requested, such as state, county, or zip. |
| `tax_year` | The four-digit tax year corresponding to the resolved file. |
| `latest_tax_year` | The most recent four-digit tax year linked on the IRS index page for this table. |
| `file_url` | The direct IRS download URL for the data file. |
| `content_hash` | The CRC32 checksum of the file prefixed by 'crc32:'. |
| `published_at` | The Last-Modified timestamp of the source file in ISO 8601 format. |
| `size_bytes` | The size of the source file in bytes. |
| `record_count` | The total number of rows in the CSV file, or null for archive-backed tables. |
| `publication_id` | A compound identifier constructed from the table name, tax year, and file checksum. |
| `amount_unit` | The currency scale applied to monetary fields in the table, such as thousands_usd. |

### Notes

- If tax_year is omitted, the endpoint automatically defaults to the latest year available on the IRS index page.
- For ZIP-backed tables like county and zip, member file entries, offsets, and individual CRC32 values are inspected via HTTP Range requests without downloading the entire archive.
- Use this endpoint prior to querying [irs/records-list](records-list.md) to ensure your local pipeline is working against the current publication.
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/source-status.json`](../../../catalog/models/irs/source-status.json) · Store page: https://www.sandbase.ai/model/irs/source-status
