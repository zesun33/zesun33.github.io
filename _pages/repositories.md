---
layout: page
permalink: /repositories/
title: Repositories
description: Hardware tools, simulation results, performance benchmarks and architecture proposals.
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub profile

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

## Engineering portfolio

[Selected case studies]({{ '/projects/' | relative_url }}#open-source-tools) cover the design decisions behind the results. The [verification record](https://github.com/zesun33/personal-projects/blob/main/IMPLEMENTATION.md) includes test conditions and commands.

[Hardware tools](#hw-agent) · [ML systems](#ml-systems) · [Silicon designs](#silicon) · [Verification experiments](#tutorials) · [Rust proposals](#rust)

{% include portfolio_directory.liquid %}

## Website source

[This academic website](https://github.com/zesun33/zesun33.github.io) uses Jekyll and the al-folio theme. [The portfolio catalog]({{ site.data.portfolio.catalog_url }}) supplies the descriptions and scope used in this directory.
