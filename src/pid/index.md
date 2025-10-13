# PID Controllers

```mermaid
graph LR
  SP[Setpoint] --> E[Error]
  E --> PID[PID Controller]
  PID --> G[PT1 Plant]
  G --> PV[Process Variable]
  PV -->|Feedback| E

