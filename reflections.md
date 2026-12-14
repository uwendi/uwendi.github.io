---
layout: default
title: Reflections
permalink: /reflections/
---

# Reflections

Sometimes, in the middle of giving someone advice, I realize I’m still trying to answer the same question myself.

Here I write about work, learning, and what we pass on to one another.

<ul>
  {% for post in site.categories["reflections"] %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <small> — {{ post.date | date: "%Y-%m-%d" }}</small>
    </li>
  {% endfor %}
</ul>
