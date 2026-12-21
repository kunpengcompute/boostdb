# MySQL Binlog Lock Splitting Feature Guide

<!-- md-trans-meta sourceCommit=ffc78b837f5d5242faf6cf0cfbc2a07544a743a2 translatedAt=2026-12-17T07:01:47.607Z pushedAt=2026-12-18T10:00:00.275Z nl=2 -->

This document describes the principles, environment requirements, installation and enabling steps, and troubleshooting methods of the MySQL binlog lock splitting feature. It is intended for users who install and enable this feature on Kunpeng servers.

## Feature Description<a name="EN-US_TOPIC_0000002518537838"></a>

### Overview<a name="EN-US_TOPIC_0000002518537840"></a>

MySQL's binary log (binlog) records all database data changes (such as INSERT, UPDATE, and DELETE), and is primarily used for data replication and restoration. After the binlog function is enabled, MySQL uses two-phase commit to ensure data consistency between the redo log and binlog, with the binlog acting as the coordinator of transactions. The two-phase commit mechanism makes the binlog a performance bottleneck. To address this issue, Kunpeng BoostKit provides three features—binlog pre-allocation, binlog lock splitting, and binlog writeset_history data structure optimization—to improve system performance. The sysbench write-only tests show that the three features combined can improve the performance of Percona-Server 5.7.44-53 running on a container with 8 vCPUs and 16 GB memory by 13%.

### Principles<a name="EN-US_TOPIC_0000002518697750"></a>

During transaction group commit, all followers in the FLUSH, SYNC, and COMMIT phases share the same lock and condition variable (`m_lock_done` and `m_cond_done`). When the leader thread in the COMMIT phase successfully commits transactions, it calls `pthread_cond_broadcast` to wake up all followers in the FLUSH, SYNC, and COMMIT phases. Then, the followers in the FLUSH and SYNC phases call `pthread_cond_wait` to enter the waiting state. Excessive false wakeups increase the system overhead associated with `pthread_cond_wait`/`pthread_cond_broadcast` calls and intensify lock contention. To solve this problem, locks are split so that phase-specific followers wait for different locks, reducing the possibility of false wakeups between different groups.

## Environment Requirements<a name="EN-US_TOPIC_0000002518697748"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement<a id="hardware-requirement"></a>

|Item|Specification|
|--|--|
|CPU|New Kunpeng 920 processor model or Kunpeng 950 processor|

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

|Item|Version|How to Obtain|
|--|--|--|
|OS|openEuler 22.03 LTS SP4|[openEuler 22.03 LTS SP4 image download](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
|Percona|Percona-Server 5.7.44-53|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|
|Percona|Percona-Server 8.0.43-34|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|

## Feature Installation and Enablement<a name="EN-US_TOPIC_0000002550137589"></a>

The optimized BoostDB-Percona version has integrated this optimization feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this optimization feature. The procedure is as follows:

1. Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).

2. Start the database. For details, see [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) in the *MySQL Porting Guide*.
3. (Optional) Perform the sysbench test to compare the performance before and after the binlog lock splitting feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html).<br>Binlog optimization (three features combined) improves the sysbench write performance by 13%. [**Figure 1**](#performance-comparison) shows the performance before and after the optimization.

    **Figure 1** Performance comparison before and after optimization with the three features<a name="fig937192253919"></a><a id="performance-comparison"></a>
    
    ![Bar chart showing sysbench write performance comparison before and after optimization with the three binlog features combined, showing a significant performance improvement after optimization](figures/performance_comparison_binlog.png "Performance comparison before and after the binlog lock splitting feature is enabled")

## Security Check and Hardening<a name="EN-US_TOPIC_0000002550177593"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![Configuration example of setting the randomize_va_space kernel parameter to temporarily enable ASLR](figures/en-us_image_0000002518697752.png)

## Change History

| Version | Date | Description |
|--|--|--|
| 01 | 2025-12-30 | This is the first official release. |
