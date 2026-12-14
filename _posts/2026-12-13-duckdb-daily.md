---
title: "DuckDB 日报 · 2026-12-13：外连接 Top-N 下推与 CHECKPOINT 后的选择性扫描"
date: 2026-12-13 12:00:00 +0800
description: "新提案尝试在外连接前减少输入，并让原生列在 CHECKPOINT 后保留选择性扫描能力；Hive 分区 ASOF 有结果正确性修复提案。"
coverage_date: "2026-12-13"
---

**覆盖窗口：** 北京时间 12 月 13 日 00:00（含）至 12 月 14 日 00:00（不含），即 UTC 12 月 12 日 16:00 至 12 月 13 日 16:00。实际核查：北京时间 12 月 14 日 08:59–09:00。

## 今日速览

- **外连接前先取 Top-N。** 若排序只依赖保留侧，可以减少进入连接的行；连接后仍应用原来的排序、LIMIT 和 OFFSET。
- **CHECKPOINT 不该让点选式扫描退回整向量解码。** 新 PR 拟补齐压缩状态，避免同一数据库重开前后行为不同。
- **ASOF 正确性。** Hive 分区键有两列或更多时，作者报告某些查询误返回空结果，修复仍在评审。

## 重要 PR

以下 PR 均为覆盖日新开、核查时未合并。

- [#30254 · 外连接保留侧 Top-N 下推](https://github.com/duckdb/duckdb/pull/30254)，**@itsKarad**。LEFT JOIN 的左侧每行至少产生一行，因此若排序只依赖左侧，连接前可先取 `LIMIT + OFFSET` 个候选，RIGHT JOIN 对称。原 Top-N 必须保留：一位客户有多张订单时，OFFSET 跳过的是连接结果，不是客户。作者的至多一单/客户样例报告 34 → 5 ms，不能代表所有分布。
- [#30236 · CHECKPOINT 时保留压缩状态](https://github.com/duckdb/duckdb/pull/30236)，**@p1p1bear**。写 checkpoint 的 segment 路径绕过压缩函数登记，选择性扫描可能走通用的整向量扫描后切片；重开时会重新登记。提案让 checkpoint 和磁盘加载走同一助手，混合压缩仍回退。作者的单线程宽 VARCHAR 文件用例：main 同进程 188.62 ms、重开 3.26 ms；提案两者约 3.3 ms，结果相同。
- [#30268 · 修复 Hive 多分区键的 ASOF JOIN](https://github.com/duckdb/duckdb/pull/30268)，**@yibol9768-alt**。已按等值键分区时，分区内排序键只编码不等式列，不应再按等值键前缀解读。提案还避免尾部空分区覆盖已有就绪结果，回归覆盖两到三键及不匹配分区。
- [#30274 · 加法等值连接估算不再依赖操作数顺序](https://github.com/duckdb/duckdb/pull/30274)，**@kevintruong**。在特定三表整数等值连接中，`a.pos + c.d` 和 `c.d + a.pos` 原本选用不同列域；提案统一取值策略。作者复现的两种写法从估算 1.8 亿和 60 万变成均 60 万，但实测仍是 119,810 行，估算一致不等于准确。
- [#30265 · 聚合合并时保留 NULL 排序键](https://github.com/duckdb/duckdb/pull/30265)，**@kevintruong**。复制到空聚合状态时不应丢掉排序键的 NULL 标志，否则分布到不同部分状态可能改变 `arg_min_nulls_last` / `arg_max_nulls_last` 结果。新增测试检查两种合并顺序。
- [#30241 · 避免 CSV 类型下推错误截断 DECIMAL](https://github.com/duckdb/duckdb/pull/30241)，**@AllyNav**。同一列同时有嵌套和顶层且目标不同的转换时，不应把其中一种转换下推到读取器。新增两个投影顺序的对照，覆盖作者报告的静默截断。

## 官方博客

交叉核对 [DuckDB Engineering Blog](https://duckdb.org/news/) 与 [官方 Atom](https://duckdb.org/feed.xml)，覆盖日未见新文章。

## 方向观察（推测）

Top-N 与选择性扫描都是把工作限制在真正需要的候选上，但安全条件不同：前者靠外连接保留侧的语义，后者靠列段可用的压缩回调。两者都还在评审，不能当作发布计划。另有 ICU 字典缓存提案 [#30246](https://github.com/duckdb/duckdb/pull/30246) 当天开出，但在窗口后、核查前已关闭未合并，不计作已落地优化。

## 覆盖与限制

GitHub 公开搜索返回 31 个新建 PR、0 个合并 PR、52 个最后更新时间在窗内的 PR、15 个新建 issue；集合可能重叠，更新时间不代表所有讨论事件。性能数字来自作者，未独立复跑。
