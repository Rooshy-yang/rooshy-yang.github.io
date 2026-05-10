---
title: Home
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <h1 class="hero-name">{{ site.name }}</h1>
    <p class="hero-meta">{{ site.role }} at {{ site.affiliation }}</p>
    <p>
      Hey! I'm a Ph.D. student at the Hong Kong University of Science and
      Technology. My research focuses on <strong>reinforcement learning</strong>,
      <strong>embodied AI</strong>, and
      <strong>vision-language-action models</strong>.
    </p>
    <p>
      My recent work includes unsupervised skill discovery, VLA post-training,
      RL-generated trajectories for embodied pretraining, and data generation
      for robot learning.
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

