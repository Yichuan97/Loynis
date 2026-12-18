# 当前项目 / 事项

更新于:2026-12-18

## P1 · GDC / HKOS / MTOS 重构和改进

依据:[`GDC-AI-Harness.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/GDC-AI-Harness.md) v0.5 第 9 节;第 0 阶段细节见
[`harness-research/phase0-runbook.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/harness-research/phase0-runbook.md)。

### 第 0 阶段 · 止血(进行中)

第 3、4 件 Lui 2026-12-18 定为"先记录、当前不做",已挪到 [`backlog.md`](backlog.md)。

| # | 事项 | 状态 | 卡在谁 | 链接 / 说明 |
|---|---|---|---|---|
| 2 | MTOS 的地址和钥匙进生产启动必填项;未配置不再静默返回 | 代码已合并(12-18),还没发版;等 Lui 做生产侧步骤 | Lui | [guesty-data-sync#10](https://github.com/Yichuan97/guesty-data-sync/pull/10) 已合并。剩下:① **发版前**确认生产 `.env` 里 `MTOS_API_URL` / `MTOS_SERVICE_API_KEY` 都已配(缺一个 worker 就起不来);② 对一遍 12-10 以来 HKOS 维修上报和 MTOS 工单,确认没有已丢的。"没配就跳过"那一处的行为没改,留给 Lui 定 |
| 5 | 失败通知到飞书群 + 第一版报到表 | GDC 部分已合并(12-18);MTOS PR 待合并;等 Lui 做生产侧步骤 | Lui | [guesty-data-sync#10](https://github.com/Yichuan97/guesty-data-sync/pull/10) 已合并(报到表 + main 失败告警);[MTOS#7](https://github.com/Yichuan97/MTOS/pull/7) CI 已绿,待合并(master 失败告警)。剩下:① 两个仓库各加 Actions 密钥 `FEISHU_ALERT_WEBHOOK`;② 生产机装报到表(步骤见 GDC 仓库 `ops/heartbeat/README.md`),验收 = 群里收到"[norvelco] GDC 报到表"汇总;③ 停任务演练(runbook 4.3,停一晚 MTOS 备份看是否告警);④ 推断:报到表在 tag 之前从工作区运行,开发分支从最新 tag 开出时会丢掉 `ops/heartbeat/`,需要打 tag 后才稳。飞书机器人地址只放配置,不进仓库 |
| 1 | 新备份方案 + 恢复演练一次 | 方案已出(12-18),等 Lui 选形态和存放位置 | Lui | 方案:[新备份方案选型](https://claude.ai/artifact/QpKAQ54iGJtcfPPX8wv77T)。推荐分层备份(核心库每日全量 + `guesty_webhook_events` 每日增量日包 + 照片每小时增量)放 Cloudflare R2,加密 + 30 天删除锁,约 $2/月。动手前请 Lui 在生产机跑文档第 7 节 5 条只读命令(磁盘、12-16 备份大小、大表按月体积、照片卷大小、Drive 容量)。新发现:MTOS 的照片卷也不在任何备份里;HKOS 超 90 天照片自 10-19 起在被永久删除 |

### 暂停

| 事项 | 原因 | 说明 |
|---|---|---|
| HKOS 架构评估 | Lui 2026-12-18 选"先停,先聊方案本身" | 恢复时按"第 3 阶段需要做什么"的口径做(9 月的 HKOS 大改造已取消)。草稿:[HKOS 架构评估与重构路线图](https://claude.ai/code/artifact/6657ea5b-9510-4a19-99d7-3eb932762cc0) |
