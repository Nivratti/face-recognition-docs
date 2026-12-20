# Error codes

Branch on `error.code`. Treat a missing or unreadable response as an unanswered request.

!!! danger "An error is not a decision"
    Never treat an error as `match` or as `no_match`. No decision was returned.

<div class="fr-outcomes">
<div class="fr-outcome fr-outcome--bad"><div class="fr-outcome__title">Fix the request</div><span class="fr-outcome__meta">400 · 401 · 403 · 404 · 405 · 413</span><p>The request, key, file or embedding needs to change. Do not retry unchanged.</p></div>
<div class="fr-outcome fr-outcome--warn"><div class="fr-outcome__title">Use other input</div><span class="fr-outcome__meta">422</span><p>The request was understood, but this photo or embedding cannot be used.</p></div>
<div class="fr-outcome fr-outcome--info"><div class="fr-outcome__title">Retry later</div><span class="fr-outcome__meta">408 · 503 · 500</span><p>The service could not finish. Retry with a bounded delay.</p></div>
</div>

## Fix the request

| HTTP | Code | Recovery |
|---|---|---|
| 400 | `invalid_request` | A field is missing, unknown, repeated or badly typed, or an option is in the URL. Check the [request rules](rest-api.md#request-rules). |
| 400 | `invalid_image` | The file is empty or cannot be read. Export a valid JPEG or PNG. |
| 400 | `unsupported_image_format` | Convert to a [supported format](rest-api.md#image-requirements). |
| 400 | `invalid_embedding` | The embedding is malformed. See [what is checked](embeddings.md#what-is-checked). |
| 400 | `invalid_pipeline`, `invalid_profile` | Remove the option, or use a value supplied by your vendor. |
| 401 | `authentication_required`, `invalid_credentials` | Check the [API key](auth.md). |
| 403 | `access_denied` | This is not permitted by the installation, such as [receiving embeddings](auth.md#who-may-receive-embeddings). |
| 404 | `not_found` | Check the path. |
| 405 | `method_not_allowed` | Use the method in the [overview](rest-api.md). |
| 413 | `image_too_large`, `request_too_large` | Send a smaller image or body. |

## Use other input

| HTTP | Code | Recovery |
|---|---|---|
| 422 | `no_face` | [Use a clearer photo](../guides/photos.md). |
| 422 | `multiple_faces` | Crop the photo, or send `use_largest=true`. |
| 422 | `face_too_small` | Use a closer or larger photo. The face must be at least 30 pixels wide and high. |
| 422 | `incompatible_embedding` | [Extract the embedding again](embeddings.md#compatibility). |

## Retry later

| HTTP | Code | Recovery |
|---|---|---|
| 408 | `upload_timeout` | The upload took too long. Check the connection and send a smaller file. |
| 503 | `service_busy`, `queue_timeout`, `inference_timeout` | Reduce concurrency and retry with a bounded delay. Honor `Retry-After` when present. |
| 503 | `engine_not_ready`, `audit_unavailable` | Pause traffic and check [readiness](health.md). |
| 503 | `license_invalid` | Retrying does not help. Ask the operator to check the license and the host clock. |
| 500 | `internal_error` | Keep the `request_id` and [contact support](../support/help.md#contact-support) if it repeats. |

`error.field` names the field at fault, such as `target_image`, or is `null`. Messages never repeat submitted content.

<div class="fr-next" markdown>
[Troubleshooting](../support/help.md)
[Photos that work](../guides/photos.md)
</div>
