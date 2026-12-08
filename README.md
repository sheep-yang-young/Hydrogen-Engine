# Hydrogen Engine

**Hydrogen Studio's first independently developed, fully plugin-based microkernel engine**

`V1.0` · `Development Milestone` · `Active Development`

[简体中文](README.zh-CN.md) · [Public Architecture](docs/architecture.md)

---

## Overview

Hydrogen Engine is an in-house microkernel engine built on a minimal core and a fully plugin-based architecture. By decoupling foundational runtime infrastructure from concrete domain capabilities, the engine enables modular composition and on-demand extensibility.

Building upon this foundation, Hydrogen Engine explores continuously evolving worlds and autonomous character behavior, establishing the technical groundwork for next-generation interactive experiences.

## FOUNDATION — 100 Days

A 100-second commemorative short film documenting the first 100 days of Hydrogen Engine's development.

[![FOUNDATION — 100 Days](assets/foundation/foundation-cover-en.jpg)](assets/foundation/foundation-100-days-en.mp4)

[Watch the English film](assets/foundation/foundation-100-days-en.mp4) · [中文版](assets/foundation/foundation-100-days-zh.mp4)

## Design Principles

| Principle              | Architectural Direction                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Microkernel**        | Minimizes core responsibilities, decoupling foundational runtime infrastructure from concrete capabilities |
| **Fully Plugin-Based** | Treats plugins as the primary unit for capability extension, composition, and evolution                    |
| **Modular Isolation**  | Enforces clear responsibility boundaries to reduce coupling and contain fault propagation                  |
| **World Continuity**   | Explores continuously evolving worlds grounded in explicit state, facts, and rules                         |
| **Autonomy**           | Decouples world state from behavioral decision-making to explore goal-driven character autonomy            |

## Public Architecture

![Hydrogen Engine V1.0 public logical architecture](assets/architecture/02-logical-architecture-en.png)

| Architectural Domain | Primary Responsibility                                           |
| -------------------- | ---------------------------------------------------------------- |
| **Kernel**           | Minimal microkernel infrastructure and plugin runtime foundation |
| **Plugin System**    | Capability extension and modular system composition              |
| **World**            | Maintains and evolves authoritative world state                  |
| **Mind**             | Organizes autonomous character behavior                          |

World exposes world state to Mind, while Mind submits action proposals back to World. Arrows in the diagrams denote logical information flows rather than concrete call paths; likewise, the Plugin System represents an architectural paradigm rather than a mandatory intermediate layer.

### Additional Architecture Views

> Note: **02 · Logical Architecture** is displayed above.

#### 01 · System Context

Engine boundary and conceptual external roles

![01 · System Context](assets/architecture/01-system-context-en.png)

#### 03 · Plugin Architecture

Microkernel foundation and modular capability composition principles

![03 · Plugin Architecture](assets/architecture/03-plugin-architecture-en.png)

#### 04 · World–Mind Interaction

Logical information flows between world state and action proposals

![04 · World–Mind Interaction](assets/architecture/04-world-mind-en.png)

[Explore the full architecture documentation →](docs/architecture.md)

## Development Milestones

| Date       | Day     | Milestone                   |
| ---------- | ------- | --------------------------- |
| 2026.09.01 | DAY 0   | Project initiated           |
| 2026.12.07 | DAY 97  | V1.0 development completed  |
| 2026.12.10 | DAY 100 | 100-day milestone (planned) |

V1.0 marks a foundational engineering milestone rather than the culmination of the engine's development.

## Project Status & Disclosure

This repository serves as the public technical showcase for Hydrogen Engine, documenting its development milestones, design principles, and high-level architecture.

- **Development Milestone:** V1.0 is a staged engineering milestone and does not represent a general-availability (GA) or finished product release.
- **Non-Open-Source Repository:** Engine source code, SDKs, and internal technical materials are not publicly available; this is not an open-source engine repository.
- **High-Level Abstraction:** Public architecture views intentionally omit internal implementation details and do not reflect actual deployment topologies, concrete interfaces, or a complete capability inventory.

## Provisional Naming & Rights Notice

All names referenced in this repository—including **Hydrogen Engine**, **Hydrogen Studio (氢工作室)**, and associated module or project identifiers—are provisional working titles and remain subject to change.

If any name used herein inadvertently infringes upon your trademark or other legitimate rights, we sincerely apologize for any inconvenience caused. Please contact us at [sheep5506@gmail.com](mailto:sheep5506@gmail.com), and we will promptly review the matter and take appropriate remedial action.

---

<p align="center"><strong>The foundation is built · The exploration continues</strong></p>
<p align="center">Hydrogen Engine · Hydrogen Studio</p>
