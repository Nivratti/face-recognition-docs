# Read the response

Check the HTTP status and `success` before reading the label. Every recognition answer starts with the same three fields. The values in the examples are illustrative, and `"..."` stands for content left out.

## Decision returned

<div class="fr-annotated" markdown>

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "matching": {"label": "match", "score": 78.42},
  "details": {
    "matching_info": {
      "pipeline": "...",
      "profile": "default",
      "threshold": 35.0
    },
    "reference_image": {"face_detection": {"count": 1, "faces": ["..."]}},
    "target_image": {"face_detection": {"count": 1, "faces": ["..."]}}
  }
}
```

<ol class="fr-legend">
<li><code>success</code> is <code>true</code> when the question was answered.</li>
<li><code>request_id</code> is made by the server. It is also in the <code>X-Request-Id</code> header. Log it for support.</li>
<li><code>matching.label</code> is the decision: <code>match</code> or <code>no_match</code>. Use it to branch.</li>
<li><code>matching.score</code> runs from 0 to 100 and is rounded to two decimals. It is not a probability.</li>
<li><code>matching_info</code> says which settings and threshold made the decision.</li>
<li><code>face_detection</code> lists the faces found in each image. The first one was compared.</li>
</ol>

</div>

`no_match` has the same shape and is also HTTP 200 with `success: true`.

## No answer

<div class="fr-annotated" markdown>

```json
{
  "success": false,
  "request_id": "9563699ceed240fca7a1d33a7adb664b",
  "api_version": "1.0",
  "error": {
    "code": "no_face",
    "message": "No face detected in reference image.",
    "field": "reference_image"
  }
}
```

<ol class="fr-legend">
<li><code>success</code> is <code>false</code> and there is no <code>matching</code>.</li>
<li><code>error.code</code> is the value to branch on. See <a href="../errors/">all codes</a>.</li>
<li><code>error.message</code> explains the problem for logs. It never repeats submitted content.</li>
<li><code>error.field</code> names the request field at fault, or is <code>null</code>.</li>
</ol>

</div>

## What each route returns

A part that a route does not compute is absent. It is never empty or `null`.

| Route | Sections |
|---|---|
| `/verify_face` | `matching`, `details.matching_info`, `details.reference_image`, `details.target_image` |
| `/verify_embedding` | `matching`, `details.matching_info`, `details.target_image` |
| `/compare_embeddings` | `matching`, `details.matching_info` |
| `/extract_embedding` | `embedding`, `details.face_detection` |
| `/detect_face` | `details.face_detection` |

`return_embeddings=true` adds `embeddings`. Ignore fields you do not know, because an installation can add some under `details`.

## Faces and coordinates

```json
{
  "box": [180.9, 58.7, 270.4, 178.9],
  "confidence": 0.8364,
  "landmarks": [
    [204.4, 100.9], [247.3, 102.9], [224.1, 128.8],
    [202.8, 139.1], [244.8, 141.1]
  ]
}
```

| Field | Meaning |
|---|---|
| `box` | `[x1, y1, x2, y2]`: the left, top, right and bottom edge |
| `confidence` | How sure the service is that this is a face, up to 1. It says nothing about quality or identity. |
| `landmarks` | Left eye, right eye, nose, left mouth corner, right mouth corner, as seen in the picture |

Coordinates are pixels of the image **after** its EXIF orientation is applied, measured from the top left corner. Apply the orientation before you draw a box on the original file. Faces are sorted by box area, largest first.

<div class="fr-next" markdown>
[Scores and decisions](../guides/decisions.md)
[Look up an error](errors.md)
</div>
