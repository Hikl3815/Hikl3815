![Jinlin Li · LLM applications and backend engineering](https://raw.githubusercontent.com/Hikl3815/Hikl3815/main/header.svg)

**English** · [简体中文](https://github.com/Hikl3815/Hikl3815/blob/main/README.zh-CN.md)　 /　 Graduate student · Class of 2029

I study molecular machine learning and am learning to build LLM applications with Python and Java. Reading research papers sparked a question for me. When an assistant cites a paper, does the passage actually support its answer?

### Local AI applications

| Project | What to explore |
| --- | --- |
| [KnowledgeHub](https://github.com/Hikl3815/knowledgehub) · Python | Retrieve bilingual notes with BM25 and trace each quote back to its paragraph. |
| [LLM Gateway](https://github.com/Hikl3815/llm-gateway) · Java 21 | Limit concurrent requests, handle timeouts and inspect local inference metrics. |
| [LLM Eval](https://github.com/Hikl3815/llm-eval) · Python | Compare generated claims and sentence selection on the same ten questions. |
| [ResearchAgent](https://github.com/Hikl3815/research-agent) · Python | Compare reading notes and validate selected lines within a fixed call budget. |

### When a quotation is accurate but the answer is wrong

Asked for a cache price, a small local Qwen model selected “Invalidate entries after updating the index.” The quote was exact. The notes never gave a price. This example shows why the [evaluation](https://github.com/Hikl3815/llm-eval#results) tracks retrieval and abstention separately.

[Inspect the ten cases](https://github.com/Hikl3815/llm-eval/blob/main/reports/extract.json) · [Run locally](https://github.com/Hikl3815/llm-eval#reproduce) · [View the comparison table](https://github.com/Hikl3815/research-agent/blob/main/comparison.md)

These are learning projects. AI generated the initial code and ran the checks on public examples. The results describe a small development set.
