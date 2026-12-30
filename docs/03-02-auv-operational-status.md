# 3.2 AUV 运行状态数据

[返回文档目录](../README.md)

&emsp;&emsp;AUV 运行状态数据主要用于记录水下机器人在不同实验场景、环境条件及任务执行阶段的运动状态、空间姿态和能源使用情况，是描述水下机器人实际运行过程、分析个体运动特征及多 AUV 协同作业行为的重要基础数据。在水下无线光通信组网与多 AUV 协同搜索过程中，机器人既是环境感知、目标探测及搜索任务的执行主体，也是水下无线光通信网络中承担信息发送、接收与共享任务的移动节点。随着搜索任务的持续进行，各 AUV 根据自身运动状态、局部环境观测及邻居节点共享信息调整航行方向和运动速度，其航行深度、空间姿态及相对位置随之发生变化。由于水下无线光通信受到有效通信距离及收发端相对指向等因素的限制，机器人运动状态的变化可能进一步影响节点间光通信链路的建立与维持，进而影响网络拓扑结构、邻域信息交互及协同任务执行效果。因此，连续采集各 AUV 的运行状态数据，有助于掌握机器人在实际水域环境中的运动特征及能源使用情况，为分析机器人运动行为、通信链路变化与协同决策之间的关系提供实测依据。

&emsp;&emsp;现有 AUV 运行状态数据按照实验日期及天气条件进行分类组织，包括晴、风、多云及阵雨四个 CSV 文件。每条记录对应一台 AUV 在特定采样时刻的状态信息，共包含 11 个数据字段。其中，天气条件、采样秒及实验场景用于标识数据采集条件、采集对象及相对采样时间；航行深度、航向角、俯角、横滚角及航行速度用于描述机器人在水下运动过程中的垂向位置、运动方向及姿态变化；电池电量、电压及电流用于反映机器人在不同任务阶段的剩余能源及供电系统运行情况。通过对同一编号机器人的连续采样记录进行筛选与整理，可获得其在指定实验时段内的运动状态及供电状态变化序列，并结合相应时段的水体环境参数、节点通信性能数据及任务执行记录，分析不同环境条件下机器人运动行为与通信链路性能之间的关联。此外，相关实测数据还可为仿真环境中的智能体运动模型构建、航行速度设置、姿态变化范围确定及能源约束参数选取提供参考。各数据字段的名称、计量单位及具体含义如表 3.1 所示。

<p align="center">表 3.1　AUV 数据字段及说明</p>

<table align="center">
  <thead>
    <tr>
      <th>序号</th>
      <th>数据字段</th>
      <th>单位或类型</th>
      <th>数据说明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td>天气条件</td>
      <td align="center">文本</td>
      <td>记录实验期间的天气状况</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td>采样秒</td>
      <td align="center">s</td>
      <td>相对于采集起点的采样时间</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td>实验场景</td>
      <td align="center">文本</td>
      <td>记录机器人所在的实验环境</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td>航行深度</td>
      <td align="center">m</td>
      <td>机器人相对于水面的作业深度</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td>航向角</td>
      <td align="center">°</td>
      <td>机器人在水平面内的朝向</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td>俯角</td>
      <td align="center">°</td>
      <td>机器人俯仰方向的姿态参数</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td>横滚角</td>
      <td align="center">°</td>
      <td>机器人绕纵向轴线的旋转角度</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td>航行速度</td>
      <td align="center">m/s</td>
      <td>机器人在相应时刻的运动速度</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td>电池电量</td>
      <td align="center">%</td>
      <td>机器人剩余电池电量</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td>电压</td>
      <td align="center">V</td>
      <td>机器人供电系统的工作电压</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td>电流</td>
      <td align="center">A</td>
      <td>机器人供电系统的工作电流</td>
    </tr>
  </tbody>
</table>

&emsp;&emsp;为直观展示 AUV 运行状态数据的记录形式、字段组成及参数变化情况，本文选取部分实际采集的运行状态数据进行展示。考虑到原始数据量较大，文档中节选部分采样记录，按照实验日期、天气条件、实验场景及采样时间进行组织。各条记录保留相应采样时刻的运动状态、空间姿态及供电参数，能够反映机器人在不同任务阶段的实际运行情况。部分 AUV 运行状态实测数据如下所示，完整数据文件及相关说明材料通过 GitHub 提供，便于后续查阅、统计分析及结果复核。

&emsp;&emsp;从机器人运动状态来看，所展示的数据记录了 AUV 航行深度、航向角、俯角、横滚角及航行速度随采样时间的变化情况。其中，航行深度反映机器人在水下的垂向运动特征，航向角的连续变化反映机器人在水平面内的方向调整过程，俯角及横滚角反映机器人在航行过程中的姿态变化。结合航行速度记录，可进一步分析机器人在定深航行、方向调整及速度变化等不同运动工况下的运行特征。通过对不同采样时段及不同编号 AUV 的运行记录进行对比，可为分析多机器人协同作业过程中的个体运动差异及运动状态变化提供实测依据。

&emsp;&emsp;从能源与供电状态来看，所展示的数据同步记录了 AUV 的电池电量、供电电压及工作电流等参数，可用于描述机器人在任务执行过程中的剩余能源及供电系统运行情况。通过将能源与供电参数同航行速度、航行深度及姿态变化等信息进行关联，可进一步分析不同运动工况下机器人供电状态的变化特征。结合完整任务周期内的连续采样记录、设备负载及任务持续时间等信息，还可为机器人能源消耗分析、续航能力评价及仿真环境中的能源约束参数设置提供参考。

&emsp;&emsp;此外，通过将 AUV 运行状态数据与同一实验批次的水体环境参数、节点通信性能数据及协同任务执行记录进行关联，可进一步分析机器人运动姿态、航行速度及相对位置变化对水下无线光通信链路可用性和节点间信息交互的影响，为水下无线光通信网络动态拓扑分析、多 AUV 协同搜索及动态目标跟踪任务的仿真建模与实际水域验证提供数据支撑。

&emsp;&emsp;在水下无线光通信性能分析方面，通过按照 AUV 编号及采样时间对运行状态数据进行筛选，可提取单个机器人在指定时间段内的运动状态序列，并与相应时段的节点通信数据进行匹配。考虑到水下无线光通信具有一定的方向性，机器人航向角、俯角及横滚角的变化可能改变光通信发射端与接收端之间的相对指向，进而影响接收端获取的有效光信号。通过结合通信距离、信噪比、丢包率、误码率及时延等数据，可分析机器人运动姿态调整与光通信链路性能波动之间的关联，为研究移动节点条件下的光链路可用性及通信网络稳定性提供实测依据。

&emsp;&emsp;在多 AUV 协同搜索任务中，不同机器人需要根据自身观测信息、邻居节点共享信息及当前任务状态进行运动决策。通过对同一实验批次内不同 AUV 的运行状态数据进行时间匹配，并结合机器人定位信息、航行轨迹及节点通信记录，可进一步分析各机器人在协同搜索过程中的运动行为、节点间相对位置变化及邻域通信关系。结合搜索区域覆盖记录，还可回查不同任务阶段的机器人运动状态与信息交互情况，为分析通信链路变化对搜索区域分配、重复搜索及协同搜索效率的影响提供数据支持。

&emsp;&emsp;此外，AUV 运行状态实测数据还可用于仿真环境中智能体运动模型及相关约束参数的设置。通过统计不同实验场景下机器人的航行速度、航行深度、姿态变化范围及能源使用情况，可为仿真中的智能体运动速度、转向能力、作业深度及能源约束等参数提供参考。通过将实际机器人运行记录与仿真环境中的智能体运动过程进行对照，可分析仿真设定与实体装备实际运行条件之间的差异，为多 AUV 协同搜索及动态目标跟踪算法的仿真评价与实际水域部署提供基础数据支撑。


<p align="center"><img src="assets/media/image67.png" width="654"></p>

<p align="center"><img src="assets/media/image68.png" width="654"></p>

<p align="center"><img src="assets/media/image69.png" width="654"></p>

<p align="center"><img src="assets/media/image70.png" width="654"></p>

<p align="center"><img src="assets/media/image71.png" width="654"></p>

<p align="center"><img src="assets/media/image72.png" width="654"></p>

<p align="center"><img src="assets/media/image73.png" width="654"></p>

<p align="center"><img src="assets/media/image74.png" width="654"></p>

<p align="center"><img src="assets/media/image75.png" width="654"></p>

<p align="center"><img src="assets/media/image76.png" width="654"></p>

<p align="center"><img src="assets/media/image77.png" width="654"></p>

<p align="center"><img src="assets/media/image78.png" width="654"></p>

<p align="center"><img src="assets/media/image79.png" width="654"></p>

<p align="center"><img src="assets/media/image80.png" width="654"></p>

<p align="center"><img src="assets/media/image81.png" width="654"></p>

<p align="center"><img src="assets/media/image82.png" width="654"></p>

<p align="center"><img src="assets/media/image83.png" width="654"></p>

<p align="center"><img src="assets/media/image84.png" width="654"></p>

<p align="center"><img src="assets/media/image85.png" width="654"></p>

<p align="center"><img src="assets/media/image86.png" width="654"></p>

<p align="center"><img src="assets/media/image87.png" width="654"></p>

