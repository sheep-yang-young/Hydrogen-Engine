# Public Architecture

[Project Overview](../README.en.md) · [简体中文](architecture.zh-CN.md)

The following high-level architectural views describe Hydrogen Engine V1.0. They are intentionally abstract—they are not full C4 container or component diagrams, nor do they depict source-level dependencies, runtime processes, transport paths, or deployment topologies.

## 01 · System Context

![System Context](../assets/architecture/01-system-context-en.svg)

This view separates the engine boundary from the host application boundary. Host integrators and extension authors are presented strictly as conceptual roles; this diagram does not imply a publicly available SDK, a finished product, or a third-party extension ecosystem.

[PNG](../assets/architecture/01-system-context-en.png) · [SVG](../assets/architecture/01-system-context-en.svg)

## 02 · Logical Architecture

![Logical Architecture](../assets/architecture/02-logical-architecture-en.svg)

All three responsibilities reside within the engine's logical scope: **Kernel** provides the plugin runtime foundation, **World** maintains and evolves world state, and **Mind** organizes autonomous character behavior. Positioning Kernel at the base highlights its foundational role rather than implying a rigid call hierarchy.

[PNG](../assets/architecture/02-logical-architecture-en.png) · [SVG](../assets/architecture/02-logical-architecture-en.svg)

## 03 · Plugin Architecture

![Plugin Architecture](../assets/architecture/03-plugin-architecture-en.svg)

Plugin-based design serves as a core architectural principle, supported by the runtime foundation provided by Kernel. The illustrative capability blocks convey modular composition only and do not represent an actual plugin inventory, concrete interface specifications, or an executable runtime topology.

[PNG](../assets/architecture/03-plugin-architecture-en.png) · [SVG](../assets/architecture/03-plugin-architecture-en.svg)

## 04 · World–Mind Interaction

![World–Mind Interaction](../assets/architecture/04-world-mind-en.svg)

World exposes world state to inform Mind's behavioral reasoning, and Mind submits action proposals back to World. An action proposal does not constitute a direct state mutation. Implementation mechanisms—including authorization, decision-making, state resolution, persistence, and message timing—are intentionally omitted from this view.

[PNG](../assets/architecture/04-world-mind-en.png) · [SVG](../assets/architecture/04-world-mind-en.svg)

## Reading Boundaries

These views cover high-level architectural responsibilities and logical relationships only. Continuously evolving worlds and autonomous behavior represent active research directions rather than claims of complete product functionality or validation at a specific scale. Internal implementations, deployment architectures, developer interfaces, and research outcomes fall outside the scope of this public overview.
