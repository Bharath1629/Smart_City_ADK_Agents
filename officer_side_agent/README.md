# Officer Side Agent

The Officer Side Agent is a sophisticated, multi-agent system designed to assist with various city office tasks. It acts as a central orchestrator, delegating tasks to specialized sub-agents responsible for different city departments.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [Project Structure](#project-structure)

## Overview

This agent, named `AGENT_ASSIST`, serves as a backend processing hub for city-related issues. It is not a user-facing chatbot but rather a service that receives tasks from other agents (like a citizen-facing agent). Its primary functions are:

1.  **Task Orchestration**: It receives tasks and routes them to the appropriate sub-agent based on the nature of the issue.
2.  **Departmental Specialization**: It is composed of several sub-agents, each tailored to a specific city department (e.g., sanitation, public works, safety).
3.  **Database Interaction**: It can interact with a SQLite database (`city_office.db`) to manage and update information, such as technician work schedules.
4.  **A2A Communication**: It exposes an A2A (Agent-to-Agent) server to communicate with other services in the ecosystem.

## Features

- **Hierarchical Agent Structure**: A main agent orchestrates multiple specialized sub-agents.
- **Modular Design**: Each department's logic is encapsulated within its own sub-agent, making the system easy to extend and maintain.
- **Database Integration**: Includes tools to perform CRUD operations on a local SQLite database.
- **A2A Server**: Built with Starlette to handle agent-to-agent communication asynchronously.
- **Logging UI**: Provides an HTML interface to view agent logs for debugging and monitoring.
- **Dockerized**: Comes with a `Dockerfile` for easy deployment.

## Architecture

The system's architecture is centered around a main orchestrator agent and several sub-agents:

1.  **`LlmAgent` (`adk_agent.py`)**: The top-level agent, `AGENT_ASSIST`, which holds all the other sub-agents as tools.
2.  **Sub-Agents (`sub_agents/`)**: Each sub-directory contains a specialized agent for a city department:
    - `licensing_transport_safety_department`
    - `parks_community_civic_department`
    - `public_work_department`
    - `sanitation_utilities_department`
    - `ticket_management`
3.  **A2A Server (`__main__.py`)**: A Starlette application that exposes the agent's capabilities over an HTTP interface, allowing it to receive tasks from other agents.
4.  **Database Tools (`tools.py`)**: Functions that allow the agent to interact with the `city_office.db` SQLite database.
5.  **Shared Libraries (`shared_libraries/`)**: Contains the database file and prompts used by the agents.

## Getting Started

### Prerequisites

- Python 3.11
- Docker (optional)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd officer_side_agent
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Configuration

1.  Create a `.env` file in the `officer_side_agent` directory.
2.  Add the necessary environment variables:

    ```env
    GOOGLE_GENAI_USE_VERTEXAI=TRUE
    GOOGLE_CLOUD_PROJECT=<your-gcp-project-id>
    CITY_OFFICE_AGENT_URL=http://localhost:8080
    GOOGLE_API_KEY=<your-google-api-key>
    GOOGLE_CLOUD_LOCATION=<your-gcp-location>
    ```
    *Note: The `CITY_OFFICE_AGENT_URL` should be the address where this agent itself is hosted.*

### Running the Application

#### Locally

To run the A2A server:

```bash
python __main__.py
```

The server will start on `http://0.0.0.0:8080`.

#### Using Docker

1.  **Build the Docker image:**
    ```bash
    docker build -t officer-side-agent .
    ```

2.  **Run the Docker container:**
    ```bash
    docker run -p 8080:8080 --env-file .env officer-side-agent
    ```

The server will be available at `http://localhost:8080`.

## Usage

This agent is designed to be called by other agents. An external agent can send a task to this service's A2A endpoint. Based on the task description, the `AGENT_ASSIST` will delegate the task to the appropriate sub-agent.

For example, if a task related to "a broken streetlight" is received, it might be routed to the `public_work_agent`. If a task is about "issuing a new permit," it might go to the `licensing_transport_safety_department` agent.

To view logs, you can navigate to the `/logs` endpoint in a web browser.

## Project Structure

```
officer_side_agent/
├── .env
├── .gitignore
├── adk_agent.py          # Main orchestrator agent
├── Dockerfile
├── requirements.txt
├── shared_libraries/
│   ├── city_office.db    # SQLite database
│   └── prompts.py        # Shared prompts
├── sub_agents/           # Directory for specialized agents
│   ├── licensing_transport_safety_department/
│   ├── ...
├── templates/
│   └── logs_ui.html      # HTML for log viewer
├── tools.py              # Database interaction tools
├── __init__.py
└── __main__.py           # A2A server entry point
