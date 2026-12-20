# Extract an embedding

<div class="fr-endpoint">
<span class="fr-method fr-method--post">POST</span>
<span class="fr-endpoint__path">/extract_embedding</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span><span class="fr-badge fr-badge--optional">multipart/form-data</span></span>
<p class="fr-endpoint__desc">Returns the embedding of the face in one image, ready to store.</p>
</div>

## Request

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" -F image=@a.jpg \
  http://127.0.0.1:18082/extract_embedding
```

| Field | | Value |
|---|---|---|
| `image` | <span class="fr-badge fr-badge--required">Required</span> | [Image file](rest-api.md#image-requirements) with one face |
| `pipeline` | <span class="fr-badge fr-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |
| `use_largest` | <span class="fr-badge fr-badge--optional">Optional</span> | `true` to use the largest face when the image has several |
| `encoding` | <span class="fr-badge fr-badge--optional">Optional</span> | `base64` (default) or `json` |

## Response

```json
{
  "success": true,
  "request_id": "0d2f6c1e5b9a4f0c8e7d3a6b1c4f9e20",
  "api_version": "1.0",
  "embedding": {
    "schema_version": "1.0",
    "pipeline": "...",
    "embeddings": [{
      "model_id": "...",
      "model_version": "...",
      "embedding_space_id": "...",
      "dimensions": 512,
      "dtype": "float32",
      "normalization": "l2",
      "encoding": "base64",
      "vector": "..."
    }]
  },
  "details": {"face_detection": {"count": 1, "faces": ["..."]}}
}
```

Store the whole `embedding` object, not only `vector`. [Without its other fields](embeddings.md) a vector cannot be compared safely later.

If the installation does not hand out embeddings, the answer is HTTP 403 with `access_denied`. Ask the operator of the service.

!!! warning "The service keeps no copy"
    Once the answer is sent, the embedding exists only where you put it. You are responsible for consent, encryption, access and deletion.

<div class="fr-next" markdown>
[Compare it with an image](verify-embedding.md)
[Compare it with another embedding](compare-embeddings.md)
[Embedding format](embeddings.md)
</div>
