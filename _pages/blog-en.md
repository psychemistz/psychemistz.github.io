---
layout: single
title: "Blog"
permalink: /blog/en/
author_profile: true
---

{% include base_path %}

{% assign posts = site.posts | where: "lang", "en" %}
{% for post in posts %}
  {% include archive-single.html %}
{% else %}
No posts yet.
{% endfor %}
