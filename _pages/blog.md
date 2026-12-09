---
layout: single
title: "Blog"
permalink: /blog/
author_profile: true
---

{% include base_path %}

## English

{% assign en_posts = site.posts | where: "lang", "en" %}
{% for post in en_posts %}
  {% include archive-single.html %}
{% else %}
No posts yet.
{% endfor %}

## 한국어

{% assign ko_posts = site.posts | where: "lang", "ko" %}
{% for post in ko_posts %}
  {% include archive-single.html %}
{% else %}
아직 글이 없습니다.
{% endfor %}
