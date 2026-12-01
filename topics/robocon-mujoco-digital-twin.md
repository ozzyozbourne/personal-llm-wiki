# CPU-only MuJoCo digital twin for ROBOCON

Lain demonstrated a simulated autonomous run of the ROBOCON 2027 cargo mission: eight boxes delivered and stacked two high across four zones. MuJoCo physics runs at 500 Hz and the control stack at 50 Hz on CPU, without ROS or CUDA. The author reports that the controller uses simulated sensors rather than reading ground-truth object poses.

- **Locomotion:** SuperMimic velocity policy deployed through ONNX.
- **Manipulation:** Two four-degree-of-freedom vacuum arms with inverse kinematics and contact-triggered welds.
- **Perception and localization:** Simulated D435i depth at 160×90 and 10 Hz, plus GLIM using LiDAR and IMU.
- **Navigation and display:** Occupancy-grid A* with pure pursuit. The browser receives pose updates and renders locally using MuJoCo WASM and Three.js.

The project is a reference for separating simulation, autonomy, and visualization. The demo establishes performance in simulation. A follow-up question is how the grasp model and state estimation hold up on physical hardware.

- [Demo and technical thread](https://x.com/Lain_Ego0/status/2127294406781022567)
- [Source code](https://github.com/Lain-Ego0/ROBOCON-Legged-Map)
