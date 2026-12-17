![Jinlin Li](header.svg)

[English](README.md) · **简体中文**　 /　 2029 届研究生

我研究分子机器学习，也在学习用 Python 和 Java 开发大模型应用。读论文时，我经常想知道，助手引用的原文究竟能不能支持它给出的结论？

### [KnowledgeHub](https://github.com/Hikl3815/knowledgehub) · 本地文档检索

这个学习项目把问题拆成三步。Python 服务从中英文笔记中检索段落，Java 客户端获取原文，引用检查器核对出处和逐字引文。初版代码和测试由 AI 生成。项目提供[可选的本地模型接口](https://github.com/Hikl3815/knowledgehub/blob/master/ask.py)，已用模拟响应测试，真实模型效果待验证。

**一个值得追踪的失败案例**　搜索 `speed` 时，系统找不到写着 `latency` 的段落。扩大候选数量也无济于事。下一步想比较关键词检索和语义检索，并检查语义相近时会不会引入更多误匹配。

[检索源码](https://github.com/Hikl3815/knowledgehub/blob/master/search_api.py) · [评测样例](https://github.com/Hikl3815/knowledgehub/blob/master/evaluate.py) · [学习计划](https://github.com/Hikl3815/knowledgehub/blob/master/README.zh-CN.md)

### [ResearchAgent](https://github.com/Hikl3815/research-agent) · 文献笔记对比

读完多篇论文，哪些方法已经记下，哪些信息还要回原文查找？这个 Python 原型把 Markdown 笔记整理成[可追溯的对比表](https://github.com/Hikl3815/research-agent/blob/main/comparison.md)，保留行号并标出缺失项。初版由 AI 生成，使用规则提取和虚构示例笔记。
