# 云厂商支持

multi-cloud-docs-search 支持 14 个云厂商，分为传统云和 AI 平台两类。

## 传统云厂商

| provider | 名称 | 产品列表 | 文档搜索 | 价格获取 |
|----------|------|----------|----------|----------|
| ctyun | 天翼云 | ✅ | ✅ | ✅ 价格计算器 API |
| aliyun | 阿里云 | ✅ | ✅ | ✅ 价格计算器 API |
| volcengine | 火山引擎 | ✅ | ✅ | ✅ GetTable API |
| tencent | 腾讯云 | ✅ | ✅ | ✅ CVM API |
| huawei | 华为云 | ✅ | ✅ | ✅ export/productlist API |
| ecloud | 移动云 | ✅ | ✅ | ⚠️ 待完善 |
| cucloud | 联通云 | ✅ | ✅ | ⚠️ 待完善 |
| baidu | 百度云 | ✅ | ✅ | ⚠️ 待完善 |

## AI 平台

| provider | 名称 | 产品列表 | 文档搜索 | 价格获取 |
|----------|------|----------|----------|----------|
| bailian | 阿里云百炼 | ✅ | ✅ | ✅ 文档解析 |
| deepseek | DeepSeek | ✅ | ✅ | ✅ 定价文档 |
| glm | 智谱 GLM | ✅ | ✅ | ✅ 定价页 |
| minimax | MiniMax | ✅ | ✅ | ✅ 定价文档 |
| kimi | 月之暗面 Kimi | ✅ | ✅ | ✅ 定价文档 |

---

## 常用产品 ID

### 天翼云 (ctyun)

| 产品 | productId | 说明 |
|------|-----------|------|
| 天翼云电脑（政企版） | 10027004 | 云电脑文档 |
| 弹性云主机 ECS | 10026730 | ECS 文档 |
| Token 服务 | 11061839 | Token 服务 |

### 阿里云 (aliyun)

| 产品 | productId | 说明 |
|------|-----------|------|
| 云服务器 ECS | ecs | ECS 文档 |
| 百炼 | model-studio | AI 服务 |

### 火山引擎 (volcengine)

| 产品 | productId | 说明 |
|------|-----------|------|
| 云服务器 ECS | 6396 | ECS 文档 |
| 对象存储 TOS | 6349 | TOS 文档 |

### 腾讯云 (tencent)

| 产品 | productId | 说明 |
|------|-----------|------|
| 云服务器 CVM | 213 | CVM 文档 |
| TokenHub | 1823 | Token 服务 |

### 华为云 (huawei)

| 产品 | productId | 说明 |
|------|-----------|------|
| 弹性云服务器 ECS | ecs | ECS 文档 |
| 对象存储 OBS | obs | OBS 文档 |
| MaaS | maas | 模型即服务 |

### 移动云 (ecloud)

| 产品 | productId | 说明 |
|------|-----------|------|
| 云主机 ECS | 706 | ECS 文档 |
| 对象存储 EOS | 729 | EOS 文档 |
| MoMA | 1456 | 运维服务 |

### 联通云 (cucloud)

| 产品 | productId | 说明 |
|------|-----------|------|
| 云服务器 ECS | 128 | ECS 文档 |
| AISP | 2357 | AI 服务平台 |
| AICP | 1398 | AI 计算平台 |

### 百度智能云 (baidu)

| 产品 | productId | 说明 |
|------|-----------|------|
| BML | BML | 机器学习平台 |

### 阿里云百炼 (bailian)

| 产品 | productId | 说明 |
|------|-----------|------|
| 百炼 | model-studio | 模型服务 |

---

## 各厂商特点

### 传统云厂商

**天翼云 (ctyun)**
- API 无需认证
- ECS 价格通过内部价格计算器 API 获取
- 云电脑价格分批并发查询

**阿里云 (aliyun)**
- 文档返回 JSON 目录树
- ECS 价格通过官方价格计算器 API
- 百炼价格从文档解析

**火山引擎 (volcengine)**
- 文档直接返回 Markdown（`MDContent` 字段）
- 价格通过 GetTable API 获取

**腾讯云 (tencent)**
- 文档 SSR 渲染，需 HTML→Markdown 转换
- CVM 价格通过官方 API 并行查询

**华为云 (huawei)**
- 产品列表通过公开 API 获取
- 目录通过 HTML 片段加载
- 价格通过 export/productlist API

**移动云 (ecloud)**
- 首页 SSR 渲染，通过 API 获取产品列表
- 内容通过 API 返回 HTML

**联通云 (cucloud)**
- 首页 HTML 嵌入 JSON 配置
- 文档详情页有反爬机制

**百度智能云 (baidu)**
- 静态 HTML 页面
- 产品列表从首页解析

### AI 平台

**阿里云百炼 (bailian)**
- 托管在阿里云帮助中心
- 目录从 HTML 解析

**DeepSeek**
- Docusaurus 静态站点
- 通过 sitemap.xml 获取目录

**智谱 GLM (glm)**
- Mintlify 站点
- 通过 llms.txt 获取目录

**MiniMax**
- 直接返回 Markdown
- 通过 llms.txt 获取目录

**月之暗面 Kimi (kimi)**
- Mintlify 站点
- 通过 llms.txt 获取目录

---

## 下一步

- 🛠 [工具参考](Tools-Reference) — 了解如何使用这些厂商
- 💰 [价格获取指南](Price-Guide) — 价格查询详情
- 🏗 [架构说明](Architecture) — 适配器设计
