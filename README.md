# Smart City Agents

This project is a multi-agent system designed to simulate and manage various aspects of a smart city's operations. It consists of three distinct agents that work together to handle citizen requests, manage disaster alerts, and delegate tasks to city officials.

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Agent Descriptions](#agent-descriptions)
  - [1. Citizen Side Agent](#1-citizen-side-agent)
  - [2. Officer Side Agent](#2-officer-side-agent)
  - [3. Disaster Management Agent](#3-disaster-management-agent)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
- [Running the System](#running-the-system)
- [How It Works](#how-it-works)

## Overview

The Smart City Agents project demonstrates a sophisticated, decentralized system where different agents with specialized roles collaborate to solve complex tasks. This setup allows for a modular and scalable architecture, where new agents can be added to handle additional city services without disrupting the existing system.

## System Architecture

The system is composed of three main agents that communicate with each other using an Agent-to-Agent (A2A) protocol.

```
[ Citizen ] <--> [ Citizen Side Agent (Gradio UI) ]
                     |
                     | (A2A)
                     v
[ Officer Side Agent ] <--> [ SQLite DB ]
   ^
   | (A2A)
   |
[ Disaster Management Agent ]
```

- The **Citizen Side Agent** is the primary entry point for users.
- The **Officer Side Agent** is the central hub for processing tasks and managing city resources.
- The **Disaster Management Agent** is a specialized service for handling emergency alerts.

## Agent Descriptions

### 1. Citizen Side Agent

- **Role**: Acts as the front-facing chatbot for citizens. It provides a Gradio-based UI for users to submit queries.
- **Responsibilities**:
  - Understands and processes citizen requests.
  - Gathers necessary information based on predefined workflows.
  - Routes tasks to the `Officer Side Agent` for execution.
- **Directory**: `citizen_side_agent/`

### 2. Officer Side Agent

- **Role**: A backend agent that orchestrates various city departments.
- **Responsibilities**:
  - Receives tasks from the `Citizen Side Agent`.
  - Delegates tasks to a suite of specialized sub-agents (e.g., for sanitation, public works, safety).
  - Interacts with a SQLite database to manage technician assignments and other city data.
- **Directory**: `officer_side_agent/`

### 3. Disaster Management Agent

- **Role**: A specialized agent for managing and routing disaster-related alerts.
- **Responsibilities**:
  - Can be triggered to send alerts about various disaster scenarios.
  - Forwards these alerts to the `Officer Side Agent` for further action.
  - Includes a tool to simulate disaster events for testing.
- **Directory**: `disaster_management/`

## Getting Started

### Prerequisites

- Python 3.11
- Docker (optional)

### Installation

For each of the three agent directories (`citizen_side_agent`, `officer_side_agent`, `disaster_management`), navigate into the directory and install the dependencies:

```bash
cd citizen_side_agent
pip install -r requirements.txt
cd ..

cd officer_side_agent
pip install -r requirements.txt
cd ..

cd disaster_management
pip install -r requirements.txt
cd ..
```

### Configuration

Each agent has its own `.env` file that needs to be configured. The most important part is to ensure the URLs for the agents are set up correctly so they can communicate.

1.  **`officer_side_agent/.env`**:
    Set the `CITY_OFFICE_AGENT_URL` to the address where this agent will be hosted. If running locally, this might be `http://localhost:8080`.

2.  **`citizen_side_agent/.env`**:
    Set the `CITY_OFFICE_AGENT_URL` to the address of the running `officer_side_agent`.

3.  **`disaster_management/.env`**:
    Set the `CITY_OFFICE_AGENT_URL` to the address of the running `officer_side_agent`.

## Running the System

To run the full system, you will need to start each agent in a separate terminal. The order is important.

1.  **Start the Officer Side Agent:**
    This agent needs to be running first as the other two depend on it.
    ```bash
    cd officer_side_agent
    python __main__.py
    ```
    This will start the A2A server, typically on port `8080`.

2.  **Start the Citizen Side Agent:**
    In a new terminal:
    ```bash
    cd citizen_side_agent
    python __main__.py
    ```
    This will start the Gradio UI, also on port `8080`. You may need to run it on a different port if `8080` is already taken by the officer agent. To do so, you can modify the `__main__.py` file to specify a different port.

3.  **Start the Disaster Management Agent:**
    In another new terminal:
    ```bash
    cd disaster_management
    python __main__.py
    ```
    This will start the disaster management service, which can also be run on a different port if needed.

## How It Works

1.  A citizen interacts with the **Citizen Side Agent** through its Gradio interface.
2.  The **Citizen Side Agent** determines the user's intent and forwards a structured task to the **Officer Side Agent**.
3.  The **Officer Side Agent** receives the task and delegates it to the appropriate internal sub-agent (e.g., public works).
4.  The sub-agent processes the task, potentially interacting with the database.
5.  The response is sent back up the chain to the citizen.

In a disaster scenario, the **Disaster Management Agent** can be triggered to send an alert to the **Officer Side Agent**, which would then take appropriate action.
