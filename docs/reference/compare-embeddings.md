# Compare two embeddings

<div class="fr-endpoint">
<span class="fr-method fr-method--post">POST</span>
<span class="fr-endpoint__path">/compare_embeddings</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span><span class="fr-badge fr-badge--optional">application/json</span></span>
<p class="fr-endpoint__desc">Compares two stored embeddings. No image is processed.</p>
</div>

## Request

```json
{
  "reference_embedding": {"schema_version": "1.0", "pipeline": "...", "embeddings": ["..."]},
  "target_embedding": {"schema_version": "1.0", "pipeline": "...", "embeddings": ["..."]}
}
```

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" \
  -H 'Content-Type: application/json' -d @compare.json \
  http://127.0.0.1:18082/compare_embeddings
```

| Field | | Value |
|---|---|---|
| `reference_embedding` | <span class="fr-badge fr-badge--required">Required</span> | [Embedding collection](embeddings.md) as a JSON object |
| `target_embedding` | <span class="fr-badge fr-badge--required">Required</span> | Embedding collection to compare with it |
| `pipeline` | <span class="fr-badge fr-badge--optional">Optional</span> | Leave unset, unless your vendor gives you a value |
| `profile` | <span class="fr-badge fr-badge--optional">Optional</span> | Decision profile. Leave unset, unless your vendor gives you a value |

The body may hold up to 1 MiB.

## Response

```json
{
  "success": true,
  "request_id": "7e7b20828d2b4981a8a83132feebcb41",
  "api_version": "1.0",
  "matching": {"label": "match", "score": 78.42},
  "details": {
    "matching_info": {"pipeline": "...", "profile": "default", "threshold": 35.0}
  }
}
```

The score is the one `/verify_face` gives for the photos behind the two embeddings.

!!! danger "Neither embedding is authenticated"
    The service cannot tell where a vector came from. [Control who can store and send embeddings](embeddings.md#not-authenticated).

<div class="fr-next" markdown>
[Embedding format](embeddings.md)
[Scores and decisions](../guides/decisions.md)
[Choose a route](../guides/choose-a-route.md)
</div>
