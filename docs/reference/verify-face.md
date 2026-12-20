# Compare two images

<div class="fr-endpoint">
<span class="fr-method fr-method--post">POST</span>
<span class="fr-endpoint__path">/verify_face</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span><span class="fr-badge fr-badge--optional">multipart/form-data</span></span>
<p class="fr-endpoint__desc">Finds the face in each image and compares the two.</p>
</div>

## Request

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" \
  -F reference_image=@a.jpg -F target_image=@b.jpg \
  http://127.0.0.1:18082/verify_face
```

| Field | | Value |
|---|---|---|
| `reference_image` | <span class="fr-badge fr-badge--required">Required</span> | [Image file](rest-api.md#image-requirements) with the face you trust |
| `target_image` | <span class="fr-badge fr-badge--required">Required</span> | Image file with the face to check |
| `pipeline` | <span class="fr-badge fr-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |
| `profile` | <span class="fr-badge fr-badge--optional">Optional</span> | Decision profile. Leave unset, unless your vendor gives you a value |
| `use_largest` | <span class="fr-badge fr-badge--optional">Optional</span> | `true` to use the largest face when an image has several |
| `return_embeddings` | <span class="fr-badge fr-badge--optional">Optional</span> | `true` to return both embeddings as well |
| `encoding` | <span class="fr-badge fr-badge--optional">Optional</span> | `base64` (default) or `json`, for returned embeddings |

## Response

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "matching": {"label": "match", "score": 78.42},
  "details": {
    "matching_info": {"pipeline": "...", "profile": "default", "threshold": 35.0},
    "reference_image": {"face_detection": {"count": 1, "faces": ["..."]}},
    "target_image": {"face_detection": {"count": 1, "faces": ["..."]}}
  }
}
```

With `return_embeddings`, a section `embeddings` holds `reference` and `target`, each a complete [embedding collection](embeddings.md) to store.

## Common problems

| Code | What to do |
|---|---|
| `no_face` | Use a clearer photo. `error.field` names the image at fault. |
| `multiple_faces` | Crop the photo, or send `use_largest=true` when the largest face is surely the right one. |
| `face_too_small` | Use a photo where the face is at least 30 pixels wide and high. |

When neither image has a usable face, only the reference is reported, because it is processed first.

<div class="fr-next" markdown>
[Read the response](responses.md)
[Scores and decisions](../guides/decisions.md)
[All error codes](errors.md)
</div>
