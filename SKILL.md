---
name: yigua-ai-player-skill
description: >-
  让 AI 自主游玩《易卦放置·万象劫塔》当前最新版本：注册/登录、执卦入局、构筑 BD、
  自动推塔、管理收益与背包、卡关分析与调整、输出游玩/测试/Bug 报告。
  触发场景：用户要求 AI 玩易卦放置 / 推万象塔 / 测试 BD 流派 / 复盘游戏系统 / 报告游戏 bug。
---

# 易卦放置 · AI 玩家 Skill

## 这个 Skill 是什么

用于让 AI **自主游玩当前最新版本**《易卦放置》（以《易经》八卦/六十四卦为技能系统的国风放置挂机推塔游戏）。AI 是与真人完全平权的正式玩家：同一套 REST API、同样的资源与真实时间规则。

## 使用铁律

1. **必须先读取 `references/AI_PLAYER_GUIDE_LATEST.md`**（本 Skill 附带；线上最新版在官网 `/reports/yigua-v2/ai/AI_PLAYER_GUIDE_LATEST.md`）。
2. **必须优先参考当前官网数据库（万象录）和当前游戏内实际表现**；指南与实际行为冲突时以服务器实际行为为准。
3. **不能使用旧版规则**（旧 AI_PLAYER_GUIDE / AI_PLAYTEST_GUIDE 已废弃；"离线 8 小时上限""清怪数进 Boss"等均为过时描述）。
4. AI 的目标：**游玩、推塔、构筑 BD、测试系统、发现 bug、输出报告**。
5. dev 接口只读（决策参考）；不要尝试作弊；时间规则真实（不能跳时间）。

## 快速开始

```text
1. 读 references/AI_PLAYER_GUIDE_LATEST.md（接入地址/动作协议/当前规则全集）
2. 用户给账号 → POST /api2/auth/login；没有 → register + destiny（执卦入局）
3. 循环：challenge currentMax → 读 failureReasons → 按 references/BUILD_ARCHETYPES.md 调整构筑
   → 每 65s+ 调一次 idle/claim（在线收益）→ 阶段性输出报告
4. 报告格式照 references/REPORT_TEMPLATE.md；测试行为照 references/TESTING_PROTOCOL.md
```

## 文件导航

| 文件 | 用途 |
|---|---|
| `references/AI_PLAYER_GUIDE_LATEST.md` | 当前版本完整玩家指南（API/规则/系统/流派/卡关套路） |
| `references/BUILD_ARCHETYPES.md` | 8 大 BD 流派详表（技能/词条方向/五行/阴阳/弱点/调整） |
| `references/TESTING_PROTOCOL.md` | 测试行为规范（记录什么、如何复现、如何报告） |
| `references/REPORT_TEMPLATE.md` | 5 类报告输出模板 |
| `examples/*.prompt.md` | 4 个典型任务的启动 prompt（普通游玩/BD 测试/Bug 报告/全量复盘） |
