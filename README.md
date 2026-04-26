# RAG with LLM Architecture: Embeddings and Semantic Search

This repository demonstrates how to build a Retrieval-Augmented Generation (RAG) system using Large Language Models (LLMs), embeddings, and semantic search. The primary focus is on combining powerful language model capabilities with contextual retrieval for more accurate and informative outputs.

## Features

- **Retrieval-Augmented Generation (RAG)**: Leverages a combination of LLMs and knowledge retrieval to generate more grounded and factual responses.
- **Embeddings**: Uses vector representations of documents and queries to enable effective semantic search.
- **Semantic Search**: Finds relevant context passages using embedding similarity for each query.
- **Jupyter Notebook Demos**: The core logic and workflows are demonstrated within interactive Jupyter Notebooks.

## Repository Structure

- **Jupyter Notebook (`.ipynb`) files**: Notebooks showcasing examples, workflows, or experiments with RAG and LLM integration.
- **Python modules/scripts**: Utility scripts and functions supporting the core workflows (vectorization, model inference, etc.).

## Getting Started

### Prerequisites

- Python 3.8 or newer
- Recommended: [JupyterLab](https://jupyter.org/) or [Jupyter Notebook](https://jupyter.org/)

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/lorrainepepe/rag-llm-langchain.git
   cd rag-llm-langchain
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Usage

Open a Jupyter Notebook to explore the demos:

```bash
jupyter notebook
# or
jupyter lab
```

Follow the notebooks provided in the repository to understand:
- How documents are embedded
- How queries are processed and retrieved
- How the RAG pipeline uses semantic search with an LLM to produce responses

## Example Workflow

1. **Document Ingestion**: Load and preprocess source documents.
2. **Embedding Creation**: Generate vector representations for the documents.
3. **Query Processing**: Embed user queries and compare to document embeddings.
4. **Context Retrieval**: Fetch the top relevant context snippets.
5. **Generation**: Use the LLM to answer based on retrieved contexts.

## References

- [Retrieval-Augmented Generation (RAG) Paper](https://arxiv.org/abs/2005.11401)
- [LangChain Documentation](https://python.langchain.com/)

## Contributing

Contributions are welcome! Please open issues or pull requests to suggest improvements, report bugs, or add new features.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
