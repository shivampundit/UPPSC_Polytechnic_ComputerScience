# Chapter 03: Design and UI

## Objectives
- Apply function-oriented and object-oriented design principles.
- Use design notations (DFD, UML) and architectural patterns.
- Design usable interfaces following established guidelines.

## Theory

### Software Design Principles
- Modularity, cohesion (prefer high), coupling (prefer low), abstraction, encapsulation, information hiding.
- SOLID (OO): Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion.

### Notations
- DFDs: context level → level 1/2; processes, data stores, data flows.
- UML: use case, class diagrams (associations/aggregation/composition), sequence/activity/state diagrams.

### Architectural Styles & Patterns
- Layered, client–server, microservices, event-driven.
- Patterns: MVC, Observer, Factory, Singleton, Adapter, Strategy.

### UI Design
- Principles: consistency, feedback, affordance, visibility, error prevention/recovery.
- Heuristics (Nielsen): match system–real world, user control, recognition over recall.
- Layout: typography, color contrast, responsive design.
- Accessibility: keyboard navigation, ARIA roles, color-blind safe palettes.

## Key Terms
- Cohesion, Coupling, DFD, UML, MVC, SOLID, Accessibility.

## Quick Revision
- High cohesion, low coupling.
- Use appropriate UML diagrams for behavior vs structure.

## Advanced Topics

### Architectural Patterns and Styles
- **Microservices:** Decompose into independently deployable services; API gateways, service mesh (Istio), circuit breakers.
- **Event-Driven Architecture:** Publish-subscribe, message queues (Kafka, RabbitMQ), CQRS (Command Query Responsibility Segregation).
- **Serverless:** Function-as-a-Service (AWS Lambda, Azure Functions); event-triggered, auto-scaling.
- **Hexagonal Architecture (Ports and Adapters):** Core domain isolated from external concerns via interfaces.

### Design Patterns (GoF and Beyond)
- **Creational:** Singleton, Factory, Builder, Prototype, Dependency Injection.
- **Structural:** Adapter, Decorator, Proxy, Facade, Composite.
- **Behavioral:** Observer, Strategy, Command, State, Chain of Responsibility.
- **Concurrency:** Active Object, Monitor, Thread Pool, Producer-Consumer.

### Domain-Driven Design (DDD)
- **Bounded Contexts:** Explicit boundaries for models; ubiquitous language within context.
- **Aggregates:** Consistency boundaries; root entity controls access.
- **Entities vs Value Objects:** Identity vs equality by attributes.
- **Repositories and Services:** Data access abstraction, business logic orchestration.

### UI/UX Design Principles
- **Accessibility (WCAG):** ARIA labels, keyboard navigation, screen reader support, color contrast.
- **Responsive Design:** Mobile-first, fluid grids, media queries, progressive enhancement.
- **Design Systems:** Reusable components, style guides (Material Design, Fluent, Ant Design).
- **Usability Heuristics (Nielsen):** Visibility, feedback, consistency, error prevention, recognition over recall.
