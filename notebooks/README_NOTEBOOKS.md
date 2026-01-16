# Docling Jupyter Notebooks Collection

This directory contains comprehensive Jupyter notebooks demonstrating all features of the Docling document processing library.

## 📚 Available Notebooks

### Core Document Processing (5 notebooks)

1. **[minimal.ipynb](minimal.ipynb)** - Getting Started
   - Basic document conversion
   - Simple markdown export
   - Perfect for beginners

2. **[custom_convert.ipynb](custom_convert.ipynb)** - Advanced Configuration
   - OCR configuration
   - Table structure detection
   - Accelerator options (CPU/GPU)
   - Multiple export formats

3. **[batch_convert.ipynb](batch_convert.ipynb)** - Batch Processing
   - Converting multiple documents
   - Error handling
   - Performance tracking
   - Image embedding options

4. **[export_tables.ipynb](export_tables.ipynb)** - Table Extraction
   - Extract tables to pandas DataFrames
   - Export to CSV and HTML
   - Table analysis and visualization

5. **[export_figures.ipynb](export_figures.ipynb)** - Figure Extraction
   - Extract page images
   - Extract table and picture images
   - Configurable resolution
   - Image embedding modes

### Advanced Document Processing (4 notebooks)

6. **[full_page_ocr.ipynb](full_page_ocr.ipynb)** - OCR Processing
   - Multiple OCR backends (Tesseract, EasyOCR, RapidOCR)
   - Language configuration
   - Performance comparison

7. **[minimal_vlm_pipeline.ipynb](minimal_vlm_pipeline.ipynb)** - Vision Language Models
   - GraniteDocling model
   - MLX acceleration (macOS)
   - Advanced document understanding

8. **[gpu_standard_pipeline.ipynb](gpu_standard_pipeline.ipynb)** - GPU Acceleration
   - CUDA/GPU processing
   - Batch size configuration
   - Performance benchmarking

9. **[export_multimodal.ipynb](export_multimodal.ipynb)** - Multimodal Export
   - Page-level multimodal data
   - Parquet format export
   - Images, text, and metadata

### Chunking & Serialization (3 notebooks)

10. **[hybrid_chunking.ipynb](hybrid_chunking.ipynb)** - Smart Chunking
    - Tokenization-aware chunking
    - HuggingFace tokenizer integration
    - Embedding model alignment
    - Contextual chunks

11. **[serialization.ipynb](serialization.ipynb)** - Output Control
    - HTML and Markdown serializers
    - Custom serialization strategies
    - Table and picture formatting
    - Annotation handling

12. **[run_with_formats.ipynb](run_with_formats.ipynb)** - Multiple Formats
    - PDF, DOCX, PPTX, HTML, Markdown
    - Format-specific pipelines
    - Multi-format batch processing

### Information Extraction & RAG (3 notebooks)

13. **[extraction.ipynb](extraction.ipynb)** - Structured Extraction
    - Schema-based extraction
    - Pydantic model templates
    - Data validation
    - Invoice/form processing

14. **[rag_langchain.ipynb](rag_langchain.ipynb)** - RAG with LangChain
    - Document loading with DoclingLoader
    - Vector embeddings (HuggingFace)
    - Vector storage (Milvus)
    - Question answering with citations

15. **[rag_llamaindex.ipynb](rag_llamaindex.ipynb)** - RAG with LlamaIndex
    - DoclingReader integration
    - Multiple export modes (Markdown/JSON)
    - SimpleDirectoryReader support
    - Query engine setup

### Specialized Processing (1 notebook)

16. **[markdown_processing.ipynb](markdown_processing.ipynb)** - Markdown Files
    - Process markdown documents
    - Export to multiple formats
    - Structure preservation

## 🚀 Quick Start

1. **Installation**:
   ```bash
   pip install docling docling-core
   ```

2. **Start with**: [minimal.ipynb](minimal.ipynb)

3. **Explore by use case**:
   - **Extract data from PDFs**: → [extraction.ipynb](extraction.ipynb)
   - **Build RAG systems**: → [rag_langchain.ipynb](rag_langchain.ipynb) or [rag_llamaindex.ipynb](rag_llamaindex.ipynb)
   - **Process tables**: → [export_tables.ipynb](export_tables.ipynb)
   - **Handle multiple formats**: → [run_with_formats.ipynb](run_with_formats.ipynb)
   - **GPU acceleration**: → [gpu_standard_pipeline.ipynb](gpu_standard_pipeline.ipynb)

## 📖 Learning Path

### Beginner
1. [minimal.ipynb](minimal.ipynb) - Understand basics
2. [export_tables.ipynb](export_tables.ipynb) - Extract structured data
3. [custom_convert.ipynb](custom_convert.ipynb) - Configure options

### Intermediate
1. [hybrid_chunking.ipynb](hybrid_chunking.ipynb) - Prepare for RAG
2. [extraction.ipynb](extraction.ipynb) - Structured information extraction
3. [serialization.ipynb](serialization.ipynb) - Control output formats

### Advanced
1. [rag_langchain.ipynb](rag_langchain.ipynb) or [rag_llamaindex.ipynb](rag_llamaindex.ipynb) - Build RAG systems
2. [minimal_vlm_pipeline.ipynb](minimal_vlm_pipeline.ipynb) - Vision-language models
3. [gpu_standard_pipeline.ipynb](gpu_standard_pipeline.ipynb) - Performance optimization

## 🎯 Use Case Index

### Data Extraction
- Tables: [export_tables.ipynb](export_tables.ipynb)
- Images: [export_figures.ipynb](export_figures.ipynb)
- Structured data: [extraction.ipynb](extraction.ipynb)

### RAG & Search
- LangChain integration: [rag_langchain.ipynb](rag_langchain.ipynb)
- LlamaIndex integration: [rag_llamaindex.ipynb](rag_llamaindex.ipynb)
- Chunking strategies: [hybrid_chunking.ipynb](hybrid_chunking.ipynb)

### Format Conversion
- Multiple formats: [run_with_formats.ipynb](run_with_formats.ipynb)
- Markdown: [markdown_processing.ipynb](markdown_processing.ipynb)
- Custom output: [serialization.ipynb](serialization.ipynb)

### OCR & Vision
- OCR engines: [full_page_ocr.ipynb](full_page_ocr.ipynb)
- Vision-language models: [minimal_vlm_pipeline.ipynb](minimal_vlm_pipeline.ipynb)

### Performance
- GPU acceleration: [gpu_standard_pipeline.ipynb](gpu_standard_pipeline.ipynb)
- Batch processing: [batch_convert.ipynb](batch_convert.ipynb)

## 💡 Tips

- Each notebook is self-contained and can run independently
- Most notebooks work with the default installation
- Some notebooks require additional dependencies (noted at the top)
- Notebooks include detailed explanations and best practices

## 📝 Common Patterns

### Basic Conversion
```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")
markdown = result.document.export_to_markdown()
```

### With Custom Options
```python
from docling.datamodel.pipeline_options import PdfPipelineOptions

pipeline_options = PdfPipelineOptions()
pipeline_options.do_ocr = True
pipeline_options.do_table_structure = True
```

### Batch Processing
```python
results = converter.convert_all(file_paths)
for result in results:
    # Process each result
```

## 🔗 Resources

- [Docling Documentation](https://github.com/docling-project/docling)
- [Docling Core](https://github.com/docling-project/docling-core)
- [Examples Repository](https://github.com/docling-project/docling/tree/main/docs/examples)

## 🤝 Contributing

These notebooks are converted from the official Docling examples repository. For updates or issues, please refer to the [original repository](https://github.com/docling-project/docling).

---

**Last Updated**: 2026-01-16
**Total Notebooks**: 16
**Coverage**: Core features, advanced processing, RAG integration (LangChain & LlamaIndex), OCR, chunking, serialization, extraction
