---
layout: about
title: about
permalink: /

profile:
  align: right
  image: profile.jpg
  image_circular: false

selected_papers: true
social: false
---

{% include site-palette.liquid %}
{% include publication-labels.liquid %}

<style>
  .post-header .post-title {
    font-weight: 700;
    margin-bottom: 1.25rem;
  }
  .post-header .desc:empty {
    display: none;
  }
  .post article h2 {
    clear: both;
    margin-top: 2.75rem;
    margin-bottom: 1rem;
    text-transform: capitalize;
  }
  .post article h2 + .publications {
    margin-top: 0;
  }
</style>

I am a master’s student in the Department of Artificial Intelligence at Korea University, advised by Prof. Donghyun Kim at the [Universal Transfer Learning Lab (UTL)](https://utl.korea.ac.kr/).

My research interests lie at the intersection of **Computer Vision, Robot Learning, and Embodied AI**. I am fascinated by how humans interact with the physical world, anticipate the consequences of their actions, and continuously adapt their behavior based on feedback. My long-term goal is to endow robots with similar capabilities, enabling them to act effectively in unfamiliar and dynamic environments.

Currently, I am exploring **Vision-Language-Action (VLA) models** and **World Action Models (WAMs)**, with a particular focus on how robots can leverage visual and video pretraining to generalize beyond their training experiences.

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">News</a></h2>
{% include monthly-news.liquid limit=5 %}
