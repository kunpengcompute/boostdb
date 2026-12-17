# Release Notes

<!-- md-trans-meta sourceCommit=bd2eeb0d5bc6c1e3d1e9a4d9bf66feb53c790637 translatedAt=2026-12-08T17:03:09.000Z pushedAt=2026-12-11T11:23:38.000Z -->

## 26.3.0

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. <br>- Released the MySQL plan cache feature for Percona 5.7.44-53. <br>- Released the MySQL Binlog group commit two-phase decoupling feature.<br>- Released the MySQL memory compression optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 26.3.0 |

#### Software Versions

| Feature Name | Software Type | Version |
| --- | --- | --- |
| MySQL plan cache | OS | openEuler 24.03 LTS SP3 or openEuler 22.03 LTS SP4 |
| MySQL plan cache | Percona | Percona-Server 5.7.44-53 |
| MySQL plan cache | Boost | boost_1_59_0 |
| MySQL plan cache | Patch | 0001-add-plan-cache-to-improve-select-performance-mysql57.patch |
| MySQL Binlog group commit two-phase decoupling | OS | openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3 |
| MySQL Binlog group commit two-phase decoupling | Percona | Percona-Server 8.0.43-34 |
| MySQL Binlog group commit two-phase decoupling | Boost | boost_1_77_0 |
| MySQL Binlog group commit two-phase decoupling | Patch | 0001-feat-add-deferred-redo-flush-at-prepare.patch |
| MySQL memory compression optimization | OS | openEuler kernel 6.6.0-184.0.0.166 |
| MySQL memory compression optimization | Percona | Percona-Server 5.7.44-53 |

#### Hardware Versions

| Feature Name | Item | Requirements |
| --- | --- | --- |
| MySQL plan cache and MySQL Binlog group commit two-phase decoupling | Processor | Kunpeng 920, Kunpeng 920 new model, or Kunpeng 950 |
| MySQL memory compression optimization | Processor | Kunpeng 920 new model |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

The MySQL memory compression optimization feature depends on the target kernel extensions. The control group configuration in the guide requires the cgroup v1 memory controller and cannot be directly used in environments that provide only cgroup v2. The related OS parameters may affect other processes, and they must be configured and verified according to the guide. Data compressed by zram still occupies physical memory. The InnoDB buffer pool size should be determined based on actual memory usage, compression effect, and workload latency. The zram device capacity does not guarantee that out of memory (OOM) events will not occur.

### Version Description

#### Change Description

##### MySQL Plan Cache

Prepared statements usually still require query optimization and execution plan generation each time they are executed. For frequently executed SQL statements, repeated optimization increases CPU overhead and affects statement execution performance in online transaction processing (OLTP) scenarios.

This version introduces MySQL plan cache optimization for Percona 5.7.44-53. For eligible `SELECT` statements in prepared statements, this feature caches the execution plan generated during the first execution. In subsequent `EXECUTE` executions, the cached execution plan is preferentially reused, reducing the overhead of repeated optimization and execution plan generation. This feature caches only execution plans, not query results.

This version adds the following GLOBAL/SESSION parameters. All of them support modification at runtime and do not require an instance restart:

|Parameter|Default Value|Description|
|--|--|--|
|plan_cache|ON|Enables or disables plan cache. When this parameter is set to `OFF`, no cached plans are created or reused, and the native optimization and execution process is used.|
|plan_cache_allow_change_ratio|0.2|Sets the ratio threshold at which a cached plan becomes invalid due to a change in the number of table records. When this parameter is set to `0`, cached plans do not become invalid due to a change in the number of table records.|

`SET GLOBAL` sets the default value for subsequent new sessions, whereas `SET SESSION` sets the value for the current session.

##### MySQL Binlog Group Commit Two-Phase Decoupling

In the original commit path of Percona Server, redo data in InnoDB is synchronously persisted for each transaction during the prepare phase of Binlog group commit. This creates a redundant synchronization barrier with the subsequent group persistence of Binlog and increases the transaction commit latency.

This version introduces the Percona redo defer fsync optimization. For eligible regular data manipulation language (DML) statements, redo persistence can be deferred in the prepare phase, and the subsequent synchronous Binlog persistence provides the final transaction confirmation. During crash recovery, transactions that are not persisted in InnoDB are completed based on Binlog. For transactions that cannot be recovered through this path, such as data definition language (DDL), atomic DDL, and external XA transactions, synchronous redo persistence is still enforced.

This version adds the following GLOBAL parameter, which can be modified at runtime without restarting the instance:

|Parameter|Default Value|Description|
|--|--|--|
|innodb_redo_flush_at_prepare|OFF|Controls how redo is flushed during the prepare phase. When this parameter is set to `OFF`, redo write and fsync are performed. When this parameter is set to `WRITE_ONLY`, redo is written to the OS page cache but fsync is not performed. When this parameter is set to `DEFERRED`, background threads perform redo write and fsync.|

After `innodb_redo_flush_at_prepare` is set to `OFF`, the original behavior of synchronously persisting redo in the prepare phase is restored.

##### MySQL Memory Compression Optimization

After physical memory is reduced, shrinking the InnoDB buffer pool in the original proportion reduces the amount of data that can be cached, while directly expanding the buffer pool may trigger memory reclamation, swapping, and OOM.

This version introduces the MySQL memory compression optimization feature for Percona-Server 5.7.44-53. The feature uses kernel samepage merging (KSM) to share zero pages, and zram (a compressed block device in memory) to compress swapped-out anonymous pages with the zstd algorithm, reducing actual memory consumption and freeing up space for a larger buffer pool. In addition, it incorporates NUMA allocation optimization to prioritize nodes that are not undergoing background reclamation within the range of allowed nodes, and uses huge pages for code segments to reduce the instruction address translation overhead.

This feature is enabled through OS kernel and parameter configurations and does not introduce any new MySQL system variables. The guide provides a configuration example in which physical memory is reduced from 768 GB to 512 GB and the buffer pool is adjusted from 576 GB to 460 GB. In other environments, configurations must be determined based on actual memory usage and workload stress testing.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document Name|Description|Delivery Method|
|--|--|--|
|MySQL Plan Cache Feature Guide|Describes the environment requirements and provides guidance on enabling and using the MySQL plan cache feature.|Open-source repository|
|MySQL Binlog Group Commit Two-Phase Decoupling Feature Guide|Describes the environment requirements and provides guidance on enabling and using the MySQL Binlog group commit two-phase decoupling feature.|Open-source repository|
|MySQL Memory Compression Optimization Feature Guide|Describes the environment requirements, kernel installation, OS parameter configuration, as well as MySQL configuration and verification of the MySQL memory compression optimization feature.|Open-source repository|

### Obtaining Documentation<a name="EN-US_TOPIC_0000002544372643"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/boostdb/tree/master/docs) to view or download required documents.

## 26.2.RC1

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-09-30 | - Released the Percona thread pool dynamic concurrency scheduling optimization feature.<br>- Released the MySQL redo file reuse optimization feature.<br>- Released the MySQL container aware optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 26.2.RC1 |

#### Software Versions

|Feature Name|Software Type|Version|
|--|--|--|
|Percona thread pool dynamic concurrency scheduling optimization|OS|openEuler 22.03 LTS SP4|
|Percona thread pool dynamic concurrency scheduling optimization|Percona|Percona-Server 8.0.43-34|
|Percona thread pool dynamic concurrency scheduling optimization|Patch|0001-WL-16484-InnoDB-container-aware-cgroup-memory-limit.patch<br>0002-adjust-threadpool-concurrency-using-scheduler-statis.patch|
|MySQL redo file reuse optimization|OS|openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3|
|MySQL redo file reuse optimization|Percona|Percona-Server 8.0.43-34|
|MySQL container aware optimization|OS|openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3|
|MySQL container aware optimization|Percona|Percona-Server 8.0.43-34|

#### Hardware Versions

| Feature Name | Item | Requirements |
| --- | --- | --- |
| Percona thread pool dynamic concurrency scheduling optimization, MySQL redo file reuse optimization, and MySQL container aware optimization | Processor | Kunpeng 920, Kunpeng 920 new model, or Kunpeng 950 |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Version Description

#### Change Description

##### Percona Thread Pool Dynamic Concurrency Scheduling Optimization

The original Percona Server thread pool does not adjust the number of worker threads based on the process CPU usage or context switching frequency. When a follower thread in ordered commit waits for the leader thread to complete flush or sync, it is still counted in the active thread count of the thread group. After the thread group reaches the concurrency limit, requests queued in the same group must wait for the existing worker threads to continue processing.

This version introduces Percona thread pool dynamic concurrency scheduling optimization. The thread pool timer periodically collects the CPU usage and context switching frequency of the `mysqld` process and updates the global active worker thread quota. When a follower thread in ordered commit enters the wait state, the thread pool determines whether to wake up or create a worker thread based on the global quota, the task queue of the thread group to which it belongs, and the concurrency limit.

This version adds the following GLOBAL parameters. All of them support modification at runtime and do not require an instance restart.

|Parameter|Default Value|Description|
|--|--|--|
|thread_pool_commit_burst_threads|ON|Controls whether worker threads are allowed to be woken up or created according to the quota while waiting for ordered commit.|
|thread_pool_cpu_usage_threshold|90|Sets the process CPU usage threshold.|
|thread_pool_nvcsw_freq_threshold|10000|Sets the voluntary context switching frequency threshold.|
|thread_pool_nivcsw_freq_threshold|4294967295|Sets the involuntary context switching frequency threshold.|

This version does not change the transaction commit semantics, disk format, Binlog event format, or client protocol. When `thread_pool_commit_burst_threads` is set to `OFF`, ordered commit waiting no longer triggers the operation of adding threads, and the thread pool retains the original processing behavior.

##### MySQL Redo File Reuse Optimization

The processing logic for unused redo files in the InnoDB startup phase is optimized. When the `#innodb_redo` directory already contains unused redo files that meet the conditions, the system can directly reuse these files instead of deleting and then recreating them.

This change also introduces the read-only startup parameter `innodb_redo_log_reuse_unused_files`, which is enabled by default. When this parameter is disabled, the system falls back to the original cleanup logic during startup.

##### MySQL Container Aware Optimization

The waiting strategy of InnoDB redo log background threads in high CPU usage scenarios is optimized. The condition check `srv_cpu_usage.utime_pct >= srv_log_spin_cpu_pct_hwm` is added to `log_should_wait_for_events_without_spinning()`. When the user-space CPU percentage of an instance reaches or exceeds the high watermark, log background threads no longer continue busy spinning but directly fall back to event waiting, reducing additional CPU consumption under high CPU usage.

To ensure that this check is equally effective in containers and other cgroup-constrained scenarios, this change also adds the logic for obtaining the CPU and memory resources available to an instance. The resource limits from cgroup v2 or cgroup v1 are read preferentially, and the original system interfaces continue to be used when no limit is detected. The retrieved CPU count is used to calculate `srv_cpu_usage.utime_pct` and support some resource-related logic.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document Name|Description|Delivery Method|
|--|--|--|
|Percona Thread Pool Dynamic Concurrency Scheduling Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the current feature.|Open-source repository|
|MySQL Redo File Reuse Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the current feature.|Open-source repository|
|MySQL Container Aware Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the current feature.|Open-source repository|

### Obtaining Documentation<a name="EN-US_TOPIC_0000002544372643"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/boostdb/tree/master/docs) to view or download required documents.

## 26.1.RC1

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-06-30 | - Released the MySQL plan cache feature.<br>- Released the MySQL transaction lock optimization feature.<br>- Updated the SIMD-based MySQL character set processing optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 26.1.RC1 |

#### Software Versions

|Feature Name|Software Type|Version|
|--|--|--|
|MySQL transaction lock optimization|OS|openEuler 22.03 LTS SP4|
|MySQL transaction lock optimization|Percona|Percona-Server 5.7.44-53|
|MySQL transaction lock optimization|Patch|001-Refactor-InnoDB-lock_sys-sharding-and-latching.patch <br>0002-Optimize-InnoDB-table-lock-queue-checks.patch <br>0003-innodb-enhance-read-view-management-with-version-tracking.patch|
|MySQL plan cache|OS|openEuler 24.03 LTS SP3|
|MySQL plan cache|Percona|Percona-Server 8.0.43-34|
|MySQL plan cache|Boost|boost_1_77_0|
|MySQL plan cache|Patch|0001-add-plan-cache-to-improve-select-performance.patch|
|SIMD-based MySQL character set processing optimization|OS|openEuler 24.03 LTS SP3 or openEuler 22.03 LTS SP4|
|SIMD-based MySQL character set processing optimization|Percona|Percona-Server 8.0.43-34 or Percona-Server 5.7.44-53|
|SIMD-based MySQL character set processing optimization|Boost|boost_1_77_0 or boost_1_59_0|
|SIMD-based MySQL character set processing optimization|Patch|0001-refactor-character-set-handling-for-aarch64-architec.patch|

#### Hardware Versions

| Feature Name | Item | Requirements |
| --- | --- | --- |
| MySQL transaction lock optimization, MySQL plan cache, and SIMD-based MySQL character set processing optimization | Processor | Kunpeng 920 series |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Version Description

#### Change Description

##### MySQL Transaction Lock Optimization

The MySQL transaction lock optimization feature is introduced. This feature includes three patches to enhance the InnoDB transaction and lock management capabilities of Percona-Server 5.7.44-53 from three aspects: lock system sharding and latch optimization, table lock queue check optimization, and ReadView version tracking. These optimizations reduce global contention, table lock queue scanning overhead, and ReadView management overhead in high-concurrency scenarios.

##### MySQL Plan Cache

The MySQL plan cache feature is introduced. This feature caches execution plans for `SELECT` statements in prepared statement scenarios. In subsequent execution, the cached execution plans are preferentially reused to reduce repeated optimization overhead. This feature improves the execution performance of frequently executed queries and system stability in OLTP scenarios. In Sysbench read-only scenarios, the performance can be improved by 10%.

##### SIMD-based MySQL Character Set Processing Optimization

The SIMD-based MySQL character set processing optimization feature is introduced. In MySQL OLTP scenarios, SIMD instructions are used for vectorization-based acceleration of hotspot functions related to character set processing (such as `my_strnxfrm_unicode`, `my_ismbchar_utf8`, `my_charpos_mb`, `my_hash_sort_utf8`, and `my_lengthsp_8bit`). In Sysbench read-only scenarios, the performance can be improved by 10%.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document Name|Description|Delivery Method|
|--|--|--|
|MySQL Transaction Lock Optimization Feature Guide|Describes the environment requirements, installation procedure, and usage instructions of the MySQL transaction lock optimization feature.|Open-source repository|
|MySQL Plan Cache Feature Guide|Describes the environment requirements and provides guidance on enabling and using the MySQL plan cache feature.|Open-source repository|
|SIMD-based MySQL Character Set Processing Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling and using the SIMD-based MySQL character set processing optimization feature.|Open-source repository|

### Obtaining Documentation<a name="EN-US_TOPIC_0000002544372643"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/boostdb/tree/master/docs) to view or download required documents.

## 26.0.RC1

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-03-30 | - Released the MySQL Large System Extensions (LSE) optimization feature.<br>- Released the MySQL rec_get_offsets optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 26.0.RC1 |

#### Software Versions

|Feature Name|Software Type|Version|
|--|--|--|
|MySQL LSE optimization and MySQL rec_get_offsets optimization|OS|openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3|
|MySQL LSE optimization and MySQL rec_get_offsets optimization|Percona|Percona-Server 5.7.44-53 or Percona-Server 8.0.43-34|

#### Hardware Versions

| Feature Name | Item | Requirements |
| --- | --- | --- |
| MySQL LSE optimization and MySQL rec_get_offsets optimization | Processor | - Kunpeng 920 series<br>- Kunpeng 950 |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Version Description

#### Change Description

##### MySQL LSE Optimization

LSE hardware acceleration is introduced to effectively alleviate performance deterioration under high concurrency and improve the overall performance and system stability of MySQL on Kunpeng servers.

##### MySQL rec_get_offsets Optimization

The `rec_get_offsets` call logic is optimized to effectively improve the overall performance and system stability of MySQL on Kunpeng servers.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document Name|Description|Delivery Method|
|--|--|--|
|MySQL LSE Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL LSE optimization feature.|Open-source repository|
|MySQL rec_get_offsets Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL rec_get_offsets optimization feature.|Open-source repository|

### Obtaining Documentation<a name="EN-US_TOPIC_0000002544372643"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/boostdb/tree/master/docs) to view or download required documents.

## 25.3.0

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2025-12-30 | - Released the MySQL Binlog preallocation optimization feature.<br>- Released the MySQL Binlog lock splitting optimization feature.<br>- Released the MySQL Binlog writeset_history data structure optimization feature.<br>- Released the MySQL record matching optimization feature.<br>- Released the SIMD-based MySQL character set processing optimization feature.<br>- Released the MySQL unaligned memory access optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 25.3.0 |

#### Software Versions

|Feature Name|Software Type|Version|
|--|--|--|
|MySQL Binlog preallocation optimization<br>MySQL Binlog lock splitting optimization<br>MySQL Binlog writeset_history data structure optimization<br>MySQL record matching optimization<br>SIMD-based MySQL character set processing optimization<br>MySQL unaligned memory access optimization|OS|openEuler 22.03 LTS SP4|
|MySQL Binlog preallocation optimization<br>MySQL Binlog lock splitting optimization<br>MySQL Binlog writeset_history data structure optimization<br>MySQL record matching optimization<br>SIMD-based MySQL character set processing optimization<br>MySQL unaligned memory access optimization|Percona|Percona-Server 5.7.44-53<br>Percona-Server 8.0.43-34|

#### Hardware Versions

| Feature Name | Item | Requirements |
| --- | --- | --- |
| MySQL Binlog preallocation optimization<br>MySQL Binlog lock splitting optimization<br>MySQL Binlog writeset_history data structure optimization<br>MySQL record matching optimization<br>SIMD-based MySQL character set processing optimization<br>MySQL unaligned memory access optimization | Processor | Kunpeng 920 new model or Kunpeng 950 |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Version Description

#### Change Description

##### MySQL Binlog Preallocation Optimization

By preallocating the size of a Binlog file to `max_binlog_size` (the maximum file size) when the file is created, the metadata operations caused by dynamic file growth during writes can be avoided, thereby reducing I/O overhead and improving system performance.

##### MySQL Binlog Lock Splitting Optimization

Through lock splitting, followers in the FLUSH, SYNC, and COMMIT phases wait for different locks, reducing the possibility of false wakeups between different groups and improving system performance.

##### MySQL Binlog writeset_history Data Structure Optimization

The `writeset_history` data structure is replaced with the hash map data structure to reduce the time complexity of insertion and search to O(1) and improve efficiency.

##### MySQL Record Matching Optimization

For records that use the fixed row format, the original field-by-field traversal matching is optimized to whole-record comparison based on memcmp, thereby improving comparison efficiency.

##### SIMD-based MySQL Character Set Processing Optimization

SIMD instructions are used to vectorize the utf8/utf8mb4 character set processing for acceleration, improving the efficiency of related operations.

##### MySQL Unaligned Memory Access Optimization

Kunpeng 920 processors support unaligned memory access. Therefore, the corresponding optimization policies on x86 can be ported to the Arm architecture to directly convert pointers to integer variables, thereby improving the type conversion efficiency.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document Name|Description|Delivery Method|
|--|--|--|
|MySQL Binlog Preallocation Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL Binlog preallocation optimization feature.|Open-source repository|
|MySQL Binlog Lock Splitting Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL Binlog lock splitting optimization feature.|Open-source repository|
|MySQL Binlog writeset_history Data Structure Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL Binlog writeset_history data structure optimization feature.|Open-source repository|
|MySQL Record Matching Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL record matching optimization feature.|Open-source repository|
|SIMD-based MySQL Character Set Processing Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the SIMD-based MySQL character set processing optimization feature.|Open-source repository|
|MySQL Unaligned Memory Access Optimization Feature Guide|Describes the environment requirements and provides guidance on enabling the MySQL unaligned memory access optimization feature.|Open-source repository|

### Obtaining Documentation<a name="EN-US_TOPIC_0000002544372643"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/boostdb/tree/master/docs) to view or download required documents.
