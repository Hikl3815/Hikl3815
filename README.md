![Jinlin Li · LLM applications and backend engineering](https://raw.githubusercontent.com/Hikl3815/Hikl3815/main/header.svg)

**English** · [简体中文](https://github.com/Hikl3815/Hikl3815/blob/main/README.zh-CN.md)　 /　 Graduate student · Class of 2029

I study molecular machine learning and am learning to build LLM applications with Python and Java. Reading research papers sparked a question for me. When an assistant cites a paper, does the passage actually support its answer?

### [KnowledgeHub](https://github.com/Hikl3815/knowledgehub) · Local document search

A Python service retrieves paragraphs from bilingual notes. A Java client fetches the results, and a citation checker verifies exact quotes against their sources. The AI-generated starter includes an [optional local model adapter](https://github.com/Hikl3815/knowledgehub/blob/master/ask.py). Its tests use simulated responses. Live model evaluation is still open.

**One useful miss**　Searching for `speed` misses a passage about `latency`. Returning more results cannot fix zero word overlap. My next experiment is to compare keyword and semantic retrieval and count the false matches each introduces.

[Search implementation](https://github.com/Hikl3815/knowledgehub/blob/master/search_api.py) · [Evaluation cases](https://github.com/Hikl3815/knowledgehub/blob/master/evaluate.py) · [Learning plan](https://github.com/Hikl3815/knowledgehub/blob/master/README.zh-CN.md)

### [ResearchAgent](https://github.com/Hikl3815/research-agent) · Comparing reading notes

Which methods did I record, and where are the gaps? This offline Python prototype turns Markdown notes into a [side-by-side comparison](https://github.com/Hikl3815/research-agent/blob/main/comparison.md). Each excerpt links to its source line. The AI-generated starter uses rules and fictional notes to make the extraction easy to check.
