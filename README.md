
# EDA Workflow Automation and RTL Validation Framework

A Python-based Electronic Design Automation (EDA) framework for automating RTL compilation, functional simulation, regression testing, and synthesis report analysis.

The project focuses on reducing manual intervention in hardware validation through configurable workflows, automated test execution, and structured reporting.

## Features

- Automated RTL compilation and simulation using Icarus Verilog and VVP.
- Configuration-driven module registry with source dependency management.
- Automated functional validation and regression testing.
- Simulation output parsing and failure detection.
- HTML and JSON-based validation reports.
- Automatic simulation on RTL source file modifications.
- Vivado synthesis and timing report analysis.
- Centralized execution logging and CI/CD integration.

## Technology Stack

- Programming: Python, Verilog
- EDA Tools: Icarus Verilog, VVP, Vivado
- Environment: Linux, Unix, WSL
- Automation: Python subprocess, Watchdog
- Reporting: JSON, HTML
- Version Control: Git, GitHub

## EDA Workflow

```text
RTL Design and Testbench
          |
          v
Module Registry and Configuration
          |
          v
RTL Compilation
          |
          v
Functional Simulation
          |
          v
Regression Testing and Validation
          |
          v
Result Parsing and Error Detection
          |
          v
Reports and Execution Logs
```

## Project Structure

```text
verilog-eda-automation/
├── automate.py       # CLI and workflow management
├── modules.py        # RTL module configuration
├── runner.py         # Compilation and simulation
├── parser.py         # Simulation result parsing
├── reporter.py       # Validation report generation
├── watcher.py        # Source file monitoring
├── vivado.py         # Synthesis report analysis
├── requirements.txt
└── README.md
```

## Installation

Install the required EDA tools:

```bash
sudo apt update
sudo apt install iverilog
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### Run an Individual RTL Module

```bash
python automate.py --root . run --module alu_16bit
```

### Execute Regression Tests

```bash
python automate.py --root . run --all
```

### Run Modules by Category

```bash
python automate.py --root . run --tag combinational
```

### Enable Automatic Simulation

```bash
python automate.py --root . watch
```

### Analyze Synthesis Reports

```bash
python automate.py vivado \
    --util reports/utilization.txt \
    --timing reports/timing.txt \
    --clock-period 10.0
```

## Validation and Reporting

The framework processes simulation outputs to identify successful and failed test cases. Generated reports provide structured information for debugging and continuous integration.

| Output | Description |
|---|---|
| Regression HTML Report | Test results and execution logs |
| JSON Results | Structured validation data |
| Vivado Summary | Resource utilization and timing metrics |
| Execution Logs | Timestamped workflow information |

## Development Roadmap

### Parallel EDA Workloads

- Concurrent execution of independent RTL validation jobs using Python Asyncio.
- Configurable worker pools and concurrency limits.
- Execution timeouts, job status tracking, and failure recovery.

### Memory Design and Validation

- Parameterized SRAM memory modules.
- Automated read and write operation validation.
- Regression testing across different memory widths and depths.
- Boundary condition and data integrity testing.

### Synthesis Automation

- Yosys integration for automated logic synthesis.
- Tcl scripts for synthesis workflow configuration.
- Bash scripts for environment setup and tool execution.
- Automated extraction of synthesis statistics.

### Software Testing

- Unit and integration testing using Pytest.
- Workflow failure and error-handling tests.
- Sequential versus parallel execution benchmarking.

