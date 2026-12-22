# dingtalk-openclaw-connector（`dev` 分支）

本分支维护 OpenClaw 钉钉通道插件的定制版本，基于上游 [`@dingtalk-real-ai/dingtalk-connector`](https://github.com/DingTalk-Real-AI/dingtalk-openclaw-connector) `v0.8.27` 构建（仓库内 `main` 分支保持与上游一致，便于后续同步）。

本分支重点改进了**多机器人群聊协作排序**、**原生语音条发送**、**空 AI Card 行为控制**以及**动态消息状态表情**，同时完整保留上游插件的所有核心功能。

---

## 一、基础能力概览（继承自原版插件）

插件负责在钉钉客户端与 OpenClaw Gateway 之间建立双向通道，核心能力涵盖以下方面：

- **单聊与群聊收发**：通过钉钉 Stream 模式接入消息，支持文本、Markdown、引用回复上下文恢复以及群聊 `@` 触发。
- **流式 AI Card 与交互控制**：支持逐字流式输出卡片、生成状态反馈、敏感动作确认卡片、实时中止当前回复以及 `/btw` 旁路对话。
- **多账号与多 Agent 路由**：可将多个钉钉机器人账号分别绑定到不同 OpenClaw Agent，各自维护独立会话与权限策略。
- **富媒体通道**：支持接收图片、语音、常见文本与文件附件，并支持上传并回传本地媒体文件。
- **钉钉办公工具集成**：提供钉钉文档读写与检索、AI 表格记录操作、日历与日程管理、个人待办、工作日志查询/提交以及强提醒 DING 通知等工具能力。
- **会话隔离与访问控制**：支持按单聊/群聊维度配置白名单、响应策略和会话作用域。

---

## 二、`dev` 分支相对原版 `v0.8.27` 的改动对比

除以下 4 项改动（共涉及 7 个源码与清单文件）外，其余实现均与上游 `v0.8.27` 保持一致：

| 改动项 | 上游原版（`v0.8.27`）行为 | `dev` 分支行为 | 修改文件 |
|--------|---------------------------|----------------|----------|
| **1. 群聊多 Bot 伪随机排序** | 不注入被 `@` 的机器人顺序信息，多 Bot 同时被 `@` 时缺乏统一发言次序 | 群聊包含 `atUsers` 时注入 `[DingTalk Mentioned Bots]` 提示，并基于消息元数据做 FNV-1a 确定性伪随机排序：不同消息顺序随机，同一消息内所有被 `@` 机器人看到的顺序完全一致 | `src/core/message-handler.ts` |
| **2. 原生语音气泡发送** | 音频类媒体统一走 `sendFileProactive`，以普通附件文件形式发出 | 自动调用 `ffprobe` 读取真实毫秒时长（失败回退 `5000ms`），非 `.ogg`/`.amr` 格式由 `ffmpeg` 转码为临时 `.ogg`（Opus、单声道、24kHz、32kbps，上传后自动清理），再经 `sendAudioProactive` 发送钉钉原生 `sampleAudio` 语音条 | `src/services/messaging.ts` |
| **3. 空 AI Card / 空回复兜底可配置** | 收到消息后固定提前建空 AI Card；当 Agent 仅靠 `message` 工具显式发消息而最终文本为空时，强制输出兜底提示（群聊提示检查 `visibleReplies`，私聊输出固定确认语） | 新增 `emptyCardEnabled`、`emptyCardText`、`emptyCardByAgent`。默认关闭（延迟建卡且空回复静默）；开启后可按账号或 `agentId` 自定义空卡收口文案，留空则沿用原版内置兜底文案 | `src/config/schema.ts`<br>`openclaw.plugin.json`<br>`src/utils/empty-reply.ts`<br>`src/reply-dispatcher.ts`<br>`src/core/message-handler.ts` |
| **4. 动态消息状态表情** | 处理中固定在用户消息上贴 `🤔思考中`，结束后撤回 | 新增 `dynamicEmotionEnabled`（默认 `false` 保持原版）。开启后初始贴 `💖酝酿中`，并在工具执行期间自动切换固定状态表情，任务结束后精准撤回当前表情 | `src/config/schema.ts`<br>`openclaw.plugin.json`<br>`src/utils/utils-legacy.ts`<br>`src/reply-dispatcher.ts`<br>`src/core/message-handler.ts` |

### 改动细则

#### 1. 群聊被 `@` 机器人列表与确定性排序
- 当群聊事件带有 `atUsers` 时，插件根据 `channels["dingtalk-connector"].accounts[*].chatbotUserId` 匹配本次被 `@` 的机器人，并在模型输入尾部附加：
  ```text
  [DingTalk Mentioned Bots] current=<当前Bot>; all=[...]; others=[...]
  ```
- 排序种子为 `${createAt}:${senderStaffId}:${userContent}`，经 FNV-1a 哈希决定 `all` 的次序，确保同一条群消息下各机器人推导出的顺位一致且跨消息分布均匀。

#### 2. 语音转码与原生语音条
- 处理 `mediaType === "voice"` 的外发媒体时：
  1. 通过 `ffprobe` 提取时长（下限 `1000ms`，异常回退 `5000ms`）。
  2. 若扩展名非 `.ogg` / `.amr`（例如 `.mp3`、`.wav`、`.m4a`），调用 `ffmpeg` 转码为临时 `.ogg` 后上传，并在 `finally` 中清理临时文件；若宿主机缺少 `ffmpeg` 或转码失败则自动回退原文件上传。
  3. 调用 `sendAudioProactive` 输出可直接在聊天窗点击播放的原生语音条。

#### 3. 空卡片与空回复策略
新增 3 个配置字段（顶层与 `accounts.<accountId>` 均可用）：
- `emptyCardEnabled`（`boolean`，默认 `false`）：
  - `false`：跳过 `onReplyStart`、工具进度与空白分片的提前建卡；仅在模型输出非空正文时才创建卡片。若最终无文本输出（含异步模式空回复、纯 `message` 工具回复），静默结束不弹出兜底气泡。
  - `true`：保持提前弹出加载气泡；若最终无文本输出，用 `emptyCardText`（未填则用原版内置兜底文案）收口卡片。
- `emptyCardText`（`string`，可选）：`emptyCardEnabled: true` 时的空回复收口文案。
- `emptyCardByAgent`（`Record<agentId, { enabled?: boolean; text?: string }>`，可选）：按 `agentId` 粒度覆写策略。
- **优先级**：`emptyCardByAgent[agentId]` > `accounts[accountId]` > 渠道顶层配置 > 默认值（`enabled: false`）。

#### 4. 动态状态表情与防闪烁规则
- `dynamicEmotionEnabled`（`boolean`，默认 `false`，支持顶层与账号级配置）：
  - 关闭时与原版一致（固定 `🤔思考中`）。
  - 开启后开启 `allowToolLifecycleWhenProgressHidden: true`，通过工具生命周期实时映射状态：

| 阶段 / 工具类别 | 匹配规则 | 展示表情 |
|-----------------|----------|----------|
| 初始状态 | 开始处理消息 | `💖酝酿中` |
| 图像生成 | `image_generate`、`generate_image`、`text_to_image`、`imagen`、`draw_image` 等生图工具名 | `📸私拍中` |
| 语音合成 | `tts` 或名称包含 `tts` / `speech` / `voice` | `💋耳语中` |
| 会话接力 | `sessions_send` | `💞换人中` |
| 主动发消息 | `message` | `✉️落笔中` |
| 其余工具 | 未命中上述规则且不在忽略名单的工具 | `💗调情中` |

- **防抖机制**：自动忽略高频瞬时读写/检索工具（`read`、`write`、`edit`、`apply_patch`、`sessions_list`、`sessions_history`、`memory_search`、`memory_get`、`list_dir`、`glob`、`grep`、`find_by_name`），并对切换调用做串行队列与 `1200ms` 节流，结束时按最后实际展示的表情执行撤回。

---

## 三、安装、构建与使用方法

### 1. 运行环境准备
- **OpenClaw 宿主**：需 `2026.8.1` 及以上版本（适配新版插件 SDK 与队列语义）。
- **Node.js**：建议使用 Node 22+ 进行源码构建。
- **音视频工具（可选，语音条必需）**：宿主机安装 `ffmpeg` 与 `ffprobe`（自动识别 `/opt/homebrew/bin/` 及系统 `PATH`）。

### 2. 初始化与构建部署
1. 若尚未接入钉钉机器人，先安装官方插件并完成机器人创建与凭证写入（支持交互式引导或在钉钉开放平台手动创建应用后填入凭证）。
2. 拉取本仓库 `dev` 分支并在本地编译产物：
   ```bash
   git clone -b dev <你的仓库地址>
   cd dingtalk-openclaw-connector
   npm install --ignore-scripts
   npm run build
   ```
3. 将编译生成的 `dist/` 与更新后的 `openclaw.plugin.json` 覆盖至 OpenClaw 已安装的 `@dingtalk-real-ai/dingtalk-connector` 插件目录（确保目录权限为 `755`、文件权限为 `644`，避免被宿主安全检查拦截）。
4. 校验配置并重启网关使其生效：
   ```bash
   openclaw config validate
   openclaw gateway restart
   ```

### 3. 配置示例（`openclaw.json`）

以下示例展示多账号配置、群聊排序所需的 `chatbotUserId`，以及本分支新增的开关项：

```json5
{
  "channels": {
    "dingtalk-connector": {
      "enabled": true,
      "dynamicEmotionEnabled": true,
      "emptyCardEnabled": false,
      "accounts": {
        "bot-a": {
          "name": "助手A",
          "clientId": "<dingtalk-client-id-a>",
          "clientSecret": "<dingtalk-client-secret-a>",
          "chatbotUserId": "<bot-a-chatbot-user-id>",
          "emptyCardEnabled": true,
          "emptyCardText": "✨",
          "dynamicEmotionEnabled": true
        },
        "bot-b": {
          "name": "助手B",
          "clientId": "<dingtalk-client-id-b>",
          "clientSecret": "<dingtalk-client-secret-b>",
          "chatbotUserId": "<bot-b-chatbot-user-id>",
          "emptyCardEnabled": false,
          "dynamicEmotionEnabled": true
        }
      },
      "emptyCardByAgent": {
        "agent-example": {
          "enabled": true,
          "text": "已处理"
        }
      }
    }
  }
}
```

### 4. 使用注意事项
- **群聊多 Bot 排序前提**：每个参与群聊的账号需在 `accounts.<id>` 下填好对应的 `chatbotUserId`，否则只能回退显示原始 ID。
- **搭配显式 `message` 投递**：若你的工作流依赖 Agent 主动调用 `message` 工具回复，建议将 `emptyCardEnabled` 设为 `false`（仅靠消息动态表情观察进度），或设为 `true` 并自定义简短的 `emptyCardText`。
- **同步上游更新**：建议保持 `main` 跟踪上游仓库，需要升级时先更新 `main`，再将 `dev` 变基或合并到新的 `main` 后重新执行 `npm run build`。
- **风险须知**：连接 AI Agent 与钉钉账号后，模型输出存在不确定性，建议仅在受控的个人或测试环境中使用，并谨慎授予文档、日程等写权限。

---

## 四、进阶参考与许可

仓库 `docs/` 目录下保留了完整的专题说明，可按需查阅：
- 凭证手动配置：[docs/DINGTALK_MANUAL_SETUP.md](docs/DINGTALK_MANUAL_SETUP.md)
- 多机器人与 Agent 绑定：[docs/MULTI_AGENT_SETUP.md](docs/MULTI_AGENT_SETUP.md)
- 社区特性边界说明：[docs/COMMUNITY_CAPABILITY_ALIGNMENT.md](docs/COMMUNITY_CAPABILITY_ALIGNMENT.md)
- 常见问题与排错：[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
- 变更记录：[CHANGELOG.md](CHANGELOG.md)

开源协议遵循仓库根目录的 [LICENSE](LICENSE)（MIT）。
