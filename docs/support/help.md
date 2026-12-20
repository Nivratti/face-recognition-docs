# Troubleshooting

Start with the [readiness check](../reference/health.md) and the `error.code` of the failed request.

## Requests fail

| Symptom | Likely cause | Recovery |
|---|---|---|
| Connection refused | The service is stopped, or the host is wrong | Confirm the service is running. Inside another container, `127.0.0.1` is that container itself. |
| HTTP 401 | Missing or wrong API key | Check the `X-API-Key` header and the [current key](../reference/auth.md). |
| HTTP 403 when you extract an embedding | The installation does not hand out embeddings | Ask the operator about [embedding access](../reference/auth.md#who-may-receive-embeddings). |
| `invalid_request` | A misspelt field, a field sent twice, or an option in the URL | Check the [request rules](../reference/rest-api.md#request-rules). |
| `invalid_embedding` | The whole extraction answer was sent, or only the vector | Send the `embedding` object. [See the format](../reference/embeddings.md). |
| `service_busy` or `queue_timeout` | More requests than the service can take | Reduce concurrency and retry with a bounded delay. |
| `engine_not_ready` | The service is starting or stopping | Wait for [`/ready`](../reference/health.md). |

## The answer looks wrong

| Symptom | Likely cause | Recovery |
|---|---|---|
| `no_match` for the same person | A poor, turned or very tight photo, or the wrong face was used | Look at `face_detection` to see which face was found, and try [a better photo](../guides/photos.md). |
| The score equals the threshold, with `no_match` | The score shown is rounded | [The label is right](../guides/decisions.md#read-it-correctly). |
| A box is drawn in the wrong place | The EXIF orientation was not applied | [Turn the image first](../reference/responses.md#faces-and-coordinates). |

!!! tip "Keep the request ID"
    Every response has a `request_id`. Record it with the time so that support can trace a single request.

## Contact support

Use the contact that supplied your installation. Include the time with time zone, the `request_id`, the HTTP status and `error.code`.

!!! warning "Do not send"
    Photos, embeddings, API keys or license files.
