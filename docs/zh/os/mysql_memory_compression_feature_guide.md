# MySQL内存压缩优化 特性指南

本文以Percona-Server 5.7.44-53为例，介绍如何在鲲鹏服务器上使能MySQL内存压缩特性，包括编译安装所需内核、配置操作系统参数，以及完成MySQL配置与验证。

## 特性描述

### 简介

服务器物理内存从768GB减配到512GB后，按原比例配置的InnoDB Buffer Pool（缓冲池，用于缓存数据库页面）从576GB降到384GB，能够缓存的数据减少。直接扩大缓冲池又会压缩操作系统和其他内存的可用空间，可能引起回收、换页及OOM（内存不足）。

MySQL内存压缩特性通过KSM（内核同页合并）共享零页，通过zram（内存压缩块设备）压缩换出的页面，为扩大缓冲池腾出空间；同时结合NUMA（非一致性内存访问）分配优化和代码段大页，减少内存减配后的性能损失。

### 原理描述

本特性包括KSM零页合并、zram内存压缩、NUMA分配优化和代码段大页配套优化。
KSM合并重复零页，zram压缩换出的匿名页，减少实际内存占用，为扩大Buffer Pool腾出空间。
NUMA分配优化优先利用其他允许节点的空闲内存，减少个别节点持续回收和压缩；代码段大页减少指令地址转换开销。
各项机制根据各自条件生效，没有固定的先后顺序。

#### KSM仅零页合并

普通KSM会扫描参与合并的页面，并为候选页维护记录。MySQL缓冲池中的大量数据页内容不同，难以合并，扫描和维护记录仍会消耗CPU（处理器）和内存。

开启仅零页合并模式后，KSM跳过非零页，将内容全部为零的页面合并到内核共享零页，释放重复占用的物理内存。MySQL加入指定cgroup（控制组，用于管理一组进程）后参与扫描；再次写入共享页时，内核会分配独立页面。实际节省量取决于零页数量及后续写入情况。

#### zram内存压缩

零页合并只处理内容相同的零页，其他页面由正常内存回收机制管理。将zram用作swap（交换空间）后，内核选中的匿名页可以压缩后保存在内存中；匿名页包括进程的堆、栈和匿名映射。再次访问时，系统解压并恢复页面。

本场景使用zstd压缩算法，并将压缩等级从默认3设为1，目的是减少压缩耗时和压缩器的内存占用。压缩后的数据仍占物理内存；页面频繁换入换出时，会增加CPU消耗和请求延迟。

#### NUMA内存分配优化

内核回收匿名页时可能将其换出到zram。如果新内存请求持续从正在后台回收的节点分配，就可能反复取走刚回收的页面，即使其他节点仍有空闲内存，也继续在该节点回收和压缩。

启用本特性后，申请新内存时先尝试其他未在后台回收的允许节点；这些节点不能满足请求时，再尝试此前跳过的节点。“允许节点”指内存绑定等限制允许该请求使用的节点。这项优化不修改绑定限制，也不搬迁已经分配的页面。

#### 代码段大页

代码段大页为程序的可执行映射使用更大的页面，使iTLB（指令地址转换缓存）中的一个条目覆盖更多代码，减少地址转换开销。

### 规格

下表为物理内存从768GB减配到512GB的配置。其他机器应根据实际内存占用和业务压测确定Buffer Pool大小；MySQL的460G表示460GB，比较容量时按实际字节数核对。

| 项目 | 减配前 | 减配后常规配置 | 本特性配置 |
| --- | --- | --- | --- |
| 物理内存 | 768GB | 512GB | 512GB |
| Buffer Pool | 576GB | 384GB | 460GB |
| zram未压缩容量 | 未指定 | 未指定 | 512GB |

zram容量不是额外增加的物理内存，也不是设备实际物理内存占用的上限。Buffer Pool应结合MySQL其他内存、操作系统占用、压缩效果及业务延迟确定。

## 环境要求

本文基于特定环境提供指导，在正式操作前请确保软硬件环境满足要求。

**表1** 硬件要求

| 项目 | 规格 |
| --- | --- |
| CPU | 鲲鹏920新型号处理器 |

**表2** 操作系统和软件要求

| 项目 | 名称 | 获取地址 |
| --- | --- | --- |
| 操作系统 | openEuler内核6.6.0-184.0.0.166 | [openEuler内核6.6.0-184.0.0.166下载页面](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc6_openeuler-2026-11-27-10-08-12/everything/aarch64/Packages/kernel-6.6.0-185.0.0.167.20261126.2a80c778b568.oe2403sp5.aarch64.rpm) |
| Percona | Percona-Server 5.7.44-53 | [Percona-Server源码包下载地址](https://github.com/percona/percona-server/archive/refs/tags/Percona-Server-5.7.44-53.tar.gz) |

以Percona-Server 5.7.44-53配合对应OS内核为例，具体操作如下：

### 编译并安装内核

1. 安装上方表格中下载的内核RPM包。

   ```bash

   rpm -ivh \
     kernel-6.6.0-185.0.0.167.20261126.2a80c778b568.oe2403sp5.aarch64.rpm \
     --oldpackage

   ```

2. 将新内核设置为默认启动项，并确认默认内核信息。

   ```bash

   grubby --set-default-index=0
   grubby --default-kernel
   grubby --info=0

   ```

3. 重启系统后，确认版本。

   ```bash

   uname -r

   ```

   uname -r应显示新内核版本。

### 安装MySQL

1. 根据Percona-Server 5.7.44-53的常规流程编译并安装MySQL。详细信息请参见《[Percona移植指南](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/Percona/kunpengpercona_02_0001.html)》。
2. 完成实例初始化并启动MySQL服务，启动数据库的操作请参见《MySQL 移植指南》的[运行MySQL](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html)章节。
3. 根据减配方案调整`InnoDB Buffer Pool`大小，例如将`Buffer Pool`设置为`460G`。

   ```ini

   [mysqld]
   innodb_buffer_pool_size=460G

   ```

4. 重启MySQL并确认参数生效。

   ```sql

   SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

   ```

### 配置OS内存压缩参数

本节按功能点说明MySQL内存压缩特性涉及的OS接口、合法取值与本特性取值。

启用前，记录本节各操作系统参数的原值、已启用swap的设备及优先级、zstd启动或模块加载参数，
并备份MySQL配置文件。切换内核前，还需记录原默认内核启动项。
这些记录用于[关闭与恢复](#关闭与恢复)；恢复时按原配置还原，不直接套用内核默认值。

#### KSM仅零页合并参数

本场景全局开启仅零页模式，再用专用内存控制组为目标MySQL进程启用KSM。参数表中的KSM相对路径均位于/sys/kernel/mm/，memory.ksm位于/sys/fs/cgroup/memory/ksm_test/。

| 参数 | 中文含义 | 范围 | 本特性取值 | 说明 |
| --- | --- | --- | --- | --- |
| ksm/pages_to_scan | KSM每批扫描页数 | 非负整数，上限按目标内核 | 100000 | 设为0时不扫描页面。 |
| ksm/use_zero_pages | 是否使用内核共享零页 | 0、1 | 1 | 将零页合并到内核共享零页。 |
| ksm/only_merge_zero_pages | 是否只合并零页 | 0、1 | 1 | 扫描时跳过非零页。 |
| ksm/run | KSM后台扫描状态 | 0、1、2 | 1 | 0停止扫描，1启动扫描，2停止扫描并拆分共享页。 |
| memory.ksm | 控制组自动启用KSM | 写入0或1 | 1 | 对ksm_test组启用KSM。 |

进程加入接口为/sys/fs/cgroup/memory/ksm_test/cgroup.procs，每次写入一个目标实例的PID。

#### zram与zstd压缩

zram设备接口位于/sys/block/zram0/；vm.swappiness通过/proc/sys/vm/swappiness设置；zstd.crypto_zstd_level通过内核启动参数或模块加载参数设置。

| 参数 | 中文含义 | 范围 | 本特性取值 | 说明 |
| --- | --- | --- | --- | --- |
| zstd.crypto_zstd_level | zstd压缩等级 | 1～22 | 1 | 压缩器加载后只读。 |
| vm.swappiness | 匿名页与文件页回收倾向 | 0～200 | 10 | 数值越低，越倾向于回收文件页。 |
| zram0/comp_algorithm | zram压缩算法 | 以接口列出的算法为准 | zstd | 方括号标出当前算法。 |
| zram0/disksize | zram未压缩数据容量 | 0或容量值；支持K、M、G后缀，受内核和设备约束 | 512G | 按压缩前数据大小计算。 |

/sys/block/zram0/reset用于重置设备，本场景写入1。设备正在作为swap使用时，必须先成功停用，再重置。设备容量表示未压缩数据容量，压缩后的数据仍占物理内存。

#### 普通透明大页与代码段大页

以下相对路径均位于/sys/kernel/mm/transparent_hugepage/。普通透明大页关闭，代码段大页通过独立扩展开关配置。

| 参数 | 中文含义 | 范围 | 本特性取值 | 说明 |
| --- | --- | --- | --- | --- |
| enabled | 普通透明大页策略 | always、madvise、never | never | 关闭普通透明大页。 |
| thp_mapping_align | 大页映射对齐控制 | 位掩码 | 0x5 | 在MySQL启动前设置。 |
| thp_exec_enabled | 文件代码段大页控制 | 位掩码 | 0x3 | 在MySQL启动前设置。 |

#### NUMA分配

该修改随特性内核生效，没有新增运行期开关。NUMA优化只调整允许节点范围内的新内存分配顺序。

上述参数都是操作系统配置，不使用MySQL的SET语句修改。

完成上述接口确认后，按以下步骤配置OS内存压缩参数。

#### 配置zstd等级

本场景将zstd压缩等级设为1。在实际启动的GRUB内核项中加入：

```text

zstd.crypto_zstd_level=1

```

如果系统使用grubby管理启动项，可按以下方式为默认启动项设置参数。执行前确认默认启动项就是包含所需特性的内核：

```bash

grubby --info=DEFAULT
grubby --update-kernel=DEFAULT --args="zstd.crypto_zstd_level=1"

```

重启后检查运行内核与命令行：

```bash

uname -r
cat /proc/cmdline

```

如果zstd是模块且尚未加载，也可以在加载时传入参数：

```bash

modprobe zstd crypto_zstd_level=1

```

压缩器加载后读取以下参数，确认值为1：

```bash

cat /sys/module/zstd/parameters/crypto_zstd_level

```

#### 启用KSM仅零页合并

本指南使用新建的ksm_test组。如果该组已经存在，先检查其用途，或选择其他名称并同步修改后续路径。

```bash

echo 100000 > /sys/kernel/mm/ksm/pages_to_scan
echo 1 > /sys/kernel/mm/ksm/use_zero_pages
echo 1 > /sys/kernel/mm/ksm/only_merge_zero_pages
echo 1 > /sys/kernel/mm/ksm/run
mkdir /sys/fs/cgroup/memory/ksm_test/
echo 1 > /sys/fs/cgroup/memory/ksm_test/memory.ksm

```

此时已经开启后台扫描，但MySQL尚未加入该组，进程配置见“配置并启动MySQL”。

#### 创建zram交换设备

swapoff -a会关闭全部swap，需要在MySQL停止、物理内存足以读回交换页时执行；如果失败，停止后续操作。另需关闭透明大页。

示例要求zram0尚未配置。如果它已由系统或其他业务使用，先确认设备规划，不直接重置。

```bash

echo never > /sys/kernel/mm/transparent_hugepage/enabled
modprobe zram
swapoff -a
echo 10 > /proc/sys/vm/swappiness
echo 1 > /sys/block/zram0/reset
echo zstd > /sys/block/zram0/comp_algorithm
echo 512G > /sys/block/zram0/disksize
mkswap /dev/zram0
swapon /dev/zram0

swapon --show
cat /sys/block/zram0/comp_algorithm
cat /sys/module/zstd/parameters/crypto_zstd_level

```

检查/dev/zram0已经出现在swap列表，comp_algorithm中的[zstd]表示选中zstd，压缩等级应为1。如果等级不是1，先处理启动或模块配置，再启动MySQL。若系统有其他zram管理服务，需要避免它在运行中重新配置本次设备。

#### 启用代码段大页

在MySQL启动前执行：

```bash

set -e

echo 0x5 > /sys/kernel/mm/transparent_hugepage/thp_mapping_align
echo 0x3 > /sys/kernel/mm/transparent_hugepage/thp_exec_enabled

cat /sys/kernel/mm/transparent_hugepage/thp_mapping_align
cat /sys/kernel/mm/transparent_hugepage/thp_exec_enabled

```

代码段大页与普通透明大页分开控制。本场景保持普通透明大页为never，代码段大页单独开启。

#### 配置并启动MySQL

使用现有MySQL配置文件，在服务端的[mysqld]段设置Buffer Pool。460GB是本场景取值，使用460G表示460GB；比较机器内存和数据库参数时，统一按实际字节数核对。

```ini

[mysqld]
innodb_buffer_pool_size=460G

```

使用原有服务或部署脚本启动MySQL，不另行启动第二个实例。确认启动正常后，填写目标实例的实际PID，再加入KSM控制组。
多实例环境下，`pidof mysqld`可能返回多个PID，不能将多个PID一次写入cgroup.procs。
此时需将下方命令中的反引号及其中的`pidof mysqld`替换为目标实例的实际PID，确保每次仅写入一个PID。

```bash

echo `pidof mysqld` > /sys/fs/cgroup/memory/ksm_test/cgroup.procs

```

Buffer Pool查询值可能因MySQL内部粒度调整而略有变化，按实例实际输出确认：

```sql

SHOW GLOBAL VARIABLES LIKE 'innodb_buffer_pool_size';

```

### 功能验证

#### 检查配置

```bash

cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/ksm/pages_to_scan
cat /sys/kernel/mm/ksm/use_zero_pages
cat /sys/kernel/mm/ksm/only_merge_zero_pages
cat /sys/kernel/mm/ksm/run
cat /sys/fs/cgroup/memory/ksm_test/memory.ksm
cat /sys/module/zstd/parameters/crypto_zstd_level
cat /proc/sys/vm/swappiness
swapon --show

```

应与本场景配置值一致。

### 关闭与恢复

执行恢复操作前，确认与[创建zram交换设备](#创建zram交换设备)相同的前置条件已满足：
MySQL已停止、物理内存足以读回交换页；任一条件不满足时，停止执行后续操作。
以下步骤按顺序执行，任一步失败时停止后续操作并处理原因。

1. 恢复MySQL配置。

   恢复MySQL配置文件中的innodb_buffer_pool_size，并取消服务或部署脚本中为本特性增加的配置。
   缓冲池大小必须适合当前物理内存；物理内存仍为512GB时，不能直接恢复768GB机器上的576GB配置。
   在完成以下操作前保持MySQL停止，避免重新加入KSM控制组或重新创建代码段大页映射。

2. 关闭专用控制组的KSM。

   本指南使用新建的ksm_test组。确认组内没有其他业务进程后，关闭该组的自动KSM配置：

   ```bash
   echo 0 > /sys/fs/cgroup/memory/ksm_test/memory.ksm
   cat /sys/fs/cgroup/memory/ksm_test/cgroup.procs
   ```

   目标MySQL停止后，cgroup.procs应为空。确认该组由本次操作创建且没有子组后，删除空组：

   ```bash
   rmdir /sys/fs/cgroup/memory/ksm_test
   ```

   若复用了已有控制组，应恢复其原memory.ksm值并保留该组。
   目标进程退出后，其共享页引用会被释放；仅停止KSM扫描不会拆分其他进程已经共享的页面。
   不要为关闭单个实例而全局写入ksm/run=2，这会拆分其他进程的共享页并增加内存占用。

3. 停用并重置本次zram设备。

   以下命令仅用于本次配置的/dev/zram0。确认设备仍处于swap启用状态时，先停用；
   只有停用成功后才能重置。若设备已经停用，确认后直接执行重置命令。

   ```bash
   swapoff /dev/zram0
   ```

   ```bash
   echo 1 > /sys/block/zram0/reset
   swapon --show
   ```

   重置会释放设备中的压缩数据并清除设备容量等配置。
   按启用前记录逐个恢复原swap设备及其优先级；不要使用swapon -a启用所有配置中的设备。
   如果为本特性增加了开机创建zram的服务或脚本，还需取消对应配置，防止重启后再次启用。

4. 恢复操作系统参数。

   根据启用前记录恢复以下配置。全局配置被其他业务共用时，先确认恢复操作对其他业务的影响。

   | 配置 | 恢复要求 |
   | --- | --- |
   | ksm/pages_to_scan | 恢复原每批扫描页数。 |
   | ksm/use_zero_pages | 恢复原共享零页设置。 |
   | ksm/only_merge_zero_pages | 恢复原仅零页模式设置。 |
   | ksm/run | 在其他KSM参数恢复后，还原原扫描状态。 |
   | vm.swappiness | 恢复原匿名页与文件页回收倾向。 |
   | transparent_hugepage/enabled | 恢复原透明大页策略。 |
   | transparent_hugepage/thp_mapping_align | 恢复原大页映射对齐设置。 |
   | transparent_hugepage/thp_exec_enabled | 恢复原代码段大页设置。 |

   表中KSM和透明大页的相对路径位于/sys/kernel/mm/；vm.swappiness通过/proc/sys/vm/swappiness恢复。
   thp_mapping_align和thp_exec_enabled不应固定恢复为4和0，除非启用前记录的值就是4和0。
   若未记录原值，先核对原系统配置和业务要求，再确定恢复值。

   如果本次仅新增了zstd.crypto_zstd_level=1启动参数，可从对应启动项删除该参数。
   以下命令要求DEFAULT仍为添加参数时的内核启动项；否则应指定实际修改的启动项。

   ```bash
   grubby --update-kernel=DEFAULT --remove-args="zstd.crypto_zstd_level=1"
   ```

   如果本次覆盖了原有zstd等级，应恢复原参数值；如果通过模块加载参数配置，则恢复对应模块配置。
   压缩器加载后等级只读，修改启动或模块配置不会改变当前等级，需在后续重启后确认。

5. 恢复内核并验证。

   NUMA分配优化没有运行期开关。如果需要一并回退该优化，使用grubby将启用前记录的内核设为默认启动项，
   确认启动项后重启系统；仅恢复上述操作系统参数不能关闭该内核优化。
   重启前确认MySQL不会在恢复配置完成前自动启动；如需跨重启保留操作系统参数，按原系统管理方式恢复持久化配置。

   恢复后检查运行内核、启动参数、swap列表以及上述参数的实际值，再按原服务方式启动目标MySQL实例。
   核对innodb_buffer_pool_size、内存占用和业务运行情况，确认不再自动加入本次KSM控制组或启用本次zram配置。

### 性能对比

使用768GB物理内存、576GB缓冲池的配置作为性能基线，与512GB物理内存、460G缓冲池且启用本特性的配置进行对比测试。固定数据量、并发数、测试时长和预热方式，记录吞吐、请求延迟、CPU、磁盘I/O、内存和换页量，并检查是否发生OOM或数据错误。

（可选）使用Sysbench辅助对比，步骤参见《[Sysbench 0.5&1.0测试指导](https://www.hikunpeng.com/document/detail/zh/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html)》。在special场景下，使能特性后性能劣化小于5%。

## 功能限制

- 本文的memory.ksm操作依赖cgroup v1内存控制器及目标内核扩展，不能直接用于仅提供cgroup v2的环境。
- KSM仅零页模式不合并非零页；零页少或很快被写入时，实际内存节省量会减少。停止扫描不自动拆分已经共享的页面。
- zram保存的数据和压缩器自身都占用物理内存。数据压缩效果差或频繁换页时，仍可能出现内存不足和性能下降，不能据设备容量保证不会OOM。
- zstd等级在压缩器初始化时生效，已加载后不能通过写入只读参数修改。修改等级可能改变压缩率及CPU消耗。
- NUMA优化只在请求允许的节点范围内选择，不迁移已分配页面；允许节点只有一个时，不能改用其他节点。
- 代码段大页依赖内核支持、地址对齐和连续内存等条件，开启后仍需检查实际映射；关闭后已有映射可能保留到实例重启。
- KSM、普通透明大页、swappiness及zstd压缩器配置会影响系统内其他使用者。

## 安全检查与加固

ASLR（Address Space Layout Randomization，地址空间布局随机化）是一种针对缓冲区溢出的安全保护技术，通过对堆、栈、共享库映射等线性区布局的随机化，增加攻击者预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到阻止溢出攻击的目的。

```bash

echo 2 >/proc/sys/kernel/randomize_va_space

```

## 修订记录

| 文档版本 | 发布日期 | 修订记录 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
