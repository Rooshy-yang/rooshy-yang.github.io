---
title: Home
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <h1 class="hero-name">{{ site.name }}</h1>
    <p>
      I'm a Ph.D. student at the Hong Kong University of Science and Technology
      (2023-present). Previously, I received my bachelor's degree in Computer
      Science from Harbin Institute of Technology (2019-2023). My research
      focuses on <strong>reinforcement learning</strong>,
      <strong>embodied AI</strong>, and <strong>foundation models</strong>. My
      recent work includes <strong>efficient agent exploration</strong>,
      <strong>VLA post-training</strong>, and <strong>high-quality
      RL-generated trajectories</strong> for embodied learning.
    </p>
    <p class="hero-links-inline">
      {% if site.email != "" %}
        <a href="mailto:{{ site.email }}">Email</a> |
      {% endif %}
      <a href="{{ site.scholar_url }}">{{ site.google_scholar_label }}</a> |
      <a href="https://github.com/{{ site.github_username }}">GitHub</a> |
      <a href="{{ '/publications/' | relative_url }}">Publications</a> |
      <a href="{{ '/news/' | relative_url }}">News</a>
    </p>
  </div>

  <aside class="hero-portrait">
    {% if site.profile_image != "" %}
      <img class="profile-image" src="{{ site.profile_image | relative_url }}" alt="Portrait of {{ site.name }}">
    {% else %}
      <div class="profile-avatar" aria-hidden="true">RY</div>
    {% endif %}
  </aside>
</section>

<section class="section">
  <h2>Research Interests</h2>
  <ul class="interest-list">
    {% for item in site.research_interests %}
      <li>{{ item }}</li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <h2>Selected Publications</h2>
  <ul class="publication-list card-list">
    {% assign selected_publications = site.data.publications | where: "selected", true %}
    {% for pub in selected_publications limit:4 %}
      <li>
        <div class="publication-title">
          {% if pub.url %}
            <a href="{{ pub.url }}">{{ pub.title }}</a>
          {% else %}
            {{ pub.title }}
          {% endif %}
        </div>
        <div>{{ pub.authors }}</div>
        <div class="publication-meta">{{ pub.venue }}, {{ pub.year }}</div>
      </li>
    {% endfor %}
  </ul>
  <p><a href="{{ '/publications/' | relative_url }}">View full publication list</a></p>
</section>

<section class="section">
  <h2>News</h2>
  <ul class="news-list card-list">
    {% for item in site.data.news limit:4 %}
      <li>
        <strong>{{ item.date }}</strong><br>
        <span>{{ item.text }}</span>
      </li>
    {% endfor %}
  </ul>
</section>

