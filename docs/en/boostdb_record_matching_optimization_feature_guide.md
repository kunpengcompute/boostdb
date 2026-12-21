# MySQL Record Matching Optimization Feature Guide

<!-- md-trans-meta sourceCommit=ffc78b837f5d5242faf6cf0cfbc2a07544a743a2 translatedAt=2026-12-17T07:05:35.518Z pushedAt=2026-12-18T10:00:03.911Z nl=2 -->

This document introduces the MySQL record matching optimization feature, describes the principle of optimizing field-by-field comparison to whole-record comparison based on `memcmp`, and provides the steps for installing and enabling this feature on Kunpeng servers and troubleshooting startup errors. It is intended for users who deploy MySQL on Kunpeng servers and improve OLTP read-only scenario performance.

## Feature Description<a name="EN-US_TOPIC_0000002518697734"></a>

### Overview<a name="EN-US_TOPIC_0000002518537818"></a>

This document describes how to install and enable the record matching optimization feature on a Kunpeng server.

In MySQL online transaction processing (OLTP) scenarios, when the sysbench tool is used to perform read-only tests, performance monitoring reveals that the main hotspot functions are those related to record matching (such as `row_search_mvcc`, `rec_get_offsets_func`, `page_cur_search_with_match`, and `btr_cur_search_to_nth_level`). Kunpeng BoostKit has made optimizations on these hotspot functions, significantly improving the execution efficiency.

With the combined use of record matching optimization, SIMD-based character set processing optimization, and unaligned memory access optimization, the performance of Percona-Server 5.7.44-53 with a container configuration of 8 vCPUs and 16 GB memory is improved by about 10% in sysbench read-only test scenarios.

### Principles<a name="EN-US_TOPIC_0000002550177569"></a>

**Record Matching Optimization<a name="section479993815484"></a>**

For records that use the fixed row format, this optimization replaces field-by-field traversal matching with faster whole-record comparison using `memcmp`.

In the InnoDB storage engine, the original comparison logic relies on the `cmp_dtuple_rec_with_match_low` function to compare data structures `dtuple_t` (memory record format) against `rec_t` (page physical record format) field by field. Before the comparison, the `rec_get_offsets` function needs to be called to obtain the field offsets. After the optimization, `memcmp` is used to directly compare the entire record, which reduces the number of comparison operations and avoids the overhead of frequent `rec_get_offsets` calls.

In code, the main adjustments are as follows:

- In the `row_search_mvcc` function, `cmp_dtuple_rec` is replaced with `memcmp`.
- In the `page_cur_search_with_match` function, `rec_get_offsets` and `cmp_dtuple_rec_with_match` are replaced with the new byte-level comparison method `rec_direct_memcmp`.

To use `memcmp` for record comparison, the following conditions must be met:

- All fields can be compared using `memcmp` (for details, see the `dtype_is_memcmp_deterministic` function).
- All fields are of fixed length and are defined as non-null.
- All fields are sorted in ascending order.

In addition, InnoDB only caches the record offsets of internal tables. This optimization extends the offset caching mechanism to all indexes that contain fixed-length fields. By reusing the cached offsets, this optimization reduces redundant calculations, thereby improving the overall performance of B-tree search.

## Environment Requirements<a name="EN-US_TOPIC_0000002518697732"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement<a id="hardware-requirement"></a>

|Item|Specification|
|--|--|
|CPU|New Kunpeng 920 processor model or Kunpeng 950 processor|

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

|Item|Version|How to Obtain|
|--|--|--|
|OS|openEuler 22.03 LTS SP4|[openEuler 22.03 LTS SP4 ISO image download](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
|Percona|Percona-Server 5.7.44-53|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|
|Percona|Percona-Server 8.0.43-34|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|

## Feature Installation and Enablement<a name="EN-US_TOPIC_0000002550177571"></a>

The optimized BoostDB-Percona version has integrated this optimization feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this optimization feature. The procedure is as follows:

1. Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).

2. Start the database. For details, see [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) in the *MySQL Porting Guide*.

3. (Optional) Perform the sysbench test to compare the performance before and after the record matching optimization feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html).<br>With the combined use of record matching optimization, SIMD-based character set processing optimization, and unaligned memory access optimization, the performance can be improved by about 10% in sysbench read-only test scenarios. [**Figure 1**](#performance-comparison-before-and-after-optimization-with-the-three-features) shows the performance comparison before and after the optimization.

    **Figure 1** Performance comparison before and after optimization with the three features<a name="fig937192253919"></a><a id="performance-comparison-before-and-after-optimization-with-the-three-features"></a>

    ![Bar chart comparing the sysbench read-only performance before and after the three features are enabled together, showing that the QPS with the features enabled is significantly higher than that with the features disabled](figures/performance_comparison_computing_path.png "Performance comparison before and after record matching optimization")

## Troubleshooting<a name="EN-US_TOPIC_0000002550137571"></a>

### "version `GLIBCXX_3.4.29' not found" Is Displayed During MySQL Startup<a name="EN-US_TOPIC_0000002550137567"></a>

**Symptom<a name="section642124153116"></a>**

The error message "/usr/local/mysql/bin/mysqld: /usr/local/mysql/bin/mysqld: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /usr/local/mysql/bin/mysqld)" is displayed during MySQL startup.

**Key Process and Cause Analysis<a name="section145813300553"></a>**

The `libstdc++.so.6` version of the system is too early, and GLIBCXX_3.4.29 is missing.

**Conclusion and Solution<a name="section164566494716"></a>**

1. Download GCC 12.3.1 (GCC for openEuler 3.0.3).

    ```bash
    cd /home
    wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2024.12-aarch64-linux.tar.gz
    ```

2. Decompress the installation package.

    ```bash
    tar zxvf gcc-12.3.1-2024.12-aarch64-linux.tar.gz
    ```

3. Back up `libstdc++.so.6` of the current system and create a symbolic link for a later version of `libstdc++.so.6`.

    ```bash
    mv /usr/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6.bak
    ln -s /home/gcc-12.3.1-2024.12-aarch64-linux/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6
    ```

4. Check the current library version. If any output is displayed, the requirement is met.

    ```bash
    strings /usr/lib64/libstdc++.so.6 | grep GLIBCXX_3.4.29
    ```

5. Restart MySQL.

## Security Check and Hardening<a name="EN-US_TOPIC_0000002518537816"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![Screenshot showing that the value of randomize_va_space is 2 after the echo command writes the ASLR kernel parameter](figures/en-us_image_0000002518697736.png)

## Change History

|Version | Date | Description |
| --------| -------- | -------- |
|01| 2025-12-30 | This is the first official release. |
