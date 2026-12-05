---
layout: page
title: stories
permalink: /stories/
description: Data journalism stories and visual explorations — the same data-science toolkit, aimed at a general audience.
nav: true
nav_order: 3
display_categories: [Data Journalism, Explorations]
---

<style>
  .stories-category { margin-top: 2rem; }
  .story-card { height: 100%; }
  .story-card .card-img-top { object-fit: cover; height: 180px; }
  .story-meta { font-size: 0.8rem; color: var(--global-text-color-light); margin-bottom: 0.4rem; }
  .story-tags .badge { font-weight: 400; margin-right: 0.25rem; background: var(--global-theme-color); color: #fff; }
</style>

{%- assign all_stories = site.stories | sort: "date" | reverse -%}
{%- for category in page.display_categories -%}
  {%- assign stories = all_stories | where: "category", category -%}
  {%- if stories.size > 0 %}
<h2 class="category stories-category">{{ category }}</h2>
<div class="row row-cols-1 row-cols-md-2">
  {%- for story in stories -%}
    {% include stories.html %}
  {%- endfor %}
</div>
  {%- endif -%}
{%- endfor %}

{%- if all_stories.size == 0 %}
<p>Stories are on their way.</p>
{%- endif %}
