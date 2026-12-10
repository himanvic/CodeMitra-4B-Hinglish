# CodeMitra-4B-Hinglish

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/himanvic/CodeMitra-4B-Hinglish/blob/main/CodeMitra_4B_Hinglish_Demo.ipynb)
[![Hugging Face Model](https://img.shields.io/badge/HuggingFace-GGUF_Weights-yellow)](https://huggingface.co/himanvic/CodeMitra-4B-Hinglish-GGUF)
[![Hugging Face Dataset](https://img.shields.io/badge/HuggingFace-Sample_Dataset-blue)](https://huggingface.co/datasets/himanvic/CodeMitra-Hinglish-Coding-Sample)

**CodeMitra** is a lightweight **4B** coding and debugging assistant fine-tuned on `unsloth/Qwen3.5-4B` to explain bugs, DSA, and modern web/backend stacks in natural **Roman Hinglish** (zero Devanagari script) offline on **4 GB VRAM laptops** and **8 GB RAM student PCs**.

## Run Locally with Ollama (`v0.40+`)

```bash
ollama run hf.co/himanvic/CodeMitra-4B-Hinglish-GGUF:Q4_K_M --think=false
```

## Links

- **GGUF Weights & VS Code Continue Setup:** [himanvic/CodeMitra-4B-Hinglish-GGUF](https://huggingface.co/himanvic/CodeMitra-4B-Hinglish-GGUF)
- **32-Row Sample Dataset:** [himanvic/CodeMitra-Hinglish-Coding-Sample](https://huggingface.co/datasets/himanvic/CodeMitra-Hinglish-Coding-Sample)
