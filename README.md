# vertex-scout

**Resource and agent orchestration that manages system resources and geospatial geometry for autonomous processes.**

vertex-scout is a modular system designed to orchestrate complex autonomous processes by effectively managing system resources, handling geospatial geometry, and directing specialized agents. It acts as the central hub for connecting physical computations, asset management, and interactive interfaces required for advanced decision-making in dynamic environments.

## Features

*   **Agent Management:** Facilitates the operation and coordination of specialized agents (e.g., Gemini agents) responsible for performing specific tasks based on system constraints.
*   **Resource Orchestration:** Manages system resources and implements budgeting and control mechanisms to ensure autonomous processes operate within defined limits.
*   **Geospatial Geometry Handling:** Integrates and processes geospatial data (such as URDF geometry) necessary for spatial awareness and navigation within autonomous workflows.
*   **Configuration-Driven Deployment:** Uses declarative YAML files (`rules.yaml`, `machine_fixture.yaml`) to define operational parameters and system constraints.
*   **Modular Component Design:** Contains specialized modules for managing things like file access, icon loading, session control, and dynamic views.
*   **Autonomous Flow Control:** Provides the foundation for autonomous systems by combining real-time data, resource monitoring, and agent instruction execution.

## Setup

To run and set up the `vertex-scout` system, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/stevadora-harrison3/vertex-scout.git
    cd vertex-scout
    ```

2.  **Environment Setup (Docker Compose):**
    The system relies on Docker orchestration for environment setup. Ensure you have Docker installed and then build the necessary environments:
    ```bash
    docker-compose up -d
    ```

3.  **Configuration Check:**
    Review and potentially modify the control and system configuration files:
    *   `rules.yaml`: Defines operational rules for the system agents.
    *   `machine_fixture.yaml`: Defines the system resources and deployment topology.

4.  **Execution:**
    The core logic, handling autonomous workflows, resides in the primary Node.js scripts (`src/`) and is executed via internal orchestration logic.

## Architecture & Modules

`vertex-scout` is structured around several interacting modules designed to fulfill the orchestration mission:

*   **Orchestration Engine (`src/*.js`):** Modules that manage overall flow and decision-making. Key modules include `vertex_budget_manager.js` (resource control), `gemini_agent.js` (agent command execution), and `session_access.js` (context management).
*   **Geospatial Processing (`src/urdf_geometry.js`):** Manages and processes geospatial geometry data crucial for spatial autonomous tasks.
*   **UI & State Management:** Components like `src/keymap_modal.svelte` and `src/bouncing_view.js` manage the interactive display and input mechanisms for interacting with the orchestrator.
*   **Data Monitoring & Rules:**
    *   `src/matches.js` and `src/counter_slim_and_fast.js`: Handle structured state assessment and dynamic statistics monitoring.
    *   `src/file_cap_evaluator.js`: Manages input file constraints essential for resource handling.
    *   `src/release_guard.js`: Ensures safe execution constraints, acting as a safety governor for processes.
*   **Infrastructure:** Setup is handled primarily via `docker-compose.yml` and detailed fixture/rule definitions in separate YAML files.