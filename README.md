# 2023 Aprilia-RS660-CANbus

Using Claude to mine CAN devices and functions for my RS660. These may not be 100%. 

Current state: 
Engine / ECU
- 0x100 ECU_GearRPM — Gear, EngineRPM
- 0x106 ECU_106 — Torque_Raw
- 0x108 ECU_Throttle — ThrottleValve (ECU opening, full=172)
- 0x114 ECU_Injection — FuelInjection_Raw (pulse width/quantity)
- 0x200 ECU_TempVolts — CoolantTemp, BatteryVoltage (**AI noticed the fan isn't on CAN, but the voltage drops 0.2v when it comes on) 
- 0x601 Dash_601 — ThrottleGrip, DashReadout (dash speed)

Rider inputs / switches
- 0x102 Levers_Stand — SideStand, ClutchSwitch, Rear/Front BrakeSwitch
- 0x104 Mode_TC — RidingMode, TractionControlActive
- 0x300 Switches_Left — TurnCancel/Right/Left, Cruise Left/Down/Up, Cursor R/D/U/L

ABS / chassis
- 0x209 ABS_VehicleSpeed — VehicleSpeed
- 0x260 ABS_WheelSpeeds — Front/Rear WheelSpeed
- 0x261 ABS_BrakePressure — FrontBrakePressure

IMU (all ~197 Hz, each with counter+checksum)
- 0x274 IMU_Lean — LeanAngle
- 0x275 IMU_Rates — Roll/Pitch/Yaw rate
- 0x276 IMU_Accel — Long/Lat/Vert accel
- 0x277 IMU_277 — (counter/checksum only)

Dash / lights
- 0x220 Dash_Lamps — HardBrakingFlag, R/L turn lamps, HighBeam, DRL (the RS660 has a 'hard braking' flag, who knew) 
- 0x222 Dash_Fuel — FuelLevel
- 0x250 Headlight — HighBeam, Horn
- 0x224 / 0x226 / 0x228 / 0x230 — dash frames, no signals decoded yet
- 0x112 Unknown_112 — undecoded

Totals: 24 messages, ~108 signal slots (many are counter/checksum bytes). For fuel work the usable ones are RPM, ThrottleValve, FuelInjection_Raw, CoolantTemp, Gear — and notably no lambda/AFR anywhere.

WIP: losing traction repeatedly to fine-tune ABS and traction control signals, dashboard signals.

Will update this file when I get improved data. Feel free to reach out of you have questions for improvements.

<video width="100%" controls>
  <source src="assets/videos/Screen_Recording_20261206_095409.mp4" type="video/mp4">
</video>







