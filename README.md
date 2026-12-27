### Robotics and control

| Project | Summary |
|---|---|
| [diffdrive-ekf-navigation](https://github.com/shahnawaz05/diffdrive-ekf-navigation) | Warehouse delivery robot: an EKF with markers, gyro bias and wheel scale (0.8 cm RMSE over 104 m tours), A* planning, and pure pursuit, DWA and a PPO policy compared on 60 unseen maps with walking people. Includes a ROS 2 / Gazebo package. |
| [arm-kinematics](https://github.com/shahnawaz05/arm-kinematics) | Forward and inverse kinematics for robot arms in C++17, tested against the Modern Robotics library. Levenberg-Marquardt solves 10,000 random UR5e poses in 20 µs on average without heap allocation, and a closed form finds all solutions in 4 µs. |
| [delay-aware-output-feedback](https://github.com/shahnawaz05/delay-aware-output-feedback) | Cart-pole control from encoders through a delayed loop: Kalman filter, LQG, loop transfer recovery and a delay predictor, with exact delay margins for fractional delays, and PID tuning under a delay margin constraint. |
| [robust-cartpole-control](https://github.com/shahnawaz05/robust-cartpole-control) | PID, LQR and PPO on a nonlinear cart-pole, tested on longer poles, pushes, sensor noise and actuator delay, with stability margins and regions of attraction. |

### Safe reinforcement learning

| Project | Summary |
|---|---|
| [constrained-curriculum-ppo](https://github.com/shahnawaz05/constrained-curriculum-ppo) | PPO-Lagrangian from scratch in Safety Gymnasium, five budget schedules with five seeds each. A cost budget curriculum leaves the final multiplier 53% weaker than plain dual ascent; stage gating restores it. |
| [Safe_curriculum](https://github.com/shahnawaz05/Safe_curriculum) | Code for the preprint on curriculum constraint tightening in a gridworld: the curriculum stabilises the multiplier but leaves it 38% lower, and zero shot success falls from 75% to 56%. |

### Reinforcement learning baselines

| Project | Summary |
|---|---|
| [PPO_Cartpole](https://github.com/shahnawaz05/PPO_Cartpole) | PPO from scratch on CartPole-v1, 500/500 in greedy evaluation. |
| [DQN_LunarLander](https://github.com/shahnawaz05/DQN_LunarLander) | DQN from scratch on LunarLander-v3, 95% landings over the last 200 episodes. |
| [Deep-QNetwork_Cartpole](https://github.com/shahnawaz05/Deep-QNetwork_Cartpole) | Minimal DQN on CartPole-v1. |

### Papers

PDFs and code links in [Research-Papers](https://github.com/shahnawaz05/Research-Papers).

---

[shahnawaz05.github.io](https://shahnawaz05.github.io) · shahnawazaliasghar@gmail.com
