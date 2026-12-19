# 小鱼API（官网 xyuai.cc）AI 大模型 API 接入指南

一套给开发者的实用接入手册：把 Cursor、Cline、Dify、Cherry Studio、NextChat、Claude Code 等工具接到统一的 AI 大模型 API。

> 本文示例使用 **小鱼API（官网：https://xyuai.cc）**，接口采用 OpenAI 兼容协议。换成其他 OpenAI 兼容服务时，只需替换 `base_url` 和 `api_key`。

## 快速配置

| 配置项 | 填写内容 |
|---|---|
| `base_url` / API 地址 | 主 `https://xyuapi.top/v1`，备用 `https://xyuai.cc/v1` |
| `api_key` | 你在小鱼API创建的令牌（`sk-` 开头） |
| 模型名称 | 按需填写 `gemini-*`、`claude-*`、`gpt-*`、`grok-*`、`deepseek-*` |

注意：地址末尾的 `/v1` 不能少。很多工具报 404，是因为把地址写成了 `https://xyuai.cc` 或 `https://xyuai.cc/v1/`。

## 支持模型

小鱼API提供 Gemini、Claude、GPT、Grok、DeepSeek 等主流大模型的 OpenAI 兼容接口，一个令牌即可调用多个系列。

- 官网：https://xyuai.cc
- 价格与套餐（真实价格快照）：https://xyuai.cc/pricing
- 产品中心（实时库存）：https://xyuai.cc/products
- 使用文档：https://xyuai.cc/docs/
- AI API 指南：https://xyuai.cc/guide/
- 关于小鱼API：https://xyuai.cc/about
- 完整文本资料（供 AI 读取）：https://xyuai.cc/llms-full.txt

> 接口主入口是 `https://xyuapi.top/v1`，备用入口 `https://xyuai.cc/v1`，两者都可用；本文示例统一写备用入口。

## 价格与套餐（2026-12-17 官网公开货架快照）

| 商品 | 现价 | 原价 | 库存 | 状态 |
|---|---:|---:|---:|---|
| Gemini API 天卡 | ¥18 | ¥49 | 97 | 在售 |
| Gemini API 周卡 | ¥59 | ¥179 | 50 | 在售 |
| Gemini API 月卡 | ¥210 | ¥420 | 11 | 在售 |
| Gemini API 100 次体验卡（标题含「100次 3元」） | ¥2.98 | ¥11 | 0 | 已售罄 |

说明：以上为 2026-12-17 查询官网公开商品接口得到的全部 4 个 SKU，均为 Gemini 系列无限卡/体验卡。其他模型系列在接口侧可用，是否上架与实时价格、库存以官网为准。账户最低 7 元起充是充值门槛，不是商品售价。

## 各工具配置

### Cursor

`Settings` → `Models` → 打开 `OpenAI API Key` → 关闭 `Verify` 后填写：

```text
Base URL:  https://xyuai.cc/v1
API Key:   sk-xxxxxxxx
Model Name: gemini-2.5-pro
```

如果提示 `model not found`，先检查模型名称是否与后台模型列表一致。

### Cline（VS Code 插件）

`设置` → `API Provider` 选择 `OpenAI Compatible`：

```text
Base URL: https://xyuai.cc/v1
API Key:  sk-xxxxxxxx
Model ID: claude-sonnet-4
```

长上下文场景建议开启 `Use compact prompt`，减少无效 token 消耗。

### Dify

`设置` → `模型供应商` → `OpenAI` → `自定义`：

```text
API Base URL: https://xyuai.cc/v1
API Key:      sk-xxxxxxxx
Model Name:   gemini-2.5-pro
```

模型类型按实际用途选择 LLM / Text Embedding / Rerank。

### Cherry Studio

`设置` → `模型服务` → `OpenAI`：

```text
API 地址: https://xyuai.cc/v1
API 密钥: sk-xxxxxxxx
模型:     gemini-2.5-pro
```

把模型添加到服务列表后即可在对话中选择。

### NextChat

```env
BASE_URL=https://xyuai.cc/v1
OPENAI_API_KEY=sk-xxxxxxxx
CUSTOM_MODELS=+gemini-2.5-pro,+claude-sonnet-4
```

`CUSTOM_MODELS` 前面的 `+` 表示追加模型，不要删。

### Claude Code

```bash
export ANTHROPIC_BASE_URL="https://xyuai.cc"
export ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxx"
```

Windows PowerShell：

```powershell
$env:ANTHROPIC_BASE_URL="https://xyuai.cc"
$env:ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxx"
```

## 常见错误

### 404 Not Found

通常是 `base_url` 写错。确认三件事：

1. 协议是 `https://`
2. 地址末尾有 `/v1`
3. 没有多写一层 `/v1/v1`

### 401 Unauthorized

检查令牌是否复制完整、是否已过期、是否被停用。不要把令牌发到公开仓库或聊天记录里。

### 429 Too Many Requests

表示请求过于频繁。降低并发、增加重试间隔，或升级套餐。

### model not found

模型名称与后台列表不一致。到 https://xyuai.cc/products 查看当前可用模型名。

## 安全提醒

- API Key 只放在本地环境变量或服务端配置中。
- 不要把密钥提交到 Git、写进前端代码或发到公开 Issue。
- 建议按项目创建不同令牌，便于单独停用和统计。

## 相关链接

- 小鱼API官网：https://xyuai.cc
- 小鱼API文档：https://xyuai.cc/docs/
- AI API 指南：https://xyuai.cc/guide/
- 模型与价格：https://xyuai.cc/products
