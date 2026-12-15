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
</style>

I am a master’s student in the Department of Artificial Intelligence at Korea University, advised by Prof. Donghyun Kim at the [Universal Transfer Learning Lab (UTL)](https://utl.korea.ac.kr/).

My research interests include **Computer Vision, Robot Learning, and Embodied AI**. I am particularly interested in how humans anticipate the outcomes of their actions and adapt their behavior through continuous interaction with the physical world. My long-term goal is to build robots that can do the same, even in unfamiliar and dynamic environments.

Currently, I am exploring **Vision-Language-Action (VLA) models** and **World Action Models (WAMs)**, with a particular focus on how robots can leverage visual and video pretraining to generalize beyond their training experiences.

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">News</a></h2>
{% include monthly-news.liquid limit=5 %}

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected Publications</a></h2>
{% include selected_papers.liquid %}

## Contact

- Email: [kelly062001@korea.ac.kr](mailto:kelly062001@korea.ac.kr)
- LinkedIn: [linkedin.com/in/hyunjee-song-3986a528a/](https://www.linkedin.com/in/hyunjee-song-3986a528a/)
