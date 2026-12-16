---
layout: about
title: about
permalink: /

profile:
  align: right
  image: profile.jpg
  image_circular: false

selected_papers: false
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
  .education-entry {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    gap: 0.25rem 1.5rem;
    margin-bottom: 1.25rem;
  }
  .education-entry .dates {
    color: var(--global-text-color-light);
  }
  @media (max-width: 767px) {
    .education-entry {
      grid-template-columns: 1fr;
    }
  }
</style>

I am a master’s student in the Department of Artificial Intelligence at Korea University, advised by Prof. Donghyun Kim at the [Universal Transfer Learning Lab (UTL)](https://utl.korea.ac.kr/).

My research interests include **Computer Vision, Robot Learning, and Embodied AI**. I am particularly interested in how humans anticipate the consequences of their actions and continuously refine their behavior through interaction with the physical world. My long-term goal is to build robots that can learn and adapt in the same way, even in unfamiliar and dynamic environments.

Currently, I am exploring **Vision-Language-Action (VLA) models** and **World Action Models (WAMs)**, with a particular focus on how robots can leverage visual and video pretraining to generalize beyond their training experiences.

## News
{% include monthly-news.liquid limit=5 %}

## Publications
{% include selected_papers.liquid %}

## Education

<div class="education-entry">
  <div>
    <strong>Korea University, M.S. in Artificial Intelligence</strong><br>
    Advisor: Prof. Donghyun Kim
  </div>
  <span class="dates">Mar 2026 – Present</span>
</div>
<div class="education-entry">
  <div>
    <strong>Korea University, B.S. in Health and Environmental Science<br>
    B.E. in Software Technology and Entrepreneurship</strong>
  </div>
  <span class="dates">Mar 2020 – Feb 2026</span>
</div>

## Contact

- Email: [kelly062001@korea.ac.kr](mailto:kelly062001@korea.ac.kr)
- [LinkedIn](https://www.linkedin.com/in/hyunjee-song-3986a528a/)
