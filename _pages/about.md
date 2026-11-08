---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shield.json" %}

<span class='anchor' id='about-me'></span>

# About Me


I am currently a postdoctoral researcher holding at the [Information Modelling lab](https://www.mn.uio.no/ifi/english/research/networks/im-lab/) at the University of Oslo.
I received my Ph.D. degree in Mechanical Engineering from Beijing Institute of Technology (BIT).
From 2024 to 2025, I was a guest researcher at the [SIRIUS Research Centre](https://sirius-labs.no/) at the University of Oslo. 
I am also certified the INCOSE Associate Systems Engineering Professional (ASEP).

[//]: # (- I have published over 10 papers on journals and conferences, and hold over 15 granted/accepted patents.)

My current research focuses on Cognitive Digital Thread (CDT) in Model-based Systems Engineering (MBSE), in particular with:
- Concept/Framework/Formalization/Tool-chain-design of CDT 
- MBSE approaches for industrial systems design based on [IMF](https://www.mn.uio.no/ifi/english/research/networks/im-lab/imf/) and [KARMA](https://std.samr.gov.cn/gb/search/gbDetailed?id=36DE96AA3EADCD71E06397BE0A0A23D9)

[//]: # (My google scholar links: <a href='https://scholar.google.com/citations?user=linMyIYAAAAJ'><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2FWuShouXuan%2FWuShouXuan.github.io@google-scholar-stats%2Fgs_data_shieldsio.json&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.)



<span class="anchor" id="experience"></span>

# Experience & Education

<div class="about-timeline" aria-label="Experience and education timeline">

  <article class="about-timeline__item">
    <div class="about-timeline__card">

      <div class="about-timeline__logo">
        <img
          src="{{ '/images/oslo.png' | relative_url }}"
          alt="University of Oslo logo"
          loading="lazy"
        >
      </div>

      <div class="about-timeline__content">
        <div class="about-timeline__topline">
        <h3 class="about-timeline__institution">

            University of Oslo

        </h3>
          <time class="about-timeline__period">
            Nov 2026 – Now
          </time>
        </div>



        <p class="about-timeline__role">
          Postdoctoral Researcher
        </p>

        <p class="about-timeline__detail">
          Information Modelling Lab, Department of Informatics · Oslo, Norway
        </p>
      </div>

    </div>
  </article>

  <article class="about-timeline__item">
    <div class="about-timeline__card">

      <div class="about-timeline__logo">
        <img
          src="{{ '/images/oslo.png' | relative_url }}"
          alt="University of Oslo logo"
          loading="lazy"
        >
      </div>

      <div class="about-timeline__content">
        <div class="about-timeline__topline">
        <h3 class="about-timeline__institution">

            University of Oslo

        </h3>
          <time class="about-timeline__period">
            Nov 2024 – Nov 2025
          </time>
        </div>



        <p class="about-timeline__role">
          Guest Researcher
        </p>

        <p class="about-timeline__detail">
          SIRIUS Research Centre, Department of Informatics · Oslo, Norway
        </p>
      </div>

    </div>
  </article>


  <article class="about-timeline__item">
    <div class="about-timeline__card">

      <div class="about-timeline__logo">
        <img
          src="{{ '/images/bit.png' | relative_url }}"
          alt="Beijing Institute of Technology logo"
          loading="lazy"
        >
      </div>

      <div class="about-timeline__content">
        <div class="about-timeline__topline">

        <h3 class="about-timeline__institution">
          Beijing Institute of Technology
        </h3>
          <time class="about-timeline__period">
            Jun 2020 – Jun 2026
          </time>
        </div>



        <p class="about-timeline__role">
          Ph.D. in Mechanical Engineering
        </p>

        <p class="about-timeline__detail">
          School of Mechanical Engineering · Beijing, China
        </p>
      </div>

    </div>
  </article>


  <article class="about-timeline__item">
    <div class="about-timeline__card">

      <div class="about-timeline__logo">
        <img
          src="{{ '/images/bit.png' | relative_url }}"
          alt="Beijing Institute of Technology logo"
          loading="lazy"
        >
      </div>

      <div class="about-timeline__content">
        <div class="about-timeline__topline">

            <h3 class="about-timeline__institution">
              Beijing Institute of Technology
            </h3>
          <time class="about-timeline__period">
            Sep 2016 – Jun 2020
          </time>
        </div>



        <p class="about-timeline__role">
          B.Eng. in Industrial Engineering
        </p>

        <p class="about-timeline__detail">
          School of Mechanical Engineering · Beijing, China
        </p>
      </div>

    </div>
  </article>

</div>

# 🔥 News & Updates


{% include new-list.html %}














[//]: # ([中文版]&#40;https://wushouxuan.github.io/CN&#41;)

[//]: # (# 🔨 Project  )

[//]: # (<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Open Source MBSE Project</div><img src='images/MarRoverMBSE.png' alt="sym" width="100%"></div></div>)

[//]: # (<div class='paper-box-text' markdown="1">)

[//]: # ()
[//]: # ([Mars Rover MBSE modeling]&#40;http://ikarma.chinambse.com/usecase/301&#41;)

[//]: # ()
[//]: # (**Shouxuan Wu**, Jiawei Li, Rui Chen, Zhiqing Liu, Mengru Dong)

[//]: # ()
[//]: # ( <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>)

[//]: # ()
[//]: # (- This work focus on the concept modeling, early verification, and integration of Mars Rover.)

[//]: # (- Academic Impact: This work is developed based on mission, operation, function, logic and physics &#40;MOFLP&#41; modeling methodology and OSLC services, which supports the demand for multi-architecture modeling based on the same meta meta-models, and improves the ability for integrating heterogenous models in different modeling tools.)

[//]: # (- Industry Impact: This work includes at least 4 heterogenous modeling languages/tools &#40;Excel, KARMA, Modelica, Julia&#41;, and can be reused in other similar modeling project.)

[//]: # (- [\[video\]]&#40;https://www.bilibili.com/video/BV15Y411f7PG/?spm_id_from=333.999.0.0&vd_source=0eeaaf8c44af71ea00cedc4c27622906&#41; )

[//]: # ()
[//]: # (</div>)

[//]: # (</div>)
<script type="text/javascript" id="clustrmaps" src="//cdn.clustrmaps.com/map_v2.js?cl=080808&w=300&t=tt&d=Ty4k3O_vxcx4PxqQv-Ai_DOtHZrXai3T72vSBL5D0Uo&co=ffffff&cmo=3acc3a&cmn=ff5353&ct=808080"></script>


