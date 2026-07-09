# package-notes — 打包与发布说明

## 当前状态（已发布，2026-07-09）

- 公开仓库：https://github.com/yangliu0420-svg/yigua-ai-player-skill （SKILL.md 在仓库根，
  安装命令 `npx skills add yangliu0420-svg/yigua-ai-player-skill`）。
- Skill 源目录仍在游戏仓库 `skills/yigua-ai-player-skill/`（yangliu0420-svg/yigua-idle-v2，私有）——
  **这里是源头**，改动后同步推送到公开仓库。
- `references/AI_PLAYER_GUIDE_LATEST.md` 与 `docs/ai/`、`public/ai/` 三处同源——**更新指南时三处同步**
  （源头是 docs/ai/，`cp` 到另两处），同步后别忘了公开 skill 仓库也要跟着推。
- 官网 AI 玩家页（`src/site/AiPlayer.tsx`）与 `public/ai/ai-entry.json` 已填真实地址。

## 同步发布流程（后续更新时）

1. 在游戏仓库改本目录内容（指南更新按上面三处同源规则）。
2. 复制本目录内容到公开仓库工作区（排除无需公开的文件，如有），commit + push。
3. 若安装命令/地址变化，同步改 README / AiPlayer.tsx / ai-entry.json 并重建部署官网。

## 版本对齐

指南声明"适用于当前最新版本"——每次游戏出新版本（改规则/接口/数值语义）后：
重跑现状审查 → 更新 AI_PLAYER_GUIDE_LATEST（三处）→ 更新 BUILD_ARCHETYPES 强度标注 → 推送公开 skill 仓库。
