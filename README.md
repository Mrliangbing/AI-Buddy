# AI-Buddy

在 Codex 当前对话里点名另一个 AI 助手。主助手整理任务和必要背景，通过本机命令行发给对方，再把回复带回来。

## 在 Codex 里使用

将下面这句话发给 Codex：

> 帮我安装这个 Skill：https://github.com/Mrliangbing/AI-Buddy/tree/main/ai-buddy

需要 Python 3.9 或更高版本，以及你想调用的助手的命令行程序和有效账号。首次运行会扫描本机工具。如果没找到点名工具的命令行入口，主助手会先询问是否安装。

| 在聊天框输入 | 用途 |
| --- | --- |
| `/反重力 帮我看看这个视频`，并附上 MP4 | 把原附件发给 Antigravity，取回它看到的画面 |
| `/反重力 给这个需求独立出一份方案` | 把需求、约束和验收标准交给第二个助手独立分析 |
| `/GPT 审一下刚才的改动` | 让已配置的 Codex 成员读取改动并给出审查意见 |
| `打开 AI-Buddy 原话回复` | 之后直接转发助手的最终答复，可随时关闭以恢复总结 |

附件转发需要主助手能取得原文件路径，图片和视频合计上限为每次 64 MiB。当前改版在 macOS 上实际验证了 Codex 调用 Antigravity 并识别 PNG 与 MP4。完整操作见 [使用说明](ai-buddy/README.md)。

## 来源

AI-Buddy 基于数字生命卡兹克的 [agent-cast](https://github.com/KKKKhazix/khazix-skills/tree/d7d6b2b20e6372e9be012d57897b7113d49b4f96/agent-cast) 改造。沿用其本地命令行调度、ACP 接入和五种协作场景，增加了通用 `/助手名` 点名、缺少命令行时询问安装、媒体附件转发和原话回复开关。项目保留原作者版权声明，采用 [MIT License](LICENSE)。

## 本地检查

在仓库根目录执行（测试使用 Python 3.12 和 Git）：

```bash
python3 tests/lint_ai_buddy.py
python3 -m unittest discover -s tests -p test_ai_buddy.py
```
