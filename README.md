<div align="center">
  <img alt="DingTalk" src="https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-openclaw-connector/main/docs/images/dingtalk.svg" width="72" height="72" />
  <h1>OpenClaw DingTalk/钉钉 插件</h1>
  <p>钉钉官方出品的 OpenClaw 钉钉 Channel 插件，将你的 OpenClaw Agent 无缝连接到钉钉，<br/>赋予其直接收发消息、操作文档、管理日程、协同待办等能力。</p>

  <p>
    <a href="https://www.npmjs.com/package/@dingtalk-real-ai/dingtalk-connector"><img src="https://img.shields.io/npm/v/@dingtalk-real-ai/dingtalk-connector.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="npm version" /></a>
    <a href="https://www.npmjs.com/package/@dingtalk-real-ai/dingtalk-connector"><img src="https://img.shields.io/npm/dm/@dingtalk-real-ai/dingtalk-connector.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="npm downloads" /></a>
    <a href="https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/blob/main/LICENSE"><img src="https://img.shields.io/github/license/DingTalk-Real-AI/dingtalk-openclaw-connector.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="license" /></a>
  </p>

  <p>
    <a href="README.en.md">English</a> •
    <a href="CHANGELOG.md">更新日志</a> •
    <a href="https://openclaw.ai/">OpenClaw 官网</a>
  </p>
</div>

---

## `nsfw` 分支改动说明（对比官方原版 `v0.8.27`）

本分支基于官方 [`@dingtalk-real-ai/dingtalk-connector`](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector) `v0.8.27`（`main` 分支）进行二次开发，主要面向多 Bot 群聊接力（如 `message` 工具显式投递）、语音消息以及状态交互体验优化。除下述 4 项改动外，其余代码与原版 `v0.8.27` 保持一致。

### 改动对比总览

| 模块 | 官方原版（`v0.8.27`） | `nsfw` 分支 | 涉及文件 |
|------|------------------------|-------------|----------|
| **1. 群聊多 Bot 伪随机排序** | 无被 `@` 机器人列表注入，多 Bot 场景下各 Agent 难以获知统一发言顺序 | 群聊存在 `atUsers` 时注入 `[DingTalk Mentioned Bots]` 提示，并使用 FNV-1a 按消息元数据确定性伪随机排序，保证不同消息顺序随机、同一条消息下所有被 `@` 机器人看到完全一致的顺序 | `src/core/message-handler.ts` |
| **2. 音频发送为原生语音气泡** | 音频媒体统一走 `sendFileProactive`，以普通文件形式发送 | 使用 `ffprobe` 读取真实时长（失败回退 `5000ms`），非 `.ogg`/`.amr` 音频自动通过 `ffmpeg`（`libopus` 单声道 `24kHz/32k`）转码为临时 `.ogg`（上传后自动清理），改用 `sendAudioProactive` 发送钉钉原生语音条（`sampleAudio`） | `src/services/messaging.ts` |
| **3. 空 AI Card / 空回复兜底可开关 + 自定义文案** | 收到消息后默认提前创建空 AI Card；当 Agent 仅用 `message` 工具显式回复导致最终文本为空时，会输出固定兜底提示（群聊：`ℹ️ 暂未收到模型回复内容...`，私聊：`好的 👌 有其他问题随时找我`） | 新增 `emptyCardEnabled`、`emptyCardText`、`emptyCardByAgent` 配置项。默认关闭空卡（延迟建卡 + 空回复静默，不弹出报错/兜底气泡）；开启后可按账号或 `agentId` 自定义空卡收口文案，未填写则沿用原版内置兜底文案 | `src/config/schema.ts`<br>`openclaw.plugin.json`<br>`src/utils/empty-reply.ts`<br>`src/reply-dispatcher.ts`<br>`src/core/message-handler.ts` |
| **4. 动态消息表情标记** | 处理中固定在用户消息上贴 `🤔思考中`，结束后撤回 | 新增 `dynamicEmotionEnabled`（默认 `false`）。关闭时与原版完全一致；开启后根据当前工具调用实时切换固定状态表情，任务完成后自动撤回当前表情 | `src/config/schema.ts`<br>`openclaw.plugin.json`<br>`src/utils/utils-legacy.ts`<br>`src/reply-dispatcher.ts`<br>`src/core/message-handler.ts` |

### 各项改动详情

#### 1. 群聊多 Bot 确定性伪随机排序
- 当群聊消息包含 `atUsers` 时，插件根据 `channels["dingtalk-connector"].accounts[*].chatbotUserId` 识别本次被 `@` 的机器人账号（支持 `accountId(name)` 格式），在上下文末尾追加：
  ```text
  [DingTalk Mentioned Bots] current=<当前机器人>; all=[...]; others=[...]
  ```
- `all` 列表使用 `${createAt}:${senderStaffId}:${userContent}` 作为种子做 FNV-1a 哈希排序：不同消息顺序自然随机，同一消息内所有被 `@` 的机器人计算出的顺序严格一致。

#### 2. 钉钉原生语音气泡（`sampleAudio`）
- 发送 `mediaType === "voice"` 的音频时：
  1. 调用 `ffprobe` 获取音频实际毫秒时长（最低 `1000ms`，异常回退 `5000ms`）。
  2. 若源文件扩展名不是 `.ogg` / `.amr`（如 `.mp3`、`.wav`、`.m4a`），调用 `ffmpeg` 转码为临时 `.ogg`（Opus 编码、单声道、24kHz、32kbps），上传完成后在 `finally` 中自动删除临时文件。
  3. 通过 `sendAudioProactive` 发送原生语音条而非普通文件消息。
- 依赖宿主机已安装 `ffmpeg` / `ffprobe`（支持自动检测 `/opt/homebrew/bin/` 与 `PATH`）；若转码失败则自动回退原文件上传。

#### 3. 空 AI Card 与空回复兜底控制
新增 3 个配置项（均支持在渠道顶层与 `accounts.<accountId>` 下配置）：
- `emptyCardEnabled`（`boolean`，默认 `false`）：
  - `false`：不在 `onReplyStart` / 工具进度 / 空白分片阶段提前创建空 AI Card；仅在真正产生非空模型文本时延迟建卡。若本轮最终无文本输出（如全部通过 `message` 工具主动发送、或异步模式空回复），静默结束且不发送群聊/私聊兜底提示。
  - `true`：保持提前创建 AI Card 加载气泡的行为；本轮最终无文本输出时，使用 `emptyCardText`（未设置则回退原版内置兜底文案）完成卡片收口。
- `emptyCardText`（`string`，可选）：当 `emptyCardEnabled: true` 且最终回复为空时展示的自定义文案。
- `emptyCardByAgent`（`Record<agentId, { enabled?: boolean; text?: string }>`，可选）：按 `agentId` 粒度覆盖上述两项，适合多 Agent 共享账号或按角色区分收口样式。
- **生效优先级**：`emptyCardByAgent[agentId]` > `accounts[accountId]` > 渠道顶层配置 > 默认值（`enabled: false`，文案为原版内置兜底）。

#### 4. 动态消息表情标记（`dynamicEmotionEnabled`）
- `dynamicEmotionEnabled`（`boolean`，默认 `false`，支持渠道顶层与 `accounts.<accountId>`）：
  - `false`：保持原版行为（固定 `🤔思考中`，结束时撤回）。
  - `true`：通过 `onToolStart`（启用 `allowToolLifecycleWhenProgressHidden: true`，即使隐藏工具进度摘要仍可触发）、`onItemEvent` 与 `onCommandOutput` 监听工具活动，按以下固定映射实时切换表情：

| 阶段 / 工具类型 | 触发条件 | 显示表情 |
|-----------------|----------|----------|
| 初始思考中 | 收到消息开始处理 | `💖酝酿中` |
| 生图工具 | `image_generate` / `generate_image` / `text_to_image` / `imagen` / `draw_image` 等匹配生图名称 | `📸私拍中` |
| 语音工具 | `tts` 或名称匹配 `tts` / `speech` / `voice` | `💋耳语中` |
| 接力工具 | `sessions_send` | `💞换人中` |
| 主动发消息 | `message` | `✉️落笔中` |
| 通用其他工具 | 除上述与忽略列表外的其余工具 | `💗调情中` |

- **防抖与防闪烁机制**：
  - 忽略瞬时读写/查询类工具（`read`、`write`、`edit`、`apply_patch`、`sessions_list`、`sessions_history`、`memory_search`、`memory_get`、`list_dir`、`glob`、`grep`、`find_by_name`），避免高频闪烁。
  - 切换操作采用串行队列 + `1200ms` 节流，记录当前展示的表情并在 `finally` 中准确撤回。

### 配置示例（`openclaw.json`）

```json5
{
  "channels": {
    "dingtalk-connector": {
      "dynamicEmotionEnabled": true,
      "emptyCardEnabled": false,
      "accounts": {
        "bot-a": {
          "emptyCardEnabled": true,
          "emptyCardText": "✨",
          "dynamicEmotionEnabled": true
        },
        "bot-b": {
          "emptyCardEnabled": true,
          "emptyCardText": "已处理",
          "dynamicEmotionEnabled": true
        }
      },
      "emptyCardByAgent": {
        "agent-example": {
          "enabled": false
        }
      }
    }
  }
}
```

### 本地构建

```bash
npm install --ignore-scripts
npm run build
```

---

## 特性

本插件为 OpenClaw 提供全面的钉钉集成能力：

| 类别 | 能力 |
|------|------|
| 📄 钉钉文档 | 创建、追加、搜索、列举钉钉文档 |
| 🔔 DING 消息 | 向用户/群发送强提醒 DING |
| 💬 消息收发 | 接收群聊/私聊消息，自动回复，发送文本/Markdown，@成员 |
| ✅ 待办任务 | 创建个人待办，查状态，设截止时间 |
| 📊 AI 表格 | 创建表格，读写行数据，条件查询 |
| 📅 日历日程 | 日历管理、日程管理（创建/查询/修改/删除/搜索）、参会人管理、忙闲查询 |
| 📝 日志 | 提交日报/周报，查历史日志 |

社区能力对齐：支持引用恢复、常见文本附件正文、v2 结构化流式卡片、原生交互表单、实验 @多助手、`/btw` 旁路和实时停止。配置、模板与使用边界见 [社区能力对齐使用说明](docs/COMMUNITY_CAPABILITY_ALIGNMENT.md)。

此外，插件还支持：

- 🌊 **AI Card 流式响应**：打字机效果，在消息卡片中实时流式显示回复
- 📱 **交互式卡片**：实时状态更新（思考中/生成中/完成），敏感操作确认按钮
- 🔒 **权限策略**：为私聊和群聊提供灵活的访问控制策略
- ⚙️ **多 Agent 路由**：将多个机器人连接到不同 Agent，实现专业化服务
- 🖼️ **富媒体处理**：接收图片/音频/文件附件，自动上传本地图片
- 🔄 **会话管理**：多轮对话上下文保持，私聊/群聊会话隔离

> 🚧 **Coming Soon** — 以下能力正在开发中，敬请期待！

| 类别 | 能力 |
|------|------|
| ✅ 待办任务 | 创建群待办，查状态，设截止时间 |
| 📁 文件云盘 | 上传/下载文件到钉钉云盘 |

---

## 安全与风险提示（使用前必读）

本插件对接 OpenClaw AI 自动化能力，存在模型幻觉、执行不可控、提示词注入等固有风险。授权钉钉权限后，OpenClaw 将以你的用户身份在授权范围内执行操作，可能导致敏感数据泄露或越权操作等高风险后果，请谨慎使用。

为降低风险，插件已在多个层面启用默认安全保护，但风险仍然存在。**我们强烈建议不要主动修改任何默认安全配置**；一旦放开相关限制，风险将显著提高，后果需由你自行承担。

建议将接入 OpenClaw 的钉钉机器人作为**个人对话助手**使用，避免在企业生产环境中直接部署。若需在公司账号中使用，请遵守公司信息安全规范。

> 使用本插件即视为你已充分知悉并自愿承担所有相关风险与责任。

---

## 安装与要求

开始之前，请确保：

- **OpenClaw**：已安装并正常运行。详情请访问 [OpenClaw 官网](https://openclaw.ai/)
- **版本要求**：OpenClaw ≥ **2026.8.1**，通过 `openclaw -v` 查看。本版本使用新的插件 SDK、运行时配置快照以及 Host 管理的消息队列与中断语义；旧版宿主请继续使用插件 0.8.25，升级宿主后再升级插件。

> 如低于此版本，执行 `npm install -g openclaw@2026.8.1` 升级。

### 一键安装 + 扫码授权（推荐）

```bash
npx -y @dingtalk-real-ai/dingtalk-connector install
```

安装过程中终端会显示钉钉授权二维码，使用**钉钉手机 App** 扫码，点击「一键创建新机器人」即可完成授权。

看到 `Success! Bot configured.` 即表示授权完成。之后重启 Gateway：

```bash
openclaw gateway restart
```

> 💡 扫码失败不影响安装：即使扫码流程出现问题（如超时、二维码无法显示等），插件本身仍会正常安装。你可以稍后参考 [手动配置指南](docs/DINGTALK_MANUAL_SETUP.md) 完成凭证配置。

---

## 使用指南

[OpenClaw 钉钉官方插件使用指南](https://alidocs.dingtalk.com/i/nodes/2Amq4vjg89GEno0zfPqoPGqdV3kdP0wQ?utm_scene=team_space)

---

## 进阶文档

- [手动配置指南](docs/DINGTALK_MANUAL_SETUP.md) — 手动填写凭证配置
- [钉钉 DEAP Agent 集成](docs/DEAP_AGENT_GUIDE.md) — 本地设备操作能力
- [多 Agent 路由配置](docs/MULTI_AGENT_SETUP.md) — 多机器人绑定不同 Agent（从零配置、完整示例、协作模式）
- [常见问题](docs/TROUBLESHOOTING.md) — 安装与使用问题排查

---

## 反馈与社区

提 Issue / PR 前，建议先看一眼置顶说明（信息完整能帮我们更快定位问题）：

- 中文：[【提 Issue 前必看】#584](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/584)
- English: [[READ FIRST] #585](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues/585)

简要分流：

- **钉钉其他业务能力**（非本 connector 范畴）→ [钉钉开发者侧工单入口](https://applink.dingtalk.com/client/aiAgent?assistantId=381bb5860c264d33bc184c51db776fa7&from=development)
- **OpenClaw 本体**（网关、模型、多通道等）→ [openclaw/openclaw Issues](https://github.com/openclaw/openclaw/issues)
- **dws（钉钉工作空间 CLI）** → [dingtalk-workspace-cli Issues](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/issues)
- **本仓库 connector** → [GitHub Issues](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues)

---

## 贡献

欢迎提交 Pull Request：改动越小、描述与验证步骤越清晰，越容易合入；较大改动建议先开 Issue 同步。文档类参考 [#514](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/pull/514/changes)，代码类参考 [#581](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/pull/581)。

> **季度致谢**：每个季度对 PR 贡献量居前 3 位的伙伴提供小礼品或钉钉参观交流机会（细则以当季公告为准），感谢大家对社区共建的支持。

---

## 许可证

本项目基于 [MIT](LICENSE) 许可证。

---

## 支持

- **问题反馈**：[GitHub Issues](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector/issues)
- **更新日志**：[CHANGELOG.md](CHANGELOG.md)
