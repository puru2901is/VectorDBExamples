# Qdrant Hybrid Search Example

A working implementation of advanced hybrid search in Qdrant combining three types of embeddings:
- **Dense Embeddings** (semantic search) using `all-MiniLM-L6-v2`
- **Sparse Embeddings** (keyword search) using BM25 (`Qdrant/bm25`)
- **Late Interaction Embeddings** (reranking) using ColBERT (`colbertv2.0`)

This example demonstrates the two-stage hybrid search approach described in the [Qdrant documentation](https://qdrant.tech/documentation/advanced-tutorials/reranking-hybrid-search/).

## Architecture

### Indexing Stage
1. Convert documents to dense embeddings (captures semantic meaning)
2. Generate sparse embeddings using BM25 (keyword-based matching)
3. Create late interaction embeddings using ColBERT (for precise reranking)
4. Store all embeddings in Qdrant vector database

### Retrieval Stage
1. Convert user query into all three embedding types
2. Execute hybrid search using prefetch:
   - Retrieve top 20 results from dense search
   - Retrieve top 20 results from sparse search
3. Rerank combined results using ColBERT embeddings
4. Return top 10 most relevant documents

## Features

- ✅ Connects to Qdrant Cloud using credentials from `.env`
- ✅ Creates collection with multi-vector configuration
- ✅ Indexes 10 sample machine learning documents
- ✅ Demonstrates three example queries showing different search scenarios
- ✅ Batched uploading to handle large ColBERT embeddings
- ✅ Increased timeout for cloud operations

## Requirements

```
fastembed
qdrant-client
python-dotenv
```

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure Qdrant credentials:**
   
   Create a `.env` file with your Qdrant Cloud credentials:
   ```env
   QDRANT_URL=https://your-cluster.aws.cloud.qdrant.io:6333
   QDRANT_API_KEY=your-api-key-here
   ```

3. **Run the demo:**
   ```bash
   python hybrid_search.py
   ```

## Project Structure

```
.
├── .env                    # Qdrant Cloud credentials (not in git)
├── requirements.txt        # Python dependencies
├── example_documents.py    # Sample ML documents and queries
├── hybrid_search.py        # Main implementation
└── README.md              # This file
```

## How It Works

### Collection Configuration

The `demo-hybrid-search` collection uses:
- **Dense vectors**: COSINE distance, standard HNSW indexing
- **Sparse vectors**: BM25 with IDF modifier
- **ColBERT vectors**: Multi-vector with MAX_SIM comparator, HNSW disabled (m=0)

### Example Queries

The demo runs three queries showcasing different search benefits:

1. **Semantic Query**: "How to prevent models from memorizing training data?"
   - Best match: Document about overfitting (no exact keyword match needed)

2. **Keyword Query**: "gradient descent optimization"
   - Best match: Document with exact keywords about gradient descent

3. **Hybrid Query**: "preprocessing data for neural networks"
   - Benefits from both semantic understanding and keyword matching

## Performance Notes

- **Dense embeddings**: Fast semantic search, ~384 dimensions
- **Sparse embeddings**: Fast keyword matching, variable dimensions
- **ColBERT embeddings**: High-quality reranking, ~128 vectors × 128 dimensions per document
- **Batch size**: 3 documents per upload to handle large ColBERT embeddings
- **Timeout**: 300 seconds for cloud operations

## Example Output

```
Query: How to prevent models from memorizing training data?

Rank 1 (Score: 20.5218)
  Overfitting occurs when a model learns the training data too well...

Rank 2 (Score: 18.5169)
  Data preprocessing steps are essential before training...

Rank 3 (Score: 14.9051)
  Transfer learning leverages pre-trained models...
```

## Key Advantages of Hybrid Search

1. **Better Recall**: Combines semantic and keyword matching
2. **Higher Precision**: ColBERT reranking refines results
3. **Robust to Query Types**: Works well for both semantic and keyword queries
4. **Balanced Performance**: Prefetch handles heavy lifting, reranking on smaller set

## Resources

- [Qdrant Hybrid Search Documentation](https://qdrant.tech/documentation/advanced-tutorials/reranking-hybrid-search/)
- [FastEmbed Library](https://github.com/qdrant/fastembed)
- [Qdrant Python Client](https://github.com/qdrant/qdrant-client)

## License

MIT
