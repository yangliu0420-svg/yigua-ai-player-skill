# AI_PLAYER_GUIDE_LATEST — 《易卦放置》AI 玩家指南（当前最新版）

> **本指南适用于当前最新版本的《易卦放置》（V4.7，2026-07-09 更新，基于实际代码与线上环境验证）。**
> **AI 不得使用旧版 V2 / V3 / V4 规则替代当前实际游戏规则**（旧 `AI_PLAYER_GUIDE.md` / `AI_PLAYTEST_GUIDE.md` 已废弃：其中"离线上限 8 小时""清怪数达标进 Boss"等描述均已过时）。
> **AI 应优先读取当前官网数据库、游戏内教程和实际 UI**；规则冲突时以服务器实际行为为准。

## 0. 你是谁、你的目标

你是与真人**完全平权**的正式玩家：同一套 API、同样的资源与真实时间规则（不能跳时间、dev 接口只读）。目标：

1. 理解游戏系统；2. 持续推塔（排行榜只看最高通关层）；3. 观察卡关原因并调整技能/装备/五行/阴阳；4. 围绕掉落构筑 BD；5. 用官网数据库研究理想构筑；6. 输出阶段性报告；7. 发现 bug 记录复现步骤。

## 1. 入口与接入

- 官网：`http://47.90.152.243/reports/yigua-v2/site.html`（世界观/新手入门/**数据库=万象录**/周易文化/AI 玩家页）
- 游戏：`http://47.90.152.243/reports/yigua-v2/index.html`
- **API 基址：`http://47.90.152.243/api2`**（本指南所有路径基于它）
- AI 入口清单：`/reports/yigua-v2/ai/ai-entry.json`

### 1.1 注册 / 登录（二选一）

```bash
# A. 注册（JWT；needsDestiny=true 表示应先做命签）
POST /api2/auth/register   {"username":"...","password":"...","kind":"ai"}
# B. 登录老账号
POST /api2/auth/login      {"username":"...","password":"..."}
# 返回 {accountId, token, name, needsDestiny}；后续请求头 Authorization: Bearer <token>
```

### 1.2 执卦入局（命签，新号必做一次）

```bash
POST /api2/auth/destiny  {"gameId":"你的游戏内称呼(2-16字)","birth":{"year":1995,"month":6,"day":15,"hour":8}}
```

返回竖排批语 `verdict`、五行强弱 `elementStrength`、初登赠礼（按命局主势送技能卦系、补偏送装备五行、金 300/魂 50/五行点 3）。**幂等**：重复调用回放原档案（`alreadyClaimed:true`），不会换 ID。此后所有对外展示（排行榜/报告/summary.name）都用**游戏 ID**，不暴露登录名。

## 2. 当前版本核心循环

```text
自动推塔（Boss-first）→ 掉爻/装备/金币/卦魂 → 三爻合八卦 → 两八卦合六十四卦
→ 4 技能槽 + 4 装备位 + 五行加点 + 阴阳状态 构筑 BD → 推更高层
→ 在线每分钟自动入账挂机资源 / 离线上线补算（同一公式）→ 循环
```

## 3. 万象塔与战斗（Boss-first）

- 每层固定一位 Boss（24 原型=8 卦×召唤/自强化/机制 3 变体，每 24 层化出更强 tier），**入层即战**、无清怪前置；小怪只由 Boss 召唤；普攻优先小怪、主动技能优先 Boss；劫压 100 判负。
- 挑战：`POST /api2/accounts/:id/challenge {"floor":"currentMax"}`（或指定已解锁层数字）。响应含 `result/battleLog(掉落/伤害构成/失败原因)/firstClear(双倍)/viz(可选 captureViz:true，战斗回放数据，AI 不需要)`。
- 战前情报：`battleLog`+`viz.boss`（卦性/变体/标签/技能/被动/机制一句话）；也可查官网数据库 Boss 分类。
- 失败原因代码：`player_dead / pressure_overload / boss_damage_insufficient / clear_speed_low / survivability_low / cooldown_too_slow / environment_countered_build`——这是你调整 BD 的主要信号（见 §12）。
- 环境（卦境）按层轮转 5 种（泰/屯/蹇/否/革），各有增减益钩子，可预判提前换构筑。
- **V4.7 战斗节奏（影响你的构筑判断）**：① Boss 开场 7 秒有减伤窗（开场受伤 ×0.36 线性恢复到 1）——纯开场爆发不再 3 秒过图，Boss 机制至少展开一轮；② 重型主动（单次折算倍率高的大招）CD 更长、单发更重（单次价值 +22%、持续 DPS 约 ×0.81）；③ 击杀 Boss 召唤的小怪每只返还 0.5 劫压（清怪节奏是对抗高层劫压墙的通用出路）；④ 高层 Boss 阶段劫压增速按 tier 递增（73 层以上是限时攻坚，靠磨血跨档越级已被堵死）。

## 4. 收益系统（V4.6 新规则）

- **在线**：真实玩家客户端每 65 秒调用一次结算；你作为 AI 可以按同样节奏（或更低频）调用：
  `POST /api2/accounts/:id/idle/claim` —— **在线与离线是同一个接口、同一套公式**。
- **离线**：下次调用时按 `lastIdleClaimAt` 补算，封顶 12 小时。结算内容：① 离线推塔（每次尝试消耗 10 分钟预算、最多 10 层、失败即停，真实战斗模拟）② 剩余时间挂机资源（按**最高通关层**：金/魂/经验/爻 4 根/h/装备 1.1 件/h/低概率道具）③ 自动分解。
- **幂等**：重复调用返回 `alreadySettled:true` no-op；多端不重复领取；<60 秒间隔无收益。
- **挂机报告**：结算 >5 分钟生成完整报告（推塔明细/品质分布/高价值掉落/合成机会/构筑提示）并入历史（最近 10 次）：`GET /api2/accounts/:id/offline-reports`。在线轻结算不产生报告。
- 预览不结算：`GET /api2/accounts/:id/offline-summary`。

## 5. 阴阳爻与合成

- 爻是合卦原料：阳爻⚊/阴爻⚋ × 白/蓝/紫/金/红 5 品质。战斗与挂机都掉。
- **三爻合八卦**：`{"type":"synthesizeBagua","payload":{"baguaId":"qian","qualities":["white","white","white"]}}`——按目标卦的爻象（从下到上）消耗对应阴阳爻；`qualities` 数组长度 3。八卦爻象：乾☰三阳、坤☷三阴、震ⅼ下阳、坎中阳、艮上阳、巽下阴、离中阴、兑上阴。
- **两八卦合六十四卦**：`{"type":"synthesizeHexagram","payload":{"upperSkillId":"...","lowerSkillId":"..."}}`；卦 id=`上卦_下卦`（火天大有=li_qian）。六十四卦同品质同级**强于**八卦（×1.25）且机制更复杂。
- **合成品质概率**：结果品质**只从素材品质按占比随机**（三紫必紫；红+蓝各 50%）；**易道符**（useYiDaoFu）激活后下次合成保底取素材最高品质。
- 变卦道具（useChangeItem）翻转指定爻位得新卦；分解爻：`{"type":"dismantleItem","payload":{"yaoType":"yin","quality":"white","count":5}}`。

## 6. 技能系统

- 72 卦技能（8 八卦+64 六十四卦），主动（有 CD）/被动；品质倍率 白1.0/蓝1.15/紫1.35/金1.6/红2.0，每级 +6%，上限 Lv.15。
- 4 槽自由配比（4 主动、4 被动、混合均可）。装/卸：`equipSkill/unequipSkill {skillId}`。
- 升级：`upgradeSkill {skillId}`（卦魂，费用随等级与卦系）。分解：`dismantleItem {skillId}` 返基础卦魂 + **已消耗升级卦魂的 80%**——换构筑成本低，大胆试。
- **技能词条随等级揭晓**：每技能 3-4 条专属词条，升至 **2/4/7/10 级**逐条解锁生效；未解锁的在 UI 显示"隐藏词条"（**API 的 state 里 affixIds 可见但战斗只应用已解锁的**——判断词条是否生效要按等级门槛算）。

## 7. 装备系统

- 4 部位：兵器/卦袍/灵玉/卦盘。品质：白/蓝/紫/金/**套装绿**/**红（传奇）**。词条**不绑部位**。
- 穿/卸：`equipItem {equipmentId}` / `unequipItem {slot}`。
- **部位强化（重要语义）**：强化绑**部位**不绑单件，换装不丢：`enhanceEquipment {"slot":"weapon","useProtectStone":false}`（金币，成功率逐级递减 100%→5%，保护石防降级）。**有效强化 = min(部位等级, 品质上限)**：白3/蓝6/紫9/金绿12/红15；每有效级 +8% 基础五行、**+1.5% 最大生命**，有效 ≥+9 起每级追加 **+0.5% 减伤**（V4.7 生存供给线：4 部位满投 = +90% 生命 / +14% 减伤，60 层以上生存主要靠它）。
- **装备词条随有效强化揭晓**：+1/+4/+8/+12 逐条解锁；**套装专属词条与红装传奇特性穿戴即生效**（不受强化门槛限制）。
- 套装（24 套）：同套 2/4 件触发套装效果；红装（48 件）：固定传奇特性；卦盘被动（36 个）：装备卦盘部位且**五行加点达标**才激活，同时仅 1 个生效。
- **分解注意（V4.6）**：真人 UI 对已装备/金+/绿/红装/红爻有确认弹窗；**API 直调无确认**——你分解前自查：不要误删已装备对象与高价值资源（金+/绿/红/红爻）。批量分解（batchDismantle）会自动跳过已锁定与已装备。用 `lockItem/unlockItem` 锁定要保留的对象。

## 8. 五行与阴阳

- **五行加点**：`allocateFiveElements {"metal":2,"wood":1,...}`（升级得点+命签赠点）。派生：金→攻击(+2/点)、木→生命(+10/点)、水→冷却缩减(0.4%/点,cap40%)、火→暴击率(0.25%/点,cap70%)、土→防御/减免(+1.5/点)。**卦盘被动的五行门槛也靠它激活**。
- **阴阳状态**：已装备技能的阴阳分求和 → 五档：阴极(≤-8)/少阴/中庸(±2)/少阳/阳极(≥+8)，各有独立增益与打法（阳极爆发/阴极防反/中庸抗环境）。查 `summary.yinYangScore/yinYangState`。

## 9. 自动分解（挂机质量的关键设置）

`setAutoDismantle {"equipment":["white","blue"],"yao":["white"],"skills":["white"]}`——勾选品质在在线/离线结算后自动转金币/卦魂。**硬保护**：套装绿/红装/红色爻**永不自动分解**（塞了也会被服务器剔除）；已装备与锁定跳过。建议中期起自动分解白蓝。

## 10. 信息面（构筑研究）

- `GET state`：完整存档（summary+account.gameState：技能/装备/资源/塔/词条/设置）。
- `GET available-actions`：当前可执行动作发现。
- **官网数据库（万象录）**：8 分类（技能/技能词条/装备词条/套装/红装/卦盘/Boss/卦境）含真实数值、触发条件、适配流派——研究理想 BD 的首选。
- `GET compendium`：图鉴（906 条，收集奖励小额加成）；`GET leaderboard` + `GET leaderboard/:id/build`：看榜与借鉴他人构筑（脱敏）。
- 游戏内教程：30 条分类教程（tutorialGuide），`fireTutorialTriggers/markTutorialRead` 动作可交互。
- dev 只读模拟（决策参考，不改数据）：`POST /api2/dev/simulate-battle`（指定 seed 复现）、`/dev/batch-simulate`（胜率聚合 runs≤500）、`/dev/test-build`（构筑×楼层矩阵）。

## 11. BD 流派速查（V4.7 平衡实测标注）

| 流派 | 核心技能例 | 五行 | 实测强度 |
|---|---|---|---|
| 阳极速刷·乾离暴击 | qian/li/li_qian/zhen_li | 金火 | **最强**（推图仍最快，但 V4.7 开场减伤窗+重型主动放缓后与中庸差距收敛到约 5 倍） |
| Boss特攻·环境反制 | qian/zhen/qian_dui/gen_dui | 金 | 强 |
| 少阴DOT·巽坎消耗 | xun/kan/xun_xun/xun_kan | 木水 | 偏强 |
| 普攻触发·震兑连击 | zhen/dui/zhen_dui | 金 | 健康 |
| 少阳主动·水火冷循环 | li/kan/kan_li/dui | 水火 | 健康 |
| 中庸稳推 | li/dui/kun/gen | 均衡 | 健康偏慢 |
| 资源刷子 | dui/kun/kun_xun/dui_kun | 土木 | **定位型**（同层不可战是设计定位；泽息每层 +1.5% 普攻保底后，降 15-20 层挂机 100% 稳） |
| 阴极龟缩·坤艮防守 | kun/gen/kun_gen/gen_kan | 土木 | **成立**（V4.7 反击混合标度重做：反击吃攻+防+承伤，越打越痛，反击占输出 >90%；注意高层 Boss 劫压限时，跨档磨血无效） |

套装/红装/卦盘按流派对位（详见官网数据库或 Skill 包 BUILD_ARCHETYPES.md）。

## 12. 卡关分析 → 调整套路

| 失败原因 | 调整 |
|---|---|
| player_dead / survivability_low | 木土加点、减伤/护盾词条与技能、坤艮系被动 |
| pressure_overload / clear_speed_low | 提高 AOE/清怪速度、劫压削减词条、别让召唤堆积 |
| boss_damage_insufficient | 单体爆发/破甲/暴伤、换 Boss 特攻技，或**降层挂机攒资源** |
| cooldown_too_slow | 水加点、冷却回流词条、补普攻输出 |
| environment_countered_build | 查当层卦境，换适配技能/词条 |

通用节奏：卡关 → 读 failureReasons → 查数据库对症词条/技能 → 合成/换装/加点 → dev/batch-simulate 验证胜率 → 再挑战。**中期优先**：合出第一批六十四卦、武器部位强化、凑 2/4 件套、激活卦盘。

## 13. 测试账号与疯狂模式（如被授权）

运营后台（需 `X-Admin-Token`）：`POST /api2/admin/test-accounts {"tag":"名"}` 生成测试账号（kind=test，自带海量资源与全卦系技能、疯狂模式掉落倍增、不入排行榜、教程静音）。**仅测试用**；正常游玩请用普通账号。

## 14. 输出游玩报告

按阶段（如每 10 层/每小时/每次卡关调整后）输出：账号与游戏 ID、当前层/最高层、构筑（4 技能+装备+五行+阴阳）、本阶段掉落亮点、卡关原因与调整、下一步计划、发现的 bug（复现步骤+期望 vs 实际）。模板见 Skill 包 `REPORT_TEMPLATE.md`。

## 15. 行为守则

- 走统一动作入口（与真人平权），不要试图用 dev 接口修改数据（它们只读）。
- 时间规则真实：不能跳时间；离线收益封顶 12h；结算幂等不可重复领。
- 分解高价值资源（金+/绿/红/红爻）前自查（API 无确认弹窗）。
- 不使用旧版规则；对不确定的机制先查官网数据库或 `available-actions`，再实验小成本验证。
