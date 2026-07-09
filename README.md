# Conveyor Sorting PLC Control System

A PLC-based conveyor sorting control program implemented in **Structured Text (IEC 61131-3)**, developed and simulated using **OpenPLC Editor**. The system detects boxes on a conveyor, checks their height, and rejects/accepts them based on a finite state machine (FSM).

## Overview

The system is built around a 4-state Finite State Machine:

```
Idle → Running → Sorting → Fault
```

It handles input debouncing, rising-edge detection for the proximity sensor, transit timing, batch counting, and a hardware-monitored E-Stop safety circuit.

## I/O Mapping

| # | Name | Class | Type | Location | Description |
|---|------|-------|------|----------|--------------|
| 0 | `i_Start_PB` | Local | BOOL | %IX0.0 | Start push-button |
| 1 | `i_Prox_Sensor` | Local | BOOL | %IX0.1 | Proximity sensor (box detection) |
| 2 | `i_EStop_Mon` | Local | BOOL | %IX0.2 | E-Stop hardware monitor (healthy = TRUE) |
| 3 | `i_Stop_PB` | Local | BOOL | %IX0.3 | Stop push-button |
| 4 | `i_Tall_Sensor` | Local | BOOL | %IX0.4 | Height sensor |
| 5 | `q_Conv_Motor` | Local | BOOL | %QX0.0 | Conveyor motor output |
| 6 | `q_Reject_Push` | Local | BOOL | %QX0.1 | Reject pusher output |
| 7 | `q_Warn_Light` | Local | BOOL | %QX0.2 | Fault warning beacon |

## Internal Variables

| Name | Type | Purpose |
|------|------|---------|
| `state` | INT | Current FSM state (0=Idle, 1=Running, 2=Sorting, 3=Fault) |
| `b_EStop_Fault` | BOOL | Latched fault flag |
| `b_Batch_Complete` | BOOL | Set when batch of 5 is finished |
| `batch_count` | INT | Current batch item count |
| `ton_DB_Start`, `ton_DB_Stop`, `ton_DB_EStop`, `ton_DB_Prox`, `ton_DB_Tall` | TON | 500 ms debounce timers for each input |
| `db_Start_PB`, `db_Stop_PB`, `db_EStop_Mon`, `db_Prox_Sensor`, `db_Tall_Sensor` | BOOL | Debounced input values |
| `r_trig_Prox` | R_TRIG | Rising-edge detector on proximity sensor |
| `prox_pulse` | BOOL | Single-scan rising-edge pulse |
| `ton_Transit` | TON | 1.5 s transit delay timer (0.75 m ÷ 0.5 m/s) |
| `transit_done` | BOOL | Transit timer done flag |
| `ctu_Batch` | CTU | Batch counter (counts to 5) |
| `ctu_reset` | BOOL | Batch counter reset |

## FSM Logic

**State 0 — Idle**
Motor off, reject off. Transitions to Running when Start is pressed, Stop is not pressed, E-Stop is healthy, and there is no active fault.

**State 1 — Running**
Motor on. Goes back to Idle on Stop/Fault. Goes to Sorting when the proximity sensor detects a box (rising edge).

**State 2 — Sorting**
Motor stays on. A 1.5 s transit timer runs; the reject pusher activates if the height sensor is triggered. On completion, batch count is checked — if 5 items are done, returns to Idle with batch complete; otherwise returns to Running for the next item.

**State 3 — Fault**
Motor and reject outputs forced off. Only clears back to Idle once the E-Stop hardware monitor reports healthy and Stop is not pressed.

## Safety

- E-Stop is monitored via `i_EStop_Mon`, a **hardware-level, Category 0** safety circuit (dual-contact safety relay) — this is wired at the hardware level, not implemented purely in software.
- The PLC program only **monitors** the E-Stop signal and reacts to it; it does not perform the physical safety cutoff.

## Key Techniques Used

- **Debounce**: Each digital input passes through a 500 ms `TON`-based debounce filter to prevent false triggers from mechanical bounce.
- **Rising-edge detection**: The proximity sensor uses `R_TRIG` so each box is counted exactly once, instead of being counted repeatedly across scan cycles.
- **Transit timing**: A `TON` timer models the physical transit delay (0.75 m ÷ 0.5 m/s = 1.5 s).
- **Batch counting**: A `CTU` counter tracks batches of 5 items and auto-resets.

## Development & Testing

- Written in Structured Text and developed in **OpenPLC Editor**.
- Verified via the built-in simulator by forcing input values (`i_Start_PB`, `i_EStop_Mon`, `i_Prox_Sensor`) and observing live variable values in the Debugger panel.
- Confirmed state transitions: Idle → Running → Sorting, with correct motor, timer, and reject-pusher behavior at each stage.

## Repository Contents

- `program.st` — Complete Structured Text source code
- `screenshots/` — Simulation evidence (variable declarations, compile success, live state transitions)

## Verification Checklist

- [x] I/O tags mapped correctly with 500 ms debounce
- [x] States are mutually exclusive (CASE statement)
- [x] Counting occurs only on rising edge (R_TRIG)
- [x] TON/CTU used correctly for transit delay and batch counting
- [x] E-Stop is hardware-first; software only monitors and reacts
