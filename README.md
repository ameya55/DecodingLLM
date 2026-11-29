# Decoding LLMs: From Tokens to Reasoning

**How Large Language Models Work from First Principles to Frontier Systems (2026 Open-Source Edition)**

[![Read the Book (PDF)](https://img.shields.io/badge/Read%20the%20Book-PDF%20(188%20Pages%20%7C%203.4%20MB)-2563EB.svg)](Decoding_LLMs_From_Tokens_to_Reasoning.pdf)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](LICENSE)
[![AI Transparency](https://img.shields.io/badge/Built%20With-AI%20Under%20Human%20Supervision-6366F1.svg)](#how-this-book-was-built-ai-under-human-supervision)
[![Feedback Welcome](https://img.shields.io/badge/Reader%20Feedback-Welcome-10B981.svg)](#how-to-contribute-and-share-suggestions)

**Decoding LLMs** is a free, open-source, 38-chapter visual book built to make Large Language Models genuinely understandable—from raw text and tokenization all the way to 2026 frontier reasoning models, multimodal systems, RAG, MCP agents, and AI security.

---

## Read or Download the Book

- **Full Book PDF (188 pages, 3.38 MB)**: [**`Decoding_LLMs_From_Tokens_to_Reasoning.pdf`**](Decoding_LLMs_From_Tokens_to_Reasoning.pdf)
  - Click the file above to read directly in your browser or download it for offline reading on desktop, tablet, or e-reader.
  - Includes a fully linked Table of Contents, vector architecture diagrams, chapter infographics, mathematical intuition, a comprehensive glossary, and a master formula & VRAM cheat sheet.

---

## How to Use This Book

Every chapter follows a consistent visual blueprint:
**In Plain English** (3-bullet jargon-free summary) → **Core Architecture Diagram** → **Intuitive Analogy** → **Under the Hood** (mechanics & math) → **Real-World Impact & Infographic** → **Busting the Myth** → **Architect's Note** (production trade-offs & VRAM rules of thumb).

Choose the reading track that best matches your background:

| Reading Track | Best For | Recommended Path |
| :--- | :--- | :--- |
| **Executive & PM Track** | Product Managers, Leaders, Curious Readers | Read each chapter's **In Plain English** box, **Analogy**, **Real-World Impact**, and **Busting the Myth** sections. |
| **Software Engineer Track** | Backend, Full-Stack & Applied AI Engineers | Read **Under the Hood**, study the architecture diagrams, and dive deep into Parts 5 & 6 (Serving, Quantization, RAG, MCP Agents, Multimodal, Guardrails). |
| **AI Architect Track** | ML Engineers & Infrastructure Architects | Read cover-to-cover, paying close attention to the **Architect's Notes**, VRAM/scaling formulas, and the **Master Cheat Sheet** in the backmatter. |

---

## How This Book Was Built: AI Under Human Supervision

Transparency matters—especially in a book about how AI works.

**I openly acknowledge that I used Large Language Models to help build this book, under continuous human supervision:**
- **Human Supervision & Direction (Ameya)**: Designed the 6-part, 38-chapter curriculum, real-world analogies, engineering trade-offs, and target audience framing; reviewed, edited, and verified technical concepts, equations, and visual clarity across every page.
- **AI Assistance**: Used as a drafting, editing, and diagram-formatting assistant to turn outlines and notes into a structured, cohesive open-source book.

Because LLMs helped accelerate the writing process, **human reader feedback and community review are especially valuable**—every correction, suggestion, and critique makes the next edition stronger for everyone.

---

## What's Inside (6 Parts, 38 Chapters)

- **Part I — The Foundations: From Words to Tensors** (`Ch 01–07`): Next-Token Prediction, Data Curation, BPE Tokenization, Semantic Embeddings, Tensors & PyTorch, Loss & Backpropagation, The Bigram Baseline.
- **Part II — The Attention Engine & Transformer Block** (`Ch 08–15`): Self-Attention Intuition, The Q/K/V Database, Multi-Head Attention, MQA/GQA/MLA & Hybrid Attention, Positional Encoding (Sinusoidal/RoPE/ALiBi), FFN & SwiGLU, Normalization & Residual Stability, Transformer Block Assembly.
- **Part III — Architectures, Scale & Hardware** (`Ch 16–21`): Decoder-Only (GPT), Encoder-Only (BERT/ModernBERT), Encoder-Decoder (T5), Mixture of Experts (MoE), 7B vs. 70B vs. 400B & Scaling Laws, Infrastructure & GPUs (H100/H200/Blackwell).
- **Part IV — Training, Fine-Tuning, Alignment & Reasoning** (`Ch 22–29`): Pre-training & Mid-training Objectives, Optimizers (AdamW & Beyond), Loss Curves & Diagnostics, Supervised Fine-Tuning (SFT), RLHF & PPO, Direct Preference Optimization (DPO), PEFT/LoRA/QLoRA, **Reasoning Models, Test-Time Compute & GRPO (RLVR)**.
- **Part V — Production, Speed & LLMOps** (`Ch 30–34`): KV Cache & Context Windows, Quantization (INT8, FP8, GPTQ, AWQ, FP4), Sampling, Decoding & Constrained Generation, High-Speed Serving & Speculative Decoding, Evaluation Beyond Perplexity.
- **Part VI — RAG, Agents, Multimodal & Security** (`Ch 35–38`): RAG Systems End-to-End, Tool Use, MCP & Agentic Architectures, **Multimodal & Omni Architectures**, Guardrails, Security & The Model Horizon.
- **Backmatter**: Conclusion & Open Research Frontiers, Comprehensive AI & LLM Glossary, Master Formula & VRAM Cheat Sheet, Author & Methodology Notes.

---

## How to Contribute and Share Suggestions

This repository is dedicated to improving **the book itself**—no coding required! Whether you are a student, engineer, researcher, or first-time reader, your feedback directly shapes future editions of the PDF.

Here is how you can contribute via **GitHub Issues** or **GitHub Discussions**:

1. **Report Errata or Technical Corrections**: Spot a typo, unclear formula, factual gap, or visual glitch? Open a GitHub Issue with the **Chapter number** and **Page number** from the PDF.
2. **Suggest Clearer Analogies or Examples**: Have a real-world analogy or production case study that explains a concept even better? Share it in Discussions or Issues.
3. **Request New Topics or 2026+ Updates**: LLMs evolve rapidly—propose new architectures, papers, benchmarks, or chapters you would love to see in the next edition.
4. **Diagram & Readability Feedback**: Let us know if any schematic, infographic, or table could be clearer or more helpful.

All contributors whose suggestions or corrections are incorporated into future editions will be gladly credited in the book's Acknowledgments!

---

## License

This book is released as an open-source educational resource under the **[Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE)**—you are free to read, share, teach with, translate, and adapt the material as long as you give appropriate credit to the author.
