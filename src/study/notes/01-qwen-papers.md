---
layout: study-note
title: "Qwen3.8-Next: papers to read"
topic: General
order: 1
materialUrl: https://arxiv.org/abs/2608.30320
materialLabel: Read the main paper
permalink: /study/qwen-papers/
---

Papers for understanding the Qwen3.8-Next architecture. Each PDF link opens the official arXiv copy.

## Main paper

- **On the Design of Qwen3.8-Next Architecture** (Aug 2026): [PDF](https://arxiv.org/pdf/2608.30320) · [abstract](https://arxiv.org/abs/2608.30320)

## Essential, in reading order

1. **Qwen3 Technical Report** (May 2025), the Qwen baseline: [PDF](https://arxiv.org/pdf/2505.09388) · [abstract](https://arxiv.org/abs/2505.09388)
2. **DeepSeek-V3.2** (Dec 2025), the sparse attention that QSA builds on: [PDF](https://arxiv.org/pdf/2512.02556) · [abstract](https://arxiv.org/abs/2512.02556)
3. **Gated Delta Networks** (Dec 2024), used in 3 of every 4 layers: [PDF](https://arxiv.org/pdf/2412.06464) · [abstract](https://arxiv.org/abs/2412.06464)
4. **Hyper-Connections** (Sep 2024), the basis for Gated Residual: [PDF](https://arxiv.org/pdf/2409.19606) · [abstract](https://arxiv.org/abs/2409.19606)
5. **Conditional Memory via Scalable Lookup** (Jan 2026), n-gram hashing and memory: [PDF](https://arxiv.org/pdf/2601.07372) · [abstract](https://arxiv.org/abs/2601.07372)

## Extra depth

- **RoFormer (RoPE)** (Apr 2021), position encoding: [PDF](https://arxiv.org/pdf/2104.09864) · [abstract](https://arxiv.org/abs/2104.09864)
- **Multi-Query Attention** (Nov 2019), the indexer's shared key head: [PDF](https://arxiv.org/pdf/1911.02150) · [abstract](https://arxiv.org/abs/1911.02150)
- **SeerAttention** (Oct 2024), max-pooled block targets: [PDF](https://arxiv.org/pdf/2410.13276) · [abstract](https://arxiv.org/abs/2410.13276)
- **DeltaNet** (Jun 2024), background for Gated DeltaNet: [PDF](https://arxiv.org/pdf/2406.06484) · [abstract](https://arxiv.org/abs/2406.06484)
- **mHC** (Dec 2025), improved Hyper-Connections: [PDF](https://arxiv.org/pdf/2512.24880) · [abstract](https://arxiv.org/abs/2512.24880)
- **Gated Attention** (May 2025), Qwen's attention gates: [PDF](https://arxiv.org/pdf/2505.06708) · [abstract](https://arxiv.org/abs/2505.06708)
- **Outlier-Driven Rescaling** (Jan 2026), why gates stabilize training: [PDF](https://arxiv.org/pdf/2601.22966) · [abstract](https://arxiv.org/abs/2601.22966)
- **Muon is Scalable** (Feb 2025), the optimizer: [PDF](https://arxiv.org/pdf/2502.16982) · [abstract](https://arxiv.org/abs/2502.16982)
- **DeepSeek-V3** (Dec 2024), multi-token prediction: [PDF](https://arxiv.org/pdf/2412.19437) · [abstract](https://arxiv.org/abs/2412.19437)

## Download all 15 at once

Paste this into a Mac or Linux terminal. It saves everything to a `qwen_papers` folder and takes about a minute.

```bash
mkdir -p qwen_papers && cd qwen_papers
while read -r id name; do
  curl -fL -o "$name.pdf" "https://arxiv.org/pdf/$id"
  sleep 2
done <<'EOF'
2608.30320 00_Qwen3.8-Next
2505.09388 01_Qwen3
2512.02556 02_DeepSeek-V3.2
2412.06464 03_Gated_Delta_Networks
2409.19606 04_Hyper-Connections
2601.07372 05_Conditional_Memory
2104.09864 extra_RoFormer
1911.02150 extra_Multi-Query_Attention
2410.13276 extra_SeerAttention
2406.06484 extra_DeltaNet
2512.24880 extra_mHC
2505.06708 extra_Gated_Attention
2601.22966 extra_Outlier-Driven_Rescaling
2502.16982 extra_Muon_is_Scalable
2412.19437 extra_DeepSeek-V3
EOF
```
