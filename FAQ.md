# 常见问题

## 安装配置

### 安装后工具不生效？

检查 MCP 配置文件格式是否正确，确保 JSON 没有语法错误。配置后需要重启客户端。

### 国内网络慢怎么办？

设置 npm 镜像加速：

```bash
npm config set registry https://registry.npmmirror.com/
```

### 如何更新到最新版本？

使用 `@latest` 标签会自动更新：

```json
{
  "args": ["-y", "multi-cloud-docs-search@latest"]
}
```

## 使用问题

### `getDocumentToc` 返回空？

可能原因：
- 厂商文档站改版或 API 变化
- 产品 ID 不正确

建议检查产品 ID 是否正确，或尝试 `list_products` 重新获取。

### `getPageContent` 返回空或 HTML？

可能原因：
- 页面为 SPA 渲染，无法直接获取静态内容
- contentPath 格式不正确

建议检查厂商适配器说明，确认 contentPath 格式。

### `getProductPrice` 返回 `dataStatus: "no_price"`？

厂商文档中可能不直接列出价格。可以尝试：

1. 使用 `get_product_price(quick=true)` 获取定价页 URL
2. 使用 `search_documents` 搜索"价格"、"计费"等关键词
3. 使用 `get_document_toc` 浏览目录查找"计费说明"章节

### 搜索不到结果？

- 使用更宽泛的关键词（如"计费"而不是"4C8G 价格"）
- 系统会自动尝试去除具体规格词后重搜
- 确认产品 ID 正确

## 技术问题

### MCP 无响应？

可能原因是 stdout 被 `console.log` 污染。MCP 协议使用 stdout 通信，生产代码中应使用 `console.error` 而非 `console.log`。

### 中文乱码？

部分厂商（如天翼云）使用 GBK 编码，系统会自动检测并转换。如果仍有乱码，请提交 Issue。

### 编译错误 `not assignable to type`？

适配器返回类型与基类签名不匹配。检查返回类型是否符合基类定义。

## 功能限制

### 支持哪些客户端？

Claude Code、Cursor、Windsurf 等支持 MCP 协议的工具均可使用。

### 支持哪些云厂商？

目前支持 14 个云厂商，详见 [云厂商支持](Supported-Providers)。

### 价格数据准确吗？

价格数据来自各厂商官方 API 或定价页面，仅供参考。实际价格以官网为准。

## 反馈

遇到问题或建议，欢迎在 GitHub 提交 Issue 或 Pull Request。

---

## 下一步

- 🤝 [贡献指南](Contributing) — 参与项目开发
- 🏗 [架构说明](Architecture) — 了解设计原理
