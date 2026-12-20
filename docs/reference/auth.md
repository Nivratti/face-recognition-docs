# Authentication

Send the API key of your installation in the `X-API-Key` header.

```http
X-API-Key: <your-api-key>
```

| Endpoint | API key |
|---|---|
| All recognition routes | <span class="fr-badge fr-badge--required">Required</span> |
| `GET /ready`, `GET /info` | <span class="fr-badge fr-badge--required">Required</span> |
| `GET /health`, `GET /live` | <span class="fr-badge fr-badge--optional">Not used</span> |

For an application, inject the key through your backend's secret manager. `FR_API_KEY` in the examples is a variable of the client, not a setting of the service.

!!! danger "Keep the key on your backend"
    Keep API keys out of URLs, browser scripts, mobile apps and logs.

## Admin key

An installation can have a second key for operators, sent in the `X-Admin-Key` header. It is needed for metrics and for [erasing records](../support/privacy.md#erase-one-request). Never give it to an application that only compares faces.

## Who may receive embeddings

Returned embeddings are biometric data, so the operator can limit who gets them: every client with the API key, only requests that carry both keys, or nobody. Comparing embeddings you already store is not affected.

## Authentication errors

| HTTP | Code | Action |
|---|---|---|
| 401 | `authentication_required` | Add the `X-API-Key` header. |
| 401 | `invalid_credentials` | Use the current key of this installation. |
| 403 | `access_denied` | The key is valid, but this is not permitted here. Ask the operator. |

<div class="fr-next" markdown>
[Test the key with readiness](health.md)
[Compare two images](verify-face.md)
</div>
