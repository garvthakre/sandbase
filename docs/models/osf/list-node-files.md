# Open Science Framework List Node Files API: pricing, parameters and code examples

`osf/list-node-files` · data API · Open Science Framework · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-science-framework.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osf%2Flist-node-files#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When inspecting datasets, PDFs, code, or supplementary materials attached to an OSF project.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osf%2Flist-node-files#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osf%2Flist-node-files#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osf/list-node-files", "node_id": "ezum7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osf/list-node-files', {'node_id': 'ezum7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osf/list-node-files", {
  "node_id": "ezum7"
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
	result, err := c.Run(ctx, "osf/list-node-files", sandbase.Params{
		"node_id": "ezum7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osf/list-node-files` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `node_id` | string | yes | OSF node identifier (e.g. 'ezum7') or osf.io URL.  |
| `provider` | string |  | Storage provider name (default 'osfstorage').  |
| `page_size` | number |  | Files per page (default 25).  |

## Details

This API lists files and folders stored in an Open Science Framework (OSF) project's storage provider, returning file metadata, download counts, hashes, and URLs. It requires a project identifier or OSF URL, with optional parameters for pagination and storage provider selection.

### Use cases

- Retrieve direct download links for datasets and supplementary documents attached to an OSF project.
- Verify local copies of research files against MD5 or SHA256 checksums.
- Monitor file engagement by reading total download counts across project assets.
- Inspect the directory hierarchy and file sizes of public research repositories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osf/list-node-files" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"node_id": "ezum7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `node_id` | string | Yes | OSF node identifier (e.g. 'ezum7') or osf.io URL. |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Files per page (default 25). |
| `provider` | string | No | Storage provider name (default 'osfstorage'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "files": [
    {
      "date_created": "2015-09-10T15:59:13.040000Z",
      "date_modified": "2018-09-18T10:32:08.494084",
      "download_url": "https://osf.io/download/k9rnd/",
      "downloads": 1290,
      "guid": "k9rnd",
      "id": "55f1a8d18c5e4a093bc70500",
      "kind": "file",
      "materialized_path": "/RPP_Supplement.pdf",
      "md5": "56251d5c21b88062f8fdc44875f97a80",
      "name": "RPP_Supplement.pdf",
      "sha256": "f2776183ac39447b658cb7cb0ce15f76f9f55c3997d83fc2ab75a625e58741dc",
      "size_bytes": 822893,
      "web_url": "https://osf.io/ezum7/files/osfstorage/55f1a8d18c5e4a093bc70500"
    }
  ],
  "node_id": "ezum7",
  "page": 1,
  "page_size": 25,
  "provider": "osfstorage",
  "total": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `files[].id` | The unique internal identifier for the file or folder. |
| `files[].kind` | The type of storage item, designating whether it is a 'file' or a 'folder'. |
| `files[].name` | The file or folder name, including extension for files. |
| `files[].materialized_path` | The full path of the item within the storage provider, starting with a forward slash. |
| `files[].size_bytes` | The size of the file in bytes, or null for folders. |
| `files[].downloads` | The total number of times the file has been downloaded, or null for folders. |
| `files[].download_url` | The direct URL to download the file contents, or null for folders. |
| `files[].md5` | The MD5 hexadecimal checksum for verifying file integrity, or null for folders. |
| `files[].sha256` | The SHA256 hexadecimal checksum for verifying file integrity, or null for folders. |
| `total` | The total number of files and folders available under the requested node and provider. |

### Notes

- The `node_id` parameter accepts either an alphanumeric OSF node ID (such as 'ezum7') or a full osf.io URL.
- File-specific fields like `download_url`, `downloads`, `md5`, `sha256`, and `size_bytes` return null when `kind` is 'folder'.
- Pagination is 1-based using `page` and `page_size`, defaulting to page 1 and 25 items per page.
- To look up project-level metadata before listing files, use [osf/get-node](get-node.md).
- Data comes from Open Science Framework and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osf/list-node-files.json`](../../../catalog/models/osf/list-node-files.json) · Store page: https://www.sandbase.ai/model/osf/list-node-files
