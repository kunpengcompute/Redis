# Redis CRC16 PMULL Optimization Feature Guide

<!-- md-trans-meta sourceCommit=86e467f558eb92e238da2c013df42e1640939e2a translatedAt=2026-11-19T07:48:24.160Z pushedAt=2026-11-24T06:22:44.788Z nl=2 -->

This document describes the Redis 7.0.15 CRC16/XMODEM PMULL optimization feature. The feature utilizes PMULL carry-less multiplication and NEON vector operations to process data in batches and selects the computation path by input length. This document is intended for users who enable this feature and perform performance verification on new Kunpeng 920 processor models running openEuler 22.03 LTS SP4.

## Feature Description

### Overview

This document introduces the principles, environment requirements, installation and integration, and verification methods of Redis 7.0.15 CRC16 PMULL optimization. CRC16 is a type of cyclic redundancy check (CRC) algorithm that outputs a 16-bit checksum. XMODEM is the CRC16 parameter scheme adopted by Redis. PMULL is a carry-less multiplication instruction used to accelerate the polynomial operation of this algorithm. This feature maintains the computation result of CRC16/XMODEM unchanged and only optimizes its computation implementation. The original CRC16 implementation updates the state byte by byte through a lookup table, which has serial dependencies. This optimization utilizes PMULL carry-less multiplication and NEON vector operations to process data, and selects the short input, PMULL, eight-way NEON, or SVE computation path based on the input length and runtime instruction set capability. When the optimization conditions are not met, the scalar implementation is used.

### Principles

The original CRC16 algorithm performs computation byte by byte using a lookup table. Each byte processed must wait for the computation result of the previous byte. When the input data is long, this serial processing method limits computation efficiency. The PMULL optimization utilizes the polynomial operation characteristics of CRC16 to process data in batches through carry-less multiplication and XOR operations, reducing the dependency caused by byte-by-byte updates.

When the runtime instruction set conditions are met, the optimization implementation dispatches the computation path by input length. The following shows the paths when Redis calls the CRC16 entry with an initial checksum of 0.

**Table 1 Input length and computation path**

| Input Length | Computation Path |
| --- | --- |
| < 8B | Scalar lookup table implementation. |
| 8B to 15B | Short-input polynomial computation implementation. |
| 16B to 127B | Short-input assembly implementation, where 16B and 64B use dedicated fast paths. |
| 128B to 4095B | PMULL implementation. |
| 4096B to 16383B | Eight-way NEON implementation. |
| ≥ 16384B | When the SVE runtime condition is met, the SVE implementation is preferred; otherwise, the eight-way NEON implementation is used. |

The PMULL capability is checked at runtime. When the SHA3 build is enabled, the SHA3 capability is also required. If any required capability is unavailable, the implementation falls back to the scalar implementation. The SVE path also requires SVE, SVE2, and SVEPMULL capabilities. The assembly entry falls back to the NEON implementation when the vector length is not 256 bits. All paths maintain consistent CRC16/XMODEM computation results.

## Verified Environments

This guide is based on the following environment. Before deployment, confirm that the hardware configuration and software version of the target environment satisfy the corresponding requirements.

**Table 2 Hardware requirements**

| Item | Description |
| --- | --- |
| CPU | New Kunpeng 920 processor model; Linux AArch64 little-endian environment. The basic optimization of the default build requires PMULL and SHA3. The SVE path additionally requires SVE, SVE2, and SVEPMULL capabilities and a 256-bit vector length. |

Before deployment, execute `lscpu` on the target host machine, verify that the architecture is `aarch64`, and check the `pmull`, `sha3`, and required SVE capabilities in the instruction set flags. Do not determine whether the instruction set requirements are met based only on the processor series name. The current integration patch checks the basic optimization and the SVE path separately: when the PMULL or SHA3 capability required by the default build is missing, the implementation falls back to the scalar implementation; when the SVE condition is missing, the SVE path is not selected, but the eligible PMULL/NEON paths are not affected. A successful build or startup does not mean that the optimized path is used. Do not use results from a scalar fallback test as the optimization performance conclusion.

<a id="os-and-software-requirements"></a>

**Table 3 OS and software requirements**

| Item | Version or Purpose | How to Obtain |
| --- | --- | --- |
| OS | openEuler 22.03 LTS SP4 | [openEuler 22.03 LTS SP4 download page](https://www.openeuler.org/en/download/archive/detail/?version=openEuler%252022.03%2520LTS%2520SP4) |
| Redis | 7.0.15 | [Redis 7.0.15 source code package download](https://download.redis.io/releases/redis-7.0.15.tar.gz) |
| Redis integration patch | `0001-crc16-adapt.patch` | [Redis 7.0.15 CRC16 integration patch download](https://gitcode.com/boostkit/Redis/blob/master/src/Redis-7.0.15/feature-patches/0001-crc16-adapt.patch) |

## Feature Installation and Usage

The following commands are all executed on the host machine of the target server using Bash. Installing software packages requires the `root` permission. Use the same user for source code download, build, and subsequent tests. `$HOME` indicates the home directory of this user. Before performing operations, confirm that `$HOME/redis_baseline` and `$HOME/redis_opt` do not exist to avoid overwriting existing files.

1. Install the basic compilation tools and related dependencies.

   ```bash
   yum -y install wget make gcc patch
   ```

2. Download the Redis 7.0.15 source code and extract it to the `$HOME` directory.

   ```bash
   cd $HOME
   wget https://download.redis.io/releases/redis-7.0.15.tar.gz
   tar -xzf redis-7.0.15.tar.gz
   mv redis-7.0.15 redis_baseline
   cp -a redis_baseline redis_opt
   ```

3. Obtain the Redis CRC16 PMULL patch and upload the patch file to the `$HOME/redis_opt` directory of the target server.
   For the download address, see [Table 3](#os-and-software-requirements).

4. Build the baseline version and the optimized version of Redis.

   First build the unmodified baseline version in `redis_baseline`, and then apply the patch in `redis_opt` and build the optimized version.

   The integration patch sets `CRC16_PMULL=yes`, `CRC16_SHA3=yes`, and `CRC16_SVE=yes` by default. The compilation toolchain must be able to assemble the enabled instructions. By default, the basic optimization requires PMULL and SHA3 at runtime, while SVE is dispatched according to the conditions described earlier. If the target only satisfies the PMULL/NEON condition but does not have SHA3 or SVE, first execute `make distclean` in the optimization directory, and then use `make -j CRC16_SHA3=no CRC16_SVE=no` for rebuild. After modifying the build switches, you must clean up the old outputs. This degraded build uses different code paths from the default build, and its performance must be verified separately. No additional Redis runtime configuration option is required.

   ```bash
   cd $HOME/redis_baseline
   make -j

   cd $HOME/redis_opt
   patch -p1 < 0001-crc16-adapt.patch
   make -j
   ```

   The two directories retain the baseline and optimized build outputs, respectively. If the integration patch needs to be reverted, first stop the optimized instance, and then execute the following commands on the host machine. After reverting the patch, you must clean the build outputs and perform a rebuild. The old optimized binary cannot be used.

   ```bash
   cd $HOME/redis_opt
   patch -R -p1 < 0001-crc16-adapt.patch
   make distclean
   make -j
   ```

## Feature Verification

### Preparing the Test Container

   First install and start Docker on the host machine, and ensure that the current user has permission to run Docker commands. The following example assumes that a local AArch64 image named `openeuler-22.03-lts-sp4` has been prepared. The container must include Bash, `taskset` (provided by util-linux), and the dynamic libraries required to run the Redis binary built on the host machine. The image name is a local example and is not an official image that can be pulled directly.

   If the environment is delivered through an offline image package, first execute `docker load -i /<actual_path>/<image-package>.tar`, then use `docker image ls` to confirm the imported image name and tag, and replace the example image name in the following `docker run` command. The image package path must be replaced with the actual file path. Create the container only after the import succeeds. `docker run` completes both container creation and startup.

   CPU 10 and NUMA node 0 are only examples. First use `lscpu` to verify the available CPUs on the host machine and their NUMA nodes, and replace the numbers in `--cpuset-cpus`, `--cpuset-mems`, and the subsequent `taskset -c` accordingly.

   The container uses the host network, so the host machine test command can access `127.0.0.1:6379` bound in the container. First confirm that this port is not occupied by other services. The following commands for using a privileged container, disabling Redis protected mode, and resetting the cluster are only for the isolated test environment and must not be executed on production instances or against existing service data.

   Use two terminals: terminal A enters the container to execute server-side commands; terminal B remains on the host machine to execute key generation and performance test commands.

   ```bash
   # Execute the commands on the host machine to mount the source code directory to a fixed container path.
   docker run --cpus=1 --cpuset-cpus=10 --cpuset-mems=0 --network host --privileged=true -itd --name redis-docker-1c1t \
       -v "$HOME/redis_baseline:/work/redis_baseline" \
       -v "$HOME/redis_opt:/work/redis_opt" \
       openeuler-22.03-lts-sp4 /bin/bash
   docker exec -it redis-docker-1c1t /bin/bash
   ```

### Testing the Baseline Version

   First test the baseline version, and then test the optimized version. Both tests use the same CPU binding, number of clients, number of requests, and key. Starting Redis does not mean that the optimization path has been enabled. First confirm that the target processor satisfies the aforementioned runtime instruction set conditions; otherwise, the implementation may fall back to the scalar implementation.

1. On terminal A (in the container), start the baseline Redis in cluster mode.

   ```bash
   cd /work/redis_baseline
   # CPU 10 is an example. Replace it with the actual bound CPU core number.
   taskset -c 10 ./src/redis-server \
         --bind 127.0.0.1 \
         --protected-mode no \
         --daemonize yes \
         --save "" \
         --appendonly no \
         --cluster-enabled yes \
         --cluster-config-file nodes.conf

   ./src/redis-cli cluster reset
   ./src/redis-cli cluster addslots {0..16383}
   ./src/redis-cli cluster slots
   ```

   `cluster reset` and `cluster addslots` are expected to return `OK`, and `cluster slots` should display the slot range of 0 to 16383. If connection failure or slot allocation error occurs, first check the service status and existing cluster configuration, and do not continue stress testing.

2. On terminal B (on the host machine), generate a 64-byte test key.

   In this example, no value is written to Redis for this key. The GET requests are used to benchmark the throughput of cache misses in cluster mode, including the key's hash-slot computation. This is not intended to represent a real service cache-hit scenario. The 64-byte key exercises the short-input fast path described earlier and does not cover all input-length computation paths.

   ```bash
   cd $HOME
   mkdir -p keys
   head -c 64 /dev/zero | tr '\0' 'k' > "keys/key_64.bin"
   ```

3. On terminal B (on the host machine), execute the test commands.

   ```bash
   cd $HOME/redis_baseline
   ./src/redis-benchmark \
         -h 127.0.0.1 \
         -p 6379 \
         -c 200 \
         -n 1000000000 \
         -P 16 \
         -x GET \
         < "$HOME/keys/key_64.bin"
   ```

### Testing the Optimized Version

1. After confirming that the baseline test is complete, on terminal A (in the container), stop the baseline Redis service and start the optimized version.

   ```bash
   cd /work/redis_baseline
   ./src/redis-cli shutdown
   cd /work/redis_opt
   taskset -c 10 ./src/redis-server \
         --bind 127.0.0.1 \
         --protected-mode no \
         --daemonize yes \
         --save "" \
         --appendonly no \
         --cluster-enabled yes \
         --cluster-config-file nodes.conf

   ./src/redis-cli cluster reset
   ./src/redis-cli cluster addslots {0..16383}
   ./src/redis-cli cluster slots
   ```

   `cluster reset` and `cluster addslots` are expected to return `OK`, and `cluster slots` should display the slot range of 0 to 16383. If connection failure or slot allocation error occurs, first check the service status and existing cluster configuration, and do not continue stress testing.

2. After the service starts and the slot allocation is complete, on terminal B (on the host machine), execute the test commands and reuse the 64-byte key generated in the baseline test.

   ```bash
   cd $HOME/redis_opt
   ./src/redis-benchmark \
         -h 127.0.0.1 \
         -p 6379 \
         -c 200 \
         -n 1000000000 \
         -P 16 \
         -x GET \
         < "$HOME/keys/key_64.bin"
   ```

### Result Comparison Description

   Confirm that both tests have completed the specified number of requests and that no connection errors or errors such as `CLUSTERDOWN` occur. Record the GET throughput (requests per second, or RPS) output by redis-benchmark, and average the results over the same number of repetitions for both versions.

   The percentage improvement is calculated as (Average throughput of the optimized version – Average throughput of the baseline version)/Average throughput of the baseline version × 100%. Ensure that both tests use the same CPU binding, number of clients, number of requests, and key.

   Under the test environment and load conditions, after the Redis CRC16 PMULL optimization is enabled, the GET operation performance improves by more than 3% on average.

## Security Check and Hardening

Address space layout randomization (ASLR) randomizes the address layout of memory regions such as the heap, stack, and shared libraries, making it more difficult for attackers to predict target addresses and reducing the risk of memory vulnerabilities being exploited. However, it cannot eliminate buffer overflow vulnerabilities.

Execute the following commands on the host machine with the `root` permission to enable ASLR and query the configuration. The expected output is `2`, indicating that full randomization is enabled for supported memory regions. This setting may become invalid after a restart. For persistent configuration, follow the system hardening specifications of the target environment.

```bash
echo 2 > /proc/sys/kernel/randomize_va_space
cat /proc/sys/kernel/randomize_va_space
```

![ASLR security check](figures/en-us_image_0000002504021297.png)

## Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. |
