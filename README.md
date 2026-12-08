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

## PLC program (Siemens TIA Portal V17, S7-1200)

A proposed PLC program written from the flowcharts above, in **SCL** source files that import into TIA Portal.

> This is a design proposal, not the program running at the plant. Test it in PLCSIM before any real use.

**Hardware:** CPU 1214C DC/DC/DC + SM 1231 AI8 (levels, flows, temperatures, pressure) + SM 1232 AQ2 (VFD speed).

| Block | What it does |
|---|---|
| `FB_Pump` | One pump: start only if all permissives are OK, stop on any trip, **flow proving** (running but no flow for 5 s = "motor or flow sensor not working", latched until reset) |
| `FB_FlowControl` | PI control: changes the M4 VFD speed so the dosing flow follows `Setpoint01` |
| `Main` (OB1) | Scales the 4-20 mA signals, then runs M1, M2, M3, M4 with the interlocks from the flowcharts, the Tank 02 refill question, HMI messages and lamps |
| `Cyclic interrupt` (OB30) | Runs the M4 flow controller every 100 ms |
| `HMI` (DB) | Set point, operator buttons, process values and every flowchart message |

**Interlocks implemented**

| Pump | Stops when |
|---|---|
| M1 (bowser → Tank 01) | E-stop, stop button, Tank 01 full, bowser not connected, M1 no flow, M2 running with no flow |
| M2 (Tank 01 → Tank 02) | E-stop M2 or M3, stop button, Tank 01 empty, Tank 02 full, M2 no flow, M3 no flow |
| M3 (from Tank 02) | E-stop M3, stop button, Tank 02 empty (asks "fill Tank 02 and continue?": Yes → M2 runs 30 s, then M3 restarts), M3 no flow |
| M4 (dosing, VFD) | E-stop, stop button, Tank 02 empty, M4 no flow |

**I/O list:** [`plc/PLC_Tags_GrindingAid.xlsx`](plc/PLC_Tags_GrindingAid.xlsx) (10 DI, 6 DQ, 8 AI, 1 AQ).

### Import into TIA Portal

1. New project → add **CPU 1214C DC/DC/DC**, an **SM 1231 AI8** and an **SM 1232 AQ2** (check the AI/AQ start addresses are 96, or change them in the tag file).
2. **PLC tags → Default tag table → Import** `plc/PLC_Tags_GrindingAid.xlsx`.
3. **External source files → Add new external file**, add all files in `plc/source/` (01 to 06).
4. Select them all → right-click → **Generate blocks from source**.
5. Compile, then test with **PLCSIM**.

## Files

| File | What it is |
|---|---|
| [`docs/Grinding_Aid_System_Automation.pdf`](docs/Grinding_Aid_System_Automation.pdf) | Design document: sensors, layout, PLC / HMI / VFD system |
| `docs/Grinding_Aid_System_Automation.docx` | Same document, editable (Word) |
| `flowcharts/pump_control_flowcharts.drawio` | Control flowcharts for M1, M2 / M3 and M4 (open in [draw.io](https://app.diagrams.net)) |
| `flowcharts/pump_control_flowcharts.png` | Picture of the flowcharts |
| `flowcharts/pump_control_flowcharts_v1.drawio` | First draft of the flowcharts |
| `plc/source/*.scl` | PLC program (SCL source files for TIA Portal) |
| `plc/PLC_Tags_GrindingAid.xlsx` | PLC tag table / I/O list (TIA Portal import file) |

## Skills

Industrial automation · Process control · Siemens S7-1200 / TIA Portal · SCL programming · PLC / HMI / VFD system design · PI flow control · Instrumentation and sensor selection · Control flowcharts

## Author

**Nawod Yohan** · Electronics & Automation
[LinkedIn](https://www.linkedin.com/in/nawod-yohan-mihiranga) · [Instagram](https://www.instagram.com/nawod.yohan/)
