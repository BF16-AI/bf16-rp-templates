# bf16.ai 角色扮演 / 小说写作 / TRPG 免费预设与模板库

[English](README.md) · [简体中文](README.zh-CN.md)

面向 SillyTavern、MiniTavern、Tavo、RikkaHub、Kelivo、JanitorAI、Chub.ai、Novelcrafter、Chatbox、Cherry Studio 等 OpenAI 兼容客户端的免费预设、缓存友好型世界书起始模板与小说/跑团提示词库，与 [**bf16.ai**](https://bf16.ai) 线上发布的 5 份官方文件保持 100% 同步。

*注：“bf16”为品牌名称，不代表底层模型数值精度承诺。*

---

## 包含的 5 份同步预设与模板

| 仓库文件 | bf16.ai 线上直链 | 适用客户端 | 使用方式 |
| :--- | :--- | :--- | :--- |
| [`presets/bf16-sillytavern-chat-completion.json`](presets/bf16-sillytavern-chat-completion.json) | [下载 JSON](https://bf16.ai/presets/bf16-sillytavern-chat-completion.json) | SillyTavern | 在 **AI Response Configuration → Chat Completion Presets → Import** 中导入；大世界书场景可将 `openai_max_context` 按需上调至 `1000000`。 |
| [`presets/bf16-mobile-rp-config.json`](presets/bf16-mobile-rp-config.json) | [下载 JSON](https://bf16.ai/presets/bf16-mobile-rp-config.json) | MiniTavern、Tavo、RikkaHub、Kelivo、Chatbox、Cherry Studio | 参考或导入接口地址、推荐模型 ID 及三组实测采样参数（`balanced_rp`、`literary_fiction`、`fast_dialogue`）。 |
| [`templates/bf16-worldbook-lorebook-starter.json`](templates/bf16-worldbook-lorebook-starter.json) | [下载 JSON](https://bf16.ai/templates/bf16-worldbook-lorebook-starter.json) | SillyTavern、Chub.ai、MiniTavern、Tavo、Novelcrafter | 导入到 **World Info / 世界书**；常驻设定与人物口吻固定在提示词前缀，自动命中提示词缓存降低长对话输入成本。 |
| [`templates/bf16-fiction-mystery-outline-prompt.md`](templates/bf16-fiction-mystery-outline-prompt.md) | [下载 Markdown](https://bf16.ai/templates/bf16-fiction-mystery-outline-prompt.md) | Novelcrafter、Cherry Studio、Chatbox、SillyTavern | 将系统提示词与固定 Story Bible / 推理线索表置顶保存，按章套用大纲与 Scene Beat 模板推进连载。 |
| [`templates/bf16-trpg-dm-system-prompt.md`](templates/bf16-trpg-dm-system-prompt.md) | [下载 Markdown](https://bf16.ai/templates/bf16-trpg-dm-system-prompt.md) | SillyTavern、Chatbox、Cherry Studio、MiniTavern、Tavo、JanitorAI、Chub.ai | 粘贴至系统提示词，附带透明检定规则、防抢戏约束与每回合紧凑状态栏，适合百回合以上长跑团。 |

---

## 30 秒极速接入（OpenAI 兼容 3 字段）

在任意 OpenAI 兼容客户端中填入以下三项即可开始使用：

| 配置项 | 填写内容 |
| :--- | :--- |
| **1. API Base URL** | `https://api.bf16.ai/v1` |
| **2. API Key** | `sk-bf16-v1-...` — 前往 [bf16.ai/auth/register](https://bf16.ai/auth/register) 注册后在控制台 API Keys 创建 |
| **3. 模型 ID** | `deepseek/deepseek-v4.1-flash-uncensored`（日常对话与 RP 推荐默认） |

- **特殊地址格式提示**：
  - **JanitorAI** 与 **沉浸式翻译（Immersive Translate）** 需要完整补全地址：`https://api.bf16.ai/v1/chat/completions`。
  - **Cherry Studio** 会自动拼接 `/v1/chat/completions`，API 地址栏请填写 `https://api.bf16.ai`。
- **免安装先试效果**：可直接在浏览器无状态体验 [bf16.ai/playground](https://bf16.ai/playground)。
- **SillyTavern 官方一键扩展**：推荐使用官方扩展 [**BF16-AI/bf16-sillytavern-extension**](https://github.com/BF16-AI/bf16-sillytavern-extension)（在 `Extensions → Install Extension` 中粘贴仓库地址），支持 SillyTavern 1.20+ 原生 Custom Provider 与 1.19.x 预设抽屉。

---

## 实时在线模型与价格速查（2026-12-24 核实自 `/v1/models`）

以下全部 10 项数据均核实自实时接口 [`GET https://api.bf16.ai/v1/models`](https://api.bf16.ai/v1/models)，完整目录与并发档位见 [bf16.ai/models](https://bf16.ai/models) 与 [bf16.ai/pricing](https://bf16.ai/pricing)。

### 智能路由（4 项）

| 模型 ID | 上下文 | 最大输出 | 模态 | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| `bf16/auto` | 1,048,576 | 131,072 | 文本 + 视觉 | 平衡校验分与延迟（按实际路由模型单价计费） |
| `bf16/auto:fast` | 1,048,576 | 131,072 | 文本 + 视觉 | 通用模型中优先低延迟与低输出成本 |
| `bf16/auto:coding` | 1,048,576 | 131,072 | 文本 + 视觉 | 最高工具调用与代码遵循能力 |
| `bf16/auto:reasoning` | 1,048,576 | 131,072 | 文本 + 视觉 | 优先已验证推理能力模型 |

### 开源权重模型（7 项 · 美元 / 1M Tokens）

| 模型 ID | 模型名称 | 上下文 | 最大输出 | 模态 | 输入 | 缓存命中输入 | 输出 | 适用场景 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `deepseek/deepseek-v4.1-flash-uncensored` | DeepSeek V4.1 Flash 1214 (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$0.0765` | `$0.030` | `$0.342` | 日常对话、长世界书 RP、TRPG 跑团 |
| `deepseek/deepseek-v4.1-flash-uncensored-fast` | DeepSeek V4.1 Flash 1214 Fast (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$0.108` | `$0.050` | `$0.405` | 高速流式对话、Galgame 与网页实时翻译 |
| `qwen/qwen4-35b-a3b-uncensored` | Qwen4 35B-A3B (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$0.058` | `$0.02` | `$0.34` | 高性价比草稿、辅助提示词、批量翻译 |
| `zai-org/glm-5.3-flash-uncensored` | GLM-5.3 Flash Vision (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$0.30` | `$0.065` | `$1.12` | 带图片的对话与结构化 JSON 输出，价格低于 GLM-5.3 |
| `zai-org/glm-5.3-uncensored` | GLM-5.3 Flagship (Uncensored) | 1,048,576 | 131,072 | 仅文本 | `$1.35` | `$0.25` | `$4.20` | 悬疑大纲推演、严密 TRPG 规则与复杂推理 |
| `zai-org/glm-5.4-uncensored` | GLM-5.4 (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$2.00` | `$0.28` | `$4.40` | 需要看图的剧情与规则推理；输出比 GLM-5.3 慢 |
| `moonshotai/kimi-k3.1-pro-uncensored` | Kimi K3.1 Pro (Uncensored) | 1,048,576 | 131,072 | 文本 + 视觉 | `$1.95` | `$0.28` | `$6.90` | 长篇文学文笔、章节正文精修、深度世界观构建 |

*\*DeepSeek V4.1 Flash 1214 的 24/7 基础非缓存输入/输出单价（`$0.0765/$0.342`）全天低于 DeepSeek 官方峰时（`$0.30/$1.20`）与谷时（`$0.15/$0.60`）非缓存挂牌价；缓存命中输入（`$0.030/1M`）独立计价，详见[完整比价说明](https://bf16.ai/zh-CN/pricing#pricing-footnote)。*

---

## 15 款客户端 30 秒接入指南

全部客户端目录（已上线 57 款客户端指南）：https://bf16.ai/docs/clients

| 客户端 | 分类 | 接口地址填写 | 官方指南直链 |
| :--- | :--- | :--- | :--- |
| **SillyTavern** | 角色扮演与写作 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/sillytavern |
| **JanitorAI** | 角色扮演与写作 | `https://api.bf16.ai/v1/chat/completions` | https://bf16.ai/docs/clients/janitorai |
| **Chub.ai** | 角色扮演与写作 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/chub-ai |
| **Novelcrafter** | 长篇小说写作 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/novelcrafter |
| **MiniTavern** | 移动端酒馆 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/minitavern |
| **Tavo** | 移动端角色卡 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/tavo |
| **RikkaHub** | 移动端 BYOK | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/rikkahub |
| **Kelivo** | 移动端对话与 RP | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/kelivo |
| **Chatbox** | 桌面与移动端 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/chatbox |
| **Cherry Studio** | 桌面工作台 | `https://api.bf16.ai` *（自动拼接 `/v1/chat/completions`）* | https://bf16.ai/docs/clients/cherry-studio |
| **LobeChat** | Web 与自托管 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/lobechat |
| **Open WebUI** | 自托管工作台 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/open-webui |
| **TypingMind** | Web 与桌面 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/typingmind |
| **Immersive Translate（沉浸式翻译）** | 网页与电子书翻译 | `https://api.bf16.ai/v1/chat/completions` | https://bf16.ai/docs/clients/immersive-translate |
| **LunaTranslator** | Galgame / OCR 翻译 | `https://api.bf16.ai/v1` | https://bf16.ai/docs/clients/lunatranslator |

---

## 常见报错排错指南

- **修复 JanitorAI / Chub.ai 自定义 Proxy 的 404、CORS、流式与世界书截断问题**：
  https://bf16.ai/docs/errors/janitorai-chub-custom-proxy-fix
- **解决沉浸式翻译与 LunaTranslator 的拒答拦截与 HTTP 429 限流报错**：
  https://bf16.ai/docs/errors/translation-plugin-refusal-rate-limit-fix
- 全部排错文档：https://bf16.ai/docs/errors

---

## 隐私与数据留存边界

严格依据 [**bf16.ai 隐私政策**](https://bf16.ai/legal/privacy) 第 2 节（并参阅 [数据处理附录 DPA](https://bf16.ai/legal/dpa) 与 [可接受使用政策 AUP](https://bf16.ai/legal/aup)）：

- **推理提示词与生成正文（留存 0 秒）**：提示词、角色卡、系统指令、工具负载、思维链轨迹及模型补全正文仅在易失性内存（`RAM`）中瞬态转发，绝不写入数据库、对象存储或应用日志，亦不用于模型训练。
- **非正文运维与防滥用元数据（最长滚动保留 90 天）**：仅保留请求 ID、Token 计数、延迟、HTTP 状态码、模型标识、合规拦截类别代码及脱敏 `end_user_hash`，不包含正文内容。
- **财务与记账记录（保留 7 年）**：复式记账额度账本、充值订单、退款记录及预付额度对账单依法留存 7 年，以履行税务与会计档案保存义务。

---

## 创作者算力激励、开源资助与出海应用 B2B 供血

- **创作者算力激励（双轨制：`$20–$50` 首发直充、爆款最高 `$150` + 长期 `5%` 永久 Token 回馈）**：前往 [bf16.ai/zh-CN/creator-grants](https://bf16.ai/zh-CN/creator-grants)（英文及 10 语种同步上线于 [bf16.ai/creator-grants](https://bf16.ai/creator-grants)）页内直接提交作品 URL 即可申请：
  - **轨道 1 · 首发奖励（覆盖不同客户端或新模型可多次申请，欢迎客观指缺点不吹彩虹屁）**：投稿 3 小时后发出首次邮件回执，须在知名公开内容平台保持公开可见满 72 小时并产生一定规模真实自然阅读/播放量后进入人工审核并直充（无阅读量或已删除均不算数）：
    - 图文教程 / 配置清单 / 避坑指南过审送 **`$20` 非现金 API 额度**（按 DeepSeek V4.1 Flash 1214 算约 1.42 亿输入或 3,600 万输出 Token）。
    - 视频实操教程 / 深度实测对比过审送 **`$50` 非现金 API 额度**（约 3.57 亿输入或 9,000 万输出 Token）。
    - 爆款/破圈传播额外激励：最高 **`$150` 纯非现金 API 额度**。
  - **轨道 2 · 长期 `5%` 永久 Token 回馈（人数无上限）**：
    - 附上专属邀请链接（`https://bf16.ai/?ref=<code>`、或在任意客户端文档后拼 `?ref=<code>` 如 `https://bf16.ai/docs/clients/sillytavern?ref=<code>`、或 CLI 命令 `npx bf16ai claude --ref=<code>`，登录后可在 `/zh-CN/creator-grants` 一键复制）。
    - 每名经链接注册并产生真实付费消耗的读者持续为作者带来 **`5%` 永久有效 API 额度**（单名读者上限 `$50`，总人数无上限，结算后 30 天自动入账）。
    - 新读者经链接注册可获得首充奖励，具体条件见推荐计划页面（登录后进入控制台 → 推荐计划）。
  - **资格、红线与社区公约**：严格仅限纯站内非现金 API 推理额度（仅用于 API 推理抵扣，不可兑换现金或对外打款）；仅受理发布于知乎、B站、微信公众号、掘金、小红书（合规干货）、CSDN、博客园、YouTube、X、Threads、Medium、dev.to、Substack、Zenn、Qiita、note、Velog、GitHub 公开活跃项目等知名公开内容平台（明确排除 Rentry 等匿名粘贴站与不知名个人独立小站）且保持公开可见满 72 小时并产生真实自然阅读/播放量的原创干货（无阅读量或已删除均不算数），严禁在 Reddit/Discord/评论区发硬广刷屏，并按规范简要注明含邀请链接或参与创作者算力计划。
- **开源项目算力资助（`$50` 非现金 API 推理额度）**：活跃的开源 AI Agent、CLI、MCP Server、Bot 或创意扩展维护者可申请 `$50` 非现金 API 推理额度，详见 https://bf16.ai/open-source 。
- **出海应用与叙事工作室 B2B 推理基础设施**：面向互动角色/故事 App、互动小说、视觉小说与短剧自动化流水线，提供 `GET /v1/models` 实时可查的商业转售许可（`bf16.commercial_resale_permitted`）、多路由容灾与高并发档位，详见 https://bf16.ai/enterprise 。

---

## 开源协议

[MIT](LICENSE)
