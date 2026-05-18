# 现代 AI Agent 应用学习与实现路线图

本文档面向从 0 开始学习并实现一个较完整的现代 AI Agent 应用。目标不是只会调用某个聊天接口，而是逐步做出一个可扩展、可观测、可评估、可接入多家主流模型厂商的 Agent 应用框架。

## 1. 最终目标

最终系统应具备以下能力：

- 多模型厂商适配：OpenAI、Anthropic、Google Gemini、Mistral，以及兼容 OpenAI 协议的模型服务。
- Agent 运行时：支持多轮对话、系统提示词、工具调用、流式输出、结构化输出。
- 工具系统：支持模型调用业务函数，例如查数据库、搜索、读文档、调用第三方 API。
- RAG：支持文档上传、文本切分、向量化、检索、引用来源。
- 记忆系统：支持短期上下文、长期用户偏好、任务历史。
- 工作流：支持多步骤任务、失败重试、暂停恢复、人工确认。
- 安全与权限：工具白名单、参数校验、敏感操作确认、租户隔离、审计日志。
- 观测与评估：记录 trace、日志、成本、token、延迟、成功率，并支持自动评估集。
- 产品界面：聊天界面、Agent 配置界面、工具管理界面、运行记录界面。

## 2. 推荐技术栈

建议主线使用：

- 语言：TypeScript
- 后端：Node.js + Fastify
- 前端：React / Next.js
- 数据库：PostgreSQL
- ORM：Prisma 或 Drizzle
- 缓存与队列：Redis
- 向量检索：PostgreSQL + pgvector，或 Qdrant
- 部署：Docker + 云平台环境变量
- 观测：OpenTelemetry、自建日志表，后续可接 Langfuse 或类似工具

如果更偏数据工程和机器学习，也可以选择 Python。但 TypeScript 更适合同时覆盖 Web 应用、API 服务、SDK 封装和前端控制台。

## 3. 重要设计原则

业务层不要直接调用某个厂商 SDK。所有模型请求都应经过统一抽象：

```txt
业务功能
  -> Agent Runtime
  -> LLM Provider Adapter
  -> 具体模型厂商 API
```

这样后续切换模型、增加降级策略、接入国产模型或接入私有化模型时，不需要重写业务逻辑。

核心抽象建议包括：

- `LLMProvider`：统一封装不同厂商模型接口。
- `AgentRunner`：负责 Agent loop、上下文组装、工具调用循环。
- `ToolRegistry`：负责工具注册、参数 schema、权限和执行。
- `MemoryStore`：负责会话历史、摘要记忆和长期记忆。
- `RAGService`：负责文档索引、检索和引用。
- `RunLogger`：负责记录模型请求、工具调用、成本和错误。

## 4. 阶段 1：基础准备

预计时间：1 到 2 周。

需要掌握：

- HTTP API、JSON、SSE 流式响应。
- TypeScript 基础：类型、接口、泛型、async/await。
- Node.js 后端：Fastify 或 NestJS。
- PostgreSQL 基础建模。
- Redis 基础用法。
- Docker 本地开发环境。
- React / Next.js 基础页面开发。

阶段产物：

- 一个普通聊天 Web 应用。
- 后端提供 `/api/chat`。
- 前端支持输入、展示回答、loading 状态。
- API Key 从环境变量读取，不暴露到浏览器。

验收标准：

- 本地可以启动前后端。
- 能通过后端代理调用模型 API。
- 浏览器端看不到任何模型厂商 API Key。

## 5. 阶段 2：实现单模型聊天

预计时间：1 周。

先只接一个模型厂商，例如 OpenAI 或任意你方便申请 Key 的厂商。

核心目标：

- 封装 `LLMClient`。
- 支持普通文本请求。
- 支持 streaming。
- 支持错误处理、超时和重试。
- 记录每次请求的输入、输出、耗时、模型名、token 用量。

建议基础类型：

```ts
export interface LLMMessage {
  role: "system" | "user" | "assistant" | "tool";
  content: string;
}

export interface LLMRequest {
  model: string;
  messages: LLMMessage[];
  temperature?: number;
  maxTokens?: number;
  stream?: boolean;
}

export interface LLMResponse {
  text: string;
  raw?: unknown;
  usage?: {
    inputTokens?: number;
    outputTokens?: number;
    totalTokens?: number;
  };
}
```

阶段产物：

- `OpenAIProvider` 或其他单一 provider。
- `/api/chat`。
- 前端流式显示回答。
- 请求日志表 `llm_runs`。

验收标准：

- 普通响应和流式响应都可用。
- 模型调用失败时有明确错误信息。
- 后端能记录模型调用日志。

## 6. 阶段 3：抽象多厂商 Provider

预计时间：1 到 2 周。

建议目录：

```txt
src/
  llm/
    providers/
      openai.provider.ts
      anthropic.provider.ts
      gemini.provider.ts
      mistral.provider.ts
      openai-compatible.provider.ts
    types.ts
    router.ts
    errors.ts
```

统一能力不要一次性设计过大。建议分层：

- 基础能力：chat、stream。
- 工具能力：tool calling。
- 高级能力：JSON schema、vision、reasoning、built-in tools。

厂商能力差异应显式表达：

```ts
export interface ProviderCapabilities {
  streaming: boolean;
  toolCalling: boolean;
  jsonSchema: boolean;
  vision: boolean;
  embeddings: boolean;
  openAICompatible: boolean;
}
```

阶段产物：

- 至少接入三类模型：
  - OpenAI 原生接口。
  - Anthropic 原生 Messages API。
  - OpenAI-compatible 接口，例如 Gemini 兼容接口或其他兼容服务。
- 前端可以切换 provider 和 model。
- 后端统一记录成本、耗时和错误。

验收标准：

- 同一个业务接口可以切换不同 provider。
- 单个 provider 失败时不会影响其他 provider。
- 能在日志中区分 provider、model、请求耗时和错误原因。

## 7. 阶段 4：实现工具调用

预计时间：2 周。

工具调用是 Agent 的核心。推荐结构：

```txt
src/tools/
  registry.ts
  schemas.ts
  tools/
    getCurrentTime.ts
    httpRequest.ts
    queryDatabase.ts
```

每个工具必须定义：

- 名称。
- 描述。
- JSON Schema 参数。
- 权限等级。
- 执行函数。
- 超时设置。
- 是否需要用户确认。

建议接口：

```ts
export interface AgentTool<TInput = unknown, TOutput = unknown> {
  name: string;
  description: string;
  inputSchema: object;
  requiresConfirmation?: boolean;
  execute(input: TInput, context: ToolContext): Promise<TOutput>;
}
```

Agent loop 的核心流程：

1. 用户输入。
2. 调用模型。
3. 如果模型要求调用工具，解析工具名和参数。
4. 校验参数。
5. 检查权限。
6. 执行工具。
7. 把工具结果返回给模型。
8. 重复，直到模型给出最终回答。
9. 设置最大循环次数，避免无限调用。

阶段产物：

- `AgentRunner`。
- 支持工具调用循环。
- 至少实现三个工具：
  - 当前时间工具。
  - HTTP 请求工具，只允许白名单域名。
  - 数据库查询工具，只允许预定义查询。

验收标准：

- 模型能正确选择工具。
- 工具参数会经过 schema 校验。
- 工具执行失败后，Agent 能把失败信息反馈给模型或用户。
- Agent loop 有最大步数限制。

## 8. 阶段 5：实现 RAG

预计时间：2 周。

先实现标准 RAG 流程：

1. 文档上传。
2. 文本提取。
3. 文本切分。
4. embedding。
5. 存入向量库。
6. 用户提问时检索相关片段。
7. 把片段作为上下文传给模型。
8. 回答时附带引用来源。

技术选择：

- 简单可靠：PostgreSQL + pgvector。
- 后续扩展：Qdrant、Milvus 或其他向量数据库。
- 文档解析先支持 `.txt`、`.md`、`.pdf`。

建议表：

```txt
documents
document_chunks
embeddings
rag_queries
```

阶段产物：

- 上传知识库。
- Agent 可以调用 `searchKnowledgeBase` 工具。
- 回答展示引用片段和文档来源。

验收标准：

- 上传文档后可以检索到相关片段。
- 回答中能展示引用来源。
- 检索不到内容时，模型不会伪造文档结论。

## 9. 阶段 6：记忆与上下文管理

预计时间：1 到 2 周。

不要把所有历史消息都塞给模型。建议分三类：

- 短期记忆：最近 N 轮对话。
- 摘要记忆：把历史对话压缩成摘要。
- 长期记忆：用户偏好、项目事实、常用信息。

实现原则：

- 记忆写入要可控，不要模型说什么都存。
- 长期记忆最好经过结构化抽取。
- 用户可以查看、编辑和删除记忆。
- prompt 构建时要受 token 预算控制。

阶段产物：

- 会话历史表。
- 自动摘要任务。
- 用户偏好表。
- prompt 构建器。

验收标准：

- 长对话不会因为上下文过长直接失败。
- 用户偏好能在后续对话中生效。
- 用户可以删除长期记忆。

## 10. 阶段 7：工作流与多 Agent

预计时间：2 到 3 周。

单个 Agent 适合聊天，多步骤任务需要 workflow。

可以先实现这些节点：

- LLM 节点。
- Tool 节点。
- 条件判断节点。
- 人工确认节点。
- 子 Agent 节点。
- 等待/重试节点。

先不要做复杂可视化编排，可以用 JSON 定义 workflow：

```json
{
  "name": "research_and_write",
  "steps": [
    { "id": "research", "type": "agent", "agent": "researcher" },
    { "id": "draft", "type": "agent", "agent": "writer" },
    { "id": "review", "type": "agent", "agent": "reviewer" }
  ]
}
```

阶段产物：

- 支持长任务。
- 支持暂停、恢复、失败重试。
- 支持人工审批敏感工具调用。
- 支持多个 Agent 分工。

验收标准：

- 长任务中断后可以恢复。
- 工具失败可以重试或进入失败状态。
- 敏感节点可以等待人工确认。

## 11. 阶段 8：安全、权限与防护

预计时间：1 到 2 周。

Agent 应用最容易出问题的地方是工具权限。

必须实现：

- 工具白名单。
- 参数 schema 校验。
- 超时和重试上限。
- 敏感操作二次确认。
- Prompt injection 基础防护。
- 文件访问范围限制。
- 网络访问域名白名单。
- 多租户隔离。
- 审计日志。

需要谨慎处理的工具：

- 发邮件。
- 转账或支付。
- 删除数据。
- 执行代码。
- 访问内部数据库。
- 访问用户私有文件。

阶段产物：

- `ToolPermissionPolicy`。
- `ApprovalRequest`。
- `AuditLog`。
- 管理员可查看每次工具调用。

验收标准：

- 未授权工具不能被调用。
- 敏感工具必须人工确认。
- 每次工具调用都有审计记录。

## 12. 阶段 9：评估与观测

预计时间：1 到 2 周。

没有 eval 的 Agent 很难稳定迭代。需要记录：

- 每次模型请求。
- prompt。
- tool call。
- tool result。
- 最终回答。
- 用户反馈。
- token 成本。
- 延迟。
- 错误堆栈。

评估集可以从简单开始：

```txt
evals/
  customer_support.json
  rag_accuracy.json
  tool_calling.json
  safety.json
```

每条 eval 包含：

- 输入。
- 期望行为。
- 禁止行为。
- 评分规则。
- 是否必须调用工具。
- 是否必须引用来源。

阶段产物：

- `/admin/runs` 页面。
- `npm run eval` 命令。
- 每次改 prompt 或换模型，都能跑回归测试。

验收标准：

- 能按模型、用户、Agent、工具筛选运行记录。
- 能看到每次运行的完整 trace。
- eval 能输出通过率和失败原因。

## 13. 阶段 10：产品化与部署

预计时间：1 到 2 周。

部署建议：

- Web/API：Vercel、Fly.io、Render、Railway、AWS ECS 等。
- DB：托管 PostgreSQL。
- Redis：Upstash 或自托管 Redis。
- 文件存储：S3 兼容对象存储。
- Secret：使用平台环境变量或 Secret Manager。

生产必备：

- 用户认证。
- API Key 加密存储。
- Rate limit。
- 计费或额度。
- 模型降级策略。
- 失败重试。
- 数据备份。
- 管理后台。

验收标准：

- 生产环境不暴露密钥。
- 服务重启后任务状态不丢失。
- 能限制单用户调用频率和成本。
- 有基础备份和恢复方案。

## 14. MVP 范围

第一版不要追求完整平台，先完成以下功能：

- 用户能登录。
- 能创建一个 Agent。
- Agent 有 system prompt。
- 可选择模型厂商和模型。
- 支持流式聊天。
- 支持三个工具。
- 支持上传文档并问答。
- 后台能查看运行记录。
- 有 20 条 eval 测试用例。

做到这一步，就已经是一个真正的 Agent 应用雏形，而不是简单的 API 调用 demo。

## 15. 推荐项目结构

```txt
ai-agent-app/
  apps/
    web/
    api/
  packages/
    llm/
    agent-runtime/
    tools/
    rag/
    evals/
    shared/
  prisma/
  docker-compose.yml
  .env.example
```

如果仓库规模较小，也可以先使用单体结构：

```txt
src/
  app/
  api/
  llm/
  agents/
  tools/
  rag/
  memory/
  workflows/
  observability/
  db/
```

## 16. 推荐实现顺序

1. 做一个单模型聊天。
2. 加 streaming。
3. 抽象 provider。
4. 接入三个模型厂商。
5. 加 tool calling。
6. 做 Agent loop。
7. 加 RAG。
8. 加记忆。
9. 加 workflow。
10. 加权限、审计、eval、监控。
11. 做管理后台。
12. 部署上线。

## 17. 学习资料优先级

建议按这个顺序学习：

1. HTTP、TypeScript、Node.js。
2. OpenAI Responses API 与 tool calling。
3. Anthropic Messages API 与 tool use。
4. Gemini OpenAI compatibility。
5. Mistral function calling。
6. JSON Schema。
7. RAG 和向量数据库。
8. Agent loop 和 workflow engine。
9. Eval、observability、安全治理。
10. 部署和成本优化。

## 18. 官方文档参考

- OpenAI Responses API: https://platform.openai.com/docs/api-reference/responses
- OpenAI Agents SDK: https://platform.openai.com/docs/guides/agents-sdk/
- OpenAI Tools: https://platform.openai.com/docs/guides/tools
- Anthropic Tool Use: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview
- Google Gemini OpenAI Compatibility: https://ai.google.dev/gemini-api/docs/openai
- Mistral Function Calling: https://docs.mistral.ai/capabilities/function_calling

