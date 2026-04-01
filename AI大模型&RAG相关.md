# 大语言模型相关知识

### 国内外的大模型
**闭源：**
* 百度文心一言
* 字节豆包
* 腾讯混元
* openapi GPT
* 谷歌 gemini
* anthrop Claude

**开源：**
* meta：Llama
* deepseek：deepseekv2
* 阿里：Qwen
* 百川：Baichuan2
* 智谱清言：GLM4

### 控制大语言模型的输出随机性的参数
- 温度：t=1，保持原输出概率；t>1，将概率都变得差不多大；t<1，将概率变得更加参差不齐
- top-k：k=1（只有一个token供选择），输出永远都是最大概率的答案；k越大，生成的文本越多样
- top-p：p=0.5表示概率在前50%的都有概率被选择
- max-tokens：停止生成之前可以生成的最大token数量# 
- 温度调整→Top-k→Top-p

### 大模型微调finetune
- 什么是微调: 通过给定的训练数据,更新大语言模型参数,让大模型适配自己的任务
- 什么情况需要微调: 
  - 问题没问清楚? 调整prompt
  - 缺少领域知识? 利用RAG
  - 缺少领域内特定逻辑能力? 微调
  - 想用小模型替代大模型? 微调

- 参数高效微调(PEFT, parameter efficient fine-tuning): 将大模型的参数固定住,天加少量需要学习的参数,极大降低训练成本
<img width="1084" height="254" alt="image" src="https://github.com/user-attachments/assets/80a36a00-f6d1-4e67-8db8-cc35191846d7" />
  - 其中最常用的是LoRA,低秩拆解
<img width="835" height="453" alt="image" src="https://github.com/user-attachments/assets/578e3500-a795-473d-9713-9f6aa2b65c51" />

- 大模型微调框架
 - 阿里: ms-swift
    - LoRA参数：
      - r：16/32, 参数量，越大代表参数越多，通用领域可以调小
      - alpha：对模型的影响，alpha * lora + original
      - learning rate：学习率，一般设置小一点，1e-5左右
      - batch size：参数更新范围，批处理大小，受限于显卡显存大小
 - llamaindex

- 微调注意事项
  - 数据准备:
    - 通过LLM合成QA数据
    - 线上RAG真实QA数据
    - 少量高质量数据比大量低质量数据效果好
  - 灾难性遗忘:
    - 模型可能丢掉之前的能力
    - 需要适当增加常规数据来微调
  - 训练过程关注指标：
    - 准确度↑和Loss↓
    - 避免过拟合（训练集准确度↑和Loss↓，但是验证集准确度↓和Loss↑）

# RAG知识库学习

### 为什么有了超长上下文还需要RAG？
消耗资源，性能下降

### 为什么有了大模型还需要RAG？
1. 企业业务需要私有数据支撑
2. 内部知识库是不断变化的，需要及时更新
3. 内容要准确并可以追溯可以解释

### RAG（Retrieval-Augmented Generation（检索增强生成））三大核心
知识库+检索+大语言模型

### RAG应用要注重三个能力
1. 信息抽取能力
2. 上下文关联能力
3. 外部工具调用能力

### RAG新范式，Self-RAG
- 可以使用langgraph实现
- langgraph通过节点和边来定义工作流，其中给每个节点可以执行特定任务，而侧边定义了数据如何在这些任务之间流动，一个例子：

<img width="474" height="416" alt="image" src="https://github.com/user-attachments/assets/97806a3f-a0a3-4d71-85e6-e7658b6204c3" />


### RAG评估标准（注记：与问题相关的叫相关性）
1. Faithfulness: **答案**是否与**上下文**事实一致
2. Context Relavence: 检索的**上下文**是否紧密围绕**问题**
3. Answer Relavance: **答案**是否直接回答了**问题**
<img width="818" height="410" alt="image" src="https://github.com/user-attachments/assets/99401a77-dcc0-4eb3-969f-45070a7b0e9f" />

### RAG评估三大步骤
1. 构建数据集
2. 确定指标
3. 执行评估

**RAG评估框架 ragas，有以下评估指标（metric）**
- **输入**：问题+答案+context+ground_truth
- **回答忠实性(faithfulness)**：大模型回答是否忠于上下文——利用大模型将回答拆分为多个事实，每个事实都去做判别
- **回答相关性(answer_relavence)**：生成答案反推的问题，计算每个问题与原始问题的embedding相似度，求平均
- **上下文召回(context_recall)**：人工标准答案拆分成多个陈述、验证每个陈述是否能从上下文推断出来
- **上下文准确率(context_precision)**：判断给定上下文是否能回答问题，用top累加权重[0,1,1]->[0/1,1/2,2/3]->(0x0+1x1/2+1x2/3) / 0+1+1

### RAG之————文档分块chunk
- 递归分块法
    1. 指定块大小chunk_size
    2. 指定 从粗到细的粒度. 段落->句子->单词->字
    3. 按照从粗到细的粒度分割, 小于chunk_size就结束
- 智能语义分块---基于embedding语义分块
    1. 将文本按照句子粒度进行分割
    2. 设置滑动窗口长度
    3. 分别计算前后两个窗口文本的embedding相似度
    4. 相邻且符合与之的句子会被归入一个语义块
- 智能语义分块---基于模型的语义分块
<img width="978" height="516" alt="image" src="https://github.com/user-attachments/assets/63c4186f-deb2-4b85-b384-f3fcf6456760" />

### embedding是如何练成的？
- BERT架构：完形填空、下一句预测提高模型对词语语义的理解
- GTE/BGE架构：在BERT架构基础上加入对比学习和度量学习，性能更好
- 如何挑选：重要参考MTEB(大规模文本嵌入基准测试。它是一个用来评估 文本向量表示（Text Embeddings）模型 性能的权威基准),基于MTEB选择基准模型之后，基于自检数据集测试模型性能

### embedding检索————向量数据库
- 与关系型数据库的区别：主要用来查询，另外在索引、存储的数据也不同
<img width="864" height="362" alt="image" src="https://github.com/user-attachments/assets/475ce0be-5491-47d8-bcf1-4dcec4da6feb" />

- 主流向量数据库
    - chroma（1w-100w数据量）：开源，支持服务端和本地部署，集成langchain、llamaindex等框架
    - milvus（100w-1亿数据量）：开源，支持服务端和本地部署+集群部署，集成langchain、llamaindex等框架；支持访问权限

- 相似度计算：欧氏距离、余弦相似度（只关注向量的方向，与向量大小无瓜，所以适合长度不等的文本，还能自动忽略向量的0值）。

- 向量数据库的索引优化：
    - ANN(近似最近邻搜索)——用Kmeans聚类将所有数据划分为K块，每个块计算中心点；用中心点代表块内的数据，搜索的时候按照中心点搜索，找到中心点之后再在此区域中全表扫描取topk
    - HNSW（基于分层的图索引）——1. 分层 2. layer0-layerN 按照指数衰减关系决定每层的元素数量 3. layer0是全部数据，随机抽取数据放到layer1...以此类推。4. 每一层每个元素找到K个最近邻居，构建k近邻图. 搜索过程见下图：

### RAG之————检索增强
- 检索两大形态: 
    - 稀疏检索(如TF-IDF,BM25-BestMatch25. **缺点**:只注重关键词忽略了顺序,可能造成语义完全相反,如:送B的礼物,B送的礼物)
    - 稠密检索(将文本信息转为embedding向量,基于bert架构GTE/BGE. **缺点**: 信息压缩存在信息丢失的风险)
- 查询增强(主要是针对查询context):
    - Query2Doc: 用LLM丰富问题信息,将丰富的问题信息查询出context,再同问题一起送给LLM
    - HyDE(假设性文档向量): 用LLM对问题做出n个回答, 再将n个问题embedding向量求均值查询context,再给LLM
    - 子问题查询: 将问题拆解成多个子问题, **针对用户问题特别复杂的情形**
    - 查询改写: 利用LLM将问题从多角度进行重写, **针对用户措辞不清的情况**
    - Take a Step Back: 利用LLM将问题抽象到更高\更广泛的层次, **针对用户问题太具体的情形**

- 多索引增强: 通过对一个文档提供不同类型的embedding索引，从不同角度匹配检索，提高检索精度
    - 父子文档（small2big）: _经验表明开源embedding模型对短文本提取语义效果更好。_ 文档块分成更小的块，用更小块做索引，相似度查询用的是small chunk，但是返回的文档是small对应的big chunk
    - 总结索引: 将big chunk通过LLM做出总结，并对总结进行embedding，查询出来的是总结对应的big chunk
    - 文档假设问题: 将big chunk通过LLM提出假设问题，在假设问题上做embedding，查询返回的文档是假设问题对应的big chunk

- 检索后增强技术
    - 融合检索：BM25+embedding，通过稀疏检索和向量稠密检索出top-2k个文档，再融合计算2k个结果的分数。

    - 重排序rerank: 基于深度学习模型（Cohere Rerank、bge-rerank-large）rerank——即将多个检索结果通过模型给出相关性打分，打分基于 **问题和候选文档** 的相关性

    - 迭代检索: 将最终的回答+问题 N次（迭代次数） 进行检索+LLM处理

<img width="795" height="439" alt="image" src="https://github.com/user-attachments/assets/a5ae3985-f344-432c-a7d4-b31e9e15722f"/>

<img width="423" height="436" alt="image" src="https://github.com/user-attachments/assets/9fa938ae-fd67-489b-b403-ff655065a2b8"/>


# 知识图谱相关知识

### 知识图谱概念
- 知识图谱可以用三元组表示:主体subject - 谓语predicate - 客体object
- 张三        - 认识(无方向性) - 李四
- 张三        - 住在(有方向性)        - 北京

### 如何存储知识图谱————主流图数据库介绍

能力 | Nebula Graph | Neo4j
-- | -- | --
事务支持 | 支持事务处理，保证数据一致性和可靠性 | 支持完整的 ACID 规则，保证数据可靠性和一致性
查询语言 | 使用 GQL（Graph Query Language），过程式语言，适用于复杂图查询 | 使用 Cypher 查询语言，声明式语言，易于学习且功能丰富
数据模型 | 基于图数据模型，使用节点、边和属性表示实体及其关系 | 基于图数据模型，使用节点、关系和属性表示数据
分布式能力 | 从一开始就设计为分布式系统，可以水平扩展以应对大数据量和高并发访问 | 最初不是分布式设计，但支持集群模式以实现水平扩展

### RAG和graph RAG有什么区别
- RAG:用平面文档来表示知识
- Graph RAG：使用层级结构和关系来表达知识，能自然表达层级和非层级关系，符合现实世界的知识组织方式
- RAG：使用向量检索
- Graph RAG：使用图遍历算法，能捕捉信息片段之间的复杂关系，提供更丰富、更具语境的检索结果
- 此外：Graph RAG还支持 多跳查询、语句关联查询、推理查询（根据症状推理疾病，给出建议）

### 如何构建Graph RAG
- 利用LLM总结问题中的关键词再检索：如 ‘总结哪些公司进行了企业转型？’ ->LLM-> ‘总结、公司、企业转型’ -> 检索图数据库 -> LLM总结答案

# AI Agent
- 著名AI Agent项目
<img width="829" height="367" alt="image" src="https://github.com/user-attachments/assets/0740e913-ec5a-4c7b-a27f-7311c04f3f4c" />

- ReAct模式(Reason-Action)
  - 纯推理（Reason-only）：只让模型输出思考过程，不执行实际行动。比如问 “今天上海的气温是多少”，模型可能会说 “我需要查天气网站，但我现在做不到”，最终无法给出答案。
  - 纯行动（Act-only）：按预设流程直接调用工具，没有推理环节。比如查天气时，不管用户问的是 “今天” 还是 “明天”，都默认查当天数据，容易出错
  - 而 ReAct 的模式：Thought-Action-Observation，它让推理成为行动的 “导航仪”，让行动成为推理的 “信息源”。

- 除了ReAct模式，还有其他两种Agent-Loop模式，他们的对比如下[原文链接](https://github.com/datawhalechina/hello-agents/blob/main/docs/chapter4/%E7%AC%AC%E5%9B%9B%E7%AB%A0%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%BB%8F%E5%85%B8%E8%8C%83%E5%BC%8F%E6%9E%84%E5%BB%BA.md#45-%E6%9C%AC%E7%AB%A0%E5%B0%8F%E7%BB%93)：
  - Reflection模式
  - Plan-And-Solve模式

<img alt="image" src="https://raw.githubusercontent.com/datawhalechina/Hello-Agents/main/docs/images/4-figures/4-4.png" />

- 利用ReAct实现RAG-router
  - RAG Router
<img width="473" height="252" alt="image" src="https://github.com/user-attachments/assets/c21d9f8b-6755-4f62-bb2c-dfdd57f6ff42" />

  - 实操:
<img width="729" height="430" alt="image" src="https://github.com/user-attachments/assets/8b66f97b-7bf9-4bff-9201-e81d6b67473c" />

<img width="568" height="259" alt="image" src="https://github.com/user-attachments/assets/c205c51b-9501-48ff-925f-6c65cfb22add" />

# AI领域认识
- cursor编程工具的使用,原理
- 市面的agent智能体平台
- 大模型评测工具
- 职业规划

# 项目相关
### 项目————企业员工智能问答助手

- 架构设计

<img width="840" height="405" alt="image" src="https://github.com/user-attachments/assets/76e6effc-1f47-453f-af27-2b39438c170d" />

- AI应用开发和传统软件开发的区别

|              | 传统软件开发 | AI应用开发 |
|--------------|--------------|------------|
| 应对确定性   | 针对功能需求，按照设计方案开发，有着确定性的结果 | 大模型生成方案存在一定的随机性（可能出错），结果有着不确定性成分，需要处理不确定性 |
| 开发/测试    | 开发-测试，沿着方案设计开发（明确结果导向） | 开发-测试-开发-测试，先从 baseline 开发，多次迭代，逐步提升性能 |

- 学习优秀开源项目
 - RAGFlow、Qanything、fastGPT
 - 热门方向：GraphRAG，RAG+agent
 - RAG效率提升：TurboRAG
