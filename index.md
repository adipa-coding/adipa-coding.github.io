---
layout: default
title: Home
---

<section class="hero">
  <span class="hero-badge">👋 Welcome to my web space</span>
  <h1>Hi, I'm <span class="accent">{{ site.author.name }}</span>.</h1>
  <p class="hero-lead">
    I'm a {{ site.author.role | downcase }} who loves building useful things, learning new technologies, and sharing what I discover along the way.
  </p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="{{ '/projects/' | relative_url }}">View My Projects</a>
    <a class="btn btn-outline" href="{{ '/about/' | relative_url }}">About Me</a>
    <a class="btn btn-ghost" href="{{ '/contact/' | relative_url }}">Get in Touch →</a>
  </div>
</section>

<section class="home-section">
  <div class="section-head">
    <h2>Featured Projects</h2>
    <a class="section-link" href="{{ '/projects/' | relative_url }}">See all projects →</a>
  </div>
  <div class="card-grid">
    {% assign featured = site.projects | where: "featured", true | sort: "order" %}
    {% if featured.size == 0 %}
      {% assign featured = site.projects | slice: 0, 3 %}
    {% endif %}
    {% for project in featured %}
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
            {% for tech in project.tech limit: 4 %}
              <span class="tag">{{ tech }}</span>
            {% endfor %}
          </div>
        {% endif %}
      </a>
    {% endfor %}
  </div>
</section>

<section class="home-section">
  <div class="section-head">
    <h2>Skills &amp; Tools</h2>
    <a class="section-link" href="{{ '/resume/' | relative_url }}">Full resume →</a>
  </div>
  <div class="skills-grid">
    {% for group in site.data.skills %}
      <div class="card skill-card">
        <h3>{{ group.category }}</h3>
        <div class="tags-inline">
          {% for skill in group.items %}
            <span class="tag">{{ skill }}</span>
          {% endfor %}
        </div>
      </div>
    {% endfor %}
  </div>
</section>

<section class="home-section">
  <div class="section-head">
    <h2>Latest Writing</h2>
    <a class="section-link" href="{{ '/blog/' | relative_url }}">All posts →</a>
  </div>
  <div class="post-list">
    {% for post in site.posts limit: 3 %}
      <a class="post-row" href="{{ post.url | relative_url }}">
        <div class="post-row-main">
          <h3>{{ post.title }}</h3>
          <p>{{ post.excerpt | strip_html | truncate: 130 }}</p>
        </div>
        <time class="post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
      </a>
    {% endfor %}
  </div>
</section>

<section class="home-section">
  <div class="section-head">
    <h2>Beyond the Keyboard</h2>
    <a class="section-link" href="{{ '/about/' | relative_url }}#hobbies">More about me →</a>
  </div>
  <div class="card-grid three-col">
    {% for hobby in site.data.hobbies.hobbies limit: 3 %}
      <div class="card hobby-card">
        <span class="hobby-icon" aria-hidden="true">{{ hobby.icon }}</span>
        <h3>{{ hobby.title }}</h3>
        <p>{{ hobby.description }}</p>
      </div>
    {% endfor %}
  </div>
</section>
