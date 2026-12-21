# MySQL Binlog Group Commit 2PC Decoupling Feature Guide

<!-- md-trans-meta sourceCommit=f0c696100db6505a3f5286c404df60f27c303f56 translatedAt=2026-12-10T05:53:21.022Z pushedAt=2026-12-10T06:33:12.980Z nl=2 -->

This document introduces the two-phase-commit (2PC) decoupling feature for MySQL binlog group commit in Percona-Server 8.0.43-34. It describes how to use binlog persistence as the transaction commit point, and, on this basis, how to delay or skip the synchronous fsync in the InnoDB redo log precommit phase. Through crash recovery, the feature ensures transaction consistency and improves transaction throughput in OLTP workloads. This document is intended for users who deploy MySQL on Kunpeng processors running the openEuler OS.

## Feature Description<a name="EN-US_TOPIC_0000002606100002"></a>

### Overview<a name="EN-US_TOPIC_0000002606100003"></a>

When MySQL 8.0 uses binlog as the transaction coordinator, a normal DML transaction commit typically has to wait for both the InnoDB redo log precommit fsync and the binlog fsync to complete. Binlog group commit can reduce the number of binlog writes and syncs, but each transaction group still needs to wait for the InnoDB redo log precommit persistence to complete, which introduces additional commit latency.

To address this issue, Kunpeng BoostKit provides the 2PC decoupling feature for binlog group commit. When safety constraints are met, normal DML transactions can defer or skip the redo log precommit fsync and use binlog fsync as the durable commit point. If a crash occurs before InnoDB has persisted the corresponding transaction, the recovery process can use the binlog and InnoDB GTID states to complete the commit or replay the transaction.

This document uses Percona-Server 8.0.43-34 as an example to introduce how to install, configure, and use this feature on Kunpeng processors.

### Principles<a name="EN-US_TOPIC_0000002606100004"></a>

This feature adds a global parameter `innodb_redo_flush_at_prepare` to control the normal DML transaction commit and redo flushing behavior during binlog group commit. The default value of this parameter is `OFF`, and it supports the following values:

- `OFF`: Preserves the original MySQL behavior by performing both the redo write and fsync.
- `WRITE_ONLY`: Performs the redo write, which writes redo into the OS page cache, but does not perform fsync.
- `DEFERRED`: Skips the foreground redo write and enables a background thread to handle redo flushing.

Before a normal DML transaction enters the deferred path, the following conditions must be satisfied: binlog transaction coordinator being used, `sync_binlog=1`, `innodb_flush_log_at_trx_commit=1`, `gtid_mode=ON`, and InnoDB being the only two-phase data engine that supports persistent GTIDs. When the conditions are not satisfied, the transaction automatically falls back to the original redo write and fsync process.

To avoid re-executing non-idempotent operations during recovery, atomic DDL statements, external XA, and other transactions that require synchronous metadata persistence do not enter the deferred path and always force redo write and fsync.

[Figure 1](#mysql-redo-flush-at-prepare-overall-solution) shows the overall feature solution. It mainly involves three modules—the server transaction coordinator, binlog, and InnoDB—and reconciles transaction states during crash recovery.

**Figure 1** Overall solution of the 2PC decoupling feature for MySQL binlog group commit<a id="mysql-redo-flush-at-prepare-overall-solution"></a><br>
![Overall solution of the 2PC decoupling feature for MySQL binlog group commit](figures/en-us_mysql_redo_flush_at_prepare_overall_solution.png "Overall solution of the 2PC decoupling feature for MySQL binlog group commit")

[Figure 2](#mysql-binlog-2pc-decoupling-commit-flow) shows the commit path for normal DML. With deferred flushing enabled, binlog fsync becomes the primary durable commit point before the transaction returns.

**Figure 2** Commit flow of 2PC decoupling for MySQL binlog group commit<a id="mysql-binlog-2pc-decoupling-commit-flow"></a><br>
![Commit flow of 2PC decoupling for MySQL binlog group commit](figures/en-us_mysql_redo_flush_at_prepare_commit_flow.png "Commit flow of 2PC decoupling for MySQL binlog group commit")

When the parameter is set to a non-`OFF` value, `Format_description_log_event` of the current binlog includes a deferred redo marker, indicating that the file may contain normal DML transactions whose flushing was deferred during the precommit phase. Before binlog rotation, the system forces the redo log associated with the old binlog to be synced to drives, so that crash recovery does not miss transactions when it scans only the last in-use binlog file. At runtime, when the parameter is switched from `OFF` to a non-`OFF` value, the system first ensures that the current binlog carries this marker. After the parameter value is switched back to `OFF`, new InnoDB redo log precommits are no longer deferred, and existing binlog markers are retired after the next natural rotation.

During crash recovery, InnoDB first recovers the transaction state through redo recovery. For binlogs carrying the deferred redo marker, the system determines whether a transaction has already been applied by combining the XID and GTID in the binlog with the GTID set already persisted by InnoDB. Transactions that have already been persisted are skipped directly; recoverable prepared transactions are handled by `ha_recover()`; and missing normal DML transactions are replayed from the binlog. If recovery finds inconsistent states, it adopts a fail-closed policy and aborts startup, avoiding returning an instance that has not been fully recovered.

[Figure 3](#mysql-binlog-2pc-decoupling-recovery-flow) shows the main crash recovery process.

**Figure 3** Crash recovery flow of 2PC decoupling for MySQL binlog group commit<a id="mysql-binlog-2pc-decoupling-recovery-flow"></a><br>
![Crash recovery flow of 2PC decoupling for MySQL binlog group commit](figures/en-us_mysql_redo_flush_at_prepare_recovery_flow.png "Crash recovery flow of 2PC decoupling for MySQL binlog group commit")

## Environment Requirements<a name="EN-US_TOPIC_0000002606100005"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirements<a id="redo_flush_at_prepare_hardware_requirements"></a>

|Item|Specification|
|--|--|
|CPU|Kunpeng 920 processor, new Kunpeng 920 processor model, or Kunpeng 950 processor|

**Table 2** OS and software requirements<a id="redo_flush_at_prepare_software_requirements"></a>

|Item|How to Obtain|
|--|--|
|OS|[openEuler image repository (Huawei Cloud)](https://repo.huaweicloud.com/openeuler/)|
|Percona|Percona Server 8.0.43-34 (see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).)|

## Feature Installation and Usage<a name="EN-US_TOPIC_0000002606100006"></a>

The optimized BoostDB-Percona version has integrated the MySQL binlog group commit 2PC decoupling feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this feature. The procedure is as follows:

### Installing the Optimized BoostDB-Percona Version

Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).

### Configuring and Starting the Instance

1. Configure the binlog transaction coordinator, GTID, and persistence parameters in `my.cnf`, and enable the 2PC decoupling feature for binlog group commit.

   ```ini
   [mysqld]
   server_id=1
   log_bin=mysql-bin
   binlog_format=ROW
   sync_binlog=1
   gtid_mode=ON
   enforce_gtid_consistency=ON
   innodb_flush_log_at_trx_commit=1
   innodb_redo_flush_at_prepare=DEFERRED
   ```

   > ![](public_sys-resources/icon_notice.gif)**NOTICE:**
   > When `innodb_redo_flush_at_prepare` is set to a non-`OFF` value, all the above safety constraints must be satisfied. If any constraint is not satisfied, the transaction does not enter the deferred flushing path.

2. After startup, run the following command to confirm that the parameter has taken effect.

   ```sql
   SHOW VARIABLES LIKE 'innodb_redo_flush_at_prepare';
   ```

   The expected result is as follows:

   The return value is `DEFERRED`.

3. After running normal DML workloads, check the deferred flushing status.

   ```sql
   SHOW GLOBAL STATUS LIKE 'Innodb_redo_fsync_deferred';
   ```

   `Innodb_redo_fsync_deferred` increases with the number of times the deferred path is actually entered. The parameter value is used to confirm the current flushing mode, and the status variable is used to confirm whether the deferred flushing path is actually entered at runtime.

   **Table 3** Feature status observation

   |Query Item|Description|Check Method|
   |--|--|--|
   |`innodb_redo_flush_at_prepare`|Current redo log precommit flushing mode.|The return value is consistent with the configured value, indicating that the parameter has taken effect.|
   |`Innodb_redo_fsync_deferred`|Cumulative number of times the deferred flushing path is entered.|After the execution of normal DML that meets the conditions, this value should keep increasing.|

   When the status value does not increase, troubleshoot based on the current service workload and the above safety constraints. When conditions change during runtime and cause a fallback, the error log outputs a corresponding prompt.

4. This parameter is a GLOBAL variable and the flushing mode can be switched at instance runtime.

   ```sql
   SET GLOBAL innodb_redo_flush_at_prepare = WRITE_ONLY;
   SET GLOBAL innodb_redo_flush_at_prepare = DEFERRED;
   ```

   When the parameter is switched from `OFF` to a non-`OFF` value, the system may rotate the binlog first to ensure that the current binlog carries the deferred redo mark.

5. To disable this feature, run the following command:

   ```sql
   SET GLOBAL innodb_redo_flush_at_prepare = OFF;
   ```

   After the feature is disabled, new normal DML transactions return to the prepare redo write and fsync process. The deferred redo mark in the existing binlog is retired after the next natural rotation.

## Performance Benefits

The performance improvement before and after this feature is enabled can be obtained through sysbench write tests. The 2PC decoupling feature for MySQL binlog group commit can improve the performance of Percona-Server 8.0.43-34 by about 7%. [Figure 4](#mysql-redo-flush-at-prepare-perf-compare) shows the comparison before and after optimization.

**Figure 4** Performance comparison before and after the 2PC decoupling feature for MySQL binlog group commit is enabled<a id="mysql-redo-flush-at-prepare-perf-compare"></a><br>
![Performance comparison before and after the 2PC decoupling feature for MySQL binlog group commit is enabled](figures/en-us_mysql_redo_flush_at_prepare_perf_compare.png "Performance comparison before and after the 2PC decoupling feature for MySQL binlog group commit is enabled")

## Security Check and Hardening<a name="EN-US_TOPIC_0000002606100008"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![](figures/en-us_image_0000002518697736.png)

## Change History

|Version|Date|Description|
|--|--|--|
|01|2026-12-30|This is the first official release.|
