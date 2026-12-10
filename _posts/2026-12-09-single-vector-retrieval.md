---
layout: post
title: "Why Single-Vector Retrieval Is Insufficient for Scientific Discovery"
permalink: /blogs/single-vector-retrieval/
blog_type: article
tags: [article]
excerpt: "A paper with high mathematical relevance may be overlooked simply because its main research problem differs significantly from the query vector."
---

Most embedding-based academic search systems use a relatively straightforward method: embed the titles and abstracts of scientific papers in a corpus, generate a query in the same embedding space, and retrieve papers in similar directions. While this simple approach is great for typical literature search, I believe that it has many limitations when applied to scientific discovery and research ideation.

## The limitations of single-vector queries

A research paper contains methodologies, architectural decisions, theoretical foundations, experimental results, assumptions and limitations. Each of these components could be independently relevant to a completely different research direction.

Compressing all this information into one singular vector can blur these aspects. A paper with high mathematical relevance may be overlooked simply because its main research problem differs significantly from the query vector.

In some ways, this resembles the representational bottleneck of an autoencoder. When information is compressed into a latent representation, the features that are preserved depend on the objective used to learn that representation. Similarly, a paper embedding optimized for semantic retrieval may preserve its central research topic while underrepresenting mathematical or methodological details that could be valuable in another context.

Some of the most valuable and crucial connections can happen between papers with very different objectives. Semantic similarity alone is not a good measure of scientific relevance.

## Drawback of only using titles and abstracts

Another limitation is the over-reliance on the titles and abstracts.

An abstract is supposed to introduce the central contributions/focus of a paper, not to preserve every possibly valuable piece of information in it. Important details like failed experiments, surprising observations, specific decisions, mathematical formulations and methodological problems are often only found in the main body.

These details could be exactly what matters the most when developing new research ideas.

By only embedding titles and abstracts, retrieval systems often miss important aspects of papers before the search even starts.

<figure class="post-figure">
  <img src="{{ '/assets/single-vector-retrieval.svg' | relative_url }}" width="640" height="360" alt="A single search probe lands in a cluster of semantically similar papers. Three papers outside the cluster contain a proof technique, a training method and a failed experiment." />
  <figcaption>The probe retrieves the papers in green. Each orange diamond marks a paper that could help answer the question but falls outside the search radius.</figcaption>
</figure>

## From literature retrieval to research ideation

Finding papers that are centred around a research question is completely different from finding papers that could help develop answers for it.

Scientific retrieval and formulation systems should be evaluated not only by their ability to retrieve relevant literature or create ideas with the given information, but also by their ability to provide for and support the process of scientific ideation.

Through my work on [Lacuna](https://lacuna.exealabs.org/) at [Exea Labs](https://exealabs.org/), I'm experimenting with modified [TRMs](https://arxiv.org/abs/2510.04871) that generate multiple search probes and iteratively refine them based on retrieved information. One question I want to investigate is whether a retrieval system can learn to identify useful connections between papers without relying primarily on their semantic similarity. I'll be sharing my experiments and findings here as the project develops.
