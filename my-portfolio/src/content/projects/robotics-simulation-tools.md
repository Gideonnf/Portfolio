---
title: "Robotics Simulation Tools (JTC Internship)"
description: "A Dockerised set of robot and building emulators (MiR robot, lifts, turnstiles) and a C++ map visualiser for testing an Open-RMF fleet without physical hardware."
publishDate: "2026-06-05"
tags: ["Python", "FastAPI", "C++", "raylib", "React", "Docker", "Open-RMF", "ROS 2"]
isFeatured: false
---

<!-- TODO (Gideon): check the internship dates, team/supervisor context, and whether you want to add screenshots (RMF_Visualizer/Images) -->

## Overview
During my internship at **JTC**, I worked on autonomous service robots managed through **Open-RMF** (Robotics Middleware Framework). Testing against real robots, lifts and turnstiles is slow and needs the hardware to be free, so I built a set of **local emulators** that behave like the real devices. They let the RMF fleet adapters and integration code run end to end on a laptop.

Everything starts with one `docker compose up`, with each emulator in its own container:

| Service | What it emulates | Stack |
|---|---|---|
| **MiR Simulator** | A MiR100 mobile robot's REST API | Python, FastAPI |
| **Lift Simulator** + dashboard | Building lifts that robots call and ride between floors | Python, FastAPI, React |
| **Turnstile Simulator** | The building's turnstile and security access endpoints | Python, FastAPI |
| **RMF Map Visualiser** | Live view of the building map with the robot's position | C++, raylib, yaml-cpp |

## MiR Robot Emulator
A stateful FastAPI service that mirrors the **MiR REST API** closely enough for the real RMF MiR fleet adapter to drive it unchanged. It implements robot status, missions and mission queues, mission groups and actions, positions, maps, registers and Wi-Fi endpoints, and it simulates the robot moving between positions on the JTC floor maps over time, with battery level, orientation and docking.

## Lift & Turnstile Emulators
* **Lift simulator:** models lift cars with current and destination levels, door and motion states, and a request queue. A robot can request a lift, wait for it, board, and confirm it has boarded through notification endpoints. Requests time out if nobody boards. A small **React dashboard** polls the simulator so you can watch the lifts move in real time.
* **Turnstile simulator:** a FastAPI mock of the 16 turnstile and holding-zone endpoints the robots use to pass security gates, with request logging for debugging.

## RMF Map Visualiser
A native C++ app built with **raylib** that loads Open-RMF building map YAML files (levels, waypoints, lanes), renders each floor plan, and polls the robot over HTTP to plot its live position. Robot coordinates are mapped onto the floor-plan image using a two-point similarity transform. It has pan/zoom camera controls and a level switcher.

## What I Learned
This was my first time working with ROS 2 and Open-RMF. Building the emulators meant reading the real devices' API specs closely, and it gave me a much better understanding of how RMF's fleet adapters, building maps and door/lift integrations fit together. That understanding carried directly into my capstone, the [Robot Task Chatbot](/projects/capstone-robot-task-chatbot).
