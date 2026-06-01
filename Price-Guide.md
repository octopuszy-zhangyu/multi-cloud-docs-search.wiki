# 价格获取指南

multi-cloud-docs-search 支持通过多种方式获取云厂商产品价格信息。

## 价格获取流程

推荐的价格查询流程：

1. **优先 `get_product_price(quick=true)`** — 已知产品 ID 时，直接获取定价页面 URL
2. **`search_documents` 搜宽泛关键词** — 用"价格"、"计费"等关键词搜索文档
3. **`get_product_price` 回退** — 文档找不到价格时调用

## 各厂商价格获取方式

| 厂商 | 方式 | 说明 |
|------|------|------|
| 天翼云 | 内部价格计算器 API | ECS 规格精确询价 + 云电脑组件价格查询 |
| 阿里云 | 价格计算器 API | ECS 实例/系统盘/数据盘/带宽价格 |
| 火山引擎 | GetTable API | 通过 SSR 定价页面获取完整定价表格 |
| 腾讯云 | CVM API | 并行查询多地域实例配置和价格 |
| 华为云 | export/productlist API | 支持 100+ 产品 |
| DeepSeek | 定价文档解析 | 直接从定价页面提取 |
| MiniMax | 定价文档解析 | 直接从定价页面提取 |
| Kimi | 定价文档解析 | 直接从定价页面提取 |
| 阿里云百炼 | 文档 API | 从文档中解析价格 |
| 智谱 GLM | 定价页 SPA | 定价页为 SPA，推荐 quick 模式 |
| 移动云 | 文档价格页面 | 待完善 |
| 联通云 | 文档价格页面 | 待完善 |
| 百度云 | 产品页内嵌数据 | 待完善 |

## 使用示例

### 快速获取定价页 URL

```typescript
// DeepSeek
get_product_price({ provider: "deepseek", quick: true })
// 返回：{ pricingPageUrl: "https://platform.deepseek.com/pricing" }

// 天翼云 ECS
get_product_price({ provider: "ctyun", productId: "10026730", quick: true })
```

### 获取详细价格数据

```typescript
// 天翼云 ECS 价格（通过价格计算器 API）
get_product_price({ provider: "ctyun", productId: "10026730" })

// 阿里云 ECS 价格（实例 + 系统盘 + 数据盘 + 带宽）
get_product_price({ provider: "aliyun", productId: "ecs" })

// 火山引擎 ECS 价格
get_product_price({ provider: "volcengine", productId: "6396" })

// 腾讯云 CVM 价格
get_product_price({ provider: "tencent", productId: "213" })

// 华为云全产品价格
get_product_price({ provider: "huawei" })

// DeepSeek 定价
get_product_price({ provider: "deepseek" })
```

## 价格过滤

`get_product_price` 支持 `keyword` 参数进行过滤：

```typescript
// 过滤 ECS 价格
get_product_price({ provider: "huawei", productId: "ecs", keyword: "通用型 8核" })
```

### 过滤规则

1. **AND 逻辑** — 空格分词，每个词必须匹配
2. **计费模式近义词** — `"按量"` 匹配 按量/按需/按量计费/按需计费/后付费/postpaid/hourly/日单价；`"包年包月"` 匹配 包年包月/包月/包年/预付费/prepaid/monthly/yearly
3. **规格自动扩展** — 精确匹配为空时自动尝试变体（如 `"4C8G"` → `["4核", "8GB"]`）

## 返回格式

```typescript
{
  provider: "ctyun",
  name: "天翼云",
  prices: [
    {
      productName: "通用型 8C16G",
      billingMode: "包月",
      price: 500.00,
      unit: "元/月",
      region: "华东1",
      componentType: "VM"
    }
  ],
  dataStatus: "complete",  // complete | partial | no_price | no_data
  updateDate: "2025-01-01",
  message: "价格仅供参考，实际以官网为准"
}
```

### dataStatus 说明

| 值 | 含义 |
|----|------|
| `complete` | 价格数据完整 |
| `partial` | 部分价格数据 |
| `no_price` | 文档中未找到价格 |
| `no_data` | 无数据 |

## 搜索技巧

如果 `get_product_price` 返回 `dataStatus: "no_price"`，可以尝试：

1. 用 `search_documents` 搜索"价格"、"计费"、"定价"等宽泛关键词
2. 用 `get_document_toc` 浏览目录查找"计费说明"、"价格说明"等章节
3. 用 `get_product_price(quick=true)` 获取定价页 URL，手动查看

---

## 下一步

- 🛠 [工具参考](Tools-Reference) — 查看所有工具
- 🔧 [常见问题](FAQ) — 故障排除
