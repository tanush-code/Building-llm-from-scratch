# Building a Large Language Model from Scratch — Revision

A collection of Jupyter notebooks documenting my revision and hands-on implementation of core concepts from **[Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch)** by **Sebastian Raschka**.

The focus of this repository is to revisit how GPT-style language models work internally and understand how their components fit together, using **Python and PyTorch**.

> These notebooks are learning and revision work based on the book. They are not an independent implementation of a production-ready LLM.

## What I worked through

### 1. Tokenization and text representation
- Converting text into token IDs and back.
- Building a basic tokenizer.
- Understanding the role of vocabulary mappings in preparing text for a language model.

### 2. Attention mechanisms
- Computing attention scores and attention weights.
- Applying softmax to obtain normalized attention weights.
- Implementing Query, Key and Value projections.
- Building self-attention and causal self-attention.
- Exploring multi-head attention.

### 3. Building the GPT architecture
- Token and positional embeddings.
- GELU activation and feed-forward networks.
- Layer normalization.
- Residual/shortcut connections.
- Combining attention and feed-forward layers into Transformer blocks.
- Assembling the components into a GPT model.

### 4. Pretraining
- Autoregressive text generation.
- Next-token prediction and target construction.
- Cross-entropy loss and perplexity.
- Training and validation loss calculation.
- Implementing a basic training loop with PyTorch and AdamW.

### 5. Instruction fine-tuning
- Formatting instruction–response examples.
- Creating a custom PyTorch `Dataset`.
- Batching variable-length sequences.
- Padding and masking target tokens.
- Preparing a pretrained GPT-2 model for supervised fine-tuning.

## Repository structure

| Notebook | Main focus |
|---|---|
| `Chapter2.ipynb` | Tokenization and text-to-token representation |
| `Chapter3.ipynb` | Self-attention, causal attention and multi-head attention |
| `chapter4.ipynb` | GPT architecture and Transformer components |
| `chapter5.ipynb` | Text generation, loss calculation and pretraining |
| `Chapter7.ipynb` | Instruction dataset preparation and fine-tuning |

*The repository contains selected chapter notebooks (Chapters 2, 3, 4, 5 and 7), not every chapter of the book.*

## Tech stack

- Python
- PyTorch
- Jupyter Notebook
- NumPy
- tiktoken (where used for tokenization)

## Running the notebooks

1. Clone this repository.
2. Install the required packages.
3. Open the notebooks in Jupyter Notebook or JupyterLab.
4. Run the cells in order.

```bash
git clone <your-repository-url>
cd <your-repository-folder>

pip install torch numpy jupyter tiktoken
jupyter notebook
```

Some chapters use helper modules and datasets from the original book repository. Refer to the [official LLMs-from-scratch repository](https://github.com/rasbt/LLMs-from-scratch) for the corresponding resources and setup instructions.

## Learning resource

**Book:** [Build a Large Language Model (From Scratch) — Sebastian Raschka](https://www.manning.com/books/build-a-large-language-model-from-scratch)

**Official code repository:** [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)

## Purpose

This repository is part of my ongoing learning in Deep Learning and LLM engineering. My goal is to strengthen my understanding by revisiting the concepts, implementing the building blocks, and experimenting with how they work together in a GPT-style Transformer.
