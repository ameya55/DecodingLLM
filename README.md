# Decoding LLMs: From Tokens to Reasoning

**How Large Language Models Work from First Principles to Frontier Systems (2026 Open-Source Edition)**

[![Read the Book (PDF)](https://img.shields.io/badge/Read%20the%20Book-PDF%20(188%20Pages%20%7C%203.4%20MB)-2563EB.svg)](dist/Decoding_LLMs_From_Tokens_to_Reasoning.pdf)
[![Content License: CC BY 4.0](https://img.shields.io/badge/Content-CC%20BY%204.0-blue.svg)](LICENSE-CONTENT)
[![Code License: MIT](https://img.shields.io/badge/Code%20%26%20Notebooks-MIT-green.svg)](LICENSE-CODE)
[![AI Transparency](https://img.shields.io/badge/Built%20With-AI%20Under%20Human%20Supervision-6366F1.svg)](#how-this-book-was-built-ai-under-human-supervision)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-10B981.svg)](CONTRIBUTING.md)

**Decoding LLMs** is a free, open-source, 38-chapter, diagram-driven technical book designed to demystify Large Language Models from first principles to 2026 frontier systems—written for curious readers, product leaders, software engineers, and AI architects who want real mechanical understanding without drowning in opaque proof notation.

---

## Start Reading Immediately

- **Download / Read the Full Verified PDF**: [`dist/Decoding_LLMs_From_Tokens_to_Reasoning.pdf`](dist/Decoding_LLMs_From_Tokens_to_Reasoning.pdf) *(188 pages, 3.38 MB, clickable Table of Contents, vector diagrams & LaTeX formulas)*
- **Browse Chapter Source Files**: [`src/chapters/`](src/chapters/)
- **Run Companion PyTorch Notebooks**: [`notebooks/`](notebooks/)

---

## How to Use This Book

Every chapter follows a consistent pedagogical blueprint: **In Plain English** (3-bullet jargon-free summary) → **Core Architecture Diagram** → **Intuitive Analogy** → **Under the Hood** (mechanics & math) → **Real-World Impact & Infographic** → **Busting the Myth** → **Architect's Note** (production trade-offs & VRAM rules of thumb).

Pick the reading track that matches your goals:

| Reading Track | Best For | Recommended Path |
| :--- | :--- | :--- |
| **Executive & PM Track** | Product Managers, Leaders, Non-Technical Readers | Read each chapter's **In Plain English** box, **Analogy**, **Real-World Impact**, and **Busting the Myth** sections. |
| **Software Engineer Track** | Backend, Full-Stack & Applied AI Engineers | Read **Under the Hood**, study the vector schematics, focus on Parts 5–6 (Serving, RAG, MCP Agents, Multimodal, Guardrails), and run the notebooks in [`notebooks/`](notebooks/). |
| **AI Architect Track** | ML Engineers & Infrastructure Architects | Read cover-to-cover, paying close attention to the **Architect's Notes**, VRAM/scaling equations, and the **Master Cheat Sheet** ([`src/backmatter/99_cheat_sheet.md`](src/backmatter/99_cheat_sheet.md)). |

---

## How This Book Was Built: AI Under Human Supervision

Transparency matters—especially in an open-source book explaining how modern AI works.

**I openly acknowledge that I used Large Language Models to help build this book, under continuous human direction and supervision:**
- **Human Direction, Architecture & Verification (Ameya)**: Conceived the 6-part, 38-chapter curriculum, analogies, engineering trade-offs, and production framing; reviewed, edited, and verified technical claims, formulas, and visual clarity; and guided the automated quality-assurance pipeline across all 188 pages.
- **AI Assistance**: Used as a drafting, editing, code-generation, diagram-scripting, and quality-checking partner to expand outlines into structured prose, generate deterministic vector SVGs and companion notebooks, and catch formatting/math issues.

Because AI helped accelerate drafting, **community peer review is deeply valued**—if you spot an inaccuracy, an outdated benchmark, or a clearer explanation, please open an issue or pull request!

---

## Book Roadmap (6 Parts, 38 Chapters)

- **Part I — The Foundations: From Words to Tensors** (`Ch 01–07`): Next-Token Prediction, Data Curation, BPE Tokenization, Semantic Embeddings, Tensors & PyTorch, Loss & Backpropagation, The Bigram Baseline.
- **Part II — The Attention Engine & Transformer Block** (`Ch 08–15`): Self-Attention Intuition, The Q/K/V Database, Multi-Head Attention, MQA/GQA/MLA & Hybrid Attention, Positional Encoding (Sinusoidal/RoPE/ALiBi), FFN & SwiGLU, Normalization & Residual Stability, Transformer Block Assembly.
- **Part III — Architectures, Scale & Hardware** (`Ch 16–21`): Decoder-Only (GPT), Encoder-Only (BERT/ModernBERT), Encoder-Decoder (T5), Mixture of Experts (MoE), 7B vs. 70B vs. 400B & Scaling Laws, Infrastructure & GPUs (H100/H200/Blackwell).
- **Part IV — Training, Fine-Tuning, Alignment & Reasoning** (`Ch 22–29`): Pre-training & Mid-training Objectives, Optimizers (AdamW & Beyond), Loss Curves & Diagnostics, Supervised Fine-Tuning (SFT), RLHF & PPO, Direct Preference Optimization (DPO), PEFT/LoRA/QLoRA, **Reasoning Models, Test-Time Compute & GRPO (RLVR)**.
- **Part V — Production, Speed & LLMOps** (`Ch 30–34`): KV Cache & Context Windows, Quantization (INT8, FP8, GPTQ, AWQ, FP4), Sampling, Decoding & Constrained Generation, High-Speed Serving & Speculative Decoding, Evaluation Beyond Perplexity.
- **Part VI — RAG, Agents, Multimodal & Security** (`Ch 35–38`): RAG Systems End-to-End, Tool Use, MCP & Agentic Architectures, **Multimodal & Omni Architectures**, Guardrails, Security & The Model Horizon.
- **Backmatter**: Conclusion & Open Research Frontiers, Comprehensive AI & LLM Glossary, Master Formula & VRAM Cheat Sheet, Author & Methodology Notes.

---

## Companion PyTorch Notebooks (`notebooks/`)

Hands-on, minimal (~20–40 line) PyTorch implementations to verify core mechanics directly:

1. [`01_bpe_tokenization.ipynb`](notebooks/01_bpe_tokenization.ipynb) — Byte-Pair Encoding merge loop from scratch.
2. [`02_bigram_vs_attention.ipynb`](notebooks/02_bigram_vs_attention.ipynb) — Bigram transition matrix vs. Scaled Dot-Product Self-Attention.
3. [`03_rope_and_swiglu.ipynb`](notebooks/03_rope_and_swiglu.ipynb) — Rotary Position Embeddings (RoPE) & SwiGLU gated FFN.
4. [`04_mini_transformer_block.ipynb`](notebooks/04_mini_transformer_block.ipynb) — Pre-RMSNorm + GQA + Residual Transformer block walkthrough.
5. [`05_lora_from_scratch.ipynb`](notebooks/05_lora_from_scratch.ipynb) — Low-Rank Adaptation (`W + B @ A`) with frozen base weights.
6. [`06_sampling_and_kv_cache.ipynb`](notebooks/06_sampling_and_kv_cache.ipynb) — Temperature, Top-p, Min-p, Constrained Masking & KV Cache speedup benchmark.

---

## Contribute, Suggest Improvements & Report Errata

This book is meant to evolve with the AI community! Contributions of every size are welcome—whether you are a first-time reader or a systems researcher:

- **Spot a typo, broken equation, or unclear explanation?** Open a **GitHub Issue** with the chapter number and page number.
- **Have a suggestion for a new topic, case study, or clearer analogy?** Start a **GitHub Discussion** or submit a Pull Request.
- **Want to add a companion notebook, diagram improvement, or translation?** Check [`CONTRIBUTING.md`](CONTRIBUTING.md) for style guidelines and run `python scripts/lint_book.py` before opening your PR.

---

## Building the Book Locally

All build scripts use relative paths and run cleanly on Windows, macOS, and Linux:

```bash
# 1. Install Python dependencies and headless Chromium
pip install -r requirements.txt
playwright install chromium

# 2. (Optional) Regenerate all 44 Mermaid SVGs and 38 chapter infographics
python scripts/pre_render_diagrams.py
python scripts/generate_infographics.py

# 3. Assemble Markdown/HTML and compile the two-pass publication PDF (exact TOC page numbers)
python scripts/build_pdf.py

# 4. Run the automated quality gate (DOM, LaTeX, SVGs, PDF hygiene, TOC, spelling)
python scripts/lint_book.py
```

---

## Repository Structure

```text
DecodingLLMs/
├── dist/                   # Verified compiled PDF ready to read
├── notebooks/              # 6 runnable companion PyTorch notebooks
├── scripts/                # Reproducible SVG, infographic, PDF build & lint pipeline
├── src/
│   ├── frontmatter/        # Cover, License & AI Transparency, Preface, How to Read
│   ├── parts/              # 6 Part divider & pipeline overview files
│   ├── chapters/           # 38 Markdown chapters
│   ├── backmatter/         # Conclusion, Glossary, Master Cheat Sheet, Attribution
│   └── assets/             # CSS stylesheet & deterministic vector SVGs
├── CONTRIBUTING.md         # Contribution & errata guide
├── CITATION.cff            # Academic citation metadata
└── LICENSE*                # Open-source licensing
```

---

## License

- **Prose, Diagrams & Visual Assets (`src/`)**: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENT)
- **Build Scripts & Companion Notebooks (`scripts/`, `notebooks/`)**: [MIT License](LICENSE-CODE)
