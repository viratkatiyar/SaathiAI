# Saathi AI — High-Performance Vector Database Engine

**Developed by Virat Katiyar**  
A high-performance **Vector Database** engine implemented in C++, featuring a modern web interface for real-time visualization and RAG (Retrieval-Augmented Generation) capabilities.

---

## Technical Features

| Feature | Implementation Details |
|---|---|
| **Optimized Algorithms** | HNSW (Hierarchical Navigable Small World), KD-Tree, and Parallel Brute Force. |
| **Distance Metrics** | Full support for Cosine Similarity, Euclidean, and Manhattan distances. |
| **Semantic Interface** | Real-time 2D PCA projection for visualizing high-dimensional semantic clusters. |
| **RAG Pipeline** | Integrated document workflow powered by local LLMs via Ollama. |
| **High Performance** | C++17 core design for O(log N) search complexity in massive datasets. |

---

## Core Infrastructure

The engine is designed for low-latency semantic search using a multilayer graph structure (HNSW). By balancing graph density across hierarchical layers, it achieves production-grade retrieval speeds even on standard hardware.

```mermaid
graph TD
    A[Raw Text Data] --> B[Ollama: nomic-embed-text]
    B --> C[Vector Embedding: 768D]
    C --> D[Saathi AI Engine]
    D --> E[Multilayer HNSW Index]
    E --> F[Semantic Search / RAG]
```

---

## Deployment Guide

### Prerequisites
- **C++ Compiler**: GCC 9+ (via MSYS2 on Windows, or direct on Unix)
- **Local AI Service**: [Ollama](https://ollama.com)
- **Models**:
  ```bash
  ollama pull nomic-embed-text
  ollama pull llama3.2
  ```

### Build & Run
1. **Clone the project**:
   ```bash
   git clone https://github.com/viratkatiyar/SaathiAI.git
   cd SaathiAI
   ```

2. **Compile the server**:
   ```bash
   g++ -std=c++17 -O3 main.cpp -o engine
   ```

3. **Initialize the engine**:
   ```bash
   ./engine
   ```

4. **Access the interface**:
   Open `http://localhost:8080` in your browser.

---

## System Architecture

- `main.cpp`: Core C++ implementation of indexing algorithms and REST API.
- `httplib.h`: Lightweight HTTP header for C++ server communication.
- `index.html`: Responsive frontend for data visualization and query execution.

---

## Author
**Virat Katiyar**  
[GitHub Profile](https://github.com/viratkatiyar)
