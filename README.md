
# SPINE 𖠣
**Token-Selective Test-Time Reinforcement Learning with Entropy-Band Regularization**

> 🔧 **Code is being cleaned up and will be released soon. Stay tuned!**

SPINE is a **label-free test-time reinforcement learning (TTRL)** framework for stabilizing chain-of-thought reasoning in LLMs and multimodal LLMs under distribution shift.

---

## 🔍 Motivation

Recent test-time RL methods rely on **self-consistency rewards** (e.g., majority voting over sampled responses), but often suffer from:

- majority-vote reward saturation  
- shrinking response length  
- degraded Pass@1 accuracy  

We observe that this collapse stems from **uniform updates over all tokens**, while only a small subset of tokens actually determines reasoning branches.

<p align="center">
  <img src="assets/motivation.png" width="600" alt="Motivations">
</p>

---

## ⚙️ Method Overview

SPINE improves test-time RL by answering two questions:

### 1. *Where* to update?
- Identify **forking tokens** using token-level entropy  
- Update **only high-entropy tokens**
- Stop gradients on low-entropy flowing tokens

### 2. *How* to update?
- Apply an **entropy-band regularization** at forking tokens  
- Prevent entropy collapse (over-determinism)  
- Suppress noisy over-exploration  

SPINE is fully compatible with **GRPO-style objectives** and requires **no labels, reward models, or external teachers**.
<p align="center">
  <img src="assets/methods.png" width="600" alt="Motivations">
</p>

---

## 📌 Citation

```bibtex
@article{wu2025spine,
  title={SPINE: Token-Selective Test-Time Reinforcement Learning with Entropy-Band Regularization},
  author={Wu, Jianghao and George, Yasmeen and Ye, Jin and Wu, Yicheng and Schmidt, Daniel F and Cai, Jianfei},
  journal={arXiv preprint arXiv:2511.17938},
  year={2025}
}