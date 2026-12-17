---
title: Das Wiki Index
permalink: /
is_wiki_page: false
---

## Welcome to my Wiki of Knowledge!

{% assign wiki_pages = site.html_pages | where_exp: "p", "p.path contains 'wiki/' and p.is_wiki_page != false and p.sitemap != false" | sort_natural: "url" %}

<ul>
{% for p in wiki_pages %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title | default: p.name | escape }}</a></li>
{% endfor %}
</ul>
