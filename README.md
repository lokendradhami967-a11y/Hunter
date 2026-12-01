# Hunter – Building GPT from Scratch

**Hunter** is a learning project focused on understanding how Large Language Models (LLMs) work by implementing language models from scratch using Python and PyTorch.

The goal is to understand the fundamentals of GPT architecture, tokenization, training, and text generation rather than simply using pre-trained models.

## Project Goals

- Understand how language models predict the next token.
- Learn character-level tokenization.
- Implement a Bigram Language Model.
- Understand neural networks and embeddings.
- Explore the fundamentals of the Transformer architecture.
- Progress toward building a GPT model from scratch.

## Project Structure

```text
Hunter/
│
├── input.txt       # Training dataset
├── train.py        # Initial model training experiments
├── bigram.py       # Bigram language model
├── .gitignore      # Files ignored by Git
└── README.md       # Project documentation
```

## Technologies Used

- Python
- PyTorch
- Git and GitHub
- VS Code

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/lokendradhami967-a11y/Hunter.git
```

### 2. Navigate to the project

```bash
cd Hunter
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment (Windows)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

Install PyTorch using the instructions at:

https://pytorch.org/get-started/locally/

### 6. Run the Bigram model

```bash
python bigram.py
```

## Learning Roadmap

- [x] Initialize Git and GitHub repository.
- [x] Prepare the initial project structure.
- [x] Start implementing the Bigram model.
- [ ] Understand tokenization and vocabulary.
- [ ] Implement a more advanced neural language model.
- [ ] Learn self-attention.
- [ ] Implement Transformer blocks.
- [ ] Build a GPT model.
- [ ] Train and generate text.

## Learning Resources

- [Let's build GPT: from scratch, in code](https://www.youtube.com/watch?v=kCc8FmEb1nY) – Andrej Karpathy
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

## Project Vision

The long-term vision of Hunter is to build a GPT-style language model from the ground up while understanding the mathematics, neural networks, and engineering behind modern LLMs.

**Learning by building. Understanding by experimenting.**

---

*This project is under active development.*
