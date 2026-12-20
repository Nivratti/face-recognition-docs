# Photos that work

Use a photo with one clear, upright face. The better the photo, the more the score says about the person and the less about the picture.

## What the service accepts

<div class="fr-figs fr-figs--four" markdown>
<figure class="fr-fig" markdown>
![One upright face inside a green box](../assets/images/photo-good.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--ok"></span>One clear face</strong>Upright, with some space around it.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![Two people in one photo](../assets/images/photo-multiple.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--bad"></span>Several faces</strong><code>multiple_faces</code></figcaption>
</figure>
<figure class="fr-fig" markdown>
![A very small person far away](../assets/images/photo-small.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--bad"></span>Too small</strong><code>face_too_small</code></figcaption>
</figure>
<figure class="fr-fig" markdown>
![An empty room](../assets/images/photo-none.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--bad"></span>No face</strong><code>no_face</code></figcaption>
</figure>
</div>

| If you get | Do this |
|---|---|
| `multiple_faces` | Crop the photo to one person, or send `use_largest=true`. |
| `face_too_small` | Use a photo where the shorter side of the face box is at least 30 pixels. |
| `no_face` | Use a brighter, sharper photo with the whole face in view. |

!!! warning "Be careful with `use_largest`"
    It picks the face with the largest box, which is not always the person you mean. Background posters and bystanders count as faces too. Leave it off when the photo decides something important.

## Turned photos

<div class="fr-figs fr-figs--wide" markdown>
<figure class="fr-fig" markdown>
![A tilted face with five landmarks](../assets/images/photo-tilted.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--ok"></span>Tilted head</strong>A moderate tilt is corrected.</figcaption>
</figure>
<figure class="fr-fig" markdown>
![An upside-down face that fills the frame](../assets/images/photo-upside.svg){ width="200" height="240" }
<figcaption><strong><span class="fr-dot fr-dot--warn"></span>Upside down and tight</strong>Can be read wrongly. Send it upright.</figcaption>
</figure>
</div>

The EXIF orientation of a file is applied first. The service also tries to correct a photo that still looks turned, but it cannot do so reliably for every photo. Send photos the right way up, above all when the face fills the frame.

## What the service does not judge

It does not measure blur, light, pose or covered faces, and it does not reject a poor photo that still has a detectable face. Such a photo gives a less reliable score without any warning. Check quality before you send it, especially for the reference, because every later comparison depends on it.

<div class="fr-next" markdown>
[Image requirements](../reference/rest-api.md#image-requirements)
[Scores and decisions](decisions.md)
</div>
