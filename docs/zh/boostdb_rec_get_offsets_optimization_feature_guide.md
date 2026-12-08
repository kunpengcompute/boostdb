# MySQL rec_get_offsets优化 特性指南

本文档介绍MySQL rec_get_offsets优化特性，通过将行格式判断结果作为参数传入新增的rec_get_offsets_with_comp函数避免重复查询，以提升InnoDB记录读取效率，适用于在鲲鹏服务器上安装和使能该特性的用户。

## 特性描述<a name="ZH-CN_TOPIC_0000002511086264"></a>

### 简介<a name="ZH-CN_TOPIC_0000002542566231"></a>

本特性通过优化rec_get_offsets的调用逻辑，来有效提升MySQL在鲲鹏服务器中的整体性能表现与系统稳定性。

在InnoDB存储引擎中，rec_get_offsets函数用于确定物理记录（rec_t）中每个字段的字节偏移量。在原实现中，该函数每次被调用时都需要通过dict_table_is_comp来查询表的行格式是否为compact，由于该函数在物理记录读取过程中调用频繁，这一重复判断带来了额外的开销。为了提升性能，本特性在调用rec_get_offsets前获取行格式判断结果，并将其作为参数传递给新增的rec_get_offsets_with_comp函数。新函数直接使用传入的compact标志，避免了内部重复查询，从而减少了调用开销，提高了InnoDB存储引擎在处理记录时的效率。

## 环境要求<a name="ZH-CN_TOPIC_0000002542686221"></a>

本文基于特定环境提供指导，在正式操作前请确保软硬件均满足要求。

**表 1** 硬件要求<a id="硬件要求"></a>

| 项目  | 规格                   |
| --- | -------------------- |
| CPU | 鲲鹏920新型号处理器、鲲鹏950处理器 |

**表 2** 操作系统和软件要求<a id="操作系统和软件要求"></a>

| 项目      | 版本                       | 获取地址                                                                                                                                   |
| ------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| 操作系统    | openEuler 22.03 LTS SP4  | [openEuler 22.03 LTS SP4安装镜像下载](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)  |
| 操作系统    | openEuler 24.03 LTS SP3  | [openEuler 24.03 LTS SP3安装镜像下载](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso)  |
|Percona|Percona-Server 5.7.44-53|请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》|
|Percona|Percona-Server 8.0.43-34|请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》|

## 安装和使能特性<a name="ZH-CN_TOPIC_0000002542566233"></a>

BoostDB-Percona优化版本已默认集成该优化特性，无需单独获取补丁并重新编译安装。

以Percona-Server 8.0.43-34为例说明如何安装和使用当前优化特性，具体步骤如下。

1. 请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》安装BoostDB-Percona优化版本。
2. 启动数据库。启动数据库的操作请参见《MySQL 移植指南》的[运行MySQL](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html)章节。

3. （可选）通过Sysbench测试可以得到使能本特性前后的性能提升效果，详细测试步骤请参见《[Sysbench 0.5&1.0 测试指导](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html)》。MySQL rec\_get\_offsets优化特性可以使Sysbench 8U16G规格下256并发综合性能（只读、读写、只写）提升5%，优化前后对比效果如[图 3 MySQL rec_get_offsets优化特性优化前后性能对比](#MySQL-rec_get_offsets优化特性优化前后性能对比)所示。

   **图 3** MySQL rec_get_offsets优化特性优化前后性能对比<a name="fig937192253919"></a><a id="MySQL-rec_get_offsets优化特性优化前后性能对比"></a>
   ![MySQL rec_get_offsets优化特性使能前后的Sysbench并发性能对比柱状图，使能后只读、读写、只写综合性能明显提升](figures/mysql_lse_rec_get_offsets_perf_compare.png "MySQL-rec_get_offsets优化特性优化前后性能对比")

## 安全检查与加固<a name="ZH-CN_TOPIC_0000002543538365"></a>

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到阻止溢出攻击的目的。

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![通过echo命令向randomize_va_space写入值2以开启ASLR的操作示意，用于确认内核地址空间随机化加固结果](figures/zh_cn_image_0000002504021297.png)

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
|--|--|--|
| 01 | 2026-03-30 | 第一次正式发布。 |
