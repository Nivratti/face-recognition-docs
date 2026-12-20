# REST API overview

API version 1.0. The examples use the default local address `http://127.0.0.1:18082`. Use the address of your installation, and HTTPS whenever requests leave the host. Every answer is JSON.

Send your [API key](auth.md) in the `X-API-Key` header.

## Recognition

<div class="fr-endpoints" markdown>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--post">POST</span> <span class="fr-endpoint__path">[/verify_face](verify-face.md)</span> <span class="fr-endpoint__desc">Compare the faces in two images.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--post">POST</span> <span class="fr-endpoint__path">[/verify_embedding](verify-embedding.md)</span> <span class="fr-endpoint__desc">Compare a stored embedding with the face in an image.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--post">POST</span> <span class="fr-endpoint__path">[/compare_embeddings](compare-embeddings.md)</span> <span class="fr-endpoint__desc">Compare two embeddings. No image is needed.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--post">POST</span> <span class="fr-endpoint__path">[/extract_embedding](extract-embedding.md)</span> <span class="fr-endpoint__desc">Get the embedding of the face in an image.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--post">POST</span> <span class="fr-endpoint__path">[/detect_face](detect-face.md)</span> <span class="fr-endpoint__desc">Find all faces in an image.</span></div>
</div>

The three comparison routes use the same code and give the same score and decision for the same faces. [Choose a route](../guides/choose-a-route.md) helps to pick one.

## Service

<div class="fr-endpoints" markdown>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--get">GET</span> <span class="fr-endpoint__path">[/ready](health.md)</span> <span class="fr-endpoint__desc">200 when requests can be served, otherwise 503.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--get">GET</span> <span class="fr-endpoint__path">[/health](health.md)</span> <span class="fr-endpoint__desc">200 while the process runs.</span></div>
<div class="fr-endpoint" markdown="span"><span class="fr-method fr-method--get">GET</span> <span class="fr-endpoint__path">[/info](health.md#service-information)</span> <span class="fr-endpoint__desc">Available options, image formats and limits.</span></div>
</div>

## Request rules

- Image routes take `multipart/form-data`. `/compare_embeddings` takes JSON.
- Put every option in the body. URL parameters are refused.
- Unknown and repeated fields are refused, so a misspelt option is never ignored.

## Common options

| Field | Default | Meaning |
|---|---|---|
| `pipeline` | Set by the installation | Leave unset, unless your vendor gives you a value |
| `profile` | Set by the installation | Leave unset, unless your vendor gives you a value |
| `use_largest` | `false` | Accept an image with several faces and use the largest |
| `return_embeddings` | `false` | Also return the embeddings computed for this request |
| `encoding` | `base64` | `base64` or `json`, for returned embeddings |

Each route page lists the options it takes. The installation can set another default for `encoding`. A request cannot change the [threshold](../guides/decisions.md#the-threshold).

## Image requirements

| Item | Requirement |
|---|---|
| Formats | JPEG, PNG, WebP and BMP |
| Not supported | GIF, TIFF, HEIC and AVIF |
| File size | Up to 15 MiB per image by default. Your installation may set another limit. |
| Dimensions | Up to 64 million pixels and 30,000 pixels per side by default |
| Orientation | The EXIF orientation is applied |
| Animation | The first frame is used |
| Content | One face of at least 30 pixels. See [photos that work](../guides/photos.md). |

## Versions

The API version is separate from the version of the [embedding format](embeddings.md). Every body carries `api_version`.

<div class="fr-next" markdown>
[Read the response](responses.md)
[Look up an error](errors.md)
[Browse code examples](../guides/examples.md)
</div>
