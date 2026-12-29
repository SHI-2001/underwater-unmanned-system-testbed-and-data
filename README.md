# Underwater Unmanned Systems Testbed and Experimental Data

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

---

# 水下无人系统实验平台与实验数据

## 1. 仓库简介

本仓库主要用于存储和展示水下无人系统相关研究中的部分实验数据，涉及水下机器人运动状态、水体环境参数及水下无线光通信性能等内容，为水下无人系统建模、通信网络性能分析及多机器人协同作业研究提供数据参考。

相关研究依托水下无人系统实验室现有的自主水下机器人、水下无线光通信设备、水体环境监测仪器及多源感知装备，围绕不同水域环境下的水下无线光通信、通信网络拓扑优化、多自主水下机器人协同作业等方向开展。

本仓库仅提供相关研究数据的部分样本，未包含全部实验批次。所展示的数据主要用于说明不同类型数据的组成、记录形式、参数特征及其在不同环境条件下的变化情况。

## 2. 数据集内容

本仓库提供的数据文件主要采用 CSV 格式进行存储，按照数据类别及日期进行分类组织，涉及室内水池、湖泊及近海等不同水域场景，并考虑天气条件、昼夜光照、采样深度、通信距离及机器人运动状态等因素。

现有数据主要包括以下三类。

### 2.1 AUV 运行状态数据

AUV 运行状态数据主要用于描述水下机器人在不同环境条件及任务执行阶段的运动状态、空间姿态和能源使用情况。

主要数据字段包括：

- 天气条件、采样时间及实验场景；
- 航行深度、航向角、俯仰角及横滚角；
- 航行速度；
- 电池剩余电量、供电电压及工作电流。

通过分析连续采样记录，可了解水下机器人的运动特征、姿态变化及供电状态，并为机器人运动模型构建、运动参数设置及多 AUV 协同作业行为分析提供参考。

### 2.2 水体环境参数数据

水体环境参数数据主要用于描述不同水域、采样时段、采样位置及采样深度下的水体环境特征，反映水下自然环境及光学环境的时空变化情况。

主要数据字段包括：

- 天气条件、采样时段及实验场景；
- 昼夜条件、采样位置及采样深度；
- 水下环境照度、背景光功率；
- 浊度、叶绿素浓度及悬浮物浓度；
- 水体温度。

该类数据可用于分析不同水域环境下的水体光学特性、背景光干扰及环境参数变化情况，为水下无线光通信信道建模、环境参数设置及通信链路性能评价提供参考。

### 2.3 节点光通信性能数据

节点光通信性能数据主要用于描述不同水域环境、通信距离及光照条件下水下无线光通信链路的运行状态与数据传输性能。

主要数据字段包括：

- 天气条件、采样时间及实验场景；
- 节点间通信距离；
- 丢包率；
- 信噪比；
- 通信时延；
- 吞吐量；
- 误码率；
- 通信能耗。

该类数据可用于分析通信距离、水体环境及外部扰动对通信链路可靠性、数据传输效率及通信能耗的影响，为水下无线光通信网络建模、网络拓扑优化及通信约束条件下的多 AUV 协同决策研究提供参数参考。

## 3. 数据访问与使用限制

本仓库所提供的数据文件及相关资料仅供查阅与参考。相关数据及研究成果的知识产权归相应权利人所有。

未经权利人事先书面许可，任何个人或组织不得：

- 擅自下载、复制、转载或传播相关数据；
- 擅自修改、重新标注、整理或发布相关数据集；
- 将相关数据用于其他科研项目、学术成果发表或知识产权申报；
- 将相关数据用于人工智能模型训练、算法开发或商业产品研发；
- 通过第三方平台共享、转让或重新分发相关数据；
- 将相关数据用于其他未经授权的用途。

本仓库中部分数据的展示不代表完整数据集的公开发布，也不代表授予任何形式的开放数据许可或其他使用授权。
