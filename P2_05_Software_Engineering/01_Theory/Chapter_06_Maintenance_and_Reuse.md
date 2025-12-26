# Chapter 06: Maintenance and Reuse

## Objectives
- Classify maintenance types and plan maintainability.
- Apply reuse strategies (libraries, components, frameworks, product lines).

## Theory

### Maintenance Types
- Corrective: fix defects; Adaptive: adjust to environment changes; Perfective: improve performance/usability; Preventive: reduce future risk.
- Maintainability: modular design, documentation, coding standards, automated tests.

### Reuse
- Levels: code snippets → libraries → components → services → frameworks → product lines.
- Strategies: common assets, variability management, design for reuse (interfaces, decoupling).

### Configuration & Refactoring
- Refactoring improves internal structure without changing behavior (e.g., extract method, rename, reduce duplication).
- Configuration management ensures traceability across versions and variants.

## Key Terms
- Corrective, Adaptive, Perfective, Preventive, Refactoring, Product line.

## Quick Revision
- Maintainability practices lower long-term costs.
- Reuse requires variability control and clean interfaces.

## Advanced Topics

### Software Maintenance Strategies
- **Technical Debt:** Shortcuts accumulate; refactor regularly to reduce debt.
- **Legacy System Modernization:** Strangler Fig pattern (incrementally replace), lift-and-shift, rewrite, retire.
- **Refactoring Patterns:** Extract method, rename, inline, move, introduce parameter object; automated refactoring tools (IDEs, ReSharper).
- **Regression Testing:** Ensure changes don't break existing functionality; automate regression suites.

### Software Reuse Approaches
- **Component-Based Development:** COTS (Commercial Off-The-Shelf), open-source libraries, microservices.
- **Software Product Lines (SPL):** Manage variability; feature models, configuration management, domain engineering.
- **Frameworks and Libraries:** Provide reusable abstractions; dependency management (npm, Maven, pip).
- **Code Generators:** Template-based, model-driven (MDA), scaffolding tools.

### Maintainability Metrics
- **Maintainability Index:** Combines complexity, volume, comments; higher is better.
- **Code Churn:** Lines added/modified/deleted; high churn indicates instability.
- **Coupling and Cohesion Metrics:** Afferent/efferent coupling, LCOM (Lack of Cohesion of Methods).
- **Technical Debt Ratio:** Cost to fix vs. cost to rebuild; track over time.

### Continuous Maintenance Practices
- **Feature Toggles:** Enable/disable features without deployment; gradual rollout.
- **A/B Testing:** Compare variants; data-driven decisions.
- **Monitoring and Observability:** Logs, metrics, traces; proactive issue detection.
- **Hotfix Processes:** Fast-track critical fixes; minimized review for emergencies.
