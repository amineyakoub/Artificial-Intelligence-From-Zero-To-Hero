<div align="center">

# 🧠 Artificial Intelligence: From Zero to Hero

### Building neural networks from scratch, one line at a time.

<p>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-From%20Scratch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

</div>

## 👋 About

This repo is where I learn artificial intelligence from the ground up, by building neural networks and language models myself instead of only calling libraries. I follow lectures and courses from people like Andrej Karpathy, along with the original research papers, and I'll keep adding new sources as I go further.

For each video, I first watch a section to understand the idea, then rewatch it and write the code myself. Every notebook explains the code in my own words: why each step is needed, what each line does, and what shape the data has at each step. When I build something from scratch, I check it against PyTorch to make sure it gives the same results. I also try my own changes beyond the lecture, because experimenting is how I make sure I really understand it.

> [!IMPORTANT]
> **Personal learning repo.** The code follows public lectures and research papers. It is written and explained by me, and every source is credited.

---

## 📦 Modules

### 🧮 Micrograd: autograd engine from scratch
<!-- UPDATE: 🟡 In progress → ✅ Done -->
**Status:** 🟡 In progress

| Notebook | What it covers |
|:--|:--|
| [`micrograd_from_scratch.ipynb`](micrograd/micrograd_from_scratch.ipynb) | Derivatives, `Value` class, backpropagation, MLP, training loop |
| [`micrograd_pytorch.ipynb`](micrograd/micrograd_pytorch.ipynb) | The same network in PyTorch, gradients checked against mine |

### 🔤 Makemore: character-level language models
<!-- UPDATE: ⬜ Not started → 🟡 In progress → ✅ Done -->
**Status:** ⬜ Not started

| Model | Paper | Val loss |
|:--|:--|:--:|
| Bigram | — | — |
| MLP | Bengio et al., 2003 | — |
| WaveNet | van den Oord et al., 2016 | — |

<!-- UPDATE: link the model name to its notebook when it exists, and fill in the val loss -->

---

## 🗺️ Roadmap

<!-- UPDATE: change [ ] to [x] when done -->

**Micrograd**
- [x] Derivatives
- [ ] `Value` class and computation graph
- [ ] Backpropagation
- [ ] Neuron, Layer, MLP and training
- [ ] PyTorch comparison

**Makemore**
- [ ] Bigram
- [ ] MLP
- [ ] BatchNorm
- [ ] Manual backprop
- [ ] WaveNet

---

## 🚀 Getting Started

```bash
git clone https://github.com/amineyakoub/Artificial-Intelligence-From-Zero-To-Hero.git
cd Artificial-Intelligence-From-Zero-To-Hero
conda env create -f environment.yml
conda activate ai-from-scratch
```

---

## 🙏 Credits

<!-- UPDATE: add a line for each new course, channel or paper you follow -->
- Andrej Karpathy: [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) · [micrograd](https://github.com/karpathy/micrograd)
- The original papers, linked in each module
