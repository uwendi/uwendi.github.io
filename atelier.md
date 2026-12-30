---
layout: default
title: Atelier
permalink: /atelier/
covers:
  dune-feuille-a-lautre: /assets/images/carnet-de-dessin/carnet-recto.webp
---

# Atelier

Every now and then, I put my keyboard aside and pick up a pencil, a paintbrush, or a needle and thread.

Or a camera.

Most of my photographs end up on [Instagram](https://www.instagram.com/we.urribarri/).

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr));gap:2rem;">
{%- for work in site.categories["art"] -%}
  {%- assign cover = page.covers[work.slug] -%}
  {%- if cover -%}
    {%- assign cover = cover | relative_url -%}
  {%- else -%}
    {%- assign images = work.content | split: '<img src="' -%}
    {%- if images.size > 1 -%}
      {%- assign cover = images[1] | split: '"' | first -%}
    {%- endif -%}
  {%- endif -%}
  {%- assign caption = work.excerpt | strip_html | strip | truncatewords: 24 -%}
  <article lang="{{ work.lang | default: 'en' | escape }}" style="min-width:0;width:100%;max-width:42rem;margin:0 auto;text-align:center;">
    <h2 style="margin:0;font-size:1.25rem;">
      <a href="{{ work.url | relative_url | escape }}">
        {%- if cover and cover != empty -%}
          <img src="{{ cover | escape }}" alt="" loading="lazy" style="display:block;width:100%;height:auto;margin:0 0 0.6rem;">
        {%- endif -%}
        {{ work.title | escape }}
      </a>
    </h2>
    {%- if caption != empty -%}
      <p style="margin:0.25rem 0 0;">{{ caption | escape }}</p>
    {%- endif -%}
  </article>
{%- else -%}
  <p>The first pages will be here soon.</p>
{%- endfor -%}
</div>
