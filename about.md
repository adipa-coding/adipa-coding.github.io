---
layout: page
title: About Me
subtitle: A quick introduction, what I enjoy building, and life outside the screen.
permalink: /about/
---

Hello! I'm **{{ site.author.name }}**, based in {{ site.author.location }}.

I'm currently pursuing a **B.Sc. (Hons) in Information Technology specializing in Data Science** at the Sri Lanka Institute of Information Technology (SLIIT).

### How I Got Into Tech
My journey started with an **NVQ Level 4** course as an ICT Technician, where I learned HTML and—most importantly—**VB.NET**. Building my first Windows applications sparked a real passion for creating things with code. That curiosity kept me building, eventually led me to SLIIT, and brought me to where I am today.

### What Excites Me Most
Even though I've built more software projects so far, I'm especially drawn to **Statistics and Machine Learning**. I enjoy exploring how data can uncover patterns, solve real-world problems, and support smarter decisions.

### What I'm Exploring Right Now
Currently, I'm diving deeper into **AI**, **data engineering & analytics**, and modern technologies to stay sharp and keep expanding what I can build.

<section class="subsection" id="hobbies">
  <h2>Hobbies &amp; Interests</h2>
  <div class="card-grid three-col">
    {% for hobby in site.data.hobbies.hobbies %}
      <div class="card hobby-card">
        <span class="hobby-icon" aria-hidden="true">{{ hobby.icon }}</span>
        <h3>{{ hobby.title }}</h3>
        <p>{{ hobby.description }}</p>
      </div>
    {% endfor %}
  </div>
</section>

<!-- <section class="subsection" id="achievements">
  <h2>Outside Achievements</h2>
  <div class="timeline">
    {% for item in site.data.hobbies.achievements %}
      <div class="timeline-item">
        <div class="timeline-head">
          <h3>{{ item.title }}</h3>
          <span class="card-year">{{ item.year }}</span>
        </div>
        <p>{{ item.description }}</p>
      </div>
    {% endfor %}
  </div>
</section>-->

