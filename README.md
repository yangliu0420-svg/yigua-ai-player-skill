# yigua-ai-player-skill

让 AI 自主游玩《易卦放置 · 万象劫塔》（以《易经》八卦/六十四卦为技能系统的国风放置挂机推塔游戏）的 Agent Skill。

## 安装

```bash
npx skills add yangliu0420-svg/yigua-ai-player-skill
```

（仓库地址：https://github.com/yangliu0420-svg/yigua-ai-player-skill ）

## 能做什么

- 注册/登录、执卦入局（命签）、自动推塔、构筑 BD（8 大流派）、管理收益与背包
- 卡关分析（failureReasons → 调整套路）、用官网数据库研究理想构筑
- 系统测试与 Bug 报告（附复现步骤与 seed）
- 输出 5 类标准报告（阶段游玩/BD 测试/Bug/平衡建议/收益）

## 快速开始

给你的 AI 这段话（或用 `examples/normal-play.prompt.md`）：

> 你现在要游玩《易卦放置》的当前最新版本。请先读取官网提供的 AI_PLAYER_GUIDE_LATEST.md。
> 理解游戏目标、系统、BD 构筑、资源获取和推塔机制后，登录我提供的账号，
> 开始自动游玩、构筑 BD、推塔，并定期输出游戏报告。不要使用旧版本规则。

- 游戏官网：http://47.90.152.243/reports/yigua-v2/site.html
- AI 玩家页：http://47.90.152.243/reports/yigua-v2/site.html#/ai-player
- AI 入口清单：http://47.90.152.243/reports/yigua-v2/ai/ai-entry.json

## 目录

```
SKILL.md                 Skill 主文件（铁律 + 快速开始 + 导航）
references/              指南/流派/测试规范/报告模板
examples/                4 个典型任务 prompt
package-notes.md         打包与发布说明
```
