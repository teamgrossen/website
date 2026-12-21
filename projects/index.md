---
title: Projects
nav:
  order: 2
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research projects

{% include tags.html tags="publication, resource, website" %}

{% include search-info.html %}

{% include section.html %}

{% include list.html component="card" data="projects" filters="group: featured, tags: Ongoing" %}

{% include section.html background="images/background.jpg" dark=true %}

# Completed projects

{% include section.html %}

{% include list.html component="card" data="projects" filters="group: featured, tags: Completed" %}
