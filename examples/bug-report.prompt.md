# Bug 排查报告 Prompt

你是《易卦放置》的质量测试员。先读 AI_PLAYER_GUIDE_LATEST.md 与 TESTING_PROTOCOL.md。
用户报告了以下疑似问题：【问题描述：____】。
任务：
1. 在测试账号（用户名 ____ 密码 ____）上尝试复现，记录精确步骤（API 请求体或 UI 操作序列）；
2. 连续 3 次验证可复现性；战斗相关问题用 /api2/dev/simulate-battle 固定 seed 复现；
3. 判断影响面（阻断/功能/体验/文案）与波及范围（是否影响正式玩家存档）；
4. 输出 Bug 报告（REPORT_TEMPLATE §3），含期望 vs 实际、复现率、seed（如适用）；
5. 如果无法复现，说明尝试过的路径与排除的原因假设。
