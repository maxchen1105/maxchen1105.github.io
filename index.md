---
layout: default
title: Home
permalink: /
---

<div class="portfolio-home">
  <section class="hero" aria-labelledby="intro-title">
    <div class="hero-copy">
      <p class="discipline">Mathematics <span aria-hidden="true">·</span> Computer science</p>
      <h1 id="intro-title">Hi, I’m <em>Max.</em></h1>
      <p class="hero-description">I’m a student exploring the mathematics behind machine learning. I like understanding how models work and implementing algorithms from scratch.</p>
      <div class="hero-links">
        <a class="primary-link" href="{{ '/blogs/' | relative_url }}">Read my writing</a>
        <a class="quiet-link" href="https://github.com/maxchen1105">GitHub</a>
        <a class="quiet-link" href="https://maxchen1105.carrd.co/">Carrd</a>
      </div>
    </div>
    <figure class="math-figure">
      <img src="{{ '/assets/descent.webp' | relative_url }}" width="1320" height="780" alt="A sequence of gradient descent steps zigzags across elliptical contours and converges on the minimum." fetchpriority="high">
      <figcaption>
        <span>Gradient descent</span>
        <span class="figure-equation"><i>f</i>(<i>x</i>, <i>y</i>) = <i>x</i>² − 2<i>xy</i> + 3<i>y</i>²</span>
      </figcaption>
    </figure>
  </section>

  <section class="home-section research-section" id="lacuna" aria-labelledby="research-title">
    <div class="research-copy">
      <h2 id="research-title">My work at Exea Labs</h2>
      <p>I’m working on paper retrieval for <a class="quiet-link" href="https://lacuna.exealabs.org/">Lacuna</a>, a tool that helps researchers find gaps in the literature.</p>
      <p>Inspired by <a class="quiet-link" href="https://arxiv.org/abs/2511.02770">AMER</a>, I’m exploring how a modified <a class="quiet-link" href="https://arxiv.org/abs/2510.04871">Tiny Recursive Model (TRM)</a> could turn one question into several search vectors. Each vector would explore a different angle. The papers found in each round would help the model refine those vectors for the next search.</p>
    </div>
    <figure class="search-example" role="img" aria-label="Example of one question leading to three searches. How does a robot know where it is? Relevant papers might cover place recognition, visual odometry, or map matching.">
      <span class="search-question">How does a robot know where it is?</span>
      <img src="{{ '/assets/search-vectors.svg' | relative_url }}" width="152" height="216" alt="">
      <span>Place recognition</span>
      <span>Visual odometry</span>
      <span>Map matching</span>
    </figure>
  </section>

  <section class="home-section" aria-labelledby="interests-title">
    <h2 id="interests-title">What I’m exploring</h2>
    <div class="interest-grid">
      <article class="interest">
        <span class="topic-art topic-art-ml" aria-hidden="true"></span>
        <div>
          <h3>Machine learning</h3>
          <p>Neural networks, representation learning, and the mathematics behind deep learning models.</p>
        </div>
      </article>
      <article class="interest">
        <span class="topic-art topic-art-math" aria-hidden="true"></span>
        <div>
          <h3>Mathematics &amp; algorithms</h3>
          <p>Optimization, algorithm design, and competitive programming.</p>
        </div>
      </article>
    </div>
  </section>

  {% if site.posts.size > 0 %}
  <section class="home-section" aria-labelledby="writing-title">
    <div class="section-heading">
      <h2 id="writing-title">Recent writing</h2>
      <a class="quiet-link" href="{{ '/blogs/' | relative_url }}">All posts</a>
    </div>
    <ul class="recent-posts" role="list">
      {% for post in site.posts limit:3 %}
      <li>
        <time class="post-meta" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %-d, %Y' }}</time>
        <div>
          <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          <p>{{ post.excerpt | strip_html | truncatewords: 28 | escape }}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endif %}

  <section class="online-section" id="contact" aria-labelledby="contact-title">
    <div>
      <h2 id="contact-title">Get in touch</h2>
      <p>If you have a paper to share or a project in mind, I’d love to hear from you. I’m open to research collaborations, internships, and other positions.</p>
    </div>
    <a class="primary-link" href="https://maxchen1105.carrd.co/">Reach out via Carrd</a>
  </section>
</div>
