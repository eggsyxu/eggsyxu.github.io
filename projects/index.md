---
layout: single
locale: en-US
lang: en
translation_en: /projects/
translation_zh: /zh/projects/
title: "Projects"
permalink: /projects/
---

### Development and Autonomous Navigation of 8-DOF and 12-DOF Quadruped Robots
**GitHub:** [View Project](https://github.com/eggsyxu/Pangolin_SCU/tree/master)

Led image recognition and object detection development using RealSense and YOLO, with sensor fusion of lidar and IMU for mapping. Designed and simulated a 12-DOF quadruped robot��s leg mechanics to enhance stability and mobility through optimized gait patterns.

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

Developed autonomous driving decision algorithms with reinforcement learning and Spiking Neural Networks (SNN). Designed a custom motor controller and USB communication hub for Jetson Orin NX, interfacing with radar and camera sensors. Successfully validated the SNN-based decision-making in scaled-down sandbox environments.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/3IOFvaw55YE"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>


---

### Vision�CLanguage�CAction for Robotic Block Stacking

This project explores vision�Clanguage�Caction (VLA) control for tabletop manipulation. The demo shows a robotic arm picking up colored blocks and stacking them one at a time. The task illustrates how visual observations and language instructions can guide a sequence of grasps and placements.

**Demo Video**

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/kJT-8Vv3yDk"
          title="VLA robotic block stacking demo"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### Nonlinear MPC for a Planar Biped using Contact-Constrained Trajectory Optimization  
**Report**: [PDF](/assets/pdfs/Guangxuan_Xu_ROB599_2_final_report.pdf) | **GitHub:** [View Project](https://github.com/eggsyxu/ROB_599_2)

Developed a nonlinear model pre-dictive
control framework for a 5-link biped robot with a contact-constrained
trajectory optimization method to generate squating,
walking and jumping motion.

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

This project investigates the problem of robot localization for a PR2 robot navigating in an
environment with obstacles. A simple location sensor is implemented in PyBullet to provide
noisy observations of the robot��s true position. Given a predeffned and nontrivial navigation
path, the robot��s pose is estimated online using two probabilistic state estimation methods: a
Kalman fflter and a particle fflter.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/6-SGbZfGWPM?si=MTVIWkc7AJmYrvgs"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---

### EMG-Controlled Robotic Arm for Grasping Tasks  
**GitHub:** [View Project](https://github.com/eggsyxu/EMG_Signal_Control_Robotics_Arm)

Designed a bio-interfacing control system for a 4-DOF robotic arm using EMG signals from the human hand. Developed custom amplification and band-pass filtering circuits, implemented rule-based signal classification to identify muscle activation patterns, and mapped them to robotic arm commands including forward, backward, lateral motion, and grasp. Applied forward kinematics to achieve precise real-time control of the end-effector.

**Demo Video**  
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe src="https://www.youtube.com/embed/ASXWjdyEQyk?si=_5n6_MFQx-LjDzIV"
          frameborder="0"
          allowfullscreen
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
  </iframe>
</div>

---


### Soft Robotics Gripper with Rich Sensing  
**GitHub:** [View Project](https://github.com/eggsyxu/Soft_Gripper_with_Flexible_Thermal_and_Pressure_Sensor)

Engineered a soft robotic gripper using 3D-printed molds and custom-designed thermal/pressure sensors. Performed simulations in ANSYS and developed a closed-loop control circuit with STM32 to ensure precise manipulation and robust data collection.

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

Developed a vision-based drone controller that uses Soft Actor-Critic (SAC) to turn onboard RGB images into velocity commands. Trained the policy in AirSim, visualized tracking in RViz, and evaluated its performance on square and figure-eight trajectories. The report compares the learned controller with a baseline that combines YOLOv5 detection, SORT tracking, and PD control.

---

### Rope-Climbing Robot with Anti-Trot Gait  
**GitHub:** [View Project](https://github.com/eggsyxu/Rope_Climbing_Robot)

Designed and simulated a rope-climbing robot in SolidWorks and ANSYS, optimizing mechanical structures for gait stability. Conducted stress analyses to ensure operational reliability under various load conditions.



---



