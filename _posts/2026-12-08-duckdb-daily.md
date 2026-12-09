---
title: "DuckDB 日报 · 2026-12-08：Parquet 解码、哈希聚合内存与签名扩展仓库"
date: 2026-12-08 12:00:00 +0800
description: "Parquet 字符串解码加速并修复一处 Bloom 误剪枝，低线程哈希聚合提前为扩容腾出预算。官网发布第三方签名扩展仓库指南。"
coverage_date: "2026-12-08"
---

覆盖窗口：北京时间 2026-12-08 00:00 至 2026-12-09 00:00（左闭右开，对应 UTC 12 月 7 日 16:00 至 12 月 8 日 16:00）。实际核查：北京时间 2026-12-09 08:59。

## 今日速览

- **Parquet 读得更快，也避免漏读。** 主线加快特定字符串页和数字解码；另一项修复禁止拿计算后字符串直接查原列的 Bloom filter。
- **哈希聚合提前为扩容算账。** 一、两线程时，把旧指针表与即将分配的新表同时计入预算；提前 Combine 后仍允许 spill 的改动另在评审。
- **官网给出签名扩展的分发做法。** 按主机名注册需要 2.0.1 或更新版本；签名验证发布者身份，不解决二进制兼容。

## 重要 PR

### Parquet：少做解码工作，不能少读符合条件的行

- [#30012：加速 Parquet 字符串扫描和 Delta 解码](https://github.com/duckdb/duckdb/pull/30012) · @lnkuiper · **当日合入 main**。PLAIN 字符串页证实剩余内容是 ASCII 后，可跳过逐字符串 UTF-8 校验；稀疏的 DELTA_LENGTH_BYTE_ARRAY 读取只校验和物化选中值；DELTA_BINARY_PACKED 改为批量解包。作者在单线程、热缓存、未压缩的 TPC-H SF1 测试中，v1 comments 扫描从 208.3 ms 降到 72.1 ms，稀疏 v2 快 1.14–1.22 倍，未过滤 v2 则慢约 1.5%。这不是远程 I/O 提速数据。
- [#29965：修复计算表达式触发的 Parquet Bloom 误剪枝](https://github.com/duckdb/duckdb/pull/29965) · @Tishj · **当日合入 main**。包含 `regexp_replace` 的可选过滤器现在保留计算表达式，避免把变换后的值拿去查原列 Bloom。回归案例中两个计数从错误的 0、0 恢复到 1000、1000。

### 聚合与连接：管住扩容峰值，避免多算分组基数

- [#29932：把下次指针表扩容计入内存预算](https://github.com/duckdb/duckdb/pull/29932) · @DinosL · **当日合入 main**。普通哈希聚合在一、两线程下提前 spill；若已不能 spill，则清空指针表而非继续扩容。修复的是新旧表并存的瞬时峰值，不是通用内存上限调整。
- [#30038：提前 Combine 后允许 spill 和扩展 radix 分区](https://github.com/duckdb/duckdb/pull/30038) · @lnkuiper · **当日新建，未合并**。例如 `UNION ALL` 一侧先完成时，提案让其他输入继续调整分区和 spill，待全部完成再对齐分区；已对齐的输入保留快路径。
- [#30027：分组估算复用 INNER JOIN 等值关系](https://github.com/duckdb/duckdb/pull/30027) · @lnkuiper · **当日合入 main**。同值连接键出现在两侧 `GROUP BY` 时，估算把它们当成一个维度，避免高估分组数；这是代价估算，不改变 SQL 结果。

### 正确性与扩展接口

- [#29936：按快照可见行数折叠 COUNT(*)](https://github.com/duckdb/duckdb/pull/29936) · @Robinho-MR · **当日合入 main**。若行组统计本身精确，仅有未提交改动不再阻止按统计求 `COUNT(*)`；本事务自己的改动计入，其他事务未提交的改动不计入。
- [#29993：修复 IEJoin 漏掉可匹配的 NULL](https://github.com/duckdb/duckdb/pull/29993) · @carlopi · **当日合入 main**。次级条件用 `IS NOT DISTINCT FROM` 时，NULL 不能提前从候选中剔除，须交给该条件按 NULL 可相等的语义判断。
- [#30029：V2 C/C++ API 支持扩展注册虚拟文件系统](https://github.com/duckdb/duckdb/pull/30029) · @Robinho-MR · **当日新建，未合并**。提案让扩展为自定义路径前缀注册打开、读取等回调；这批回调是同步接口，不包含外部异步完成。

## 官方博客

[Third-Party Extension Repositories for DuckDB](https://duckdb.org/2026/12/08/create-extension-repository) · **官方日期 2026-12-08** · Carlo Piovesan、Roland Bouman、Geertjan Wielenga。2.0 引入第三方扩展仓库，2.0.1 改进主机名注册；客户端获取并固定仓库公钥，安装和每次加载时验证签名。内网可用客户端能够访问、证书有效的 HTTPS，但该方式不支持向下载端点发送认证请求头。团队可用它分发内部扩展，仍需为目标 DuckDB 版本与平台分别构建。

## 方向观察

**推测：** 主线在把保守判断做得更精细，而不是一律多读或多留内存：解码证明限于单页，Bloom 剪枝限定到适用的原列条件，聚合扩容则在分配前计入峰值。三个改动都有明确边界；尤其是远程扫描和不同并发下的收益，不能从单项作者基准外推。

## 覆盖与限制

核心仓库检索返回 57 个新建 PR、57 个合并 PR、112 个在窗口内最后更新的 PR（分段去重，可能与前两组重叠）和 13 个新建 issue；更新检索不是完整讨论时间线。官网列表与 Atom 源均核对了本日文章。性能数字来自 PR 作者，未独立复测；合入 main 不等于稳定版可用。
