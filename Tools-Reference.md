# 工具参考

本文档详细介绍 multi-cloud-docs-search 提供的所有 MCP 工具。

## 概览

所有工具的第一个参数都是 `provider`（云厂商标识），用于指定要查询的云厂商。

| 工具 | 用途 |
|------|------|
| `list_products` | 获取产品文档列表 |
| `get_document_toc` | 获取文档目录结构 |
| `search_documents` | 搜索文档正文内容 |
| `get_page_metadata` | 获取页面元信息 |
| `get_page_content` | 获取页面 Markdown 正文 |
| `get_product_price` | 获取产品价格信息 |

---

## list_products

获取云厂商的产品文档列表。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `keyword` | string | ❌ | 关键词过滤（空格分词，AND 逻辑） |
| `page` | number | ❌ | 页码（默认 1） |
| `pageSize` | number | ❌ | 每页数量（默认 20） |

### 返回

```typescript
{
  items: Product[],
  total: number,
  page: number,
  pageSize: number,
  hasMore: boolean
}
```

### 示例

```typescript
// 获取全部产品
list_products({ provider: "aliyun" })

// 关键词过滤
list_products({ provider: "aliyun", keyword: "ecs 云服务器" })

// 分页
list_products({ provider: "aliyun", page: 2, pageSize: 10 })
```

---

## get_document_toc

获取指定产品的文档目录结构。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `productId` | string | ✅ | 产品 ID |
| `keyword` | string | ❌ | 关键词过滤 |
| `page` | number | ❌ | 页码（默认 1） |
| `pageSize` | number | ❌ | 每页数量（默认 50） |

### 返回

```typescript
{
  items: TocItem[],
  total: number,
  page: number,
  pageSize: number,
  hasMore: boolean
}
```

### 示例

```typescript
// 获取天翼云电脑文档目录
get_document_toc({ provider: "ctyun", productId: "10027004" })

// 关键词过滤
get_document_toc({ provider: "aliyun", productId: "ecs", keyword: "计费" })
```

---

## search_documents

在指定产品的文档中搜索关键词。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `productId` | string | ✅ | 产品 ID |
| `keyword` | string | ✅ | 搜索关键词 |

### 返回

```typescript
SearchResult[]

interface SearchResult {
  title: string;
  pageId: string;
  snippet: string;
}
```

### 示例

```typescript
search_documents({ provider: "tencent", productId: "213", keyword: "CVM 价格" })
```

### 搜索技巧

- 使用宽泛关键词：如"计费"、"价格"、"规格"
- 避免过于具体：如"4C8G 价格"可能搜不到
- 系统会自动尝试去除规格词后重搜（如"4C8G"→"4核 8GB"）

---

## get_page_metadata

获取文档页面的元信息，包括标题和内容路径。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `pageId` | string | ✅ | 页面 ID |

### 返回

```typescript
{
  title: string,
  contentPath: string  // 用于 get_page_content
}
```

### 示例

```typescript
get_page_metadata({ provider: "aliyun", pageId: "/zh/ecs/user-guide/what-is-ecs" })
```

---

## get_page_content

获取文档页面的 Markdown 正文内容。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `contentPath` | string | ✅ | 内容路径（来自 get_page_metadata） |

### 返回

Markdown 格式的字符串。

### 示例

```typescript
get_page_content({ provider: "aliyun", contentPath: "https://help.aliyun.com/zh/ecs/user-guide/what-is-ecs" })
```

### 注意事项

- 必须先调用 `get_page_metadata` 获取 `contentPath`
- 不要自己构造 URL，必须使用返回的 `contentPath`

---

## get_product_price

获取云厂商的产品价格信息。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `provider` | string | ✅ | 云厂商标识 |
| `productId` | string | ❌ | 产品 ID |
| `quick` | boolean | ❌ | 快速模式，只返回定价页 URL |

### 返回

```typescript
{
  provider: string,
  name: string,
  prices: PriceItem[],
  dataStatus: "complete" | "partial" | "no_price" | "no_data",
  message?: string,
  pricingPageUrl?: string
}
```

### 示例

```typescript
// 快速获取定价页 URL
get_product_price({ provider: "deepseek", quick: true })

// 获取详细价格
get_product_price({ provider: "ctyun", productId: "10026730" })

// 搜索文档找价格
get_product_price({ provider: "aliyun", productId: "ecs" })
```

### dataStatus 说明

| 值 | 含义 |
|----|------|
| `complete` | 价格数据完整 |
| `partial` | 部分价格数据 |
| `no_price` | 文档中未找到价格 |
| `no_data` | 无数据 |

---

## 下一步

- ☁️ [云厂商支持](Supported-Providers) — 查看各厂商详情
- 💰 [价格获取指南](Price-Guide) — 价格查询技巧
- 🔧 [常见问题](FAQ) — 故障排除
