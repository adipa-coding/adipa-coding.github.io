---
layout: page
title: Contact
subtitle: Always happy to connect, collaborate, or chat about interesting ideas.
permalink: /contact/
---

<div class="card-grid">
  {% if site.author.email and site.author.email != "" %}
    <a class="card contact-card" href="mailto:{{ site.author.email }}">
      <span class="contact-label">Email</span>
      <h3>{{ site.author.email }}</h3>
      <p>Best for opportunities, collaborations, or questions.</p>
    </a>
  {% endif %}

  {% if site.author.github and site.author.github != "" %}
    <a class="card contact-card" href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener">
      <span class="contact-label">GitHub</span>
      <h3>@{{ site.author.github }}</h3>
      <p>Check out my code, experiments, and repositories.</p>
    </a>
  {% endif %}

  {% if site.author.linkedin and site.author.linkedin != "" %}
    <a class="card contact-card" href="https://linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noopener">
      <span class="contact-label">LinkedIn</span>
      <h3>in/{{ site.author.linkedin }}</h3>
      <p>Connect with me professionally.</p>
    </a>
  {% endif %}

  {% if site.author.twitter and site.author.twitter != "" %}
    <a class="card contact-card" href="https://x.com/{{ site.author.twitter }}" target="_blank" rel="noopener">
      <span class="contact-label">X / Twitter</span>
      <h3>@{{ site.author.twitter }}</h3>
      <p>Quick thoughts and updates.</p>
    </a>
  {% endif %}
</div>
