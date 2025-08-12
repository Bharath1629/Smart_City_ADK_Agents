# Citizen Side Agent

The Citizen Side Agent is a Gradio-based chatbot that acts as a primary interface for citizens to interact with various city services. It is designed to understand user queries, gather necessary information, and route requests to the appropriate specialized agents for handling.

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

This agent serves as a smart router or a "front-door" for citizen services. When a citizen sends a query, this agent's primary role is to:
1.  **Listen and Understand**: It parses the citizen's request to determine their intent.
2.  **Gather Information**: It identifies the required information for the specific query by consulting predefined workflows.
3.  **Delegate Tasks**: It routes the request to the correct backend agent (e.g., `CITY_OFFICE_AGENT`, `DISASTER_MANAGEMENT_AGENT`) that is equipped to handle the specific service.
4.  **Relay Responses**: It returns the responses from the backend agents to the citizen in a clear and understandable format.

The agent is built using the Google ADK (Agent Development Kit) and uses a powerful language model to manage the conversation flow.

## Features

- **Gradio Web Interface**: Provides a user-friendly chat interface for easy interaction.
- **Intent-Based Routing**: Uses an `INTENT_INDEX` to identify the correct workflow for a citizen's query.
- **Dynamic Information Gathering**: Reads `YAML` files to understand the steps and required information for each workflow.
- **Asynchronous Operations**: Built with `asyncio` to handle multiple operations concurrently, ensuring a responsive user experience.
- **Extensible Architecture**: Easily connect to new remote agents by adding their addresses to the configuration.
- **Dockerized**: Comes with a `Dockerfile` for easy containerization and deployment.

## Architecture

The system is composed of a few key components:

1.  **`RoutingAgent` (`agent.py`)**: The main agent that manages the conversation with the user. It is responsible for understanding the user's needs and delegating tasks to other agents.
2.  **`RemoteAgentConnections` (`remote_agent_connection.py`)**: A class that manages the connection and communication with the remote agents using the A2A (Agent-to-Agent) communication protocol.
3.  **Gradio UI (`__main__.py`)**: The web-based user interface that allows citizens to chat with the `RoutingAgent`.
4.  **Remote Agents**: These are external agents that handle specific tasks. The `citizen_side_agent` communicates with them via HTTP requests. The current implementation connects to:
    - `CITY_OFFICE_AGENT_URL`
    - `DISASTER_MANAGEMENT_AGENT_URL` (Note: This is in the `.env` but not actively used in the current `agent.py` initialization)

## Getting Started

### Prerequisites

- Python 3.11
- Docker (optional, for containerized deployment)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd citizen_side_agent
    ```

2.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Configuration

1.  Create a `.env` file in the root of the `citizen_side_agent` directory.
2.  Add the following environment variables to the file, replacing the placeholder values with your actual configuration:

    ```env
    GOOGLE_GENAI_USE_VERTEXAI=TRUE
    GOOGLE_CLOUD_PROJECT=<your-gcp-project-id>
    CITY_OFFICE_AGENT_URL=<url-to-your-city-office-agent>
    DISASTER_MANAGEMENT_AGENT_URL=<url-to-your-disaster-management-agent>
    GOOGLE_API_KEY=<your-google-api-key>
    GOOGLE_CLOUD_LOCATION=<your-gcp-location>
    ```

### Running the Application

#### Locally

To run the Gradio application directly:

```bash
python __main__.py
```

The application will be available at `http://0.0.0.0:8080`.

#### Using Docker

1.  **Build the Docker image:**
    ```bash
    docker build -t citizen-side-agent .
    ```

2.  **Run the Docker container:**
    ```bash
    docker run -p 8080:8080 --env-file .env citizen-side-agent
    ```

The application will be available at `http://localhost:8080`.

## Usage

Once the application is running, open your web browser and navigate to the provided URL. You can start a conversation with the "City Assist" bot. The bot will guide you through the process based on your queries.

For example, you can ask about:
- "I want to report a pothole."
- "How do I apply for a parking permit?"
- "What are the community events happening this weekend?"

The agent will identify the intent, ask for more details if necessary, and then contact the appropriate city service agent to get the information or process the request.

## Project Structure

```
citizen_side_agent/
├── .env                  # Environment variables
├── .gitignore            # Git ignore file
├── agent.py              # The core RoutingAgent logic
├── Dockerfile            # Docker configuration for containerization
├── README.md             # This file
├── remote_agent_connection.py # Handles communication with remote agents
├── requirements.txt      # Python dependencies
├── shared_libraries/     # Shared utilities and workflow definitions
│   ├── __init__.py
│   ├── index.json
│   ├── utils.py
│   └── workflows/
│       ├── general_feedback.yaml
│       ├── ...
├── __init__.py
└── __main__.py           # Entry point for the Gradio application
