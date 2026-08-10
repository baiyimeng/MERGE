# MERGE: Next-Generation Item Indexing Paradigm for Large-Scale Streaming Recommendation

<p align="center">
  <a href="https://arxiv.org/abs/2601.20199"><img src="https://img.shields.io/badge/arXiv-2601.20199-b31b1b.svg" alt="Paper"></a>
  <a href="assets/poster/MERGE_poster.pdf"><img src="https://img.shields.io/badge/Poster-PDF-6f42c1.svg" alt="Poster"></a>
  <a href="assets/slides/MERGE_slides.pdf"><img src="https://img.shields.io/badge/Slides-PDF-blue.svg" alt="Slides"></a>
</p>

<p align="center">
  <b>Jing Yan · Yimeng Bai · Zongyu Liu · Yahui Liu · Junwei Wang · Jingze Huang<br>
  Haoda Li · Sihao Ding · Shaohui Ruan · Yang Zhang</b>
</p>

## Overview

**MERGE** is an item-indexing paradigm for large-scale streaming
recommendation. Unlike Vector Quantization (VQ), which assigns items to a fixed
codebook, MERGE dynamically generates and maintains clusters as the item stream
evolves.

It targets three limitations of VQ-based indexing:

- **Accuracy:** weak item-cluster matches are still forcibly assigned.
- **Uniformity:** a small number of clusters can absorb too many items.
- **Separation:** similar cluster representations can cause unstable assignments.

MERGE addresses them through **dynamic cluster construction**, **real-time
occupancy monitoring**, and **fine-to-coarse merging**.

## Framework

<p align="center">
  <img src="assets/figures/merge-framework.png" width="95%" alt="MERGE framework">
</p>

<p align="center"><em>
Matched items update existing clusters; unmatched items form new clusters via
Union-Find; invalid items are recycled; fine-to-coarse merging constructs the
hierarchical index.
</em></p>

## Method

1. **Dynamic Cluster Construction.** Items are matched to the evolving codebook
   by cosine similarity. Accepted matches update codewords with EMA; rejected
   items form new clusters through Union-Find and fill or append codebook slots.
2. **Real-Time Occupancy Monitoring.** Underfilled clusters are reset, growing
   clusters are monitored, and stable clusters are retained to control occupancy
   imbalance.
3. **Fine-to-Coarse Merging.** Fine clusters are merged, pruned, and reconnected
   to build an occupancy-aware hierarchical index.

The central shift is simple:

> **VQ matches every item to predefined clusters; MERGE generates and maintains
> clusters from the streaming items themselves.**

## Results

The paper reports consistent improvements over the StreamingVQ baseline:

| Property | VQ | MERGE |
| --- | ---: | ---: |
| Mean item-to-cluster cosine similarity | ~0.6 | ~0.9 |
| Largest observed cluster | ~40K items | ~17.5K items |
| Mean cluster-to-cluster cosine similarity | ~0.6 | near 0 |
| Reported indexing infrastructure | 1,000 × 4-core instances | 1 × 30-core instance |

In a one-week online A/B test with millions of users, the paper also reports
improvements including **+0.1006% Watch Time**, **+45.04% Pass-Through Rate**,
and **+26.36% Unique Output Ratio**. These are paper-reported production results,
not results reproduced by this repository.

## Code Availability

Due to company policy restrictions, the original production implementation of
MERGE cannot currently be released. This repository therefore provides the
paper link, method summary, poster, and slides rather than internal source code,
data, checkpoints, or deployment configurations.

The paper describes the main algorithmic components in sufficient detail to
support an independent reimplementation. Researchers may provide the paper as
context to agentic coding tools such as **OpenAI Codex** and ask the agent to
implement and test the described framework.

Any generated implementation should be treated as an **independent
reproduction**, not the official production code. Hyperparameters or system
details not specified in the paper should be clearly labeled as implementation
choices.

## Resources

| Resource | PDF | Editable Source |
| --- | --- | --- |
| Paper | [arXiv:2601.20199](https://arxiv.org/abs/2601.20199) | - |
| Poster | [PDF](assets/poster/MERGE_poster.pdf) | [PPTX](assets/poster/MERGE_poster.pptx) |
| Slides | [PDF](assets/slides/MERGE_slides.pdf) | [PPTX](assets/slides/MERGE_slides.pptx) |

The paper PDF is intentionally not stored in this repository; arXiv is the
canonical public entry.
