---
title: "DuckDB 日报 · 2026-12-17：Checkpoint 恢复修复与 JOIN 裁剪"
date: 2026-12-17 12:00:00 +0800
description: "主干修复 checkpoint 中断后旧元数据可能受损的问题，并合并多项运行时 JOIN 裁剪及扩展 API 改动。"
coverage_date: "2026-12-17"
---

覆盖窗口：北京时间 2026-12-17 00:00 至 2026-12-18 00:00（左闭右开）。核查时间：北京时间 2026-12-18 09:03。

## 今日速览

- **Checkpoint 恢复修复**：新 header 持久化前，不再原地重写旧 header 仍引用的元数据块。
- **JOIN 扫描裁剪**：复用整数键成员位图，提前排除确定命中的 ANTI JOIN 探测行；NULL 统计让更多行组可以安全跳过。
- **扩展接口**：V2 COPY FROM 可复用已注册表函数；C++ 新增 VARIANT 读写助手，两者均非稳定接口承诺。

## 重要 PR

### 已合并到主干

- [#29393：不重写当前 header 引用的元数据块](https://github.com/duckdb/duckdb/pull/29393)（carlopi，23:40 北京时间合并）：修复 checkpoint 中断时旧 header 可能指向损坏元数据的问题，不改文件格式。回归在写完 free list、尚未写入新 header 时人为中断，逐字节验证旧元数据未变，并重新打开数据库恢复出 1,001 行（含一条 WAL 插入）。空间回收优化 [#29518](https://github.com/duckdb/duckdb/pull/29518)（carlopi）仍开放。
- [#30402：精确单键 ANTI JOIN 过滤下推](https://github.com/duckdb/duckdb/pull/30402)与 [#30485：复用 perfect hash join 成员位图](https://github.com/duckdb/duckdb/pull/30485)（均为 lnkuiper，当日合并）：对符合条件的整数等值连接，扫描端可基于实际成员关系提早丢弃必然命中的 ANTI 探测行，保留 NULL，剩余行仍由 JOIN 检查。后者复用构建侧位图，并在区间完整时裁剪行组；有缺口时不按完整区间裁剪。[#30490](https://github.com/duckdb/duckdb/pull/30490)（Robinho-MR，同日合并）将中间扫描行数的断言限于默认向量宽度，SQL 结果断言仍覆盖其他宽度。
- [#30466：让 JOIN 行组裁剪利用 NULL 统计](https://github.com/duckdb/duckdb/pull/30466)（lnkuiper，当日合并）：扩展 Bloom 与前缀范围过滤对 NULL 安全单键和可空复合键的处理。作者的聚簇 NULL 安全单键 Bloom 用例扫描 96→3 个行组；另一个交错分布复合键用例仍为 96 个，两者结果均未改变。
- [#29835：小输入整数 GROUP BY 省去部分窄化转换](https://github.com/duckdb/duckdb/pull/29835)（dentiny，当日合并）：非 DEBUG 构建中，聚合输入的行数上界已知且不超过 2,048、键统计符合条件时，省去保值整型转换。按合并代码和测试，ORDER BY 仍可压缩；2,048 行夹具仍选用 perfect hash 聚合，2,049 行的转换对照保留。
- [#30475：V2 COPY FROM 复用表函数](https://github.com/duckdb/duckdb/pull/30475)与 [#30461：C++ VARIANT 读写助手](https://github.com/duckdb/duckdb/pull/30461)（均为 Robinho-MR，当日合并）：前者以绑定参数传入预期目标列，不改 COPY TO；后者在现有 V2 调用上封装逐行读取与构造，支持读取 shredded 值，但不是批量布局接口，新增助手标为 Unstable。
- [#30502：批量过滤和按编译目标选 bitpacking 内核](https://github.com/duckdb/duckdb/pull/30502)（lnkuiper，当日新建并合并）：批量处理选择掩码、有效性掩码和稠密前缀区间过滤，AArch64 启用 64 位批次。作者验证两种构建的单线程原生 TPC-H SF1 答案一致，未据此给出通用提速结论。

### 新提案，仍开放

- [#30506：COPY 输出的清理责任延续到下游接收](https://github.com/duckdb/duckdb/pull/30506)（Tishj，12 月 17 日新建）：由消费者记录可回滚的文件后再确认接收；未交接的文件仍归 COPY 管理，以覆盖文件已关闭、但交接前或交接过程中失败的情况。独立 COPY 不采用这一接收流程。

## 官方博客

[DuckDB Engineering Blog](https://duckdb.org/news/) 索引最新可核实文章仍是 12 月 16 日的 [dux 预览](https://duckdb.org/2026/12/16/the-duckdb-user-experience)，本期没有查到 12 月 17 日的新文章。RSS 未能直接读取。

## 方向观察

**推测**：这批扫描优化的共同点是先证明“不需要读”，再减少解码。#30485 用成员位图验证整数区间，#30466 用统计和过滤器判断整个行组；区间有缺口或数据交错时，收益可能消失。这是合并代码体现的局部方向，不是官方路线图。

## 覆盖与限制

以北京时间窗口筛选 GitHub，新建搜索返回 30 项、合并返回 41 项，两者有重叠；另按三个 UTC 子窗口检查最新更新时间，并回查入选 PR 的事件和实现。更新时间索引不等于完整历史讨论。性能和扫描量为作者的特定用例，未独立复测；主干合并不代表稳定版已经包含。
