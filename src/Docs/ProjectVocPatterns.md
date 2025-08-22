
### P1: Project Authorization and Organizational Responsibility Hierarchy

This pattern defines the formal **chain of command** and links it to the real-world organizations and people involved. This pattern is the backbone of the entire project structure.

It answers the fundamental questions:

  * "Who has the authority to authorize work?"
  * "Which organization is ultimately responsible for a project?"
  * "How do we connect an individual person to a formal role within this structure?"

#### Pattern Synopsis

This pattern establishes the **foundational framework of authority and accountability** for the entire project. It models the top-down chain of command, starting from a high-level `Program` that `authorizes` a `Project`, which in turn `authorizes` subordinate `WorkPackage`s. Crucially, it links this formal work structure to the real-world entities responsible for it. An `Organization` (e.g., a government agency or a contractor) `hasResponsibilityFor` an `Authority` (like a project), and a `Person` `belongsTo` an `Organization` and is assigned a `Role` within that structure. This pattern provides the complete, end-to-end traceability from the highest programmatic authority down to the individual team members and their roles.

-----

#### New Vocabulary

This pattern integrates several core concepts and `relation entity` types from the `project` vocabulary to build the complete organizational and authorization structure. Note how relationships are defined as `relation entity` types, which allows for reified links and includes explicit `forward` and `reverse` properties for creating assertions.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

// --- Core Concepts ---

@rdfs:label "Authority"
concept Authority

// Subtypes of Authority that form the hierarchy.
concept Program < Authority [
    restricts all authorizes to Project
]
concept Project < Authority, RealizedElement [
    restricts all authorizes to WorkPackage
    restricts all isAuthorizedBy to Program
    restricts all supplies to mission:Mission
]
concept WorkPackage < base:Package, Authority, RealizedElement [
    restricts all authorizes to WorkPackage
]

concept Organization < base:IdentifiedElement
concept Person < base:IdentifiedElement
concept Role < base:IdentifiedElement

// --- Key Relationships ---

relation entity Authorizes [
    from Authority
    to Authority
    forward authorizes
    reverse isAuthorizedBy
    inverse functional asymmetric irreflexive
]

relation entity HasResponsibilityFor [
    from Organization
    to Authority
    forward hasResponsibilityFor
    reverse isResponsibilityOf
    inverse functional
]

relation entity BelongsTo [
    from Person
    to Organization
    forward belongsTo
    reverse isMemberOf
]

relation entity HasRole [
    from Person
    to Role
    forward hasRole
    reverse isRoleOf
    inverse functional asymmetric irreflexive
]
```

-----

#### New Description

The FireSat II project exists within a formal hierarchy. It is part of the **Earth Observation Program**, for which **NOAA** is responsible. The program authorizes the **FireSat II Project**, which is managed by the contractor, **AeroFire Dynamics**. **Alice Williams**, an employee of AeroFire Dynamics, is assigned the formal role of **Program Manager**.

This example uses the canonical instances from the consolidated project description to construct the top-to-bottom chain of command and responsibility.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// --- Organizations and People ---
instance NOAA : project:Organization [
    base:hasIdentifier "ORG-01"
    base:hasCanonicalName "National Oceanic and Atmospheric Administration"
]

instance AeroFireDynamics : project:Organization [
    base:hasIdentifier "ORG-02"
    base:hasCanonicalName "AeroFire Dynamics"
]

instance AliceWilliams : project:Person [
    base:hasIdentifier "PERSON-01"
    base:hasCanonicalName "Alice Williams"
]

// --- Authorities and Roles ---
instance EarthObservationProgram : project:Program [
    base:hasIdentifier "PGM-EOP"
    base:hasCanonicalName "Earth Observation Program"
]

instance FireSatII_Project : project:Project [
    base:hasIdentifier "PROJ-FSII"
    base:hasCanonicalName "FireSat II Constellation Project"
]

instance ProgramManagerRole : project:Role [
    base:hasIdentifier "ROLE-PM"
    base:hasCanonicalName "Program Manager"
]

// --- Building the Hierarchy using forward properties ---

// 1. Link Organizations to their responsibilities.
ref instance NOAA [ project:hasResponsibilityFor EarthObservationProgram ]
ref instance AeroFireDynamics [ project:hasResponsibilityFor FireSatII_Project ]

// 2. Define the authorization chain.
ref instance EarthObservationProgram [ project:authorizes FireSatII_Project ]

// 3. Connect the person to their organization and role.
ref instance AliceWilliams [
    project:belongsTo AeroFireDynamics
    project:hasRole ProgramManagerRole
]
```

[cite\_start][cite: 3, 4, 24, 25, 26]

-----

### P2: Role is Assigned To an Element

This pattern models how **responsibility is allocated** within a project. It connects a `Role`, which represents a set of duties, to an `AssignedElement`, which is any task, process, or element that requires responsible personnel. The core of this pattern is the `HasAssignment` relationship, which explicitly links a role to its duties. This creates a formal, traceable, and queryable structure for managing assignments, from high-level process ownership to specific tasks like document preparation and approval.

-----

#### New Vocabulary

This pattern uses an **aspect** to mark elements that can be assigned, along with several **concepts** and **relation entities** that participate in the assignment process.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Assigned Element"
aspect AssignedElement

@rdfs:label "Role"
concept Role < base:IdentifiedElement

// 'Process' and 'Activity' are concrete concepts that have the 'AssignedElement' aspect.
@rdfs:label "Process"
concept Process < base:IdentifiedElement, AssignedElement, RealizedElement

@rdfs:label "Activity"
concept Activity < RealizedElement, AssignedElement [
    restricts all realizes to Process
]

// The core relationship for this pattern.
@rdfs:label "Has Assignment"
relation entity HasAssignment [
    from Role
    to AssignedElement
    forward hasAssignment
    reverse isAssignedTo
    asymmetric irreflexive
]

// The following relations specialize 'HasAssignment', inheriting its structure
// while providing more specific meaning for document lifecycle roles.
relation entity Approves < HasAssignment [ from Role to Product ... ]
relation entity Prepares < HasAssignment [ from Role to Product ... ]
```

[cite\_start][cite: 5064, 5065, 5066, 5068, 5069, 5070, 5075, 5079]

-----

#### New Description

For the FireSat II project, specific roles are assigned to critical engineering processes and activities. The **Chief Engineer** is formally assigned responsibility for the "Conduct Critical Design Review" process. That same role is also explicitly assigned to the "Execute Critical Design Review" activity, which is the concrete realization of that process scheduled on the calendar.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// Role from the previous example
instance ChiefEngineerRole : project:Role [
    base:hasIdentifier "ROLE-CE"
    base:hasCanonicalName "Chief Engineer"
]

// A high-level Process
instance ConductCDR : project:Process [
    base:hasIdentifier "PROC-CDR"
    base:hasCanonicalName "Conduct Critical Design Review"
]

// An Activity that realizes the Process
instance ExecuteCDR : project:Activity [
    base:hasIdentifier "ACT-CDR-01"
    base:hasCanonicalName "Execute Critical Design Review"
    project:startDate "2026-06-01T09:00:00Z"^^xsd:dateTime
    project:endDate "2026-06-05T17:00:00Z"^^xsd:dateTime
    project:realizes ConductCDR
]

// Example: Simple, unreified assignments using the reverse property.
// These statements assert that the Chief Engineer is responsible for both the
// abstract process and its concrete execution.
ref instance ConductCDR [
    project:isAssignedTo ChiefEngineerRole
]

ref instance ExecuteCDR [
    project:isAssignedTo ChiefEngineerRole
]
```

[cite\_start][cite: 6, 12, 14, 28]

-----

### P3: Delegating Authority and Invoking Processes

This pattern models **organizational and procedural hierarchy**. It is composed of two distinct but related actions:

1.  **Role Delegation**: A senior `Role` formally transfers authority or responsibility to a subordinate `Role`. This is critical for defining the chain of command and accountability within the project team.
2.  **Process Invocation**: A higher-level `Process` triggers or depends on the completion of a sub-process. This models procedural dependencies and workflows, showing how complex activities are broken down into smaller, manageable tasks.

-----

#### New Vocabulary

This pattern uses two distinct `relation entity` definitions from the `project` vocabulary, each modeling a self-relationship on a key concept.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

concept Role < base:IdentifiedElement
concept Process < base:IdentifiedElement, AssignedElement, RealizedElement

// --- Relationships ---

relation entity DelegatesTo [
    from Role
    to Role
    forward delegatesTo
    reverse isDelegateOf
    inverse functional asymmetric irreflexive
]

relation entity Invokes [
    from Process
    to Process
    forward invokes
    reverse isInvokedBy
    irreflexive
]
```

[cite\_start][cite: 5064, 5066, 5068, 5072, 5077]

-----

#### New Description

[cite\_start]In the FireSat II project, the **Chief Engineer** holds ultimate technical authority but `delegatesTo` the day-to-day responsibility for the payload to the **Payload Systems Engineer**[cite: 27].

Furthermore, the formal "Conduct Critical Design Review" (`ConductCDR`) process is a major milestone that includes several smaller, constituent activities. [cite\_start]One such sub-process is "Verify Interface Compliance," which is formally invoked by the main CDR process[cite: 30].

This example models both of these hierarchical relationships as found in the consolidated description.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// --- Role Delegation Example ---

instance ChiefEngineerRole : project:Role [
    base:hasIdentifier "ROLE-CE"
    base:hasCanonicalName "Chief Engineer"
]

instance PayloadSystemsEngineerRole : project:Role [
    base:hasIdentifier "ROLE-PSE"
    base:hasCanonicalName "Payload Systems Engineer"
]

// The Chief Engineer formally delegates authority to the Payload SE.
ref instance ChiefEngineerRole [
    project:delegatesTo PayloadSystemsEngineerRole
]

// --- Process Invocation Example ---

instance ConductCDR : project:Process [
    base:hasIdentifier "PROC-CDR"
    base:hasCanonicalName "Conduct Critical Design Review"
]

instance VerifyInterfaceCompliance : project:Process [
    base:hasIdentifier "PROC-VERIFY-ICD"
    base:hasCanonicalName "Verify Interface Compliance"
]

// The main CDR process formally invokes the verification sub-process.
// This establishes that verifying interfaces is a required part of the CDR.
ref instance ConductCDR [
    project:invokes VerifyInterfaceCompliance
]
```

[cite\_start][cite: 6, 12, 13, 27, 30]

-----

### P4: Work Package Realizes an Element

This pattern models the relationship between **planning and execution**. It connects an abstract definition of work, such as a `Process` in an engineering plan, or a `Component` in an architecture, to the concrete entity responsible for carrying it out, such as a `WorkPackage`. Any element that can be part of this relationship is marked with the `RealizedElement` aspect. The `Realizes` relationship provides a formal link, showing how a plan or design is "made real" by a specific part of the project's work breakdown structure.

-----

#### New Vocabulary

This pattern is central to linking different levels of project abstraction. It consists of an **aspect** and a **relation entity**, and is applied to several key **concepts**, including those imported from the `mission` vocabulary.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Realized Element"
aspect RealizedElement

// Key concepts that are subtypes of RealizedElement.
concept Process < base:IdentifiedElement, AssignedElement, RealizedElement
concept WorkPackage < base:Package, Authority, RealizedElement

// Concepts from the mission vocabulary are also made RealizedElements.
// This allows a WorkPackage to realize a physical Component.
ref concept mission:Component < DevelopedElement, RealizedElement, SuppliedElement
ref concept mission:Function < RealizedElement

@rdfs:label "Realizes"
relation entity Realizes [
    from RealizedElement
    to RealizedElement
    forward realizes
    reverse isRealizedBy
    asymmetric irreflexive
]
```

[cite\_start][cite: 5065, 5066, 5068, 5080, 5086]

-----

#### New Description

In the FireSat II project, an abstract process, "Fabricate Flight Hardware," is defined. This abstract process is then `realizes`d by a specific `WorkPackage`, "Solar Array Manufacturing." This same work package is also responsible for realizing the physical `SolarArrayAssembly` component. This shows how a single work package can be responsible for both executing a process and delivering a physical item.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// An abstract Process
instance FabricateFlightHardware : project:Process [
    base:hasIdentifier "PROC-FAB-HW"
    base:hasCanonicalName "Fabricate Flight Hardware"
]

// A physical component to be built
instance SolarArrayAssembly : mission:Component, project:SuppliedElement [
    base:hasIdentifier "COMP-SOLAR"
    base:hasCanonicalName "Deployable Solar Array Assembly"
]

// A concrete WorkPackage for the specific manufacturing task.
instance WBS_SolarArrayMfg : project:WorkPackage [
    base:hasIdentifier "WBS-3.1"
    base:hasCanonicalName "Solar Array Manufacturing"
    project:hasCost "2500000"^^xsd:decimal
]

// The WorkPackage now formally realizes both the abstract process
// and the physical component. This creates a direct link from the
// plan (the process) and the architecture (the component) to the
// execution (the WBS).
ref instance WBS_SolarArrayMfg [
    project:realizes FabricateFlightHardware, SolarArrayAssembly
]
```

[cite\_start][cite: 8, 9, 13, 28]

Of course. Here is the updated version of patterns 6 through 10, with all proposed fixes and changes implemented to align with the provided `ProjectVoc.oml` vocabulary and the `FireSatIIProjectDes.oml` description.

-----

### P5: Authority Supplies an Element

This pattern models the **provenance and delivery** of critical elements within a project. It establishes a formal link between an `Authority` (such as a `Project` or a `WorkPackage`) and the `SuppliedElement` it is responsible for providing. This is crucial for tracking deliverables, managing procurements, and clarifying which part of the organization is accountable for delivering a specific component, product, or system. The `Supplies` relationship creates this explicit link, ensuring clear accountability for every delivered item.

-----

#### New Vocabulary

This pattern consists of an **aspect** to mark elements that can be supplied, a **relation entity** to create the link, and is applied to several key **concepts**. Note how concepts from the `mission` vocabulary are augmented with the `SuppliedElement` aspect using the `ref` keyword, allowing them to be delivered by a project `Authority`.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Supplied Element"
aspect SuppliedElement

@rdfs:label "Authority"
concept Authority

// Concrete concepts that are subtypes of SuppliedElement.
concept Product < Deliverable, base:AggregatedElement, base:IdentifiedElement, DevelopedElement, SuppliedElement, BoundElement

// Concepts from other vocabularies are also made SuppliedElements.
ref concept mission:Component < DevelopedElement, RealizedElement, SuppliedElement
ref concept mission:Mission < RealizedElement, SuppliedElement

@rdfs:label "Supplies"
relation entity Supplies [
    from Authority
    to SuppliedElement
    forward supplies
    reverse isSuppliedBy
    // A supplied element comes from exactly one authority.
    inverse functional
    asymmetric irreflexive
]
```

-----

#### New Description

In the FireSat II project, the satellite's solar arrays are a critical, long-lead item. A specific `WorkPackage`, "Solar Array Procurement," is established within the project to manage this acquisition. This `WorkPackage` is the `Authority` responsible for `supplies`-ing the `SolarArrayAssembly`.

This example uses canonical instances from the consolidated project description to formalize this delivery responsibility.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The overall project authority
instance FireSatII_Project : project:Project [
    base:hasIdentifier "PROJ-FSII"
    base:hasCanonicalName "FireSat II Constellation Project"
]

// A new WorkPackage created specifically for procurement.
instance WBS_SolarArrayProcurement : project:WorkPackage [
    base:hasIdentifier "WBS-3.2"
    base:hasCanonicalName "Solar Array Procurement"
    project:hasCost "1800000"^^xsd:decimal
    project:isAuthorizedBy FireSatII_Project
]

// A new component instance representing the deliverable hardware.
instance SolarArrayAssembly : mission:Component, project:SuppliedElement [
    base:hasIdentifier "COMP-SOLAR"
    base:hasCanonicalName "Deployable Solar Array Assembly"
]

// The WorkPackage now formally supplies the component.
// This clearly states that WBS-3.2 is responsible for delivering the solar arrays.
ref instance WBS_SolarArrayProcurement [
    project:supplies SolarArrayAssembly
]
```

-----

### P6: Element Manifests a Development State

This pattern provides a formal way to track the **maturity and lifecycle status** of key project elements. Any element that undergoes a development process, such as a hardware `Component` or software `Product`, is marked with the `DevelopedElement` aspect. Its current status is represented by a `DevelopmentState` (e.g., "Prototype Ready for Testing"). The `Manifests` relationship connects a `DevelopedElement` to its current `DevelopmentState`, allowing for precise tracking of project progress and readiness.

-----

#### New Vocabulary

This pattern links an element to its state of completion. The `DevelopedElement` aspect inherits from `analysis:CharacterizedElement`, and the `DevelopmentState` concept is a subtype of both `analysis:Characterization` and `Deliverable`.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Developed Element"
aspect DevelopedElement < analysis:CharacterizedElement

// Concrete concepts that are subtypes of DevelopedElement.
concept Facility < base:IdentifiedElement, DevelopedElement
concept Product < Deliverable, base:AggregatedElement, base:IdentifiedElement, DevelopedElement, SuppliedElement, BoundElement

// Concepts from the mission vocabulary are also made DevelopedElements via 'ref'.
ref concept mission:Component < DevelopedElement, RealizedElement, SuppliedElement

@rdfs:label "Development State"
concept DevelopmentState < analysis:Characterization, Deliverable [
    // This axiom ensures a DevelopmentState can only characterize a DevelopedElement.
    restricts all analysis:characterizes to DevelopedElement
]

@rdfs:label "Manifests"
relation entity Manifests [
    from DevelopedElement
    to DevelopmentState
    forward manifests
    reverse isManifestedBy
    inverse functional asymmetric irreflexive
]
```

-----

#### New Description

In the FireSat II project, components and facilities move through distinct lifecycle phases. We model the **Thermal Imaging Payload** as it progresses to its "Prototype Ready for Testing" state. We also define the operational status of the **Clean Room Assembly Facility** where the payload is integrated.

This example uses instances from the consolidated description to link these elements to their formal development states.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// An existing component that is a DevelopedElement.
instance ThermalImagingPayload : mission:Component, project:DevelopedElement, project:SuppliedElement [
    base:hasIdentifier "COMP-PAYLOAD"
    base:hasCanonicalName "Thermal Imaging Payload"
]

// A Facility instance.
instance CleanRoomFacility : project:Facility [
    base:hasIdentifier "FAC-01"
    base:hasCanonicalName "Class 10,000 Clean Room Assembly Facility"
]

// DevelopmentState instances representing milestones.
instance State_PrototypeReady : project:DevelopmentState [
    base:hasIdentifier "STATE-PROTO"
    base:hasCanonicalName "Prototype Ready for Testing"
    // This state explicitly characterizes the payload.
    analysis:characterizes ThermalImagingPayload
]

instance State_Operational : project:DevelopmentState [
    base:hasIdentifier "STATE-OP"
    base:hasCanonicalName "Operational"
    // This state explicitly characterizes the facility.
    analysis:characterizes CleanRoomFacility
]

// The payload now formally manifests its prototype status.
ref instance ThermalImagingPayload [
    project:manifests State_PrototypeReady
]

// The facility also manifests its operational state.
ref instance CleanRoomFacility [
    project:manifests State_Operational
]
```

-----

### P7: Product Describes an Element

This pattern creates an **unambiguous link between documentation and the item it pertains to**. It formally connects a `Product`—such as a design document or an interface control document (ICD)—to the specific `DevelopedElement` it describes. This explicit traceability is fundamental for configuration management, design reviews, and system verification.

-----

#### New Vocabulary

This pattern uses one of the most critical relationships for maintaining a well-documented system model. The `Product` concept is a rich, multi-faceted entity that can be documented, developed, supplied, and aggregated.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Product"
concept Product < Deliverable, base:AggregatedElement, base:IdentifiedElement, DevelopedElement, SuppliedElement, BoundElement [
    restricts all base:aggregates to Product
]

@rdfs:label "Developed Element"
aspect DevelopedElement < analysis:CharacterizedElement

@rdfs:label "Describes"
relation entity Describes [
    from Product
    to DevelopedElement
    forward describes
    reverse isDescribedBy
    asymmetric irreflexive
]
```

-----

#### New Description

In the FireSat II project, the **Thermal Imaging Payload** has a detailed Interface Control Document (ICD) that specifies its interfaces with the main satellite bus. This document is a formal `Product`. To ensure clear traceability, we model the explicit link showing that this ICD `describes` the payload component.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The component being described.
instance ThermalImagingPayload : mission:Component, project:DevelopedElement, project:SuppliedElement [
    base:hasIdentifier "COMP-PAYLOAD"
    base:hasCanonicalName "Thermal Imaging Payload"
]

// The work package responsible for producing the document.
instance WBS_SatelliteBusDev : project:WorkPackage [
    base:hasIdentifier "WBS-2.0"
    base:hasCanonicalName "Satellite Bus Development"
]

// The Product instance representing the documentation.
instance Payload_ICD : project:Product [
    base:hasIdentifier "DOC-ICD-001"
    base:hasCanonicalName "Thermal Imaging Payload Interface Control Document"
    project:version "1.2"
    project:isProducedBy WBS_SatelliteBusDev
]

// Using the 'describes' forward property to create the formal link.
ref instance Payload_ICD [
    project:describes ThermalImagingPayload
]
```

-----

### P8: Process Exchanges a Deliverable

This pattern models the **formal exchange of deliverables** between different processes. An `Interchange` represents the transaction itself, connecting two `Process`es. Each `Process` participates via an `InterchangePoint`, which is responsible for sending (`Delivers`) or accepting (`Receives`) a specific `Deliverable`. This is essential for modeling interfaces at the process level and clarifying dependencies.

-----

#### New Vocabulary

This pattern uses several interconnected concepts and relations to model the complete transaction of a deliverable.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

concept Process < base:IdentifiedElement, AssignedElement, RealizedElement
concept Deliverable < base:IdentifiedElement
concept Interchange < base:IdentifiedElement
concept InterchangePoint < base:IdentifiedElement

// --- Relationships ---

relation entity Involves [ from Interchange to Process ... ]
relation entity InterchangesThrough [ from Process to InterchangePoint ... ]
relation entity Delivers [ from InterchangePoint to Deliverable ... ]

// Note that Receives specializes HasAssignment, meaning the act of receiving
// can be formally assigned to a Role.
relation entity Receives < HasAssignment [ from InterchangePoint to Deliverable ... ]
```

-----

#### New Description

In the FireSat II ground segment, the **Flight Dynamics Team** runs a process to generate a weekly orbit report. This report is a critical `Deliverable` that must be formally handed off to the **Mission Operations Team** for their planning process. This entire transaction is modeled as an `Interchange`.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// Define the two processes involved in the data exchange.
instance FDS_Process : project:Process [
    base:hasIdentifier "PROC-FDS"
    base:hasCanonicalName "Flight Dynamics Orbit Determination"
]
instance MOPs_Process : project:Process [
    base:hasIdentifier "PROC-MOPS"
    base:hasCanonicalName "Mission Operations Planning"
]

// Define the specific deliverable being exchanged.
instance OrbitReport : project:Deliverable, project:Product [
    base:hasIdentifier "DELIV-ODR"
    base:hasCanonicalName "Weekly Orbit Determination Report"
]

// Define the interchange points (ports) on each process.
instance FDS_Report_Out : project:InterchangePoint [
    base:hasIdentifier "ICP-01"
    base:hasCanonicalName "FDS Report Output Point"
]
instance MOPs_Report_In : project:InterchangePoint [
    base:hasIdentifier "ICP-02"
    base:hasCanonicalName "MOPS Report Input Point"
]

// Link the interchange points to their respective processes and deliverables.
ref instance FDS_Process [ project:interchangesThrough FDS_Report_Out ]
ref instance FDS_Report_Out [ project:delivers OrbitReport ]
ref instance MOPs_Process [ project:interchangesThrough MOPs_Report_In ]
ref instance MOPs_Report_In [ project:receives OrbitReport ]

// Define the Interchange that orchestrates the entire transaction.
instance OrbitDataHandover : project:Interchange [
    base:hasIdentifier "ICH-01"
    base:hasCanonicalName "Orbit Data Handover"
    project:involves FDS_Process, MOPs_Process
]
```

-----

### P9: Policy Binds an Element

This pattern establishes how an **authoritative constraint** is formally applied to elements within the project model. A `Policy` represents a rule or standard that must be followed. The `Binds` relationship connects a `Policy` to any element that must conform to it, which is marked with the `BoundElement` aspect.

-----

#### New Vocabulary

This pattern consists of an **aspect**, a **concept**, and a **relation entity**. In the mature `project` vocabulary, key concepts like `Product` are already defined as subtypes of `BoundElement`, making them ready to be bound by a policy without modification.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Bound Element"
aspect BoundElement

@rdfs:label "Policy"
concept Policy < base:IdentifiedElement

// The Product concept already includes the BoundElement aspect in its definition.
concept Product < Deliverable, base:AggregatedElement, base:IdentifiedElement, DevelopedElement, SuppliedElement, BoundElement

@rdfs:label "Binds"
relation entity Binds [
    from Policy
    to BoundElement
    forward binds
    reverse isBoundBy
    asymmetric irreflexive
]
```

-----

#### New Description

In the FireSat II project, the prime contractor, **AeroFire Dynamics**, has a standard engineering development process that all its projects must follow. This is captured as a `Policy`. The official "Project Execution Plan v1.0" for FireSat II is a `Product` that must conform to this policy.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// An instance of an Organization
instance AeroFireDynamics : project:Organization [
    base:hasIdentifier "ORG-02"
    base:hasCanonicalName "AeroFire Dynamics"
]

// The Policy instance, asserted by the Organization
instance EngineeringProcessPolicy : project:Policy [
    base:hasIdentifier "POLICY-ENG-001"
    base:hasCanonicalName "AeroFire-STD-1001: Standard Engineering Process"
    // A policy is an exercise of authority. Here it is authorized by the organization.
    project:isAuthorizedBy AeroFireDynamics
]

// The Product instance representing the project plan
instance ProjectExecutionPlan_v1 : project:Product [
    base:hasIdentifier "PROD-PEP-V1"
    base:hasCanonicalName "FireSat II Project Execution Plan v1.0"
    project:version "1.0"
    project:hasDueDate "2025-10-31T23:59:59Z"^^xsd:dateTime
]

// This statement asserts that the project plan must conform to the policy.
ref instance EngineeringProcessPolicy [
    project:binds ProjectExecutionPlan_v1
]
```

Here are the newly implemented patterns—11, 12, and 13—based on the analysis of the provided OML resources.

-----

### P10: Risk Affects an Element and is Mitigated

This pattern provides a formal structure for **risk management**. It models how a potential `Risk` is identified and linked to the project elements it `affects` (e.g., a `WorkPackage` or `Process`). It then shows how a `Mitigation` plan is formally connected to the `Risk` it is designed to counter. This creates a traceable and auditable record of the project's risk posture.

-----

#### New Vocabulary

This pattern introduces concepts for `Risk` and `Mitigation`, along with the relationships that connect them to each other and to other parts of the project model.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Risk"
concept Risk < base:IdentifiedElement

@rdfs:label "Mitigation"
concept Mitigation < base:IdentifiedElement

// --- Relationships ---

@rdfs:label "Affects"
relation entity Affects [
    from Risk
    to WorkPackage, mission:Component, Process, Deliverable
    forward affects
    reverse isAffectedBy
    asymmetric irreflexive
]

@rdfs:label "Mitigates"
relation entity Mitigates [
    from Mitigation
    to Risk
    forward mitigates
    reverse isMitigatedBy
    asymmetric irreflexive
]
```

-----

#### New Description

In the FireSat II project, the procurement of custom solar panels is identified as a significant schedule risk. The long lead time for this component `affects` the "Solar Array Procurement" work package. To counter this, a `Mitigation` plan is put in place to secure a secondary supplier.

This example from the consolidated project description models this risk and its corresponding mitigation strategy.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The WorkPackage that is exposed to the risk.
instance WBS_SolarArrayProcurement : project:WorkPackage [
    base:hasIdentifier "WBS-3.2"
    base:hasCanonicalName "Solar Array Procurement"
]

// The identified Risk.
instance ProcurementDelayRisk : project:Risk [
    base:hasIdentifier "RISK-01"
    base:hasCanonicalName "Solar Panel Procurement Delay"
    base:hasDescription "Long-lead time for custom solar panels poses a schedule risk."
]

// The Mitigation plan.
instance SecondarySupplierMitigation : project:Mitigation [
    base:hasIdentifier "MIT-01"
    base:hasCanonicalName "Secure Secondary Supplier"
    base:hasDescription "Identify and vet a backup supplier for solar panels to mitigate single-source dependency."
]

// --- Asserting the Risk and Mitigation Relationships ---

// Link the risk to the work package it affects.
ref instance ProcurementDelayRisk [
    project:affects WBS_SolarArrayProcurement
]

// Link the mitigation plan to the risk it addresses.
ref instance SecondarySupplierMitigation [
    project:mitigates ProcurementDelayRisk
]
```

-----

### P11: Verification Activity Verifies a Requirement

This pattern establishes formal **traceability between requirements and their verification methods**. It connects a `mission:Requirement` to a `VerificationActivity` (a specialized kind of `Process`) using the `Verifies` relationship. This is a cornerstone of a robust Systems Engineering V\&V (Verification & Validation) approach, ensuring every requirement has a defined method of confirmation.

-----

#### New Vocabulary

This pattern defines a specialized type of process, `VerificationActivity`, and the `Verifies` relationship that links it to a requirement from the `mission` vocabulary.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Verification Activity"
concept VerificationActivity < Process

@rdfs:label "Verifies"
relation entity Verifies [
    from VerificationActivity
    to mission:Requirement
    forward verifies
    reverse isVerifiedBy
    asymmetric irreflexive
]
```

-----

#### New Description

The FireSat II project has a critical performance requirement for wildfire detection latency. To ensure this requirement is met, a specific `VerificationActivity`, "End-to-End Latency Test," is defined. This activity formally `verifies` the latency requirement.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The requirement to be verified.
instance LatencyRequirement : mission:Requirement [
    base:hasIdentifier "REQ-001"
    base:hasCanonicalName "Wildfire Detection Latency Requirement"
    base:hasDescription "The system shall be capable of delivering a wildfire alert to the ground segment within 5 minutes of detection."
]

// The V&V activity that will verify the requirement.
instance VerifyLatencyRequirement : project:VerificationActivity [
    base:hasIdentifier "VNV-01"
    base:hasCanonicalName "End-to-End Latency Test"
]

// --- Asserting the Verification Relationship ---

// This statement creates the formal link between the test and the requirement.
ref instance VerifyLatencyRequirement [
    project:verifies LatencyRequirement
]
```

-----

### P12: A Baseline Aggregates Products and Components

This pattern models **configuration management** by defining a formal `Baseline`. A baseline represents a frozen snapshot of the system design at a key project milestone, such as a Critical Design Review (CDR). The `Baseline` concept uses the `aggregates` relationship (inherited from `base:AggregatedElement`) to formally group a specific set of versioned `Product`s (documents) and `Component`s that constitute the state of the design at that point in time.

-----

#### New Vocabulary

This pattern introduces the `Baseline` concept, which specializes `base:AggregatedElement`. The `restricts all` axiom is used to specify that a `Baseline` can only aggregate `Product`s and `mission:Component`s.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Baseline"
concept Baseline < base:AggregatedElement [
    restricts all base:aggregates to Product, mission:Component
]

// Note: The 'aggregates' relationship is defined in the 'base' vocabulary as
// a forward property of the 'Aggregates' relation entity. A Baseline
// inherits this capability through its specialization of 'AggregatedElement'.
```

-----

#### New Description

For the FireSat II project's Critical Design Review, a formal `CDR_Baseline` is established. This baseline `aggregates` all the key artifacts that define the design at this milestone, including the CDR data package, the payload ICD, the flight software architecture document, and the satellite component itself.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The Baseline instance for the CDR milestone.
instance CDR_Baseline : project:Baseline [
    base:hasIdentifier "BL-CDR"
    base:hasCanonicalName "CDR Baseline"
]

// The products and components that form the content of the baseline.
instance CDR_Package : project:Product [
    base:hasIdentifier "PROD-CDR"
    base:hasCanonicalName "Critical Design Review Package"
]
instance Payload_ICD : project:Product [
    base:hasIdentifier "DOC-ICD-001"
    base:hasCanonicalName "Thermal Imaging Payload Interface Control Document"
]
instance FSW_Architecture_Doc : project:Product [
    base:hasIdentifier "DOC-FSW-ARCH"
    base:hasCanonicalName "Flight Software Architecture Document"
]
instance FireSatII_Satellite : mission:Component, project:DevelopedElement, project:RealizedElement [
    base:hasIdentifier "COMP-SAT"
    base:hasCanonicalName "FireSat II Satellite"
]

// --- Asserting the Baseline Aggregation ---

// This 'ref' block formally populates the baseline with its constituent parts.
ref instance CDR_Baseline [
    base:aggregates
        CDR_Package,
        Payload_ICD,
        FSW_Architecture_Doc,
        FireSatII_Satellite
]
```

###  P13: Modeling the Document Lifecycle with `Revises`

This pattern establishes formal **configuration control and historical traceability** for project documents. As projects evolve, `Product`s like plans and specifications are updated. The `Revises` relationship provides an explicit, directional link from a new version of a `Product` to the older version it supersedes. This creates an unambiguous revision history, which is essential for audits, understanding design evolution, and ensuring that stakeholders are always working with the correct version of a document.

-----

####  New Vocabulary

This pattern introduces the `Revises` relationship, which models a self-relationship on the `Product` concept. The `version` scalar property is a key attribute used in this pattern to distinguish between different revisions of a product.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Product"
concept Product < Deliverable, base:AggregatedElement, base:IdentifiedElement, DevelopedElement, SuppliedElement, BoundElement

@rdfs:label "version"
scalar property version [
    domain Product
    range xsd:string
    functional
]

@rdfs:label "Revises"
relation entity Revises [
    from Product
    to Product
    forward revises
    reverse isRevisedBy
    asymmetric irreflexive
]
```

-----

####  New Description

Early in the FireSat II project, the initial "Project Execution Plan v1.0" is created and baselined. As the project progresses past initial reviews, this plan is updated to reflect new details and schedules, resulting in "Project Execution Plan v2.0". To maintain clear configuration control, the model explicitly states that version 2.0 `revises` version 1.0.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The initial version of the Project Execution Plan.
instance ProjectExecutionPlan_v1 : project:Product [
    base:hasIdentifier "PROD-PEP-V1"
    base:hasCanonicalName "FireSat II Project Execution Plan v1.0"
    project:hasDueDate "2025-10-31T23:59:59Z"^^xsd:dateTime
    project:version "1.0"
]

// The second, updated version of the plan.
instance ProjectExecutionPlan_v2 : project:Product [
    base:hasIdentifier "PROD-PEP-V2"
    base:hasCanonicalName "FireSat II Project Execution Plan v2.0"
    project:hasDueDate "2026-01-15T23:59:59Z"^^xsd:dateTime
    project:version "2.0"
]

// --- Asserting the Revision Relationship ---

// This statement creates the formal link between the two versions,
// indicating that v2.0 supersedes v1.0.
ref instance ProjectExecutionPlan_v2 [
    project:revises ProjectExecutionPlan_v1
]
```

-----

###  P14: Modeling the Formal Review Process with `Concurs`

This pattern adds a layer of rigor to the document approval process by modeling **stakeholder concurrence**. While a single `Role` (like an approval board) may have the final authority to `approve` a `Product`, a comprehensive review process often requires formal agreement, or concurrence, from other key roles (e.g., Quality Assurance, Safety, Security). The `Concurs` relationship, a specialization of `HasAssignment`, captures this essential step, ensuring that all relevant stakeholders have formally registered their agreement before a product is finalized.

-----

####  New Vocabulary

This pattern introduces the `Concurs` relation, which is defined as a specific kind of `HasAssignment`. This elegant use of specialization means that `Concurs` inherits the structure (`from Role to AssignedElement`) but provides more specific semantic meaning.

```oml
// project vocabulary: http://www.MarconiEngineering.com/foundation/project#

@rdfs:label "Has Assignment"
relation entity HasAssignment [
    from Role
    to AssignedElement
    ...
]

// 'Concurs' is a specialization of 'HasAssignment', applying to Products.
relation entity Concurs < HasAssignment [
    from Role
    to Product
    forward concurs
    reverse isConcurredBy
    asymmetric irreflexive
]

// The 'Approves' relation is also a specialization of 'HasAssignment'.
relation entity Approves < HasAssignment [
    from Role
    to Product
    forward approves
    reverse isApprovedBy
    asymmetric irreflexive
]
```

-----

####  New Description

For the FireSat II Critical Design Review, the "CDR Package" is a critical `Product`. The **CDR Review Board** has the final authority to `approve` it. However, the project's engineering policy requires that the **Quality Assurance** role must also formally `concur` on the package, certifying that it meets all quality standards.

This example extends the existing review process to include this vital concurrence step.

```oml
// firesatii description: http://www.MarconiEngineering.com/projects/firesatii#

// The Product being reviewed.
instance CDR_Package : project:Product [
    base:hasIdentifier "PROD-CDR"
    base:hasCanonicalName "Critical Design Review Package"
    project:version "1.0"
]

// The Role with final approval authority.
instance CDR_ReviewBoardRole : project:Role [
    base:hasIdentifier "ROLE-CDR-BOARD"
    base:hasCanonicalName "Critical Design Review Board"
]

// A new Role for Quality Assurance, required for concurrence.
instance QualityAssuranceRole : project:Role [
    base:hasIdentifier "ROLE-QA"
    base:hasCanonicalName "Quality Assurance"
]

// --- Asserting the Approval and Concurrence Relationships ---

// Using the reverse properties to link the product to its review roles.
ref instance CDR_Package [
    // Formal approval is given by the CDR board.
    project:isApprovedBy CDR_ReviewBoardRole

    // Formal concurrence is required from Quality Assurance.
    project:isConcurredBy QualityAssuranceRole
]
```