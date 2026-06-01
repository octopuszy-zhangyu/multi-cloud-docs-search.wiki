# 架构说明

multi-cloud-docs-search 采用适配器架构，支持多个云厂商的文档搜索与价格获取。

## 设计理念

**一个文件一个职责。** 适配器只关注"如何获取该厂商的数据"，不关注"数据如何被 MCP 工具消费"。

## 项目结构

```
src/
├── stdio.ts              # MCP Server 主入口
├── types.ts              # 类型定义
├── adapters/
│   ├── index.ts          # 适配器工厂
│   ├── base.ts           # 抽象基类 + 共享类型
│   └── *.ts              # 各厂商适配器
└── utils/
    └── html-to-md.ts     # HTML 转 Markdown
```

## 核心架构

### MCP 工具层 (stdio.ts)

- 工具注册、参数校验、响应格式化
- 统一错误处理
- contentPath URL 补全

### 适配器层 (adapters/)

每个适配器实现 6 个抽象方法：

| 方法 | 用途 |
|------|------|
| `listProducts` | 获取产品文档列表 |
| `getDocumentToc` | 获取文档目录 |
| `searchDocuments` | 搜索文档 |
| `getPageMetadata` | 获取页面元信息 |
| `getPageContent` | 获取 Markdown 正文 |
| `getProductPrice` | 获取产品价格 |

### 基类 (base.ts)

提供可重用的工具方法：

| 方法 | 用途 |
|------|------|
| `filterByKeywords` | 空格分词 AND 逻辑过滤 |
| `paginate` | 数组分页包装 |
| `paginateProducts` | 过滤 + 分页快捷方法 |
| `determineDataStatus` | 判断价格数据完整性 |
| `makePriceResult` | 构造 PriceResult |
| `parseMarkdownTable` | 解析 Markdown 表格 |
| `fetchWithRetry` | 网络请求（自动重试 2 次） |

## 数据流

```
AI 助手 → MCP 协议 → stdio.ts → 适配器工厂 → 具体适配器 → 云厂商 API
                                                          ↓
AI 助手 ← MCP 协议 ← stdio.ts ← 适配器工厂 ← 具体适配器 ← 云厂商 API
```

## 调用规范

### 先目录，后搜索

优先使用 `get_document_toc` 浏览目录，迫不得已再使用 `search_documents`。

### metadata → content 不可颠倒

必须先调用 `get_page_metadata` 获取 `contentPath`，再传给 `get_page_content`，不能跳过 metadata 构造 URL。

### 并行调用

无依赖的调用应并行执行：

```typescript
const [toc, price] = await Promise.all([
  adapter.getDocumentToc(productId),
  adapter.getProductPrice(productId),
]);
```

## 错误处理

### 适配器层

- 网络请求用基类 `fetchWithRetry`（自动重试 2 次）
- 数据解析用 try/catch 包裹
- 空结果返回空数组/空对象

### MCP 工具层

- 所有工具用 try/catch 包裹整个业务逻辑
- 异常返回标准错误 JSON：`{ error, message, provider, suggestion }`

## 价格获取架构

各厂商价格获取方式不同，适配器自行实现：

- **API 查询型**：天翼云、阿里云、腾讯云、华为云 — 调用官方价格计算器 API
- **文档解析型**：DeepSeek、MiniMax、Kimi — 从定价页面提取
- **混合型**：火山引擎、阿里云百炼 — API + 文档结合

---

## 下一步

- 🤝 [贡献指南](Contributing) — 如何新增适配器
- 🔧 [常见问题](FAQ) — 故障排除
