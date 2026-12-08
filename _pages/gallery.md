---
title: "Gallery"
permalink: /gallery/
author_profile: true
hide_title: true
---

{% include gallery-section.html category="visitors" title="Distinguished Visitors" %}

{% include gallery-section.html category="publicity" title="Publicity" %}

{% include gallery-section.html category="activities" title="Academic Events & Activities" %}

<section class="academic-gallery__group" aria-labelledby="lab-life">
  <h2 id="lab-life" class="academic-gallery__heading">Lab Life</h2>
  <div class="academic-gallery__section academic-gallery__section--lab-life">
    <figure class="academic-gallery__item lab-life-pair">
      {% for number in (1..2) %}
        {% capture photo_path %}/images/MacLehose%20Trail{{ number }}.jpg{% endcapture %}
        <a href="{{ photo_path | relative_url }}">
          <img src="{{ photo_path | relative_url }}" alt="Research group outing on the MacLehose Trail, photo {{ number }}." loading="lazy">
        </a>
      {% endfor %}
      <figcaption>Group outing on the MacLehose Trail, Hong Kong.</figcaption>
    </figure>
  </div>
</section>
