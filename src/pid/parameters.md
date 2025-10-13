# PID Parameters

A **PID controller** (Proportional–Integral–Derivative) regulates a process variable by minimizing the error between the setpoint and actual value.

## Parameters:
- **P (Proportional)**: Amplifies the error.  
  \( u(t) = K_p \cdot e(t) \)
- **I (Integral)**: Eliminates steady-state error by integrating over time.  
  \( u(t) = K_i \int e(t) dt \)
- **D (Derivative)**: Predicts future error, stabilizing the system.  
  \( u(t) = K_d \frac{de(t)}{dt} \)

## Example
For a temperature control loop:

- \( K_p = 2.0 \)
- \( K_i = 1.0 \)
- \( K_d = 0.5 \)

This will react fast to changes, correct offsets, and dampen oscillations.
