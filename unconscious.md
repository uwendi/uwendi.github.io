---
layout: default
title: Unconscious
permalink: /unconscious/
---

# Unconscious

A place for dream texts, fragments, and illustrated inner worlds.

(Some of this may remain private or selective at first)

{% assign unconscious_posts = site.categories["unconscious"] %}

<ul>
  {% for post in unconscious_posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small> — {{ post.date | date: "%Y-%m-%d" }}</small>
    </li>
  {% endfor %}
</ul>
