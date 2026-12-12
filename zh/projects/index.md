---
layout: single
locale: zh-CN
lang: zh
translation_en: /projects/
translation_zh: /zh/projects/
title: "项目经历"
permalink: /zh/projects/
---

### 基于 Kai0 的双臂机器人长程布料折叠

本项目参考 Kai0 的训练与部署框架，探索基于 π0.5 视觉—语言—动作模型的双臂协作布料折叠。围绕多视角视觉观测、双臂遥操作与示范数据采集，搭建从数据处理、策略微调到真机部署的实验流程，并研究通过 DAgger 人类纠偏数据迭代改善长程操作中的误差累积与失败恢复能力。目前正在进行硬件配置与复现开发，后续将通过任务成功率、完成时间及人工干预次数评估策略表现。

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/Mub_i6BhtVU" title="8 自由度与 12 自由度四足机器人的开发与自主导航演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### 8 自由度与 12 自由度四足机器人的硬件开发与自主导航
**GitHub:** [查看项目](https://github.com/eggsyxu/Pangolin_SCU/tree/master)

我负责基于 YOLO 的图像识别及目标检测开发，并融合激光雷达与惯性测量单元（IMU）数据进行建图导航，我同时完成 12 自由度四足机器人腿部机构的设计和电路搭建，通过优化步态提升机器人的稳定性与运动能力，在ROBOCON中获得了全国一等奖。

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/Mub_i6BhtVU" title="8 自由度与 12 自由度四足机器人的开发与自主导航演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>


---

### 基于强化学习与脉冲神经网络的自动驾驶
我开发了结合强化学习与脉冲神经网络（SNN）的自动驾驶决策算法，并在缩比沙盘环境中验证基于 SNN 的决策方法，该方法降低了85%的推理时间和99%的内存空间。（涉及到未发表数据，故不展示完全）

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/3IOFvaw55YE" title="基于强化学习与脉冲神经网络的自动驾驶演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>


---

### 基于 HIL-SERL 的机械臂彩色积木堆叠任务和部署
**GitLab:** [查看项目](https://gitlab.eecs.umich.edu/rob-550-am-tm-6/armlab_f25)

我参考了HIL-SERL的训练范式，同时采集了少量人类演示数据优化在线强化学习的策略，这一套算法的真机成功率达到97%，速度控制在每分钟抓取15次，并且在抓取比赛上获得了ROB550课程的第一名。

**演示视频**

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/kJT-8Vv3yDk"
          title="基于 HIL-SERL 的机械臂彩色积木堆叠演示视频"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### 面向抓取任务的肌电信号控制机械臂
**GitHub:** [查看项目](https://github.com/eggsyxu/EMG_Signal_Control_Robotics_Arm)

我设计了基于人体手部肌电（EMG）信号的机械臂控制系统。独立开发了放大与滤波电路，通过基于规则的信号分类识别肌肉激活模式，并将其映射为前后、横向移动及抓取指令。结合正向运动学实现末端执行器的实时精确控制。

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/ASXWjdyEQyk?si=_5n6_MFQx-LjDzIV" title="面向抓取任务的肌电信号控制机械臂演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---


### 基于接触约束轨迹优化的平面双足机器人非线性模型预测控制
**项目报告**: [PDF](/assets/pdfs/Guangxuan_Xu_ROB599_2_final_report.pdf) | **GitHub:** [查看项目](https://github.com/eggsyxu/ROB_599_2)

我为五连杆双足机器人开发非线性模型预测控制（MPC）框架，结合接触约束轨迹优化方法，生成下蹲、行走和跳跃动作。

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/9Hoex0NkXvE?si=bdb9-59gwMpwxpMX" title="基于接触约束轨迹优化的平面双足机器人非线性模型预测控制演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### 基于卡尔曼滤波与粒子滤波的 PR2 机器人定位
**项目报告**: [PDF](/assets/pdfs/Robot_Localization_for_PR2_Using_Kalman_Filter_and_Particle_Filter.pdf) | **GitHub:** [查看项目](https://github.com/eggsyxu/ROB_422)

我研究 PR2 机器人在障碍物环境中的定位问题。在 PyBullet 中实现位置传感器，生成带噪声的位置观测，并沿预设的复杂导航路径，分别使用卡尔曼滤波与粒子滤波在线估计机器人位姿。

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/6-SGbZfGWPM?si=MTVIWkc7AJmYrvgs" title="基于卡尔曼滤波与粒子滤波的 PR2 机器人定位演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### 集成温度与压力感知的软体机器人夹爪
**GitHub:** [查看项目](https://github.com/eggsyxu/Soft_Gripper_with_Flexible_Thermal_and_Pressure_Sensor)

我使用 3D 打印模具制作软体机器人夹爪，并设计温度与压力传感器。在 ANSYS 中开展仿真，基于 STM32 开发闭环控制电路，实现精确操作与稳定的数据采集。（涉及到未发表数据，故不展示完全）

**演示视频**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/z0tOPf2_Jnw " title="集成温度与压力感知的软体机器人夹爪演示视频" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### 基于视觉的端到端无人机自主目标跟踪
**项目报告：** [PDF]({{ '/assets/pdfs/End_to_End_Autonomous_Drone_Target_Tracking_using_Vision.pdf' | relative_url }})

我开发基于视觉的无人机控制器，使用 Soft Actor-Critic（SAC）算法，将机载 RGB 图像直接映射为速度指令。在 AirSim 中训练策略，通过 RViz 可视化跟踪过程，并在方形与“8”字形轨迹上评估性能。报告将该控制器与由 YOLOv5 目标检测、SORT 跟踪及 PD 控制组成的基线方法进行比较。

---

### 采用 Anti-Trot 步态的爬绳机器人
**GitHub:** [查看项目](https://github.com/eggsyxu/Rope_Climbing_Robot)

我使用 SolidWorks 与 ANSYS 设计和仿真爬绳机器人，优化机械结构以提升步态稳定性，并开展应力分析，评估不同载荷条件下的运行可靠性。



---



