<div align="center">
<img src="https://example.com/ezrag-header-image.png" alt="EzRAG - Modular RAG Framework" width="700"/>
<br>
<h1>EzRAG 🧩</h1>
<p><b>Modular, pluggable building blocks for Retrieval-Augmented Generation pipelines.</b></p>
<br>
</div>

<div align="center">
<img src="https://img.shields.io/github/stars/ez-rag/EzRag?style=for-the-badge&color=blueviolet" alt="GitHub Stars">
<img src="https://img.shields.io/github/forks/ez-rag/EzRag?style=for-the-badge&color=blue" alt="GitHub Forks">
<img src="https://img.shields.io/github/contributors/ez-rag/EzRag?style=for-the-badge" alt="GitHub Contributors">
<img src="https://img.shields.io/github/license/ez-rag/EzRag?style=for-the-badge" alt="GitHub License">
</div>

EzRAG is an open-source framework designed to make building RAG systems easy, modular, and production-ready. Instead of reinventing the wheel for every project, EzRAG provides standard interfaces and interchangeable components that can be assembled like LEGO blocks, allowing developers to focus on the unique challenges of their specific use case.

🚀 Why EzRAG?
Modular: Swap any component with a simple configuration change—from your vector database and embedding model to your retrieval and generation strategies.

Universal: Our standardized interfaces ensure EzRAG works seamlessly across different data sources, LLMs, and cloud providers.

Production-Ready: Go from prototype to production with built-in APIs, robust observability hooks, and cloud-native deployment templates.

Community-Driven: Designed from the ground up to evolve with the community's needs and contributions, making it a truly collaborative project.

🧩 Core Modules (Planned)
EzRAG is built around a set of interoperable modules that handle each stage of the RAG pipeline.

Ingestion → Connectors for common data sources like S3, Notion, ArXiv, and more.

Processing → Advanced chunking strategies, metadata extraction, and document cleaning.

Embeddings & Storage → Plug-in support for models like OpenAI, Cohere, and HuggingFace, with backends like Chroma, Pinecone, and Weaviate.

Retrieval → Implement and switch between naive, hybrid, graph-based, and reranking strategies.

Generation → Flexible prompt builders and seamless integration with various LLM APIs (GPT, Claude, Llama, etc.).

Orchestration → A powerful engine for multi-agent workflows and sub-query decomposition.

Observability → Native support for logging, tracing, and evaluation metrics to ensure system reliability.

📦 Getting Started
🚧 EzRAG is in early development. Expect rapid changes as we build out the core functionality.

Clone the repo:

Bash

git clone https://github.com/ez-rag/EzRag.git
cd EzRag
Explore the modules: Dive into the src/ directory to see the code for each component.

🛠 Roadmap
Our goal is to build a robust, comprehensive framework. Here's a glimpse of what's coming next:

Phase 1: Minimal Viable Product

[ ] Ingestion module (S3, Notion, ArXiv API)

[ ] Basic retrieval (Chroma, Pinecone)

[ ] Minimal FastAPI query endpoint

[ ] Observability hooks (logging + traces)

[ ] Evaluation suite (faithfulness, relevance)

Phase 2: Advanced Features

[ ] Hybrid search and reranking integration

[ ] Orchestration module for sub-querying

[ ] Multi-agent architecture support

🤝 Contributing
We welcome all contributions! Whether you're a seasoned developer, a RAG enthusiast, or a first-time contributor, your ideas and code are valuable. 🎉

Open an issue to discuss new features or report bugs.

Fork the repo, make your changes, and open a pull request.

Check out our upcoming CONTRIBUTING.md for detailed guidelines.

📜 License
EzRAG is licensed under the Apache 2.0 License. See the LICENSE file for more details.

🌟 Stay Connected
GitHub Discussions → for feature requests and technical brainstorming.

(Coming soon) Discord/Slack for community chat and real-time support.

Tags / Topics

rag · llm · retrieval-augmented-generation · nlp · ai · machine-learning · vector-search · langchain-alternative · open-source · modular-architecture
