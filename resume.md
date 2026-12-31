---
layout: page
title: Resume
subtitle: Experience, education, and the tools I work with.
permalink: /resume/
---

<p style="margin-bottom: 1.75rem;">
  <a class="btn btn-primary" href="{{ '/assets/resume.pdf' | relative_url }}" target="_blank" rel="noopener">Download CV (PDF) ↓</a>
</p>

<section class="subsection">
  <h2>Experience</h2>
  <div class="timeline">
    {% for job in site.data.experience.work %}
      <div class="timeline-item{% if job.logo %} has-logo{% endif %}{% if job.theme %} theme-{{ job.theme }}{% endif %}">
        {% if job.logo %}
          <div class="edu-logo-box">
            <img src="{{ job.logo | relative_url }}" alt="{{ job.company }} logo">
          </div>
        {% endif %}
        <div class="timeline-content">
          <div class="timeline-head">
            <h3>{{ job.role }} <span class="muted">· {{ job.company }}</span></h3>
            <span class="card-year">{{ job.period }}</span>
          </div>
          {% if job.location %}
            <p class="timeline-sub">{{ job.location }}</p>
          {% endif %}
          {% if job.highlights %}
            <ul>
              {% for point in job.highlights %}
                <li>{{ point }}</li>
              {% endfor %}
            </ul>
          {% endif %}
        </div>
      </div>
    {% endfor %}
  </div>
</section>

<section class="subsection">
  <h2>Education</h2>
  <div class="timeline">
    {% for edu in site.data.experience.education %}
      <div class="timeline-item{% if edu.logo %} has-logo{% endif %}{% if edu.theme %} theme-{{ edu.theme }}{% endif %}">
        {% if edu.logo %}
          <div class="edu-logo-box">
            <img src="{{ edu.logo | relative_url }}" alt="{{ edu.school }} logo">
          </div>
        {% endif %}
        <div class="timeline-content">
          <div class="timeline-head">
            <h3>{{ edu.degree }}</h3>
            <span class="card-year">{{ edu.period }}</span>
          </div>
          <p class="timeline-sub">{{ edu.school }}</p>
          {% if edu.details %}
            <p>{{ edu.details }}</p>
          {% endif %}
        </div>
      </div>
    {% endfor %}
  </div>
</section>

<section class="subsection">
  <h2>Skills &amp; Tools</h2>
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