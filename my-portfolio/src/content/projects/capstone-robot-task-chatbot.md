---
title: "Robot Task Chatbot (Capstone)"
description: "A natural-language chatbot and live fleet dashboard that turns operator instructions into validated tasks for autonomous robots running on Open-RMF."
publishDate: "2026-09-09"
tags: ["Python", "FastAPI", "MCP", "Gemini", "React", "TypeScript", "Docker", "Open-RMF"]
isFeatured: true
---

## Overview
**Robot Task Chatbot** is my capstone project: a natural-language interface that lets building operators command a fleet of autonomous service robots without learning a dispatch console. Built for **JTC**, it connects to the **JTC ODP (Online Digital Platform)**, which manages robots through **Open-RMF**. An operator types something like *"Send ROBOT-9 to the GovTech drop-off"*, and the system works out which robot and which waypoint they mean, asks a follow-up question if the request is ambiguous, shows a plain-English **Task Summary Card**, and only dispatches once the operator confirms.

Alongside the chat, a live **Robot Status Dashboard** and **Map View** show where every robot is and what it is doing, and operators can save common jobs as reusable **Missions**.

I designed and built the whole stack myself, from the LLM orchestration layer down to the robot platform integration.

## Architecture
The system is split into three layers, all brought up with a single `docker compose up`:

* **React + TypeScript frontend:** a chat SPA that streams responses over Server-Sent Events, renders task summaries with a *Confirm & Dispatch* button, and hosts the telemetry dashboard, floor-plan map and missions panel.
* **FastAPI orchestration server:** runs the agentic tool-calling loop with **Google Gemini** (via the `google-genai` SDK), keeps per-session conversation history, and exposes REST endpoints for the dashboard and map.
* **MCP backend (FastMCP):** owns all robot domain logic: the robot registry, building waypoint dictionary, task payload builders and calls to the JTC ODP API, authenticated with OAuth 2.0 client credentials through Amazon Cognito. Access tokens are cached in memory and never exposed to the LLM. The orchestrator talks to it over the **Model Context Protocol** via stdio.

## Technical Highlights
### LLM tools over the Model Context Protocol
Robot capabilities are exposed to the model as eight MCP tools (`get_available_robots`, `get_available_waypoints`, `build_task_preview`, `dispatch_*_task`, `cancel_robot_task`, `get_robot_status`). The orchestrator converts the MCP tool schemas into Gemini function declarations, then runs a loop of *send → tool calls → execute → repeat* until the model returns a final answer. Keeping domain logic in the MCP server means the LLM never sees credentials or builds raw payloads itself.

### Safety rules for physical robots
Because a wrong dispatch moves a real robot, the system is built to fail safe:
* **Mandatory floor clarification:** when a location name exists on several floors, the model must ask which level instead of guessing.
* **Preview before dispatch:** every task is validated by `build_task_preview` and shown to the operator before anything is sent.
* **Granular dry-run switches:** task dispatch can be disabled for demos while live telemetry stays on.

### Live telemetry without LLM cost
The dashboard polls dedicated REST endpoints every few seconds, bypassing the LLM entirely. Raw building codes and survey coordinates are translated into human names (for example `1PDD-T4_02_GOVTECH` becomes *GovTech Office Drop-off, Tower 4*), and robot positions are projected from SVY21 coordinates onto floor-plan images using per-level anchor transforms.

### Missions
Operators can save a task as a reusable mission. A mission stores the *inputs* to the task builder rather than the built payload, so payload formats can evolve, the robot can be swapped at run time, and validation always runs against the robot's current position. Storage sits behind an interface so the JSON file store can later be replaced with a database without touching the endpoints.

## Testing
The orchestration layer is covered by unit and endpoint tests for the chat, session, LLM client, MCP client, robots and missions modules.
