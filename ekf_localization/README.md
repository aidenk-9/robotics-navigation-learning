This project simulates localization for a PX4-Style ground robot using an Extended Kalman Filter

The robot follows nonlinear motion dynamics: 

x_{k + 1} = x_k = v * cos(theta)  dt
y_{k + 1} = y_k = v * sin(theta)  dt
theta_{k + 1} = theta_k + omega  dt

Noisy GPS measurements are used to estimate the robot state

The EKF fuses motion predictions with sensor measurements to produce an improved estimate of robot pose.

## Goals

- Implement nonlinear state-space modeling
- Derive and use jacobians for EKF linearization
- Simulate noisy sensor measurements
- Compare ground truth vs estimated trajectory