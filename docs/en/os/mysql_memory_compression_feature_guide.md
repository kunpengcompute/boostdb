# MySQL Memory Compression Optimization Feature Guide

<!-- md-trans-meta sourceCommit=bd2eeb0d5bc6c1e3d1e9a4d9bf66feb53c790637 translatedAt=2026-12-08T17:03:09.000Z pushedAt=2026-12-11T11:23:38.000Z -->

## Feature Description

This document uses Percona-Server 5.7.44-53 as an example to describe how to enable the MySQL memory compression feature on Kunpeng servers, including compiling and installing the required kernel, configuring OS parameters, and completing MySQL configuration and verification.

### Overview

After the physical memory of a server is reduced from 768 GB to 512 GB, the InnoDB buffer pool (used to cache database pages) configured in the original proportion decreases from 576 GB to 384 GB, and the amount of data that can be cached decreases. Directly expanding the buffer pool also reduces the space available to the OS and other applications, which may cause memory reclamation, swapping, and out of memory (OOM).

The MySQL memory compression feature shares zero pages through kernel samepage merging (KSM) and compresses swapped-out pages through zram (a compressed block device in memory), freeing up space for expanding the buffer pool. In addition, it combines NUMA allocation optimization and huge pages for code segments to reduce performance degradation caused by memory downsizing.

### Principles

This feature includes the supporting optimizations for KSM zero-page-only merging, zram memory compression, NUMA allocation optimization, and huge pages for code segments.
KSM merges duplicate zero pages and zram compresses swapped-out anonymous pages, reducing actual memory consumption and freeing up space for a larger buffer pool.
NUMA allocation optimization preferentially uses free memory on other allowed nodes, reducing continuous reclamation and compression on individual nodes. Huge pages for code segments reduce the instruction address translation overhead.
Each mechanism takes effect based on its own conditions, and there is no fixed execution order.

#### KSM Zero-Page-Only Merging

Standard KSM scans the pages that participate in merging and maintains records for candidate pages. A large number of data pages in the MySQL buffer pool have different contents and are difficult to merge, but scanning and maintaining records still consumes CPU and memory resources.

When zero-page-only merging mode is enabled, KSM skips non-zero pages and merges the pages whose contents are all zero into kernel-shared zero pages, freeing up the repeatedly occupied physical memory. MySQL participates in scanning after it is added to a specified cgroup (control group, used to manage a group of processes). When a shared page is written again, the kernel allocates a separate page. The actual memory savings depend on the number of zero pages and subsequent writes.

#### zram Memory Compression

Zero-page merging processes only identical zero pages, whereas other pages are managed by the normal memory reclamation mechanism. After zram is used as swap space, anonymous pages selected by the kernel can be compressed and stored in memory. Anonymous pages include process heaps, stacks, and anonymous mappings. When the pages are accessed again, the system decompresses and restores them.

This scenario uses the zstd compression algorithm and sets the compression level from the default value 3 to 1, to reduce the compression time and compressor memory usage. Compressed data still occupies physical memory. Frequent page swapping increases CPU consumption and request latency.

#### NUMA Memory Allocation Optimization

When the kernel reclaims anonymous pages, it may swap them out to zram. If new memory requests continue to be allocated from a node that is undergoing background reclamation, pages that have just been reclaimed may be repeatedly taken back. As a result, reclamation and compression continue on that node even if other nodes still have free memory.

After this feature is enabled, new memory allocation requests first attempt to use other allowed nodes that are not undergoing background reclamation. If these nodes cannot satisfy the request, the previously skipped nodes are tried. "Allowed nodes" refer to the nodes that can be used by a request under restrictions such as memory binding. This optimization does not modify binding restrictions or migrate pages that have already been allocated.

#### Huge Pages for Code Segments

Huge pages for code segments use larger pages for the executable mappings of programs. This allows each instruction translation lookaside buffer (iTLB) entry to cover more code, reducing address translation overhead.

### Specifications

The following table lists the configuration in which physical memory is reduced from 768 GB to 512 GB. For other machines, determine the buffer pool size based on actual memory usage and workload stress testing. In MySQL, `460G` represents 460 GB. Compare capacity values using their byte counts.

| Item | Before Reduction | Regular Configuration After Reduction | Configuration with This Feature |
| --- | --- | --- | --- |
| Physical memory | 768 GB | 512 GB | 512 GB |
| Buffer Pool | 576 GB | 384 GB | 460 GB |
| Uncompressed zram capacity | Not specified | Not specified | 512 GB |

The zram capacity does not represent additional physical memory or impose an upper limit on actual physical memory consumption by the device. Determine the buffer pool based on memory usage by other MySQL components, OS memory usage, compression effect, and workload latency.

## Environment Requirements

This document provides guidance based on a specific environment. Before proceeding, ensure that the hardware and software environments meet the requirements.

**Table 1** Hardware requirements

| Item | Specification |
| --- | --- |
| CPU | Kunpeng 920 new model |

**Table 2** OS and software requirements

| Item | Name | Download Address |
| --- | --- | --- |
| OS | openEuler kernel 6.6.0-184.0.0.166 | [openEuler kernel 6.6.0-184.0.0.166 download page](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc6_openeuler-2026-11-27-10-08-12/everything/aarch64/Packages/kernel-6.6.0-185.0.0.167.20261126.2a80c778b568.oe2403sp5.aarch64.rpm) |
| Percona | Percona-Server 5.7.44-53 | [Percona-Server source code package download address](https://github.com/percona/percona-server/archive/refs/tags/Percona-Server-5.7.44-53.tar.gz) |

The following operations use Percona-Server 5.7.44-53 with the corresponding OS kernel as an example.

### Compiling and Installing the Kernel

1. Install the kernel RPM package downloaded from the preceding table.

   ```bash

   rpm -ivh \
     kernel-6.6.0-185.0.0.167.20261126.2a80c778b568.oe2403sp5.aarch64.rpm \
     --oldpackage

   ```

2. Set the new kernel as the default boot entry and confirm the default kernel information.

   ```bash

   grubby --set-default-index=0
   grubby --default-kernel
   grubby --info=0

   ```

3. After restarting the system, confirm the version.

   ```bash

   uname -r

   ```

   The uname -r command should display the new kernel version.

### Installing MySQL

1. Compile and install MySQL following the standard procedure for Percona-Server 5.7.44-53. For details, see the *[Percona Porting Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/Percona/kunpengpercona_02_0001.html)*.
2. Complete the instance initialization and start the MySQL service. For details about how to start the database, see the [Running MySQL](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/MySQL/kunpengmysql8017_03_0013.html) section of the *MySQL Porting Guide*.
3. Adjust the `InnoDB Buffer Pool` size based on the memory reduction plan. For example, set `Buffer Pool` to `460G`.

   ```ini

   [mysqld]
   innodb_buffer_pool_size=460G

   ```

4. Restart MySQL and confirm that the parameter has taken effect.

   ```sql

   SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

   ```

### Configuring OS Memory Compression Parameters

This section, by function, describes the OS interfaces, valid values, and values used by this feature involved in MySQL memory compression.

Before enabling the feature, record the original values of all OS parameters described in this section, the devices with swap enabled and their priorities, and the zstd startup or module loading parameters. In addition, back up the MySQL configuration file. Before switching kernels, record the original default kernel boot entry.
These records are required for [Disabling and Restoration](#disabling-and-restoration). During restoration, revert to the recorded original settings rather than applying kernel default values directly.

#### Parameters for KSM Zero-Page-Only Merging

In this scenario, the zero-page-only merging mode is enabled globally, and then KSM is enabled for the target MySQL process through a dedicated memory control group. In the parameter table, the KSM relative paths are all in /sys/kernel/mm/, and memory.ksm is in /sys/fs/cgroup/memory/ksm_test/.

| Parameter | Meaning | Value Range | Value Used for This Feature | Description |
| --- | --- | --- | --- | --- |
| ksm/pages_to_scan | Number of pages scanned by KSM per batch | Non-negative integer, with the upper limit depending on the target kernel | 100000 | When this parameter is set to `0`, pages are not scanned. |
| ksm/use_zero_pages | Whether to use kernel-shared zero pages | 0, 1 | 1 | Merges zero pages into kernel-shared zero pages. |
| ksm/only_merge_zero_pages | Whether to merge only zero pages | 0, 1 | 1 | Skips non-zero pages during scanning. |
| ksm/run | KSM background scanning status | 0, 1, 2 | 1 | `0` stops scanning, `1` starts scanning, and `2` stops scanning and unmerges shared pages. |
| memory.ksm | Automatic KSM enablement for a control group | Write 0 or 1 | 1 | Enables KSM for the `ksm_test` group. |

To add a process to a control group, write its PID to `/sys/fs/cgroup/memory/ksm_test/cgroup.procs`. Write one target instance PID at a time.

#### zram and zstd Compression

The zram device interfaces are in `/sys/block/zram0/`. The `vm.swappiness` parameter is configured through `/proc/sys/vm/swappiness`. The `zstd.crypto_zstd_level` parameter is set through kernel boot parameters or module loading parameters.

| Parameter | Meaning | Value Range | Value Used for This Feature | Description |
| --- | --- | --- | --- | --- |
| zstd.crypto_zstd_level | zstd compression level | 1 to 22 | 1 | Read-only after the compressor is loaded. |
| vm.swappiness | Reclamation preference for anonymous pages and file pages | 0 to 200 | 10 | The lower the value, the more the file pages tend to be reclaimed. |
| zram0/comp_algorithm | zram compression algorithm | Subject to the algorithms listed by the interface | zstd | The current algorithm is enclosed with square brackets. |
| zram0/disksize | Uncompressed data capacity of zram | 0 or a capacity value; the K, M, and G suffixes are supported and subject to kernel and device constraints | 512G | Calculated based on the data size before compression. |

`/sys/block/zram0/reset` is used to reset the device, and `1` is written in this scenario. When the device is being used as swap, it must be disabled successfully before the reset. The device capacity indicates the uncompressed data capacity, and compressed data still occupies physical memory.

#### Regular Transparent Huge Pages and Huge Pages for Code Segments

The following relative paths are all in `/sys/kernel/mm/transparent_hugepage/`. Regular transparent huge pages are disabled, whereas huge pages for code segments are configured through an independent extension switch.

| Parameter | Meaning | Value Range | Value Used for This Feature | Description |
| --- | --- | --- | --- | --- |
| enabled | Regular transparent huge page policy | always, madvise, never | never | Disables regular transparent huge pages. |
| thp_mapping_align | Huge page mapping alignment control | Bit mask | 0x5 | Set before MySQL is started. |
| thp_exec_enabled | Huge page control for file code segments | Bit mask | 0x3 | Set before MySQL is started. |

#### NUMA Allocation

This change takes effect with the feature kernel and introduces no runtime switches. NUMA optimization adjusts only the allocation order of new memory within the range of allowed nodes.

All the preceding parameters are OS configurations and are not modified using MySQL SET statements.

After the preceding interfaces are confirmed, configure the OS memory compression parameters by following these steps.

#### Configuring the zstd Compression Level

In this scenario, the zstd compression level is set to `1`. Add the following setting to the GRUB entry for the kernel that will actually be booted:

```text

zstd.crypto_zstd_level=1

```

If the system uses grubby to manage boot entries, set the parameter for the default boot entry as follows. Before performing the operation, confirm that the default boot entry corresponds to the kernel that contains the required features.

```bash

grubby --info=DEFAULT
grubby --update-kernel=DEFAULT --args="zstd.crypto_zstd_level=1"

```

After reboot, check the running kernel and the command line:

```bash

uname -r
cat /proc/cmdline

```

If zstd is a module and has not been loaded, you can also pass the parameter when loading it:

```bash

modprobe zstd crypto_zstd_level=1

```

After the compressor is loaded, read the following parameter and confirm that its value is `1`:

```bash

cat /sys/module/zstd/parameters/crypto_zstd_level

```

#### Enabling KSM Zero-Page-Only Merging

This guide uses a newly created `ksm_test` group. If the group already exists, check its purpose first, or choose another name and update the subsequent paths accordingly.

```bash

echo 100000 > /sys/kernel/mm/ksm/pages_to_scan
echo 1 > /sys/kernel/mm/ksm/use_zero_pages
echo 1 > /sys/kernel/mm/ksm/only_merge_zero_pages
echo 1 > /sys/kernel/mm/ksm/run
mkdir /sys/fs/cgroup/memory/ksm_test/
echo 1 > /sys/fs/cgroup/memory/ksm_test/memory.ksm

```

Background scanning is now enabled, but MySQL has not been added to the group. For the process configuration, see "Configuring and Starting MySQL".

#### Creating a zram Swap Device

The `swapoff -a` command disables all swap devices. Run it only when MySQL is stopped and physical memory is sufficient to read back the swapped-out pages. If the command fails, stop the subsequent operations. Transparent huge pages also need to be disabled.

The example requires that `zram0` has not been configured. If it is already used by the system or other services, confirm the device allocation plan before proceeding. Do not reset the device directly.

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

Verify that `/dev/zram0` appears in the swap list. The `[zstd]` entry in `comp_algorithm` indicates that zstd is selected and the compression level should be `1`. If the level is not `1`, resolve the boot or module configuration issue before starting MySQL. If the system has other zram management services, ensure that they do not reconfigure this device while it is in use.

#### Enabling Huge Pages for Code Segments

Run the following commands before starting MySQL:

```bash

set -e

echo 0x5 > /sys/kernel/mm/transparent_hugepage/thp_mapping_align
echo 0x3 > /sys/kernel/mm/transparent_hugepage/thp_exec_enabled

cat /sys/kernel/mm/transparent_hugepage/thp_mapping_align
cat /sys/kernel/mm/transparent_hugepage/thp_exec_enabled

```

Huge pages for code segments are controlled separately from regular transparent huge pages. In this scenario, regular transparent huge pages remain disabled (`never`), and huge pages for code segments are enabled separately.

#### Configuring and Starting MySQL

Use the existing MySQL configuration file and set the buffer pool size in the `[mysqld]` section on the server. The value 460 GB is used in this scenario and is specified as `460G`. When comparing the machine memory capacity with database parameters, verify the values using their actual byte counts.

```ini

[mysqld]
innodb_buffer_pool_size=460G

```

Start MySQL using the existing service or deployment script, and do not start a second instance. After confirming that MySQL starts properly, fill in the actual PID of the target instance and then add the instance to the KSM control group.
In a multi-instance environment, `pidof mysqld` may return multiple PIDs. Do not write multiple PIDs to `cgroup.procs` in a single operation.
In this case, replace the backticks and `pidof mysqld` in the following command with the actual PID of the target instance, ensuring that only one PID is written at a time.

```bash

echo `pidof mysqld` > /sys/fs/cgroup/memory/ksm_test/cgroup.procs

```

The queried buffer pool value may change slightly due to the internal granularity adjustment of MySQL. Verify the actual value reported by the target instance:

```sql

SHOW GLOBAL VARIABLES LIKE 'innodb_buffer_pool_size';

```

### Feature Verification

#### Verifying the Configuration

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

The output should match the configuration values specified for this scenario.

### Disabling and Restoration

Before performing a restoration operation, ensure that the same prerequisites as those for [Creating a zram Swap Device](#creating-a-zram-swap-device) are met: MySQL is stopped and physical memory is sufficient to read back the swapped-out pages. If either condition is not met, do not proceed with the subsequent operations.
Perform the following steps in sequence. If any step fails, stop the subsequent steps and resolve the cause.

1. Restore the MySQL configuration.

   Restore `innodb_buffer_pool_size` in the MySQL configuration file and remove the configurations added for this feature from the service or deployment script.
   The buffer pool size must be suitable for the current physical memory. When physical memory is still 512 GB, do not directly restore the 576 GB setting used on a 768 GB machine.
   To prevent MySQL from being added to the KSM control group again or creating new code-segment huge-page mappings, keep it stopped before the following operations are completed.

2. Disable KSM for the dedicated control group.

   This guide uses a newly created `ksm_test` group. After confirming that there is no other service process in the group, disable the automatic KSM configuration of the group.

   ```bash
   echo 0 > /sys/fs/cgroup/memory/ksm_test/memory.ksm
   cat /sys/fs/cgroup/memory/ksm_test/cgroup.procs
   ```

   After the target MySQL instance is stopped, `cgroup.procs` should be empty. After confirming that the group was created by this operation and has no subgroups, delete the empty group.

   ```bash
   rmdir /sys/fs/cgroup/memory/ksm_test
   ```

   If an existing control group was reused, restore its original `memory.ksm` value and retain the group.
   After the target process exits, references to its shared pages are released. Stopping KSM scanning alone does not split the pages that have been shared by other processes.
   Do not write `ksm/run=2` globally to disable a single instance, because this splits the shared pages of other processes and increases memory consumption.

3. Disable and reset the zram device used for this procedure.

   The following commands apply only to `/dev/zram0` configured for this procedure. If the device is still enabled as a swap device, disable it first.
   Reset the device only after it is disabled successfully. If the device is already disabled, verify its status and directly run the reset command.

   ```bash
   swapoff /dev/zram0
   ```

   ```bash
   echo 1 > /sys/block/zram0/reset
   swapon --show
   ```

   The reset releases the compressed data in the device and clears the configurations such as the device capacity.
   Restore the original swap devices and their priorities one by one according to the records made before enabling the feature. Do not use `swapon -a` to enable all devices configured on the system.
   If a startup service or script was added to create zram for this feature, remove the corresponding configuration to prevent the device from being enabled again after a reboot.

4. Restore the OS parameters.

   Restore the following settings based on the records made before enabling the feature. If a global setting is shared by other services, first assess the impact of restoring it on those services.

   | Configuration | Restoration Requirement |
   | --- | --- |
   | ksm/pages_to_scan | Restore the original number of pages scanned per batch. |
   | ksm/use_zero_pages | Restore the original zero-page sharing setting. |
   | ksm/only_merge_zero_pages | Restore the original zero-page-only merging mode setting. |
   | ksm/run | Restore the original scanning state after restoring the other KSM parameters. |
   | vm.swappiness | Restore the original preference for reclaiming anonymous pages and file pages. |
   | transparent_hugepage/enabled | Restore the original transparent huge page policy. |
   | transparent_hugepage/thp_mapping_align | Restore the original huge-page mapping alignment setting. |
   | transparent_hugepage/thp_exec_enabled | Restore the original code-segment huge-page setting. |

   In the table, the relative paths for KSM and transparent huge pages are in `/sys/kernel/mm/`, and `vm.swappiness` is restored through `/proc/sys/vm/swappiness`.
   `thp_mapping_align` and `thp_exec_enabled` should not be restored to `4` and `0` by default, unless the values recorded before enabling the feature are `4` and `0`.
   If the original values were not recorded, check the original system configuration and service requirements first, and then determine the restoration values.

   If only `zstd.crypto_zstd_level=1` was added for this procedure, you can delete the setting from the corresponding boot entry.
   The following command requires that `DEFAULT` is still the kernel boot entry to which the parameter was added. Otherwise, specify the boot entry that was actually modified.

   ```bash
   grubby --update-kernel=DEFAULT --remove-args="zstd.crypto_zstd_level=1"
   ```

   If an existing zstd compression level was overwritten in this operation, restore its original value. If the parameter was configured through module loading settings, restore the corresponding module configuration.
   After the compressor is loaded, its compression level is read-only, and modifying the boot or module configuration does not change the current level. Verify the level after a subsequent reboot.

5. Restore the kernel and verify the configuration.

   NUMA allocation optimization has no runtime switch. If this optimization also needs to be rolled back, use grubby to set the kernel recorded before enabling the feature as the default boot entry, confirm the boot entry, and then restart the system. Restoring only the preceding OS parameters does not disable this kernel optimization.
   Before restarting the system, ensure that MySQL will not start automatically before the restoration is completed. If the OS parameters need to be retained across restarts, restore the persistent configuration using the original system management method.

   After restoration, check the running kernel, boot parameters, swap list, and actual values of the preceding parameters. Then start the target MySQL instance using the original service method. Verify `innodb_buffer_pool_size`, memory usage, and service running status. Confirm that the instance no longer automatically joins this KSM control group or that the zram configuration used for this procedure is not re-enabled.

### Performance Comparison

Use the configuration with 768 GB of physical memory and a 576 GB buffer pool as the performance baseline. Compare it against the configuration with 512 GB of physical memory and a 460 GB buffer pool with this feature enabled. Keep the data volume, concurrency level, test duration, and warm-up mode consistent across tests. Record the throughput, request latency, CPU usage, disk I/O, memory usage, and swap activity, and check for OOM and data errors.

(Optional) Use Sysbench to assist with the comparison. For details about the procedure, see [Sysbench 0.5 & 1.0 Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengsysbench_02_0001.html). In the special scenario, performance deterioration is less than 5% after the feature is enabled.

## Feature Constraints

- The `memory.ksm` operation described in this document depends on the cgroup v1 memory controller and target kernel extensions, and cannot be directly used in environments that provide only cgroup v2.
- KSM zero-page-only merging mode does not merge non-zero pages. When there are few zero pages or the zero pages are quickly written to, the actual memory savings decrease. Stopping scanning does not automatically split the pages that have already been shared.
- Both the data stored in zram and the compressor itself consume physical memory. Poor data compression effect or frequent swapping can still cause OOM and performance degradation. The device capacity does not guarantee that OOM will not occur.
- The zstd compression level takes effect when the compressor is initialized. Once the compressor is loaded, the read-only parameter cannot be modified by writing to it. Changing the compression level may affect the compression ratio and CPU consumption.
- NUMA optimization selects only from within the range of nodes allowed by the request and does not migrate the pages that have been allocated. When there is only one allowed node, memory cannot be allocated from other nodes.
- Huge pages for code segments depend on conditions such as kernel support, address alignment, and contiguous memory availability. After enabling them, verify the actual mappings. After disabling them, existing mappings may be retained until the instance is restarted.
- The configurations of KSM, regular transparent huge pages, `swappiness`, and zstd compressor affect other users in the system.

## Security Check and Hardening

Address space layout randomization (ASLR) is a security protection technology against buffer overflow attacks. It randomizes the layout of linear areas such as the heap, stack, and shared library mappings, making it difficult for attackers to predict target addresses and preventing them from directly locating the attack code, thereby blocking overflow attacks.

```bash

echo 2 >/proc/sys/kernel/randomize_va_space

```

## Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. |
