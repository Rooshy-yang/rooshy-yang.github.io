---
title: Home
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <h1 class="hero-name">{{ site.name }}</h1>
    <p>
      I'm a Ph.D. student at the Hong Kong University of Science and Technology
      (2023–present). Previously, I received my bachelor's degree in Computer
      Science from Harbin Institute of Technology (2019–2023). I am interested
      in how to train a policy beyond human supervision.
    </p>
    <p>My recent work includes:</p>
    <ul class="hero-work-list">
      <li>
        learning new skills through autonomous exploration, including
        <a href="https://proceedings.mlr.press/v202/yang23a.html">Behavior Contrastive Learning for Unsupervised Skill Discovery</a>
        (ICML 2023) and
        <a href="https://proceedings.mlr.press/v235/bai24d.html">Constrained Ensemble Exploration for Unsupervised Skill Discovery</a>
        (ICML 2024);
      </li>
      <li>
        using RL to discover effective skills that improve VLA generalization, as in
        <a href="https://arxiv.org/abs/2509.19752">Beyond Human Demonstrations</a>
        and
        <a href="https://arxiv.org/abs/2511.19528">Discover, Learn, and Reinforce</a>;
      </li>
      <li>
        enabling stable evolution of vision-language-action models in real robotic settings, as in
        <a href="https://arxiv.org/abs/2602.12691">ALOE</a>.
      </li>
    </ul>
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

