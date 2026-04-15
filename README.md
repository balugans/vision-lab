# vision-lab

Building deep learning and vision foundations from scratch - implementations, paper notes, and experiments 

This repo is organized as a learning lab: every concept is implemented from first principles before reaching for high-level abstractions. The goal is depth of understanding, not breadth of coverage.

## Structure

- **`foundations/`** - Core deep learning building blocks, implemented from scratch in PyTorch. Each module has runnable code and a README explaining the concept in plain language.
- **`papers/`** - Paper reading notes and minimal reimplementations of key vision and multimodal works.
- **`projects/`** - Larger end-to-end projects that combine concepts.

## Setup

```bash
# Python 3.11+ recommended
pip install torch torchvision numpy matplotlib jupyter

# For Apple Silicon (uses Metal backend)
python -c "import torch; print(torch.backends.mps.is_available())"
```

## Notes on style

Code prioritizes clarity over cleverness. Every non-trivial file has a README. Math is written out where it matters.
