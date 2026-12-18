# 未来要做的事项

更新于:2026-12-18

开始做的时候挪到 [`current.md`](current.md)。

## P1 · GDC / HKOS / MTOS 重构和改进

### 按阶段(顺序不变,见 [`GDC-AI-Harness.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/GDC-AI-Harness.md) 第 9 节)

| 阶段 | 内容 | 前提 | 细化方案 |
|---|---|---|---|
| 1 固定位置(约 3 周) | 平台仓库;每人一个开发位置;每晚标准库;导出改为生产推送;开发用飞书应用;开发环境搬离生产机 | 第 0 阶段做完;开工前实测开发机内存 | [`phase1-slots.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/phase1-slots.md) |
| 2 一条发布路(约 3 周) | 分级脚本(先只标不拦);生产机发布脚本;冒烟检查 + 自动换回;三个应用统一发布约定 | 第 1 阶段 | [`phase2-release.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/phase2-release.md) |
| 3 三种往来(约 6 周) | 配置分三类;人员编号和报修带发起人;翻译内部接口;MTOS 挂到 GDC 网址下只认平台登录;开通表 | 第 2 阶段 | 方案第 5 节 |
| 4 治理和减法(持续) | 周报;分级转强制;说明文件只减不增 | — | 方案第 7、8 节 |
| 5 第二套安装(约 4 周) | 一键装新的一套;开通清单;发布分圈;集中报到 | 第一个客户签约 | 方案第 5.8 节 |

### 第 0 阶段 · 暂缓(Lui 2026-12-18:先记录,当前不做)

| # | 事项 | 前提 / 说明 |
|---|---|---|
| 3 | 建 GitHub 组织 + 锁主分支 | 锁之前要先:推完生产机上没推的提交、检查修绿、检查任务名改成固定名。见 [runbook](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/harness-research/phase0-runbook.md) 0 号准备 |
| 4 | 收回生产机上的全权限 GitHub 令牌 | 等开发搬离生产机(第 1 阶段)后再做;在那之前第 3 件锁住的分支在生产机上仍能被推开 |

### 零散事项

| 事项 | 什么时候做 | 说明 |
|---|---|---|
| 两个权限漏洞(其中一个:任何登录用户能查任何物业方的评价) | Lui 已定第 3 阶段修 | 如果近期有外部人员会拿到账号,建议提前 |
| 迁移文件重号 | 第 2 阶段顺带 | |
| 事件载体去留 | 2027-03-16 仍没人用就列入删除 | |
| 开发机内存实测 | 第 1 阶段开工前 | |
| `open-issues.md` 回填(13 条待拍板事项) | 不急 | [`open-issues.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/open-issues.md) |
| 三个仓库要不要合并 | 第 2 阶段结束后评估一次 | 方案 10.2 节 |
| MTOS 独立生产域名跳转期结束后删除 | 改挂 GDC 网址后三个月 | 方案 10.2 节 |
