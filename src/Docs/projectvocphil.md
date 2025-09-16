

# The Project Vocabulary

The project vocabulary is designed as a formal embodiment of modern systems engineering and project management principles. Its architecture is built upon a core philosophy of modularity, traceability, and full-lifecycle management. This document outlines the thinking behind its most important features.

---

## 1. Separation of Concerns: Mission vs. Project 🎯

A foundational principle of this model is the **clear distinction and formal integration** between the mission and the project.

* The **Mission Vocabulary** defines the **"why"**. It is concerned with the high-level, strategic aspects: Who are the **Stakeholders**? What are their **Concerns** and **Objectives**? What **Requirements** must the system meet? These are the foundational truths that motivate the entire endeavor.
* The **Project Vocabulary** defines the **"how"**. It focuses exclusively on the execution and management required to realize the mission. It answers questions like: Who has the **Authority** to do work? What is the **WorkPackage** structure? Which **Organizations** and **Persons** are responsible? What are the **Deliverables**?

> [!NOTE]
> The Mission Vocabulary is also about the **"what"** to the degree that it talks about components, interfaces, functions, etc. 

By maintaining this distinction while ensuring formal integration, the model becomes far more flexible and reusable. A single mission (e.g., "Monitor Wildfires") could be realized by multiple, distinct projects over time, each with its own structure but all tracing back to the same set of stakeholder concerns. This architectural choice prevents the project's implementation details from polluting the mission's strategic intent.

> [!NOTE]
> I think I'd say instead that there can be multiple instances of the class `MonitorWildfires` (subclass of `mission:Mission`), each of which is authorized by a project:Project. A `Project` may authorize more than one `Mission`, but I think it's confusing to say a `Mission` is authorized by more than one `Project`. If it's important to group like missions, you can always use a `analysis:Characterization` (or other property) to associate them with a campaign.
---

## 2. Traceability from Planning to Execution ⛓️

A central goal is to create an unbroken, queryable chain of traceability from abstract plans to concrete actions and outputs. This is achieved through two key distinctions:

* **Process vs. Activity**: A `Process` is the definition of work—the "how-to" guide. An `Activity` is the scheduled instance of that work. This separation is critical. It allows a single, standard `Process` (e.g., "Conduct Critical Design Review") to be realized by multiple `Activity` instances, each with its own start/end dates and assigned personnel. This reflects how real-world projects operate, separating the standard operating procedure from its specific execution on a schedule.
* **Realization**: The `Realizes` relationship is the glue that connects planning to execution. A `WorkPackage` `realizes` a `Process`, formally linking a block of budget and authority to a defined set of tasks. Crucially, a `WorkPackage` can also `realize` a `Component`, creating a direct, unambiguous link between the team doing the work and the hardware or software they are responsible for creating. [cite_start]For instance, in the FireSat II model, the `WBS_SolarArrayMfg` work package directly `realizes` both the abstract `FabricateFlightHardware` process and the physical `SolarArrayAssembly` component it is tasked with building[cite: 2819, 2824, 2827, 2839].

> [!NOTE]
> `Process` vs. `Activity` seems to confound class vs instance. To use your example, `ConductCriticalDesignReview` is a subclass of `project:Process` that restricts the properties of every instance of that subclass, of which there may be many. I don't think you need two classes to do that. The `Process`/`Activity` distinction may be otherwise important (e.g., different levels of organizational responsibility), but anything that sounds like an instance instantiating another instance is semantically suspect.

> [!NOTE]
> I have come to think somewhat differently of the `realizes` relation. In the early days of IMCE, I imagined the customer would postulate, e.g., a `Component` (could be any `RealizedElement`) and the supplier would postulate one or more corresponding realizing elements. After better understanding the pattern of attributing named graphs to `Authorities`, I'm not sure we need this baggage. The customer can postulate the instance as before, and the supplier can say whatever they need to as references to that instance, including, for example, that it `contains` (or `aggregates`) supplier-postulated instances.
> 
> The customer would assert that the supplier `supplies` the instance, which would indicate that we should look to named graphs attributable to that supplier for realizational details.
> 
> I used this pattern on the ECS Demo and it worked well.
---

## 3. Configuration Management through Baselines and Versioning  Matured

Complex projects are dynamic, and managing change is paramount. The vocabulary addresses this head-on by formalizing configuration management.

* **Semantic Versioning**: Every `Product` (document, model, dataset) has a dedicated `version` property. [cite_start]While the vocabulary encourages the use of semantic versioning conventions (e.g., "1.2.0"), it is currently supported by a flexible `xsd:string` type to accommodate various versioning schemes[cite: 7878, 7896].

* **Revision History**: The `Revises` relationship creates an explicit, historical chain. [cite_start]It allows you to trace the entire lifecycle of a document, understanding how `ProjectExecutionPlan_v2` evolved from `ProjectExecutionPlan_v1`[cite: 2829, 2842].

* **Baselines**: A `Baseline` captures a formal, agreed-upon state of the project at a key milestone (e.g., the "CDR Baseline"). It is not just a label; it is a formal `AggregatedElement` that groups specific versions of `Product`s and `Component`s. This creates an immutable, queryable snapshot of the project, which is essential for audits, change impact analysis, and formal reviews.

> [!NOTE]
> In the Project vocabulary we get at this with the notion of a `DevelopmentState`. A `Product` (e.g., a `Document`) `manifests` multiple `DevelopmentStates` (in the case of a document, versions). A `DevelopmentState` is a `Deliverable`, which means it can be the input to or output from a `Process`. Between any two versions there is at least one `Process` that took the earlier as input and produced the later as output. The revision history is implicit in that.
> 
> I had the model of a Gantt chart in mind when developing this vocabulary. `Processes` become Tasks and `Deliverables` become milestones. Nothing appears _de novo_ except customer input. Everything else has a producing `Process`.
> 
> With this approach, it makes sense for a `Baseline` to be a `DevelopmentState` of the `Project` that aggregates lower-level `DevelopmentStates`.
---

## 4. Comprehensive and Actionable Risk Management ⚠️

Risk management is elevated from a simple list to an integrated part of the project model.

* **Broad Scope**: Risks are not isolated. The `Affects` relationship is intentionally broad, allowing a `Risk` to be linked not just to a `WorkPackage` or `Component`, but also to a `Process` or a `Deliverable`. This allows for more nuanced modeling, such as identifying a risk that threatens a specific schedule milestone (`Deliverable`) or a critical procedure (`Process`).

* **Traceable Mitigation**: By linking `Mitigation` plans directly to the `Risk`s they address, the model makes risk management strategies explicit and traceable, ensuring that every identified risk has a corresponding, documented plan of action. [cite_start]For example, the `ProcurementDelayRisk` is formally linked to `affect` the `WBS_SolarArrayProcurement`, making the potential impact of this risk immediately clear and queryable[cite: 2819, 2832, 2843].