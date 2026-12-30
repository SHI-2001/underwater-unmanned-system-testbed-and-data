# 1.5 海洋信息数据共享与迭代平台

[返回文档目录](../README.md)

**本节目录**

- [1.5.1 真实场景与数字孪生](#section-1-5-1)
- [1.5.2 现有垂域数据集](#section-1-5-2)

<a name="section-1-5-1"></a>

## 1.5.1 真实场景与数字孪生

&emsp;&emsp;海洋信息数据共享与迭代平台汇集真实水下观测与虚拟场景数据，用于整理水下图像、分析环境变化并开展机器人算法验证。真实场景记录目标外观、周边环境及作业过程，可作为构建数字孪生场景和检验算法表现的依据。虚拟场景可根据实验任务调整目标布置、机器人初始位置和观测视角，便于在可重复的条件下对比不同设置的影响。图 1.15 展示平台的真实场景、虚拟场景及相关仿真界面。

&emsp;&emsp;数字孪生场景用于在仿真环境中呈现水下作业区域和机器人状态。姿态模拟主要用于观察机器人朝向、俯仰等变化及其对观测视角的影响，轨迹模拟用于查看规划路径及其与目标区域的空间关系。验证时，可根据相同任务条件对照实测影像与仿真输出，检查场景设置与运动过程，定位产生差异的环节，并据此调整场景参数或补充采集样本。

<a name="section-1-5-2"></a>

## 1.5.2 现有垂域数据集

&emsp;&emsp;平台围绕水下图像增强、图像分割、可见光目标检测和声呐目标识别，构建了面向海洋环境的多类数据基准。图像增强数据包含不同水域条件下的色偏、低对比度和细节模糊样本，可用于评价增强前后目标轮廓与纹理的可辨识程度。图像分割与目标检测数据用于评估模型在不同背景、观测距离和视角下的目标定位与轮廓提取能力。前视声呐数据记录了真实海洋环境中目标及其周边背景的声学回波，可用于低能见度条件下的目标检测与识别。据团队成果材料，该数据集是首个在真实海洋环境中采集并开源的前视声呐数据集，相关成果发表于 Nature 子刊。典型数据样例见图 1.16。

<table align="center">
<tbody><tr><td colspan="2" align="center" valign="middle" width="260"><p align="center"><img src="assets/media/image46.GIF" width="265"></p>
<p align="center">（a）真实场景</p></td>
<td colspan="2" align="center" valign="middle" width="360"><p align="center"><img src="assets/media/image47.GIF" width="349"></p>
<p align="center">（b）虚拟场景</p></td>
</tr><tr><td align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image48.GIF" width="188"></p>
<p align="center">（c）数字孪生场景</p></td>
<td colspan="2" align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image49.GIF" width="188"></p>
<p align="center">（d）姿态模拟</p></td>
<td align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image50.png" width="188"></p>
<p align="center">（e）轨迹模拟</p></td>
</tr></tbody></table>
<p align="center">图 1.15　真实与虚拟场景及机器人仿真界面</p>

&emsp;&emsp;依托上述数据资源，平台建立了由装备端采集、云端数据处理与模型训练、更新模型下发及现场验证组成的端云协同迭代流程。装备端采集图像、声呐和设备状态数据，云端按批次整理原始观测、采集工况和标签版本，并利用新增样本更新模型。更新后的模型下发至装备端开展验证，现场产生的误检、漏检及低质量影像再回传至云端，用于确定补采场景和后续模型改进方向。评估时，可采用统一指标分别统计模型在实测数据和虚拟场景数据上的表现，识别需要进一步开展实地验证的场景。

&emsp;&emsp;在数据应用方面，据团队成果材料，相关数据基准已被加拿大、欧洲、新加坡及国内科研团队采用，使用者包括国内院士团队。按团队统计口径，相关水下图像增强论文在 *IEEE Transactions on Circuits and Systems for Video Technology*（IEEE TCSVT）同方向论文中引用次数排名第一。

<table align="center">
<tbody><tr><td align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image51.png" width="196"></p>
<p align="center">（a）水下图像增强</p></td>
<td align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image52.png" width="210"></p>
<p align="center">（b）可见光目标检测</p></td>
<td align="center" valign="middle" width="207"><p align="center"><img src="assets/media/image53.png" width="208"></p>
<p align="center">（c）二维声呐目标检测</p></td>
</tr></tbody></table>
<p align="center">图 1.16　水下图像增强与目标检测数据样例</p>
