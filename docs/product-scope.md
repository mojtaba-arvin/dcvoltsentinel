# Product Scope

## Product domain

DCVoltSentinel focuses on condition monitoring for industrial rectifiers, chargers, and DC backup systems. Its intended outcome is better visibility into degradation and anomaly patterns, evidence-backed failure-risk estimates, and support for maintenance planning.

## Capability areas in scope

The following capability areas describe the intended product boundary. They are not claims of implemented functionality.

- **Asset context:** identify the relevant DC power asset and the operating context needed to interpret its condition.
- **Condition visibility:** present available operating and health indicators in a way that maintenance personnel can inspect.
- **Degradation and anomaly patterns:** identify unusual behavior or changes that may warrant investigation.
- **Failure-risk estimation:** communicate a risk assessment with its supporting evidence, assumptions, uncertainty, and limitations.
- **Maintenance planning support:** help users prioritize inspection or maintenance consideration without claiming to execute work.
- **Evidence traceability:** make the inputs and context behind an alert or estimate reviewable.

## Domain boundaries

The initial focus is industrial rectifiers, chargers, and DC backup systems. The following boundaries require further discovery:

- Whether associated battery strings, DC distribution, connected loads, and protection devices are included as monitored assets or only provide context.
- Which equipment classes, ratings, operating environments, and installation patterns are relevant.
- Which operating conditions and events are meaningful for each asset class.
- Whether the product should support fleet-level comparisons, site-level views, or only individual asset assessment.
- Which maintenance decisions are actually influenced by a condition assessment.

## Not established by the current concept

The product documents do not establish:

- Closed-loop control, remote set-point changes, automatic switching, protection trips, or replacement of protective equipment.
- Automated work-order creation, maintenance execution, procurement, or technician dispatch.
- A universal industrial predictive-maintenance platform outside the DC power domain.
- A particular sensor, gateway, telemetry transport, sampling interval, protocol, data model, or vendor integration.
- A particular machine-learning method, model provider, failure-prediction horizon, or risk threshold.
- Guaranteed failure prevention, power availability, or maintenance savings.

These items are not silently included in scope. Any future consideration would need a separate product and safety review.

## Human decision boundary

A condition indicator or failure-risk estimate is decision support. Qualified operators and maintenance personnel remain responsible for interpreting the evidence and deciding whether inspection, maintenance, escalation, or other action is appropriate. The product concept does not authorize control of power equipment.

## Evidence and validation boundary

A credible risk estimate depends on representative operating history, asset context, known failure/maintenance outcomes, and a way to evaluate false positives, false negatives, and useful lead time. Until those inputs and acceptance criteria are established, outputs must be described as exploratory rather than validated predictions.

This document records product scope only. It does not select an architecture, implementation, model, telemetry interface, deployment approach, or release plan.
