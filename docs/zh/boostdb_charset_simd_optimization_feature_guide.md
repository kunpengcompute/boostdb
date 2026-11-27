# MySQL字符集处理SIMD优化 特性指南

本文档介绍MySQL字符集处理SIMD优化特性，说明其原理、环境要求、安装使能步骤及性能提升效果，适用于在鲲鹏服务器上使用Percona-Server并需要提升只读场景性能的用户。

## 特性描述<a name="ZH-CN_TOPIC_0000002518697734"></a>

### 简介<a name="ZH-CN_TOPIC_0000002518537818"></a>

本文主要介绍如何在鲲鹏服务器上安装和使能字符集处理SIMD优化特性。

在MySQL OLTP场景中，使用Sysbench工具进行只读模型测试时，性能监控显示的主要热点函数包括字符集处理相关的函数（如my_strnxfrm_unicode、my_ismbchar_utf8、my_charpos_mb、my_hash_sort_utf8、my_lengthsp_8bit）。针对这些热点函数，鲲鹏BoostKit利用SIMD指令进行了向量化加速优化，显著提升了执行效率。

通过记录匹配优化、字符集处理的SIMD和非对齐内存访问优化三特性叠加，在Percona-Server 5.7.44-53版本8C16G容器规格中，Sysbench只读测试场景下的性能获得了约10%的提升。

### 原理描述<a name="ZH-CN_TOPIC_0000002550177569"></a>

**字符集处理SIMD优化<a name="section695124719482"></a>**

本优化利用SIMD指令对utf8/utf8mb4字符集处理过程进行向量化加速，提升相关运算效率。

由于utf8/utf8mb4为变长编码，处理时常需预先计算字符长度或将其转换为定长Unicode格式（2字节），再进行后续操作。考虑到其中ASCII字符（范围0–127）为单字节定长，且其Unicode表示仍为原值（高字节补零），可针对该部分字符实施SIMD并行处理，以提高处理吞吐量。

在代码实现层面，不同Percona版本的SIMD优化范围对应如下。

- Percona-Server-5.7.44-53：
  - 在utf8/utf8mb4的general_ci路径上，优化`my_strnxfrm_unicode`、`my_hash_sort_utf8`、`my_hash_sort_utf8mb4`，并在字符集处理路径优化`my_numchars_mb`、`my_charpos_mb`。
  - 在`utf8_unicode_ci`和`utf8mb4_unicode_ci`（UCA）路径上，也启用了SVE优化，主要覆盖 UCA 比较、哈希和权重转换相关流程（`my_uca_simd_support_check`、`my_hash_sort_uca`、`my_strnxfrm_uca`）。

- Percona-Server-8.0.43-34：
  - 在utf8/utf8mb4的general_ci路径上，通过`ctype-opt.cc`注入SVE优化，覆盖`my_strnxfrm_unicode`、`my_hash_sort_utf8mb3`、`my_hash_sort_utf8mb4`，以及 `my_numchars_mb`、`my_charpos_mb3`（utf8mb3）/`my_charpos_mb4`（utf8mb4）。
  - 在UCA路径上，`utf8mb3_unicode_ci`、`utf8mb4_unicode_ci`、`utf8mb4_0900_ai_ci`也有SVE优化，覆盖UCA比较、哈希和权重转换相关流程（如`my_simd_support_check_uca_any`、`my_simd_support_check_uca_900_primary`、`my_hash_sort_uca`、`my_strnxfrm_uca` / `my_strnxfrm_uca_900_tmpl`）。

## 环境要求<a name="ZH-CN_TOPIC_0000002518697732"></a>

本文基于特定环境提供指导，在正式操作前请确保软硬件均满足要求。

**表 1** 硬件要求<a id="硬件要求"></a>

|项目|规格|
|--|--|
|CPU|鲲鹏920新型号处理器、鲲鹏950处理器|

**表 2** 操作系统和软件要求<a id="操作系统和软件要求"></a>

|项目|版本|获取地址|
|--|--|--|
|操作系统|openEuler 22.03 LTS SP4|[下载openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
|Percona|Percona-Server 5.7.44-53|请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》|
|Percona|Percona-Server 8.0.43-34|请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》|

## 安装和使能特性<a name="ZH-CN_TOPIC_0000002550177571"></a>

以Percona-Server 5.7.44-53为例介绍如何安装和使能字符集处理SIMD优化特性，具体操作步骤如下。

1. 请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》安装BoostDB-Percona优化版本。
2. 在MySQL配置文件“/etc/my.cnf”中增加字符序配置。
    1. 打开MySQL配置文件“/etc/my.cnf”。

        ```bash
        vi /etc/my.cnf
        ```

    2. 按“i”进入编辑模式。字符集为utf8时，在“[mysqld]”下增加字符集和比较规则的配置，请根据使用场景选择以下几种的其中一种配置即可。 

        ```txt
        character_set_server = utf8
        collation_server = utf8_general_ci
        ```

        ```txt
        character_set_server = utf8
        collation_server = utf8_unicode_ci
        ```

         >![](public_sys-resources/icon_note.gif) **说明：**
         >在Percona-Server 8.0.43-34中则进行以下配置：
         >
         > ```txt
         > character_set_server = utf8mb3
         > collation_server = utf8mb3_general_ci
         >    ```
         >
         > ```txt
         > character_set_server = utf8mb3
         > collation_server = utf8mb3_unicode_ci
         >    ```

    3. 字符集为utf8mb4时，在“[mysqld]”下增加字符集和比较规则的配置，请根据使用场景选择以下几种的其中一种配置即可。

        ```txt
        character_set_server = utf8mb4
        collation_server = utf8mb4_general_ci
        ```

        ```txt
        character_set_server = utf8mb4
        collation_server = utf8mb4_unicode_ci
        ```
 
        >![](public_sys-resources/icon_note.gif) **说明：**
        >Percona-Server 8.0.43-34中除支持以上配置外，另外支持以下配置：
        >
        > ```txt
        > character_set_server = utf8mb4
        > collation_server = utf8mb4_0900_ai_ci
        >    ```

    4. 按“Esc”键退出编辑模式，输入 **:wq!**，按“Enter”键保存并退出文件。

3. 启动数据库。启动数据库的操作请参见《MySQL移植指南》的[运行MySQL](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html)章节。

4. 以数据库sbtest中的表sbtest1为例说明如何查询数据库和表的字符集、字符序配置。

    ```sql
    show create database sbtest;
    SHOW VARIABLES LIKE 'collation_database';
    show create table sbtest1;
    show full columns from sbtest1;
    show table status from sbtest like 'sbtest%';
    ```

    >![](public_sys-resources/icon_note.gif) **说明：**
    >进入客户端的操作请参见《MySQL移植指南》的[运行MySQL](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html)章节。

    **图 1** 查询数据库字符集、字符序<a name="fig1447410214484"></a><a id="查询数据库字符集、字符序"></a>

    ![执行查询数据库字符集语句后的结果截图，显示sbtest库的默认字符集与字符序取值](figures/查询数据库字符集_字符序.png "查询数据库字符集-字符序")

    **图 2** 查询表的字符集、字符序<a name="fig13338178174811"></a><a id="查询表的字符集、字符序"></a>

    ![执行show create table sbtest1后的返回结果，显示sbtest1表的默认字符集与字符序配置项](figures/查询表的字符集_字符序.png "查询表的字符集-字符序")

    **图 3** 获取数据库的表信息，collation列即为字符序<a name="fig762681216487"></a><a id="获取数据库的表信息，collation列即为字符序"></a>

    ![执行show table status返回的表信息列表截图，其中Collation列即为该表的字符序](figures/获取数据库的表信息_collation列即为字符序.png "获取数据库的表信息-collation列即为字符序")

5. （可选）通过Sysbench测试可以得到使能字符集处理SIMD优化特性前后的性能提升效果，详细测试步骤请参见《[Sysbench 0.5&1.0 测试指导](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html)》。<br>通过记录匹配优化、字符集处理的SIMD和非对齐内存访问优化三特性叠加，可以使Sysbench只读场景性能提升10%，优化前后对比效果如[图 三特性叠加优化前后性能对比](#计算路径优化特性优化前后性能对比)所示。

    **图 4** 三特性叠加优化前后性能对比<a name="fig937192253919"></a><a id="计算路径优化特性优化前后性能对比"></a>

    ![三特性叠加使能前后的Sysbench只读性能柱状对比，使能后性能柱明显高于未使能](figures/计算路径优化特性优化前后性能对比.png "字符集处理SIMD优化特性优化前后性能对比")

## 安全检查与加固<a name="ZH-CN_TOPIC_0000002518537816"></a>

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到阻止溢出攻击的目的。

```bash
# 将ASLR随机化级别设为2（完全随机化），需root权限；执行后可用cat /proc/sys/kernel/randomize_va_space验证回显为2”。
echo 2 >/proc/sys/kernel/randomize_va_space
```

![配置ASLR后查看/proc/sys/kernel/randomize_va_space取值的命令回显，取值为2表示完全随机化](figures/zh_cn_image_0000002518697736.png)

## 修订记录

|文档版本 | 发布日期 | 修改说明 |
| --------| -------- | -------- |
|01| 2025-12-30 | 第一次正式发布。 |
