# 7.1 Motor Sizing Calculations

## Cradle Rocking Motor Calculations

### Mass Calculation

| Component                 | Mass (kg) |
| ------------------------- | --------: |
| Acrylic Structure         |      2.91 |
| Nylon Rods and Fasteners  |      0.10 |
| Electronic Components     |      0.20 |
| Design Load (Baby Weight) |      2.00 |
| **Total Mass**            |  **5.21** |

### Force Calculation

Acceleration due to gravity:

g = 9.81 m/s²

Force acting on the cradle:

F = m × g

F = 5.21 × 9.81

F = **51.11 N**

### Torque Calculation

Assumed crank radius:

r = 50 mm = 0.05 m

Estimated torque required:

T = F × r

T = 51.11 × 0.05

T = **2.56 N·m**

Applying a Factor of Safety (F.O.S = 1.5):

T(total) = 2.56 × 1.5

T(total) = **3.84 N·m**

T(total) = **3840 N-mm**

### Motor Selection

**Selected Motor:** 12 V Metal Gear Motor
**Motor Speed:** 30 RPM
**Current Rating:** 300 mA

The selected 12 V, 30 RPM metal gear motor provides smooth and controlled oscillatory motion for the cradle. The low-speed operation ensures safe and comfortable rocking while minimizing vibration and power consumption. The motor provides sufficient torque to drive the crank-and-rod mechanism used in the cradle.

---

# 7.2 Adapter Calculations

## Adapter Selection

Current consumed by DC gear motor:

I₁ = 300 mA

Current consumed by ESP32:

I₂ = 200 mA

Current consumed by sensors (Motion, Sound and Moisture):

I₃ = 90 mA

Total current:

I(total) = I₁ + I₂ + I₃

I(total) = 300 + 200 + 90

I(total) = **590 mA**

Including a 20% safety margin:

I(rated) = 590 × 1.2

I(rated) = **708 mA**

Supply Voltage:

V = **12 V**

## Final Adapter Selection

Based on the total current requirement and safety margin, a **12 V, 2 A DC adapter** is suitable for powering the complete smart baby cradle system.

| Component                          |       Current |
| ---------------------------------- | ------------: |
| 12 V Metal Gear Motor              |        300 mA |
| ESP32                              |        200 mA |
| Motion, Sound and Moisture Sensors |         90 mA |
| **Total Current Requirement**      |    **590 mA** |
| **Rated Current**                  |    **708 mA** |
| **Selected Adapter**               | **12 V, 2 A** |





## Note: **Design Load:** The cradle was designed considering a maximum baby weight of 2 kg for prototype evaluation.