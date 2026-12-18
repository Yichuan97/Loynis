# work/ · 当前工作内容

这个文件夹是架构师数字员工**当前在做什么、做完了什么、以后要做什么**的唯一出处。
项目设置里只写"当前工作内容在 `Yichuan97/Loynis` 的 `work/` 文件夹",不在项目设置里列具体项目。

| 文件 | 放什么 |
|---|---|
| [`current.md`](current.md) | 正在做的项目和事项:状态、卡在谁身上、下一步 |
| [`backlog.md`](backlog.md) | 已经记下、还没开始的事项(含暂停超过两周的) |
| [`done.md`](done.md) | 已完成的项目和事项,按完成日期倒序 |

这里只记**进度**,不重复方案内容。各项目的方案以各自仓库为准,需要细节时链接过去。
P1 的现行方案在 `Yichuan97/GDC_Reconstruct`,主要是 [`GDC-AI-Harness.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/GDC-AI-Harness.md)
和 [`harness-research/phase0-runbook.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/harness-research/phase0-runbook.md);
那里根目录的 [`backlog.md`](https://github.com/Yichuan97/GDC_Reconstruct/blob/main/backlog.md) 是 2026-09-18 的旧清单,属于历史方案文档,不在这里维护。

## 怎么维护

1. **一件事只出现在一个文件里。** 状态变了就从一个文件挪到另一个文件,不要复制。
2. **挪动规则**
   - 开始做:`backlog.md` → `current.md`
   - 做完(PR 合并、或 Lui 确认结束):`current.md` → `done.md`,写上完成日期和产出链接
   - 暂停:留在 `current.md` 并标"暂停 + 原因";超过两周没动就挪回 `backlog.md`
   - 不做了:挪到 `done.md`,标"取消 + 原因",不直接删
3. **每一条都要写清楚**:是什么、属于哪个项目 / 阶段、现在卡在谁身上(AI / Lui / 外部)、链接(PR、方案章节、文档)。
4. **"已核实"和"推断"分开写**,推断的地方标"推断"。
5. **改动走 PR**,和其他文档一样;每次更新在文件顶部改"更新于"日期。
6. 每日复盘时以这三个文件为准:今天从 `current.md` 挪走了什么、新增了什么、哪些在等 Lui 决定。

## 项目编号

| 编号 | 项目 | 仓库 |
|---|---|---|
| P1 | GDC / HKOS / MTOS 重构和改进 | `Yichuan97/guesty-data-sync`(GDC + HKOS)、`Yichuan97/MTOS`、`Yichuan97/GDC_Reconstruct`(方案) |

以后有新项目就往这张表加一行,事项前面带上项目编号。
