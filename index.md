---
layout: default
title: Wendi’s Grotto
---

# Wendi’s Grotto

Welcome.

This is a personal space where I share **technical writing, research notes, and reflections** — on engineering, growth, and inner worlds.

Some texts are practical and technical, others more reflective or exploratory.  

What connects them is the same intention:
to think carefully, learn openly, and to give shape to thoughts and intuitions that are still forming.

{% assign latest = site.posts | first %}
{% if latest %}
**Latest post** · [{{ latest.title | escape }}]({{ latest.url | relative_url }})
{% endif %}

---

## Explore

- [About]({{ '/about/' | relative_url }}) — A little about me and how to reach me.
- [All Posts]({{ '/posts/' | relative_url }}) — Everything I’ve written here, newest first.
- [Research & Archives]({{ '/research/' | relative_url }}) — Earlier work I’m revisiting, translating, and sharing.
- [Projects]({{ '/projects/' | relative_url }}) — Things I’m building or experimenting with.
- [Reflections]({{ '/reflections/' | relative_url }}) — On work, learning, and what we pass on to one another.
- [Unconscious]({{ '/unconscious/' | relative_url }}) — Dreams I remember and the questions they leave me with.
- [Atelier]({{ '/atelier/' | relative_url }}) — Drawings, paintings, photography, and things I make by hand.

<!-- 
## Math test :)

Inline math: $E = mc^2$

$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$
-->
