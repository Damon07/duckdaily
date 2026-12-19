---
title: "DuckDB 日报 · 2026-12-18：加法连接估算、PEG 解析与 time_bucket"
date: 2026-12-18 12:00:00 +0800
description: "三表加法连接估算不再受操作数顺序影响，PEG 解析减少 token 复制；固定宽度 TIMESTAMP 分桶提速仍在评审。"
coverage_date: "2026-12-18"
---

覆盖窗口：北京时间 2026-12-18 00:00 至 12-19 00:00（左闭右开）；UTC 为 12-17 16:00 至 12-18 16:00。实际核查：北京时间 2026-12-19 09:00 起。

## 今日速览

- [#30274](https://github.com/duckdb/duckdb/pull/30274) 已合并：三表加法内连接的基数估算不再受加数顺序影响；没有统计信息时仍可能高估。
- [#30456](https://github.com/duckdb/duckdb/pull/30456) 已合并：PEG 解析结果减少 token 文本复制；作者微基准的指令数几何平均下降 3.4%。
- [#30542](https://github.com/duckdb/duckdb/pull/30542) 新提案：固定宽度的 TIMESTAMP 分桶按 chunk 预计算不变量。机器人在特定 ARM 单线程基准中测得明显提速，尚未合并。

## 重要 PR

### 查询优化与执行

- [#30274：让加法内连接的估算与操作数顺序无关](https://github.com/duckdb/duckdb/pull/30274)（kevintruong，17:24 合并）。对符合条件的三表整数内连接，如 `b.pos = a.pos + c.d`，根据不同值和唯一性证据选择估算用的列，不改变等值推导。单次调用的整数 `range` / `generate_series` 可提供单列唯一性证据；不能推广到带输入的相关调用。无统计 CSV 对照中，交换加数后的两个估值都是 173,340,000，实际为 119,810：消除写法差异不等于提高所有估值的准确性。
- [#30530：只约束当前连接子集的过滤域](https://github.com/duckdb/duckdb/pull/30530)（kyle-cheung，09:58 新建，开放）。当等价类混合有统计的 DuckDB 表与缺少适用统计的 Parquet 扫描时，提案允许对证据充分的连接子集单独收紧估算，不把该约束推广到包含未过滤或统计不足列的子集。
- [#30542：移出 TIMESTAMP 分桶的逐行不变量](https://github.com/duckdb/duckdb/pull/30542)（leviathan0992，17:55 新建，开放）。固定时长宽度在 chunk 内预计算；offset 重载仍可接受逐行变化的 offset。不适用于按月、动态宽度、DATE 或 TIME。[机器人评审](https://github.com/duckdb/duckdb/pull/30542#pullrequestreview-6410713816)以 ARM 单线程、2,000 万行重复 7 次取中位数：普通分桶约 0.58 → 0.14 秒，逐行 offset 约 1.23 → 0.99 秒。不是全场景收益，也不是人工批准。
- [#30538：不合并重复的易变聚合](https://github.com/duckdb/duckdb/pull/30538)（KassaSana，16:00 新建，开放）。绑定阶段不再把两次 `sum(nextval('s'))` 当作同一个聚合，仍允许通过别名引用同一结果。这是语义修正，不是关闭普通聚合的去重。

### 存储与文件写入

- [#30539：DuckLake 升级暴露的分区 COPY 等问题](https://github.com/duckdb/duckdb/pull/30539)（pdet，16:10 新建，开放）。混合 VARIANT 键可能比较相等却对应不同的待写分区，导致一个分区未被排空；`1` 与 `'1'` 还可能落到同一目录而撞文件名。提案分别修正排空顺序、比较规则和同目录编号，还包含字典向量的 Top-K 过滤改动；这些是独立变更。
- [#30506：跟踪 COPY 文件直到语句结束](https://github.com/duckdb/duckdb/pull/30506)（Tishj，当日修订，开放）。原先需显式启用的方案改为统一生命周期：下游失败时清理仍归核心管理的新建本地文件，正常提前关闭独立导出结果不应删除导出；远端文件不在这条清理路径内。[后续评审](https://github.com/duckdb/duckdb/pull/30506#pullrequestreview-6415019208)在覆盖窗口之后指出仍有阻塞项：提交已成功后若写 profiling 或自动 checkpoint 报错，当前补丁仍可能误删已提交语句的文件。
- [#30523](https://github.com/duckdb/duckdb/pull/30523) 与 [#30543](https://github.com/duckdb/duckdb/pull/30543)（dentiny，当日新建，均开放）。前者用向量级位图代替行组级更新标记，避免一行更新便让同组未更新向量失去扫描快路径；后者让按行 Fetch 先判断目标行是否真的更新过，再决定是否走 MVCC 版本链。两个优化针对不同访问环节。
- [#30549：MinGW 校验和故障诊断](https://github.com/duckdb/duckdb/pull/30549)（Robinho-MR，当日关闭、未合并）。诊断分支回退 [#29393](https://github.com/duckdb/duckdb/pull/29393) 后，仍有 357 个 DuckLake 测试因相同校验和症状失败。[诊断结果](https://github.com/duckdb/duckdb/pull/30549#issuecomment-7843575741)不支持把问题归因于该 checkpoint 修复；主线没有因此回退，根因尚未确认。

### 解析与构建

- [#30456：PEG 解析结果不再复制部分 token 文本](https://github.com/duckdb/duckdb/pull/30456)（Dtenwolde，18:13 合并）。关键字、数字、运算符引用寿命更长的 token 文本；标识符移动所有权；列表范围从最后一个有位置的子项取得。作者解析微基准的指令数几何平均下降 3.4%，实测用时几何平均下降 2.2%，不代表 SQL 执行也加速。
- [#30467](https://github.com/duckdb/duckdb/pull/30467)（smvv，17:08 合并）给优化器和公共测试划分命名 unity 构建组，缩小日常改动需要重编译的范围。[#30489](https://github.com/duckdb/duckdb/pull/30489)（Robinho-MR，17:08 合并）为 macOS Debug 加上 sanitizer 启动探针：ASan 自身挂起时可继续跑 UBSan，但会跳过部分覆盖，不能把绿灯当成 ASan 或相应 ADBC 测试通过。

## 官方博客

[工程博客](https://duckdb.org/news/)和[官方订阅源](https://duckdb.org/feed.xml)均未见 12 月 18 日的新文章。两处最新一篇仍是 Hannes Mühleisen 于 12 月 16 日发布的 [dux 本地图形界面预览](https://duckdb.org/2026/12/16/the-duckdb-user-experience)，不计作本日新增。

## 方向观察（推测）

连接估算和 MVCC 扫描分别出现了同一种取舍：把证据限定在它实际成立的范围内。估算端是当前参与连接的子集，扫描端是发生过更新的向量或行。这样能减少保守回退，但前提是没有把局部统计或可见性错误地推广到整个查询；无统计 CSV 的高估就是一个反例。这是观察，不是官方路线图。

## 覆盖与限制

按 GitHub 的创建与合并时间检索，本窗口返回 26 个新建、6 个合并 PR；另分段筛看更新并以 PR、提交或讨论日期核对实质变化。更新查询反映当前的最后更新时间，不能穷尽此后又有活动的旧 PR；正文只选重要事项。本文列出的合并项已进入主线，不等于已随稳定版本发布；性能数据来自关联 PR，未独立复测。
