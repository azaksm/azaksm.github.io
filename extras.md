---
layout: default
title: extras
permalink: /extras/
nav: false # true lists this page in the top bar
---

{% assign essays = site.extras | sort: 'date' | reverse %}
{% for essay in essays %}
- [**{{ essay.title }}**]({{ essay.url | relative_url }}) <span class="meta">{{ essay.date | date: '%B %Y' }}</span>{% if essay.description %}<br>{{ essay.description }}{% endif %}
{% else %}
Nothing here yet.
{% endfor %}
