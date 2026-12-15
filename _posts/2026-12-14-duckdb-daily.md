---
title: "DuckDB 日报 · 2026-12-14：自定义索引接入核心扫描，LIMIT BY 合并"
date: 2026-12-14 12:00:00 +0800
description: "DuckDB 主线合入初版自定义索引 C API、分组限行和 VARIANT 读取优化；字典常量输出与并行压缩写出仍在评审。"
coverage_date: "2026-12-14"
---

覆盖窗口：北京时间 2026-12-14 00:00 至 2026-12-15 00:00（左闭右开，对应 UTC 12-13 16:00 至 12-14 16:00）。核查时间：北京时间 2026-12-15 09:06。

## 今日速览

- 初版 V2 自定义索引 C API 合并，核心扫描不再只针对 ART。
- `LIMIT BY` 合并，可按排序为每组保留若干行；三种 VARIANT 操作也不再先重建整批分列数据。
- 字典过滤命中单个值时输出常量、CSV/JSON 并行分帧压缩写出，都是新提案。

## 重要 PR

- **[#30182 自定义索引 C API 与通用索引扫描](https://github.com/duckdb/duckdb/pull/30182) · Maxxen · 窗口内已合并。** 扩展可声明索引支持匹配哪些表达式，并通过回调返回行 ID；核心负责匹配过滤条件、限制候选数量、回退顺序扫描以及对行 ID 排序去重。当前是非持久化、非缓冲管理的初版接口，不代表扩展迁移完成，也不代表通用持久化索引已开放。
- **[#29786 按组限行 `LIMIT BY`](https://github.com/duckdb/duckdb/pull/29786) · Dtenwolde · 窗口内已合并。** `ORDER BY ts DESC LIMIT 3 BY device_id` 可写出“每台设备取最新三行”，也支持组内 `OFFSET`；目前必须有 `ORDER BY`。底层仍可走窗口函数加过滤，只有符合条件的计划才可能消除窗口，不是全场景固定加速。
- **[#30084 直接读取分列存储的 VARIANT](https://github.com/duckdb/duckdb/pull/30084) · xproblematique · 窗口内已合并。** `variant_typeof`、`variant_extract` 的一般路径和 `variant_normalize` 改为直接遍历分列向量，不再先把整批还原为未分列的中间值；VARIANT 转其他类型的 cast 不在本次范围。这是执行层少做重建，不等同于文件只读取某个字段。
- **[#30361 字典单值命中输出常量向量](https://github.com/duckdb/duckdb/pull/30361) · lnkuiper · 窗口内新建，核查时 open。** Parquet 与原生 DICT_FSST 扫描中，如果可缓存的纯谓词只命中一个非 NULL 字典项，存活行便可共用一个常量；NULL、多项命中及自适应谓词仍走原路径。作者的单线程热数据字符串聚合样例耗时分别减少 35.5%（原生）和 23.8%（未压缩 Parquet v1），部分对照场景小幅退化。
- **[#30359 并行分帧压缩 CSV/JSON 写出](https://github.com/duckdb/duckdb/pull/30359) · Robinho-MR · 窗口内新建，核查时 open。** 写出端将数据分帧并行压缩，再按顺序写入，让 DuckDB 自己写的压缩文件也能并行读回。作者约 500 MB、8 线程样例中，`json.gz` 写出从 10.7 秒降到 3.55 秒；单线程 `json.zst` 样例则从 3.6 秒升到 6.1 秒。
- **[#30331 外部哈希连接溢写回归](https://github.com/duckdb/duckdb/pull/30331) · grvpuri · 窗口内新建，核查时 open。** 分区收到零星行时先攒批，同时避免字符串追加反复遍历堆链；512 分区、单列 VARCHAR 的追加微基准由 615.2 降到 107.1 ns/行，不是整条 JOIN 的计时。
- **[#30332 提前计算已就绪的跨列过滤](https://github.com/duckdb/duckdb/pull/30332) · lnkuiper · 窗口内新建，窗口后合并。** 原生扫描若已读到 A、B 两列，可先做便宜的 `A < B`，再对剩下的行读 C 或执行其过滤；作者的单线程 1/32 通过率样例为 57.22 → 18.80 ms，全通过对照基本不变。合并发生在北京时间 12 月 15 日 01:05，不计入本期合并数。
- **[#29326 原生行组基数上界](https://github.com/duckdb/duckdb/pull/29326) · dentiny · 窗口内更新，核查时 open。** 新修订把估算下沉到存储层，对未被 zonemap 排除的组使用物理行数，不在规划时逐组计算 MVCC 可见行数。这样估算可能更宽松；[同轮评审](https://github.com/duckdb/duckdb/pull/29326#pullrequestreview-6325499015)仍指出构建和回退问题，旧稿的点查计时不作为新修订数据。

## 官方博客

[官网文章索引](https://duckdb.org/news/)与 [Atom feed](https://duckdb.org/feed.xml)均未发现覆盖窗口内的新文章；索引最新仍是 12 月 9 日的 jOOQ 动态分析查询文章。

## 方向观察（推测）

这些改动共同减少了扩展和算子重复做的工作：[#30182](https://github.com/duckdb/duckdb/pull/30182) 把通用索引扫描交回核心，[#30084](https://github.com/duckdb/duckdb/pull/30084) 避免重建 VARIANT，[#30361](https://github.com/duckdb/duckdb/pull/30361) 则尝试保留扫描已经知道的单值信息。这是对这些补丁的归纳，不是发布路线图；持久化索引、其他 VARIANT 操作与更宽的扫描适用性需要分别验证。

## 覆盖与限制

GitHub 分时段检索返回 39 个新开 PR、45 个窗口内合并 PR、134 个最后更新时间在窗口内的 PR（类别可重叠；后续再更新可使旧活动不出现在更新时间筛选中）。只筛选有实质影响的变化；性能数字来自作者所列实验，未独立复测；合并主线不等于稳定版可用。
