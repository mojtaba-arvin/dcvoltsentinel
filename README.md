# DCVoltSentinel

Condition monitoring for industrial rectifiers, chargers, and DC backup systems—detecting degradation and anomaly patterns to estimate failure risk and support maintenance planning before power availability is affected.

DCVoltSentinel is the current provisional product identity for this repository. The name is not trademark-cleared, and no external identifier is reserved.

## Product overview

Industrial rectifiers, chargers, and DC backup systems support critical DC power availability. Their degradation can create reliability and maintenance concerns before an obvious service interruption occurs. DCVoltSentinel is intended to help maintenance and reliability teams interpret relevant condition signals, identify unusual or degrading patterns, estimate asset failure risk, and plan maintenance with supporting evidence.

The product concept is specific to DC power systems. It is not a generic predictive-maintenance platform for every industrial asset.

## Intended users

Candidate users for discovery include:

- Industrial maintenance and reliability engineers.
- DC power-system operators and service technicians.
- Facilities and site engineers responsible for backup power availability.
- Asset and maintenance managers who prioritize inspection and service work.

These are discovery candidates, not validated customer segments or confirmed buyers.

## Product scope

The product is intended to support:

- Condition monitoring for industrial rectifiers, chargers, and DC backup systems.
- Asset-health context and visibility into relevant operating conditions.
- Detection and explanation of degradation and anomaly patterns.
- Evidence-backed estimates of failure risk.
- Maintenance planning and prioritization support.

The exact asset boundary, input signals, risk horizons, alert behavior, and maintenance workflow remain discovery questions. This repository does not currently define a sensor selection, telemetry protocol, model, provider, data model, deployment design, or implementation plan.

DCVoltSentinel is a decision-support concept. It does not claim to prevent failures, guarantee availability, replace protective equipment, or autonomously operate or switch power systems.

## Product documentation

- [Product Overview](docs/product-overview.md)
- [Product Scope](docs/product-scope.md)
- [Competitive Landscape](docs/competitive-landscape.md)
- [Naming and Brand](docs/naming-and-brand.md)
- [Discovery and Validation](docs/discovery-and-validation.md)
- [Documentation Index](docs/README.md)

## Current status

The repository currently records the product concept and discovery context. Architecture, implementation, telemetry, sensing, model selection, integrations, delivery, release, and operational acceptance decisions remain open. No prediction accuracy, customer validation, or production-readiness claim is made here.

## Contributing

Repository contribution rules, branch naming, commit-message requirements, security guidance, and automated policy checks are maintained in the repository's contributor and governance files. Keep product documentation evidence-based and do not turn an open discovery question into an implementation or architecture commitment.
