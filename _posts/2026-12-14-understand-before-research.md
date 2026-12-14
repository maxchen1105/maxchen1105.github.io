---
layout: post
title: "Understand before ‘research’"
permalink: /blogs/understand-before-research/
blog_type: reflection
tags: [reflection]
excerpt: "I was accumulating architectural complexity without experimentally validating the assumptions behind it."
---

*Personal reflection*

## Hypocrite?

A few days ago, I was looking through an ML research Discord server.

In the main chat, someone was asking for advice on what to do. They barely had any fundamentals and were already thinking about doing research.

> “But I can’t just abandon the research either.”

Wasn’t the answer obvious? How could you build off of recent findings if you don’t know them, or lack the fundamentals to even understand them?

Funnily enough, I had been making the same mistake.

## Building before understanding

While working on Lacuna, I began designing increasingly complex extensions to TRMs (Tiny Recursive Model) without even having read the original paper.

Whenever I identified a potential limitation, I would add something that I thought could possibly solve it. A single candidate answer state? Introduce multiple TRMs. Static inputs? Make the model retrieval-conditioned. Not covering enough areas? Retrieve multiple papers every cycle. Insufficient diversity? Use RL to reward both relevance and diversity. Lack of proper paper representation? Introduce specialized embedding spaces.

Individually, these modifications seemed reasonable. But would they work when combined? Would the additional computational cost be justified? Were the problems even significant enough to deserve such changes?

I was accumulating architectural complexity without experimentally validating the assumptions behind it.

I could obviously see his issue, but not mine.

## Changing my approach

Previously, I also misunderstood research. Proposing random solutions does not solve problems and is incredibly inefficient.

Now, I am approaching research and Lacuna differently: truly understanding existing methodologies, establishing baselines, forming hypotheses, and introducing complexity only when it is justified.

Maybe both of us were impatient, wanting to contribute to something novel without “delay”.

I was too consumed with the possibilities of my ideas to properly evaluate their feasibility. Good research builds on what others have discovered. Understanding those discoveries is not a delay in research, but rather a crucial part of it.
