# mt-rag-embeddings

This repository contains precomputed embeddings for the data sets in the [MTRAG multi-turn RAG benchmark](https://github.com/IBM/mt-rag-benchmark).

The documents in each data set are split on sentence boundaries into chunks appropriate to the target embedding.

Data is stored in Parquet files with the schema `id, url, title, begin, end, text, embedding`.

## Models

| Directory | Model | Dimensions | Similarity |
|---|---|---|---|
| `multi-qa-mpnet-base-dot-v1` | [sentence-transformers/multi-qa-mpnet-base-dot-v1](https://huggingface.co/sentence-transformers/multi-qa-mpnet-base-dot-v1) | 768 | dot product |
| `granite-embedding-english-r2` | [ibm-granite/granite-embedding-english-r2](https://huggingface.co/ibm-granite/granite-embedding-english-r2) (revision `47ea694`) | 768 | cosine |

### granite-embedding-english-r2

The passages, file layout and every column except `embedding` are the same as in
`multi-qa-mpnet-base-dot-v1`. The embeddings use CLS pooling, as in the model's
`modules.json`, and are L2 normalized. Encode queries the same way.
