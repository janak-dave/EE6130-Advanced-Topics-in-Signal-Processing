# Retrieval Augmented Generation (RAG)

Speech Assignment 2 for EE6130 - Advanced Topics in Signal Processing at IIT Madras.

## Overview

Implementation of a RAG pipeline that answers queries based on a research paper on multispectral NIR imaging for vein detection.

## Pipeline

1. **Document Ingestion** - Extract text from PDF using PyMuPDF
2. **Chunking** - Split text into sentence-level chunks (5 sentences per chunk) using spaCy
3. **Embedding** - Encode chunks using `all-mpnet-base-v2` sentence transformer (768-dim vectors)
4. **Retrieval** - Compute dot-product similarity between query and chunk embeddings to find top-k relevant passages
5. **Generation** - Augment a Gemma 2B LLM prompt with retrieved context to generate grounded answers

## Tools & Libraries

- PyMuPDF, spaCy, Sentence Transformers, HuggingFace Transformers, PyTorch
- Embedding model: `all-mpnet-base-v2`
- LLM: Google Gemma 2B (instruction-tuned)

Presentation and Link to the paper can be found in the following Google Drive - https://drive.google.com/drive/folders/1CPRerN-gDwcR5naCrOZ43nk92_KsAvyW?usp=sharing