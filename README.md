# NLP & LLM Mini Projects

A portfolio-ready collection of **bite-sized NLP & LLM notebooks**. Each notebook is self-contained, with theory, when-to-use, advantages/limitations, and an executable example.

## Structure
```
nlp_llm_mini_projects/
├─ README.md
├─ requirements.txt
├─ app/
│  └─ chatbot_api.py         # FastAPI demo (local Transformers pipeline or rule-based fallback)
└─ notebooks/
   ├─ 01_text_classification_baselines.ipynb - TF-IDF + Logistic/SVM, PR curves, feature insights
   ├─ 02_ner_with_spacy.ipynb  — spaCy NER + EntityRuler customization
   ├─ 03_transformers_pipelines.ipynb  — sentiment, NER, QA, summarization pipelines
   ├─ 04_prompt_engineering_patterns.ipynb   — zero/few-shot templates & JSON outputs
   ├─ 05_lightweight_rag_tfidf.ipynb   — minimal RAG with TF-IDF + cosine retrieval
   ├─ 06_nlp_eval_metrics_bleu_rouge.ipynb — BLEU & ROUGE demos, caveats
   ├─ 07_topic_modeling_lda.ipynb  — LDA topics from Count vectors
   ├─ 08_text_embeddings_search.ipynb -- TF-IDF cosine search (ST optional)
   ├─ 09_text_cleaning_tokenization.ipynb  — regex cleaning + optional spaCy lemmatization
   └─ 10_chatbot_fastapi_demo.ipynb  — builds a FastAPI chatbot (HF pipeline or rule-based fallback)
```

> Notes
> - Notebooks prefer **lightweight** examples (scikit-learn, simple datasets). Deep models are optional.
> - Plots use **matplotlib** only (no seaborn). One chart per figure, default colors.
> - For Transformers pipelines, the first run will download models from Hugging Face (internet required).