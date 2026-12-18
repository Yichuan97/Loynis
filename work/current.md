# 当前项目 / 事项

更新于:2026-12-18

## P1 · GDC / HKOS / MTOS 重构和改进

依据:[`GDC-AI-Harness.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/GDC-AI-Harness.md) v0.5 第 9 节;第 0 阶段细节见
[`harness-research/phase0-runbook.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/harness-research/phase0-runbook.md)。

### 第 0 阶段 · 止血(进行中)

| # | 事项 | 状态 | 卡在谁 | 链接 / 说明 |
|---|---|---|---|---|
| 2 | MTOS 的地址和钥匙进生产启动必填项;未配置不再静默返回 | PR 已开,等 Lui 做生产侧步骤 | Lui | [guesty-data-sync#10](https://github.com/Yichuan97/guesty-data-sync/pull/10)。合并前要在生产确认这两项已配;另需对一遍 12-10 以来 HKOS 维修上报和 MTOS 工单,确认没有已丢的 |
| 5 | 失败通知到飞书群 + 第一版报到表 | PR 已开,等 Lui 做生产侧步骤 | Lui | [guesty-data-sync#10](https://github.com/Yichuan97/guesty-data-sync/pull/10)(报到表 + 主分支失败告警)、[MTOS#7](https://github.com/Yichuan97/MTOS/pull/7)(master CI 失败告警)。飞书机器人地址只放配置/环境变量,不进仓库 |
| 1 | 新备份方案 + 恢复演练一次 | 方案已出(12-18),等 Lui 选形态和存放位置 | Lui | 方案:[新备份方案选型](https://claude.ai/artifact/QpKAQ54iGJtcfPPX8wv77T)。推荐分层备份(核心库每日全量 + `guesty_webhook_events` 每日增量日包 + 照片每小时增量)放 Cloudflare R2,加密 + 30 天删除锁,约 $2/月。动手前请 Lui 在生产机跑文档第 7 节 5 条只读命令(磁盘、12-16 备份大小、大表按月体积、照片卷大小、Drive 容量)。新发现:MTOS 的照片卷也不在任何备份里;HKOS 超 90 天照片自 10-19 起在被永久删除 |
| 3 | 建 GitHub 组织 + 锁主分支 | 等 Lui 决定 | Lui | 锁之前要先:推完生产机上没推的提交、检查修绿、检查任务名改成固定名。见 runbook 0 号准备 |
| 4 | 收回生产机上的全权限 GitHub 令牌 | 已推迟 | — | 等开发搬离生产机(第 1 阶段)后再做;做之前第 3 件锁住的分支在生产机上仍能被推开 |

### 暂停

| 事项 | 原因 | 说明 |
|---|---|---|
| HKOS 架构评估 | Lui 2026-12-18 选"先停,先聊方案本身" | 恢复时按"第 3 阶段需要做什么"的口径做(9 月的 HKOS 大改造已取消)。草稿:[HKOS 架构评估与重构路线图](https://claude.ai/code/artifact/6657ea5b-9510-4a19-99d7-3eb932762cc0) |
