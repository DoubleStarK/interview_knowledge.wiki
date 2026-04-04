[原文链接](https://www.codefather.cn/post/2039551862717313025)

### 整体架构
<img width="1906" height="1674" alt="image" src="https://github.com/user-attachments/assets/cdfe5bff-7587-429d-8e4d-dfd46e4a7348" />

#### Agent循环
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

#### 工具设计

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
