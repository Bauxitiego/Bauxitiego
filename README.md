<h1 align="center">Diego F. Martínez-Valencia</h1>
<p align="center">Classical deep learning on quantum computing problems, and causal inference on real ad data</p>

<p align="center">
<a href="https://www.linkedin.com/in/diego-valencia9808"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://huggingface.co/Bauxitiego"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
<a href="https://scholar.google.com/citations?user=hezlfsQAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
<a href="https://bauxitiego.github.io"><img src="https://img.shields.io/badge/Writing-1c1b19?style=flat-square" alt="Writing"></a>
</p>

Six years building and shipping production ML and agentic systems inside enterprise
environments at Amazon. PhD research on formal verification and evaluation of AI
systems. Most of the projects here use classical deep learning on problems drawn from
quantum computing: the domain is quantum, the method is not, and none of it runs on a
quantum computer — see [the write-ups](https://bauxitiego.github.io) for why that's
deliberate. Two exceptions, on purpose: a causal-inference project on real ad-exposure
data, the actual discipline behind my day job, and an MLOps drift-monitoring pipeline on
real streaming market data.

### Projects

| | |
|---|---|
| **[qec-neural-decoder](https://github.com/Bauxitiego/qec-neural-decoder)** | When a learned decoder beats minimum-weight perfect matching, and when it doesn't. Four architectures now, including a smaller-scale attempt at DeepMind's AlphaQubit — wins once on real hardware, loses everywhere else. Models and dataset on [Hugging Face](https://huggingface.co/Bauxitiego/surface-code-neural-decoder). |
| **[neural-mis](https://github.com/Bauxitiego/neural-mis)** | A GCN vs. classical greedy on QOBLIB's Maximum Independent Set benchmark, wins concentrated exactly where greedy was weakest, one family it loses badly and stays that way after two documented fix attempts. |
| **[uplift-modeling](https://github.com/Bauxitiego/uplift-modeling)** | Heterogeneous treatment effect estimation on 14M rows of real randomized ad data. Meta-learners lose to a naive baseline; a causal forest doesn't. Model and a synthetic ground-truth benchmark on [Hugging Face](https://huggingface.co/Bauxitiego/uplift-modeling). |
| **[drift-monitor](https://github.com/Bauxitiego/drift-monitor)** | Production-style drift detection and auto-retrain pipeline on real streaming market data. A model that's never retrained beats both a periodic and a drift-triggered retraining strategy — the mechanism traces to regime reversion, not to retraining being pointless. |
| **[toolbudget](https://github.com/Bauxitiego/toolbudget)** | Cost-aware benchmark for tool-using agents: what the answer cost, not just whether it was right. |

### Also

**[mtg-deck-matchup](https://github.com/Bauxitiego/mtg-deck-matchup)**, a Magic: The
Gathering side project separate from the quantum-computing focus above. A card-aware
model predicts a real MTGO Standard decklist's tournament performance better than its
archetype label alone, on 13,036 real decklists joined to real outcomes. A small effect
that held up under two separate checks. Dataset on
[Hugging Face](https://huggingface.co/datasets/Bauxitiego/mtg-deck-matchup).

### Book

**[Data Infrastructure for AI Systems](https://www.amazon.com/dp/B0HDSHZZ62)** — building
the data layer that training, retrieval, and evaluation actually depend on. Self-published,
2026.

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
