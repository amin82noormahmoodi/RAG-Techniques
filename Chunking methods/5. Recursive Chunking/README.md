## Recursive Chunking

![Recursive Chunking](recursive_chunking.webp)

### How it works

Recursive chunking breaks down text progressively into smaller chunks using hierarchical delimiters such as:

- Document-level sections (e.g., chapters, main headings)
- Subsections and subheadings
- Paragraphs
- Sentences

The general process is:

1. **Start from the highest-level structure** (e.g., chapter or top-level heading).
2. **Check size constraints** (tokens/characters) for the current block.
3. **If the block is too large**, split it at the next lower structural level (e.g., from section → subsection, or subsection → paragraphs).
4. **Repeat recursively** until each chunk falls within the desired maximum size, optionally splitting paragraphs into sentences as a last resort.
5. **Attach metadata** (e.g., section titles, heading path, order in document) to each chunk to preserve its position in the hierarchy.

This approach respects the original document structure while still enforcing practical size limits for embedding and retrieval.

### Best for

- **Large, hierarchically structured documents**, such as:
  - Books and manuals
  - Long technical reports
  - Whitepapers and research papers
  - Documentation sites or knowledge bases

### Advantages

- **Hierarchical context**: Maintains the document’s structural relationships (chapter → section → subsection → paragraph → sentence).
- **Better coherence**: Chunks naturally align with semantic and structural boundaries, improving readability and retrieval quality.
- **Scalability**: Well-suited for very large texts, because it can keep splitting only where needed while preserving high-level grouping.

### Challenges

- **Complex implementation**: Requires parsing and handling multiple levels of text structure (e.g., headings, subheadings, lists, paragraphs, sentences).
- **Potential context loss**: The smallest chunks (e.g., single sentences) may still lose broader context if they are separated too aggressively.
- **Format dependence**: Works best when the source has clear structural markers (e.g., HTML tags, Markdown headings, DOCX styles).

### Implementation tips

- **Leverage document structure**:
  - Use formats like HTML, Markdown, or DOCX to extract headings, subheadings, and paragraphs.
  - Define an explicit hierarchy (e.g., `h1 > h2 > h3 > paragraph > sentence`) and traverse it top-down.
- **Define clear size constraints**:
  - Set a maximum chunk size (in tokens or characters) and a preferred minimum size for useful context.
  - Only descend to a lower level (e.g., from paragraph to sentence) if the current block still exceeds the limit.
- **Preserve rich metadata**:
  - Store each chunk’s position in the hierarchy (e.g., chapter title, section path, index in document).
  - Include references like document ID, heading text, and local index to reconstruct context during retrieval and display.
- **Combine structure with other strategies when needed**:
  - For very long paragraphs, consider secondary strategies (e.g., sentence-based or semantic chunking) inside the paragraph.
  - For documents with weak structure, fall back gracefully to simpler methods (e.g., paragraph-based or sliding-window chunking).


