# Compare an embedding with an image

<div class="fr-endpoint">
<span class="fr-method fr-method--post">POST</span>
<span class="fr-endpoint__path">/verify_embedding</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span><span class="fr-badge fr-badge--optional">multipart/form-data</span></span>
<p class="fr-endpoint__desc">Compares a stored embedding with the face in one image.</p>
</div>

## Request

Save the `embedding` object of [an extraction](extract-embedding.md) as `reference.json`, then send it as a text field:

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" \
  -F 'reference_embedding=<reference.json' -F target_image=@b.jpg \
  http://127.0.0.1:18082/verify_embedding
```

The `<` tells cURL to send the content of the file as text. `@` would upload it as a file, which this field does not accept.

| Field | | Value |
|---|---|---|
| `reference_embedding` | <span class="fr-badge fr-badge--required">Required</span> | [Embedding collection](embeddings.md) as JSON text |
| `target_image` | <span class="fr-badge fr-badge--required">Required</span> | [Image file](rest-api.md#image-requirements) with the face to check |
| `pipeline` | <span class="fr-badge fr-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |
| `profile` | <span class="fr-badge fr-badge--optional">Optional</span> | Decision profile. Leave unset, unless your vendor gives you a value |
| `use_largest` | <span class="fr-badge fr-badge--optional">Optional</span> | `true` to use the largest face when the image has several |
| `return_embeddings` | <span class="fr-badge fr-badge--optional">Optional</span> | `true` to return the embedding of the target as well |
| `encoding` | <span class="fr-badge fr-badge--optional">Optional</span> | `base64` (default) or `json`, for the returned embedding |

## Response

```json
{
  "success": true,
  "request_id": "654b1250d02344baa20cdecdcd7bc7ae",
  "api_version": "1.0",
  "matching": {"label": "match", "score": 78.42},
  "details": {
    "matching_info": {"pipeline": "...", "profile": "default", "threshold": 35.0},
    "target_image": {"face_detection": {"count": 1, "faces": ["..."]}}
  }
}
```

There is no `details.reference_image`, because no reference image was sent. With `return_embeddings`, `embeddings` holds only `target`: the reference is already yours.

!!! danger "The embedding is not authenticated"
    The service checks its structure and compatibility only. A `match` says that two vectors are close, not that the reference came from a real photo. [Control who can store and send embeddings](embeddings.md#not-authenticated).

## Common problems

| Code | What to do |
|---|---|
| `invalid_embedding` | Send the complete collection, exactly as it was returned. |
| `incompatible_embedding` | [Extract the embedding again](embeddings.md#compatibility) with this installation. |
| `no_face`, `multiple_faces`, `face_too_small` | Use [another photo](../guides/photos.md). |

The embedding is checked before the image is decoded.

<div class="fr-next" markdown>
[Embedding format](embeddings.md)
[Read the response](responses.md)
[All error codes](errors.md)
</div>
