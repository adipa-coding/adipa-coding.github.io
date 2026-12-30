---
layout: page
title: Projects
subtitle: Things I've built, experimented with, and learned from.
permalink: /projects/
---

<div class="card-grid">
  {% assign sorted_projects = site.projects | sort: "order" %}
  {% for project in sorted_projects %}
    <a class="card project-card" href="{{ project.url | relative_url }}">
      {% if project.image %}
        <div class="project-thumb">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}">
        </div>
      {% endif %}
      <div class="card-top">
        <h3>{{ project.title }}</h3>
        <span class="card-year">{{ project.year }}</span>
      </div>
      <p>{{ project.summary }}</p>
      {% if project.tech %}
        <div class="tags-inline">
          {% for tech in project.tech %}
            <span class="tag">{{ tech }}</span>
          {% endfor %}
        </div>
      {% endif %}
    </a>
  {% endfor %}
</div>

