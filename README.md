# Neural Networks, GPT-2, and Language Models

Hi, I'm **Yogesh**, an Electronics and Communication Engineering undergraduate at **BIT Mesra**. I'm learning how neural networks work by studying and running hands-on examples in backpropagation, language modeling, tokenization, and GPT-style models.

**GitHub:** [@iyogisharma001](https://github.com/iyogisharma001)

## What's in this repository

- [`makemore/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/tree/main/makemore) - Makemore Jupyter notebooks, from bigrams and MLPs to batch normalization, backpropagation, and CNNs.
- [`micrograd/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/micrograd) - a small scalar autograd engine, neural-network helpers, examples, and tests.
- [`makemore-master/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/makemore-master) - character-level language-model code.
- [`minbpe-master/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/minbpe-master) - byte-level BPE tokenizer implementations.
- [`ng-video-lecture-master/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/ng-video-lecture-master) - small language-model examples from a video lecture.
- [`build-nanogpt-master/`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/build-nanogpt-master) - a GPT-2-style model training project. Full training needs prepared data, substantial disk space, and a capable GPU.

This is a collection of learning materials and experiments, not one application. Open the README in a project folder for its own setup and run instructions. The top-level [`requirements.txt`](https://github.com/iyogisharma001/neural-networks-gpt2-language-models/blob/main/requirements.txt) covers the course notebooks; individual projects can have additional dependencies.

## Getting started

From the repository root on Windows, create and activate a virtual environment, then install the top-level notebook dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open a notebook under `makemore/` and run its cells in order. The Makemore notebooks use `names.txt` from that same folder. For the standalone projects, follow their local README instructions. Avoid committing the virtual environment, generated datasets, model checkpoints, or training logs.

## Credits and licensing

This repository includes learning materials and code based on Andrej Karpathy's *Neural Networks: Zero to Hero* and related upstream projects. Their original authorship, project-level README files, license files, and copyright notices should be preserved. My profile link identifies me as the maintainer of this learning collection; it does not claim authorship of upstream work.
