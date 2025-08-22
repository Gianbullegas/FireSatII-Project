
# Project Vocabulary Definitions
This vocabulary defines the essential concepts, properties, and relationships needed to describe the structure and management of a systems engineering project. It covers stakeholders, work breakdown structures, deliverables, and organizational responsibilities.

***

## Aspects
Aspects are mix-in types that define a capability or a role that can be adopted by other concepts. They are not concrete and are meant for specialization.

* `aspect AssignedElement`: Represents the capability of being assigned to something, such as a role or activity.
* `aspect BoundElement`: Represents an element that can be bound by a policy.
* `aspect DevelopedElement`: Represents an element that is developed and can have different development states. It specializes `analysis:CharacterizedElement`.
* `aspect RealizedElement`: Represents an element that can participate in a realization relationship, meaning it can realize another element or be realized by one.
* `aspect SuppliedElement`: Represents something that can be supplied, typically as a deliverable or product of a work package.

***

## Concepts
Concepts are concrete types that classify instances in the model.

* `concept Activity`: A task that realizes a `Process` and occurs over a specific time period. As an `AssignedElement`, it can be assigned to a `Role`.
* `concept Authority`: An entity that can authorize other entities, such as a `Program` or `Project`.
* `concept Baseline`: A collection of products and components that represents a specific snapshot or version of the system design (e.g., a CDR baseline).
* `concept Deliverable`: The result of a `Process`. It specializes `base:IdentifiedElement`.
* `concept DevelopmentState`: A specific condition of a `DevelopedElement`, such as "Prototype Ready" or "Operational".
* `concept Facility`: An asset, like a lab or clean room, used in the project.
* `concept Interchange`: Represents the intended interaction between two `Processes` where a `Deliverable` is exchanged.
* `concept InterchangePoint`: A feature on a `Process` that allows it to engage in an `Interchange`.
* `concept Mitigation`: An action or plan designed to reduce the impact or likelihood of a `Risk`.
* `concept Organization`: An entity, like a company or agency, that is responsible for one or more `Authoritys`.
* `concept Person`: An individual who can belong to an `Organization` and be assigned a `Role`.
* `concept Policy`: An exercise of authority that binds certain model elements.
* `concept Process`: An activity that can be executed by an `Authority`. It is an `AssignedElement` and a `RealizedElement`.
* `concept Product`: A tangible artifact like a document or report. It is an `AggregatedElement`, `IdentifiedElement`, `DevelopedElement`, and `SuppliedElement`.
* `concept Program`: An `Authority` that authorizes `Projects`.
* `concept Project`: An `Authority` that supplies `mission:Missions`. It can authorize `WorkPackages` and is authorized by a `Program`.
* `concept Risk`: A potential event or condition that could negatively impact the project.
* `concept Role`: A set of assignments and responsibilities typically filled by a `Person`.
* `concept VerificationActivity`: A specialized `Process` that verifies a `mission:Requirement`.
* `concept WorkPackage`: A subordinate `Authority` to a `Project` that produces `Products` or supplies `mission:Components`.

***

## Relation Entities
Relation entities define reified (class-like) relationships between two entities. They have forward and reverse properties and can be characterized with logical flags.

* `relation entity Affects`: A `Risk` can affect various project elements like `WorkPackages` or `Processes`.
* `relation entity Approves`: A `Role` can approve a `Product`. Specializes `HasAssignment`.
* `relation entity Authorizes`: An `Authority` can authorize another `Authority`. It is inverse functional, meaning an authority can be authorized by at most one other authority.
* `relation entity BelongsTo`: A `Person` can belong to an `Organization`. The reverse is `isMemberOf`.
* `relation entity Binds`: A `Policy` binds a `BoundElement`.
* `relation entity Concurs`: A `Role` can concur on a `Product`. Specializes `HasAssignment`.
* `relation entity DelegatesTo`: A `Role` can delegate to another `Role`.
* `relation entity Delivers`: An `InterchangePoint` delivers a `Deliverable`.
* `relation entity Describes`: A `Product` (like a document) describes a `DevelopedElement`.
* `relation entity Executes`: An `Authority` executes a `Process`.
* `relation entity HasAssignment`: A `Role` has an assignment to an `AssignedElement`. This is a general relationship specialized by others like `Approves`.
* `relation entity HasResponsibilityFor`: An `Organization` has responsibility for an `Authority`.
* `relation entity HasRole`: A `Person` has a `Role`.
* `relation entity InterchangesThrough`: A `Process` uses an `InterchangePoint`.
* `relation entity Invokes`: A `Process` can invoke another `Process`.
* `relation entity Involves`: An `Interchange` involves one or more `Processes`.
* `relation entity Manifests`: A `DevelopedElement` manifests a `DevelopmentState`.
* `relation entity Mitigates`: A `Mitigation` plan mitigates a `Risk`.
* `relation entity Prepares`: A `Role` prepares a `Product`. Specializes `HasAssignment`.
* `relation entity Produces`: An `Authority` produces a `Product`.
* `relation entity Realizes`: A `RealizedElement` can realize another `RealizedElement`.
* `relation entity Receives`: An `InterchangePoint` receives a `Deliverable`.
* `relation entity Revises`: A `Product` can revise another `Product`.
* `relation entity Supplies`: An `Authority` can supply a `SuppliedElement`.
* `relation entity Verifies`: A `VerificationActivity` verifies a `mission:Requirement`.

> **Note**: Unless otherwise specified, all defined relations are flagged as **asymmetric** (if A relates to B, B cannot relate to A) and **irreflexive** (an element cannot relate to itself).

***

## Scalar Properties
Scalar properties relate an entity to a literal value.

* `scalar property hasCost`: Assigns a cost (`xsd:decimal`) to a `WorkPackage`.
* `scalar property hasDueDate`: Assigns a due date (`xsd:dateTime`) to a `Deliverable`.
* `scalar property version`: Assigns a version string (`xsd:string`) to a `Product`.
* `scalar property startDate`: Assigns a start date (`xsd:dateTime`) to an `Activity`.
* `scalar property endDate`: Assigns an end date (`xsd:dateTime`) to an `Activity`.

***

## Cross-Vocabulary References (ref)
The `ref` keyword adds specializations to an existing member, often one imported from another vocabulary, to integrate different domains.

* `ref concept mission:Component < DevelopedElement, RealizedElement, SuppliedElement`: Augments the `mission:Component` concept with project-related aspects. This means a component can now have development states, participate in realization relationships, and be supplied by a `WorkPackage`.

The remaining `ref` statements similarly augment concepts from the mission vocabulary (`Function`, `Interface`, `Junction`, `Mission`) with aspects from this project vocabulary, seamlessly integrating the two domains. For example, by making `mission:Mission` a `RealizedElement` and `SuppliedElement`, the model can now express that a mission is supplied by a project.