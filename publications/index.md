---
title: Publications
nav:
  order: 3
---

# {% include icon.html icon="fa-solid fa-glasses" %}Publications

{% include search-box.html %}
{% include search-info.html %}

{% comment %} collect every tag used in the publication list, sorted alphabetically {% endcomment %}
{% assign all_tags = site.data.citations
  | map: "tags"
  | join: ","
  | split: ","
  | array_filter
  | uniq
  | sort_natural
%}
{% include tags.html tags=all_tags %}

{% include list.html data="citations" component="citation" style="rich" %}
