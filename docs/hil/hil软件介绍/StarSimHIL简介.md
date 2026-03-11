---
sidebar_position: 1
title: StarSim HIL简介
---

# StarSim HIL简介
<a name="starsimhil简介"></a>

[上海远宽能源科技有限公司](http://www.modeling-tech.com)是一家致力于研究电力电子控制与仿真，尤其专注于实时仿真的公司。公司的目标是能让更多的电力电子工程师利用实时仿真（硬件在环测试）技术来设计和验证他们的控制器。

## 仿真器系统结构
<a name="仿真器系统结构"></a>

实时仿真器可以与实物控制器做硬件在环仿真，测试实物控制器的算法逻辑与参数合理性及控制器稳定性。硬件在环系统一般由上位机软件进行模型工程配置，仿真器FPGA运行电路拓扑，CPU运行逻辑处理及故障逻辑，仿真器通过硬件IO发出模拟量信号给控制器采集调制，控制器经过算法调制输出参考波与载波比较生成并输出PWM信号给仿真器采样对逆变器进行控制，完成闭环反馈测试。

基于StarSim HIL的应用的整体架构如下，除了FPGA上的小步长实时仿真的电力电子模型，StarSim HIL也支持用户在CPU上实时运行自定义 CPU模型，CPU模型可以是控制算法用来和FPGA上的电力电子模型实现自闭环，同时CPU模型也可以是光伏电池、风机、蓄电池等用户自定义的运行在CPU上的模型。CPU上的CPU模型和FPGA上的电力电子部分一起构成实时仿真系统。

<p align="center">
    <img src="/media1/image5.png"
         style={{width: "100%",
                maxWidth: "800px",
                height: "auto",
                display: "block",
                margin: "0 auto"}} />
</p>

## 仿真器软件介绍
<a name="仿真器软件介绍"></a>

StarSim HIL是上海远宽能源科技有限公司（ModelingTech）推出的一款实时仿真系统的上位机软件，它配合StarSim FPGA Solver等软件可以用来搭建基于FPGA的硬件在环仿真系统。StarSim HIL是配置型的软件，不需要用户进行任何FPGA的编程和编译，只需要下载模型，将模型的输入输出和实际的硬件IO映射起来，即可进行实时仿真。

以下表格和示意图展示了上海远宽能源科技有限公司（ModelingTech）用于电力电子控制和仿真的相关工具：

<table>
<thead>
<tr>
	<th style={{textAlign:"center"}}>类别</th>
	<th style={{textAlign:"center"}}>产品名称</th>
	<th>产品描述</th>
</tr>
</thead>
<tbody>
<tr>
	<td style={{textAlign:"center"}}>PC软件</td>
	<td style={{textAlign:"center"}}>StarSim HIL</td>
	<td>HIL仿真器上位机软件，用于加载仿真模型，信号映射，波形观测等</td>
</tr>
<tr>
	<td rowspan="8" style={{textAlign:"center"}}>仿真器<br />软件</td>
	<td style={{textAlign:"center"}}>StarSim FPGA Circuit Solver</td>
	<td>通用FPGA solver，用于仿真低开关频率（&lt;20kHz），任意拓扑模型</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>StarSim FPGA Motor Solver</td>
	<td>FPGA专用电机仿真solver，支持六相电机，双PMSM等仿真</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>StarSim FPGA RonRoff Solver</td>
	<td>专用FPGA solver，用于仿真中等开关频率（20-50kHz），特定拓扑模型</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>StarSim SPE Solver</td>
	<td>专用FPGA solver，用于仿真高开关频率（&gt;50kHz），特定拓扑模型</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>StarSim MLC Solver</td>
	<td>专用FPGA solver，用于仿真级联数较多的多电平变换器模型</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>StarSim Multi-Core CPU Solver</td>
	<td>多核CPU solver，用于将电力系统或执行控制算法等部署到多个CPU核执行</td>
</tr>
</tbody>
</table>

<p align="center">
    <img src="/media1/image7.png"
         style={{width: "100%",
                maxWidth: "800px",
                height: "auto",
                display: "block",
                margin: "0 auto"}} />
</p>

其中StarSim FPGA Circuit Solver、RonRoff Solver、SPE Solver均为专用的FPGA Solver，他们适用于仿真不同开关频率的拓扑模型，具体情况如下：

<p align="center">
    <img src="/media1/image6.png"
         style={{width: "100%",
                maxWidth: "800px",
                height: "auto",
                display: "block",
                margin: "0 auto"}} />
</p>


## 仿真器产品介绍
<a name="仿真器产品介绍"></a>

StarSim仿真器分为ZYNQ与PCIe两个平台系列产品不同产品支持的基础功能如下表；

<table>
<thead>
<tr>
	<th style={{textAlign:"center"}}>系列</th>
	<th style={{textAlign:"center"}}>产品名称</th>
	<th style={{textAlign:"center"}}>通用仿真</th>
	<th style={{textAlign:"center"}}>IO拓展</th>
	<th style={{textAlign:"center"}}>并行</th>
	<th style={{textAlign:"center"}}>RonRoff</th>
	<th style={{textAlign:"center"}}>专用电机</th>
</tr>
</thead>
<tbody>
<tr>
	<td rowspan="6" style={{textAlign:"center"}}>ZYNQ</td>
	<td style={{textAlign:"center"}}>MT6040</td>
	<td rowspan="3" colspan="5" style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6020</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6016</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT3200</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT2100</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT2040</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td rowspan="7" style={{textAlign:"center"}}>PCIe</td>
	<td style={{textAlign:"center"}}>MT8060</td>
	<td rowspan="4" style={{textAlign:"center"}}>✔</td>
	<td rowspan="4" style={{textAlign:"center"}}>❌</td>
	<td rowspan="4" colspan="3" style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT8020</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT8020CN</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6060-5</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6060</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td colspan="3" style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6030-2</td>
	<td rowspan="2" style={{textAlign:"center"}}>✔</td>
	<td rowspan="2" style={{textAlign:"center"}}>❌</td>
	<td rowspan="2" colspan="3" style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6030CN</td>
</tr>
</tbody>
</table>


除上表的基础功能外，专用功能的支持情况见下表（未列出的产品表示不支持）

<table>
<thead>
<tr>
	<th style={{textAlign:"center"}}>产品名称</th>
	<th style={{textAlign:"center"}}>SPE</th>
	<th style={{textAlign:"center"}}>MLC</th>
	<th style={{textAlign:"center"}}>M3C</th>
	<th style={{textAlign:"center"}}>Multi-Core</th>
	<th style={{textAlign:"center"}}>Communication Toolbox</th>
</tr>
</thead>
<tbody>
<tr>
	<td style={{textAlign:"center"}}>MT8060</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td rowspan="7" style={{textAlign:"center"}}>✔</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td rowspan="3" style={{textAlign:"center"}}>✔</td>
	<td rowspan="7" style={{textAlign:"center"}}>✔</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT8020</td>
	<td style={{textAlign:"center"}}>❌</td>
	<td rowspan="6" style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT8020CN</td>
	<td style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6060-5</td>
	<td style={{textAlign:"center"}}>✔</td>
	<td rowspan="4" style={{textAlign:"center"}}>⚠️<sup>(1)</sup></td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6060</td>
	<td style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6030-2</td>
	<td rowspan="2" style={{textAlign:"center"}}>❌</td>
</tr>
<tr>
	<td style={{textAlign:"center"}}>MT6030CN</td>
</tr>
</tbody>
</table>

(1) MT6060, MT6060-5, MT6030-2, MT6030CN使用多核时，最多可使用三个CPU核。

