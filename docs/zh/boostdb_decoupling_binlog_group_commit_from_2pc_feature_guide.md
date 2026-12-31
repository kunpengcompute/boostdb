# MySQL Binlog组提交的两阶段提交解耦 特性指南

本文档介绍面向Percona-Server 8.0.43-34的MySQL Binlog组提交的两阶段提交解耦特性，说明如何将Binlog持久化作为事务提交点，并在此基础上延迟或跳过InnoDB redolog预提交阶段的同步fsync，通过崩溃恢复机制保障事务一致性、提升OLTP场景下的事务吞吐，适用于在鲲鹏处理器和openEuler操作系统上部署MySQL的用户。

## 特性描述<a name="ZH-CN_TOPIC_0000002606100002"></a>

### 简介<a name="ZH-CN_TOPIC_0000002606100003"></a>

MySQL 8.0使用Binlog作为事务协调器时，普通DML事务提交通常需要同时等待InnoDB redolog预提交fsync和Binlog fsync完成。Binlog组提交可以减少Binlog写入和同步次数，但每个事务组仍需等待InnoDB redolog预提交完成持久化，形成额外的提交时延。

针对该问题，鲲鹏BoostKit提供了Binlog组提交的两阶段提交解耦特性。普通DML事务可以在满足安全约束时延迟或跳过redolog预提交fsync，以Binlog fsync作为持久化提交点；如果崩溃时InnoDB尚未持久化对应事务，恢复流程可以根据Binlog和InnoDB GTID状态完成提交或重放。

本文以Percona-Server 8.0.43-34为例，介绍如何在鲲鹏处理器上安装、配置和使用该特性。

### 原理描述<a name="ZH-CN_TOPIC_0000002606100004"></a>

本特性新增GLOBAL参数`innodb_redo_flush_at_prepare`，用于控制Binlog组提交期间普通DML事务提交与redo刷盘行为。该参数默认值为`OFF`，支持以下取值：

- `OFF`：保持MySQL原有行为，执行redo write和fsync。
- `WRITE_ONLY`：执行redo write，将redo写入操作系统页缓存，但不执行fsync。
- `DEFERRED`：跳过前台redo write，由后台线程处理redo刷盘。

普通DML事务进入延迟路径前，需要满足Binlog事务协调器、`sync_binlog=1`、`innodb_flush_log_at_trx_commit=1`、`gtid_mode=ON`以及InnoDB为唯一支持持久化GTID的两阶段数据引擎等条件。条件不满足时，事务自动回退到原有redo write和fsync流程。

为避免恢复时重复执行非幂等操作，DDL事务、atomic DDL、外部XA以及其他需要同步持久化元数据的事务不进入延迟路径，始终强制执行redo write和fsync。

特性整体方案如[图1 MySQL Binlog组提交的两阶段提交解耦特性整体方案](#mysql-redo-flush-at-prepare-overall-solution)所示，主要涉及Server事务协调器、Binlog和InnoDB三个模块，并在崩溃恢复路径中完成事务状态补齐。

**图1** MySQL Binlog组提交的两阶段提交解耦特性整体方案<a id="mysql-redo-flush-at-prepare-overall-solution"></a><br>
![MySQL Binlog组提交的两阶段提交解耦特性整体方案](figures/zh_cn_mysql_redo_flush_at_prepare_overall_solution.png "MySQL Binlog组提交的两阶段提交解耦特性整体方案")

普通DML的提交路径如[图2 MySQL Binlog组提交的两阶段提交解耦提交流程](#mysql-binlog-2pc-decoupling-commit-flow)所示。启用延迟刷盘后，Binlog fsync成为事务返回前的主要持久化提交点。

**图2** MySQL Binlog组提交的两阶段提交解耦提交流程<a id="mysql-binlog-2pc-decoupling-commit-flow"></a><br>
![MySQL Binlog组提交的两阶段提交解耦提交流程](figures/zh_cn_mysql_redo_flush_at_prepare_commit_flow.png "MySQL Binlog组提交的两阶段提交解耦提交流程")

启用非`OFF`模式时，当前Binlog的Format_description_log_event会增加deferred redo标记，表示该文件可能包含预提交阶段延迟刷盘的普通DML事务。Binlog轮转前会强制将旧Binlog对应的redo同步落盘，避免崩溃恢复仅扫描最后一个in-use Binlog时遗漏事务。运行期将参数从`OFF`切换为非`OFF`模式时，系统会先确保当前Binlog带有该标记；切换为`OFF`后不再延迟新的InnoDB redolog预提交，已有Binlog标记在下一次自然轮转后退休。

崩溃恢复时，InnoDB首先通过redo recovery恢复事务状态。对于带deferred redo标记的Binlog，系统结合Binlog中的XID、GTID以及InnoDB已持久化的GTID集合判断事务是否已经应用；已持久化的事务直接跳过，可恢复的prepared事务由`ha_recover()`处理，缺失的普通DML事务从Binlog重放。恢复状态不一致时采用fail closed策略终止启动，避免返回未完整恢复的实例。

崩溃恢复的主要流程如[图3 MySQL Binlog组提交的两阶段提交解耦崩溃恢复流程](#mysql-binlog-2pc-decoupling-recovery-flow)所示。

**图3** MySQL Binlog组提交的两阶段提交解耦崩溃恢复流程<a id="mysql-binlog-2pc-decoupling-recovery-flow"></a><br>
![MySQL Binlog组提交的两阶段提交解耦崩溃恢复流程](figures/zh_cn_mysql_redo_flush_at_prepare_recovery_flow.png "MySQL Binlog组提交的两阶段提交解耦崩溃恢复流程")

## 环境要求<a name="ZH-CN_TOPIC_0000002606100005"></a>

本文基于特定环境提供指导，在正式操作前请确保软硬件均满足要求。

**表1** 硬件要求<a id="redo_flush_at_prepare_hardware_requirements"></a>

|项目|规格|
|--|--|
|CPU|鲲鹏920处理器、鲲鹏920新型号处理器、鲲鹏950处理器|

**表2** 操作系统和软件要求<a id="redo_flush_at_prepare_software_requirements"></a>

|项目|名称|
|--|--|
| 操作系统 | [openEuler 24.03 LTS SP3](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
|Percona|Percona Server 8.0.43-34（请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》）|

## 安装和使用特性<a name="ZH-CN_TOPIC_0000002606100006"></a>

BoostDB-Percona优化版本已默认集成MySQL Binlog组提交的两阶段提交解耦特性，无需单独获取补丁并重新编译安装。

以Percona-Server 8.0.43-34为例介绍如何安装和使用该特性，具体操作步骤如下。

### 安装BoostDB-Percona优化版本

请参见《[BoostDB-Percona 安装指南](./boostdb-percona-install.md)》安装BoostDB-Percona优化版本。

### 配置并启动实例

1. 在`my.cnf`中配置Binlog事务协调器、GTID和持久化参数，并使能Binlog组提交的两阶段提交解耦特性。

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

   > ![](public_sys-resources/icon-notice.gif)**须知：**
   > `innodb_redo_flush_at_prepare`为非`OFF`值时，必须同时满足上述安全约束；任一约束不满足时，事务不会进入延迟刷盘路径。

2. 启动后执行以下命令，确认参数已经生效。

   ```sql
   SHOW VARIABLES LIKE 'innodb_redo_flush_at_prepare';
   ```

   预期结果：

   返回值为`DEFERRED`。

3. 执行普通DML负载后，查看延迟刷盘状态。

   ```sql
   SHOW GLOBAL STATUS LIKE 'Innodb_redo_fsync_deferred';
   ```

   `Innodb_redo_fsync_deferred`会随实际进入延迟路径的次数增长。参数值用于确认当前刷盘模式，状态变量用于确认运行期是否实际进入延迟刷盘路径。

   **表3** 特性状态观察

   |查询项|说明|判断方法|
   |--|--|--|
   |`innodb_redo_flush_at_prepare`|当前redolog预提交刷盘模式。|返回值与配置值一致，表示参数已生效。|
   |`Innodb_redo_fsync_deferred`|累计进入延迟刷盘路径的次数。|执行符合条件的普通DML后，该值应持续增长。|

   状态值不增长时，应结合当前业务负载和前述安全约束进行排查。运行期间条件变化导致回退时，错误日志会输出相应提示。

4. 该参数为GLOBAL变量，可以在实例运行期间切换刷盘模式。

   ```sql
   SET GLOBAL innodb_redo_flush_at_prepare = WRITE_ONLY;
   SET GLOBAL innodb_redo_flush_at_prepare = DEFERRED;
   ```

   从`OFF`切换为非`OFF`模式时，如果当前Binlog的Format_description_log_event不包含deferred redo标记，则会轮转Binlog，以保证当前Binlog携带deferred redo标记的同时缩小故障恢复时Binlog的扫描范围。

5. 如需关闭该特性，可执行如下命令。

   ```sql
   SET GLOBAL innodb_redo_flush_at_prepare = OFF;
   ```

   关闭后，新的普通DML事务恢复为prepare redo write和fsync流程；已有Binlog中的deferred redo标记在下一次自然轮转后退休。

## 性能收益

通过Sysbench测试可以得到使能本特性前后的性能提升效果，详细测试步骤请参见《[Sysbench 0.5&1.0测试指导](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html)》。

MySQL Binlog组提交的两阶段提交解耦特性可以使Percona-Server 8.0.43-34在Sysbench只写场景获得约7%的性能提升，优化前后对比如[图4 MySQL Binlog组提交的两阶段提交解耦特性前后性能对比](#mysql-redo-flush-at-prepare-perf-compare)所示。

**图4** MySQL Binlog组提交的两阶段提交解耦特性前后性能对比<a id="mysql-redo-flush-at-prepare-perf-compare"></a><br>
![MySQL Binlog组提交的两阶段提交解耦特性前后性能对比](figures/zh_cn_mysql_redo_flush_at_prepare_perf_compare.png "MySQL Binlog组提交的两阶段提交解耦特性前后性能对比")

## 安全检查与加固<a name="ZH-CN_TOPIC_0000002606100008"></a>

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到阻止溢出攻击的目的。

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![](figures/zh_cn_image_0000002518697736.png)

## 修订记录

|文档版本|发布日期|修改说明|
|--|--|--|
|01|2026-12-30|第一次正式发布。|
