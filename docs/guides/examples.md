# Code examples

Each example compares two photos, then handles the three possible outcomes. They expect `a.jpg` and `b.jpg` in the working directory and the [API key](../reference/auth.md) in `FR_API_KEY`. Run them on the host of the service.

| Language | Requirements |
|---|---|
| cURL | cURL |
| Python | Python 3 with Requests |
| JavaScript | Node.js 22 or newer, in an `.mjs` file |
| PHP | PHP 8 with the cURL extension |

## Compare two images

=== "cURL"

    ```bash
    curl -sS -H "X-API-Key: $FR_API_KEY" \
      -F reference_image=@a.jpg -F target_image=@b.jpg \
      http://127.0.0.1:18082/verify_face
    ```

=== "Python"

    ```python
    import os
    import requests

    with open("a.jpg", "rb") as reference, open("b.jpg", "rb") as target:
        response = requests.post(
            "http://127.0.0.1:18082/verify_face",
            headers={"X-API-Key": os.environ["FR_API_KEY"]},
            files={"reference_image": reference, "target_image": target},
            timeout=30,
        )
    body = response.json()
    if body["success"]:
        print(body["matching"]["label"], body["matching"]["score"])
    else:
        print("No answer:", body["error"]["code"], body["error"]["field"])
    ```

=== "JavaScript"

    ```javascript
    import { readFile } from "node:fs/promises";

    const form = new FormData();
    form.append("reference_image", new Blob([await readFile("a.jpg")]), "a.jpg");
    form.append("target_image", new Blob([await readFile("b.jpg")]), "b.jpg");
    const response = await fetch("http://127.0.0.1:18082/verify_face", {
      method: "POST",
      headers: {"X-API-Key": process.env.FR_API_KEY},
      body: form,
      signal: AbortSignal.timeout(30000)
    });
    const body = await response.json();
    if (body.success) {
      console.log(body.matching.label, body.matching.score);
    } else {
      console.log("No answer:", body.error.code, body.error.field);
    }
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://127.0.0.1:18082/verify_face');
    curl_setopt_array($ch, [
        CURLOPT_HTTPHEADER => ['X-API-Key: ' . getenv('FR_API_KEY')],
        CURLOPT_POSTFIELDS => [
            'reference_image' => new CURLFile('a.jpg'),
            'target_image' => new CURLFile('b.jpg'),
        ],
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 30,
    ]);
    $raw = curl_exec($ch);
    if ($raw === false) {
        throw new RuntimeException(curl_error($ch));
    }
    $body = json_decode($raw, true);
    if ($body['success']) {
        echo $body['matching']['label'], ' ', $body['matching']['score'], PHP_EOL;
    } else {
        echo 'No answer: ', $body['error']['code'], PHP_EOL;
    }
    ```

## Store an embedding and use it later

The installation must allow clients to receive embeddings.

=== "cURL"

    ```bash
    # Needs jq. Keep the embedding object, not the whole answer.
    curl -sS -H "X-API-Key: $FR_API_KEY" \
      -F image=@a.jpg http://127.0.0.1:18082/extract_embedding \
      | jq .embedding > reference.json

    curl -sS -H "X-API-Key: $FR_API_KEY" \
      -F 'reference_embedding=<reference.json' -F target_image=@b.jpg \
      http://127.0.0.1:18082/verify_embedding
    ```

=== "Python"

    ```python
    import json
    import os
    import requests

    API = "http://127.0.0.1:18082"
    HEADERS = {"X-API-Key": os.environ["FR_API_KEY"]}

    with open("a.jpg", "rb") as image:
        answer = requests.post(
            f"{API}/extract_embedding", headers=HEADERS, files={"image": image}, timeout=30
        ).json()
    if not answer["success"]:
        raise SystemExit(answer["error"]["message"])
    stored = json.dumps(answer["embedding"])        # encrypt this before it reaches your database

    with open("b.jpg", "rb") as target:
        answer = requests.post(
            f"{API}/verify_embedding",
            headers=HEADERS,
            data={"reference_embedding": stored},
            files={"target_image": target},
            timeout=30,
        ).json()
    print(answer.get("matching") or answer["error"])
    ```

=== "JavaScript"

    ```javascript
    import { readFile } from "node:fs/promises";

    const API = "http://127.0.0.1:18082";
    const post = async (path, form) =>
      (await fetch(API + path, {
        method: "POST",
        headers: {"X-API-Key": process.env.FR_API_KEY},
        body: form,
        signal: AbortSignal.timeout(30000)
      })).json();

    const enroll = new FormData();
    enroll.append("image", new Blob([await readFile("a.jpg")]), "a.jpg");
    const extracted = await post("/extract_embedding", enroll);
    if (!extracted.success) throw new Error(extracted.error.message);
    const stored = JSON.stringify(extracted.embedding);   // encrypt this before it reaches your database

    const check = new FormData();
    check.append("reference_embedding", stored);
    check.append("target_image", new Blob([await readFile("b.jpg")]), "b.jpg");
    const answer = await post("/verify_embedding", check);
    console.log(answer.matching ?? answer.error);
    ```

=== "PHP"

    ```php
    <?php
    function post(string $path, array $fields): array {
        $ch = curl_init("http://127.0.0.1:18082$path");
        curl_setopt_array($ch, [
            CURLOPT_HTTPHEADER => ['X-API-Key: ' . getenv('FR_API_KEY')],
            CURLOPT_POSTFIELDS => $fields,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => 30,
        ]);
        $raw = curl_exec($ch);
        if ($raw === false) {
            throw new RuntimeException(curl_error($ch));
        }
        return json_decode($raw, true);
    }

    $answer = post('/extract_embedding', ['image' => new CURLFile('a.jpg')]);
    if (!$answer['success']) {
        throw new RuntimeException($answer['error']['message']);
    }
    $stored = json_encode($answer['embedding']);   // encrypt this before it reaches your database

    $answer = post('/verify_embedding', [
        'reference_embedding' => $stored,
        'target_image' => new CURLFile('b.jpg'),
    ]);
    echo json_encode($answer['matching'] ?? $answer['error']), PHP_EOL;
    ```

!!! tip "From sample to production"
    These samples print results for local testing. In your application, keep embeddings and scores out of logs, set a timeout that fits your load, and [handle every outcome](decisions.md#three-outcomes).

<div class="fr-next" markdown>
[Scores and decisions](decisions.md)
[Error codes](../reference/errors.md)
</div>
