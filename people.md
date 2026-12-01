---
layout: page
title: People
---

The WWCS has no permanent central authority. A **steering committee** looks after the long-term continuity of the workshop: it selects each year's organizing team through an open call, helps with fundraising and communication, and makes sure participants are selected fairly. Members rotate, serving for at most three editions. Each edition is run by an **organizing committee**, at least one of whose members must have attended a previous edition.

Contact the steering committee at [wwcs.steering@proton.me](mailto:wwcs.steering@proton.me).

{% assign sorted_editions = site.editions | sort: "year" %}
{% assign latest = sorted_editions | last %}

## Current steering committee

{% include person-grid.html people=latest.steering %}

{% comment %} Collect everyone who has served on a steering committee, minus the current one. {% endcomment %}
{% assign current_names = "" | split: "" %}
{% for s in latest.steering %}{% if s.name %}{% assign current_names = current_names | push: s.name %}{% else %}{% assign current_names = current_names | push: s %}{% endif %}{% endfor %}
{% assign past_names = "" | split: "" %}
{% for ed in sorted_editions %}{% for s in ed.steering %}{% if s.name %}{% assign n = s.name %}{% else %}{% assign n = s %}{% endif %}{% unless current_names contains n %}{% assign past_names = past_names | push: n %}{% endunless %}{% endfor %}{% endfor %}
{% assign past_names = past_names | uniq | sort_natural %}

## Past steering committee members

<p class="name-list">{{ past_names | join: " · " }}</p>

## Organizing committees

<table class="committee-table">
  <thead><tr><th>Edition</th><th>Organizing committee</th></tr></thead>
  <tbody>
{% for ed in sorted_editions reversed %}
    <tr>
      <td><a href="{{ ed.url | relative_url }}">{{ ed.year }} · {{ ed.city }}</a></td>
      <td>{% if ed.organizing %}{% for o in ed.organizing %}{% if o.name %}{{ o.name }}{% else %}{{ o }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}{% else %}<em>to be added</em>{% endif %}</td>
    </tr>
{% endfor %}
  </tbody>
</table>

Missing a name, or spotted a mistake? Let us know at [wwcs.steering@proton.me](mailto:wwcs.steering@proton.me).
