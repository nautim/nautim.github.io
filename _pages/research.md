---
layout: page_research
title: research
permalink: /research/
description:
nav: true
nav_order: 2
display_categories: [Crisis Behaviour and Disaster Resilience, Human Behaviour under Environmental Stress, Socioeconomics of Human Mobility, AI for Humanitarian and Social Impact, Other Current Projects, Past Research]
---

<div class="cv">
  <div class="card mt-3 p-3">
    <h3 class="card-title font-weight-medium">{{ "Me as a Researcher"}}</h3>
    {% include resume/measresearcher.html %}
  </div>
</div> 

<!-- Research projects, grouped by category (cards share the Stories style) -->
{%- assign research_projects = site.projects | sort: "importance" -%}
{%- for category in page.display_categories -%}
  {%- assign cat_projects = research_projects | where: "category", category -%}
  {%- if cat_projects.size > 0 %}
<h2 class="category stories-category">{{ category }}</h2>
<div class="row row-cols-1 row-cols-md-2">
  {%- for project in cat_projects -%}
    {% include research_card.html %}
  {%- endfor %}
</div>
  {%- endif -%}
{%- endfor %}

<!-- Publications, rendered from _bibliography/papers.bib -->
<h2 class="category" id="publications">Publications</h2>
<div class="publications">
{% bibliography -f {{ site.scholar.bibliography }} %}
</div>
