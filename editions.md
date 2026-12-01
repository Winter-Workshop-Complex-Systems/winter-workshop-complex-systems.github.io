---
layout: page
title: Editions
---

Since 2015 the workshop has been held in a different place each edition, organised each time by a new organizing committee. Select an edition to see where it was held, who spoke, who organised it and which projects came out of it.

{% assign sorted_editions = site.editions | sort: "year" | reverse %}
<div class="edition-cards">
{% for e in sorted_editions %}
  <a class="edition-card{% if e.upcoming %} edition-card-upcoming{% endif %}" href="{{ e.url | relative_url }}">
    <span class="edition-card-year">{{ e.year }}</span>
    <span class="edition-card-place">{{ e.city }}, {{ e.country }}</span>
    <span class="edition-card-meta">{% if e.number %}{{ e.number }} edition{% endif %}{% if e.number and e.upcoming %} · {% endif %}{% if e.upcoming %}upcoming{% endif %}</span>
  </a>
{% endfor %}
</div>
