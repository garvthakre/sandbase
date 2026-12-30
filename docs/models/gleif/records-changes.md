# GLEIF Records Changes API: pricing, parameters and code examples

`gleif/records-changes` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Frecords-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rows of one Golden Copy delta file (IntraDay, LastDay, LastWeek or LastMonth) for lei2, rr or repex, streamed from the CSV zip by byte range and paginated with an opaque cursor pinned to one publication and file.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/records-changes", "delta": "IntraDay", "filetype": "lei2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/records-changes', {'delta': 'IntraDay', 'filetype': 'lei2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/records-changes", {
  "delta": "IntraDay",
  "filetype": "lei2"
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
	result, err := c.Run(ctx, "gleif/records-changes", sandbase.Params{
		"delta": "IntraDay",
		"filetype": "lei2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/records-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `delta` | string | yes | Delta.  |
| `cursor` | string |  | Opaque continuation from the previous page (pins publication, file, ETag and row offset).  |
| `filetype` | string | yes | Filetype.  |
| `page_size` | number |  | Page size.  |
| `publication_id` | string |  | Pin an explicit publication (YYYYMMDD-HHMM, e.g. 20261017-1600). Default: latest. Pattern: ^[0-9]{8}-[0-9]{4}$.  |

## Details

This API streams and paginates parsed rows from a single GLEIF Golden Copy delta file, such as IntraDay, LastDay, LastWeek, or LastMonth. Requests specify the delta period and filetype, with optional parameters for publication ID, page size, and an opaque pagination cursor. Each record includes metadata like source IDs and timestamps alongside all non-empty Common Data Format (CDF) fields.

### Use cases

- Syncing intraday updates to legal entity records directly into an internal database.
- Tracking entity name and address modifications published across recent Golden Copy delta releases.
- Detecting relationship and reporting exceptions changes by querying 'rr' or 'repex' delta files.
- Monitoring recently expired or updated LEI registrations without downloading full bulk archives.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/records-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"delta": "IntraDay", "filetype": "lei2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from the previous page (pins publication, file, ETag and row offset). |
| `delta` | string | Yes | Delta. |
| `filetype` | string | Yes | Filetype. |
| `page_size` | number | No | Page size. |
| `publication_id` | string | No | Pin an explicit publication (YYYYMMDD-HHMM, e.g. 20261017-1600). Default: latest. Pattern: ^[0-9]{8}-[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://goldencopy.gleif.org/api/v2/golden-copies/publishes/lei2/latest",
  "columns": [
    "LEI"
  ],
  "delta": "IntraDay",
  "file": {
    "etag": "\"38197-663a78fbe2460\"",
    "record_count": 1719,
    "size_bytes": 229783,
    "url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318640/20261228-0000-gleif-goldencopy-lei2-intra-day.csv.zip"
  },
  "filetype": "lei2",
  "next_row_offset": 200,
  "observed_at_ms": 1798441626072,
  "publication_id": "20261228-0000",
  "published_at": "2026-12-28T00:00:00Z",
  "records": [
    {
      "deleted_at": null,
      "fields": {
        "ConformityFlag": "CONFORMING",
        "Entity.EntityCategory": "GENERAL",
        "Entity.EntityCreationDate": "2016-09-14T00:00:00+02:00",
        "Entity.EntityStatus": "ACTIVE",
        "Entity.HeadquartersAddress.City": "SKOKLOSTER",
        "Entity.HeadquartersAddress.Country": "SE",
        "Entity.HeadquartersAddress.FirstAddressLine": "Skokloster 82 Gula Villa",
        "Entity.HeadquartersAddress.PostalCode": "746 96",
        "Entity.HeadquartersAddress.xmllang": "sv",
        "Entity.LegalAddress.City": "SKOKLOSTER",
        "Entity.LegalAddress.Country": "SE",
        "Entity.LegalAddress.FirstAddressLine": "Skokloster 82 Gula Villa",
        "Entity.LegalAddress.PostalCode": "746 96",
        "Entity.LegalAddress.xmllang": "sv",
        "Entity.LegalForm.EntityLegalFormCode": "XJHM",
        "Entity.LegalJurisdiction": "SE",
        "Entity.LegalName": "Allure AB",
        "Entity.LegalName.xmllang": "sv",
        "Entity.RegistrationAuthority.RegistrationAuthorityEntityID": "5590761812",
        "Entity.RegistrationAuthority.RegistrationAuthorityID": "RA000544",
        "LEI": "1595QP1H4SX0DXVHA895",
        "Registration.InitialRegistrationDate": "2022-12-28T08:59:48+01:00",
        "Registration.LastUpdateDate": "2026-12-27T12:04:06+01:00",
        "Registration.ManagingLOU": "529900F6BNUR3RJ2WH29",
        "Registration.NextRenewalDate": "2028-02-24T06:00:06+01:00",
        "Registration.RegistrationStatus": "ISSUED",
        "Registration.ValidationAuthority.ValidationAuthorityEntityID": "5590761812",
        "Registration.ValidationAuthority.ValidationAuthorityID": "RA000544",
        "Registration.ValidationSources": "FULLY_CORROBORATED"
      },
      "publication_id": "20261228-0000",
      "retrieved_at": "2026-12-28T07:07:05Z",
      "source_record_id": "1595QP1H4SX0DXVHA895",
      "source_url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318640/20261228-0000-gleif-goldencopy-lei2-intra-day.csv.zip"
    }
  ],
  "retrieved_at": "2026-12-28T07:07:05Z",
  "row_offset": 0,
  "source_url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318640/20261228-0000-gleif-goldencopy-lei2-intra-day.csv.zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier of the publication release in YYYYMMDD-HHMM format. |
| `published_at` | ISO 8601 timestamp indicating when the Golden Copy publication was released. |
| `file.record_count` | Total count of records contained in the underlying delta file archive. |
| `file.size_bytes` | Size of the compressed source delta file in bytes. |
| `next_row_offset` | Row index offset to use or expect for the subsequent page of results. |
| `records[].source_record_id` | Identifier for the source record, such as the 20-character Legal Entity Identifier (LEI). |
| `records[].deleted_at` | Timestamp indicating when the record was marked deleted in relationship or exception files, or null if active. |
| `records[].fields` | Key-value map containing all non-empty Common Data Format (CDF) entity and registration attributes. |
| `records[].retrieved_at` | ISO 8601 timestamp recording when the record was extracted from the archive. |

### Notes

- To paginate, provide the opaque `cursor` returned from the previous request to stay pinned to the same publication, file, ETag, and row offset.
- Explicit publications can be targeted using `publication_id` with the regex pattern `^[0-9]{8}-[0-9]{4}$` (defaulting to the latest release).
- Files larger than the 32 MiB fetch limit fail with an `exceeds_fetch_cap` error; retrieve the raw download URL via [gleif/source-status](source-status.md) instead.
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/records-changes.json`](../../../catalog/models/gleif/records-changes.json) · Store page: https://www.sandbase.ai/model/gleif/records-changes
