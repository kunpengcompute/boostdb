# MySQL LSE Optimization Feature Guide

<!-- md-trans-meta sourceCommit=ffc78b837f5d5242faf6cf0cfbc2a07544a743a2 translatedAt=2026-12-17T07:02:10.723Z pushedAt=2026-12-18T08:27:03.940Z nl=2 -->

This document describes the MySQL LSE optimization feature. The feature mitigates lock contention and performance deterioration under high concurrency by introducing LSE hardware-based acceleration. This document guides users on the installation and enablement of the feature on Kunpeng servers, and is intended for users who need to optimize MySQL high-concurrency read/write performance.

## Feature Description<a name="EN-US_TOPIC_0000002511086264"></a>

### Overview<a name="EN-US_TOPIC_0000002542566231"></a>

In MySQL online transaction processing (OLTP) scenarios, a large number of concurrent read and write operations result in lock contention, causing linear performance deterioration. LSE is a hardware-accelerated atomic operation solution designed for multi-core and high-concurrency environments. It resolves the scalability bottleneck of load-link/store-conditional (LL/SC) instructions through single-instruction atomic operations.

### Principles<a name="EN-US_TOPIC_0000002511086262"></a>

This feature introduces LSE hardware-based acceleration to alleviate performance deterioration under high concurrency and improve the overall performance and system stability of MySQL on Kunpeng servers.

In the case of multiple cores and severe atomic lock contention, the LSE options can be added to the GCC compilation options to ease lock contention.

LL/SC atomic instructions load shared variables to the L1 cache where the current core is located and modify them. The performance is good when there is little lock contention. In an intense lock contention scenario, the performance deteriorates severely. The Armv8.1 specification introduces a new atomic operation instruction extension LSE, which puts computation operations into the L3 cache to increase the scope of data sharing, reduce cache consistency time consumption, and improve operation efficiency when lock contention is intense.

**Figure 1** LL/SC instructions (ldaxr and stlxr)<a name="fig1834732512417"></a><a id="ll-sc-instructions-ldaxr-and-stlxr"></a>  
![LL/SC atomic operation: shared variables are first loaded to the current core's L1 cache for modification, and performance decreases significantly under severe lock contention](figures/ll_sc_instructions_ldaxr_and_stlxr.png "LL/SC instructions (ldaxr and stlxr)")

**Figure 2** LSE instruction (ldaddal)<a name="fig12283173611418"></a><a id="lse-instruction-ldaddal"></a>  
![LSE instruction ldaddal atomic operation: the computation is completed in the L3 cache, which expands the data sharing scope and reduces cache consistency overhead](figures/lse_instruction_ldaddal.png "LSE instruction (ldaddal)")

## Environment Requirements<a name="EN-US_TOPIC_0000002542686221"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement<a id="hardware-requirement"></a>

| Item  | Specification                   |
| --- | -------------------- |
| CPU | New Kunpeng 920 processor model or Kunpeng 950 processor |

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

| Item | Version  | How to Obtain  |
| ---- | ------- | --------- |
| OS    | openEuler 22.03 LTS SP4  | [openEuler 22.03 LTS SP4 ISO image download](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)  |
| OS    | openEuler 24.03 LTS SP3  | [openEuler 24.03 LTS SP3 ISO image download](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso)  |
|Percona|Percona-Server 5.7.44-53|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|
|Percona|Percona-Server 8.0.43-34|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|

## Feature Installation and Enablement<a name="EN-US_TOPIC_0000002542566233"></a>

The optimized BoostDB-Percona version has integrated this optimization feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this optimization feature. The procedure is as follows:

1. Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).
2. Start the database. For details, see [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) in the *MySQL Porting Guide*.

3. (Optional) Perform the sysbench test to compare the performance before and after this feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html). The MySQL LSE optimization feature can improve the overall sysbench performance (read-only, read-write, and write-only) with a configuration of 8 vCPUs and 16 GB memory by 5% under a workload of 256 concurrent threads. [**Figure 3**](#performance-comparison) shows the performance comparison before and after the optimization.

   **Figure 3** Performance comparison before and after the MySQL LSE optimization feature is enabled<a name="fig937192253919"></a><a id="performance-comparison"></a>
   ![Bar chart comparing the overall sysbench performance before and after the MySQL LSE optimization feature is enabled. After the feature is enabled, the performance in the read-only, read-write, and write-only scenarios improves significantly](figures/performance_comparison_lse_rec_get_offsets.png "Performance comparison before and after the MySQL LSE optimization feature is enabled")

## Security Check and Hardening<a name="EN-US_TOPIC_0000002543538365"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![Interface screenshot showing the execution of the ASLR randomization level setting command in a Linux terminal and the value of /proc/sys/kernel/randomize_va_space](figures/en-us_image_0000002504021297.png)

## Change History

| Version | Date | Description |
|--|--|--|
| 01 | 2026-03-30 | This is the first official release. |
