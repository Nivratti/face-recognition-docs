# Detect faces

<div class="fr-endpoint">
<span class="fr-method fr-method--post">POST</span>
<span class="fr-endpoint__path">/detect_face</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span><span class="fr-badge fr-badge--optional">multipart/form-data</span></span>
<p class="fr-endpoint__desc">Finds all faces in one image, largest first.</p>
</div>

## Request

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" -F image=@a.jpg \
  http://127.0.0.1:18082/detect_face
```

| Field | | Value |
|---|---|---|
| `image` | <span class="fr-badge fr-badge--required">Required</span> | [Image file](rest-api.md#image-requirements) |
| `pipeline` | <span class="fr-badge fr-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |

## Response

```json
{
  "success": true,
  "request_id": "5be0c7a91d3e4f6f9a2b8c4d7e1f0a35",
  "api_version": "1.0",
  "details": {
    "face_detection": {
      "count": 1,
      "faces": [{
        "box": [180.9, 58.7, 270.4, 178.9],
        "confidence": 0.8364,
        "landmarks": [
          [204.4, 100.9], [247.3, 102.9], [224.1, 128.8],
          [202.8, 139.1], [244.8, 141.1]
        ]
      }]
    }
  }
}
```

An image without a face is a normal answer here: HTTP 200, `count` 0 and an empty list. Small faces are listed too. The 30 pixel minimum applies only when an embedding is computed.

[Boxes and landmarks](responses.md#faces-and-coordinates) are in pixels of the upright image.

<div class="fr-next" markdown>
[Coordinates explained](responses.md#faces-and-coordinates)
[Extract an embedding](extract-embedding.md)
</div>
