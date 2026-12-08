# Release Notes

<!-- md-trans-meta sourceCommit=ff4c42d171571bce5adc31efc593c1f5bf1c6633 translatedAt=2026-11-19T07:46:28.661Z pushedAt=2026-11-24T07:47:20.576Z nl=2 -->

## 26.3.0

### Change History

| Version | Date | Description |
| ---- | ---------- | ------------------------ |
| 01 | 2026-12-30 | Continuously optimized the Redis network asynchronization feature and newly added the Redis CRC16 PMULL optimization feature. |

### Version Mapping

#### Product Version Information

| Product Name      | Version     |
| --------- | -------- |
| Kunpeng BoostKit | 26.3.0 |

#### Software Version Mapping

| Feature Name | Software Type | Version |
| --- | --- | --- |
| Redis network asynchronization | OS | openEuler 22.03 LTS SP4 |
| Redis network asynchronization | Redis | Redis 6.0.20 and Redis 7.0.15 |
| Redis network asynchronization | Network asynchronization affinity kernel | kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm |
| Redis CRC16 PMULL optimization | OS | openEuler 22.03 LTS SP4 |
| Redis CRC16 PMULL optimization | Redis | Redis 7.0.15 |

#### Hardware Version Mapping

| Feature Name | Item | Requirement |
| ------------- | ------------- | ----------------------------------------- |
| Redis network asynchronization | Processor | New Kunpeng 920 processor model or Kunpeng 950 processor |
| Redis CRC16 PMULL optimization | Processor | New Kunpeng 920 processor model or Kunpeng 950 processor; AArch64 architecture with PMULL/NEON instruction support. When SHA3 build is enabled, SHA3 instruction support is also required. When the runtime instruction set conditions are not met, the implementation falls back to the scalar implementation, and optimization benefits are not guaranteed. |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

The Redis CRC16 PMULL optimization requires applying the integration patch and rebuilding Redis. At runtime, the computation path is selected automatically, and no additional configuration switch is required. Before deployment, you can run `lscpu` to check the processor architecture and instruction set flags, and confirm that `aarch64` and `pmull` are included; when SHA3 build is enabled, you also need to confirm `sha3`. A successful Redis startup does not necessarily mean that the optimization path has been entered. You should determine this based on the input length and runtime instruction set conditions, and compare the performance of the baseline version and the optimized version under the same configuration and load. Performance improvement is not the sole basis for determining that the computation path has taken effect.

### Release Notes

#### Change Description

##### Redis Network Asynchronization

The performance test steps are newly added for the zero-copy optimization in Redis large-packet scenarios. In a 2U8G container, after the zero-copy optimization is enabled in the large-packet scenario, the average performance of SET and GET operations improves by more than 5%.

##### Redis CRC16 PMULL Optimization

A Redis CRC16/XMODEM optimization implementation is newly added. It supports PMULL/NEON computation paths in the Linux AArch64 environment and selects an available optimization path or a scalar fallback path according to the runtime environment. In the 64-byte key, single-core container, and cluster-mode GET miss test scenarios described in the feature guide, the GET throughput after CRC16 optimization improves by more than 3% on average. This result is related to the hardware configuration and test load, and must be retested in the target environment.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

| Document | Description | Delivery Method |
| --- | --- | --- |
| *Redis Network Asynchronization Feature Guide* | This document provides the environment requirements and feature enablement guide for the Redis network asynchronization feature. | Open-source repository |
| *Redis CRC16 PMULL Optimization Feature Guide* | This document provides the principles, environment requirements, feature enablement, and performance verification guide for the Redis CRC16 PMULL optimization feature. | Open-source repository |

### Obtaining Documentation<a name="redis-release-notes-20261230-docs"></a>

Visit the [open-source repository](https://gitcode.com/boostkit/Redis/tree/master/docs) to view or download required documents.

## 26.2.RC1

### Change History

| Version | Release Date   | Description                                                                                                                                 |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2026-09-30 |- Redis floating-point type acceleration |
| 02   | 2026-09-30 |- Redis jemalloc memory library acceleration |

### Version Mapping

#### Product Version Information

| Product Name      | Product Version     |
| --------- | -------- |
| Kunpeng BoostKit | 26.2.RC1 |

#### Software Version Mapping

|Feature Name|Software Type|Version|
|--|--|--|
|Redis floating-point type acceleration|OS|openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3|
|Redis floating-point type acceleration|Redis|Redis 7.0.15|
|Redis floating-point type acceleration|memtier-benchmark|memtier-benchmark 2.1.4|
|Redis jemalloc memory library acceleration|OS|openEuler 22.03 LTS SP4 or openEuler 24.03 LTS SP3|
|Redis jemalloc memory library acceleration|Redis|Redis 7.0.15|
|Redis jemalloc memory library acceleration|memtier-benchmark|memtier-benchmark 2.1.4|

#### Hardware Version Mapping

| Feature          | Item          | Requirement                                      |
| ------------- | ------------- | ----------------------------------------- |
| Memory management optimization for performance improvement in Redis <code>rpush</code> scenarios     | Processor           | New Kunpeng 920 processor model or Kunpeng 950 processor                 |
| Floating-point printing performance improvement in Redis <code>zrange</code> scenarios | Processor           | New Kunpeng 920 processor model or Kunpeng 950 processor                   |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Memory Management Optimization for Performance Improvement in Redis rpush Scenarios

With jemalloc pointer-tag and tcache optimizations, `rpush` throughput has improved by 5% in a 2-core 2-thread (2C2T) container running a single Redis instance.

##### Floating-Point Printing Performance Improvement in Redis zrange Scenarios

Optimizations focusing on fpconv hotspots have boosted the performance of floating-point printing for `ZRANGE` in a single-instance NUMA-pinned physical environment.

#### Resolved Issues

None

#### Known Issues

None

## 26.1.RC1

### Change History

| Version| Date  | Description                                                                                                                                |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2026-06-30 |- Continuously optimized the Redis network asynchronization feature.|

### Version Mapping

#### Product Version Information

| Product Name     | Version    |
| --------- | -------- |
| Kunpeng BoostKit | 26.1.RC1 |

#### Software Version Mapping

|Feature|Software|Version|
|--|--|--|
|Redis network asynchronization|OS|openEuler 22.03 LTS SP4|
|Redis network asynchronization|Redis|Redis 6.0.20 or Redis 7.0.15|
|Redis network asynchronization|Network asynchronization affinity kernel|kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm|

#### Hardware Version Mapping

| Feature         | Item         | Requirement                                     |
| ------------- | ------------- | ----------------------------------------- |
| Redis network asynchronization      | Processor           | New Kunpeng 920 processor model or Kunpeng 950 processor                  |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Redis Network Asynchronization

The KrAIO poll scheduling mechanism is optimized to improve the local network interaction performance when the proxy and Redis are deployed on the same physical machine. In redis-benchmark stress tests against a local single instance of Redis 7.0.15 via the NIC IP address for SET and GET commands, a 5% performance improvement is achieved in the 2-core 2-thread (2C2T) scenario.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document|Description|Delivery Method|
|--|--|--|
|*Redis Network Asynchronization Feature Guide*|Describes the environment requirements and provides guidance on enabling the Redis network asynchronization feature.|Open-source repository|

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/Redis/tree/master/docs) to view or download required documents.

## 26.0.RC1

### Change History

| Version| Date  | Description                                                                                                                                |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2026-03-30 |Released the Redis sockmap optimization feature.|

### Version Mapping

#### Product Version Information

| Product Name     | Version    |
| --------- | -------- |
| Kunpeng BoostKit | 26.0.RC1 |

#### Software Version Mapping

|Feature|Software|Version|Kernel Version|
|--|--|--|--|
|Redis sockmap optimization|OS|openEuler 22.03 LTS SP4|kernel-5.10.0-216.0.0.115.oe2203sp4|
|Redis sockmap optimization|OS|openEuler 24.03 LTS SP3|kernel-6.6.0-132.0.0.111.oe2403sp3|

#### Hardware Version Mapping

| Feature         | Item         | Requirement                                     |
| ------------- | ------------- | ----------------------------------------- |
| Redis sockmap optimization      | Processor           | New Kunpeng 920 processor model or Kunpeng 950 processor                 |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Redis Sockmap Optimization

The Redis sockmap optimization feature is added. In the Redis localhost access scenario, sockmap can significantly reduce the network protocol stack overhead and improve the performance.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document|Description|Delivery Method|
|--|--|--|
|*Redis Sockmap Optimization Feature Guide*|Describes the environment requirements and provides guidance on enabling the Redis sockmap optimization feature.|Open-source repository|

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/Redis/tree/master/docs) to view or download required documents.

## 25.3.0

### Change History

| Version| Date  | Description                                                                                                                                |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2025-12-30 |- Continuously optimized the Redis network asynchronization feature.|

### Version Mapping

#### Product Version Information

| Product Name     | Version    |
| --------- | -------- |
| Kunpeng BoostKit | 25.3.0 |

#### Software Version Mapping

|Feature|Software|Version|
|--|--|--|
|Redis network asynchronization|OS|openEuler 22.03 LTS SP4|
|Redis network asynchronization|Network asynchronization affinity kernel|kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm|
|Redis network asynchronization|Redis|Redis 6.0.20 or Redis 7.0.15|

#### Hardware Version Mapping

| Feature         | Item         | Requirement                                     |
| ------------- | ------------- | ----------------------------------------- |
| Redis network asynchronization   | Processor           | New Kunpeng 920 processor model or Kunpeng 950 processor                  |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Redis Network Asynchronization

The quality of Redis network asynchronization is enhanced to ensure that all open-source test cases provided by Redis can pass. In addition, the iouring switch is added, which allows users to enable the network asynchronization feature as required.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

|Document|Description|Delivery Method|
|--|--|--|
|*Redis Network Asynchronization Feature Guide*|Describes the environment requirements and provides guidance on enabling the Redis network asynchronization feature.|Open-source repository|

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/Redis/tree/master/docs) to view or download required documents.
