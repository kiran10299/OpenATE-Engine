# ⚙️ OpenATE — Modular Automated Test Equipment & Instrument HAL Framework

<p align="left">
  <a href="https://github.com/kiran10299/OpenATE-Engine/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/kiran10299/OpenATE-Engine/ci.yml?branch=master&style=for-the-badge&logo=github-actions&logoColor=white&label=CI%20Pipeline" alt="CI Pipeline" /></a>
  <a href="https://python.org"><img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+" /></a>
  <a href="https://pytest.org"><img src="https://img.shields.io/badge/Tests-5%2F5%20Passing-10b981?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest Passing" /></a>
  <a href="https://github.com/kiran10299/OpenATE-Engine"><img src="https://img.shields.io/badge/Architecture-HAL%20%7C%20Multi--Vendor-38bdf8?style=for-the-badge" alt="HAL Architecture" /></a>
  <a href="https://www.iso.org"><img src="https://img.shields.io/badge/Protocol-SCPI%20%7C%20VISA-a855f7?style=for-the-badge" alt="SCPI VISA" /></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge" alt="MIT License" /></a>
  <a href="https://kiranshivakumar.com/openate.html"><img src="https://img.shields.io/badge/Live%20Browser%20Lab-Try%20Online-38bdf8?style=for-the-badge" alt="Live Browser Lab" /></a>
  <a href="https://kiranshivakumar.com/labs.html"><img src="https://img.shields.io/badge/Interactive%20Suite-32%20Browser%20%26%20Arcade%20Labs-818cf8?style=for-the-badge" alt="32 Browser & Arcade Labs" /></a>
  <a href="https://kiranshivakumar.com/resume.html"><img src="https://img.shields.io/badge/Portfolio%20%26%20Resume-Kiran%20Shivakumar-10b981?style=for-the-badge" alt="Resume" /></a>
</p>

An open-source, production-grade **Automated Test Equipment (ATE) Execution Framework** designed for multi-channel test benches, high-speed qualification sequences, hardware abstraction, and automated compliance reporting.

> **Interactive Browser Edition:** Run the 8-step PDU DC-DC qualification sequence, inject hardware Lab Gremlins, inspect SCPI HAL packet logs, and export A4/CSV/HTML compliance reports directly in Chrome at **[kiran10299.github.io/openate.html](https://kiranshivakumar.com/openate.html)**.  
> **Related Case Study & Tools:** [Designing a Mixed-Vendor ATE HAL](https://kiranshivakumar.com/blog-hal-mixed-vendor-ate.html) · [3-Bay HIL & WebSerial Teardown](https://kiranshivakumar.com/blog-3d-hil-ate-voice-bus.html) · [3-Bay HIL Rack](https://kiranshivakumar.com/hil-rack.html) · [19-Inch ATE Rack Tour](https://kiranshivakumar.com/rack-tour.html) · [Recruiter JD Match & Architecture Defense](https://kiranshivakumar.com/#recruiterStudio)

---

## 📺 Live Execution Terminal Preview

```text
====================================================================================
  OpenATE Test Executive | Senior Test Engineering Framework
  Sequence : PDU_DC_DC_Converter_Full_Qualification
  UUT S/N  : UUT-PDU-2026-9904
====================================================================================

  STATUS   | STEP NAME                     | MEASURED     | LIMIT TOLERANCE
  ----------------------------------------------------------------------------------
  [PASS]   | Ground_Bonding_Resistance     | 0.1798 Ohm   | >= 0.0 and <= 0.5 Ohm
  [PASS]   | Input_Rail_Voltage_Setup      | 11.9548 V    | >= 11.8 and <= 12.2 V
  [PASS]   | Standby_Quiescent_Current     | 19.1001 mA   | >= 5.0 and <= 35.0 mA
  [PASS]   | Regulated_5V_Logic_Rail       | 5.0183 V     | >= 4.9 and <= 5.1 V
  [PASS]   | Regulated_3.3V_MCU_Rail       | 3.3090 V     | >= 3.25 and <= 3.35 V
  [PASS]   | 5V_Rail_Ripple_Noise_Vpp      | 37.3537 mV   | >= 0.0 and <= 60.0 mV
  [PASS]   | Switching_Frequency_PWM       | 500.2436 kHz | >= 485.0 and <= 515.0 kHz
  [PASS]   | Power_Conversion_Efficiency   | 90.5374 %    | >= 85.0 and <= 98.0 %
  ----------------------------------------------------------------------------------

  FINAL VERDICT : PASSED
  Total Steps   : 8 (Passed: 8, Failed: 0, Errors: 0)
  Execution Time: 0.275 seconds
  Audit Logs    : SQLite Run ID #3 recorded | Generated 'test_report.html' & CSV
====================================================================================
```

---

## 🏛️ System Architecture

```mermaid
graph TD
    UI["Operator CLI / UI Runner"] --> EXE["TestExecutor (State Machine Engine)"]
    SEQ["Sequence Definition (Steps & Limits)"] --> EXE
    
    subgraph "HAL (Hardware Abstraction Layer)"
        EXE --> FACTORY["InstrumentFactory"]
        FACTORY --> DMM["BaseDMM (Keysight 34401A)"]
        FACTORY --> PSU["BasePowerSupply (Keysight E3631A)"]
        FACTORY --> SCOPE["BaseOscilloscope (Keysight DSO-X 2012A)"]
    end
    
    subgraph "Data & Reporting Pipeline"
        EXE --> DB[("SQLite Run Database")]
        EXE --> REP["ReportGenerator"]
        REP --> HTML["HTML Compliance Certificate"]
        REP --> CSV["CSV Raw Measurement Log"]
    end
```

---

## 🌟 Key Capabilities

1. **Hardware Abstraction Layer (HAL):**
   * Decouples test sequences from physical instrument vendors.
   * Unified interfaces for **DC Power Supplies, Digital Multimeters (DMM), Oscilloscopes**, and Switching Matrices.
   * Comes with **100% simulated high-fidelity drivers** mimicking real SCPI command sets and measurement noise so engineers can develop test sequences without physical hardware.

2. **Automated Sequence Engine:**
   * Configurable pre-test sanity checks, nominal test execution, and safe teardown.
   * Limit evaluation with standard engineering tolerances: Min, Max, Range (`GELE`), Equality, and Abort-on-Fail policies.
   * Context dictionary sharing data across steps (e.g. measuring $V_{\text{in}}$ in Step 2 to compute efficiency $\eta$ in Step 8).

3. **Enterprise Compliance Reporting:**
   * Automatically renders responsive **HTML Test Certificates** with pass/fail badges, metadata headers, and test execution duration.
   * Generates machine-readable **CSV Logs** for statistical process control (SPC) and production yield analysis.
   * Records every test run, measurement, and operator sign-off into an indexed **SQLite Database** (`open_ate_results.db`).

4. **Robust Engineering Quality:**
   * Built-in unit test suite via `pytest`.
   * Type annotations across all public APIs.

---

## 📂 Project Structure

```
OpenATE-Engine/
├── open_ate/
│   ├── hal/                  # Hardware Abstraction Layer
│   │   ├── base.py           # Abstract Base Instrument Classes
│   │   ├── sim_psu.py        # Simulated DC Power Supply Driver
│   │   ├── sim_dmm.py        # Simulated 6.5-Digit DMM Driver
│   │   ├── sim_scope.py      # Simulated Digital Oscilloscope Driver
│   │   └── factory.py        # Driver Factory & Registry
│   ├── core/                 # Test Execution Engine
│   │   ├── sequence.py       # TestStep, Limits, and Result Models
│   │   ├── executor.py       # Sequence Execution State Machine
│   │   └── database.py       # SQLite Time-Series Database Manager
│   ├── reporting/            # Compliance Output
│   │   └── report_generator.py # HTML & CSV Report Builders
│   └── ui/                   # Operator Interfaces
│       └── cli_runner.py     # Terminal Progress Tree & HUD
├── tests/                    # Unit Tests
│   ├── test_hal.py
│   └── test_executor.py
├── run_ate.py                # Reference PDU Qualification Test
└── README.md
```

---

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kiran10299/OpenATE-Engine.git
   cd OpenATE-Engine
   ```

2. **Run the DC-DC Converter Qualification Sequence:**
   ```bash
   python run_ate.py UUT-SN-2026-001
   ```

3. **Run Unit Tests:**
   ```bash
   python -m pytest tests/
   ```

---

## 🧠 Architecture Design Notes (LabVIEW / TestStand → Python ATE)

| Production ATE Pattern | OpenATE Implementation | Industrial Aerospace / Power Equivalent |
| :--- | :--- | :--- |
| **Instrument HAL** | Abstract `BaseDMM`, `BasePowerSupply`, `BaseOscilloscope` + `InstrumentFactory` | NI IVI / Plug-and-Play VISA drivers for Keysight / R&S benches |
| **Sequence State Machine** | `TestExecutor` with `GELE` / `LE` / `GT` limit evaluators & teardown hooks | NI TestStand Process Model / Queued State Machine (QSM) |
| **Audit & Traceability** | Indexed SQLite (`open_ate_results.db`) + standalone HTML & CSV certificates | Compliance sign-off packets for RF QSM & PDU qualification |

---

## 👨‍💻 Author

**Kiran Shivakumar**  
*Application Engineer | LabVIEW, Test & Measurement & Robotics*  
* 🌐 **Portfolio Website:** [kiran10299.github.io](https://kiranshivakumar.com)  
* 🧪 **14 Interactive Engineering Labs:** [kiran10299.github.io/labs.html](https://kiranshivakumar.com/labs.html)  
* 📄 **2-Page Print-Ready Resume:** [kiran10299.github.io/resume.html](https://kiranshivakumar.com/resume.html)  
* 💼 **LinkedIn:** [linkedin.com/in/kiranshivakumar](https://www.linkedin.com/in/kiranshivakumar)  
* 🐙 **GitHub:** [@kiran10299](https://github.com/kiran10299)
