# 水下无人系统实验平台与实验数据

## 1. 仓库简介

&emsp;&emsp;本仓库主要用于存储和展示水下无人系统相关研究中的部分实验数据及水下无人系统实验室平台与数据说明文档，涉及水下机器人运动状态、水体环境参数及水下无线光通信性能等内容，为水下无人系统建模、通信网络性能分析及多机器人协同作业研究提供数据参考。说明文档介绍了实验室科研基础、实验环境、装备配置、数据采集过程及数据集组成，并结合设备实物照片、现场实验记录及典型数据样例，对相关实验条件及数据获取过程进行了详细说明。本仓库仅提供相关研究数据的部分样本，未涵盖全部实验批次、完整实验过程及全部研究数据。所展示的数据主要用于说明不同类型数据的组成、记录形式、参数特征及其在不同环境条件下的变化情况。

## 2. 实验平台与数据采集说明

&emsp;&emsp;为便于了解相关研究所依托的实验条件、技术基础、数据获取过程及数据组织方式，本仓库从水下无人系统实验室平台基础、数据采集说明及数据集组成三个方面对相关内容进行介绍。

&emsp;&emsp;实验平台部分主要介绍实验室科研基础、实验环境、设备配置及技术支撑条件;数据采集部分主要介绍采集目标、设备配置、实验工况、采集流程及数据质量管理方法;数据集部分主要介绍不同类型数据的字段组成、参数特征及多源数据关联方式。

&emsp;&emsp;各部分内容的详细目录如下，点击相应条目可跳转至对应内容。

### 2.1 水下无人系统实验室平台基础

<dl><dd><dl><dd>

<details>
<summary><b>1. 水下无人系统实验室平台基础</b></summary>

- [1.1 实验室简介](docs/01-01-laboratory-overview.md)
  - [1.1.1 科研基础](docs/01-01-laboratory-overview.md#section-1-1-1)
  - [1.1.2 赛事组织](docs/01-01-laboratory-overview.md#section-1-1-2)
  - [1.1.3 海洋垂域数据平台](docs/01-01-laboratory-overview.md#section-1-1-3)
  - [1.1.4 代表性工程应用](docs/01-01-laboratory-overview.md#section-1-1-4)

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

</details>

<details>
<summary><b>2. 数据采集说明</b></summary>

- [2.1 数据采集目标](docs/02-01-data-collection-objectives.md)
- [2.2 采集设备与配置](docs/02-02-equipment-configuration.md)
- [2.3 采集场景与工况设置](docs/02-03-scenarios-and-conditions.md)
- [2.4 数据采集过程](docs/02-04-data-collection-process.md)
  - [2.4.1 设备联调与试采集](docs/02-04-data-collection-process.md#section-2-4-1)
  - [2.4.2 正式采集与现场记录](docs/02-04-data-collection-process.md#section-2-4-2)
  - [2.4.3 数据导出、核验与补采](docs/02-04-data-collection-process.md#section-2-4-3)

- [2.5 数据质量检查与归档](docs/02-05-data-quality-and-archiving.md)

</details>

<details>
<summary><b>3. 实测数据集</b></summary>

- [3.1 数据集概述](docs/03-01-dataset-overview.md)
- [3.2 AUV 运行状态数据](docs/03-02-auv-operational-status.md)
- [3.3 水体环境参数数据](docs/03-03-underwater-environment.md)
- [3.4 节点光通信性能数据](docs/03-04-node-optical-communication.md)
- [3.5 多源数据关联与组织方式](docs/03-05-multisource-data-organization.md)

</details>

</dd></dl></dd></dl>

## 3. 数据集内容

&emsp;&emsp;本仓库提供的数据文件主要采用 CSV 格式进行存储，按照数据类别及日期进行分类组织，涉及室内水池、湖泊及近海等不同水域场景，并考虑天气条件、昼夜光照、采样深度、通信距离及机器人运动状态等因素。

&emsp;&emsp;现有数据主要包括以下三类。

### 3.1 自主水下机器人运行状态数据

&emsp;&emsp;自主水下机器人运行状态数据主要用于描述水下机器人在不同环境条件及任务执行阶段的运动状态、空间姿态和能源使用情况。

&emsp;&emsp;主要数据字段包括：

<dl><dd>

- 天气条件、采样时间及实验场景；
- 航行深度、航向角、俯仰角及横滚角；
- 航行速度；
- 电池剩余电量、供电电压及工作电流。

</dd></dl>

&emsp;&emsp;通过分析连续采样记录，可了解水下机器人的运动特征、姿态变化及供电状态，并为机器人运动模型构建、运动参数设置及多自主水下机器人协同作业行为分析提供参考。

### 3.2 水体环境参数数据

&emsp;&emsp;水体环境参数数据主要用于描述不同水域、采样时段、采样位置及采样深度下的水体环境特征，反映水下自然环境及光学环境的时空变化情况。

&emsp;&emsp;主要数据字段包括：

<dl><dd>

- 天气条件、采样时段及实验场景；
- 昼夜条件、采样位置及采样深度；
- 水下环境照度、背景光功率；
- 浊度、叶绿素浓度及悬浮物浓度；
- 水体温度。

</dd></dl>

&emsp;&emsp;该类数据可用于分析不同水域环境下的水体光学特性、背景光干扰及环境参数变化情况，为水下无线光通信信道建模、环境参数设置及通信链路性能评价提供参考。

### 3.3 水体环境参数数据

&emsp;&emsp;节点光通信性能数据主要用于描述不同水域环境、通信距离及光照条件下水下无线光通信链路的运行状态与数据传输性能。

&emsp;&emsp;主要数据字段包括：

<dl><dd>

- 天气条件、采样时间及实验场景；
- 节点间通信距离；
- 丢包率；
- 信噪比；
- 通信时延；
- 吞吐量；
- 误码率；
- 通信能耗。

</dd></dl>

&emsp;&emsp;该类数据可用于分析通信距离、水体环境及外部扰动对通信链路可靠性、数据传输效率及通信能耗的影响，为水下无线光通信网络建模、网络拓扑优化及通信约束条件下的多自主水下机器人协同决策研究提供参数参考。

## 4. 数据访问与使用限制

&emsp;&emsp;本仓库所提供的数据文件及相关资料仅供查阅与参考。相关数据及研究成果的知识产权归相应权利人所有。

&emsp;&emsp;未经权利人事先书面许可，任何个人或组织不得：

<dl><dd>

- 擅自下载、复制、转载或传播相关数据；
- 擅自修改、重新标注、整理或发布相关数据集；
- 将相关数据用于其他科研项目、学术成果发表或知识产权申报；
- 将相关数据用于人工智能模型训练、算法开发或商业产品研发；
- 通过第三方平台共享、转让或重新分发相关数据；
- 将相关数据用于其他未经授权的用途。

</dd></dl>

&emsp;&emsp;本仓库中部分数据的展示不代表完整数据集的公开发布，也不代表授予任何形式的开放数据许可或其他使用授权。
