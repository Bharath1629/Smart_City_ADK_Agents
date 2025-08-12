# Disaster Management Agent

The Disaster Management Agent is a specialized service designed to handle and route disaster-related alerts. It features a Gradio-based user interface for interaction and includes a tool for simulating disaster alerts.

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

This agent acts as a central hub for disaster management communications. Its primary responsibilities are:
1.  **Receive and Analyze Requests**: It takes in requests from a human agent or an automated system.
2.  **Route Alerts**: It determines the appropriate remote agent (e.g., `CITY_OFFICE_AGENT`) to notify based on the request.
3.  **Delegate Tasks**: Using the `send_message` function, it assigns actionable tasks to the designated remote agents, providing them with necessary details about the disaster.
4.  **Simulate Alerts**: It includes a tool to simulate various disaster scenarios for testing and demonstration purposes.

The agent is built using the Google ADK (Agent Development Kit) and leverages a language model to manage its routing logic.

## Features

- **Gradio Web Interface**: A user-friendly chat interface for interacting with the agent.
- **Task Routing**: Intelligently routes disaster-related tasks to the appropriate remote agents.
- **Disaster Alert Simulation**: The `run_disaster_alerts` tool in `tools.py` can simulate a variety of disaster warnings, such as tornados, wildfires, and earthquakes.
- **Asynchronous Operations**: Built with `asyncio` for efficient, non-blocking I/O.
- **Extensible**: Can be configured to connect to various remote agents as needed.
- **Dockerized**: Includes a `Dockerfile` for easy containerization and deployment.

## Architecture

The system consists of several key components:

1.  **`RoutingAgent` (`agent.py`)**: The core agent that manages incoming requests and routes them. It is named `Disaster_Management_Routing_Agent`.
2.  **`RemoteAgentConnections` (`remote_agent_connection.py`)**: Manages the A2A (Agent-to-Agent) communication with other services.
3.  **Gradio UI (`__main__.py`)**: The web interface that allows users to interact with the agent.
4.  **Alert Simulation (`tools.py`)**: A standalone script that can be used to generate a stream of random disaster alerts.
5.  **Remote Agents**: External agents that receive tasks from the Disaster Management Agent. The current configuration points to a `CITY_OFFICE_AGENT_URL`.

## Getting Started

### Prerequisites

- Python 3.11
- Docker (optional)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd disaster_management
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Configuration

1.  Create a `.env` file in the `disaster_management` directory.
2.  Populate it with the necessary environment variables:

    ```env
    GOOGLE_GENAI_USE_VERTEXAI=TRUE
    GOOGLE_CLOUD_PROJECT=<your-gcp-project-id>
    CITY_OFFICE_AGENT_URL=<url-to-your-city-office-agent>
    GOOGLE_API_KEY=<your-google-api-key>
    GOOGLE_CLOUD_LOCATION=<your-gcp-location>
    ```

### Running the Application

#### Locally

To run the Gradio application:

```bash
python __main__.py
```

The application will be available at `http://0.0.0.0:8080`.

To run the disaster alert simulation tool:
```bash
python tools.py
```

#### Using Docker

1.  **Build the Docker image:**
    ```bash
    docker build -t disaster-management-agent .
    ```

2.  **Run the Docker container:**
    ```bash
    docker run -p 8080:8080 --env-file .env disaster-management-agent
    ```

The application will be available at `http://localhost:8080`.

## Usage

Open the Gradio interface in your browser. You can interact with the assistant to send disaster-related information to other agents.

For example, you could instruct the agent:
- "There is a wildfire spreading north of the city. Send an alert to the city office with this information."
- "A severe thunderstorm warning is in effect until 5 PM. Notify all relevant departments."

The agent will then use its `send_message` tool to relay this information to the configured `CITY_OFFICE_AGENT_URL`.

## Project Structure

```
disaster_management/
├── .env                  # Environment variables
├── .gitignore            # Git ignore file
├── agent.py              # The core RoutingAgent logic
├── Dockerfile            # Docker configuration
├── README.md             # This file
├── remote_agent_connection.py # Handles A2A communication
├── requirements.txt      # Python dependencies
├── tools.py              # Contains the disaster alert simulation tool
├── __init__.py
└── __main__.py           # Entry point for the Gradio application
