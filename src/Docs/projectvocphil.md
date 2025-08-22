

# The Project Vocabulary

The project vocabulary is designed as a formal embodiment of modern systems engineering and project management principles. Its architecture is built upon a core philosophy of modularity, traceability, and full-lifecycle management. This document outlines the thinking behind its most important features.

---

## 1. Separation of Concerns: Mission vs. Project 🎯

A foundational principle of this model is the **clear distinction and formal integration** between the mission and the project.

* The **Mission Vocabulary** defines the **"why"**. It is concerned with the high-level, strategic aspects: Who are the **Stakeholders**? What are their **Concerns** and **Objectives**? What **Requirements** must the system meet? These are the foundational truths that motivate the entire endeavor.
* The **Project Vocabulary** defines the **"how"**. It focuses exclusively on the execution and management required to realize the mission. It answers questions like: Who has the **Authority** to do work? What is the **WorkPackage** structure? Which **Organizations** and **Persons** are responsible? What are the **Deliverables**?

By maintaining this distinction while ensuring formal integration, the model becomes far more flexible and reusable. A single mission (e.g., "Monitor Wildfires") could be realized by multiple, distinct projects over time, each with its own structure but all tracing back to the same set of stakeholder concerns. This architectural choice prevents the project's implementation details from polluting the mission's strategic intent.

---

## 2. Traceability from Planning to Execution ⛓️

A central goal is to create an unbroken, queryable chain of traceability from abstract plans to concrete actions and outputs. This is achieved through two key distinctions:

* **Process vs. Activity**: A `Process` is the definition of work—the "how-to" guide. An `Activity` is the scheduled instance of that work. This separation is critical. It allows a single, standard `Process` (e.g., "Conduct Critical Design Review") to be realized by multiple `Activity` instances, each with its own start/end dates and assigned personnel. This reflects how real-world projects operate, separating the standard operating procedure from its specific execution on a schedule.
* **Realization**: The `Realizes` relationship is the glue that connects planning to execution. A `WorkPackage` `realizes` a `Process`, formally linking a block of budget and authority to a defined set of tasks. Crucially, a `WorkPackage` can also `realize` a `Component`, creating a direct, unambiguous link between the team doing the work and the hardware or software they are responsible for creating. [cite_start]For instance, in the FireSat II model, the `WBS_SolarArrayMfg` work package directly `realizes` both the abstract `FabricateFlightHardware` process and the physical `SolarArrayAssembly` component it is tasked with building[cite: 2819, 2824, 2827, 2839].

---

## 3. Configuration Management through Baselines and Versioning  Matured

Complex projects are dynamic, and managing change is paramount. The vocabulary addresses this head-on by formalizing configuration management.

* **Semantic Versioning**: Every `Product` (document, model, dataset) has a dedicated `version` property. [cite_start]While the vocabulary encourages the use of semantic versioning conventions (e.g., "1.2.0"), it is currently supported by a flexible `xsd:string` type to accommodate various versioning schemes[cite: 7878, 7896].

* **Revision History**: The `Revises` relationship creates an explicit, historical chain. [cite_start]It allows you to trace the entire lifecycle of a document, understanding how `ProjectExecutionPlan_v2` evolved from `ProjectExecutionPlan_v1`[cite: 2829, 2842].

* **Baselines**: A `Baseline` captures a formal, agreed-upon state of the project at a key milestone (e.g., the "CDR Baseline"). It is not just a label; it is a formal `AggregatedElement` that groups specific versions of `Product`s and `Component`s. This creates an immutable, queryable snapshot of the project, which is essential for audits, change impact analysis, and formal reviews.

---

## 4. Comprehensive and Actionable Risk Management ⚠️

Risk management is elevated from a simple list to an integrated part of the project model.

* **Broad Scope**: Risks are not isolated. The `Affects` relationship is intentionally broad, allowing a `Risk` to be linked not just to a `WorkPackage` or `Component`, but also to a `Process` or a `Deliverable`. This allows for more nuanced modeling, such as identifying a risk that threatens a specific schedule milestone (`Deliverable`) or a critical procedure (`Process`).

* **Traceable Mitigation**: By linking `Mitigation` plans directly to the `Risk`s they address, the model makes risk management strategies explicit and traceable, ensuring that every identified risk has a corresponding, documented plan of action. [cite_start]For example, the `ProcurementDelayRisk` is formally linked to `affect` the `WBS_SolarArrayProcurement`, making the potential impact of this risk immediately clear and queryable[cite: 2819, 2832, 2843].