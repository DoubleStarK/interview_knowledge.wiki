[原文链接](https://www.codefather.cn/post/2039551862717313025)

### 整体架构
<img width="1906" height="1674" alt="image" src="https://github.com/user-attachments/assets/cdfe5bff-7587-429d-8e4d-dfd46e4a7348" />

### 1. Agent循环
```ts
// query.ts
// query.ts — queryLoop 函数上方
/**
 * The rules of thinking are lengthy and fortuitous...
 *
 * The rules follow:
 * 1. A message that contains a thinking block must be part of a query
 *    whose max_thinking_length > 0
 * 2. A thinking block may not be the last message in a block
 * 3. Thinking blocks must be preserved for the duration of an assistant
 *    trajectory
 */
async function* queryLoop(params: QueryParams, consumedCommandUuids: string[]) {
  let state: State = {
    messages: params.messages,
    toolUseContext: params.toolUseContext,
    autoCompactTracking: undefined,
    maxOutputTokensRecoveryCount: 0,
    hasAttemptedReactiveCompact: false,
    turnCount: 1,
    // ...
  }

  // eslint-disable-next-line no-constant-condition
  while (true) {
    // 1. 上下文压缩（防止 token 爆炸）
    // 2. 调用大模型，流式获取响应
    // 3. 解析模型返回的工具调用
    // 4. 执行工具，获取结果
    // 5. 把结果追加到对话历史
    // 6. 如果没有新的工具调用，结束；否则继续循环
  }
}

```
<img width="1684" height="1072" alt="image" src="https://github.com/user-attachments/assets/c03e8fca-8a2f-41e9-999b-5201951e4fe9" />

每次循环中，程序会通过 services/api/claude.ts 里的 queryModel 函数来跟大模型沟通。这个函数负责发送请求、接收 SSE 流式输出、累计 token 用量这些事情。模型返回的结果里如果包含 tool_use 类型的内容，说明 AI 还想调用工具继续干活，循环就接着转；如果没有 tool_use 了，说明任务做完了，循环就结束。

```
// services/api/claude.ts — 模型调用核心函数
async function* queryModel(
  messages: Message[],
  systemPrompt: SystemPrompt,
  thinkingConfig: ThinkingConfig,
  tools: Tools,
  signal: AbortSignal,
  options: Options,
): AsyncGenerator<StreamEvent | AssistantMessage> {
  // 解析模型（含 Bedrock inference profile）
  // 合并 Beta headers
  // 构造 anthropic.beta.messages 流式请求
  // 累计 token 用量
  // yield 流式事件
}
```

### 2. 工具设计

```
// tools.ts — 工具注册文件
/**
 * NOTE: This MUST stay in sync with https://console.statsig.com/...
 * in order to cache the system prompt across users.
 */
export function getAllBaseTools(): Tools {
  return [
    AgentTool,         // 子 Agent 生成
    TaskOutputTool,    // 任务输出
    BashTool,          // 执行终端命令
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    FileReadTool,      // 读文件
    FileEditTool,      // 编辑文件
    FileWriteTool,     // 写文件
    NotebookEditTool,  // 编辑 Notebook
    WebFetchTool,      // 网络请求
    WebSearchTool,     // 网络搜索
    TodoWriteTool,     // 待办事项
    SkillTool,         // 技能调用
    EnterPlanModeTool, // 进入规划模式
    ...(process.env.USER_TYPE === 'ant' ? [ConfigTool] : []),
    // ... 还有几十个，根据环境和 Feature Flag 动态加载
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
  ]
}
```

**工具并发执行策略**: 读操作可以并发执行,一旦遇到写操作,后续的读写都要排队

**投机执行机制Copy-on-Write Overlay + Pipeline**: 在没有确认操作之前,系统就已经开始预执行了,注意,是在一个Copy-on-Write的overlay文件系统里跑,所有写操作都在一个临时的overlay目录里,确认之后才写入真实文件系统.

**工具描述注入方式**: 工具描述不注入系统提示, 每个工具prompt()动态生成描述, 而且当工具超过20个的时候,模型先搜索再调用.

### 3. 内容检索策略

- 让AI决定自己想搜索什么,怎么搜索,效果反而好于RAG

```
// memdir/memdir.ts — 记忆搜索指令
const memSearch = `grep -rn "<search term>" ${autoMemDir} --include="*.md"`
const transcriptSearch = `grep -rn "<search term>" ${projectDir}/ --include="*.jsonl"`
```

### 4. 五层记忆架构

#### 短期记忆

当前会话消息列表,进程退出即丢失

#### 工作记忆

任务状态跟踪,投机执行,技能调用

#### **长期记忆**

<img width="1642" height="896" alt="image" src="https://github.com/user-attachments/assets/bc7065b8-50ed-47ef-a9d3-8cfdd3653c1d" />

**第一层、MEMORY.md（记忆索引, 热数据，常驻加载）**

按照静态和动态两个分段存储.中间以`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`分割

- 静态段:身份声明,工具指南,编码哲学

- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`

- 动态段(每轮重算):记忆内容,MCP指令,环境信息

MEMORY.md 就像一本书的目录，最多 200 行、25KB，每行不超 150 字符。存储了**用户角色偏好**,**用户纠正**，**项目约束**, **外部指针**

每次对话都会加载到上下文里。如果内容超出限制了怎么办？

**答案是**采用行数截断 + 字节截断双保险，截断时还会在最后一个换行符处切开，不会切到一行的中间。截断之后还追加了一条 WARNING，让 AI 知道「这个索引没加载完整」。这种细节才是 Claude Code 体验好的原因。

**第二层、话题文件（温数据，按需加载）**

你的编码偏好、项目的架构约定、之前踩过的坑这些细节信息，都存在单独的话题文件里，比如 user_role.md、feedback_testing.md。

_新对话开始时，Claude Code 会用 Sonnet **小模型**来挑选最多 5 个跟当前对话相关的文件加载进来_。在负责记忆召回的 findRelevantMemories.ts 文件中，可以看到它挑选记忆的提示词：

```
// memdir/findRelevantMemories.ts — 记忆召回
const SELECT_MEMORIES_SYSTEM_PROMPT = `You are selecting memories that will be
useful to Claude Code as it processes a user's query.
Return a list of filenames for the memories that will clearly be useful (up to 5).
- If a list of recently-used tools is provided, do not select memories that are
  usage reference or API documentation for those tools (Claude Code is already
  exercising them). DO still select memories containing warnings, gotchas, or
  known issues about those tools — active use is exactly when those matter.`

```

**第三层、历史对话（冷数据，Grep 搜索）**

更早之前的历史对话会被存成 .jsonl 格式的文件，需要的时候用 Grep 搜关键词就能找到。

总结一下，不同温度的数据用不同方式管理。**热的常驻、温的按需、冷的搜索。**

### 5. 五级上下文压缩

大模型的上下文窗口是有上限的，随着对话越来越长、工具调用结果越攒越多，token 用量会快速膨胀，不仅费钱，还可能直接超出窗口限制导致请求失败。

Claude Code 为了应对这个问题，设计了五级压缩策略，像漏斗一样层层过滤：

<img width="1922" height="664" alt="image" src="https://github.com/user-attachments/assets/44a1f180-152e-40f9-a962-a0bdf5fa5a09" />

- Snip 剪裁：最轻的一刀，把旧的工具调用结果只保留结构，不保留内容
- Microcompact 微压缩：把体积大的工具执行结果卸载到缓存里。注意是卸载到缓存而不是直接丢掉，因为子智能体后续可能还需要这些结果
- Context Collapse 折叠：对中间的对话做折叠摘要，只保留关键信息
- Autocompact 自动压缩：当上下文占用超过阈值时，触发全量摘要压缩
- Reactive Compact 应急压缩：最后的兜底，当 API 返回 413 “提示词太长” 错误时紧急触发. 不是暴力丢弃, 而是智能地先压缩, 再恢复重要的东西(最近读取的文件,当前plan文件,已调用的技能)

### 6. 安全审查

用 Claude Code 的时候你可以开启 --dangerously-skip-permissions 模式（也叫 YOLO 模式），跳过所有权限确认，让 AI 自己干活。

这模式并不是完全不设防，其实背后还偷偷跑着一个「影子 AI」在帮你把关。

```
// utils/permissions/yoloClassifier.ts — YOLO 安全分类器
export async function classifyYoloAction(
  toolName: string,
  toolInput: Record<string, unknown>,
  // ...
): Promise<'allow' | 'soft_deny' | 'hard_deny'> {
  // 用一个独立的模型来判断这个操作安不安全
  // allow: 安全的，直接放行
  // soft_deny: 有风险，降级成需要手动确认
  // hard_deny: 直接拦截，没得商量
}
```
<img width="2082" height="1106" alt="image" src="https://github.com/user-attachments/assets/71f17ac0-cbb4-4ab0-b85e-eda2cf151ad7" />

```
// tools/BashTool/bashSecurity.ts — Bash 安全检查 ID
const BASH_SECURITY_CHECK_IDS = {
  INCOMPLETE_COMMANDS: 1,       // 残缺命令（以 tab 或 - 开头）
  JQ_SYSTEM_FUNCTION: 2,       // jq 的 system() 函数调用
  OBFUSCATED_FLAGS: 4,         // 混淆的命令行参数
  SHELL_METACHARACTERS: 5,     // 危险的 shell 元字符
  DANGEROUS_VARIABLES: 6,      // 危险环境变量注入
  IFS_INJECTION: 11,           // IFS 变量注入
  PROC_ENVIRON_ACCESS: 13,     // /proc/environ 访问
  CONTROL_CHARACTERS: 17,      // 控制字符
  UNICODE_WHITESPACE: 18,      // Unicode 空白字符欺骗
  ZSH_DANGEROUS_COMMANDS: 20,  // Zsh 危险命令（zmodload 等）
  COMMENT_QUOTE_DESYNC: 22,    // 注释与引号状态不同步
  QUOTED_NEWLINE: 23,          // 引号内换行
  // ... 共 23 种
}
```