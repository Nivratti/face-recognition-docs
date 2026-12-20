---
title: Face Recognition
hide: [navigation, toc]
---

<section class="fr-hero" markdown>
<div class="fr-hero__text" markdown>
<p class="fr-hero__eyebrow">Self-hosted · REST API 1.0</p>
<h1>Face <span>Recognition</span></h1>
<p class="fr-hero__lead">Do these two faces belong to the same person? Compare two photos, or a photo with a stored embedding, and get a score and a decision from a service that runs on your own Linux host.</p>
<div class="fr-actions" markdown="span">
[Get started](getting-started/quickstart.md){ .md-button .md-button--primary }
[Explore the API](reference/rest-api.md){ .md-button }
</div>
</div>
<figure class="fr-hero__art" markdown="span">![Two photos of one person become two embeddings, which are compared and give a match](assets/images/hero.svg){ width="436" height="332" }</figure>
</section>

<ul class="fr-caps" aria-label="Capabilities" markdown>
<li markdown="span"><strong>:lucide-git-compare: 1:1 verification</strong>Two faces in, `match` or `no_match` out.</li>
<li markdown="span"><strong>:lucide-fingerprint: Portable embeddings</strong>Store one and skip the first photo next time.</li>
<li markdown="span"><strong>:lucide-braces: REST API</strong>Two images in one upload, one JSON response.</li>
<li markdown="span"><strong>:lucide-cpu: CPU inference</strong>Runs on the host CPU. No GPU required.</li>
<li markdown="span"><strong>:lucide-server: Self-hosted</strong>Photos are processed on a host you control.</li>
</ul>

<h2 class="fr-section-title" id="how-verification-works">How verification works</h2>

<ol class="fr-flow fr-flow--numbered">
<li><strong>Collect</strong>Your app takes or receives two photos.</li>
<li><strong>Your backend</strong>Adds the API key and forwards them.</li>
<li class="fr-flow__accent"><strong>Face Recognition</strong>Compares the faces on your host.</li>
<li><strong>Decision</strong><code>match</code>, <code>no_match</code> or an error code.</li>
</ol>

!!! note "A match is not a liveness check"
    The service cannot tell whether a person is in front of the camera. Where a photo could be presented instead, check liveness first.

<h2 class="fr-section-title" id="start-here">Start here</h2>

<div class="fr-cards fr-cards--three" markdown>
[:lucide-terminal: **Send a first request** <span>Check readiness and compare two photos with cURL.</span>](getting-started/quickstart.md){ .fr-card }
[:lucide-route: **Choose a route** <span>Two photos, a stored embedding, or embeddings only.</span>](guides/choose-a-route.md){ .fr-card }
[:lucide-braces: **API reference** <span>Routes, options, response fields and error codes.</span>](reference/rest-api.md){ .fr-card }
[:lucide-gauge: **Scores and decisions** <span>What the score means, and what it does not.</span>](guides/decisions.md){ .fr-card }
[:lucide-code-xml: **Code examples** <span>cURL, Python, JavaScript and PHP.</span>](guides/examples.md){ .fr-card }
[:lucide-life-buoy: **Troubleshooting** <span>Symptoms, causes and recovery steps.</span>](support/help.md){ .fr-card }
</div>

User databases, 1:N search, liveness, face quality, pose, age and gender are not part of this service.
