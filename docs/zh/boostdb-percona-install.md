# BoostDB-Percona 安装指南

本文档介绍BoostDB-Percona的安装流程，涵盖环境要求、发布包完整性校验、BoostDB-Percona特性安装与故障排除，适用于在鲲鹏服务器上部署BoostDB-Percona的用户。

## 简介

### BoostDB-Percona-5.7.44-53优化版

BoostDB-Percona-5.7.44-53.aarch64.rpm基于Percona-Server-5.7.44-53源码，结合鲲鹏处理器进行深度优化，集成以下性能优化补丁，覆盖硬件指令加速、存储引擎优化、查询优化等多个方面，显著增强了Percona-5.7在鲲鹏服务器上的运行性能。在此基础上运用了鲲鹏GCC CFGO（Continuous Feature Guided Optimization）反馈优化特性，在8U规格下，Sysbench综合性能提升25%以上。

- 热点函数inline优化
- 调整Cacheline大小到128字节
- 使用硬件指令加速crc32
- 使用NEON指令集向量化处理字符集
- 使用NEON指令集优化字符串转换
- THD数据结构优化
- 优化page_id_t的结构，移除不必要的成员变量以及相关逻辑
- 使用哈希表代替线性搜索优化字符集排序规则查找
- 优化InnoDB元组比较的性能
- 优化MVCC读视图数据结构
- 新增查询计划缓存功能
- Binlog空间预分配和复用
- Binlog拆锁优化
- Binlog gtid unordered_map替换
- 细粒度锁优化特性

### BoostDB-Percona-8.0.43-34优化版

BoostDB-Percona-8.0.43-34.aarch64.rpm基于Percona-Server-8.0.43-34源码，结合鲲鹏处理器进行深度优化，集成以下性能优化补丁，覆盖硬件指令加速、Binlog加速等多个方面，显著增强了Percona-8.0.43在鲲鹏服务器上的运行性能，在此基础上运用了鲲鹏GCC CFGO（Continuous Feature Guided Optimization）反馈优化特性，在8U规格下，Sysbench综合性能提升30%以上。

- 使用NEON指令集向量化处理字符集
- 支持非对齐内存访问优化
- 优化InnoDB元组比较的性能
- Binlog空间预分配
- Binlog拆锁优化
- Percona Thread Pool动态并发调度优化
- MySQL redo文件复用优化
- MySQL container aware优化
- Binlog组提交的两阶段解耦

## 环境要求<a name="ZH-CN_TOPIC_0000002518697732"></a>

本文基于特定环境提供指导，在正式操作前请确保软硬件均满足要求。

**表 1** 硬件要求<a id="硬件要求"></a>

|项目|规格|
|--|--|
|CPU|鲲鹏920新型号处理器、鲲鹏950处理器|

**表 2** 操作系统和软件要求<a id="操作系统和软件要求"></a>

|项目|版本|获取地址|
|--|--|--|
|操作系统|openEuler 22.03 LTS SP4|[openEuler 22.03 LTS SP4系统镜像下载](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
|Percona|Percona-Server 5.7.44-53|[BoostDB-Percona-5.7.44-53.aarch64.rpm下载](https://gitcode.com/boostkit/boostdb/releases/download/26.2/BoostDB-Percona-5.7.44-53.aarch64.rpm)|
|Percona|Percona-Server 8.0.43-34|[BoostDB-Percona-8.0.43-34.aarch64.rpm下载](https://gitcode.com/boostkit/boostdb/releases/download/26.2/BoostDB-Percona-8.0.43-34.aarch64.rpm)|

## 发布包完整性校验

>![](./public_sys-resources/icon-note.gif) **说明：**
>本章节以AArch64架构的5.7.44发布包完整性校验为例，其他版本发布包完整性校验的操作方法相同。

### 简介

为了检查软件包在传输或存储过程中是否因网络或设备问题而不完整，在获取到软件包后，需要对软件包的完整性进行校验，通过了校验的软件包才能部署。

这里通过对比[发布说明](https://gitcode.com/boostkit/boostdb/releases)中记录的校验值和手动方式计算的rpm包文件校验值，判断软件包是否完整。若两个值相同，说明rpm包文件完整，否则，rpm包完整性被破坏，请重新获取rpm发布包。

### 前提条件

在校验发布包完整性之前，需要准备如下文件：

- rpm包：BoostDB-Percona-5.7.44-53.aarch64.rpm。

### 操作指导

文件完整性校验操作步骤如下：

1. 计算文件的sha256校验值。linux执行命令如下：

    ```bash
    sha256sum BoostDB-Percona-5.7.44-53.aarch64.rpm
    ```

    windows执行命令如下：

    ```bat
    certutil -hashfile BoostDB-Percona-5.7.44-53.aarch64.rpm SHA256
    ```

    命令执行完成后，输出校验值。

2. 对比步骤1计算的校验值与[发布说明](https://gitcode.com/boostkit/boostdb/releases)的SHA256值是否一致。

    如果校验值一致说明rpm包文件完整，如果校验值不一致则可以确认文件完整性已被破坏，需要重新获取。

## 安装BoostDB-Percona特性<a name="ZH-CN_TOPIC_0000002550177571"></a>

以下步骤同时适用于Percona-Server 5.7.44-53和Percona-Server 8.0.43-34，请根据实际版本选择对应分支命令。

1. 请参见《Percona移植指南》中的[配置编译环境](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/Percona/kunpengpercona_02_0014.html)章节安装依赖。
2. 请参见[**表 2** 操作系统和软件要求](#操作系统和软件要求)下载对应版本rpm包并存放至目标路径，例如“/home”。
3. 执行如下命令安装rpm包。安装完成后，默认安装目录位于“/usr/local/mysql”。

    - Percona-Server 5.7.44-53：

        ```bash
        cd /home
        rpm -ivh BoostDB-Percona-5.7.44-53.aarch64.rpm
        ```

    - Percona-Server 8.0.43-34：

        ```bash
        cd /home
        rpm -ivh BoostDB-Percona-8.0.43-34.aarch64.rpm
        ```

    >![](public_sys-resources/icon-note.gif) **说明：**
    >安装过程中，如果存在已安装依赖包但rpm相关检验不通过的情况，使用--nodeps跳过依赖检查，即执行如下命令。
    >
    >```bash
    >rpm -ivh BoostDB-Percona-5.7.44-53.aarch64.rpm --nodeps
    >rpm -ivh BoostDB-Percona-8.0.43-34.aarch64.rpm --nodeps
    >```

## 故障排除<a name="ZH-CN_TOPIC_0000002550137571"></a>

### 启动MySQL时报version `GLIBCXX_3.4.29' not found的解决方法<a name="ZH-CN_TOPIC_0000002550137567"></a>

**问题现象描述<a name="section642124153116"></a>**

启动MySQL时报错：/usr/local/mysql/bin/mysqld: /usr/local/mysql/bin/mysqld: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /usr/local/mysql/bin/mysqld)。

**关键过程、根本原因分析<a name="section145813300553"></a>**

系统libstdc++.so.6版本低，缺少GLIBCXX_3.4.29。

**结论、解决方案及效果<a name="section164566494716"></a>**

1. 下载gcc 12.3.1（GCC for openEuler 3.0.3）。

    ```bash
    cd /home
    wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2024.12-aarch64-linux.tar.gz
    ```

2. 执行以下命令解压。

    ```bash
    tar zxvf gcc-12.3.1-2024.12-aarch64-linux.tar.gz
    ```

3. 不替换系统库，仅在当前终端会话中临时指定高版本libstdc++.so.6。

    ```bash
    export GCC_HOME=/home/gcc-12.3.1-2024.12-aarch64-linux
    export LD_LIBRARY_PATH=$GCC_HOME/lib64:$LD_LIBRARY_PATH
    ```

4. 检查当前会话使用的库是否包含GLIBCXX_3.4.29，若有输出，则说明已满足需求。

    ```bash
    strings $GCC_HOME/lib64/libstdc++.so.6 | grep GLIBCXX_3.4.29
    ```

5. 在同一终端会话中重新启动MySQL（需继承上述环境变量）。

    >![](public_sys-resources/icon-note.gif) **说明：**
    >上述export方式仅对当前会话生效，关闭终端后失效，不会修改系统默认libstdc++.so.6。

## 安全检查与加固<a name="ZH-CN_TOPIC_0000002518537816"></a>

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到阻止溢出攻击的目的。

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![安全检查与加固章节执行echo命令将randomize_va_space设为2开启完全随机化的操作示意图](figures/zh_cn_image_0000002518697736.png)

## 修订记录

|文档版本 | 发布日期 | 修改说明 |
| --------| -------- | -------- |
|01| 2026-09-30 | 第一次正式发布。 |
