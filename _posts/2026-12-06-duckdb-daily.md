---
title: "DuckDB 日报 · 2026-12-06：异步文件打开卡死有修复提案，原生 GZIP 合入主线"
date: 2026-12-06 12:00:00 +0800
description: "Parquet 异步打开失败的唤醒锁顺序有修复提案；主线替换 DEFLATE/GZIP 实现，另有两份 Iceberg 谓词裁剪报告。"
coverage_date: "2026-12-06"
---

**覆盖窗口：** 北京时间 2026-12-06 00:00 至 2026-12-07 00:00（左闭右开），即 UTC 2026-12-05 16:00 至 2026-12-06 16:00。  
**实际核查：** 2026-12-07 09:04（北京时间）。

## 今日速览

- **Parquet 异步打开失败可能卡住查询。** 释放扫描锁后再唤醒的修复仍开放；贡献者在非 TSan 的 RelDebug 构建也复现了卡死。
- **原生 GZIP 实现已合入 main。** 同时用于 `.gz` 文件和 Parquet GZIP 页；单独的编解码对照不等同于整个查询提速。
- **等价谓词可能读不同数量的 Iceberg 文件。** 两份开放报告分别涉及统计化简后的 OR 和布尔谓词的双重否定。

## 重要 PR 与问题

| 变化 | 作者、核查状态 | 变更与意义 |
|---|---|---|
| [#29882：异步打开失败后在锁外唤醒扫描](https://github.com/duckdb/duckdb/pull/29882) | Robinho-MR · **提案，14:56 新建** | 先在扫描锁内记录错误及失败标记，再释放锁唤醒；不允许扫描把尚未记录错误的失败当作正常结束。作者在 [非 TSan 对照](https://github.com/duckdb/duckdb/pull/29882#issuecomment-7457275847) 中报告，旧版 8/20 次触及 60 秒超时，补丁版 40/40 次通过。这不是已发布修复。 |
| [#29654：用原生 DEFLATE/GZIP 替换 miniz](https://github.com/duckdb/duckdb/pull/29654) | Robinho-MR · **02:39 合入 main** | 作者在 ARM 单线程、相同 CSV 类输入上的独立编解码对照，压缩约 17→40 MB/s，32 KiB 缓冲的流式解压约 322→402 MB/s；PR 中另一组端到端 Parquet 结果跨引擎基线，不能全归因于编解码改动。 |
| [#29834：ART 写 WAL 时固定当前索引缓冲区](https://github.com/duckdb/duckdb/pull/29834) | artjomPlaunov · **04:50 合入 main** | 逐缓冲区持有 `SegmentHandle` 直到复制结束，不再保留已解除固定的裸地址。这是索引缓冲区可驱逐的前置工作，不是已启用驱逐。 |
| [#29892：用计数检查未提交行版本](https://github.com/duckdb/duckdb/pull/29892) | dentiny · **提案，21:52 新建** | 每个使用逐行版本数组的向量维护未提交插入、删除计数，分区统计检查不必在锁内遍历整组版本 ID。作者特定 50 万行 RelDebug 用例中，单连接 `COUNT(*)` 约 3,598→10,198 QPS，过滤连接约 5,934→5,971 QPS；这是减少版本检查成本，不是改变行组快照或可见性。 |
| [#29883：几何段裁剪修复回移 v2.0](https://github.com/duckdb/duckdb/pull/29883) | tech-aakash · **提案，16:49 新建** | 已合入 main 的 [#29587](https://github.com/duckdb/duckdb/pull/29587) 有了维护分支回移：拆列几何的计算谓词不再用不适用的物理统计裁剪，直接 NULL 判断保留裁剪。回移未合并。 |
| [#29889](https://github.com/duckdb/duckdb/issues/29889)、[#29890](https://github.com/duckdb/duckdb/issues/29890)：等价条件的裁剪差异 | 2162174202-sudo · **开放问题报告** | 前者报告 OR 化简后等值条件留在扫描上方，读 10/10 文件，直接等值读 1/10。后者报告等价 De Morgan 写法读 5/10，直接布尔条件读 1/10；10/10 是另一条含取模谓词的对照。文件数来自报告者的 Iceberg 用例，不是核实的原生或 Parquet 行组读数。 |

另外，[#29806](https://github.com/duckdb/duckdb/pull/29806)（Robinho-MR）于 01:03 合入 main：缩小字典连接测试数据后，固定预期构建侧，避免测试在没有触发目标路径时也通过。同期合入维护分支的 [#29801](https://github.com/duckdb/duckdb/pull/29801) 只回移测试修复，不等于 [S3 导出修复 #29800](https://github.com/duckdb/duckdb/pull/29800) 已回移。

## 官方博客

[官网新闻页](https://duckdb.org/news/)和 [Atom 订阅源](https://duckdb.org/feed.xml) 均未见窗口内新文；[公开最新稳定版](https://github.com/duckdb/duckdb/releases/latest)仍为 **v2.0.1**。

## 方向观察（推测）

今天更值得同时测的是**读了多少、花在哪里、失败后能否退出**。#29654 降低编解码 CPU 成本，两个 Iceberg 报告涉及实际读取范围，#29882 则要求出错后唤醒并正确报错；三者不能用同一项吞吐指标判断。做扫描回归测试时，可分别固定压缩输入、核对扫描过滤与文件数，再加一个打开失败且不能返回部分成功的用例。这不是项目路线图。

## 覆盖与限制

公开 GitHub 索引返回 15 项新建 PR、4 项合并 PR、34 项最近更新落在窗口内的 PR，以及 3 项新建 issue；PR 集合有重叠，最近更新时间不能穷举讨论进展。重点状态按原始 PR、问题报告和合并记录核对，性能与复现数据未独立复跑。
