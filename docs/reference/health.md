# Health and service information

Use readiness to decide when to send traffic. Use health and live checks for process monitoring.

<div class="fr-endpoints">
<div class="fr-endpoint">
<span class="fr-method fr-method--get">GET</span>
<span class="fr-endpoint__path">/ready</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span></span>
<p class="fr-endpoint__desc">200 with <code>status</code> set to <code>ready</code> when the service can answer requests, otherwise 503.</p>
</div>
<div class="fr-endpoint">
<span class="fr-method fr-method--get">GET</span>
<span class="fr-endpoint__path">/health</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--optional">No key</span></span>
<p class="fr-endpoint__desc">200 with <code>status</code> set to <code>ok</code> while the process runs. <code>/live</code> gives the same answer.</p>
</div>
</div>

## Check readiness

```bash
curl -i -H "X-API-Key: $FR_API_KEY" http://127.0.0.1:18082/ready
```

```json
{"status": "ready", "request_id": "0bb5995cf0f9489c81926b0b204453de", "api_version": "1.0"}
```

A healthy process can still be starting, or have a problem with its license or record storage.

| Response | Action |
|---|---|
| 503 `engine_not_ready` | Pause traffic and check again after a short wait. |
| 503 `license_invalid` | Ask the operator to check the license and the host clock. |
| 503 `audit_unavailable` | Ask the operator to check the storage for records. |
| 401 | Correct the [API key](auth.md). |

## Service information

<div class="fr-endpoint">
<span class="fr-method fr-method--get">GET</span>
<span class="fr-endpoint__path">/info</span>
<span class="fr-endpoint__meta"><span class="fr-badge fr-badge--required">API key</span></span>
<p class="fr-endpoint__desc">What this installation offers. Read it instead of hard-coding limits.</p>
</div>

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" http://127.0.0.1:18082/info
```

| Field | Use it to |
|---|---|
| `pipelines[].profiles` | See the decision profiles and their thresholds |
| `image_formats` | See the accepted formats |
| `limits` | Read `max_upload_bytes`, `max_image_pixels` and `max_image_side` |
| `embedding_encodings`, `default_embedding_encoding` | Choose how embeddings are returned |
| `embedding_access` | See who may receive embeddings: `api`, `admin` or `off` |

<div class="fr-next" markdown>
[Error codes](errors.md)
[Troubleshooting](../support/help.md)
</div>
