# Hunter — Building GPT from Scratch

> Understanding how Large Language Models work by implementing them from the ground up in Python and PyTorch — no pre-trained shortcuts.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Educational-6f42c1)

## Goals

- Understand next-token prediction from first principles
- Implement character-level tokenization and encoding/decoding
- Train a **Bigram Language Model** with batched data loading and loss evaluation
- Progress toward self-attention, Transformer blocks, and a full GPT

## Files

| File | Description |
|---|---|
| `bigram.py` | Bigram language model with token embeddings, Adam optimizer, train/val loss, and text generation |
| `input.txt` | Tiny Shakespeare training corpus |
| `train.py` | Scratch space for training experiments |

## Getting Started

```bash
git clone https://github.com/lokendradhami967-a11y/Hunter.git
cd Hunter
python -m venv .venv
# activate .venv, then install PyTorch from https://pytorch.org/get-started/locally/
python bigram.py
```

## Roadmap

- [x] Character-level tokenizer & Bigram model
- [ ] Self-attention & multi-head attention
- [ ] Transformer blocks
- [ ] Full GPT training & generation

## Resources

- [Let's build GPT: from scratch, in code — Andrej Karpathy](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

---

*Learning by building. Understanding by experimenting.*
