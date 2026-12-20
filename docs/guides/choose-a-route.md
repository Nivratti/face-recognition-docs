# Choose a route

Three routes compare faces. They use the same code and give the same score and decision, so choose by what you have at hand.

<div class="fr-cards fr-cards--three" markdown>
[:lucide-images: **Two images** <span>You have both photos now and store no embedding. Use `/verify_face`.</span>](../reference/verify-face.md){ .fr-card }
[:lucide-scan-face: **Embedding and image** <span>You stored an embedding earlier and a new photo arrives. Use `/verify_embedding`.</span>](../reference/verify-embedding.md){ .fr-card }
[:lucide-binary: **Two embeddings** <span>You have both embeddings and need no photo. Use `/compare_embeddings`.</span>](../reference/compare-embeddings.md){ .fr-card }
</div>

## Compare the cost

| | Two images | Embedding and image | Two embeddings |
|---|---|---|---|
| Photos sent per check | 2 | 1 | 0 |
| Faces processed per check | 2 | 1 | 0 |
| Relative time | Longest | About half | Shortest |
| You store biometric data | No | Yes | Yes |
| You must prove where embeddings came from | No | Yes | Yes |

Speed depends on your host and photos. Measure it there before you plan capacity.

## One check, no embedding stored

Use this for a single decision, such as a selfie against an ID photo.

<ol class="fr-flow fr-flow--numbered">
<li><strong>Collect</strong>Your backend receives both photos.</li>
<li class="fr-flow__accent"><strong>Compare</strong><code>POST /verify_face</code></li>
<li><strong>Act</strong>Branch on the label and delete the photos.</li>
</ol>

## Repeated checks of one person

Use this when the same person returns, such as at a login.

<ol class="fr-flow fr-flow--numbered">
<li><strong>Enroll</strong>Extract an embedding from a trusted photo.</li>
<li><strong>Store</strong>Keep the whole embedding object, encrypted, in your system.</li>
<li class="fr-flow__accent"><strong>Compare</strong>Verify the stored embedding with each new photo.</li>
<li><strong>Act</strong>Branch on the label.</li>
</ol>

Step 1 is [`/extract_embedding`](../reference/extract-embedding.md) and step 3 is [`/verify_embedding`](../reference/verify-embedding.md). The service has no database, so steps 2 and 4 are yours. Read [why embeddings need protection](../reference/embeddings.md#not-authenticated) before you store any.

!!! tip "Extract while you compare"
    Send `return_embeddings=true` with a comparison to get the embeddings it computed, without a second request. The installation must allow clients to receive embeddings.

## Not a search

To compare one face with many, you would call a route once per stored person. The threshold is meant for one comparison: with many, a false match becomes much more likely. 1:N identification is not part of this service.

<div class="fr-next" markdown>
[Scores and decisions](decisions.md)
[Code examples](examples.md)
</div>
