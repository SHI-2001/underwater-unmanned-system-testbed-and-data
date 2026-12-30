# Underwater Unmanned Systems Testbed and Experimental Data


### 1.水下无人系统实验室平台基础

- [1.1 实验室简介](docs/01-01-laboratory-overview.md)
  - [1.1.1科研基础](docs/01-01-laboratory-overview.md#section-1-1-1)
  - [1.1.2赛事组织](docs/01-01-laboratory-overview.md#section-1-1-2)
  - [1.1.3海洋垂域数据平台](docs/01-01-laboratory-overview.md#section-1-1-3)
  - [1.1.4代表性工程应用](docs/01-01-laboratory-overview.md#section-1-1-4)
- [1.2 水下无人系统实验环境](docs/01-02-experimental-environment.md)
  - [1.2.1 室内实验环境](docs/01-02-experimental-environment.md#section-1-2-1)
  - [1.2.2 近海实验环境](docs/01-02-experimental-environment.md#section-1-2-2)
  - [1.2.3 计算资源](docs/01-02-experimental-environment.md#section-1-2-3)
- [1.3 实验装备](docs/01-03-experimental-equipment.md)
  - [1.3.1 空—水—潜无人装备](docs/01-03-experimental-equipment.md#section-1-3-1)
  - [1.3.2 数据采集装备](docs/01-03-experimental-equipment.md#section-1-3-2)
  - [1.3.3 水下无线光通信模块](docs/01-03-experimental-equipment.md#section-1-3-3)
  - [1.3.4 水下感知、导航与器件制备](docs/01-03-experimental-equipment.md#section-1-3-4)
- [1.4 技术支撑](docs/01-04-technical-support.md)
- [1.5 海洋信息数据共享与迭代平台](docs/01-05-data-sharing-platform.md)
  - [1.5.1 真实场景与数字孪生](docs/01-05-data-sharing-platform.md#section-1-5-1)
  - [1.5.2 现有垂域数据集](docs/01-05-data-sharing-platform.md#section-1-5-2)

### 2. 数据采集说明

- [2.1 数据采集目标](docs/02-01-data-collection-objectives.md)
- [2.2 采集设备与配置](docs/02-02-equipment-configuration.md)
- [2.3 采集场景与工况设置](docs/02-03-scenarios-and-conditions.md)
- [2.4 数据采集过程](docs/02-04-data-collection-process.md)
  - [2.4.1 设备联调与试采集](docs/02-04-data-collection-process.md#section-2-4-1)
  - [2.4.2 正式采集与现场记录](docs/02-04-data-collection-process.md#section-2-4-2)
  - [2.4.3 数据导出、核验与补采](docs/02-04-data-collection-process.md#section-2-4-3)
- [2.5 数据质量检查与归档](docs/02-05-data-quality-and-archiving.md)

### 3.实测数据集

- [3.1 数据集概述](docs/03-01-dataset-overview.md)
- [3.2 AUV 运行状态数据](docs/03-02-auv-operational-status.md)
- [3.3 水体环境参数数据](docs/03-03-underwater-environment.md)
- [3.4 节点光通信性能数据](docs/03-04-node-optical-communication.md)
- [3.5 多源数据关联与组织方式](docs/03-05-multisource-data-organization.md)

## 1. Repository Overview

This repository stores and presents a subset of experimental data from research on underwater unmanned systems, covering underwater robot motion states, aquatic environmental parameters, and underwater wireless optical communication performance. These data provide a reference for underwater unmanned system modeling, communication network performance analysis, and research on multi-robot cooperative operations.

The research is supported by the existing facilities of the Underwater Unmanned Systems Laboratory, including autonomous underwater vehicles (AUVs), underwater wireless optical communication equipment, aquatic environmental monitoring instruments, and multisensor perception systems. The research focuses on underwater wireless optical communication, communication network topology optimization, and cooperative operations of multiple AUVs under different aquatic environmental conditions.

This repository provides only a subset of the research data and does not include all experimental sessions. The data presented herein are primarily intended to illustrate the composition, recording formats, parameter characteristics, and variations of different data types under various environmental conditions.

## 2. Dataset Contents

The data files provided in this repository are primarily stored in CSV format and organized by data category and date. The datasets cover various aquatic environments, including indoor pools, lakes, and coastal waters, and account for factors such as weather conditions, daytime and nighttime illumination, sampling depth, communication distance, and robot motion states.

The available datasets are divided into the following three categories.

### 2.1 AUV Operational Status Data

AUV operational status data describe the motion states, spatial orientations, and energy consumption characteristics of underwater robots under different environmental conditions and at various stages of task execution.

The main data fields include:

- Weather conditions, sampling time, and experimental scenario;
- Navigation depth, heading angle, pitch angle, and roll angle;
- Navigation speed;
- Remaining battery charge, supply voltage, and operating current.

Analysis of consecutive sampling records provides insights into the motion characteristics, attitude variations, and power supply conditions of underwater robots. These data also provide a reference for robot motion modeling, motion parameter configuration, and the analysis of multi-AUV cooperative behavior.

### 2.2 Underwater Environmental Data

Underwater environmental data characterize aquatic environmental conditions across different water bodies, sampling periods, sampling locations, and sampling depths, reflecting the spatiotemporal variations in underwater environmental and optical conditions.

The main data fields include:

- Weather conditions, sampling periods, and experimental scenarios;
- Daytime and nighttime conditions, sampling locations, and sampling depths;
- Underwater ambient illuminance and background optical power;
- Turbidity, chlorophyll concentration, and suspended solids concentration;
- Water temperature.

These data can be used to analyze the optical properties of water, background light interference, and variations in environmental parameters across different aquatic environments. They also provide a reference for underwater wireless optical channel modeling, environmental parameter configuration, and communication link performance evaluation.

### 2.3 Node Optical Communication Performance Data

Node optical communication performance data describe the operational status and data transmission performance of underwater wireless optical communication links under different aquatic environments, communication distances, and illumination conditions.

The main data fields include:

- Weather conditions, sampling time, and experimental scenario;
- Communication distance between nodes;
- Packet loss rate;
- Signal-to-noise ratio;
- Communication delay;
- Throughput;
- Bit error rate;
- Communication energy consumption.

These data can be used to analyze the effects of communication distance, aquatic environmental conditions, and external disturbances on communication link reliability, data transmission efficiency, and communication energy consumption. They also provide a reference for underwater wireless optical network modeling, network topology optimization, and multi-AUV cooperative decision-making under communication constraints.

## 3. Data Access and Usage Restrictions

The data files and related materials provided in this repository are intended solely for viewing and reference purposes. All intellectual property rights associated with the data and research outcomes remain with their respective rights holders.

Without prior written permission from the rights holders, no individual or organization may:

- Download, copy, reproduce, republish, or disseminate the data without authorization;
- Modify, reannotate, reorganize, or publish the datasets without authorization;
- Use the data for other research projects, academic publications, or intellectual property applications;
- Use the data for artificial intelligence model training, algorithm development, or commercial product development;
- Share, transfer, or redistribute the data through third-party platforms;
- Use the data for any other unauthorized purposes.

The presentation of selected data in this repository does not constitute the public release of the complete dataset, nor does it grant any form of open data license or other authorization for use.

**All rights reserved.**

