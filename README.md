<h1 align="center">deep-learning-journey</h1>

<p align="center">
  <b>Learning deep learning by building it, one chapter at a time.</b><br>
  Notebooks that work through models, training and fine-tuning, from first results down to first principles.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Chapter%201-orange?style=for-the-badge" alt="Status: chapter 1">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/fastai-00A3E0?style=for-the-badge" alt="fastai">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## What this is

A working log of learning deep learning. Each chapter is a folder with a notebook that
trains something real, starting with the fast.ai course and moving towards writing the
pieces from scratch.

## Chapters

| # | Chapter | What it builds | Result |
| - | ------- | -------------- | ------ |
| 01 | [fast.ai intro](01-fastai-intro/) | A cat vs dog image classifier: ResNet-34 fine-tuned on the Oxford-IIIT Pets dataset | 0.95% error rate on the validation set after one epoch |

## Getting started

The notebooks install what they need in their first cell. Training is much faster
on a GPU runtime, such as Google Colab or Kaggle.

```bash
jupyter notebook 01-fastai-intro/intro.ipynb
```

## Licence

[MIT](LICENSE).

---

<p align="center"><i>Understand it by building it.</i></p>
