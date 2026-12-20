# First request

You need a running service and its API key. Open a Bash shell on the host and use two photos you are allowed to process. Name them `a.jpg` and `b.jpg`, with one clear face in each.

<div class="fr-steps" markdown>
<div class="fr-step" markdown>

## Load the API key

Use the key from your installation. This keeps it out of the shell history:

```bash
read -rsp 'API key: ' FR_API_KEY && export FR_API_KEY
```

</div>
<div class="fr-step" markdown>

## Check readiness

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" http://127.0.0.1:18082/ready
```

Continue when `status` is `ready`. If it is not, [check the service](../support/help.md).

</div>
<div class="fr-step" markdown>

## Compare the photos

```bash
curl -sS -H "X-API-Key: $FR_API_KEY" \
  -F reference_image=@a.jpg -F target_image=@b.jpg \
  http://127.0.0.1:18082/verify_face
```

</div>
<div class="fr-step" markdown>

## Read the answer

```json
{
  "success": true,
  "request_id": "8d4305e3a0ad4cb3a5e62b6a30137034",
  "api_version": "1.0",
  "matching": {"label": "match", "score": 78.42},
  "details": {"...": "..."}
}
```

Read `success` first. When it is `true`, `matching.label` is `match` or `no_match`. Otherwise `error.code` says what went wrong. [See the whole response](../reference/responses.md).

</div>
<div class="fr-step" markdown>

## Clear the key

```bash
unset FR_API_KEY
```

</div>
</div>

<div class="fr-next" markdown>
[Choose a route](../guides/choose-a-route.md)
[Understand the score](../guides/decisions.md)
[Browse code examples](../guides/examples.md)
</div>
