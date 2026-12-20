# Common questions

## Does the service detect a photo of a photo?

No. It compares faces and does not check liveness. Where someone could present a picture or a screen, check liveness first.

## Can it search for a person in a database?

No. It is 1:1 verification: you always say which two faces to compare. See [why it is not a search](../guides/choose-a-route.md#not-a-search).

## Is a score of 80 an 80% chance of a match?

No. The score is not a probability. [Use the label](../guides/decisions.md#read-it-correctly).

## Can I change the threshold in a request?

No. It belongs to the installation. [Validate it](../guides/decisions.md#the-threshold) with your own photos before production.

## Does it need a GPU?

No. It runs on the host CPU.

## Which image formats can I send?

JPEG, PNG, WebP and BMP, up to 15 MiB per image by default. See [image requirements](../reference/rest-api.md#image-requirements).

## Are photos saved?

Not by default. The service does keep an audit record of each request. See [privacy and records](privacy.md).

## Can I call the API from a phone?

Send the photo to your backend over a protected connection, and let the backend call the service. This keeps the API key out of the app.

## Why did `no_match` return HTTP 200?

The request was answered. `no_match` is a normal decision, not an error.
