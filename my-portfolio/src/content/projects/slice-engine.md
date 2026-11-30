---
title: "Slice Engine"
description: "A custom 3D C++ engine and editor built by a 14-person team over two semesters to ship the action game Weight of the Sky."
publishDate: "2026-04-13"
tags: ["C++", "C#", "Mono", "Custom Engine", "3D", "RTTR", "ImGui"]
isFeatured: true
---

<!-- TODO (Gideon): add youtubeVideoId or itchGameId if Weight of the Sky has a trailer or itch page -->

## Overview
**Slice Engine** is a custom 3D game engine and editor written in C++ during my final-year game project at DigiPen (CSD3451/UXG3450). It was built by a team of 11 programmers and 3 designers to develop **Weight of the Sky**, a 3D action game with cinematic set pieces and boss fights.

Coming off [Carmicah Engine](/projects/carmicah-engine), I was **Technical Co-Lead** responsible for engine architecture, and owned the **C# scripting system** that the whole team, programmers and designers alike, used to build gameplay.

The engine is split into three projects: **SliceEngine** (runtime), **SliceEditor** (ImGui editor) and **SliceScript** (C# gameplay scripts), and integrates Jolt Physics, FMOD, Recast navigation, RTTR reflection and the Mono runtime.

## Technical Overview
### C# Scripting System
Building on what I learned embedding Mono in Carmicah, I built a more complete scripting layer for Slice:
* **`SliceBehaviour` lifecycle:** a Unity-style base class with engine-driven lifecycle hooks, frame and unscaled delta time, and access to components on the owning GameObject.
* **Coroutine manager:** C#-side coroutines for timed and sequenced gameplay logic, with completion callbacks.
* **Animation events and collision callbacks** routed from the native engine into scripts, so designers could trigger gameplay from animation timelines and trigger boxes.
* **Memory safety:** tracked down and fixed leaks across the native/managed boundary as the script count grew.

### Script Serialization & Reflection
To let designers tune gameplay in the editor instead of code, I made public script fields **editable in the inspector and saved with the scene**. Using RTTR reflection, the system serializes and deserializes script variables including floats, vectors, lists and GameObject references.

### Prefab Variables
I extended the prefab system so scripts can hold **references to prefabs** (for example, the projectile a spawner fires) and instantiate them at run time, including nested child prefabs, with validation that stops scene objects being assigned where a prefab is expected.

### Gameplay & Cinematics
Toward the end of production I moved onto the game itself: scripting the level 3 boss and projectile spawners, trigger-box driven camera work, dialogue and HUD flow, and an in-engine **cinematic system** with camera animation, letterbox bars, audio cues and scene transitions.

<!-- TODO (Gideon): check the list above and remove anything that was mainly a teammate's work -->
