# 快速开始

本指南将帮助你快速配置并使用 multi-cloud-docs-search MCP Server。

## 环境要求

- Node.js >= 18
- 支持 MCP 的客户端（Claude Code、Cursor、Windsurf）

## 安装配置

### 方式一：npm 安装（推荐）

在客户端的 MCP 配置文件中添加：

```json
{
  "mcpServers": {
    "multi-cloud-docs-search": {
      "command": "npx",
      "args": ["-y", "multi-cloud-docs-search@latest"]
    }
  }
}
```

### 方式二：GitHub 安装

```json
{
  "mcpServers": {
    "multi-cloud-docs-search": {
      "command": "npx",
      "args": ["-y", "github:octopuszy-zhangyu/multi-cloud-docs-search"]
    }
  }
}
```

### 国内镜像加速

如果网络较慢，可设置 npm 镜像：

```bash
npm config set registry https://registry.npmmirror.com/
```

## 客户端配置位置

| 客户端 | 配置文件路径 |
|--------|-------------|
| Claude Code | `~/.claude/settings.json` |
| Cursor | `~/.cursor/settings/mcp.json` |
| Windsurf | `~/.windsurf/settings.json` |

## 验证安装

配置完成后，尝试调用工具：

```
list_products({ provider: "aliyun" })
```

如果返回阿里云产品列表，说明安装成功。

## 基本使用流程

### 1. 获取产品列表

```typescript
list_products({ provider: "ctyun" })
```

### 2. 获取文档目录

```typescript
get_document_toc({
  provider: "ctyun",
  productId: "10027004"  // 天翼云电脑
})
```

### 3. 搜索文档

```typescript
search_documents({
  provider: "ctyun",
  productId: "10027004",
  keyword: "登录"
})
```

### 4. 获取页面内容

```typescript
// 先获取元信息
get_page_metadata({
  provider: "ctyun",
  pageId: "10028086"
})

// 再获取正文
get_page_content({
  provider: "ctyun",
  contentPath: "/document/10027004/10028086"
})
```

### 5. 获取产品价格

```typescript
// 快速获取定价页 URL
get_product_price({
  provider: "deepseek",
  quick: true
})

// 获取详细价格数据
get_product_price({
  provider: "ctyun",
  productId: "10026730"
})
```

## 下一步

- 📖 [工具参考](Tools-Reference) — 了解所有可用工具
- ☁️ [云厂商支持](Supported-Providers) — 查看支持的厂商列表
- 💰 [价格获取指南](Price-Guide) — 了解价格查询方式
