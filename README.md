## Hi, I'm Truong Trinh 👋

**AI Engineer** focused on **computer vision, vision-language grounding and applied LLMs (RAG)**.
Computer Science student at the Posts and Telecommunications Institute of Technology (PTIT), Hanoi.

I like taking models from paper to product: building the dataset, fine-tuning, measuring honestly, and shipping a demo or an API people can actually use, especially for **Vietnamese** data, where off-the-shelf models often fall short.

---

### Featured projects

| Project | What | Highlights |
|---|---|---|
| **[LLMDet-ViFood](https://github.com/tonirighthere/llmdet-vifood)**<br/><sub>team project · thesis</sub> | Open-vocabulary detection and natural-language grounding of **54 Vietnamese dishes** on family meal trays, plus nutrition estimation | Grounding DINO (Swin-T + BERT) fine-tuned on 3.9K images / 18K boxes · test **mAP 0.015 → 0.323** vs. zero-shot · sentence grounding **R@1 0.66 vs. 0.36** for the detection-only baseline · Gradio demo |
| **[vietnamese-legal-rag](https://github.com/tdtruongg/vietnamese-legal-rag)** | Question answering over Vietnamese legal documents with **cited articles** | Article-aware chunking · BM25 + bge-m3 hybrid retrieval (RRF) · cross-encoder rerank · any OpenAI-compatible LLM / Ollama · Recall@k, MRR, nDCG eval · FastAPI + Docker |
| **[vsl-recognition](https://github.com/tdtruongg/vsl-recognition)** | Real-time sign-language recognition on a laptop CPU | MediaPipe Holistic keypoints → BiLSTM / Transformer · signer normalisation · temporal voting for stable live predictions |
| **[nlp-text-summarization](https://github.com/tdtruongg/nlp-text-summarization)** | Extractive vs. abstractive summarisation benchmark (EN + VI) | Lead-3, TextRank+MMR, embeddings vs. T5 / BART / ViT5 · ROUGE with bootstrap CIs · Colab one-click run |
| **[car-market-eda-scraper](https://github.com/tdtruongg/car-market-eda-scraper)** | Segmentation of 4.7K scraped Vietnamese car listings | Robust parsing of Vietnamese price/mileage strings · K-Means with silhouette-based K · segment profiles |
| **[Uber_Data_Engineer_Project](https://github.com/tdtruongg/Uber_Data_Engineer_Project)** | Real-time streaming pipeline | FastAPI producer → Azure Event Hubs → Databricks Lakeflow (bronze/silver/gold) → star schema with SCD2 |
| **[pickleball-pick-me-up](https://github.com/tdtruongg/pickleball-pick-me-up)** | Browser 3D game (side project) | TypeScript + Three.js · deterministic physics written from scratch · unit-tested |

### Tech stack

- **ML / DL:** PyTorch · Hugging Face Transformers · MMDetection · Keras · scikit-learn · OpenCV · MediaPipe
- **LLM & retrieval:** RAG · sentence-transformers · cross-encoders · BM25 · prompt engineering · Ollama / vLLM
- **Vision-language:** Grounding DINO / open-vocabulary detection · visual grounding · dataset curation and annotation (CVAT, Roboflow)
- **Engineering:** Python · FastAPI · Docker · GitHub Actions · pytest · SQL · Spark / Databricks · Azure · TypeScript

### Currently

- 🔬 Finishing my thesis on Vietnamese food grounding (ViFood-54)
- 🛠️ Benchmarking hybrid retrieval and rerankers for Vietnamese legal QA
- 📚 Learning: LLM evaluation, embedding fine-tuning, model serving

### Contact

📧 truongtrinhdac03@gmail.com · 📍 Hanoi, Vietnam
<!-- Add when available: [LinkedIn](https://www.linkedin.com/in/your-id) · [Hugging Face](https://huggingface.co/your-id) · [CV](link) -->
