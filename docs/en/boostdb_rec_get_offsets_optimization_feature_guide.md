# MySQL rec_get_offsets Optimization Feature Guide

<!-- md-trans-meta sourceCommit=ffc78b837f5d5242faf6cf0cfbc2a07544a743a2 translatedAt=2026-12-17T07:07:22.320Z pushedAt=2026-12-18T07:45:54.103Z nl=2 -->

This document describes the MySQL `rec_get_offsets` optimization feature. By passing the row format check result as a parameter to the newly added `rec_get_offsets_with_comp` function, the feature avoids repeated queries, thereby improving InnoDB record reading efficiency. This document is intended for users who install and enable it on Kunpeng servers.

## Feature Description<a name="EN-US_TOPIC_0000002511086264"></a>

### Overview<a name="EN-US_TOPIC_0000002542566231"></a>

This feature optimizes the `rec_get_offsets` call logic to improve the overall performance and system stability of MySQL on Kunpeng servers.

In the InnoDB storage engine, the `rec_get_offsets` function is used to determine the byte offset of each field in a physical record (`rec_t`). In the original implementation, each call to this function relies on `dict_table_is_comp` to check whether the table uses the compact row format. As this function is called frequently during physical record reads, the repeated checks introduce additional overhead. To improve performance, this feature allows the row format check to be performed before `rec_get_offsets` calls, and passes the result as a parameter to the `rec_get_offsets_with_comp` function. The new function directly uses the input compact flag, avoiding internal repeated queries. This reduces the call overhead and improves the efficiency of the InnoDB storage engine in processing records.

## Environment Requirements<a name="EN-US_TOPIC_0000002542686221"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement<a id="hardware-requirement"></a>

| Item  | Specification                   |
| --- | -------------------- |
| CPU | New Kunpeng 920 processor model or Kunpeng 950 processor |

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

| Item      | Version                       | How to Obtain                                                                                                                                   |
| ------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| OS    | openEuler 22.03 LTS SP4  | [openEuler 22.03 LTS SP4 installation image download](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)  |
| OS    | openEuler 24.03 LTS SP3  | [openEuler 24.03 LTS SP3 installation image download](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso)  |
|Percona|Percona-Server 5.7.44-53|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|
|Percona|Percona-Server 8.0.43-34|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|

## Feature Installation and Enablement<a name="EN-US_TOPIC_0000002542566233"></a>

The optimized BoostDB-Percona version has integrated this optimization feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this optimization feature. The procedure is as follows:

1. Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).
2. Start the database. For details, see [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) in the *MySQL Porting Guide*.

3. (Optional) Perform the sysbench test to compare the performance before and after this feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html). The MySQL rec_get_offsets optimization feature can improve the overall sysbench performance (read-only, read-write, and write-only) with a configuration of 8 vCPUs and 16 GB memory by 5% under a workload of 256 concurrent threads. [**Figure 3**](#performance-comparison) shows the performance comparison before and after the optimization.

   **Figure 3** Performance comparison before and after the MySQL rec_get_offsets optimization feature is enabled<a name="fig937192253919"></a><a id="performance-comparison"></a>
   ![Bar chart comparing sysbench concurrency performance before and after the MySQL rec_get_offsets optimization feature is enabled, showing significant improvement in overall read-only, read-write, and write-only performance after the feature is enabled](figures/performance_comparison_lse_rec_get_offsets.png "Performance comparison before and after the MySQL rec_get_offsets optimization feature is enabled")

## Security Check and Hardening<a name="EN-US_TOPIC_0000002543538365"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![Operation showing writing value 2 to randomize_va_space using the echo command to enable ASLR, used to confirm the kernel address space randomization hardening result](figures/en-us_image_0000002504021297.png)

## Change History

| Version | Date | Description |
|--|--|--|
| 01 | 2026-03-30 | This is the first official release. |
