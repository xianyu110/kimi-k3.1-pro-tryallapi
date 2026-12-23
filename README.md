# Kimi K3.1 Pro API 调用教程：用 TryAllAPI 做 OpenAI 兼容对话接入

> **Kimi K3.1 Pro**（TryAllAPI 模型 ID：`kimi-k3.1-pro`）Kimi K3.1 Pro 是全新 K3.1 系列的第一个模型，也是迄今能力最强的 3 万亿级参数模型，支持 100 万上下文。K3.1 Pro 在代码、3D 创作、金融研究和其他长程 Agent 能力上的提升尤为显著。价格接口标签为「对话、思考、工具、识图」。本文记录如何通过聚合站 **[TryAllAPI](https://tryallapi.com/)**，从模型广场 / 价格页选型、读基价与分组倍率，到 `POST /v1/chat/completions` 的完整接入流程。价格与分组倍率取数 **2026-11-05（北京）**，**以页面实时为准**；示例仅为请求形态说明，未跑通真实长任务计费。

> 📊 **实测汇总**：本文模型 `kimi-k3.1-pro` 的实时价格、分组倍率与模型广场实操截图核验见 [tryallapi-hub 专页](https://xianyu110.github.io/tryallapi-hub/models/kimi-k3.1-pro.html)；全部 278 个在架模型目录见 [全模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)。

**Keywords:** Kimi K3.1 Pro · kimi-k3.1-pro · TryAllAPI · OpenAI 兼容 · `/v1/chat/completions` · Moonshot

---

## 目录

- [一、为什么用聚合站调 Kimi](#一为什么用聚合站调-Kimi)
- [二、在价格页 / 模型广场找到 Kimi K3.1 Pro](#二在价格页--模型广场找到-Kimi-K3.1-Pro)
- [三、模型怎么选：与相邻档对照](#三模型怎么选与相邻档对照)
- [四、价格怎么读](#四价格怎么读)
- [五、调用流程：Key → Base URL → chat/completions](#五调用流程key--base-url--chatcompletions)
- [六、curl / SDK 最小示例](#六curl--sdk-最小示例)
- [七、常见注意](#七常见注意)
- [FAQ](#faq)
- [八、小结与试用入口](#八小结与试用入口)

---

## 一、为什么用聚合站调 Kimi

Moonshot 官方提供 OpenAI 兼容端点。只用 Kimi、要官方发票与支持，直连即可；如果项目里还要在 GPT、Claude、Gemini 之间切换，聚合站更省事：

1. **统一鉴权**：一个 Bearer Key，切换 `model` 字段即可试不同模型；
2. **OpenAI 兼容形态**：Base URL 固定为 `https://tryallapi.com/v1`，Cursor / Dify / 各类 SDK 改地址即可；
3. **模型广场可对照**：标签、分组倍率、端点类型一目了然。

注意：官方端点与聚合至少两套 `base_url`，每个环境只保留一个来源，避免「本地通、CI 401」。注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 二、在价格页 / 模型广场找到 Kimi K3.1 Pro

打开 [价格页](https://tryallapi.com/pricing) 或模型广场，按供应商 **Moonshot**、类型 **对话**、关键词 `kimi-k3.1-pro` 筛选。详情卡截图如下：

![Kimi K3.1 Pro 模型广场详情卡：模型 ID、API 与分组价格](docs/model-square.png)

详情卡要点（取自价格接口 2026-11-05（北京） 快照）：

| 字段 | 内容 |
| --- | --- |
| **模型 ID** | `kimi-k3.1-pro` |
| **供应商** | Moonshot |
| **标签** | 对话、思考、工具、识图 |
| **端点类型** | `openai`（对话主路径：`POST /v1/chat/completions`） |
| **可用分组** | Kimi-1、Kimi-2、Self-Deployed-1、Self-Deployed-2、Self-Deployed-3 |
| **计费** | 按量（token） |

文中 UI 品牌可能显示为模型广场 / 第三方壳，实际对接产品以 [TryAllAPI](https://tryallapi.com/) 控制台与价格页为准。

---

## 三、模型怎么选：与相邻档对照

只根据价格接口可见信息做对照，**不编造未出现的能力差异**。基价按价格接口换算（$/1M，未乘分组倍率）：

| 模型 ID（可见） | 基价 输入 / 输出 / 缓存读 | 怎么理解 |
| --- | --- | --- |
| **`kimi-k3.1-pro`** | $2 / $10 / $0.2 | 本文主线：Kimi K3.1 Pro；见上文描述 |
| `kimi-k3` | $3 / $15 / $0.3 | 上一代 K3 旗舰；更高基价对照 |
| `kimi-k2.6` | $0.95 / $4 / $0.16 | 同厂商 K2.x 档；更低基价对照 |
| `kimi-k2.5` | $0.6 / $3.15 / $0 | 同厂商 K2.x 档；更低基价对照 |
| `kimi-k2.7-code` | $0.95 / $4 / $0.19 | 编码向可见 ID；更低基价对照 |

实务上：经 TryAllAPI 调用统一写精确字符串 `kimi-k3.1-pro`；遇限流或分组无货，再在同厂商可见 ID 之间切换，而不是改 Base URL。

---

## 四、价格怎么读

对话模型常见公式：**≈ 基价 × 分组倍率**（以控制台为准）。取数快照：**2026-11-05（北京）**；**以页面实时为准**。

换算约定：基价输入 $= model_ratio×2；输出 $= 输入×completion_ratio；缓存读 $= 输入×cache_ratio；缓存创建（若有）= 输入×cache_creation_*_ratio。分组估价 = 基价 × group_ratio。

### 基价（每百万 tokens，由价格接口换算）

| 计费项 | 基价（$/1M，未乘分组） |
| --- | --- |
| 输入 | **$2** |
| 输出 | **$10** |
| 缓存读 | **$0.2** |
| 缓存创建 | **$2** |

公开接口按 **基价 × group_ratio** 估算即可；**实际扣费以控制台为准**。

本模型快照含缓存创建倍率（cache_creation_ratio）。广场描述提到长上下文与 Agent 相关能力；具体参数边界以价格页与控制台为准，本文不引用基准分数。

### 分组价格估算（基价 × group_ratio，$/1M）

| 分组 | group_ratio | 输入估 | 缓存读估 | 输出估 | 缓存创建估 |
| --- | --- | --- | --- | --- | --- |
| **Self-Deployed-1** | 0.66 | ≈ $1.32 | ≈ $0.132 | ≈ $6.6 | ≈ $1.32 |
| Self-Deployed-2 | 1.1 | ≈ $2.2 | ≈ $0.22 | ≈ $11 | ≈ $2.2 |
| Kimi-1 | 1.65 | ≈ $3.3 | ≈ $0.33 | ≈ $16.5 | ≈ $3.3 |
| Self-Deployed-3 | 1.65 | ≈ $3.3 | ≈ $0.33 | ≈ $16.5 | ≈ $3.3 |
| Kimi-2 | 2.42 | ≈ $4.84 | ≈ $0.484 | ≈ $24.2 | ≈ $4.84 |

**最终扣费以控制台流水为准**。卡片展示价取自最低 `group_ratio` 分组 **Self-Deployed-1**（与定价页公开数字一致）。

---

## 五、调用流程：Key → Base URL → chat/completions

```text
控制台创建 API Key（选本模型 enable_groups 中的分组）
  → Base URL = https://tryallapi.com/v1
  → POST /v1/chat/completions   （model=kimi-k3.1-pro）
  → 读 choices[0].message.content（或流式 delta）
```

建议：

- **超时**：长输出 / 思考模式建议开流式并调高 timeout；
- **密钥**：只放环境变量（如 `TRYALLAPI_KEY`），勿提交仓库；
- **端点类型**：价格接口标注端点类型：`openai`。本文以 OpenAI 兼容 `chat/completions` 为主，其它端点以站点说明为准。

---

## 六、curl / SDK 最小示例

占位 Key `sk-xxx`（**不要**填入真实 Key）。

### 1）OpenAI 兼容 chat/completions

```bash
curl -sS https://tryallapi.com/v1/chat/completions \
  -H 'Authorization: Bearer sk-xxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "kimi-k3.1-pro",
    "messages": [
      {"role": "user", "content": "把这份多步调研任务拆成可执行的验收清单（不超过 8 条）"}
    ]
  }'
```

### 2）Python（OpenAI SDK）

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-xxx",  # 建议改为读取环境变量
    base_url="https://tryallapi.com/v1",
    timeout=180,
)

r = client.chat.completions.create(
    model="kimi-k3.1-pro",
    messages=[{"role": "user", "content": "用三句话说明如何给这段多步 agent 工作流写回归用例。"}],
)
print(r.choices[0].message.content)
```

Cursor：Settings → Models → OpenAI API Key + Override Base URL `https://tryallapi.com/v1` → 自定义模型 `kimi-k3.1-pro`。Dify：OpenAI-API-compatible，endpoint 填 `https://tryallapi.com/v1`。

---

## 七、常见注意

1. **模型名**：请求体 `"model"` 必须写广场上的精确 ID `kimi-k3.1-pro`（含连字符 / 点号，大小写敏感）；写混成简称或漏掉后缀容易 404。
2. **基价 × 倍率**：估算用价格接口快照；峰谷 / 促销字段若页面另有说明，以控制台为准。
3. **分组**：403 多为分组无货，换 `enable_groups` 里其他分组；低倍率分组先抽检质量与延迟。
4. **报错速查**：401 查 Bearer / 令牌；404 确认模型名且 base_url 含 `/v1`；429 退避或换分组。
5. **合规**：第三方聚合不是 Moonshot 官方服务，敏感代码先看条款。

---

## FAQ

### Kimi K3.1 Pro 的模型 ID 是什么？

TryAllAPI 上是 **`kimi-k3.1-pro`**。请求体 `"model"` 填该字符串。

### TryAllAPI 的对话 endpoint 是什么？

- Base URL：`https://tryallapi.com/v1`
- 对话：`POST /v1/chat/completions`
- 价格接口标注端点类型：`openai`。本文以 OpenAI 兼容 `chat/completions` 为主，其它端点以站点说明为准。

### 基价大概是多少？

按 2026-11-05（北京） 价格接口快照：输入约 $2 / 输出约 $10 / 缓存读约 $0.2 / 缓存创建约 $2（$/1M，未乘分组）。再 × `group_ratio` 得分组估价；**以页面实时为准**。

### 如何试用 TryAllAPI？

站点首页：[https://tryallapi.com/](https://tryallapi.com/)；注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 八、小结与试用入口

把 Kimi K3.1 Pro 接到业务里，核心是：**在价格页确认 model id 与 OpenAI 兼容 Base URL → 读懂基价 × 分组倍率 → 用 chat/completions 先跑通非流式 ping，再开流式 / 接工具调用**。

| 资源 | 链接 |
| --- | --- |
| TryAllAPI 首页 | [https://tryallapi.com/](https://tryallapi.com/) |
| 注册试用（aff） | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) |
| 实测汇总（本文模型） | [tryallapi-hub · kimi-k3.1-pro](https://xianyu110.github.io/tryallapi-hub/models/kimi-k3.1-pro.html) |
| 价格页 | [tryallapi.com/pricing](https://tryallapi.com/pricing) |

价格取数 2026-11-05（北京），以页面实时为准。

---

## License

本文档以个人接入笔记形式发布，示例代码可自由复用。截图与模型广场文案归原平台；价格以实时页面为准。TryAllAPI 为第三方聚合，非 Moonshot 官方产品。
