# Docling Notebooks

A comprehensive collection of Jupyter notebooks demonstrating the capabilities of [Docling](https://github.com/docling-project/docling), a powerful document processing library for extracting content from PDFs, DOCX, PPTX, HTML, and markdown files.

## Overview

This repository contains ready-to-run notebooks covering everything from basic document conversion to advanced RAG (Retrieval-Augmented Generation) implementations with LangChain and LlamaIndex.

## Features

- **Document Conversion**: PDF, DOCX, PPTX, HTML, Markdown
- **Data Extraction**: Tables, images, structured data
- **OCR Support**: Multiple OCR backends (Tesseract, EasyOCR, RapidOCR)
- **RAG Integration**: LangChain and LlamaIndex examples
- **Advanced Processing**: Vision-language models, GPU acceleration
- **Chunking Strategies**: Tokenization-aware hybrid chunking
- **Multiple Export Formats**: Markdown, HTML, JSON, Parquet

## Quick Start

### Installation

```bash
pip install docling docling-core
```

### First Steps

1. Start with [minimal.ipynb](notebooks/minimal.ipynb) for basic conversion
2. Explore [notebooks/README_NOTEBOOKS.md](notebooks/README_NOTEBOOKS.md) for complete guide

### Common Use Cases

| Use Case | Notebook |
|----------|----------|
| Extract tables from PDFs | [export_tables.ipynb](notebooks/export_tables.ipynb) |
| Build RAG with LangChain | [rag_langchain.ipynb](notebooks/rag_langchain.ipynb) |
| Build RAG with LlamaIndex | [rag_llamaindex.ipynb](notebooks/rag_llamaindex.ipynb) |
| Process multiple formats | [run_with_formats.ipynb](notebooks/run_with_formats.ipynb) |
| OCR processing | [full_page_ocr.ipynb](notebooks/full_page_ocr.ipynb) |
| GPU acceleration | [gpu_standard_pipeline.ipynb](notebooks/gpu_standard_pipeline.ipynb) |

## Repository Structure

```
docling_notebook/
├── notebooks/          # 20+ Jupyter notebooks
│   ├── README_NOTEBOOKS.md  # Detailed notebook guide
│   ├── minimal.ipynb        # Getting started
│   ├── rag_langchain.ipynb  # RAG with LangChain
│   ├── rag_llamaindex.ipynb # RAG with LlamaIndex
│   └── ...
└── data/              # Sample documents for testing
```

## Notebook Categories

### Core Processing (5 notebooks)
- Basic conversion, batch processing, custom configuration
- Table and figure extraction

### Advanced Processing (4 notebooks)
- OCR, Vision-language models, GPU acceleration
- Multimodal export

### Chunking & Serialization (3 notebooks)
- Smart chunking strategies
- Custom output formats

### RAG & Extraction (3 notebooks)
- LangChain integration
- LlamaIndex integration
- Structured data extraction

### Specialized (5 notebooks)
- Markdown processing, picture descriptions
- Advanced chunking and serialization

## Documentation

For detailed information about each notebook, see [notebooks/README_NOTEBOOKS.md](notebooks/README_NOTEBOOKS.md)

## Resources

- [Docling GitHub](https://github.com/docling-project/docling)
- [Docling Documentation](https://docling.readthedocs.io/)
- [Docling Core](https://github.com/docling-project/docling-core)

## License

These notebooks are adapted from the official Docling examples repository.

## Contributing

This repository contains notebooks converted from the official Docling examples. For issues or contributions related to Docling itself, please visit the [official Docling repository](https://github.com/docling-project/docling).
