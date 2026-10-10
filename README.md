# Garden Watering System

Smart monitoring and control extension for an existing **Gardena MicroDrip irrigation system** (the older generation with red accents).

Battery-powered sensor nodes in the raised beds measure **soil moisture** and **temperature** and report wirelessly to a **base station**, which switches the **Gardena "Select" irrigation pump** based on the measured conditions.

## Goals

- Water each raised bed only when it actually needs it
- Reuse the existing Gardena MicroDrip installation instead of replacing it
- Keep the sensor nodes small, cheap and battery-powered (no cables through the garden)
- Build everything from parts that are easy to get in Germany

## Requirements

| Area | Requirement |
|---|---|
| Sourcing | All components must be available in Germany |
| Enclosures | 3D-printed; must survive at least one year outdoors in direct sun |
| Sensors | Battery-powered, wireless link to the base station |
| Irrigation | Integrate into the old Gardena MicroDrip system (red accents) |
| Pump | Base station controls the Gardena "Select" pump via its single coax connector |
| Garden layout | Mostly raised bed boxes, each with its own garden hose connection |

## System overview

```
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │ Sensor node  │   │ Sensor node  │   │ Sensor node  │   one or more per raised bed
 │ moisture +   │   │ moisture +   │   │ moisture +   │   battery-powered
 │ temperature  │   │ temperature  │   │ temperature  │
 └──────┬───────┘   └──────┬───────┘   └──────┬───────┘
        │      wireless     │                  │
        └──────────────┬────┴──────────────────┘
                       ▼
               ┌───────────────┐
               │ Base station  │  collects readings, decides when to water
               └───────┬───────┘
                       │ coax connector
                       ▼
               ┌───────────────┐        ┌──────────────────────────┐
               │ Gardena       │ ─────▶ │ Garden hose per raised   │
               │ "Select" pump │        │ bed → MicroDrip lines    │
               └───────────────┘        └──────────────────────────┘
```

### Components

- **Sensor node** – soil moisture and temperature sensor, microcontroller, radio and battery in a 3D-printed, weatherproof enclosure. Sleeps most of the time and wakes up periodically to report.
- **Base station** – receives sensor data, applies the watering logic and switches the pump through its coax control input.
- **Hydraulics** – the existing Gardena MicroDrip lines. Each raised bed has its own hose connection, which allows per-bed control later (e.g. with valves).

## Open decisions

- [ ] Wireless protocol between sensors and base station (range, power use, cost)
- [ ] Microcontroller platform for sensor nodes and base station
- [ ] Soil moisture sensor type (capacitive sensors are preferred over resistive ones, which corrode)
- [ ] Battery type and target runtime
- [ ] Electrical interface of the Gardena "Select" coax connector
- [ ] Watering per bed (valves per hose connection) or all beds at once
- [ ] UV-resistant filament for enclosures (e.g. ASA)
- [ ] Optional: logging, dashboard or smart-home integration

## Repository structure (planned)

```
docs/        Design notes, research, wiring diagrams
hardware/    Schematics, PCB files, bill of materials
enclosures/  3D models (CAD source + STL/3MF) for sensor nodes and base station
firmware/
  sensor/    Sensor node firmware
  base/      Base station firmware
```

## Status

Early planning – requirements collected, hardware not yet selected.
