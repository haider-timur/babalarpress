---
layout: default
lang: ru
title: Babalar Press - Предметы
---

<!--<div class="obj-filters">
  <button class="filter-btn active" data-filter="all">{{ site.data.translations[page.lang].filter_all }}</button>
  <button class="filter-btn" data-filter="current">{{ site.data.translations[page.lang].filter_current }}</button>
  <button class="filter-btn" data-filter="upcoming">{{ site.data.translations[page.lang].filter_upcoming }}</button>
  <button class="filter-btn" data-filter="past">{{ site.data.translations[page.lang].filter_past }}</button>
</div>!-->

<div class="objects-grid" id="obj-grid">
  {% assign objs = site.objects | where: "lang", page.lang %}
  {% for obj in objs %}
        <a href="{{ obj.url }}" class="object-card" data-status="{{ obj.status }}">
        <div class="obj-thumb">
            <img src="{{ obj.images[0].src | relative_url }}" alt="{{ obj.images[0].alt | default: obj.title }}">
            <div class="obj-hover-title">
            <span>{{ obj.title }}</span>
            </div>
        </div>
        <span class="status-badge status-{{ obj.status }}">
            {% case obj.status %}
                {% when "current" %}{{ site.data.translations[page.lang].filter_current }}
                {% when "upcoming" %}{{ site.data.translations[page.lang].filter_upcoming }}
                {% when "past" %}{{ site.data.translations[page.lang].filter_past }}
            {% endcase %}
            </span>
        </a>
  {% endfor %}
</div>