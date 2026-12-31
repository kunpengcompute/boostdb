# MySQL Unaligned Memory Access Optimization Feature Guide

<!-- md-trans-meta sourceCommit=ffc78b837f5d5242faf6cf0cfbc2a07544a743a2 translatedAt=2026-12-17T07:07:49.222Z pushedAt=2026-12-18T10:00:05.441Z nl=2 -->

This document introduces the MySQL unaligned memory access optimization feature, covering the feature principles, environment requirements, installation and enabling procedure. It is intended for users who enable this feature on Kunpeng servers.

## Feature Description<a name="EN-US_TOPIC_0000002518697734"></a>

### Overview<a name="EN-US_TOPIC_0000002518537818"></a>

This document describes how to install and enable the unaligned memory access optimization feature on a Kunpeng server.

The new Kunpeng 920 processor model supports unaligned memory access. Therefore, the unaligned memory access optimization policies implemented on the x86 architecture can be smoothly migrated to the Arm architecture. This further improves the overall system performance.

With the combined use of record matching optimization, SIMD-based character set processing optimization, and unaligned memory access optimization, the performance of Percona-Server 5.7.44-53 with a container configuration of 8 vCPUs and 16 GB memory is improved by about 10% in sysbench read-only test scenarios.

### Principles<a name="EN-US_TOPIC_0000002550177569"></a>

**Unaligned Memory Access Optimization<a name="section199911550174819"></a>**

Early Arm architecture (such as ARMv5) does not support unaligned memory access. As such, MySQL reads bytes one by one and performs shift and accumulation operations to convert pointers to integers. The x86 architecture supports unaligned memory access. This enables forcible type conversion for pointers. Kunpeng 920 processors support unaligned memory access. Therefore, the corresponding optimization policies on the x86 architecture can be ported to the Arm architecture to directly convert pointers to the integer type, improving the type conversion efficiency.

## Environment Requirements<a name="EN-US_TOPIC_0000002518697732"></a>

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement<a id="hardware-requirement"></a>

|Item|Specification|
|--|--|
|CPU|New Kunpeng 920 processor model or Kunpeng 950 processor|

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

|Item|Version|How to Obtain|
|--|--|--|
|OS|openEuler 22.03 LTS SP4|[openEuler 22.03 LTS SP4 installation image download](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
|Percona|Percona-Server 5.7.44-53|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|
|Percona|Percona-Server 8.0.43-34|For details, see [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).|

## Feature Installation and Enablement<a name="EN-US_TOPIC_0000002550177571"></a>

The optimized BoostDB-Percona version has integrated this optimization feature by default. Therefore, you do not need to obtain the patch separately and recompile and install the code.

The following uses Percona-Server 8.0.43-34 as an example to describe how to install and use this optimization feature. The procedure is as follows:

1. Install the optimized BoostDB-Percona version as instructed in [BoostDB-Percona Installation Guide](./boostdb-percona-install.md).

2. Start the database. For details, see [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) in the *MySQL Porting Guide*.

3. (Optional) Perform the sysbench test to compare the performance before and after the unaligned memory access optimization feature is enabled. For details about the test procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html).<br>With the combined use of record matching optimization, SIMD-based character set processing optimization, and unaligned memory access optimization, the performance can be improved by about 10% in sysbench read-only test scenarios. [**Figure 1**](#performance-comparison-before-and-after-optimization-with-the-three-features) shows the performance comparison before and after the optimization.

    **Figure 1** Performance comparison before and after optimization with the three features<a name="fig937192253919"></a><a id="performance-comparison-before-and-after-optimization-with-the-three-features"></a>

    ![Bar chart comparing performance before and after optimization with the three features combined in sysbench read-only scenarios, showing significantly higher performance after the features are enabled](figures/performance_comparison_computing_path.png "Performance comparison before and after the unaligned memory access optimization feature is enabled")

## Security Check and Hardening<a name="EN-US_TOPIC_0000002518537816"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![Verification result screenshot of kernel parameter configuration after ASLR is enabled](figures/en-us_image_0000002518697736.png)

## Change History

|Version | Date | Description |
| --------| -------- | -------- |
|01| 2025-12-30 | This is the first official release. |
