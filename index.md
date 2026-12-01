---
layout: about
title: Winter Workshop on Complex Systems
---

{% assign sorted_editions = site.editions | sort: "year" %}
{% assign next = sorted_editions | where: "upcoming", true | first %}
{% assign past = sorted_editions | where_exp: "e", "e.upcoming != true" %}

<p class="wip-banner">WORK IN PROGRESS</p>

<center>
  <img src="{{ '/assets/WWCS_10Years_White.png' | relative_url }}" alt="WWCS logo" style="width: 45%;" />
</center>

The **Winter Workshop on Complex Systems (WWCS)** is a week-long, self-organised workshop where early-career researchers from all over the world come together to work on novel, interdisciplinary projects in complexity science.

Around fifty participants, mostly PhD students, propose and develop research projects, learn from invited speakers, and present their preliminary results at the end of the week. Projects born at the workshop have led to [publications]({{ '/outputs/' | relative_url }}).

The workshop was created by early-career researchers. Each edition is run by an organizing committee that includes former participants, with support from a [steering committee]({{ '/people/' | relative_url }}) whose members rotate.

{% if next %}
<div class="next-edition">
  <p class="next-edition-label">Next edition</p>
  <p class="next-edition-title"><a href="{{ next.url | relative_url }}">WWCS {{ next.year }} · {{ next.city }}, {{ next.country }}</a></p>
  <p>{{ next.dates }}{% if next.venue %} · {{ next.venue }}{% endif %}</p>
  <p><a class="next-edition-button" href="{{ next.website }}">Go to the {{ next.year }} website</a></p>
</div>
{% endif %}

## In numbers

<ul class="stats">
  <li><strong>~50</strong> participants per edition (current target)</li>
  <li><strong>8</strong> host countries</li>
  <li><strong>2022</strong> Complex Systems Society Service Award</li>
</ul>

Read more [about the workshop]({{ '/about/' | relative_url }}), browse [all past editions]({{ '/editions/' | relative_url }}), or see the research that came out of it in [Outputs]({{ '/outputs/' | relative_url }}).

## Contact

Write to the steering committee at [wwcs.steering@proton.me](mailto:wwcs.steering@proton.me).

[Follow us on Bluesky!](https://bsky.app/profile/wwcs.bsky.social)

<center>
<script src="https://cdn.jsdelivr.net/npm/bsky-embed/dist/bsky-embed.es.js" async></script>
<bsky-embed username="wwcs.bsky.social" limit="2"></bsky-embed>
</center>
