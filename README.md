# Regenerative Wheel Energy

> Recovering lost braking energy from the wheels of an electric vehicle and returning it to the battery.

---

## 1. Overview

When an electric vehicle brakes or decelerates, its kinetic energy has to be reduced. Without energy recovery, much of this energy is dissipated as heat. **Regenerative Wheel Energy** is a project that captures part of this energy from the wheel and converts it into electrical energy, which is stored back in the battery.

## 2. Problem Statement

During braking or deceleration, the vehicle's kinetic energy must be reduced. In conventional braking, much of this energy is lost as heat. This wasted energy could be reused to improve the efficiency and range of electric vehicles.

## 3. Objective

To recover useful energy from the wheels during braking and store it in the battery, improving the overall energy utilization of an electric vehicle.

## 4. Proposed Solution

The motor acts as a generator during braking:

```text
Wheel -> Motor / Generator -> Electrical Energy -> Converter -> Battery
```

## 5. How the System Works

| Stage | What happens |
| --- | --- |
| **1. Normal driving** | Battery -> Inverter -> Motor -> Wheels |
| **2. Braking** | The wheel drives the motor, which now acts as a generator and produces electrical energy |
| **3. Recovery** | Generated energy -> Converter -> Battery |

## 6. Main Components

| No. | Component | Function |
| --- | --- | --- |
| 1 | Electric motor | Drives the wheels and acts as a generator during braking |
| 2 | EV battery | Stores and supplies electrical energy |
| 3 | Inverter / controller | Controls the power delivered to the motor |
| 4 | Recovery system | Recovers part of the braking energy |

## 7. Advantages

- Improved energy utilization: recovers part of the energy lost during braking
- Better energy efficiency: makes better use of the available energy
- Environmental benefit: improved efficiency can reduce energy consumption
- Potential cost benefit: better energy utilization may reduce the external energy required

## 8. Sustainable Development Goals

- **SDG 7:** Affordable and Clean Energy. Efficient use of clean energy and energy recovery.
- **SDG 9:** Industry, Innovation and Infrastructure. Encourages EV technology innovation.
- **SDG 11:** Sustainable Cities and Communities. Supports cleaner and more efficient transportation.

## 9. Conclusion

The project shows how part of the energy normally lost during braking can be recovered from the wheels and returned to the battery, making electric vehicles more efficient.

## 10. Future Scope

- Advanced regenerative-braking control
- Automatic energy-recovery optimization
- IoT-based real-time monitoring

## 11. Repository Contents

```text
regenerative-wheel-energy/
├── README.md
├── LICENSE
├── docs/        project report and presentation, if you add them
├── images/      diagrams and photos of the project
└── hardware/    drawings, CAD files and circuit diagrams, if any
```

## 12. License

This project is released under the **MIT License**. See the [LICENSE](LICENSE) file.

---

*Recover Energy. Improve EV Efficiency.*
