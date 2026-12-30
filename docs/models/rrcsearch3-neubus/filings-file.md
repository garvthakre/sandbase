# Railroad Commission of Texas Filings File API: pricing, parameters and code examples

`rrcsearch3-neubus/filings-file` · data API · Railroad Commission of Texas · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railroad-commission-of-texas.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rrcsearch3-neubus%2Ffilings-file#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Downloading a Texas RRC filing's PDF after filings_search: call with offset 0, then with next_offset until complete is true, and join the decoded parts in order.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rrcsearch3-neubus%2Ffilings-file#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rrcsearch3-neubus%2Ffilings-file#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rrcsearch3-neubus/filings-file", "file_id": "b5c09d75-da79-4366-a5a0-a9e07756b88c", "profile_id": 3}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rrcsearch3-neubus/filings-file', {'file_id': 'b5c09d75-da79-4366-a5a0-a9e07756b88c', 'profile_id': 3})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rrcsearch3-neubus/filings-file", {
  "file_id": "b5c09d75-da79-4366-a5a0-a9e07756b88c",
  "profile_id": 3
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
	result, err := c.Run(ctx, "rrcsearch3-neubus/filings-file", sandbase.Params{
		"file_id": "b5c09d75-da79-4366-a5a0-a9e07756b88c",
		"profile_id": 3,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rrcsearch3-neubus/filings-file` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `length` | number |  | Most bytes to return (default and maximum 5242880).  |
| `offset` | number |  | First byte to return (default 0); pass the previous answer's next_offset.  |
| `file_id` | string | yes | records[].files[].file_id from filings_search. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `profile_id` | number | yes | The profile_id the file was found under.  |

## Details

This API retrieves the binary content of a specific Railroad Commission of Texas filing document as a base64-encoded string. It requires a `file_id` and `profile_id`, typically obtained from search results, along with optional byte offsets to paginate through larger files.

### Use cases

- Download official regulatory PDF documents filed with the Railroad Commission of Texas.
- Retrieve large public well logs or permit filings in manageable 5 MiB binary chunks.
- Reconstruct multi-part filing documents locally by concatenating decoded base64 segments.
- Archive historical oil and gas compliance filings returned from search queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rrcsearch3-neubus/filings-file" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_id": "b5c09d75-da79-4366-a5a0-a9e07756b88c", "profile_id": 3}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file_id` | string | Yes | records[].files[].file_id from filings_search. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `length` | number | No | Most bytes to return (default and maximum 5242880). |
| `offset` | number | No | First byte to return (default 0); pass the previous answer's next_offset. |
| `profile_id` | number | Yes | The profile_id the file was found under. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "content_base64": "DQoNCg0KDQolUERGLTEuNQ0lpunPxCANMjMyMyAwIG9iag08PC9MaW5lYXJpemVkIDEvTyAyMzI1L0ggWyA5OTIgMjMyMl0vTCA3NDA0NTkwL0UgODIxMDAvTiA5ODEvVCA3MzU4MDEyPj4NZW5kb2JqDSAgI...",
  "file_id": "b5c09d75-da79-4366-a5a0-a9e07756b88c",
  "length": 5242880,
  "mime_type": "application/octet-stream",
  "next_offset": 5242880,
  "offset": 0,
  "page_count": null,
  "profile_id": 3,
  "size_bytes": 7414914
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Indicates whether the entire file has been returned (`true`) or if further chunks remain (`false`). |
| `content_base64` | The chunk of file data encoded as a base64 string. |
| `file_id` | The UUID identifier of the retrieved file. |
| `length` | The number of bytes included in this chunk, up to a maximum of 5,242,880 bytes (5 MiB). |
| `mime_type` | The MIME type of the file content, such as `application/octet-stream`. |
| `next_offset` | The byte offset to provide in the subsequent request to fetch the next chunk. |
| `offset` | The starting byte position returned in this response. |
| `page_count` | The total number of document pages, or `null` if not determined. |
| `profile_id` | The integer profile identifier under which the file is stored. |
| `size_bytes` | The total size of the complete file in bytes. |

### Notes

- Obtain the required `file_id` and `profile_id` by first querying [rrcsearch3-neubus/filings-search](filings-search.md).
- Responses are capped at a maximum of 5,242,880 bytes (5 MiB); files larger than this limit require sequential requests using `next_offset` until `complete` is `true`.
- `file_id` must be formatted as a standard 36-character UUID string.
- Data comes from Railroad Commission of Texas and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rrcsearch3-neubus/filings-file.json`](../../../catalog/models/rrcsearch3-neubus/filings-file.json) · Store page: https://www.sandbase.ai/model/rrcsearch3-neubus/filings-file
