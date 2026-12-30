---
layout: page
title: Blog
subtitle: Notes, tutorials, reflections, and things I'm learning.
permalink: /blog/
---

<div class="post-list">
  {% for post in site.posts %}
    <a class="post-row" href="{{ post.url | relative_url }}">
      <div class="post-row-main">
        <h3>{{ post.title }}</h3>
        <p>{{ post.excerpt | strip_html | truncate: 160 }}</p>
        {% if post.tags and post.tags.size > 0 %}
          <div class="tags-inline">
            {% for tag in post.tags %}
              <span class="tag">{{ tag }}</span>
            {% endfor %}
          </div>
        {% endif %}
      </div>
      <time class="post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
    </a>
  {% endfor %}
</div>
