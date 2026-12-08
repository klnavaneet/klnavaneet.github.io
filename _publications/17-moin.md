---
title: 'MoIN: Mixture of Introvert Experts to Upcycle an LLM'
collection: publications
teaser: publications/17-moin
excerpt: "We improve an existing LLM without the cost of continued full pre-training. We split the pre-training data into semantically related topics and train a lightweight adapter expert on each topic, on top of a frozen base model. At inference, each request is routed to its single nearest expert. Unlike in standard mixture-of-experts models, the experts never work together on a query, which is why we call them \"introvert\". This allows fully parallel training, and inference can be spread across GPUs by placing experts on different devices."
date: 2024-10-12
venue: 'arXiv'
paperurl: 'https://arxiv.org/pdf/2410.09687'
link: 'https://arxiv.org/abs/2410.09687'
width: 600
citation: "Tejankar, A., <strong>Navaneet K L</strong>, Panchal, U., Pourahmadi, K., Pirsiavash, H., (2024). &quot;MoIN: Mixture of Introvert Experts to Upcycle an LLM.&quot; <i>arXiv preprint arXiv:2410.09687</i>."
---
