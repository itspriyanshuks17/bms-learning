# EV Architecture, CAN Protocol & CANoe — Study Notes
**For: GET, Functional Testing (BMS Team) — Marquardt India**
**Background: BTech Cloud Computing → transitioning into Automotive Embedded Testing**

## PART 0: EV Architecture Primer (context before BMS)

### 0.1 Why this matters for you
Your team works on **BMS (Battery Management System)** — the "brain" of the EV's battery pack. To test it meaningfully, you need to know where it sits in the bigger picture.

### 0.2 High-level EV architecture
An EV replaces the engine + fuel system of an ICE car with:

| ICE Car Component | EV Equivalent |
|---|---|
| Engine | Electric Motor(s) |
| Fuel Tank | Battery Pack (HV Battery) |
| Fuel Injection ECU | Motor Controller / Inverter |
| Alternator | On-Board Charger (OBC) + regen braking |
| — | **BMS (Battery Management System)** — no ICE equivalent |

**Major EV subsystems (ECUs) you'll hear about:**
- **BMS** — monitors/protects/manages the battery pack (your team)
- **VCU** (Vehicle Control Unit) — the "orchestrator," decides torque requests, drive mode, etc.
- **MCU/Inverter** — converts battery DC to AC for the motor, controls torque
- **OBC** (On-Board Charger) — AC charging (wall charger → battery)
- **DC-DC Converter** — steps down HV battery voltage to 12V for lights, infotainment, etc.
- **TMS** (Thermal Management System) — cooling for battery/motor
- **Cluster/Infotainment** — driver-facing display
- Various body ECUs (doors, HVAC, seats etc.) — like in any car

All these ECUs "talk" to each other over **in-vehicle networks** — mainly **CAN**, sometimes CAN-FD, LIN, or Ethernet for high-bandwidth stuff (cameras, ADAS).

### 0.3 Where BMS fits
- BMS constantly measures **cell voltages, pack current, temperatures**.
- It calculates **SOC (State of Charge)**, **SOH (State of Health)**, **SOP (State of Power)**.
- It enforces safety: opens/closes **contactors** (big relays) to isolate the battery if something's wrong (overvoltage, overtemperature, short circuit).
- It talks to VCU ("I can give you this much power right now"), to the charger ("charge me at this current"), and often has multiple sub-modules:
  - **BMS Master** — main controller, does the "thinking"
  - **CMU/CSC** (Cell Monitoring/Supervision Units) — slave boards near the cells, measure individual cell voltage/temp, report to master (often over an internal daisy-chain bus, sometimes isoSPI, sometimes internal CAN)

As a **functional tester**, you'll likely test things like:
- Does BMS report correct SOC/SOH over CAN?
- Does BMS open contactors within spec time when a fault is injected (e.g., overvoltage)?
- Does BMS respond correctly to diagnostic requests (UDS)?
- Does BMS behave correctly under CAN bus errors (bus-off, arbitration loss, etc.)?

This is exactly why you're learning **CAN + CANoe + CAPL + UDS** — these are the *tools and protocols* used to simulate the rest of the vehicle and inject test conditions onto the BMS.

---

## PART 1: CANoe Software — Intro

### 1.1 What is CANoe?
- CANoe (by **Vector Informatik**) is the industry-standard tool for **development, testing, and analysis of ECU networks** (CAN, CAN-FD, LIN, FlexRay, Ethernet).
- Think of it like this: your BMS is one "microservice." In the real car, it talks to 10+ other "microservices" (ECUs). In the lab, you don't have the whole car — so CANoe **simulates all the other ECUs** and lets you:
  - **Send/receive messages** on the bus (like Postman sending API calls)
  - **Monitor traffic** (like Wireshark)
  - **Automate test cases** (like a test automation framework, e.g., Selenium/pytest but for vehicle networks)
  - **Inject faults** (disconnect a wire virtually, corrupt a message, etc.)

### 1.2 Why testers need it
Your job as a Functional Tester will likely involve:
1. Writing/executing **test cases** in CANoe (often via CAPL or CANoe's Test Feature Set) that verify BMS behaves per its requirement spec.
2. Using CANoe to **simulate the rest of the vehicle network** (VCU, charger, etc.) so the real BMS (your Device Under Test / DUT) "thinks" it's in a real car.
3. **Logging and analyzing** CAN traffic to debug failures.

---

## PART 2: Feature and Hardware Setup

### 2.1 Hardware you'll encounter
- **VN1610 / VN1630 / VN7600** etc. — Vector hardware interfaces that connect your laptop (running CANoe) to the physical CAN bus.
- **Breakout boxes / interface boards** — let you tap into the wiring harness of the DUT (BMS) to access CAN-High/CAN-Low lines, power, ignition lines, etc.
- **Power supply** — BMS needs to be powered (12V/24V typically for the control side; HV side may use a battery simulator or actual pack/cell simulator).
- **Cell simulators / battery simulators** — since you can't always have live battery cells on a test bench (safety, cost), labs often use **cell simulator hardware** that mimics individual cell voltages/temperatures so you can test BMS logic (like fake overvoltage) safely.

### 2.2 CANoe software setup basics
- **Configuration (.cfg file)** — the "project" file in CANoe; contains the network setup, simulation nodes, panels, test modules etc.
- **Database (.dbc file)** — defines all CAN messages and signals for the vehicle network (more in Part 10).
- **Desktop/Panels** — GUI elements you build to visualize/inject signals (Part 11).
- **Simulation Setup vs Test Setup** — Simulation Setup = the network + simulated nodes; Test Setup = your actual test cases/modules that get executed against the DUT.

---

## PART 3: Working of CAN Protocol

### 3.1 Why CAN exists
Before CAN, cars used point-to-point wiring — every sensor/actuator wired directly to relevant units = wiring nightmare. **CAN (Controller Area Network)**, developed by Bosch (1980s), lets **many ECUs share a single pair of wires** and communicate via broadcast messages.

### 3.2 Core characteristics
- **Multi-master, broadcast bus**: any node can transmit when the bus is idle; every node receives every message (they filter what they care about — like a pub/sub system where everyone gets everything and you filter locally).
- **Two wires: CAN-High and CAN-Low** — differential signaling, which makes it noise-resistant (important in a car full of electrical interference from motors, inverters etc.).
- **No fixed "addresses" for nodes** — instead, messages have **Identifiers (IDs)** that indicate content and priority, not source/destination (this is different from typical networking you know, like TCP/IP with source/dest addresses).
- **CSMA/CR** — Carrier Sense Multiple Access with **Collision Resolution** (not just collision detection like old Ethernet). This is CAN's killer feature: collisions don't cause retransmission delays — they're resolved **without any data loss**, via bitwise arbitration (see 3.3).

### 3.3 Bus states & arbitration (the "how")
- The bus idle state = **recessive (logical 1)**.
- A **dominant bit (logical 0)** always overwrites a recessive bit if both are driven simultaneously (like an AND-wired bus).
- When multiple nodes start transmitting at the same time, they transmit their ID bit by bit. Each node also *reads back* the bus while transmitting. If a node sends a recessive bit but reads back a dominant bit, it knows it "lost" arbitration — it stops transmitting immediately and waits, without corrupting the message from the winning node.
- **Lower numerical ID = higher priority** (more dominant bits early on = wins arbitration). This is why ID choice is a design decision, not just a label.

### 3.4 Bit timing (brief)
- Each bit has segments: **Sync, Propagation, Phase Segment 1, Phase Segment 2** — used to keep all nodes' clocks synchronized despite each having its own oscillator. You don't need deep math here as a functional tester, but know that **baud rate mismatches** are a classic root cause of communication failures you'll debug (e.g., 500 kbps vs 250 kbps mismatch = garbage/no communication).

---

## PART 4: Identifier & Message Priorities

### 4.1 Identifier types
- **Standard CAN (CAN 2.0A)**: 11-bit identifier → 2048 possible IDs.
- **Extended CAN (CAN 2.0B)**: 29-bit identifier → ~536 million possible IDs. Used when more unique IDs are needed (common in complex vehicle networks, J1939 for commercial vehicles uses 29-bit).

### 4.2 Priority mechanics
- Lower ID value = transmitted first when bit-by-bit dominant/recessive comparison happens = **higher priority**.
- Example: ID `0x100` beats ID `0x200` in arbitration, because binary `0x100` has more leading zeros (dominant bits) than `0x200` at the point they start to differ.
- Design implication: safety-critical, time-critical messages (e.g., "BMS FAULT / OPEN CONTACTOR NOW") are given **low numeric IDs**, so they always win the bus over less urgent messages (like infotainment status).

---

## PART 5: Types of Messages (Frames) in CAN

CAN has **4 frame types**:

### 5.1 Data Frame
- Carries actual data (0–8 bytes in classic CAN; up to 64 bytes in CAN-FD).
- Structure (classic CAN, simplified):
  1. **Start of Frame (SOF)** — 1 dominant bit, signals start
  2. **Arbitration field** — the ID (11 or 29 bits) + RTR bit
  3. **Control field** — IDE bit, reserved bit, **DLC (Data Length Code)** — tells receivers how many data bytes follow
  4. **Data field** — 0–8 bytes of actual payload
  5. **CRC field** — 15-bit checksum + CRC delimiter, for error detection
  6. **ACK field** — transmitter sends recessive, any receiver that got the frame correctly overwrites with dominant bit = acknowledgment (note: this only confirms *someone* received it correctly, not the intended recipient specifically, since CAN doesn't really have "recipients")
  7. **End of Frame (EOF)** — 7 recessive bits

### 5.2 Remote Frame
- A node can request data from another node by sending a Remote Frame with the same ID as the data it wants, but with the **RTR bit set** and no data payload. The node responsible for that ID then responds with the actual Data Frame.
- (Rarely used in modern practice but good to know conceptually — most modern OEMs use pure data-frame push/polling patterns instead.)

### 5.3 Error Frame
- Sent by any node that detects an error on the bus (see Part 6). Consists of an **Error Flag** (6 dominant bits, violating bit-stuffing rules deliberately to signal "something's wrong") followed by an **Error Delimiter**.

### 5.4 Overload Frame
- Sent by a node that needs more time before processing the next frame (rare in modern practice, mostly a legacy mechanism).

---

## PART 6: Error Handling

### 6.1 Error detection mechanisms
CAN has **5 built-in error checks**:
1. **Bit Monitoring** — transmitter compares the bit it sent vs what's actually on the bus; mismatch (outside arbitration) = bit error.
2. **Bit Stuffing** — after 5 consecutive identical bits, a stuffing bit of opposite polarity is inserted, so receivers can detect clock drift/errors; violation = stuff error.
3. **CRC Check** — receiver recalculates CRC and compares to the CRC field sent.
4. **Form Check** — checks that fixed-format fields (like CRC delimiter, ACK delimiter, EOF) have the correct fixed bit pattern.
5. **Acknowledgment Check** — transmitter checks if any node ACKed; if not, means no one received it correctly.

### 6.2 Error counters & node states
Every CAN node maintains:
- **TEC (Transmit Error Counter)**
- **REC (Receive Error Counter)**

These increase on errors and decrease on successful communication. Based on counter values, a node is in one of 3 states:

| State | Condition | Behavior |
|---|---|---|
| **Error Active** | TEC & REC < 128 | Normal — node can send Active Error Frames |
| **Error Passive** | TEC or REC ≥ 128 | Node can still communicate but sends "passive" error frames (less disruptive); can't dominate the bus with error signaling anymore |
| **Bus Off** | TEC > 255 | Node disconnects itself entirely from the bus (see Part 7) |

This is a beautiful self-protection mechanism — a malfunctioning node (e.g., faulty BMS due to a firmware bug) automatically "quiets itself down" instead of spamming/jamming the whole shared bus for everyone else. This is very different from typical IT networking, where a misbehaving service doesn't usually electrically disconnect itself from a shared medium.

---

## PART 7: Bus Off and Bus Off Recovery

### 7.1 What is Bus Off?
- When a node's **TEC exceeds 255**, it enters **Bus Off** state — it stops transmitting and receiving entirely, essentially disconnecting itself from the network.
- This is a protective mechanism: prevents one badly-behaving node (e.g., stuck-dominant fault, wiring issue, firmware bug) from continuously corrupting bus traffic for everyone.

### 7.2 What causes it (as a tester, you'll intentionally trigger this!)
- Physical faults: short circuit on CAN-H or CAN-L, disconnected wire, wrong termination resistance.
- Firmware/logic bugs causing malformed frames.
- Baud rate mismatch.
- In testing, you'll often **deliberately force Bus Off** on the BMS (e.g., by disconnecting the CAN line via a relay/switch in your test harness, or flooding errors via CANoe) to verify the BMS **fails safe** — e.g., it should still protect the battery even if it loses communication with the rest of the vehicle.

### 7.3 Bus Off Recovery
- Per the CAN standard, recovery isn't automatic in the sense of "just start talking again" — the node must:
  1. Wait for **128 occurrences of 11 consecutive recessive bits** on the bus (this confirms the bus is actually idle/healthy again).
  2. Then it resets its TEC/REC to 0 and returns to Error Active state.
- Many ECUs implement additional recovery strategies on top of the standard (e.g., a software-controlled "wait X seconds, then attempt controlled re-init of the CAN controller") — this is often something you'll verify: **does BMS recover from Bus Off correctly and within the expected time after the fault is removed?**

---

## PART 8: Intro to CANoe & CAPL Scripting

### 8.1 What is CAPL?
- **CAPL (Communication Access Programming Language)** — Vector's proprietary scripting language, C-like syntax, used inside CANoe/CANalyzer to program logic: send messages, react to events, automate tests, simulate ECU behavior.
- If you know basic C or any C-like language, CAPL will feel very familiar (variables, if/else, for/while loops, functions).

### 8.2 CAPL program structure basics
```c
variables
{
  // global variables declared here
  msTimer myTimer;
  int counter;
}

on start
{
  // runs once when measurement starts
  write("Measurement started");
}

on message BMS_Status  // triggered whenever this specific CAN message is received
{
  // access signals: this.SignalName
  if (this.SOC < 20)
  {
    write("Low SOC detected: %d", this.SOC);
  }
}

on timer myTimer
{
  // runs when the timer expires
}

on key 'a'
{
  // runs when you press 'a' key in CANoe — handy for manual test triggers
}
```

### 8.3 Key CAPL event handlers you'll use constantly
- `on start` / `on stopMeasurement` — measurement lifecycle
- `on message <MsgName>` — react to a specific incoming CAN message
- `on signal <SignalName>` — react to a specific signal's value change (finer-grained than whole message)
- `on timer <timerName>` — periodic/delayed actions
- `on key '<char>'` — manual keyboard-triggered actions (useful during manual debugging)
- `on envVar <name>` — react to environment variable changes (used with panels)

### 8.4 Common built-in functions
- `output(message)` — send a CAN message onto the bus
- `setTimer(timerVar, ms)` — start a timer
- `write("text %d", value)` — print to the CANoe Write window (like a print/log statement)
- `getValue()` / `setValue()` — read/write signal or system variable values

---

## PART 9: CAN Protocol Programming Using CAPL Scripting

### 9.1 Sending a message
```c
message BMS_Command myMsg;  // 'BMS_Command' must be defined in the loaded DBC

on start
{
  myMsg.dlc = 8;
  myMsg.byte(0) = 0x01;
  output(myMsg);
}
```

### 9.2 Reacting to a signal and simulating logic
```c
on signal Pack_Voltage
{
  if (this.phys > 450)  // overvoltage threshold, example only
  {
    write("Overvoltage detected: %f V", this.phys);
    // simulate contactor open command, or flag a test failure
  }
}
```

### 9.3 A simple test-like pattern (fault injection + verification)
```c
variables
{
  msTimer waitTimer;
}

on key 'o'  // manually trigger overvoltage simulation
{
  setSignal(CellSim_Voltage, 4.35); // push a fake overvoltage into the cell simulator's CAN signal
  setTimer(waitTimer, 500); // BMS should react within 500ms (example spec)
}

on timer waitTimer
{
  if (getSignal(BMS_ContactorState) == 0) // 0 = open, expected
    write("PASS: Contactor opened correctly on overvoltage");
  else
    write("FAIL: Contactor did NOT open in time!");
}
```

This is conceptually **exactly what functional test cases in CANoe's Test Feature Set (via CAPL Test Modules) look like** — inject a condition, wait, assert expected behavior. You'll see much more formal versions using `testStep()`, `testCase()`, `testWaitForSignalMatch()` etc. once you get into CANoe's Test Module syntax specifically — worth asking your mentor/team for their existing test module templates once you're set up.

---

## PART 10: CAN TP Layer (Transport Protocol) — Advanced

### 10.1 Why it's needed
- Classic CAN data frames max out at **8 bytes**. But many diagnostic messages (like UDS responses — e.g., reading a full DTC list, or a software version string) need **more than 8 bytes**.
- **ISO-TP (ISO 15765-2)**, commonly called **CAN-TP**, is the layer that **segments large messages into multiple CAN frames** and reassembles them on the receiving end — similar conceptually to how IP fragments large packets, or how TCP breaks up a stream into segments.

### 10.2 Frame types in ISO-TP
| Frame | Purpose |
|---|---|
| **SF (Single Frame)** | Data fits in one CAN frame (≤7 bytes payload after PCI byte) |
| **FF (First Frame)** | First frame of a multi-frame message; announces total length |
| **CF (Consecutive Frame)** | Subsequent frames carrying the rest of the data, each with a sequence number |
| **FC (Flow Control)** | Sent by the *receiver* back to the sender, controlling pace: how many CFs to send before waiting, and minimum gap (STmin) between frames |

### 10.3 Why this matters to you
**UDS diagnostics (Part 12) run on top of CAN-TP.** So when you test diagnostic services on the BMS, you're really testing a stack: **UDS → ISO-TP (segmentation) → CAN (physical transport)**. If a test fails, you need to know which layer broke — e.g., is it a UDS negative-response issue, or is the BMS not sending Flow Control frames correctly?

---

## PART 11: Creating a Database in CANoe (DBC files)

### 11.1 What's a DBC file?
- A **.dbc (CAN Database)** file is the "schema" for all CAN communication in a vehicle network — think of it like an **API contract / OpenAPI spec**, but for CAN messages.
- It defines:
  - **Messages**: name, ID, DLC, sending node (ECU)
  - **Signals**: name, start bit, length, byte order (motorola/intel), scaling (factor/offset), min/max, unit, and which message they belong to
  - **Nodes**: the ECUs in the network (e.g., BMS, VCU, OBC)

### 11.2 Example (conceptual DBC snippet)
```
BO_ 500 BMS_Status: 8 BMS
 SG_ SOC : 0|8@1+ (0.5,0) [0|100] "%" VCU
 SG_ Pack_Voltage : 8|16@1+ (0.1,0) [0|500] "V" VCU
 SG_ ContactorState : 24|2@1+ (1,0) [0|3] "" VCU
```
- `BO_ 500 BMS_Status: 8 BMS` → Message ID 500 (0x1F4), named `BMS_Status`, 8 bytes long, sent by node `BMS`.
- `SG_ SOC : 0|8@1+ (0.5,0) [0|100] "%" VCU` → Signal `SOC` starts at bit 0, is 8 bits long, little-endian (`@1`), unsigned (`+`), scaling factor 0.5 offset 0, range 0–100, unit `%`, received by node `VCU`.

### 11.3 Tools used
- **Vector CANdb++ Editor** is the classic tool to create/edit DBC files (often bundled with CANoe/CANalyzer installs).
- As a tester, you'll mostly **use an existing DBC** provided by the system/network architects, but understanding how to read/interpret it (and occasionally add test-specific signals) is essential.

---

## PART 12: Using Panels in CANoe

### 12.1 What are Panels?
- **Panels** are custom GUI dashboards you build inside CANoe (drag-and-drop: buttons, gauges, LEDs, sliders, text displays) to **visualize and manipulate signals in real time** without writing CAPL for every single interaction.
- Think of it like building a quick internal **admin dashboard/control panel** for manual testing — e.g., a button to "Simulate Overvoltage," a gauge showing live SOC, an LED showing contactor state.

### 12.2 Typical use in your job
- During manual/exploratory testing, you'll use panels to:
  - Inject signal values (e.g., manually set a fake cell temperature to trigger a fault)
  - Observe live BMS outputs (SOC, SOH, fault flags, contactor states) without digging through raw trace logs
  - Trigger CAPL functions bound to buttons (e.g., "Start Test Sequence")

### 12.3 How panels connect to logic
- Panel elements are usually bound to **System Variables** or CAN **signals**, and CAPL code reacts to changes in these (via `on sysvar` or `on signal` handlers) — so panels are really just a friendly UI layer sitting on top of the same CAPL/signal mechanisms from Parts 8–9.

---

## PART 13: UDS Protocol (Unified Diagnostic Services)

### 13.1 What is UDS?
- **UDS (ISO 14229)** is the standardized protocol for **diagnostics** — reading fault codes, reading/writing data, flashing firmware, running diagnostic routines — used industry-wide across ECUs (this is what your diagnostic tool/dealer scan tool ultimately speaks to the car).
- Runs on top of CAN-TP (Part 10) for transport, typically using **request/response** pattern (client = tester tool, server = ECU like BMS).

### 13.2 Common UDS services (SIDs) you'll encounter
| Service ID (hex) | Name | Purpose |
|---|---|---|
| `0x10` | Diagnostic Session Control | Switch between default/programming/extended sessions |
| `0x11` | ECU Reset | Reset the ECU |
| `0x14` | Clear Diagnostic Information | Clear stored DTCs |
| `0x19` | Read DTC Information | Read fault codes |
| `0x22` | Read Data By Identifier | Read a specific data value (e.g., SOC, software version) via a DID (Data Identifier) |
| `0x2E` | Write Data By Identifier | Write a value/config to the ECU |
| `0x27` | Security Access | Seed-key authentication for protected operations |
| `0x31` | Routine Control | Start/stop/get results of a diagnostic routine (e.g., a self-test) |
| `0x34/0x36/0x37` | Request Download / Transfer Data / Request Transfer Exit | Used for flashing new firmware |
| `0x3E` | Tester Present | Keep-alive — tells ECU "tester is still connected, don't time out the session" |

### 13.3 Positive vs Negative response
- **Positive response**: Request SID `+ 0x40` (e.g., request `0x22` → response `0x62`), followed by data.
- **Negative response**: `0x7F`, followed by the original SID and a **NRC (Negative Response Code)** explaining why it failed — e.g., `0x11` = service not supported, `0x31` = request out of range, `0x33` = security access denied, `0x22` = conditions not correct.
- As a functional tester, a huge chunk of your test cases will look like: *"Send this UDS request under these conditions → verify correct positive response OR correct specific NRC."*

### 13.4 Why UDS matters for BMS testing
- You'll test things like: can you read live SOC/SOH via `0x22`? Does clearing DTCs (`0x14`) actually clear the BMS's internal fault memory? Does Security Access (`0x27`) properly block unauthorized writes to calibration data? Does the BMS correctly reject diagnostic requests while a safety-critical operation (like contactor switching) is in progress?

---

## PART 14: AUTOSAR

*(Note: you wrote "AUTOSAP" — this is almost certainly **AUTOSAR**, a very common typo/mishear. Covering it as AUTOSAR below.)*

### 14.1 What is AUTOSAR?
- **AUTOSAR (AUTomotive Open System ARchitecture)** is a global standardized software architecture for automotive ECUs — created by OEMs and suppliers (Bosch, Continental, Vector, and many others) so that software components can be **reused, exchanged, and standardized** across different ECU hardware/suppliers, instead of every OEM/supplier reinventing the wheel.
- Think of it like a very rigorous, standardized "operating system + middleware framework" for embedded ECUs — analogous to how you'd think of a standardized OS + middleware stack (e.g., Android's layered architecture) making apps portable across different phone hardware.

### 14.2 Two main flavors
- **AUTOSAR Classic Platform** — for real-time, safety-critical, resource-constrained ECUs (like BMS, engine control, brakes). Statically configured, runs on RTOS.
- **AUTOSAR Adaptive Platform** — for high-performance ECUs (ADAS, infotainment, connected services) needing dynamic behavior, POSIX-based, more like a "normal" OS environment. (Given BMS is safety/real-time-critical, you'll mostly deal with **Classic Platform** concepts.)

### 14.3 Layered architecture (Classic Platform) — simplified
```
 Application Layer        (e.g., actual BMS control logic/algorithms)
--------------------------------------------------------
 Runtime Environment (RTE) (the "glue" connecting app SW components to BSW)
--------------------------------------------------------
 Basic Software (BSW)     (Communication stack, Diagnostics, Memory, ECU abstraction, etc.)
--------------------------------------------------------
 Microcontroller Abstraction Layer (MCAL)  (talks directly to hardware/registers)
--------------------------------------------------------
 Hardware (Microcontroller)
```

### 14.4 Relevant BSW modules for a CAN/BMS tester
- **CAN Driver / CAN Interface (CanIf)** — low level CAN send/receive
- **PduR (PDU Router)** — routes protocol data units between modules
- **CanTp** — the AUTOSAR module implementing ISO-TP (Part 10)!
- **Dcm (Diagnostic Communication Manager)** — implements UDS (Part 13) service handling
- **Dem (Diagnostic Event Manager)** — manages DTCs (fault memory)
- **NvM (NVRAM Manager)** — persistent data storage

### 14.5 Why you should care as a tester
- When you send a UDS request via CANoe and get a weird/wrong response, understanding that it passed through `CanIf → PduR → CanTp → Dcm → RTE → Application` helps you (and helps you communicate with developers) about **which layer** likely has the bug.
- Many test requirement documents at Tier-1 suppliers (like Marquardt) will directly reference AUTOSAR module names (e.g., "verify Dem behavior when DTC threshold is reached") — so basic fluency in this vocabulary will help you understand specs and bug reports.

---

## Quick-Reference Glossary

| Term | Meaning |
|---|---|
| ECU | Electronic Control Unit — an embedded computer in the vehicle |
| BMS | Battery Management System |
| VCU | Vehicle Control Unit |
| DUT | Device Under Test |
| SOC / SOH / SOP | State of Charge / Health / Power |
| DBC | CAN Database file (message/signal definitions) |
| DLC | Data Length Code (bytes in a CAN frame) |
| ISO-TP / CAN-TP | Transport protocol for multi-frame CAN messages |
| UDS | Unified Diagnostic Services (ISO 14229) |
| DTC | Diagnostic Trouble Code (fault code) |
| NRC | Negative Response Code (UDS) |
| AUTOSAR | Standardized automotive software architecture |
| RTE | Runtime Environment (AUTOSAR) |
| CAPL | Vector's scripting language used in CANoe |

---
