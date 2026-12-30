# Ollama model library Tag API: pricing, parameters and code examples

`ollama/tag` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Ftag#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get exact download bytes and layer digests for a tag; pass a model layer's `short_digest` to layer_metadata for GGUF metadata such as context_length and embedding_length.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Ftag#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Ftag#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/tag", "model_param": "nomic-embed-text", "tag": "latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/tag', {'model_param': 'nomic-embed-text', 'tag': 'latest'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/tag", {
  "model_param": "nomic-embed-text",
  "tag": "latest"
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
	result, err := c.Run(ctx, "ollama/tag", sandbase.Params{
		"model_param": "nomic-embed-text",
		"tag": "latest",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ollama/tag` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string | yes | Tag after the colon, e.g. `latest`, `0.6b`, `137m-v1.5-fp16`. Pattern: ^[A-Za-z0-9._-]+$.  |
| `model_param` | string | yes | Model name as on ollama.com: `nomic-embed-text` (official, namespace `library`) or `namespace/name` for a community model (e.g. `aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF`). No `:tag`. Pattern:…  |
| `include_manifest` | boolean |  | Also fetch the registry manifest (one extra request) for exact byte sizes. Default true.  |

## Details

Returns detailed metadata, model configuration, and layer information for a specific tag of an Ollama model. It accepts a model identifier, a tag string, and an optional flag to fetch exact OCI registry byte sizes. The output includes model architecture, parameter counts, runtime settings, and individual blob digests.

### Use cases

- Verify exact download sizes and layer byte totals before pulling an image.
- Extract the short_digest of a model layer to inspect downstream GGUF tensor details.
- Inspect runtime parameters such as default context window length (num_ctx).
- Audit layer digests and license contents for compliance before deployment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/tag" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "nomic-embed-text", "tag": "latest"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_manifest` | boolean | No | Also fetch the registry manifest (one extra request) for exact byte sizes. Default true. |
| `model_param` | string | Yes | Model name as on ollama.com: `nomic-embed-text` (official, namespace `library`) or `namespace/name` for a community model (e.g. `aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF`). No `:tag`. Pattern: ^[A-Za-z0-9._-]+(/[A-Za-z0-9._-]+)?$. |
| `tag` | string | Yes | Tag after the colon, e.g. `latest`, `0.6b`, `137m-v1.5-fp16`. Pattern: ^[A-Za-z0-9._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "architecture": "nomic-bert",
  "capabilities": [
    "embedding"
  ],
  "description": "A high-performing open embedding model with a large token context window.",
  "layers": [
    {
      "short_digest": "970aa74c0a90",
      "size_text": "274MB",
      "summary": "arch nomic-bert · parameters 137M · quantization F16",
      "type": "model",
      "url": "https://ollama.com/library/nomic-embed-text:latest/blobs/970aa74c0a90"
    }
  ],
  "manifest": {
    "config": {
      "digest": "sha256:31df23ea7daa448f9ccdbbcecce6c14689c8552222b80defd3830707c0139d4f",
      "media_type": "application/vnd.docker.container.image.v1+json",
      "size_bytes": 420
    },
    "layers": [
      {
        "digest": "sha256:970aa74c0a90ef7482477cf803618e776e173c007bf957f635f1015bfcfef0e6",
        "media_type": "application/vnd.ollama.image.model",
        "size_bytes": 274290656
      }
    ],
    "media_type": "application/vnd.docker.distribution.manifest.v2+json",
    "schema_version": 2,
    "total_bytes": 274302450,
    "url": "https://registry.ollama.ai/v2/library/nomic-embed-text/manifests/latest"
  },
  "model": "nomic-embed-text",
  "model_url": "https://ollama.com/library/nomic-embed-text",
  "name": "nomic-embed-text:latest",
  "namespace": "library",
  "observed_at_ms": 1798478184458,
  "parameters": "137M",
  "params": {
    "num_ctx": 8192
  },
  "pulls": 102000000,
  "pulls_text": "102M",
  "quantization": "F16",
  "short_digest": "0a109f422b47",
  "size_text": "274MB",
  "sizes": [],
  "tag": "latest",
  "updated_at": "2024-02-21T17:26:00Z",
  "updated_relative": "2 years ago",
  "url": "https://ollama.com/library/nomic-embed-text:latest"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `architecture` | Neural network architecture type of the model, such as 'nomic-bert'. |
| `capabilities[]` | Model functionality tags supported by the build, such as 'embedding'. |
| `layers[].short_digest` | First 12 characters of the SHA256 digest identifying the specific layer blob. |
| `layers[].type` | Purpose of the layer blob, such as 'model', 'license', or 'params'. |
| `manifest.total_bytes` | Sum of all layer sizes in the manifest, expressed as an integer byte count. |
| `manifest.layers[].digest` | Full SHA256 digest string with 'sha256:' prefix for the OCI registry layer. |
| `parameters` | Total parameter count of the model represented as a string, such as '137M'. |
| `params.num_ctx` | Default context window size in tokens configured in the model parameters. |
| `quantization` | Weight quantization format used in the model weights, such as 'F16'. |

### Notes

- The model_param input accepts plain names for official library models (e.g. 'nomic-embed-text') or 'namespace/name' for community models, excluding the ':tag' suffix.
- Setting include_manifest to false skips the secondary registry request, omitting the manifest object and its exact byte counts.
- To retrieve available tags for a given model prior to calling this endpoint, use [ollama/model-tags](model-tags.md).
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/tag.json`](../../../catalog/models/ollama/tag.json) · Store page: https://www.sandbase.ai/model/ollama/tag
