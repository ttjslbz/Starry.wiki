# Summary的种类（按目的分类）
1. * 内容提取式
2. * 内容总结式（用到了自然语言生成技术）
3. * 辅助性内容提取

# Summary的种类（按方法分类）
1. * 静态内容提取（根据不同object的权重）
2. * query 相关的内容提取

# Summary的种类（按文档数量分）
1. 单文档summary
2. 多文档summary

经典方法
1. TextRank
TextRank 基于Graph的文档句子权重summary 方法。每个顶点是一个句子，初始每个顶点的权重为1。有相同词的句子是相邻的，边的权重根据tf*idf计算。

![](https://github.com/ttjslbz/Starry/blob/master/NLP/autoSummary/summary_formula.PNG)

