<div align="center">

<img src="assets/hero.svg" width="100%" alt="FPGA Vision Ball Balance — National Third Prize, FPGA track">

# FPGA 视觉球杆平衡闭环控制

**2026 全国大学生嵌入式芯片与系统设计竞赛 · FPGA 赛道 · 国家级三等奖**

基于安路 PH1P35 的单轴视觉闭环控制系统。<br>
从摄像头采集、目标定位到电机执行、编码器反馈，<br>
在同一 FPGA 中实现实时感知、运动控制与可视化调试。

[项目实景](#项目实景) · [系统架构](#系统架构) · [技术实现](#技术实现) · [工程验证](#工程验证) · [快速上手](#快速上手)

</div>

## 项目实景

<img src="assets/platform.png" alt="真实实验平台：球杆机构、摄像头、FPGA 开发板和显示屏" width="100%">

*实验平台实拍：摄像头获取小球位置，电机调节球杆倾角，显示端呈现识别画面与系统状态。*

| 核心器件 | 控制范围 | 图像显示 | 工程验证 |
| :---: | :---: | :---: | :---: |
| **PH1P35** | **单轴闭环** | **6 种模式** | **23 项回归通过** |
| 安路 FPGA | 一维球杆 | HDMI 多模式 | [历史仿真记录](docs/VALIDATION.md) |

## 系统架构

<img src="assets/system-architecture.svg" alt="系统框图：摄像头输入 FPGA 视觉处理及闭环控制，经步进电机驱动球杆，球位置和 A/B 编码器反馈；HDMI 显示及 UART 上位机配置遥测" width="100%">

系统中的两条反馈路径相互配合：

- **视觉反馈：** 球的位置及运动趋势 → 控制策略 → 球杆姿态变化 → 摄像头重新观测。
- **执行反馈：** 电机 A/B 编码器 → FPGA 运动控制，反馈执行状态。
- **调试通道：** HDMI 输出图像与状态；上位机通过 UART 配置参数并读取遥测。

## 技术实现

| 模块 | 实现内容 |
| --- | --- |
| 视觉感知 | 颜色目标识别、球心与外框提取、ROI 配置 |
| 运动控制 | 根据位置与运动趋势分区调节，结合提前制动及静止保持 |
| 电机执行 | STEP / DIR / EN 控制、D36A 驱动器、A/B 编码器反馈 |
| 图像输出 | HDMI 图像与状态叠加，支持原图、灰度、二值、边缘等六种显示模式 |
| 上位机 | 在线调整曝光、增益、识别区域与控制参数，查看遥测及日志 |
| 保护逻辑 | 启停控制、限位、识别失效处理和执行预算约束 |

### 从画面到坐标

<table>
<tr>
<td width="50%"><img src="assets/display-original.png" alt="摄像头原始图像实拍" width="100%"><br><b>原始画面与状态</b><br>观察小球和现场机构</td>
<td width="50%"><img src="assets/display-mask.png" alt="颜色目标掩码实拍" width="100%"><br><b>目标定位</b><br>掩码、外框与位置标记</td>
</tr>
<tr>
<td><img src="assets/display-binary.png" alt="二值化图像实拍" width="100%"><br><b>二值化处理</b><br>区分明暗与结构</td>
<td><img src="assets/display-edges.png" alt="边缘检测图像实拍" width="100%"><br><b>边缘处理</b><br>观察图像轮廓</td>
</tr>
</table>

### 从调参到反馈

<img src="assets/panel-telemetry.png" alt="上位机遥测面板实拍" width="100%">

*通过上位机观察控制状态、位置变化和遥测曲线，配合参数配置定位硬件及算法问题。*

<details>
<summary>展开查看参数配置界面</summary>
<img src="assets/panel-settings.png" alt="上位机参数配置界面" width="100%">
</details>

## 工程验证

以下为当前归档版本的已有记录，未在本次文档改造中重新测试。

| 指标 | 记录结果 |
| --- | ---: |
| 电机回归测试 | **23 项通过** |
| Setup timing slack | +0.031 ns |
| Hold timing slack | +0.020 ns |
| Slice 使用量 | 20,702 / 21,216 |
| DSP 使用量 | 39 / 40 |
| 构建输入核对 | 233 项一致 |

[完整验证记录](docs/VALIDATION.md) · [实现核验清单](project/motor_precise6_verification.json) · [回归测试记录](project/motor_precise6_regression.json)

> 本项目当前为一维单轴闭环系统。历史回归及布局布线结果不等同于完整实机验收；未对外宣称实测毫米精度、显示帧率或二维球板控制。

## 快速上手

**仅浏览作品？** 下载仓库后打开 [site/index.html](site/index.html)，无需安装前端依赖。

**运行 FPGA 工程？** 先阅读 [工程使用说明](docs/GETTING_STARTED.md) 和 [硬件接线说明](docs/WIRING.md)，再打开 [TD 工程](project/td_project/vision_follow_20261022.al)。

| 操作 | 演示内容 |
| --- | --- |
| 确认相机和 HDMI | 检查识别区域、小球外框与位置标记 |
| K1 使能、K3 设置参考 | 满足识别等条件后记录目标中心 |
| K2 启停控制 | 观察球杆动作、球位置与遥测 |
| K4 停止及释放使能 | 在受控条件下检查停止行为，同时切换显示模式 |

<details>
<summary>工程目录与交付内容</summary>

```text
assets/      实机素材、界面截图与系统示意图
site/        可离线打开的作品展示网页
docs/        工程入口、接线、验证与素材来源
project/     RTL、IP、约束、仿真、上位机及 bit 文件
```

当前工程归档：Logo + brake_precise6 + UART 修复。

- [完整源码](project/)
- [素材来源](docs/MEDIA.md)

</details>

## 团队项目与个人方向

本仓用于展示团队竞赛作品及工程交付。仓库维护者 **[XXX06C10](https://github.com/XXX06C10)** 的项目实践方向包括 FPGA 视觉处理、运动控制、软硬件联调与系统集成。

---
<div align="center">
<b>FPGA · Embedded Systems · Hardware &amp; Control</b><br>
<a href="https://github.com/XXX06C10">返回个人主页</a>
</div>
