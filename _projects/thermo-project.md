---
layout: project
title: Thermo Portfolio
description: Portfolio completed for MAE2210
image: /assets/images/spaceship-design.jpg
---
# MAE 2210 Automobile Air-Conditioning: R-1234yf Conversion

## Part A: Pressure Calculations

1. P₁ = P₄ = P_sat(5 °C) = 3.731 bar (abs) = 373.1 kPa
2. P₂ = P₃ = P_sat(50 °C) = 13.023 bar (abs) = 1302.3 kPa
3. Pressure ratios:
   - r_p,yf = P₂/P₁ = 13.023 / 3.731 = **3.49**
   - r_p,134a = 13.189 / 3.626 = **3.64**
   - r_p,yf / r_p,134a = 3.49 / 3.64 = **0.960**

## Part B: Determining States

### 1. State 1 (saturated vapor at 5 °C)

- h₁ = h_g = 366.52 kJ/kg
- s₁ = s_g = 1.5987 kJ/(kg·K)
- v₁ = v_g = 0.048235 m³/kg

### 2. State 3 (saturated liquid at 50 °C)

- h₃ = h_f = 269.85 kJ/kg
- s₃ = s_f = 1.2312 kJ/(kg·K)
- v₃ = v_f = 0.0010097 m³/kg

### 3. State 4 (isenthalpic expansion, h₄ = h₃)

x₄ = (h₄ − h_f) / (h_g − h_f) = (269.85 − 206.51) / (366.52 − 206.51) = 63.34 / 160.01 = **0.396**

### 4. State 2s (isentropic compression, s₂s = s₁)

x₂s = (s₁ − s_f) / (s_g − s_f) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.3675 / 0.3780 = **0.9722**

h₂s = h_f + x₂s (h_g − h_f) = 269.85 + 0.9722 (391.98 − 269.85) = **388.59 kJ/kg**

State 2s lies inside the saturation dome (wet vapor).

### 5. State 2 (actual compressor outlet)

h₂ = h₁ + (h₂s − h₁)/η_c = 366.52 + (388.59 − 366.52)/0.75 = 366.52 + 22.07/0.75 = **395.94 kJ/kg**

Temperature of state 2, interpolated from the superheated table at h₂ = 395.94 kJ/kg:

- T(13 bar) = 50 + 5 · (395.94 − 392.0)/(398.3 − 392.0) = 53.13 °C
- T(14 bar) = 55 + 5 · (395.94 − 395.8)/(402.2 − 395.8) = 55.11 °C
- T₂ = 53.13 + (13.023 − 13)/(14 − 13) · (55.11 − 53.13) ≈ **53.2 °C**

### R-1234yf State Table

| State | Phase | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) | x |
|---|---|---|---|---|---|---|---|
| 1 | Sat. vapor | 3.731 | 5 | 366.52 | 1.5987 | 0.048 | 1 |
| 2s | Wet vapor | 13.023 | 50 | 388.59 | 1.5987 | | 0.972 |
| 2 | Superheated | 13.023 | 53.2 | 395.94 | 1.620 | | |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | 1.2312 | 0.001 | 0 |
| 4 | Two-phase mixture | 3.731 | 5 | 269.85 | 1.2511 | | 0.396 |

## Part C: System Performance Calculations

1. Refrigeration effect: q_e = h₁ − h₄ = h₁ − h₃ = 366.52 − 269.85 = **96.67 kJ/kg**
2. Mass flow rate: ṁ_yf = Q̇_e / q_e = 6.50 kW / 96.67 kJ/kg = **0.06724 kg/s**
3. Compressor power: Ẇ_c = ṁ (h₂ − h₁) = (0.06724 kg/s)(395.94 − 366.52 kJ/kg) = (0.06724)(29.42) = **1.98 kW**
4. Cooling COP: COP_R = Q̇_e / Ẇ_c = 6.50 / 1.978 = **3.29**
5. Condenser heat rejection: Q̇_c = Q̇_e + Ẇ_c = 6.50 + 1.98 = **8.48 kW**
6. Compressor inlet volume flow: V̇₁ = ṁ v₁ = (0.06724 kg/s)(0.048235 m³/kg) = 0.003243 m³/s = **11.68 m³/h**

## Comparison Table

| Quantity | R-134a (baseline) | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure P₁ (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure P₂ (bar abs) | 13.189 | 13.023 | −1.3% |
| Pressure ratio r_p | 3.64 | 3.49 | −4.0% |
| Throttle-exit quality x₄ | 0.329 | 0.396 | +0.067 |
| Refrigeration effect q_e (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Actual compressor work h₂ − h₁ (kJ/kg) | 35.56 | 29.42 | −17.2% |
| Compressor discharge enthalpy h₂ (kJ/kg) | 286.22 | 395.94 | n/a (different reference states) |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.29 | −9.6% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Displacement ratio | 1 | 1.146 | +14.6% |

## Brief Engineering Discussion of the Changes

The current compressor must run faster so the speed can either be increased or replaced by a faster one. This is because the inlet volume flow increases despite the pressure ratio decreasing. Due to the power rising, the motor and clutch must be re-sized for the new load. The refrigerant is chemically different from R-134a, so the oil, seals, and materials must be compatible. The expansion valve must be switched to accommodate for the pressure drop and the new, less-dense liquid. If not, the evaporator gets messed up. Hose and line diameters may need to change. Lastly, R-1234yf is flammable unlike R-134a. This affects leak detection, service fittings, and safety design.