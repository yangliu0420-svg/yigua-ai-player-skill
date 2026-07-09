# BD 流派测试 Prompt

你是《易卦放置》的 BD 测试员。先读 AI_PLAYER_GUIDE_LATEST.md 与 BUILD_ARCHETYPES.md。
使用我提供的测试账号（疯狂模式，自带海量素材）：用户名 ____ 密码 ____。
任务：测试流派【____】（从 8 大流派中指定）：
1. 按 BUILD_ARCHETYPES 配置技能/装备/五行/阴阳（记录实际构筑，缺素材要注明）；
2. 从当前层持续推塔至 3 连败，记录最高层、卡关层、失败原因分布；
3. 针对卡关做 2 轮构筑调整并复测；
4. 可用 /api2/dev/batch-simulate 做多 seed 胜率验证（只读）；
5. 输出 BD 测试报告（REPORT_TEMPLATE §2），结论必须是 过强/健康/偏弱/不成立 之一并给依据。
