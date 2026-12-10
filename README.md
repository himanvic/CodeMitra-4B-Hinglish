# CodeMitra-4B-Hinglish

[![Open in Colab](https://img.shields.io/badge/Open_in_Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/himanvic/CodeMitra-4B-Hinglish/blob/main/CodeMitra_4B_Hinglish_Demo.ipynb) [![Hugging Face Model](https://img.shields.io/badge/HuggingFace-GGUF_Weights-yellow)](https://huggingface.co/himanvic/CodeMitra-4B-Hinglish-GGUF) [![Hugging Face Dataset](https://img.shields.io/badge/HuggingFace-Sample_Dataset-blue)](https://huggingface.co/datasets/himanvic/CodeMitra-Hinglish-Coding-Sample)

**CodeMitra** is a lightweight **4B** coding and debugging assistant fine-tuned on `unsloth/Qwen3.5-4B` to explain bugs, DSA, and modern web/backend stacks in natural **Roman Hinglish** (zero Devanagari script) offline on **4 GB VRAM laptops** and **8 GB RAM student PCs**.

## Quick Links

- **Run in Browser (Google Colab):** [Open `CodeMitra_4B_Hinglish_Demo.ipynb` in Colab](https://colab.research.google.com/github/himanvic/CodeMitra-4B-Hinglish/blob/main/CodeMitra_4B_Hinglish_Demo.ipynb)
- **View Notebook on GitHub:** [`CodeMitra_4B_Hinglish_Demo.ipynb`](https://github.com/himanvic/CodeMitra-4B-Hinglish/blob/main/CodeMitra_4B_Hinglish_Demo.ipynb)
- **GGUF Weights & VS Code Continue Config:** [himanvic/CodeMitra-4B-Hinglish-GGUF](https://huggingface.co/himanvic/CodeMitra-4B-Hinglish-GGUF)
- **32-Row Training Sample:** [himanvic/CodeMitra-Hinglish-Coding-Sample](https://huggingface.co/datasets/himanvic/CodeMitra-Hinglish-Coding-Sample)

## Run Locally with Ollama (`v0.40+`)

```bash
ollama run hf.co/himanvic/CodeMitra-4B-Hinglish-GGUF:Q4_K_M --think=false
```
