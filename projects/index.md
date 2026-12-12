---
layout: single
locale: en-US
lang: en
translation_en: /projects/
translation_zh: /zh/projects/
title: "Projects"
permalink: /projects/
---

### Long-Horizon Bimanual Cloth Folding Based on Kai0

This ongoing project draws on Kai0’s training and deployment framework to explore bimanual cloth folding with the π0.5 vision–language–action model. The experimental workflow spans multi-view visual observations, bimanual teleoperation, demonstration collection, data processing, policy fine-tuning, and deployment on physical hardware. I am exploring iterative training with human corrections through DAgger to reduce error accumulation and improve recovery from failures in long-horizon manipulation. Hardware setup and reproduction of the approach are currently underway. Planned evaluation metrics include task success rate, completion time, and the number of human interventions.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/Mub_i6BhtVU" title="8-DOF and 12-DOF quadruped robot development and autonomous navigation demo" frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### Hardware Development and Autonomous Navigation of 8-DOF and 12-DOF Quadruped Robots
**GitHub:** [View Project](https://github.com/eggsyxu/Pangolin_SCU/tree/master)

I developed YOLO-based image recognition and object detection, and fused lidar and inertial measurement unit (IMU) data for mapping and navigation. I also designed the leg mechanisms and built the circuitry for a 12-DOF quadruped robot, optimizing its gait to improve stability and mobility. The project received a national first prize at ROBOCON.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/Mub_i6BhtVU"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>


---

### Reinforcement Learning & SNN for Autonomous Driving
I developed autonomous driving decision-making algorithms combining reinforcement learning and spiking neural networks (SNNs), and validated the SNN-based approach in a scaled-down sandbox environment. The method reduced inference time by 85% and memory usage by 99%. Some details are omitted because the work includes unpublished data.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/3IOFvaw55YE"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>


---

### HIL-SERL-Based Robotic Color-Block Stacking and Deployment
**GitLab:** [View Project](https://gitlab.eecs.umich.edu/rob-550-am-tm-6/armlab_f25)

Following the HIL-SERL training paradigm, I collected a small set of human demonstrations to improve an online reinforcement learning policy for robotic color-block stacking. The system achieved a 97% success rate on physical hardware and a rate of 15 grasps per minute, earning first place in the ROB550 course’s grasping competition.

**Demo Video**

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/kJT-8Vv3yDk"
          title="HIL-SERL robotic color-block stacking demo"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### EMG-Controlled Robotic Arm for Grasping Tasks
**GitHub:** [View Project](https://github.com/eggsyxu/EMG_Signal_Control_Robotics_Arm)

I designed a robotic arm control system driven by electromyography (EMG) signals from the human hand. I independently developed amplification and filtering circuits, used rule-based signal classification to identify muscle activation patterns, and mapped them to forward, backward, lateral, and grasping commands. I applied forward kinematics to achieve precise, real-time control of the end effector.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/ASXWjdyEQyk?si=_5n6_MFQx-LjDzIV"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---


### Nonlinear MPC for a Planar Biped using Contact-Constrained Trajectory Optimization
**Report**: [PDF](/assets/pdfs/Guangxuan_Xu_ROB599_2_final_report.pdf) | **GitHub:** [View Project](https://github.com/eggsyxu/ROB_599_2)

I developed a nonlinear model predictive control (MPC) framework for a five-link biped robot, using contact-constrained trajectory optimization to generate squatting, walking, and jumping motions.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/9Hoex0NkXvE?si=bdb9-59gwMpwxpMX"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### Robot Localization for PR2 Using Kalman Filter and Particle Filter
**Report**: [PDF](/assets/pdfs/Robot_Localization_for_PR2_Using_Kalman_Filter_and_Particle_Filter.pdf) | **GitHub:** [View Project](https://github.com/eggsyxu/ROB_422)

I investigated localization for a PR2 robot navigating an environment with obstacles. I implemented a position sensor in PyBullet to generate noisy position observations, then used Kalman and particle filters to estimate the robot’s pose online along a predefined, complex navigation path.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/6-SGbZfGWPM?si=MTVIWkc7AJmYrvgs"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### Soft Robotics Gripper with Rich Sensing
**GitHub:** [View Project](https://github.com/eggsyxu/Soft_Gripper_with_Flexible_Thermal_and_Pressure_Sensor)

I built a soft robotic gripper using 3D-printed molds and designed temperature and pressure sensors. I conducted simulations in ANSYS and developed an STM32-based closed-loop control circuit to enable precise manipulation and reliable data collection. Some details are omitted because the work includes unpublished data.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/z0tOPf2_Jnw "
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### End-to-End Autonomous Drone Target Tracking Using Vision
**Report:** [PDF]({{ '/assets/pdfs/End_to_End_Autonomous_Drone_Target_Tracking_using_Vision.pdf' | relative_url }})

I developed a vision-based drone controller using Soft Actor-Critic (SAC) to map onboard RGB images directly to velocity commands. I trained the policy in AirSim, visualized tracking in RViz, and evaluated performance on square and figure-eight trajectories. The report compares the controller with a baseline combining YOLOv5 detection, SORT tracking, and PD control.

---

### Rope-Climbing Robot with Anti-Trot Gait
**GitHub:** [View Project](https://github.com/eggsyxu/Rope_Climbing_Robot)

I designed and simulated a rope-climbing robot in SolidWorks and ANSYS, optimizing its mechanical structure for gait stability and conducting stress analyses to assess operational reliability under different loads.



---



