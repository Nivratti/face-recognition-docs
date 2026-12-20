# Privacy and records

Photos of faces and embeddings are biometric data. The service processes them on your host and does not store them by default, but it does keep a record of each comparison.

| Data | Kept by the service |
|---|---|
| Photos | Not by default. The operator can turn on saving, and saved photos are always encrypted. |
| Embeddings | No. They are only returned to the caller. |
| Audit records | Yes, by default. See below. |

A request cannot turn on the saving of photos.

## Audit records

By default the service writes a record before it answers a recognition request. It holds the request ID, time, operation, label, score, threshold, number of faces, error code and version information. It never holds photos, embeddings, boxes or landmarks.

Records are kept for 365 days and saved photos for 180 days, unless the operator sets other values. Records are encrypted only when the operator has configured an encryption key.

!!! note "Records are personal data"
    A decision about a person is personal data, even without a photo. Include the records in your own rules for access, retention and deletion.

## Erase one request

With the [admin key](../reference/auth.md#admin-key), an operator can erase the records and saved photos of one request. Keep the `request_id` of your requests so that you can find them.

```bash
curl -sS -X DELETE -H "X-Admin-Key: $FR_ADMIN_KEY" \
  http://127.0.0.1:18082/records/8d4305e3a0ad4cb3a5e62b6a30137034
```

Copies in backups are not erased.

## Your responsibilities

- Have a legal basis, such as consent, for each photo and embedding you process.
- Encrypt stored photos and embeddings, limit access and delete them on time.
- [Protect stored embeddings from being replaced](../reference/embeddings.md#not-authenticated).
- Keep photos, embeddings and scores out of your application logs.

An embedding is not anonymous. It can identify a person to anyone who can compare it.

<div class="fr-next" markdown>
[Embedding format](../reference/embeddings.md)
[Common questions](faq.md)
</div>
