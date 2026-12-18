# Percona Server 8.0.43 A-FOT快速入门

## 介绍

A-FOT（automatic feedback-directed optimization tool）是面向openEuler GCC的自动反馈优化工具，通过自动完成应用构建、运行采样、profile分析和二进制优化，降低PGO、CFGO及BOLT等反馈编译优化技术的使用门槛。本文以Percona Server 8.0.43为例，指导用户快速安装A-FOT及依赖，使用AutoCFGO流程优化`mysqld`，并在相同数据、配置和绑核条件下对比优化前后的Sysbench只读性能。

## 快速安装

本文使用固定目录`/home/mysql_test`保存源码、工具链、安装结果和运行日志，使用`/data/mysql`保存数据库文件。安装和测试命令均需root权限，请在同一root Bash会话中依次执行。

> **注意：** 本示例会重建`/data/mysql`和`/data/mysql_sysbench_20x1000000`、**覆盖`/etc/my.cnf`**，A-FOT运行脚本还会停止残留的`mysqld`进程（运行脚本以`pkill -x mysqld`清理，会终止本机所有`mysqld`）。请仅在无业务数据的独立测试环境执行，不要直接用于生产服务器。

### 环境检查

先创建检查所需的顶层目录。

```bash
mkdir -p /home/mysql_test /data
```

按下表检查环境，全部满足后再继续。

表中的「残留数据库进程」依赖`pgrep`（`procps-ng`包）、「端口占用」依赖`netstat`（`net-tools`包），这两个包要到后面的「安装依赖和Sysbench」才会安装。干净系统上直接检查会报`command not found`，此时先执行`yum install -y procps-ng net-tools`再重新检查，不要据此判断端口或进程异常。

| 检查项 | 执行命令 | 预期输出 | 失败处理 |
| --- | --- | --- | --- |
| OS版本 | `cat /etc/os-release` | 包含`openEuler 22.03 (LTS` | 本文仅按openEuler 22.03 LTS编写；其他版本需重新确认软件包名称和兼容性。 |
| CPU架构 | `uname -m` | `aarch64` | 本文下载的是aarch64工具链；其他架构需更换匹配的编译器并重新验证。 |
| CPU数量 | `nproc` | 不小于16 | 脚本默认将`mysqld`绑定到CPU 0-7、Sysbench绑定到CPU 8-15；CPU不足时需同步修改所有绑核设置。 |
| 内存 | `free -h` | `Mem`总量建议不低于16GiB | 关闭其他应用或扩容；本示例的InnoDB缓冲池为8GiB。 |
| 磁盘空间 | `df -h /home/mysql_test /data` | 两个目录所在文件系统可用空间均建议不低于100GB | 清理空间或更换到容量充足的文件系统。 |
| 残留数据库进程 | `pgrep -x mysqld` | 无输出 | 备份业务数据并停止残留实例，避免测试脚本将其终止。 |
| 端口占用 | `netstat -ltnp` | 无3306监听 | 停止占用3306端口的服务；如修改端口，需同步修改本文所有连接参数。 |

### 安装依赖和Sysbench

1. 安装编译、数据库连接、绑核、采样及进程管理依赖。

    ```bash
    yum install -y \
      git cmake make gcc gcc-c++ bison ncurses ncurses-devel \
      openssl-devel libtirpc-devel rpcgen perl numactl perf pkgconfig \
      libaio-devel python3 tar gzip wget unzip procps-ng \
      gmp gmp-devel mpfr mpfr-devel libmpc libmpc-devel \
      libcurl-devel readline-devel zlib-devel net-tools openldap-devel \
      libatomic autoconf automake libtool mariadb-devel
    ```

    预期命令以状态码0结束。若提示找不到软件包，请检查openEuler软件源配置。

    `mariadb-devel`和`mysql-devel`只需安装其中一个，二者会互相冲突：已安装`mysql-devel`时会报`mysql-devel conflicts with mariadb-devel`，此时从上面的清单中去掉`mariadb-devel`即可，Sysbench的`configure`能链接已存在的MySQL客户端库；不要为了安装`mariadb-devel`卸载`mysql-devel`，以免影响机器上已有的数据库环境。

2. 获取Sysbench和LuaJIT源码。将LuaJIT放入Sysbench的第三方源码目录，并把线程初始化超时时间从30秒调整为300秒，避免高并发初始化超时。

    ```bash
    cd /home/mysql_test
    wget -O sysbench-1.0.20.zip \
      https://codeload.github.com/akopytov/sysbench/zip/refs/tags/1.0.20
    wget -O LuaJIT-2.1.zip \
      https://codeload.github.com/LuaJIT/LuaJIT/zip/refs/heads/v2.1
    unzip -q sysbench-1.0.20.zip
    unzip -q LuaJIT-2.1.zip

    mv /home/mysql_test/sysbench-1.0.20/third_party/luajit/luajit \
      /home/mysql_test/sysbench-1.0.20/third_party/luajit/luajit-bak
    cp -a /home/mysql_test/LuaJIT-2.1 \
      /home/mysql_test/sysbench-1.0.20/third_party/luajit/luajit

    sed -i 's/#define THREAD_INIT_TIMEOUT 30/#define THREAD_INIT_TIMEOUT 300/' \
      /home/mysql_test/sysbench-1.0.20/src/sysbench.c
    grep 'THREAD_INIT_TIMEOUT' /home/mysql_test/sysbench-1.0.20/src/sysbench.c
    ```

    预期最后一行包含`#define THREAD_INIT_TIMEOUT 300`。若替换结果不符，请停止后续操作并检查源码版本。

3. 编译并安装Sysbench。

    ```bash
    cd /home/mysql_test/sysbench-1.0.20
    ./autogen.sh
    ./configure
    make -j"$(nproc)"
    make install
    sysbench --version
    ```

    预期输出为`sysbench 1.0.20`。若`configure`报告缺少MySQL客户端库，请确认`mariadb-devel`已安装；若`autogen.sh`失败，请确认`autoconf`、`automake`和`libtool`已安装。

### 获取软件包

`git`、`wget`和`unzip`由上一节安装，未完成上一节时本节的`git clone`会报`command not found`。

| 软件包 | 必选/可选 | 版本 | 获取链接 |
| --- | --- | --- | --- |
| A-FOT | 必选 | `d8e6a75abcf159c156baa88959f6f69f489cc1e8` | [A-FOT源码仓库](https://gitcode.com/openeuler/A-FOT) |
| Percona Server源码 | 必选 | 8.0.43-34 | [Percona Server源码仓库](https://github.com/percona/percona-server/tree/Percona-Server-8.0.43-34) |
| GCC for openEuler及LLVM-BOLT | 必选 | 12.3.1-2025.06，aarch64 | [编译器压缩包](https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2025.06-aarch64-linux.tar.gz) |
| Boost | 必选 | 1.77.0 | [Boost源码包](https://sourceforge.net/projects/boost/files/boost/1.77.0/boost_1_77_0.tar.gz/download) |
| Sysbench | 必选 | 1.0.20 | [Sysbench源码包](https://codeload.github.com/akopytov/sysbench/zip/refs/tags/1.0.20) |
| LuaJIT | 必选 | v2.1分支 | [LuaJIT源码包](https://codeload.github.com/LuaJIT/LuaJIT/zip/refs/heads/v2.1) |

1. 获取A-FOT并切换到本文对应的提交，确保后续脚本和配置字段与文档一致。

    ```bash
    cd /home/mysql_test
    git clone https://gitcode.com/openeuler/A-FOT.git
    git -C /home/mysql_test/A-FOT checkout d8e6a75abcf159c156baa88959f6f69f489cc1e8
    git -C /home/mysql_test/A-FOT rev-parse HEAD
    ```

    预期最后一行输出为`d8e6a75abcf159c156baa88959f6f69f489cc1e8`。

2. 获取Percona Server 8.0.43-34源码及子模块。指定`http.version=HTTP/1.1`可避开GitHub在大仓库上偶发的HTTP/2中断。

    ```bash
    cd /home/mysql_test
    git -c http.version=HTTP/1.1 clone --depth 1 \
      --branch Percona-Server-8.0.43-34 \
      https://github.com/percona/percona-server.git percona-8.0.43
    git -C /home/mysql_test/percona-8.0.43 submodule update --init --recursive
    git -C /home/mysql_test/percona-8.0.43 describe --tags --exact-match
    ```

    预期最后一行输出为`Percona-Server-8.0.43-34`。若报`curl 92 HTTP/2 stream ... was not closed cleanly`、`early EOF`或`fetch-pack: invalid index-pack output`，属网络中断而非命令错误，删除`percona-8.0.43`目录后重试即可。

3. 下载并解压编译器和Boost。

    ```bash
    cd /home/mysql_test
    wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2025.06-aarch64-linux.tar.gz
    tar -xf gcc-12.3.1-2025.06-aarch64-linux.tar.gz

    wget -O boost_1_77_0.tar.gz \
      'https://sourceforge.net/projects/boost/files/boost/1.77.0/boost_1_77_0.tar.gz/download'
    tar -xf boost_1_77_0.tar.gz
    ```

    预期生成`/home/mysql_test/gcc-12.3.1-2025.06-aarch64-linux`和`/home/mysql_test/boost_1_77_0`两个目录。若下载失败，请检查网络、DNS和软件仓库证书配置后重试。

### 编译安装Percona Server

1. 设置后续步骤使用的环境变量。

    ```bash
    export GCC_HOME=/home/mysql_test/gcc-12.3.1-2025.06-aarch64-linux
    export PERCONA_INSTALL=/home/mysql_test/percona-install
    export MYSQL_PASSWORD='123456'
    export LD_LIBRARY_PATH="${GCC_HOME}/lib:${GCC_HOME}/lib64:${LD_LIBRARY_PATH:-}"
    set -o pipefail
    ```

    `MYSQL_PASSWORD`同时用于手工测试和A-FOT运行脚本。`123456`仅用于隔离测试环境，生产环境必须设置高强度密码，并避免在命令历史和脚本中明文保存。重新登录Shell后，需要重新执行本步骤。

2. 检查编译器版本、CFGO编译选项和LLVM-BOLT能力。

    ```bash
    "${GCC_HOME}/bin/gcc" --version
    "${GCC_HOME}/bin/gcc" -fcfgo-profile-generate -E -x c /dev/null
    test -x "${GCC_HOME}/bin/llvm-bolt"
    "${GCC_HOME}/bin/llvm-bolt" --help | grep -- '-Om'
    ```

    预期第一条命令显示GCC 12.3.1，CFGO检查无报错，LLVM-BOLT帮助信息包含`-Om`。若任一检查失败，请安装支持CFGO且带配套LLVM-BOLT的GCC for openEuler工具链，不能使用缺少这些能力的通用GCC或上游LLVM-BOLT替代。

3. 复制A-FOT自带的构建脚本，设置本文路径，并关闭本示例不需要的可选存储引擎和组件。

    ```bash
    mkdir -p /home/mysql_test/A-FOT/percona-scripts /home/mysql_test/afot-work
    cp /home/mysql_test/A-FOT/demo/mysql_scripts/build.sh \
      /home/mysql_test/A-FOT/percona-scripts/build-percona.sh

    sed -i \
      -e 's#/path/to/percona-server#/home/mysql_test/percona-8.0.43#' \
      -e 's#/path/to/mysql-install#/home/mysql_test/percona-install#' \
      -e 's#/path/to/boost#/home/mysql_test/boost_1_77_0#' \
      /home/mysql_test/A-FOT/percona-scripts/build-percona.sh

    sed -i 's#-DWITH_LTO=1#-DWITH_TOKUDB=OFF -DWITH_ROCKSDB=OFF -DWITH_AUTHENTICATION_LDAP=OFF -DENABLE_DOWNLOADS=1 -DWITH_COMPONENT_KEYRING_KMIP=OFF -DWITH_LTO=1#' \
      /home/mysql_test/A-FOT/percona-scripts/build-percona.sh
    chmod 750 /home/mysql_test/A-FOT/percona-scripts/build-percona.sh
    ```

    脚本仍保留`MYSQL_SOURCE_PATH`、`MYSQL_INSTALL_PATH`和`BOOST_PATH`环境变量覆盖能力，本文使用已写入的默认路径。

4. 执行一次原始构建，确认源码、依赖和脚本可用。

    ```bash
    /bin/bash -x /home/mysql_test/A-FOT/percona-scripts/build-percona.sh \
      2>&1 | tee /home/mysql_test/percona-build.log
    "${PERCONA_INSTALL}/bin/mysqld" --version
    printf '安装目录：%s\n动态库路径：%s\n' \
      "${PERCONA_INSTALL}" "${LD_LIBRARY_PATH}"
    ```

    预期版本输出包含`Ver 8.0.43-34`，安装目录为`/home/mysql_test/percona-install`，动态库路径包含`"${GCC_HOME}/lib"`和`"${GCC_HOME}/lib64"`的实际展开路径。若构建失败，请根据`/home/mysql_test/percona-build.log`中的第一条CMake或编译错误排查，修复后重新执行本步骤。

## 快速开始

### 使用AutoCFGO优化并对比mysqld只读性能

本示例先准备20张、每张100万行的Sysbench测试表，再记录原始`mysqld`的只读TPS（Transactions Per Second，每秒事务数）。随后A-FOT自动执行原始构建与运行、CFGO-PGO插桩与采样、CFGO-CSPGO构建与采样、BOLT插桩与采样以及最终优化。最后从同一备份恢复数据，使用相同参数复测并计算TPS变化。

#### 1. 初始化数据库并准备测试数据

1. 创建最小化数据库配置和目录。以下清理命令只用于首次创建本示例或明确需要重跑本示例的场景。

    ```bash
    rm -rf /data/mysql /data/mysql_sysbench_20x1000000
    mkdir -p /data/mysql/{data,log,run,tmp}

    cat > /etc/my.cnf <<'EOF'
    [mysqld]
    user=root
    port=3306
    datadir=/data/mysql/data
    socket=/data/mysql/run/mysqld.sock
    pid-file=/data/mysql/run/mysqld.pid
    log-error=/data/mysql/log/mysqld.err
    tmpdir=/data/mysql/tmp
    default-storage-engine=INNODB
    innodb_buffer_pool_size=8G
    innodb_log_file_size=2G
    innodb_flush_method=O_DIRECT
    skip-name-resolve
    skip-log-bin
    max_connections=4000
    max_prepared_stmt_count=1048576
    EOF
    ```

    `datadir`、`socket`、`pid-file`、`log-error`和`tmpdir`必须与A-FOT运行脚本使用的目录保持一致。8GiB缓冲池用于本文测试示例，实际生产配置应按可用内存和业务负载调整。

    `max_connections`和`max_prepared_stmt_count`必须显式放宽：A-FOT运行脚本在采样阶段会执行`oltp_write_only`且默认`--threads=512`，而MySQL默认`max_connections`为151、`max_prepared_stmt_count`为16382，超限会让采样在`02-run-raw`阶段报`Can't create more than max_prepared_stmt_count statements`或连接创建失败，导致整个AutoCFGO流程中断。

2. 初始化数据目录，并从错误日志读取root临时密码。临时密码由`mysqld --initialize`写入`log-error`指定的文件，不会固定显示在当前控制台中。

    ```bash
    "${PERCONA_INSTALL}/bin/mysqld" \
      --defaults-file=/etc/my.cnf --initialize

    TEMP_PASSWORD=$(awk '/temporary password/{print $NF}' \
      /data/mysql/log/mysqld.err | tail -n 1)
    test -n "${TEMP_PASSWORD}"
    printf '已读取root临时密码：%s\n' "${TEMP_PASSWORD}"
    ```

    预期输出一个非空临时密码。若变量为空，请检查`/data/mysql/log/mysqld.err`，不要直接尝试空密码登录。

3. 将`mysqld`绑定到CPU 0-7启动，并使用`mysqladmin`等待服务就绪，避免服务尚未启动完成就执行后续命令。

    ```bash
    numactl -C 0-7 "${PERCONA_INSTALL}/bin/mysqld" \
      --defaults-file=/etc/my.cnf &
    MYSQLD_PID=$!

    for ((i=1; i<=120; i++)); do
      if "${PERCONA_INSTALL}/bin/mysqladmin" \
        --socket=/data/mysql/run/mysqld.sock \
        --user=root --password="${TEMP_PASSWORD}" ping >/dev/null 2>&1; then
        READY=1
        break
      fi
      if ! kill -0 "${MYSQLD_PID}" >/dev/null 2>&1; then
        break
      fi
      sleep 1
    done

    if [ "${READY:-0}" -ne 1 ]; then
      tail -n 40 /data/mysql/log/mysqld.err
      exit 1
    fi
    printf 'mysqld已就绪。\n'
    ```

    预期输出`mysqld已就绪`。若启动失败，请根据命令打印的错误日志处理后再继续。

4. 修改本地root密码，创建仅允许从`127.0.0.1`连接的root账号，并创建Sysbench测试库。

    ```bash
    "${PERCONA_INSTALL}/bin/mysql" \
      --socket=/data/mysql/run/mysqld.sock \
      --user=root --password="${TEMP_PASSWORD}" \
      --connect-expired-password <<'SQL'
    ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
    CREATE USER 'root'@'127.0.0.1' IDENTIFIED BY '123456';
    GRANT ALL PRIVILEGES ON *.* TO 'root'@'127.0.0.1';
    CREATE DATABASE sbtest;
    FLUSH PRIVILEGES;
    SQL

    unset TEMP_PASSWORD READY
    "${PERCONA_INSTALL}/bin/mysqladmin" \
      --host=127.0.0.1 --port=3306 \
      --user=root --password="${MYSQL_PASSWORD}" ping
    ```

    预期输出`mysqld is alive`。本示例不创建`root@'%'`，避免向其他主机开放root远程访问。

5. 将Sysbench绑定到CPU 8-15，准备20张、每张100万行的测试表。

    ```bash
    numactl -C 8-15 sysbench \
      --db-driver=mysql \
      --mysql-host=127.0.0.1 \
      --mysql-port=3306 \
      --mysql-user=root \
      --mysql-password="${MYSQL_PASSWORD}" \
      --mysql-db=sbtest \
      --table_size=1000000 \
      --tables=20 \
      --threads=96 \
      oltp_read_write prepare
    ```

    `table_size`指定每张表的行数，`tables`指定表数量，`threads`指定准备数据时的并发线程数。预期每张表均完成数据插入，命令以状态码0结束。

6. 正常停止数据库并等待进程退出，然后备份完整数据目录。备份根目录必须直接包含`data`、`log`、`run`和`tmp`，不能再额外嵌套一层`mysql`目录。

    ```bash
    "${PERCONA_INSTALL}/bin/mysqladmin" \
      --socket=/data/mysql/run/mysqld.sock \
      --user=root --password="${MYSQL_PASSWORD}" shutdown
    wait "${MYSQLD_PID}"

    mkdir -p /data/mysql_sysbench_20x1000000
    cp -a /data/mysql/. /data/mysql_sysbench_20x1000000/
    for subdir in data log run tmp; do
      test -d "/data/mysql_sysbench_20x1000000/${subdir}"
    done
    du -sh /data/mysql_sysbench_20x1000000
    ```

    预期四个目录检查均通过，备份目录占用空间大于0。

#### 2. 测量原始版本性能基线

1. 从备份恢复一次数据，清理页缓存，再按与A-FOT运行脚本相同的CPU集合启动`mysqld`。

    ```bash
    rm -rf /data/mysql
    mkdir -p /data/mysql
    cp -a /data/mysql_sysbench_20x1000000/. /data/mysql/
    sync
    echo 3 > /proc/sys/vm/drop_caches

    numactl -C 0-7 "${PERCONA_INSTALL}/bin/mysqld" \
      --defaults-file=/etc/my.cnf &
    MYSQLD_PID=$!

    for ((i=1; i<=120; i++)); do
      if "${PERCONA_INSTALL}/bin/mysqladmin" \
        --host=127.0.0.1 --port=3306 \
        --user=root --password="${MYSQL_PASSWORD}" ping >/dev/null 2>&1; then
        READY=1
        break
      fi
      if ! kill -0 "${MYSQLD_PID}" >/dev/null 2>&1; then
        break
      fi
      sleep 1
    done

    if [ "${READY:-0}" -ne 1 ]; then
      tail -n 40 /data/mysql/log/mysqld.err
      exit 1
    fi
    unset READY
    ```

2. 将Sysbench绑定到CPU 8-15，使用96个线程执行180秒只读压测，并保存完整结果。

    ```bash
    numactl -C 8-15 sysbench \
      --db-driver=mysql \
      --mysql-host=127.0.0.1 \
      --mysql-port=3306 \
      --mysql-user=root \
      --mysql-password="${MYSQL_PASSWORD}" \
      --mysql-db=sbtest \
      --table_size=1000000 \
      --tables=20 \
      --time=180 \
      --threads=96 \
      --report-interval=1 \
      oltp_read_only run | tee /home/mysql_test/baseline-sysbench.txt
    ```

    输出末尾的`transactions`行包含总事务数和平均TPS。提取基线TPS供后续计算。

    ```bash
    BASELINE_TPS=$(awk '/transactions:/{value=$(NF-2); gsub(/[()]/, "", value); print value; exit}' \
      /home/mysql_test/baseline-sysbench.txt)
    printf '原始版本基线TPS：%s\n' "${BASELINE_TPS}"
    ```

    预期输出一个大于0的数值，实际结果取决于硬件和系统负载。

3. 正常停止数据库，避免残留实例影响A-FOT采样。

    ```bash
    "${PERCONA_INSTALL}/bin/mysqladmin" \
      --socket=/data/mysql/run/mysqld.sock \
      --user=root --password="${MYSQL_PASSWORD}" shutdown
    wait "${MYSQLD_PID}"
    ```

#### 3. 执行AutoCFGO优化

1. 复制A-FOT运行脚本，仅修改安装目录。脚本会依次恢复基线数据、启动`mysqld`、等待就绪、执行多组Sysbench负载，并在退出时停止数据库。

    ```bash
    cp /home/mysql_test/A-FOT/demo/mysql_scripts/run.sh \
      /home/mysql_test/A-FOT/percona-scripts/run-percona.sh
    sed -i 's#^mysql_install_path=.*#mysql_install_path=/home/mysql_test/percona-install#' \
      /home/mysql_test/A-FOT/percona-scripts/run-percona.sh
    chmod 750 /home/mysql_test/A-FOT/percona-scripts/run-percona.sh

    grep -nE '^(mysql_install_path|mysql_data_root|mysql_baseline_root|mysql_password)=' \
      /home/mysql_test/A-FOT/percona-scripts/run-percona.sh
    ```

    预期`mysql_install_path`为本文安装目录，两个数据根目录分别为`/data/mysql`和`/data/mysql_sysbench_20x1000000`。密码行保持`mysql_password=${MYSQL_PASSWORD:?...}`形式，不要改为带默认密码的写法；前面导出的`MYSQL_PASSWORD`会被A-FOT子进程继承。

    脚本只提供有限的环境变量覆盖：`MYSQLD_BIN`、`MYSQL_PASSWORD`、`MYSQL_READY_TIMEOUT`以及`SYSBENCH_TABLE_SIZE`、`SYSBENCH_TABLES`、`SYSBENCH_TIME_*`、`SYSBENCH_THREADS_*`。数据目录和配置文件路径都是硬编码的：`mysql_data_root=/data/mysql`、`mysql_baseline_root=/data/mysql_sysbench_20x1000000`，以及第184行`require_file /etc/my.cnf`和第208行`--defaults-file=/etc/my.cnf`。因此数据库配置必须放在`/etc/my.cnf`，数据目录必须用`/data/mysql`；如需改到其他路径，必须直接修改脚本中对应的这几处。

2. 创建完整的AutoCFGO最小配置。

    ```bash
    cat > /home/mysql_test/A-FOT/percona-cfgo.ini <<'EOF'
    opt_mode=AutoCFGO
    work_path=/home/mysql_test/afot-work
    run_script=/home/mysql_test/A-FOT/percona-scripts/run-percona.sh
    compiler=gcc
    compiler_path=/home/mysql_test/gcc-12.3.1-2025.06-aarch64-linux
    application_name=mysqld
    bin_file=/home/mysql_test/percona-install/bin/mysqld
    stable_root=/home/mysql_test/
    cleanup_backup_dirs=
    start_substage=
    build_script=/home/mysql_test/A-FOT/percona-scripts/build-percona.sh
    max_waiting_time=1200
    perf_time=0
    check_success=1
    build_mode=Wrapper
    EOF
    ```

    关键参数说明如下。

    | 参数 | 作用 |
    | --- | --- |
    | `opt_mode=AutoCFGO` | 执行CFGO-PGO、上下文敏感PGO和BOLT组成的完整流程。 |
    | `application_name=mysqld` | 指定采样时的真实目标进程名。 |
    | `stable_root` | 指定源码和构建路径的稳定公共前缀，用于profile路径归一化。 |
    | `perf_time=0` | 不提前截断采样，持续运行至目标进程退出。 |
    | `check_success=1` | 检查构建过程是否实际使用预期的优化参数。 |
    | `build_mode=Wrapper` | 通过编译器Wrapper注入各阶段编译选项。 |

3. 启动优化。A-FOT会多次重新构建并运行`mysqld`，请保持当前Shell和`MYSQL_PASSWORD`环境变量不变。

    ```bash
    cd /home/mysql_test/A-FOT
    /bin/bash ./a-fot \
      --config_file /home/mysql_test/A-FOT/percona-cfgo.ini \
      2>&1 | tee /home/mysql_test/afot-console.log
    ```

4. 定位本次运行目录并检查总结、日志和最终二进制。

    ```bash
    AFOT_RUN_DIR=$(find /home/mysql_test/afot-work \
      -mindepth 1 -maxdepth 1 -type d -name '20*' \
      -printf '%T@ %p\n' | sort -nr | head -n 1 | cut -d' ' -f2-)
    printf 'A-FOT运行目录：%s\n' "${AFOT_RUN_DIR}"
    cat "${AFOT_RUN_DIR}/run-summary.txt"

    test -s "${PERCONA_INSTALL}/bin/mysqld"
    test -s "${PERCONA_INSTALL}/bin/mysqld.orig"
    test -s "${PERCONA_INSTALL}/bin/mysqld.inst.bolt"
    "${PERCONA_INSTALL}/bin/mysqld" --version
    ```

    预期`run-summary.txt`中的`结果`为`成功`，并包含`09-bolt-optimize`阶段的成功记录。最终优化二进制覆盖`mysqld`，`mysqld.orig`保留BOLT优化前版本，`mysqld.inst.bolt`保留BOLT插桩版本。若结果为`失败`，请按总结中的失败阶段查看`opt.log`和该阶段日志，修复后重新执行；不要盲目使用未完成的二进制做性能对比。

#### 4. 验证优化结果并计算TPS变化

1. 确认A-FOT运行脚本已停止数据库，再从同一备份恢复数据、清理页缓存并启动最终优化版本。

    ```bash
    if pgrep -x mysqld >/dev/null 2>&1; then
      echo '仍存在mysqld进程，请先检查A-FOT日志并正常停止实例。'
      exit 1
    fi

    rm -rf /data/mysql
    mkdir -p /data/mysql
    cp -a /data/mysql_sysbench_20x1000000/. /data/mysql/
    sync
    echo 3 > /proc/sys/vm/drop_caches

    numactl -C 0-7 "${PERCONA_INSTALL}/bin/mysqld" \
      --defaults-file=/etc/my.cnf &
    MYSQLD_PID=$!

    for ((i=1; i<=120; i++)); do
      if "${PERCONA_INSTALL}/bin/mysqladmin" \
        --host=127.0.0.1 --port=3306 \
        --user=root --password="${MYSQL_PASSWORD}" ping >/dev/null 2>&1; then
        READY=1
        break
      fi
      if ! kill -0 "${MYSQLD_PID}" >/dev/null 2>&1; then
        break
      fi
      sleep 1
    done

    if [ "${READY:-0}" -ne 1 ]; then
      tail -n 40 /data/mysql/log/mysqld.err
      exit 1
    fi
    unset READY
    ```

2. 使用与基线完全相同的数据库、表规模、线程数、时长、绑核和报表间隔执行只读压测。

    ```bash
    numactl -C 8-15 sysbench \
      --db-driver=mysql \
      --mysql-host=127.0.0.1 \
      --mysql-port=3306 \
      --mysql-user=root \
      --mysql-password="${MYSQL_PASSWORD}" \
      --mysql-db=sbtest \
      --table_size=1000000 \
      --tables=20 \
      --time=180 \
      --threads=96 \
      --report-interval=1 \
      oltp_read_only run | tee /home/mysql_test/optimized-sysbench.txt
    ```

3. 提取优化后TPS并计算相对基线的变化百分比。

    ```bash
    OPTIMIZED_TPS=$(awk '/transactions:/{value=$(NF-2); gsub(/[()]/, "", value); print value; exit}' \
      /home/mysql_test/optimized-sysbench.txt)

    awk -v baseline="${BASELINE_TPS}" -v optimized="${OPTIMIZED_TPS}" 'BEGIN {
      if (baseline <= 0 || optimized <= 0) {
        print "无法计算：基线或优化后TPS无效。"
        exit 1
      }
      printf "原始版本TPS：%.2f\n", baseline
      printf "优化版本TPS：%.2f\n", optimized
      printf "TPS变化：%.2f%%\n", (optimized - baseline) / baseline * 100
    }'
    ```

    `TPS变化`为正表示本次测试性能提升，为负表示本次测试性能下降。AutoCFGO的效果与采样负载和实际负载的一致性、硬件环境及系统噪声有关，不能保证必然提升；单次结果仅用于走通流程，正式评估应在相同条件下重复多轮并观察稳定性。

4. 正常停止最终测试实例。

    ```bash
    "${PERCONA_INSTALL}/bin/mysqladmin" \
      --socket=/data/mysql/run/mysqld.sock \
      --user=root --password="${MYSQL_PASSWORD}" shutdown
    wait "${MYSQLD_PID}"
    ```

## 更多功能

- A-FOT除AutoCFGO外，还提供AutoFDO、AutoBOLT、AutoPGO等模式，并可通过`start_substage`从指定AutoCFGO子阶段继续执行。配置项和脚本说明请参考[A-FOT项目仓库](https://gitcode.com/openeuler/A-FOT)。本文操作对应提交`d8e6a75abcf159c156baa88959f6f69f489cc1e8`，使用其他版本时需重新核对配置字段和脚本行为。
- 运行脚本中的负载应尽量覆盖实际生产行为。Sysbench支持只读、读写和只写等模型，更多用法请参考[Sysbench项目文档](https://github.com/akopytov/sysbench)。
- Percona Server的完整配置、运维和安全说明请参考[Percona Server 8.0官方文档](https://docs.percona.com/percona-server/8.0/)。本文的最小配置仅用于功能验证，不应直接作为生产配置。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-11 | 按快速入门模板重构文档；修正临时密码读取、服务就绪检查、备份目录结构和`MYSQL_PASSWORD`传递方式；补全AutoCFGO配置、最终二进制检查及相同条件下的性能对比步骤。 |
| 02 | 2026-12-17 | 在openEuler 22.03 LTS-SP4 aarch64环境按本文完整实测后修订：调整「安装依赖和Sysbench」到「获取软件包」之前（干净系统无`git`/`wget`/`unzip`）；最小my.cnf补`max_connections`与`max_prepared_stmt_count`，避免AutoCFGO在`02-run-raw`因512线程`oltp_write_only`采样中断；Percona克隆改用`http.version=HTTP/1.1`并补充重试说明；端口检查改用`netstat`；补充`mariadb-devel`与`mysql-devel`二选一说明及`run.sh`硬编码路径说明。 |
