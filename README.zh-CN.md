![Jinlin Li](header.svg)

[English](README.md) · **简体中文**　 /　 2029 届研究生

我研究分子机器学习，也在学习用 Python 和 Java 开发大模型应用。读论文时，我经常想知道，助手引用的原文究竟能不能支持它给出的结论？

### 本地大模型应用项目

| 项目 | 可以查看的实现 |
| --- | --- |
| [KnowledgeHub](https://github.com/Hikl3815/knowledgehub) · Python | 用 BM25 检索中英文笔记，核对引文与出处。 |
| [LLM Gateway](https://github.com/Hikl3815/llm-gateway) · Java 21 | 限制并发、处理超时并统计本地推理请求。 |
| [LLM Eval](https://github.com/Hikl3815/llm-eval) · Python | 在同样的 10 道题上比较生成回答和原句选择。 |
| [ResearchAgent](https://github.com/Hikl3815/research-agent) · Python | 对比文献笔记，在限定调用次数内选择并校验行号。 |

### 引文正确，回答就可靠吗？

问缓存的价格时，本地 Qwen 小模型选出了一句“更新索引后应清理缓存”。引文确实存在，原文却没有给出价格。因此[评测](https://github.com/Hikl3815/llm-eval#results)分别记录检索命中和无答案时的拒答情况。

[逐题结果](https://github.com/Hikl3815/llm-eval/blob/main/reports/extract.json) · [本地复现](https://github.com/Hikl3815/llm-eval#reproduce) · [文献笔记对比表](https://github.com/Hikl3815/research-agent/blob/main/comparison.md)

以上均为学习项目。初版代码由 AI 生成，测试由 AI 使用公开示例执行。结果仅描述这组小规模开发样例。
