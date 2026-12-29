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


- 擅自下载、复制、转载或传播相关数据；
- 擅自修改、重新标注、整理或发布相关数据集；
- 将相关数据用于其他科研项目、学术成果发表或知识产权申报；
- 将相关数据用于人工智能模型训练、算法开发或商业产品研发；
- 通过第三方平台共享、转让或重新分发相关数据；
- 将相关数据用于其他未经授权的用途。

本仓库中部分数据的展示不代表完整数据集的公开发布，也不代表授予任何形式的开放数据许可或其他使用授权。
