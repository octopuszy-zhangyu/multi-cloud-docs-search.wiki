# 贡献指南

感谢你考虑为 multi-cloud-docs-search 贡献代码！

## 开发环境

```bash
git clone https://github.com/octopuszy-zhangyu/multi-cloud-docs-search.git
cd multi-cloud-docs-search
npm install
npm run build    # TypeScript 编译检查
npm run start    # 启动 MCP Server
npm run dev      # 开发模式（文件监听）
```

## 项目结构

```
src/
├── stdio.ts              # MCP Server 主入口
├── types.ts              # 类型定义
├── adapters/
│   ├── index.ts          # 适配器工厂
│   ├── base.ts           # 抽象基类
│   └── *.ts              # 各厂商适配器
└── utils/
    └── html-to-md.ts     # HTML 转 Markdown
```

## 新增适配器

### 检查清单

- [ ] 实现全部 6 个抽象方法
- [ ] `listProducts` / `getDocumentToc` 返回 `PaginatedResult`
- [ ] `searchDocuments` 返回 `SearchResult[]`
- [ ] `getPageMetadata` 返回 `PageMetadata`
- [ ] `getPageContent` 返回 Markdown 字符串
- [ ] `getProductPrice` 返回 `PriceResult`（含 dataStatus）
- [ ] 利用基类 `filterByKeywords`、`paginate`、`paginateProducts`、`makePriceResult`
- [ ] 自行实现 `parsePriceTable`（各厂商格式不同）
- [ ] 在 `adapters/index.ts` 注册
- [ ] 在 `stdio.ts` instructions 中添加厂商说明
- [ ] 更新 CLAUDE.md 厂商列表和价格策略表

### 步骤

1. 在 `src/adapters/` 下创建新文件（如 `qingcloud.ts`）
2. 继承 `CloudDocAdapter` 抽象基类
3. 实现 6 个抽象方法
4. 在 `adapters/index.ts` 中注册
5. 编译检查：`npm run build`
6. 功能测试：调用各工具验证

### 适配器规范

**返回类型必须严格匹配基类签名：**

| 方法 | 返回类型 |
|------|---------|
| `listProducts` | `PaginatedResult<Product>` |
| `getDocumentToc` | `PaginatedResult<TocItem>` |
| `searchDocuments` | `SearchResult[]` |
| `getPageMetadata` | `PageMetadata` |
| `getPageContent` | `string` |
| `getProductPrice` | `PriceResult` |

**contentPath 规范：**

| 类型 | 说明 |
|------|------|
| 相对路径 | 在 stdio.ts 中自动补全 URL |
| 完整 URL | 已在 getPageMetadata 补全 |
| 特殊格式 | 如 volcengine 的 `productId/docId`，适配器内部解析 |

## 代码规范

### 导入规范

```typescript
// ✅ 正确
import * as cheerio from "cheerio";
import { htmlToMarkdown } from "../utils/html-to-md.js";
import { CloudDocAdapter, type Product, type TocItem } from "./base.js";

// ❌ 禁止
import { CloudDocAdapter, Product } from "./base.js"; // Product 未用 type
```

### 命名规范

| 类别 | 规范 | 示例 |
|------|------|------|
| 类名 | PascalCase | `CtyunAdapter` |
| 方法/变量 | camelCase | `getDocumentToc` |
| 常量 | UPPER_SNAKE_CASE | `BASE_URL` |
| 类型/接口 | PascalCase | `PriceResult` |
| 文件名 | kebab-case | `ctyun.ts` |

### 禁止模式

| 禁止 | 替代 |
|------|------|
| `as any` | 正确类型定义 |
| `@ts-ignore` / `@ts-nocheck` | 修复类型或类型守卫 |
| `!` 非空断言 | 可选链 `?.` 或类型守卫 |
| `console.log`（生产代码） | `console.error` |
| `any` | `unknown` + 类型守卫 |
| 空 catch 块 | 至少 `console.error` |
| `process.exit()`（库代码） | 抛出错误 |

### 异步编程

- 用 `async/await`，禁止裸 `.then()`/`.catch()`
- 并行请求用 `Promise.all()`，禁止串行 await
- 用基类 `fetchWithRetry`（自动重试 2 次）
- 捕获异常用 `instanceof Error` 判断

## 提交规范

格式：`类型: 简短描述（≤50 字）`

| 类型 | 用途 | 示例 |
|------|------|------|
| `feat` | 新增功能/适配器 | `feat: 新增青云适配器` |
| `fix` | 修复 bug | `fix: 华为云 getDocumentToc 返回类型错误` |
| `refactor` | 重构 | `refactor: 统一适配器返回类型为 PaginatedResult` |
| `style` | 代码风格 | `style: 统一 filterByKeywords 命名` |
| `docs` | 文档更新 | `docs: 更新适配器规范` |
| `chore` | 构建/工具链 | `chore: 升级 typescript 到 5.x` |

## 自我审查清单（commit 前）

- [ ] 编译通过（`npx tsc --noEmit`）
- [ ] 无 `console.log`（生产用 `console.error`）
- [ ] 无 `as any` / `@ts-ignore` / `!` 非空断言
- [ ] 所有函数参数有明确类型注解
- [ ] 新增适配器在 `index.ts` 注册
- [ ] 返回类型符合基类签名
- [ ] 异常路径有 try/catch 处理
- [ ] 价格查询返回了 `dataStatus`
- [ ] PriceItem 无 specification/currency/source/note
- [ ] 用 `makePriceResult(prices, extra?)` 构造
- [ ] 全流程穿测通过

## 验证命令

```bash
# 天翼云完整链路
list_products({ provider: "ctyun" })
get_document_toc({ provider: "ctyun", productId: "10027004" })
search_documents({ provider: "ctyun", productId: "10027004", keyword: "登录" })
get_page_metadata({ provider: "ctyun", pageId: "10028086" })

# 价格获取
get_product_price({ provider: "deepseek" })
get_product_price({ provider: "ctyun", productId: "10026730" })
get_product_price({ provider: "aliyun", productId: "ecs" })
get_product_price({ provider: "tencent", productId: "cvm" })
get_product_price({ provider: "huawei" })
```

## 验证原则

- 每次代码变更后必须执行编译检查 + 核心功能穿测
- 覆盖：≥1 传统云厂商完整链路 + ≥1 AI 厂商链路 + ≥1 价格查询
- 检查返回数据格式符合预期
- 回归测试确保未修改厂商不受影响

---

## 下一步

- 🏗 [架构说明](Architecture) — 了解设计原理
- 🔧 [常见问题](FAQ) — 故障排除
