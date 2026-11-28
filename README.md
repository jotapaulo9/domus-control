# DomusControl

A console-based smart home manager in Java, inspired by Home Assistant. Built as the final project for the *Object-Oriented Programming* course (2025/26).

Users manage *houses → rooms → smart devices*. They can turn devices on and off, use ECO and BOOST modes, and track energy use. A simulated clock records how long each device runs.

## Features

- *Accounts with host/guest roles.* Hosts manage their houses. Guests are invited to use the devices.
- *Device control.* Turn devices on and off, switch to ECO or BOOST, adjust the level (brightness, volume, shutter opening), and control the AC (mode and temperature).
- *Statistics.* Real-time and monthly consumption, the house that consumes the most, top 3 devices by usage time and by number of activations, top 3 rooms by number of devices.
- *Persistence.* The full state is saved to and loaded from a binary file using Java serialization.

## Design highlights

The device model is built so that *a new device type takes one new class*, with no changes to existing code (the Open/Closed Principle):

```mermaid
classDiagram
  IDomusSimples <|.. ADomusSimples
  IDomusComplexo <|.. ADomusComplexo
  ADomusSimples <|-- ADomusComplexo
  ADomusComplexo <|-- DomusLampada
  ADomusComplexo <|-- DomusAC
  ADomusSimples <|-- DomusPercianas
  ADomusSimples <|-- DomusRegador
  ADomusSimples <|-- DomusSoundSystem
  class ADomusSimples { <<abstract>> }
  class ADomusComplexo { <<abstract>> }
  class IDomusSimples { <<interface>> }
  class IDomusComplexo { <<interface>> }
```

- *A controller facade* separates business logic from the text-menu UI.
- *Strict encapsulation.* Getters return defensive copies, never internal references.
- *Data structures chosen for each job.* HashMaps give O(1) lookup of houses and users by ID. Lists hold a room's devices, since those are usually processed all together.
- *State-based consumption.* Each state (ON / ECO / BOOST / OFF) applies its own consumption multiplier, with no type checks needed.

## Running it

Requires *Java 17+* and has no external dependencies.

```bash
javac -d out $(find src -name "*.java")
java -cp out AppDomusControl.AppDomusControl
```

Demo login: joao@gmail.com / 1234. The app starts with sample houses, rooms and devices.

## Status

The project implements the brief's entity-management, statistics and persistence requirements. Automations, schedules and scenarios were left as future work.

Full report, in Portuguese, with the class diagram and screenshots: [project report](./Programa%C3%A7%C3%A3o%20Orientada%20aos%20Objetos%20%282%29.pdf)

## Team

- João Paulo Cascais
- João Pontes
- Miguel Gonçalves
