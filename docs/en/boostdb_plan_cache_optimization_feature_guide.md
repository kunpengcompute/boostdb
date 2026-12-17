# MySQL Plan Cache Feature Guide

<!-- md-trans-meta sourceCommit=f0c696100db6505a3f5286c404df60f27c303f56 translatedAt=2026-12-10T05:53:22.608Z pushedAt=2026-12-10T06:33:14.556Z nl=2 -->

This document describes the MySQL plan cache feature for Percona-Server 5.7.44-53 and 8.0.43-34. It explains how to cache execution plans of prepared statements to improve OLTP performance, and is intended for users who deploy MySQL on Kunpeng servers running the openEuler OS.

## Feature Description<a id="EN-US_TOPIC_0000002261217842"></a>

### Introduction<a id="EN-US_TOPIC_0000002295815681"></a>

When an SQL statement is input into the MySQL server, it typically goes through several stages: lexical and syntactic analysis, optimization, execution plan generation, and execution. The primary output of the first three stages is the execution plan for the SQL statement. When there are multiple possible execution plans for an SQL statement, the optimizer selects the optimal one (usually the one that consumes the least system resources, including CPU and I/O) as the final execution plan to be executed. The process of generating execution plans can be time-consuming, especially when there are many possible execution plans.

Prepared statements use placeholders to replace values in SQL statements, thereby enabling template-based or parameter-based optimization for SQL statements. Traditional MySQL prepared statements can only save the time required for parsing and rewriting SQL statements. However, optimizing an SQL statement and generating an execution plan for it can be resource-intensive and time-consuming.

To address this issue, Kunpeng BoostKit introduces the MySQL plan cache feature. This feature caches the final execution plan of a prepared statement. When the `EXECUTE` statement is executed, the cached execution plan is directly used. This skips the entire execution plan generation process for the SQL statement to improve the execution performance, thus enhancing MySQL OLTP performance. This feature can improve the performance of Percona-Server 8.0.43-34 and Percona-Server 5.7.44-53 by approximately 10% and 5%, respectively, in sysbench read-only scenarios.

### Principles<a id="EN-US_TOPIC_0000002261222518"></a>

[Figure 1](#fig32415431294) shows the basic principles and process of the MySQL plan cache feature based on prepared statements.

**Figure 1** MySQL plan cache workflow<a id="fig32415431294"></a><br>
![Plan cache workflow: The system determines whether there is a reusable cached plan after responding to the EXECUTE request. If the applicability check is passed, the cached plan is reused, and the native optimization process is skipped.](figures/mysql_plan_cache_workflow.png "MySQL plan cache feature execution flow")

1. The system responds to the `EXECUTE` request and restores the execution context of the current prepared statement.
2. The system determines whether there is a cached plan that can be directly reused for the current query.
   - If a cached plan exists, the system checks the applicability of the plan and its context information.
   - If the applicability check is passed, the cached plan is restored and the query continues to be executed, with most of the optimization process skipped.
   - If the applicability check fails, the cached plan is invalidated and the native MySQL optimization process is used to generate a new execution plan.
3. If no cached plan exists for the current query, the optimization and execution plan generation are performed based on the native MySQL process.
4. After the optimization is complete, the system checks whether the current statement meets the cache conditions.
   - If the conditions are met, the current execution plan is cached for subsequent reuse by the same prepared statement.
   - If the conditions are not met, the query is executed according to the native MySQL process, and no cache is created.

The applicability check of MySQL plan cache focuses on the following aspects:

- Whether the current statement is still a prepared `SELECT` statement that can be cached.
- Whether the table metadata, number of table records, and execution environment are compatible with those when the plan is cached.
- Whether the environments that may affect the optimization result, such as `optimizer_switch` and the character set, have changed.
- Whether the number of table records has changed beyond the threshold defined by `plan_cache_allow_change_ratio`.
- Whether the access type, index, and sort direction of the rebuilt range access are consistent with those in the cached plan.

## Verified Environments<a id="EN-US_TOPIC_0000002261165610"></a>

This document provides guidance based on the Kunpeng server and openEuler OS. Before performing operations, ensure that your hardware and software meet the requirements.

**Hardware Requirements<a id="section152448269180"></a>**

**Table 1** Hardware requirements

| Item| Specification             |
| ------ | ------------------- |
|CPU|Percona-Server 8.0.43-34: Kunpeng 920 series processor|
|CPU|Percona-Server 5.7.44-53: Kunpeng 920 processor, new Kunpeng 920 processor model, or Kunpeng 950 processor|

**OS and Software Requirements**

**Table 2** OS and software requirements<a id="os-and-software-requirements-table"></a>

| Item | How to Obtain |
|--|--|
| OS | [openEuler 24.03 LTS SP3](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
| OS | [openEuler 22.03 LTS SP4](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso) |
| MySQL | Percona Server 8.0.43-34 (see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).) |
| MySQL | Percona Server 5.7.44-53 (see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).) |

## Feature Installation<a id="EN-US_TOPIC_0000002295742629"></a>

The optimized BoostDB-Percona version has integrated the MySQL plan cache feature by default. Therefore, you do not need to obtain the patch package separately and recompile and install the code.

The following steps are applicable to Percona-Server 8.0.43-34 and Percona-Server 5.7.44-53.

1. Install the corresponding optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).
2. Start and log in to the database, and check whether the new variables and status variables exist. For details, see "Running Percona" in [Percona Installation Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/Percona/kunpengpercona_03_0012.html).

   ```sql
   SHOW VARIABLES LIKE 'plan_cache%';
   SHOW STATUS LIKE 'Cached_plan%';
   ```

   If the preceding variables can be queried, the MySQL plan cache feature has been successfully enabled.

## Performance Benefits

Perform the sysbench test to measure the performance improvement before and after this feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html).

### Percona-Server 8.0.43-34

The MySQL plan cache feature can improve the performance of Percona-Server 8.0.43-34 by approximately 10% in sysbench read-only scenarios. [Figure 2](#mysql-plan-cache-perf-compare-8-0) shows the comparison before and after optimization.

**Figure 2** Performance comparison before and after the MySQL plan cache feature is enabled<a id="mysql-plan-cache-perf-compare-8-0"></a><br>
![Performance comparison before and after the MySQL plan cache feature is enabled](figures/en-us_mysql_plan_cache_perf_compare.png "Performance comparison before and after the MySQL plan cache feature is enabled")

### Percona-Server 5.7.44-53

The MySQL plan cache feature can improve the performance of Percona-Server 5.7.44-53 by approximately 5% in sysbench read-only scenarios. [Figure 3](#mysql-plan-cache-5-7-perf-compare) shows the comparison before and after optimization.

**Figure 3** Performance comparison before and after the MySQL plan cache feature is enabled<a id="mysql-plan-cache-5-7-perf-compare"></a><br>
![Performance comparison before and after the MySQL plan cache feature is enabled](figures/en-us_mysql_plan_cache_perf_compare_5_7.png "Performance comparison before and after the MySQL plan cache feature is enabled")

## Feature Usage<a id="EN-US_TOPIC_0000002295815685"></a>

> ![](public_sys-resources/icon_note.gif) **NOTE:**
> The MySQL plan cache feature controls whether plan cache is enabled through the system variable `plan_cache`. The global value affects the default behavior of new sessions, and the current session can override it through `SET SESSION plan_cache`. The feature uses `plan_cache_allow_change_ratio` to control the threshold for cached plan invalidation caused by changes in the number of table records; and `Cached_plan_count`, `Cached_plan_hits`, and `Cached_plan_invalidations` to observe the number of cached plans, number of cached plan hits, and number of cached plan invalidations, respectively.
>
> - `plan_cache` indicates whether to enable the execution plan cache. The value is of the Boolean type (`ON` or `OFF`). The default value is `ON`.
> - `plan_cache_allow_change_ratio` indicates the change threshold for the number of table records. The value is of the `double` type. The default value is `0.2`. If the value is `0`, the cache is not considered invalid due to changes in the number of table records.
> - `Cached_plan_count` indicates the number of cached execution plans at the global level.
> - `Cached_plan_hits` indicates the number of cached plan hits in the current session.
> - `Cached_plan_invalidations` indicates the number of cached plan invalidations at the global level.

1. View the plan cache configuration.

   ```sql
   SHOW VARIABLES LIKE 'plan_cache%';
   ```

2. Explicitly enable the MySQL plan cache feature in the current session if necessary.

   ```sql
   SET SESSION plan_cache = ON;
   ```

3. Create a sample table, and then precompile the `SELECT` statement.

   ```sql
   CREATE TABLE t_order (
     id INT PRIMARY KEY,
     user_id INT NOT NULL,
     order_status INT NOT NULL,
     KEY idx_user_status (user_id, order_status)
   );
   ```

   Precompile the `SELECT` statement.

   ```sql
   PREPARE stmt_order
   FROM 'SELECT id FROM t_order WHERE user_id = ? AND order_status = ?';
   ```

4. Run the same `EXECUTE` statement multiple times, and observe the cached plan creation and hit status using status variables.

   ```sql
   SET @uid = 10001;
   SET @status = 1;

   EXECUTE stmt_order USING @uid, @status;
   EXECUTE stmt_order USING @uid, @status;
   EXECUTE stmt_order USING @uid, @status;

   SHOW GLOBAL STATUS
   WHERE Variable_name IN ('Cached_plan_count', 'Cached_plan_invalidations');
   SHOW SESSION STATUS LIKE 'Cached_plan_hits';
   ```

   Generally, the first execution is optimized based on the native process, and the cache is created when the conditions are met. If the cached plan is successfully reused in subsequent executions, `Cached_plan_hits` increases.

5. View the configuration of the change threshold for the number of table records.

   ```sql
   SELECT @@session.plan_cache_allow_change_ratio;
   ```

6. To adjust the cache invalidation sensitivity of the current session, modify `plan_cache_allow_change_ratio`.

   ```sql
   SET SESSION plan_cache_allow_change_ratio = 0.2;
   ```

7. To disable plan cache of the current session, run the following command:

   ```sql
   SET SESSION plan_cache = OFF;
   ```

8. (Optional) To observe the thread-level memory occupied by plan cache, you can view the `memory/sql/plan_cache_mem_root` event item in `performance_schema.memory_summary_by_thread_by_event_name`.

   ```sql
   SELECT thread_id
   FROM performance_schema.threads
   WHERE processlist_id = CONNECTION_ID();

   SELECT event_name, current_number_of_bytes_used
   FROM performance_schema.memory_summary_by_thread_by_event_name
   WHERE event_name = 'memory/sql/plan_cache_mem_root';
   ```

## Function Constraints<a id="EN-US_TOPIC_0000002300986149"></a>

### Statement Types<a id="EN-US_TOPIC_0000002266497158"></a>

- Non-`SELECT` statements are not supported.
- Queries using non-prepared statements are not supported.
- Currently, each query block supports access to only a single table; the SQL statement as a whole can access other tables through restricted scalar subqueries.
- `WITH ROLLUP` is not supported.
- Set operation statements, including `UNION`, `INTERSECT`, and `EXCEPT`, are not supported.
- `LOCK TABLES`-related scenarios are not supported.
- Stored procedures and functions are not supported.
- Full-text index access paths are not supported.
- Queries related to temporary tables, system tables, `information_schema`, `performance_schema`, and system views are not supported.
- For Percona-Server 8.0.43-34, tables that use a secondary engine are not supported.
- If user variables or system variables are directly used in SQL expressions, plan cache is not supported.
- Subqueries are supported only in restricted scenarios, and generally must be non-correlated scalar subqueries. Special subqueries derived from `MAX/MIN` conversion, multi-row subqueries, and `UNION` subqueries are not supported.
- When the parameter type is inconsistent with the type of the comparison object, and type conversion is required after parameter binding to generate conversion items such as `Item_int_with_ref` (for example, comparing a `BIGINT` type with `?`), plan cache is not established. Other complex expressions that depend on item conversion during the execution phase may also fail to establish a plan cache.
- The following constraints apply to Percona-Server 5.7.44-53:
   - Parameter type conversion: When a `BIGINT` or temporal column is compared with `?`, and conversion items such as `Item_int_with_ref` and `Item_time_with_ref` need to be generated after parameter binding, plan cache is not established. Whether this limitation is triggered depends on the condition rewrite performed after parameter binding.
   - Derived tables: Queries containing derived tables do not establish plan cache.
   - `HAVING` and aggregate expressions: Queries that contain `HAVING` often do not establish the plan cache because temporary aggregate references are generated in the execution phase, especially when `HAVING` includes aggregate conditions. Aggregate results in the `SELECT` list that continue to participate in further computation (for example, `SUM(b) + 1`) may also prevent plan caching.
   - Hidden fields: No plan cache entry is created when the optimizer needs to add hidden fields to a query block during optimization, for example when some `ORDER BY` expressions are converted by the optimizer into generated columns.

### Cache Invalidation Conditions<a id="EN-US_TOPIC_0000002300987093"></a>

- The table structure changes, or other DDL operations cause the cached plan to be incompatible with the current metadata.
- Prepared statements are re-preprocessed.
- Key options in `optimizer_switch` that affect the cached plan, or `character_set_client`, change.
- The number of table records has changed beyond the threshold specified by `plan_cache_allow_change_ratio`.
- The rebuilt range access differs from the cached plan in access type, index, or sort direction.
- After `OPTIMIZE TABLE` is executed on the target table, the cached plan may become invalid.
- During plan restoration, if the system detects that the environment does not match or the restoration fails, the old cached plan will become invalid immediately and the native optimization process will be used.

## Security Check and Hardening<a name="EN-US_TOPIC_0000002543538365"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![ASLR security hardening screenshot: the operation and result of writing 2 to randomize_va_space to enable ASLR](figures/en-us_image_0000002504021297.png)

## Change History

|Version|Date|Description|
|--|--|--|
|01|2026-12-30|This is the first official release.|
