---
title: Home
permalink: /
---

<section class="hero">
  <div>
    <p class="eyebrow">{{ site.role }} at {{ site.affiliation }}</p>
    <h2>{{ site.name }}</h2>
    <p class="lead">{{ site.homepage_headline }}</p>
    <p>{{ site.bio }}</p>
    <p>
      My goal is to build intelligent decision-making systems that are not only
      publishable, but also robust under real embodied constraints, scalable in
      training and evaluation, and useful for practical robotic capabilities.
    </p>
    <p>
      More broadly, I am interested in how reinforcement learning and foundation
      models can support embodied agents that generalize beyond benchmarks and
      operate more reliably in real-world settings.
    </p>
  </div>

  <aside class="hero-card">
    {% if site.profile_image != "" %}
      <img class="profile-image" src="{{ site.profile_image | relative_url }}" alt="Portrait of {{ site.name }}">
    {% else %}
      <div class="profile-avatar" aria-hidden="true">RY</div>
    {% endif %}
    <h2>Follow</h2>
    <ul class="meta-list">
      <li><strong>{{ site.role }}</strong></li>
      <li><strong>Affiliation:</strong> {{ site.affiliation }}</li>
      <li><strong>Location:</strong> {{ site.location }}</li>
      <li><strong>Focus:</strong> RL, VLA, Embodied AI</li>
    </ul>

    <ul class="hero-links">
      {% if site.email != "" %}
        <li><a href="mailto:{{ site.email }}">{{ site.email_label }}</a></li>
      {% endif %}
      <li><a href="https://github.com/{{ site.github_username }}">GitHub</a></li>
      <li><a href="{{ site.scholar_url }}">{{ site.google_scholar_label }}</a></li>
    </ul>
    <p class="card-note">{{ site.collaboration_note }}</p>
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
  <h2>Biography</h2>
  <p>
    I am a Ph.D. student at the Hong Kong University of Science and Technology,
    where I work on reinforcement learning, embodied intelligence, and
    vision-language-action models. I am especially interested in bridging core
    research ideas with scalable training pipelines, rigorous evaluation, and
    system-level considerations for real robotic environments.
  </p>
  <p>
    My recent work includes unsupervised skill discovery, VLA post-training,
    RL-generated trajectories for embodied pretraining, and diffusion-based data
    generation for robot learning. Through these projects, I aim to build a
    research profile that connects decision-making theory, large-scale learning,
    and embodied system capability. I am particularly interested in research
    that can scale beyond narrow benchmarks and support stronger real-world
    robotic performance.
  </p>
  <p class="muted">{{ site.advisor_note }}</p>
</section>

<section class="section">
  <h2>Recent News</h2>
  <p class="section-intro">
    Selected recent updates on papers, projects, and research directions.
  </p>
  <ul class="news-list card-list">
    {% for item in site.data.news limit:5 %}
      <li>
        <strong>{{ item.date }}</strong><br>
        <span>{{ item.text }}</span>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <h2>Selected Publications</h2>
  <p class="section-intro">
    A few representative papers from reinforcement learning, embodied AI, and
    VLA-related projects.
  </p>
  <ul class="publication-list card-list">
    {% assign selected_publications = site.data.publications | where: "selected", true %}
    {% for pub in selected_publications limit:5 %}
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
  <h2>Service</h2>
  <p class="section-intro">
    Academic service, reviewing, and potential future community contributions.
  </p>
  <ul class="interest-list">
    {% for item in site.service_items %}
      <li>{{ item }}</li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <h2>Contact</h2>
  <p>
    I am open to research collaborations and discussions related to
    reinforcement learning, embodied AI, robot learning, and
    vision-language-action models.
  </p>
  <p class="muted">{{ site.contact_note }}</p>
  <ul class="hero-links">
    {% if site.email != "" %}
      <li><a href="mailto:{{ site.email }}">{{ site.email }}</a></li>
    {% endif %}
    <li><a href="https://github.com/{{ site.github_username }}">GitHub</a></li>
    <li><a href="{{ site.scholar_url }}">Google Scholar</a></li>
  </ul>
</section>
