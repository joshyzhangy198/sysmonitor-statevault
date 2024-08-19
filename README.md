# sysmonitor-statevault

A comprehensive set of utilities for monitoring system states, managing configurations, and performing extensive operational tests and reporting drift.

## 🚀 Overview

`sysmonitor-statevault` is a powerful suite of tools designed for system operational visibility. It provides mechanisms to monitor and store critical system states, manage configuration manifests, detect configuration drift, and execute operational testing, ensuring robust and compliant system operations.

This repository serves as a backend toolkit for defining, monitoring, and reporting the status of running systems against desired states.

## ✨ Features

*   **System State Monitoring:** Utilities for gathering real-time system states and historical data.
*   **Configuration Management:** Tools for handling and generating system configurations (e.g., service manifests, configuration maps).
*   **Drift Reporting:** Core functionality for detecting and reporting configuration or system state drift.
*   **API Command Execution:** Command-line interface access for querying and managing system information.
*   **Operational Testing:** Embedded testing routines for validating system states and configurations.
*   **Internal Logging and State Storage:** Integrated services for logging operational data and persisting system state.

## ⚙️ Installation and Setup

The setup involves initializing the monitoring framework, configuring the state management backend, and running the necessary state reporting algorithms.

### Prerequisites

*   Go runtime environment (required for execution of all source files).
*   `kubectl` and familiarity with container orchestration concepts (implied by configuration file structure).

### Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/joshyzhangy198/sysmonitor-statevault.git
    cd sysmonitor-statevault
    ```

2.  **Initialize Dependencies:**
    Ensure the Go modules are downloaded and dependencies are resolved, which ties into the system for configuration.
    ```bash
    go mod init sysmonitor-statevault
    go mod tidy
    ```

3.  **System Configuration:**
    Configure the system state source by creating appropriate configuration files (e.g., system manifest and configuration settings).
    ```yaml
    # Example Configuration files
    configmap.yaml
    meat_service_manifest.yaml
    release_workflow.yaml
    ```

4.  **State and Log Initialization:**
    Initialize the required state storage and configuration handlers.
    ```bash
    # Commands related to state or logging initialized via src/core, src/db
    # (specific execution depends on main orchestration setup)
    ```

## 🛠️ Usage

The repository provides utility modules used internally to monitor, calculate drift, and expose system information.

### Core Functions

*   **Drift Reporting (`src/core/drift_report.go`):** Utilizes system state and configuration data to perform comparative analysis and generates reports of state drift.
*   **State Management (`src/state_store.go`):** Manages the persistence of historical and current system states.
*   **API Interaction (`src/api/` modules):** Provides interfaces for fetching system state, information, and executing system commands (e.g., `/api/search_command.go`, `/api/info_command.go`).
*   **System Monitoring (`src/system_monitor.go`):** Central orchestrator for monitoring various components and states.

### Operational Utilities

*   **Log Handling (`src/logs_handler.go`, `src/core/redis_logger.go`):** Handles system log ingress and persistence using a Redis-backed logging mechanism.
*   **System Interaction Utilities (`src/utils/syscall_linux.go`, `src/utils/tmux.go`):** Allows interaction with the underlying Linux system and terminal environment.
*   **Asset/Image Score Calculation (`src/utils/image_score.go`, `src/asset_handler.go`):** Facilitates scoring or analyzing related system assets.

## 🤝 Contribution

We welcome contributions to improve the monitoring, state management, and reporting capabilities.

Please refer to the [Contribution Guide](contribution_guide.go) for detailed instructions on submitting new features, bug reports, and documentation.

## 📄 License

(Add official license details here.)