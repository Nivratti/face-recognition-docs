# Embedding format

An embedding is a list of numbers that describes a face. It is biometric data. The service sends and accepts it as a collection that also says what made it. `"..."` stands for values that depend on your installation.

<div class="fr-annotated" markdown>

```json
{
  "schema_version": "1.0",
  "pipeline": "...",
  "embeddings": [{
    "model_id": "...",
    "model_version": "...",
    "embedding_space_id": "...",
    "dimensions": 512,
    "dtype": "float32",
    "normalization": "l2",
    "encoding": "base64",
    "vector": "..."
  }]
}
```

<ol class="fr-legend">
<li><code>schema_version</code> is the version of this format.</li>
<li><code>pipeline</code>, <code>model_id</code> and <code>model_version</code> identify what made the embedding.</li>
<li><code>embedding_space_id</code> names the space. Only vectors of one space can be compared.</li>
<li><code>dimensions</code>, <code>dtype</code> and <code>normalization</code> describe the numbers.</li>
<li><code>vector</code> holds them in the given <code>encoding</code>.</li>
</ol>

</div>

**Store the whole object, not only the vector.** Without the other fields a vector cannot be compared safely later.

## Encodings

| Encoding | Vector | For 512 dimensions |
|---|---|---|
| `base64` | The float32 values as little-endian bytes | 2048 bytes, 2732 characters |
| `json` | A list of numbers | 512 numbers |

Both give back exactly the same float32 values, so the score does not depend on the encoding.

=== "Python"

    ```python
    import base64
    import numpy as np

    entry = collection["embeddings"][0]
    vector = np.frombuffer(base64.b64decode(entry["vector"]), dtype="<f4")
    ```

=== "JavaScript"

    ```javascript
    const entry = collection.embeddings[0];
    const bytes = Uint8Array.from(atob(entry.vector), c => c.charCodeAt(0));
    const view = new DataView(bytes.buffer);
    const vector = Float32Array.from({length: entry.dimensions}, (_, i) => view.getFloat32(i * 4, true));
    ```

## Not authenticated

!!! danger "A valid embedding is not a genuine one"
    The service checks the structure and compatibility of an embedding it receives. It does not check, and cannot tell:

    - that this service produced the vector;
    - that it came from a real photo, or from the person it is stored for;
    - that it was not copied, replaced or computed to match someone.

There is no signature or other proof of origin in format 1.0. `model_id`, `pipeline` and the other fields are the caller's claims. The calling system must authenticate who may enroll, store and send embeddings, and protect their integrity in storage and transport.

## What is checked

| Problem | Error |
|---|---|
| Missing or unknown field, wrong type, unsupported schema version, more than 16 entries | `invalid_embedding` |
| Wrong length, dimensions, dtype or normalization for the model | `invalid_embedding` |
| Not Base64, not a number, infinite or NaN, all zeros | `invalid_embedding` |
| L2 length further than 0.001 from 1 | `invalid_embedding` |
| Two embeddings of one space | `invalid_embedding` |
| Made by a model or pipeline this installation does not accept | `incompatible_embedding` |

The vector is not normalized again, so a comparison uses exactly what was stored.

## Compatibility

Two embeddings with the same number of dimensions are not always comparable. The service compares only embeddings made by a processing version it accepts, and answers `incompatible_embedding` otherwise.

There is no conversion between versions. If an upgrade changes the version, compute the embeddings again from images you are allowed to keep. Ask your vendor before an upgrade whether stored embeddings stay valid.

<div class="fr-next" markdown>
[Extract an embedding](extract-embedding.md)
[Privacy and records](../support/privacy.md)
</div>
