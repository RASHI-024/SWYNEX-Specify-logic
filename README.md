# SWYNEX VLSI Design Internship — Task 01: Specify Logic
**Project:** Digital Controller (Simulated)  
**Intern ID:** SWX-2026-008173  
**Curriculum:** V2 / Task 01

## 1. Objective & Scope
Specify the synchronous Finite State Machine (FSM) logic for a simulated digital controller using only supplied inputs, produce a complete **Truth Table**, document **clock/reset assumptions**, and verify behavior with at least **three validation cases**.

---

## 2. Inputs, Tools & Setup
* **Supplied Inputs:**
  * `data-dictionary.csv` — signal definitions and format guide
  * `practice-data.csv` — *synthetic* sample vectors
  * `validation-template.csv` — *synthetic* validation vectors
* **Tools Used:** Spreadsheet / CSV editor for truth table verification; Markdown editor for documentation. *(No external IP cores, unlicensed libraries, or real customer/student data were used.)*
* **How to Reproduce:**
  1. Open this `README.md` truth table alongside `validation-template.csv`.
  2. For each clock cycle, match `(Current State, rst, en, sensor)` against the truth table row.
  3. Compare the observed next state and outputs against expected values.

---

## 3. Clock, Reset & Design Assumptions
* **Clocking:** Synchronous design triggered on the **rising edge of `clk`**. All state transitions occur on the positive clock edge.
* **Reset:** **Synchronous, active-high reset (`rst = 1`)**. Forces the controller into the safe default state `S0 (IDLE)` on the next rising clock edge.
* **FSM Type:** **Moore Machine** — outputs (`state_out`, `alarm`) depend solely on the current state to prevent combinational glitches.
* **State Encoding (2-bit Binary):**
  * `S0` (`00`): `IDLE` (default safe state)
  * `S1` (`01`): `ACTIVE`
  * `S2` (`10`): `WAIT`
  * `S3` (`11`): `FAULT` (unused state; asserts `alarm = 1` and recovers to `S0`)
* **Input Policy:** Only synthetic sample/validation data supplied for Task 01 is used. All input signals (`rst`, `en`, `sensor`) are assumed clean and synchronized to `clk`.

---

## 4. Required Output: Truth Table

| Current State (`Q1 Q0`) | `rst` | `en` | `sensor` | Next State (`D1 D0`) | `state_out` | `alarm` | Description |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `XX` | `1` | `X` | `X` | `00` (`S0`) | `00` | `0` | Synchronous reset to IDLE |
| `00` (`S0`) | `0` | `0` | `X` | `00` (`S0`) | `00` | `0` | Disabled; hold IDLE |
| `00` (`S0`) | `0` | `1` | `0` | `00` (`S0`) | `00` | `0` | Enabled, no trigger; stay IDLE |
| `00` (`S0`) | `0` | `1` | `1` | `01` (`S1`) | `00` | `0` | Trigger received; move to ACTIVE |
| `01` (`S1`) | `0` | `1` | `X` | `10` (`S2`) | `01` | `0` | Advance from ACTIVE to WAIT |
| `10` (`S2`) | `0` | `1` | `X` | `00` (`S0`) | `10` | `0` | Complete cycle; return to IDLE |
| `11` (`S3`) | `0` | `X` | `X` | `00` (`S0`) | `11` | `1` | Fault detected; raise alarm & recover |

### Boolean Equations
* `D1 = (~rst) & en & (~Q1) & Q0`
* `D0 = (~rst) & en & (~Q1) & (~Q0) & sensor`
* `alarm = Q1 & Q0`

---

## 5. Validation Cases (Synthetic Test Data)

| Case ID | Input (`rst, en, sensor`) | Current State | Expected Result (Next State, `alarm`) | Observed Result (Next State, `alarm`) | Status |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **TC-01** | `1, 0, 0` | `S1` (`01`) | `S0` (`00`), `alarm = 0` | `S0` (`00`), `alarm = 0` | PASS |
| **TC-02** | `0, 1, 1` | `S0` (`00`) | `S1` (`01`), `alarm = 0` | `S1` (`01`), `alarm = 0` | PASS |
| **TC-03** | `0, 1, 0` | `S1` (`01`) | `S2` (`10`), `alarm = 0` | `S2` (`10`), `alarm = 0` | PASS |
| **TC-04** | `0, 1, 0` | `S3` (`11`) | `S0` (`00`), `alarm = 1` | `S0` (`00`), `alarm = 1` | PASS |

---

## 6. Limitations
* **No hardware timing or power modeling:** Logic-level specification only; propagation delay, setup/hold margins, and power consumption are not included (addressed in Task 04).
* **No internal timer/counter:** State transitions occur on every single enabled clock cycle rather than after a programmable duration.
* **No input debouncing:** Assumes external inputs are pre-synchronized and noise-free.

---

## 7. Submission Hygiene Checklist
* [x] No passwords, API keys, real student/customer records, or confidential files included.
* [x] Sample data is clearly labeled **synthetic**.
* [x] Repository links are public and verified in an incognito window.
