# Grinding Aid System Automation

An automated design for the **grinding aid (chemical dosing) system** that feeds two cement mills (CM1, CM2)
and a roller press (RP) at a cement plant. It replaces manual pump handling with a **PLC + HMI + VFD**
control system and field sensors, so the chemical is fed at the right flow rate and the pumps are
protected from faults.

> Industrial training project · INSEE Cement (Sri Lanka) · Jun – Aug 2025
> Design stage: sensor selection, control logic and flowcharts.

---

## The process

```
 Bowser (truck) --M1--> Tank 01 --M2 / M3--> Tank 02 --M4 + VFD--> CM1 / CM2 / RP
                         (storage)             (day tank)            (variable flow rate)
```

- **M1** unloads the chemical from the bowser into Tank 01.
- **M2 / M3** transfer it from Tank 01 to Tank 02.
- **M4** doses Tank 02 into the mill; a **VFD** changes the motor speed to match the flow **set point**
  entered on the HMI.

## Sensors proposed

| Sensor | Type | Qty | Purpose |
|---|---|---|---|
| Level | Radar level sensor | 2 | Tank 01 / Tank 02 full and empty |
| Temperature | RTD | 2 | Chemical temperature in each tank |
| Pressure | Pressure transmitter | 2 | Pump line pressure |
| Flow | Turbine flow sensor | 3 | Confirms each pump is really moving liquid |
| Proximity | Proximity sensor | 1 | Confirms the bowser hose is connected |

## Control logic

Each pump has its own start logic with safety checks before and while running:

- **Emergency / stop button** stops the pump at once and shows "System Stop".
- **Tank full / empty** (level sensors) stops the pump and shows the reason on the HMI.
- **Flow check**: if the motor runs but its flow sensor sees no flow, the pump stops with
  "motor or flow sensor not working" (protects against dry running and broken sensors).
- **Bowser not connected** (proximity sensor) blocks M1 from starting.
- **Interlocks** between M1, M2 and M3 so pumps don't run against a fault in the next stage.
- **Tank 02 empty**: the operator is asked whether to refill Tank 02 and continue
  (M2 starts, waits 30 s, then dosing continues).
- **Dosing (M4)**: the HMI flow set point (`Setpoint01`) is sent to the VFD; a new set point can be
  entered while running.

![Pump control flowcharts](flowcharts/pump_control_flowcharts.png)

## Files

| File | What it is |
|---|---|
| [`docs/Grinding_Aid_System_Automation.pdf`](docs/Grinding_Aid_System_Automation.pdf) | Design document: sensors, layout, PLC / HMI / VFD system |
| `docs/Grinding_Aid_System_Automation.docx` | Same document, editable (Word) |
| `flowcharts/pump_control_flowcharts.drawio` | Control flowcharts for M1, M2 / M3 and M4 (open in [draw.io](https://app.diagrams.net)) |
| `flowcharts/pump_control_flowcharts.png` | Picture of the flowcharts |
| `flowcharts/pump_control_flowcharts_v1.drawio` | First draft of the flowcharts |

## Skills

Industrial automation · Process control · PLC / HMI / VFD system design · Instrumentation and sensor selection · Control flowcharts

## Author

**Nawod Yohan** · Electronics & Automation
[LinkedIn](https://www.linkedin.com/in/nawod-yohan-mihiranga) · [Instagram](https://www.instagram.com/nawod.yohan/)
