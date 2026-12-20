# How it works

The service compares two faces and says whether they look like the same person. It is 1:1 verification: you always say which two faces to compare.

<div class="fr-figs fr-figs--two" markdown>
<figure class="fr-fig" markdown>
![Two photos of the same person joined by a check mark](../assets/images/pair-match.svg){ width="320" height="180" }
<figcaption><strong><span class="fr-dot fr-dot--ok"></span>match</strong>The score reaches the threshold.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![Photos of two different people joined by a cross](../assets/images/pair-no-match.svg){ width="320" height="180" }
<figcaption><strong><span class="fr-dot fr-dot--bad"></span>no_match</strong>The score is below the threshold. This is a normal answer, not an error.</figcaption>
</figure>
</div>

## From photo to decision

<div class="fr-figs fr-figs--four" markdown>
<figure class="fr-fig" markdown>
![A tilted face inside a detection box](../assets/images/stage-detect.svg){ width="200" height="240" }
<figcaption><strong>1. Detect</strong>Find the face in the photo.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![Five points on the eyes, nose and mouth corners](../assets/images/stage-landmarks.svg){ width="200" height="240" }
<figcaption><strong>2. Landmarks</strong>Eyes, nose and mouth corners.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![The same face upright in a square crop](../assets/images/stage-align.svg){ width="200" height="240" }
<figcaption><strong>3. Align</strong>Turn and scale to a fixed crop.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![A row of positive and negative bars](../assets/images/stage-embedding.svg){ width="200" height="240" }
<figcaption><strong>4. Embed</strong>Describe the face as numbers.</figcaption>
</figure>
</div>

Both faces go through the same four steps. The two embeddings are then compared, which gives a score from 0 to 100.

## The words used here

| Term | Meaning |
|---|---|
| Reference | The face you already trust, such as an ID photo or an enrolled selfie |
| Target | The face to check against it |
| Embedding | The numbers that describe one face. It is biometric data. |
| Threshold | The score from which two faces count as a match. It belongs to the installation. |

## Where it runs

The service runs on your own Linux host. Your backend calls it with an API key and tells your app how to continue. Keep the key on the backend.

Your vendor supplies the service with its license and installation instructions. This documentation starts from a running service.

## What it does not do

!!! note "A match is not a liveness check"
    The service compares faces. It cannot tell whether a photo shows a person in front of the camera, a printed picture or a screen. Where that matters, check liveness first.

It has no user database and no search. It never enrolls anyone, and it does not judge photo quality, pose, age or gender. Your system stores embeddings, if you keep any, and decides what a result allows.

<div class="fr-next" markdown>
[Send a first request](quickstart.md)
[Choose a route](../guides/choose-a-route.md)
</div>
