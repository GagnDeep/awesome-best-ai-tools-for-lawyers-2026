---
title: "best-ai-tools-for-lawyers-2026"
description: "Best AI tools for lawyers in 2026: a verified open source GitHub list for legal research, contract review, OCR, redaction, and self-hosted workflows."
icon: 📋
category: legal-tech
---

# Best AI Tools for Lawyers 2026

[![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@main/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Topics](https://img.shields.io/github/stars/GagnDeep/awesome-best-ai-tools-for-lawyers-2026?style=social)

> This curated list of the best AI tools for lawyers in 2026 focuses only on open source projects that exist as public GitHub repositories. It is built for legal teams that want self-hosted, inspectable tooling for contract review, legal research, OCR, redaction, annotation, document intelligence, and knowledge retrieval without relying on proprietary SaaS lock-in.

## Table of Contents
- [TL;DR](#tldr)
- [Why This List](#why-this-list)
- [Open Source Tools](#open-source-tools)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## TL;DR
- **Best legal-specific workspace:** [OpenContracts](https://github.com/JSv4/OpenContracts) for document analytics, extraction, redaction, and legal document workflows.
- **Best legal NLP pipeline:** [Opennyai](https://github.com/OpenNyAI/Opennyai) if your work includes court judgments, structured legal text, and explainable NLP components.
- **Best document conversion stack:** [Docling](https://github.com/docling-project/docling), [Marker](https://github.com/datalab-to/marker), and [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) for turning messy PDFs into searchable, LLM-ready inputs.
- **Best self-hosted knowledge assistants:** [Onyx](https://github.com/onyx-dot-app/onyx), [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm), and [Haystack](https://github.com/deepset-ai/haystack) for internal matter knowledge bases and firm-wide search.
- **Best privacy stack:** [Presidio](https://github.com/microsoft/presidio) plus [scrubadub](https://github.com/LeapBeyond/scrubadub) for redaction, de-identification, and safer handling of client-sensitive material.

## Why This List
Open source AI tools matter for lawyers because legal work is document-heavy, confidentiality-sensitive, and increasingly shaped by retrieval, extraction, summarization, and workflow automation. The best AI tools for lawyers are not just flashy demos: they need inspectable code, self-hosting paths, exportable data, and licenses your team can evaluate before moving sensitive matters into production.

This list deliberately excludes proprietary SaaS products and only includes tools that exist as public GitHub repositories. Where a category is still thin, that gap is called out directly instead of padded with unrelated products.

## Open Source Tools

### Legal Research, Contract Review, and Legal NLP

#### [OpenContracts](https://github.com/JSv4/OpenContracts)
> **Description:** OpenContracts positions itself as a free and open source document analytics platform for unstructured legal and business documents. The README emphasizes pluggable ingestion pipelines, document extraction, redaction, rights management, prompt workflows, and exportable results over the original document. That makes it one of the strongest GitHub-native starting points for law firms building self-hosted contract review or due diligence workflows. **GitHub stats:** 961 stars, TypeScript/Python, GPL-3.0. **Last GitHub activity surfaced during research:** latest visible release on 2025-10-26.

- **GitHub:** [github.com/JSv4/OpenContracts](https://github.com/JSv4/OpenContracts)
- **Stars:** 961 ⭐
- **Language:** TypeScript
- **License:** GPL-3.0
- **Last Commit:** 2025-10-26 visible GitHub release activity
- **Category:** legal-ai, contracts, extraction
- **Best for:** self-hosted contract analytics and clause extraction

---

#### [LawGlance](https://github.com/lawglance/lawglance)
> **Description:** LawGlance describes itself as a free open source RAG-based legal assistant designed to make legal guidance more accessible. Its README highlights legal-domain retrieval over a corpus of statutes, Redis-backed caching, Streamlit delivery, and a roadmap that includes multilingual support, document generation, and case-management-style extensions. The current implementation is especially relevant for lawyers evaluating legal assistant patterns rather than enterprise workflow depth. **GitHub stats:** 242 stars, Jupyter Notebook, Apache-2.0. **Last GitHub activity surfaced during research:** 2025-08-08.

- **GitHub:** [github.com/lawglance/lawglance](https://github.com/lawglance/lawglance)
- **Stars:** 242 ⭐
- **Language:** Jupyter Notebook
- **License:** Apache-2.0
- **Last Commit:** 2025-08-08
- **Category:** legal-assistant, rag, statutes
- **Best for:** lightweight legal Q&A prototypes

---

#### [Opennyai](https://github.com/OpenNyAI/Opennyai)
> **Description:** Opennyai is an opinionated NLP pipeline for Indian legal documents and court judgments. The README centers on unified access to three legal-domain models: named entity recognition, rhetorical role prediction, and extractive summarization. That combination makes it more useful than a generic NLP library when you need explainable building blocks specific to judgments and structured legal text. It is research-forward but still practical for pipelines and experimentation. **GitHub stats:** 87 stars, Python, MIT. **Last GitHub activity surfaced during research:** latest visible release on 2024-05-08.

- **GitHub:** [github.com/OpenNyAI/Opennyai](https://github.com/OpenNyAI/Opennyai)
- **Stars:** 87 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2024-05-08 visible GitHub release activity
- **Category:** legal-nlp, judgments, pipeline
- **Best for:** legal text preprocessing and court judgment pipelines

---

#### [legal_NER](https://github.com/Legal-NLP-EkStep/legal_NER)
> **Description:** `legal_NER` is an OpenNyAI component focused on named entity recognition for Indian court judgments. The README explains why generic NER models miss legal entities such as petitioners, respondents, courts, statutes, provisions, and precedents, then packages a domain-specific approach and supporting dataset links. For lawyers or legal ops teams working on case-law corpora, this is useful as a narrow, purpose-built extraction layer instead of a generalist toolkit. **GitHub stats:** 85 stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/Legal-NLP-EkStep/legal_NER](https://github.com/Legal-NLP-EkStep/legal_NER)
- **Stars:** 85 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** not surfaced in search snippet
- **Category:** legal-ner, judgments, extraction
- **Best for:** entity extraction from legal judgments

---

#### [rhetorical-role-baseline](https://github.com/Legal-NLP-EkStep/rhetorical-role-baseline)
> **Description:** This OpenNyAI repository provides a benchmark and baseline model for rhetorical role prediction in Indian court judgments. The README explains how judgment sections such as facts, issues, petitioner arguments, respondent arguments, and lower-court rulings can be tagged sentence by sentence to impose structure on otherwise long, messy opinions. For lawyers, that matters because it improves downstream summarization, issue spotting, and explainable retrieval over case law. **GitHub stats:** 43 stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/Legal-NLP-EkStep/rhetorical-role-baseline](https://github.com/Legal-NLP-EkStep/rhetorical-role-baseline)
- **Stars:** 43 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** not surfaced in search snippet
- **Category:** legal-structure, judgments, classification
- **Best for:** structuring long-form case law

---

#### [judgment_extractive_summarizer](https://github.com/Legal-NLP-EkStep/judgment_extractive_summarizer)
> **Description:** This repository targets AI-assisted summarization of Indian court judgments and explicitly frames the problem around headnotes and editorial summarization workflows. The README describes how long judgments can be reduced into extractive summaries to accelerate human legal review while preserving expert oversight. That makes it particularly relevant for publishing, legal research, and case-digest pipelines rather than general-purpose chat. **GitHub stats:** 10 stars, Python, MIT. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/Legal-NLP-EkStep/judgment_extractive_summarizer](https://github.com/Legal-NLP-EkStep/judgment_extractive_summarizer)
- **Stars:** 10 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** not surfaced in search snippet
- **Category:** summarization, judgments, headnotes
- **Best for:** extractive case summarization workflows

---

#### [LexNLP](https://github.com/LexPredict/lexpredict-lexnlp)
> **Description:** LexNLP is one of the older and still relevant legal NLP libraries for extracting information from real, unstructured legal text. The README covers sentence parsing aware of legal abbreviations, models for legal concepts, classifiers for document and clause types, and extractors for monetary amounts, dates, courts, regulations, and citations. It is not a turnkey law-firm app, but it is a strong toolkit for building clause extraction, contract analytics, and legal text parsing systems. **GitHub stats:** 753 stars, Jupyter Notebook, AGPL-3.0. **Last GitHub activity surfaced during research:** 2024-05-27.

- **GitHub:** [github.com/LexPredict/lexpredict-lexnlp](https://github.com/LexPredict/lexpredict-lexnlp)
- **Stars:** 753 ⭐
- **Language:** Jupyter Notebook
- **License:** AGPL-3.0
- **Last Commit:** 2024-05-27
- **Category:** legal-nlp, extraction, contracts
- **Best for:** clause and fact extraction from legal text

---

#### [PAKTON](https://github.com/petrosrapto/PAKTON)
> **Description:** PAKTON is an academic but practical open source framework for question answering over long legal agreements. The README focuses on automated contract review using a multi-agent architecture plus RAG components, with emphasis on privacy, explainability, and modularity. It is better suited to teams experimenting with contract QA and agentic review pipelines than those seeking a polished production suite. **GitHub stats:** 34 stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/petrosrapto/PAKTON](https://github.com/petrosrapto/PAKTON)
- **Stars:** 34 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** not surfaced in search snippet
- **Category:** contract-qa, multi-agent, rag
- **Best for:** long-agreement question answering

---

#### [ContextGem](https://github.com/shcherbak-ai/contextgem)
> **Description:** ContextGem is not lawyer-only software, but its README is unusually aligned with legal extraction use cases. It is built to reduce boilerplate for structured extraction from documents, with abstractions for document objects, pipelines, serialization, and LLM-based field extraction. The repository is tagged for contract analysis and legaltech, which makes it a practical bridge between generic LLM frameworks and legal document workflows. **GitHub stats:** 1.7k stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** 2025-11-16.

- **GitHub:** [github.com/shcherbak-ai/contextgem](https://github.com/shcherbak-ai/contextgem)
- **Stars:** 1.7k ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2025-11-16
- **Category:** extraction, contracts, llm
- **Best for:** structured data extraction from contracts and forms

---

### Document Signing and Intake

This category is useful for lawyers, but it is a documented gap for open source AI-native projects. Most strong GitHub repos here are open source e-signature and intake tools rather than deeply AI-driven legal systems.

#### [DocuSeal](https://github.com/docusealco/docuseal)
> **Description:** DocuSeal is an open source document filling and signing platform positioned as a DocuSign alternative. The README emphasizes PDF field building, multiple submitters, email automation, signature verification, API access, and mobile-friendly signing flows. It is not an AI system by itself, but it is highly relevant to law firms that want self-hosted intake, execution, and signature workflows connected to AI extraction or matter systems. **GitHub stats:** 11.1k stars, Ruby, AGPL-3.0. **Last GitHub activity surfaced during research:** 2025-12-01.

- **GitHub:** [github.com/docusealco/docuseal](https://github.com/docusealco/docuseal)
- **Stars:** 11.1k ⭐
- **Language:** Ruby
- **License:** AGPL-3.0
- **Last Commit:** 2025-12-01
- **Category:** e-signature, intake, self-hosted
- **Best for:** self-hosted legal signing workflows

---

#### [Documenso](https://github.com/documenso/documenso)
> **Description:** Documenso is another open source DocuSign alternative that stresses self-hosting, open trust infrastructure, and transparent signing workflows. The README covers React-based signing, Prisma-backed persistence, certificate handling, and Docker deployment, which makes it useful for legal teams that want to keep signature operations in-house. While it is not specifically built for lawyers, it fits legal execution workflows well and has a larger community than most niche legaltech repos. **GitHub stats:** 12.2k stars, TypeScript, AGPL-3.0. **Last GitHub activity surfaced during research:** 2025-12-06.

- **GitHub:** [github.com/documenso/documenso](https://github.com/documenso/documenso)
- **Stars:** 12.2k ⭐
- **Language:** TypeScript
- **License:** AGPL-3.0
- **Last Commit:** 2025-12-06
- **Category:** e-signature, documents, self-hosted
- **Best for:** open source signing infrastructure

---

#### [OpenSign](https://github.com/OpenSignLabs/OpenSign)
> **Description:** OpenSign describes itself as a premier open source document signing solution and a free DocuSign alternative. The README focuses on secure PDF signing, annotations, templates, multi-signer workflows, OTP verification, audit trails, completion certificates, APIs, and integrations. For legal operations, those auditability and workflow controls matter more than raw AI capability, and OpenSign can sit upstream of OCR, extraction, or matter automation layers. **GitHub stats:** 5.8k stars, JavaScript, AGPL-3.0 per README. **Last GitHub activity surfaced during research:** 2025-11-17.

- **GitHub:** [github.com/OpenSignLabs/OpenSign](https://github.com/OpenSignLabs/OpenSign)
- **Stars:** 5.8k ⭐
- **Language:** JavaScript
- **License:** AGPL-3.0
- **Last Commit:** 2025-11-17
- **Category:** e-signature, audit-trail, workflow
- **Best for:** open source signature workflows with audit logs

---

### OCR and Document Intelligence

#### [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)
> **Description:** OCRmyPDF adds an OCR text layer to scanned PDFs while preserving the source file structure and producing searchable output. The README highlights multi-language OCR, deskewing, rotation fixes, PDF/A output, metadata control, and command-line batchability. For lawyers dealing with scanned exhibits, court filings, discovery productions, or closing binders, this is one of the highest-value utility repos in the ecosystem because it turns dead PDFs into searchable inputs for downstream AI. **GitHub stats:** 32.0k stars, Python, MPL-2.0. **Last GitHub activity surfaced during research:** 2025-12-15.

- **GitHub:** [github.com/ocrmypdf/OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)
- **Stars:** 32.0k ⭐
- **Language:** Python
- **License:** MPL-2.0
- **Last Commit:** 2025-12-15
- **Category:** ocr, pdf, preprocessing
- **Best for:** making scanned legal PDFs searchable

---

#### [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
> **Description:** Tesseract remains the foundational open source OCR engine for many legal document workflows. The README explains support for more than 100 languages, multiple output formats including searchable PDF, hOCR, TSV, and ALTO, plus both CLI and library usage. It is lower-level than the newer document-AI stacks in this list, but still essential when lawyers need a transparent OCR baseline or want to control the entire ingestion chain. **GitHub stats:** 71.9k stars, C++, Apache-2.0. **Last GitHub activity surfaced during research:** 2026-01-01.

- **GitHub:** [github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)
- **Stars:** 71.9k ⭐
- **Language:** C++
- **License:** Apache-2.0
- **Last Commit:** 2026-01-01
- **Category:** ocr, engine, multilingual
- **Best for:** core OCR pipelines and custom legal ingestion stacks

---

#### [Docling](https://github.com/docling-project/docling)
> **Description:** Docling is one of the strongest current open source repos for preparing complex documents for GenAI workflows. The README focuses on parsing PDFs, DOCX, PPTX, XLSX, HTML, audio transcripts, and images into structured outputs that can feed retrieval or extraction systems. For legal teams, that means less time fighting format chaos and more time building usable pipelines over briefs, contracts, exhibits, and reports. **GitHub stats:** 52.4k stars, Python, MIT. **Last GitHub activity surfaced during research:** 2026-02-06.

- **GitHub:** [github.com/docling-project/docling](https://github.com/docling-project/docling)
- **Stars:** 52.4k ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-02-06
- **Category:** document-parser, pdf, genai
- **Best for:** high-quality legal document conversion

---

#### [Unstructured](https://github.com/Unstructured-IO/unstructured)
> **Description:** Unstructured is an open source ETL layer for turning complex documents into cleaner, chunked, structured data for LLM systems. Its README stresses partitioning, cleaning, chunking, and connectors across many file types and data sources. That matters for lawyers because the legal problem is usually not “chat” first; it is document ingestion first. Unstructured is well suited to discovery-like corpora, knowledge repositories, and document-heavy assistant backends. **GitHub stats:** 13.6k stars, HTML as primary GitHub language, Apache-2.0. **Last GitHub activity surfaced during research:** 2025-12-30.

- **GitHub:** [github.com/Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured)
- **Stars:** 13.6k ⭐
- **Language:** HTML
- **License:** Apache-2.0
- **Last Commit:** 2025-12-30
- **Category:** etl, chunking, ingestion
- **Best for:** large-scale document preprocessing for legal RAG

---

#### [docTR](https://github.com/mindee/doctr)
> **Description:** docTR is a document text recognition library for OCR-related tasks powered by deep learning. The README presents it as a high-performing, accessible toolkit for text detection and recognition with clean Python APIs and packaged releases. For legal use cases, it becomes valuable when page layout quality, image OCR quality, or custom document types exceed what simpler OCR wrappers can handle. **GitHub stats:** 5.7k stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** latest visible release on 2025-07-09.

- **GitHub:** [github.com/mindee/doctr](https://github.com/mindee/doctr)
- **Stars:** 5.7k ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2025-07-09 visible GitHub release activity
- **Category:** ocr, deep-learning, recognition
- **Best for:** deep-learning OCR on difficult legal documents

---

#### [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
> **Description:** PaddleOCR turns PDFs and images into structured AI-friendly data and now markets itself directly around document-to-JSON and document-to-Markdown workflows. The README highlights multilingual coverage, PDF parsing, document structure extraction, and strong integration with downstream AI applications. For lawyers, that means better handling of multilingual contracts, forms, and evidence packets at scale. **GitHub stats:** 66.5k stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** latest visible release on 2025-11-13.

- **GitHub:** [github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- **Stars:** 66.5k ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2025-11-13 visible GitHub release activity
- **Category:** ocr, pdf-parser, multilingual
- **Best for:** multilingual document OCR and parsing

---

#### [Marker](https://github.com/datalab-to/marker)
> **Description:** Marker is a fast converter from PDF and other document formats into Markdown, JSON, chunks, and HTML. The README focuses on preserving tables, equations, forms, links, and images while stripping headers and footers that confuse downstream models. That is especially valuable for legal packets where formatting carries meaning and hallucination risk rises when the source is poorly converted. **GitHub stats:** 30.9k stars, Python, GPL-3.0. **Last GitHub activity surfaced during research:** 2026-01-07.

- **GitHub:** [github.com/datalab-to/marker](https://github.com/datalab-to/marker)
- **Stars:** 30.9k ⭐
- **Language:** Python
- **License:** GPL-3.0
- **Last Commit:** 2026-01-07
- **Category:** pdf-to-markdown, extraction, conversion
- **Best for:** converting contracts and filings into LLM-ready markdown

---

#### [Surya](https://github.com/datalab-to/surya)
> **Description:** Surya is a document OCR toolkit covering OCR, layout analysis, reading order, table recognition, and LaTeX OCR across more than 90 languages. Its README makes clear that it is more than text recognition alone: it is intended to understand page structure. For legal workflows, that is useful when intake includes forms, tabular schedules, multilingual attachments, and heavily formatted PDFs that need higher-fidelity parsing. **GitHub stats:** 19.1k stars, Python, GPL-3.0. **Last GitHub activity surfaced during research:** 2025-10-21.

- **GitHub:** [github.com/datalab-to/surya](https://github.com/datalab-to/surya)
- **Stars:** 19.1k ⭐
- **Language:** Python
- **License:** GPL-3.0
- **Last Commit:** 2025-10-21
- **Category:** ocr, layout-analysis, tables
- **Best for:** complex page-layout understanding

---

#### [Layout Parser](https://github.com/Layout-Parser/layout-parser)
> **Description:** Layout Parser is a unified toolkit for deep learning based document image analysis. The README emphasizes layout detection models, APIs for manipulating layout objects, OCR integration, drawing and visualization, and loading structured layout data from JSON, CSV, and PDF. It is especially useful for lawyers and legal technologists when page geometry matters, such as pleadings, government forms, court scans, and records with dense visual structure. **GitHub stats:** 5.6k stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** 2024-08-15.

- **GitHub:** [github.com/Layout-Parser/layout-parser](https://github.com/Layout-Parser/layout-parser)
- **Stars:** 5.6k ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2024-08-15
- **Category:** layout-analysis, ocr, vision
- **Best for:** document image analysis before legal extraction

---

#### [spaCy Layout](https://github.com/explosion/spacy-layout)
> **Description:** `spacy-layout` integrates Docling outputs into spaCy documents so that PDFs and Word files become structured, label-rich `Doc` objects with spans, headings, tables, and layout metadata. The README positions it as a bridge between document conversion and NLP, which is exactly where many legal pipelines fail in practice. It is not a full legal app, but it is a sharp component for legal classification, NER, chunking, and search over structured document sections. **GitHub stats:** 803 stars, Python, MIT. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/explosion/spacy-layout](https://github.com/explosion/spacy-layout)
- **Stars:** 803 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** not surfaced in search snippet
- **Category:** nlp, layout, doc-processing
- **Best for:** combining document structure with NLP pipelines

---

### RAG, Search, and Knowledge Assistants

#### [Haystack](https://github.com/deepset-ai/haystack)
> **Description:** Haystack is a mature orchestration framework for retrieval-augmented generation, semantic search, question answering, and agentic workflows over private data. The README highlights modular pipelines, retrievers, file converters, vector database support, and deployment options. For lawyers, Haystack is most useful when building matter-specific knowledge bases, internal research copilots, or evidence search interfaces where the team wants tight control over retrieval and prompting rather than a closed SaaS assistant. **GitHub stats:** 23.7k stars, MDX as primary GitHub language, Apache-2.0. **Last GitHub activity surfaced during research:** 2026-01-09.

- **GitHub:** [github.com/deepset-ai/haystack](https://github.com/deepset-ai/haystack)
- **Stars:** 23.7k ⭐
- **Language:** MDX
- **License:** Apache-2.0
- **Last Commit:** 2026-01-09
- **Category:** rag, search, orchestration
- **Best for:** building firm-internal research assistants

---

#### [Onyx](https://github.com/onyx-dot-app/onyx)
> **Description:** Onyx is a self-hostable AI chat platform with connectors, agents, web search, RAG, MCP support, and air-gapped deployment options. The README explicitly frames it as a feature-rich chat UI that can run against private knowledge sources, which aligns well with legal confidentiality requirements. For lawyers, its main value is turning firm knowledge, document repositories, and policies into an internal assistant without handing documents to a proprietary cloud vendor. **GitHub stats:** 16.8k stars, Python, view-license on GitHub page. **Last GitHub activity surfaced during research:** 2026-01-10.

- **GitHub:** [github.com/onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)
- **Stars:** 16.8k ⭐
- **Language:** Python
- **License:** View license on GitHub
- **Last Commit:** 2026-01-10
- **Category:** knowledge-chat, rag, self-hosted
- **Best for:** internal legal knowledge assistants

---

#### [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)
> **Description:** AnythingLLM combines desktop and Docker deployment with built-in RAG, agents, a no-code agent builder, and MCP compatibility. The README and org profile position it as an all-in-one interface for private knowledge interaction, making it approachable for smaller firms or solo practitioners who want a self-hosted assistant without wiring together many lower-level repos. It is broad rather than legal-specific, but highly applicable to document-heavy legal Q&A. **GitHub stats:** 53.3k stars, JavaScript, MIT. **Last GitHub activity surfaced during research:** 2026-01-14.

- **GitHub:** [github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- **Stars:** 53.3k ⭐
- **Language:** JavaScript
- **License:** MIT
- **Last Commit:** 2026-01-14
- **Category:** rag, assistant, self-hosted
- **Best for:** all-in-one private legal knowledge chat

---

#### [LlamaIndex](https://github.com/run-llama/llama_index)
> **Description:** LlamaIndex is a data framework for building agents and RAG systems over your own information. The README emphasizes connectors, indexing, retrieval, agent workflows, and integrations, which makes it a common backbone for legal prototypes that need to answer over contracts, memos, policies, or dockets. It is less turnkey than Onyx or AnythingLLM, but stronger as a programmable foundation for a custom legal copilot. **GitHub stats:** 46.1k stars, Python, MIT. **Last GitHub activity surfaced during research:** exact commit date was not exposed in the search snippet.

- **GitHub:** [github.com/run-llama/llama_index](https://github.com/run-llama/llama_index)
- **Stars:** 46.1k ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** not surfaced in search snippet
- **Category:** indexing, rag, agents
- **Best for:** custom legal research and retrieval systems

---

#### [LangChain](https://github.com/langchain-ai/langchain)
> **Description:** LangChain is the largest open source framework in this list for building agentic and retrieval-heavy LLM applications. Its README is now broader than just chains: it supports agents, integrations, context-aware workflows, and many model backends. For lawyers, LangChain is best treated as infrastructure, not a legal product. It earns a place here because many legal assistants, contract tools, and firm search systems are built on it, and teams may want the ecosystem even when they avoid proprietary hosted platforms. **GitHub stats:** 122k stars, Python, MIT. **Last GitHub activity surfaced during research:** 2025-12-18.

- **GitHub:** [github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain)
- **Stars:** 122k ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2025-12-18
- **Category:** llm-framework, agents, rag
- **Best for:** programmable legal AI workflows

---

### Privacy, Redaction, and Annotation

#### [Presidio](https://github.com/microsoft/presidio)
> **Description:** Presidio is one of the clearest open source options for detecting, masking, redacting, and anonymizing sensitive data across text, images, and structured data. The README highlights configurable recognizers, multiple languages, image redaction, Docker and Kubernetes deployment, and integration with external models. That makes it directly relevant to lawyers handling client PII, privileged material, intake forms, or production sets that need pre-processing before AI use. **GitHub stats:** 6.5k stars, Python, MIT. **Last GitHub activity surfaced during research:** latest visible release on 2025-09-09.

- **GitHub:** [github.com/microsoft/presidio](https://github.com/microsoft/presidio)
- **Stars:** 6.5k ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2025-09-09 visible GitHub release activity
- **Category:** pii, redaction, privacy
- **Best for:** redacting sensitive client data before AI processing

---

#### [scrubadub](https://github.com/LeapBeyond/scrubadub)
> **Description:** scrubadub removes personally identifiable information from free text and supports detectors for names, email addresses, postal data, credit cards, dates of birth, phone numbers, tax numbers, and more. The README is refreshingly concrete about what it finds and how it can be extended with extra detector packages. For legal teams, it is a practical building block for lightweight de-identification, test data generation, or pre-processing text before indexing and model evaluation. **GitHub stats:** 420 stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** latest visible release on 2023-09-01.

- **GitHub:** [github.com/LeapBeyond/scrubadub](https://github.com/LeapBeyond/scrubadub)
- **Stars:** 420 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2023-09-01 visible GitHub release activity
- **Category:** pii, anonymization, text
- **Best for:** lightweight text de-identification

---

#### [doccano](https://github.com/doccano/doccano)
> **Description:** doccano is an open source annotation platform for text classification, sequence labeling, and seq2seq tasks. While not legal-specific, its collaborative annotation workflows are highly relevant for firms and legal AI teams that need to build clause datasets, issue tags, privilege labels, or review corpora. The README emphasizes speed to labeled data and straightforward project setup, which is exactly what many legal NLP initiatives need before models become useful. **GitHub stats:** 10.5k stars, Python, MIT. **Last GitHub activity surfaced during research:** 2025-06-16.

- **GitHub:** [github.com/doccano/doccano](https://github.com/doccano/doccano)
- **Stars:** 10.5k ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2025-06-16
- **Category:** annotation, labeling, datasets
- **Best for:** building legal review and training datasets

---

#### [scrubadub_spacy](https://github.com/LeapBeyond/scrubadub_spacy)
> **Description:** `scrubadub_spacy` extends scrubadub with spaCy-based detectors for names, dates, locations, and other entities. The README makes clear that it is an add-on package rather than a standalone suite, but that is often exactly what legal engineering teams need: a narrow component that upgrades redaction quality inside a larger pipeline. This category is a gap area overall, and small repos like this are still useful despite limited community size. **GitHub stats:** 41 stars, Python, Apache-2.0. **Last GitHub activity surfaced during research:** latest visible release on 2021-09-30.

- **GitHub:** [github.com/LeapBeyond/scrubadub_spacy](https://github.com/LeapBeyond/scrubadub_spacy)
- **Stars:** 41 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2021-09-30 visible GitHub release activity
- **Category:** pii, spacy, extension
- **Best for:** spaCy-enhanced de-identification

---

#### [scrubadub_address](https://github.com/LeapBeyond/scrubadub_address)
> **Description:** `scrubadub_address` is another focused extension package, this time aimed at removing postal addresses with `pyap` and `libpostal`. The README is short but concrete, and for legal workflows that handle client correspondence, intake documents, or generated examples, address-specific cleanup can matter disproportionately. This is a small repo and also evidence of a real market gap: there are still not many well-maintained open source legal-grade redaction packages on GitHub. **GitHub stats:** 1 star, Python, Apache-2.0. **Last GitHub activity surfaced during research:** latest visible release on 2021-10-04.

- **GitHub:** [github.com/LeapBeyond/scrubadub_address](https://github.com/LeapBeyond/scrubadub_address)
- **Stars:** 1 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2021-10-04 visible GitHub release activity
- **Category:** address-redaction, pii, extension
- **Best for:** address-specific anonymization

---

## FAQ

### What are the best open source AI tools for lawyers in 2026?
For legal-specific work, the strongest GitHub repos in this list are OpenContracts, Opennyai, LexNLP, LawGlance, and PAKTON. For the surrounding document pipeline, Docling, Marker, OCRmyPDF, Presidio, and Haystack are often more production-critical than a chat UI alone.

### Are there fully self-hosted AI tools for lawyers on GitHub?
Yes. OpenContracts, Onyx, AnythingLLM, DocuSeal, Documenso, OpenSign, Haystack, and many OCR/document parsing repos can be self-hosted. Review each project license carefully before firm-wide deployment.

### What open source tools help lawyers analyze contracts?
OpenContracts, LexNLP, ContextGem, PAKTON, Marker, and Docling are the most relevant repos in this list for contract review, extraction, clause analysis, and long-agreement question answering.

### What open source AI tools help lawyers search scanned PDFs and exhibits?
OCRmyPDF, Tesseract, PaddleOCR, Surya, Layout Parser, Marker, and Docling are the core open source GitHub options for making scanned legal documents searchable and AI-ready.

### Which GitHub repos are best for redaction and privacy in legal AI workflows?
Presidio is the strongest general option here. scrubadub and its extensions are smaller but useful. This is still a real open source gap compared with OCR and RAG tooling.

### Are there enough true open source legal AI repos yet?
Not really. There are enough repos to build a strong stack, but legal-specific open source remains much thinner than adjacent categories like OCR, document conversion, and RAG orchestration. That is why some categories here rely on legal-adjacent infrastructure rather than lawyer-only products.

### What should I avoid when choosing open source AI tools for lawyers?
Avoid repos without clear licenses, repos that depend on closed hosted services for core functionality, and repos that cannot export structured outputs. Also avoid assuming a generic chat app is sufficient if your real bottleneck is OCR, parsing, or redaction quality.

## GitHub Search Queries Used

These are the `gh` search patterns used to broaden research after the initial “lawyer” keyword set returned very little:

```bash
gh search repos "legal ai contract review" --match name,description,readme --limit 20
gh search repos "legal nlp" --match name,description,readme --limit 20
gh search repos "legaltech document signing" --match name,description,readme --limit 20
gh search repos "ocr pdf parser rag" --match name,description,readme --limit 20
gh search repos "self-hosted rag documents" --match name,description,readme --limit 20
gh search repos "pii redaction anonymization" --match name,description,readme --limit 20
gh search repos "contract analysis llm github" --match name,description,readme --limit 20
gh search repos "document intelligence markdown pdf" --match name,description,readme --limit 20
gh search repos "legal judgment summarization" --match name,description,readme --limit 20
gh search repos "legal named entity recognition" --match name,description,readme --limit 20
```

## Contributing

Contributions are welcome, but every submission must include a public GitHub repository URL and must not be a proprietary SaaS product.

Submission checklist:
- The tool must have a `github.com` repository URL.
- The repository must be public.
- The project must have an identifiable license on GitHub.
- The tool must be meaningfully useful to lawyers, legal ops, legal research, contracts, redaction, OCR, review, or adjacent legal document workflows.
- Include stars, language, license, and last visible GitHub activity date.
- If the repo is only indirectly relevant to lawyers, explain the exact legal use case.

For full contribution details, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT License. See [LICENSE](./LICENSE).
