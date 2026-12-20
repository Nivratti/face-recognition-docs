# Scores and decisions

Every comparison returns a score from 0 to 100 and a label. The label is the decision. The score shows how similar the two faces look to the service.

<div class="fr-scale" role="img" aria-label="Example with threshold 35. Scores from 0 to below 35 give no_match. Scores from 35 to 100 give match.">
<div class="fr-scale__labels"><strong>no_match</strong><strong>match</strong></div>
<div class="fr-scale__bar"></div>
<div class="fr-scale__ticks"><span>0</span><span>threshold, here 35</span><span>100</span></div>
</div>

## Three outcomes

<div class="fr-outcomes">
<div class="fr-outcome fr-outcome--ok"><div class="fr-outcome__title"><span class="fr-dot fr-dot--ok"></span>match</div><span class="fr-outcome__meta">HTTP 200 · success: true</span><p>The score reaches the threshold. Continue with your other checks.</p></div>
<div class="fr-outcome fr-outcome--bad"><div class="fr-outcome__title"><span class="fr-dot fr-dot--bad"></span>no_match</div><span class="fr-outcome__meta">HTTP 200 · success: true</span><p>The score is below the threshold. Stop, or route the case for review.</p></div>
<div class="fr-outcome fr-outcome--warn"><div class="fr-outcome__title"><span class="fr-dot fr-dot--warn"></span>No answer</div><span class="fr-outcome__meta">HTTP 4xx or 5xx · success: false</span><p>There is no decision. Follow the <a href="../../reference/errors/">error code</a>.</p></div>
</div>

## Read it correctly

- **It is not a probability.** A score of 80 does not mean an 80% chance that the people are the same.
- **Use the label, not the number shown.** The decision uses full precision and the response shows two decimals. A score of 34.999 reads `35.0` and is a `no_match`.
- **Do not compare scores across versions.** An upgrade can change them.

## The threshold

The threshold belongs to the installation. A request cannot change it. Each answer reports the threshold it used in `details.matching_info.threshold`. The examples in this documentation show 35.

A higher threshold gives fewer false matches and more false non-matches. A lower one does the opposite.

!!! warning "Validate it before production"
    No single threshold suits every use. Before you rely on decisions, test the service with photos that represent your people, cameras and documents, and that you are allowed to use. Measure false matches and false non-matches, also for each relevant group of people, and agree on the threshold with your vendor.

## Rules for your integration

- Treat an unknown label as unresolved.
- Do not retry a `no_match` as if the request had failed.
- Never treat an error as `match` or `no_match`.
- Do not rely on a match alone where a photo could be presented. Check liveness first.

<div class="fr-next" markdown>
[Handle errors](../reference/errors.md)
[Photos that work](photos.md)
</div>
