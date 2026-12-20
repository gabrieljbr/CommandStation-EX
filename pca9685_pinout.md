# PCA9685 Pinout & Wiring Reference

Generated from [myAutomation.h](myAutomation.h), [signalDefinitions.h](signalDefinitions.h), [myHal.cpp](myHal.cpp), and default HAL mappings in [IODevice.cpp](IODevice.cpp).

---

## Physical Board Layout & Wiring Diagram

```text
                       [ +  - ]  <-- 5V Heavy Power Bus (V+ / GND for Servos & LEDs)
                     +----------+
      +--------------|  V+  GND |-------------------------------------------+
      |              +----------+   Address Jumpers:  A5 A4 A3 A2 A1 A0     |
      |                                                                     |
  6-pin I2C Header (left & right pass-through):                             |
   GND o-- GND (Arduino)                                                    |
    OE o-- (leave unconnected)                                              |
   SCL o-- Pin 21 (Arduino Mega)                                            |
   SDA o-- Pin 20 (Arduino Mega)                                            |
   VCC o-- 5V (Arduino logic)                                               |
    V+ o-- (optional; fed by screw terminal above)                          |
      |                                                                     |
      |   Channel:   0   1   2   3    4   5   6   7    8   9  10  11   12 13 14 15
      |   PWM (Y) :  o   o   o   o    o   o   o   o    o   o   o   o    o  o  o  o
      |   V+  (R) :  o   o   o   o    o   o   o   o    o   o   o   o    o  o  o  o
      |   GND (B) :  o   o   o   o    o   o   o   o    o   o   o   o    o  o  o  o
      +---------------------------------------------------------------------+
```

### How to wire each output channel

| Device | `PWM` (Yellow/White) | `V+` (Red, 5V) | `GND` (Black/Brown) | EX-RAIL Macro |
| --- | --- | --- | --- | --- |
| **Servo Turnout** | Signal wire | `+5V` wire | `GND` wire | `SERVO_TURNOUT(...)` |
| **LED Signal — Common Anode (`+` common)** | LED cathode (`-`) *(via resistor if not built in)* | Signal common (`+`) | *(not used)* | `SIGNAL(r, a, g)` *(active-LOW, current code)* |
| **LED Signal — Common Cathode (`-` common)** | LED anode (`+`) *(via resistor if not built in)* | *(not used)* | Signal common (`-`) | `SIGNALH(r, a, g)` *(active-HIGH)* |

---

## Board Summary

| Board | I2C Address | Address Jumpers | VPIN Range | Configured In | Area |
| --- | --- | --- | --- | --- | --- |
| **Board #1** | `0x40` | None (default) | `100` – `115` | `IODevice.cpp` (default) | Left Main / M1 / Lead |
| **Board #2** | `0x41` | `A0` bridged | `116` – `131` | `IODevice.cpp` (default) | Crossover (West) / M1 / Lead |
| **Board #3** | `0x43` | `A0` + `A1` bridged | `132` – `147` | `myHal.cpp` | Crossover (East) / M2 / Yard |
| **Board #4** | `0x42` | `A1` bridged | `148` – `163` | `myHal.cpp` | Right Main / M1 / M2 |

> Note: Board `0x43` owns VPINs `132–147` and Board `0x42` owns VPINs `148–163` per [myHal.cpp](myHal.cpp).

---

## Board #1 — `0x40` (VPIN `100`–`115`) — Left Main / M1 / Lead

| Channel | VPIN | Type | Name / ID | Location / Description | LED Color / Servo Angles |
| :---: | :---: | --- | --- | --- | --- |
| **0** | 100 | Signal | `L_MAIN_M1` (ID `102`) | LMain → M1 (Top head) | **GREEN** |
| **1** | 101 | Signal | `L_MAIN_M1` (ID `102`) | LMain → M1 (Top head) | **AMBER / Yellow** |
| **2** | 102 | Signal | `L_MAIN_M1` (ID `102`) | LMain → M1 (Top head) | **RED** |
| **3** | 103 | Signal | `L_MAIN_LEAD` (ID `105`) | LMain → Lead (Bottom head) | **GREEN** |
| **4** | 104 | Signal | `L_MAIN_LEAD` (ID `105`) | LMain → Lead (Bottom head) | **AMBER / Yellow** |
| **5** | 105 | Signal | `L_MAIN_LEAD` (ID `105`) | LMain → Lead (Bottom head) | **RED** |
| **6** | 106 | — | *Unused* | | |
| **7** | 107 | — | *Unused* | | |
| **8** | 108 | Signal | `M1_L_MAIN` (ID `109`) | M1 → LMain | **GREEN** |
| **9** | 109 | Signal | `M1_L_MAIN` (ID `109`) | M1 → LMain | **RED** |
| **10** | 110 | — | *Unused* | | |
| **11** | 111 | — | *Unused* | | |
| **12** | 112 | Signal | `LEAD_L_MAIN` (ID `113`) | Lead → LMain | **AMBER / Yellow** |
| **13** | 113 | Signal | `LEAD_L_MAIN` (ID `113`) | Lead → LMain | **RED** |
| **14** | 114 | — | *Unused* | | |
| **15** | 115 | Turnout | `CP_101` (ID `101`) | Left-Main-Lead | Thrown=`295` / Closed=`210` (`Medium`) |

---

## Board #2 — `0x41` (VPIN `116`–`131`) — Crossover (West)

| Channel | VPIN | Type | Name / ID | Location / Description | LED Color / Servo Angles |
| :---: | :---: | --- | --- | --- | --- |
| **0** | 116 | Turnout | `CP_103` (ID `103`) | Crossover-Main-Lead | Thrown=`400` / Closed=`300` (`Medium`) |
| **1** | 117 | Turnout | `CP_104` (ID `104`) | Crossover-Lead-Main | Thrown=`400` / Closed=`260` (`Medium`) |
| **2** | 118 | Turnout | `CP_105` (ID `105`) | Crossover-Main-Main2 | Thrown=`150` / Closed=`240` (`Medium`) |
| **3** | 119 | — | *Unused* | | |
| **4** | 120 | Signal | `M1_M1` (ID `122`) | M1 → M1 (Top head) | **GREEN** |
| **5** | 121 | Signal | `M1_M1` (ID `122`) | M1 → M1 (Top head) | **AMBER / Yellow** |
| **6** | 122 | Signal | `M1_M1` (ID `122`) | M1 → M1 (Top head) | **RED** |
| **7** | 123 | — | *Unused* | | |
| **8** | 124 | Signal | `M1_M2` (ID `125`) | M1 → M2 (Middle head) | **AMBER / Yellow** |
| **9** | 125 | Signal | `M1_M2` (ID `125`) | M1 → M2 (Middle head) | **RED** |
| **10** | 126 | Signal | `M1_YARD` (ID `126`) | M1 → Yard (Bottom head) | **RED** |
| **11** | 127 | — | *Unused* | | |
| **12** | 128 | Signal | `LEAD_M2` (ID `129`) | Lead → M2 (Top head) | **AMBER / Yellow** |
| **13** | 129 | Signal | `LEAD_M2` (ID `129`) | Lead → M2 (Top head) | **RED** |
| **14** | 130 | Signal | `LEAD_YARD` (ID `130`) | Lead → Yard (Bottom head) | **RED** |
| **15** | 131 | — | *Unused* | | |

---

## Board #3 — `0x43` (VPIN `132`–`147`) — Crossover (East) / Yard

| Channel | VPIN | Type | Name / ID | Location / Description | LED Color / Servo Angles |
| :---: | :---: | --- | --- | --- | --- |
| **0** | 132 | — | *Unused* | | |
| **1** | 133 | Turnout | `CP_106` (ID `106`) | Crossover-Main2-Main | Thrown=`390` / Closed=`210` (`Medium`) |
| **2** | 134 | Turnout | `YARD_EXIT` (ID `107`) | Lead-Yard | Thrown=`200` / Closed=`400` (`Medium`) |
| **3** | 135 | — | *Unused* | | |
| **4** | 136 | Signal | `M1_M1_M2` (ID `138`) | M1 → M1 (Westbound) | **GREEN** |
| **5** | 137 | Signal | `M1_M1_M2` (ID `138`) | M1 → M1 (Westbound) | **AMBER / Yellow** |
| **6** | 138 | Signal | `M1_M1_M2` (ID `138`) | M1 → M1 (Westbound) | **RED** |
| **7** | 139 | — | *Unused* | | |
| **8** | 140 | Signal | `M2_M1` (ID `141`) | M2 → M1 (Top head) | **AMBER / Yellow** |
| **9** | 141 | Signal | `M2_M1` (ID `141`) | M2 → M1 (Top head) | **RED** |
| **10** | 142 | Signal | `M2_LEAD` (ID `143`) | M2 → Lead (Bottom head) | **AMBER / Yellow** |
| **11** | 143 | Signal | `M2_LEAD` (ID `143`) | M2 → Lead (Bottom head) | **RED** |
| **12** | 144 | — | *Unused* | | |
| **13** | 145 | — | *Unused* | | |
| **14** | 146 | Signal | `YARD` (ID `147`) | Yard Exit | **AMBER / Yellow** |
| **15** | 147 | Signal | `YARD` (ID `147`) | Yard Exit | **RED** |

---

## Board #4 — `0x42` (VPIN `148`–`163`) — Right Main / M1 / M2

| Channel | VPIN | Type | Name / ID | Location / Description | LED Color / Servo Angles |
| :---: | :---: | --- | --- | --- | --- |
| **0** | 148 | Turnout | `CP_102` (ID `102`) | Right-Main-Main2 | Thrown=`200` / Closed=`370` (`Medium`) |
| **1** | 149 | — | *Unused* | | |
| **2** | 150 | — | *Unused* | | |
| **3** | 151 | — | *Unused* | | |
| **4** | 152 | Signal | `R_MAIN_M1` (ID `154`) | RMain → M1 (Top head) | **GREEN** |
| **5** | 153 | Signal | `R_MAIN_M1` (ID `154`) | RMain → M1 (Top head) | **AMBER / Yellow** |
| **6** | 154 | Signal | `R_MAIN_M1` (ID `154`) | RMain → M1 (Top head) | **RED** |
| **7** | 155 | — | *Unused* | | |
| **8** | 156 | Signal | `R_MAIN_M2` (ID `158`) | RMain → M2 (Bottom head) | **GREEN** |
| **9** | 157 | Signal | `R_MAIN_M2` (ID `158`) | RMain → M2 (Bottom head) | **AMBER / Yellow** |
| **10** | 158 | Signal | `R_MAIN_M2` (ID `158`) | RMain → M2 (Bottom head) | **RED** |
| **11** | 159 | — | *Unused* | | |
| **12** | 160 | Signal | `M1_R_MAIN` (ID `161`) | M1 → RMain | **GREEN** |
| **13** | 161 | Signal | `M1_R_MAIN` (ID `161`) | M1 → RMain | **RED** |
| **14** | 162 | Signal | `M2_R_MAIN` (ID `163`) | M2 → RMain | **AMBER / Yellow** |
| **15** | 163 | Signal | `M2_R_MAIN` (ID `163`) | M2 → RMain | **RED** |
