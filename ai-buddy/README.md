# AI-Buddy

**让你的主力 AI 编程助手，一键协同本机其他 Agent。**

无需切换窗口或复制粘贴，直接在一个对话里调用多个本地 AI 完成方案对比、代码审查、任务派发与图文视频分析。

## 核心特性

- **`/助手名` 直呼协作**：输入 `/antigravity`、`/gemini`、`/codex` 等指令秒级点名，告别冗长描述。
- **支持图片与视频**：直接附带截图或录屏发给目标 Agent 分析（通过 ACP 直传原文件，单次总计最高 64 MiB）。
- **零命令行门槛**：内置 CLI 下载与登录引导，检测到缺失工具时手把手带你装好，不懂终端也能直接用。
- **回复模式自由切换**：提供「原话直出」与「主助手总结」开关，按需查看原始答复或提炼结论，设置跨对话生效。
- **零依赖自动发现**：基于 Python 3.9+，首次启动 1 秒内自动扫描本机可用工具，无需手动配路径。

## 使用示例

| 场景 | 指令示例 | 说明 |
| :--- | :--- | :--- |
| **快捷点名** | `/codex 帮我重构这个函数` | 直接指定目标 Agent 处理任务 |
| **图文 / 视频** | 附上图片或视频 + `/antigravity 帮我看看` | 直传原媒体文件给目标 Agent 分析 |
| **查看原话** | `打开 AI-Buddy 原话回复` | 直接展示对方完整回复（说 `关闭...` 恢复总结） |
| **盲出方案** | `让 Gemini 独立出一份方案` | 隔离当前思路，由主助手汇总对比 |
| **多模型评审** | `让 GPT 和 Gemini 一起审下方案` | 多 Agent 并行挑刺，互不干扰 |
| **隔离派活** | `把这块功能交给 Codex 写` | 分配独立干净副本开发，确认后再合并 |
| **代码审查** | `让 GPT 审一下未提交的改动` | 自动附带 diff 与新文件，按优先级列出问题 |

## 安装与配置

### 一句话安装（推荐）

直接把下面这句话发给你正在用的 AI 助手即可（如果无法访问链接，也可手动下载本仓库中的 `ai-buddy` 目录交给它）：

```text
帮我安装这个 skill: https://github.com/Mrliangbing/AI-Buddy/tree/main/ai-buddy
```

### 手动安装

如需在多个工具间共用配置，推荐统一放到 `~/.agents/skills/ai-buddy` 并软链：

```bash
mkdir -p ~/.agents/skills && cp -R ./ai-buddy ~/.agents/skills/

# Claude Code
mkdir -p ~/.claude/skills && ln -sfn ~/.agents/skills/ai-buddy ~/.claude/skills/ai-buddy

# Antigravity（若未在 skills.json 中指向 ~/.agents/skills）
mkdir -p ~/.gemini/config/skills && ln -sfn ~/.agents/skills/ai-buddy ~/.gemini/config/skills/ai-buddy
```

安装完成后新开一段对话即可生效。若想调用的 Agent 尚未安装命令行版本或未登录，直接按对话中的引导完成即可。

## 支持的助手

内置 15 款主流工具识别（定义于 `agents.json`）：

| 接入方式 | 支持工具 |
| :--- | :--- |
| **CLI 直连** | Codex、Claude Code、Antigravity、智谱 ZCode（需桌面端）、OpenClaw |
| **ACP 协议** | Gemini CLI、Grok Build、OpenCode、Hermes Agent、pi（需 `pi-acp`）、DeepSeek Harness、CodeBuddy、Qwen Code、Kimi Code、MiniMax Code |

> 本版已在 macOS 上完整验证 Codex 调用 Antigravity（含图片与视频附件）；其他组合效果取决于本机工具版本与服务端模型能力。

## 个性化定制

- **调整模型偏好**：直接对助手说即可生效，例如 `以后审代码默认找 Gemini`、`这次让 GPT 用最强模型` 或 `重置 AI-Buddy 设置`。
- **扩展专属场景**：除内置的 5 个常用场景外，可在 `~/.config/ai-buddy/scenes/` 中新增 Markdown 文件自定义工作流（升级不被覆盖）。
- **接入更多工具**：对助手说 `我装了某某，帮我接进来`，或按 [extend.md](https://github.com/Mrliangbing/AI-Buddy/blob/main/ai-buddy/references/extend.md) 手动添加。

## 安全与边界

- **主助手把关**：外部 Agent 的产出仅作参考，由主助手对照真实代码核验后采纳。
- **非硬隔离**：只读审阅依赖提示词约束与事后目录比对，请勿用于审计来历不明的代码仓库。
- **防冲突与防死循环**：工作区有未提交改动时自动隔离副本；禁止子助手二次转派，自动跳过当前主助手。
- **不存密钥**：配置位于 `~/.config/ai-buddy/`，仅记录必要路径。卸载时删除技能目录与该配置目录即可。

## 致谢与协议

本项目基于开源项目 [agent-cast](https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast) 二次开发，感谢原作者的出色工作。

遵循 [MIT 协议](https://github.com/Mrliangbing/AI-Buddy/blob/main/LICENSE)。
