---
layout: experiment
title: NetConfig SLM
subdomain: slm
date: 2026-11-23
---

Can a small language model change one setting on a network device without touching anything else? I built NetConfig SLM to test that offline.

I give the model a request and a starting configuration, then check what changed. If the setting is already right, the best answer is to leave it alone.

The research log covers the training data, benchmarks, and mistakes I found along the way.

[View the source on GitHub](https://github.com/aag1091-alt/netconfig-slm)
