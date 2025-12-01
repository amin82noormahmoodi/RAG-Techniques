## Semantic Chunking with OpenAI Embeddings

### Introduction

In Retrieval-Augmented Generation (RAG) systems and other LLM-based pipelines that depend on information retrieval, one critical design question is:

**How should we split raw text into meaningful, coherent chunks?**

Traditional chunking methods typically rely on:

- Fixed-length chunking (split by character or token count)
- Sliding-window chunking
- Recursive splitting

While these approaches are simple to implement, they share a major limitation:

**They ignore semantic meaning.**

This can lead to several issues:

- Sentences are cut in the middle of a concept.
- Unrelated ideas fall into the same chunk.
- Related sentences get separated across different chunks.
- Embeddings become lower quality.
- Retrieval returns suboptimal or irrelevant chunks.
- The LLM receives noisy, off-topic context.

All of this reduces the accuracy and reliability of a RAG workflow.

### What Is Semantic Chunking?

Semantic Chunking is a modern approach popularized and refined by Greg Kamradt.

The core idea is simple:

**Instead of splitting by length, split wherever a semantic shift occurs.**

High-level process:

1. Split the text into sentences (or minimal semantic units).
2. Generate embeddings for each sentence.
3. Compute semantic similarity (e.g., cosine similarity) between consecutive sentences.
4. Identify **semantic drop-offs** where similarity suddenly decreases.
5. Insert chunk boundaries exactly at those points.

These moments of sudden change are often called:

- Semantic similarity drop-offs, or
- Semantic breaks

The result is a set of chunks that are coherent, topically consistent, and well-suited for LLM consumption.

### Smoothing with Savitzky–Golay Filtering

In practice, raw similarity scores between consecutive sentences can be noisy due to small wording variations, local digressions, or modeling artifacts.  
To address this, `SemanticChunker` in `chonkie` can optionally apply a **Savitzky–Golay filter** to the sequence of similarity (or difference) scores.

Conceptually, this filter:

- Fits a low-degree polynomial over a sliding window of points.
- Produces a smoothed version of the similarity curve.
- Reduces random noise while preserving the overall shape and major transitions.

The effect is a more stable, denoised similarity signal that:

- Makes genuine semantic shifts stand out more clearly.
- Reduces false positives from small, local fluctuations.
- Leads to more reliable boundary detection and more coherent semantic chunks.

### Breakpoint Strategies (Greg Kamradt)

After computing the difference between embeddings for consecutive sentences, we define:

\[
\text{difference}[i] = 1 - \cos(\text{sentence}_i, \text{sentence}_{i+1})
\]

Example differences:

```text
[0.03, 0.04, 0.02, 0.38, 0.41, 0.05]
```

The spikes (0.38, 0.41) indicate clear topic changes.

Greg proposes three statistical methods for identifying these breakpoints.

#### 1) Percentile Breakpoint

Split whenever the difference is above the Xth percentile of all differences.

Example:

- 90th percentile ≈ 0.40  
- differences > 0.40 → breakpoint

**Pros:**

- Easy to tune.
- Works well on long or heterogeneous text.

#### 2) Standard Deviation Breakpoint

Split if:

\[
\text{difference} > \text{mean} + (k \times \text{standard deviation})
\]

Example:

- mean ≈ 0.15  
- std ≈ 0.16  
- threshold ≈ 0.31  

Breaks at:

- 0.38 → break  
- 0.41 → break  

**Pros:**

- Captures unusually large semantic jumps.
- Adapts to the distribution of differences.

#### 3) Interquartile Range (IQR) Breakpoint

Split if:

\[
\text{difference} > Q3 + (k \times \text{IQR})
\]

where:

- \(\text{IQR} = Q3 - Q1\)

**Pros:**

- Very robust to noise.
- Works well on text with skewed or uneven distributions.

### Why Semantic Chunking Works Better

Semantic Chunking typically provides:

- **Coherent, topic-focused chunks**
- **Higher-quality embeddings**
- **More accurate similarity search**
- **Less noise for the LLM**
- **More efficient use of the context window**

In practice, this improves the precision of chunk retrieval and significantly enhances the quality and reliability of generated answers.

### Implementation Examples

#### Using `chonkie` with OpenAI Embeddings

```python
from chonkie import SemanticChunker
from chonkie.embeddings import OpenAIEmbeddings

openai_embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

chunker = SemanticChunker(
    embedding_model=openai_embeddings,
    threshold=0.7,               # Adjust semantic similarity threshold
    chunk_size=1024,
    min_sentences_per_chunk=2,
)
```

#### Using LangChain Experimental Semantic Chunker

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

openai_embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

semantic_chunker = SemanticChunker(
    openai_embeddings,
    breakpoint_threshold_type="percentile",  # options: percentile | standard_deviation | interquartile
    breakpoint_threshold_amount=90,
)
```

### Notebook

A complete implementation, along with experimentation and visualization, is available in the `semantic_chunking.ipynb` notebook included in this folder.

### Summary

| Method                  | Strength                        | Weakness                              |
|-------------------------|---------------------------------|----------------------------------------|
| Fixed-length chunking   | Simple, deterministic           | Ignores meaning, lower accuracy        |
| Semantic chunking       | Topic-coherent chunks           | Requires an embedding model            |
| Percentile breakpoint   | Tunable sensitivity             | Requires a good percentile choice      |
| StdDev breakpoint       | Good for large topic jumps      | Sensitive when variance is very low    |
| IQR breakpoint          | Robust to noise and outliers    | May be too strict on skewed data       |

Semantic Chunking transforms a basic RAG system into a meaning-aware, context-consistent, and higher-performance retrieval system.


